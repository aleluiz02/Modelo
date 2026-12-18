# Como subir um projeto no servidor (VPS + Coolify)

Roteiro curto para um agente subir **qualquer projeto** no servidor da loja. O exemplo real é o GAT (`docs/infra/estado.md` tem o histórico completo).

## O servidor
- VPS Hostinger `187.77.239.92` (Ubuntu 24.04, 32 GB), **Coolify 4.7.11**, Traefik como proxy.
- Aberto para a internet: só 22, 80 e 443. Painel e bancos **não** têm porta pública.
- DNS na **Cloudflare** (`techdante.com.br`), com proxy (laranja) e SSL **Full (strict)**. O Traefik usa o certificado de origem da Cloudflare (`*.techdante.com.br`, até 2041) como padrão: **qualquer subdomínio novo já tem HTTPS**, sem Let's Encrypt.

## Acesso
- SSH: `ssh root@187.77.239.92` (chave em `%USERPROFILE%\.ssh\id_ed25519`).
- Painel e API do Coolify só por túnel: `scripts/infra/painel-coolify.ps1` (ou `ssh -N -L 8000:127.0.0.1:8000 root@187.77.239.92`) → `http://localhost:8000`.
- Token da API: `C:\Users\alexa\gat-certs\coolify-api-token.txt`. Use `Authorization: Bearer <token>` em `http://localhost:8000/api/v1`.
- Ler o estado sem API: `docker exec coolify-db psql -U coolify -d coolify -tAc "select name,fqdn,status,uuid from applications"`.

## Regras
1. **Segredo nunca no chat, no Git ou em log.** Leia de arquivo (`.env.local`, `C:\Users\alexa\gat-certs\`, `/root/gat-segredos/` no servidor) dentro de um script e grave pela API. Para conferir, mostre só o nome e o tamanho.
2. Banco **sem porta pública**. Acesso por túnel SSH até o IP interno do container.
3. Ações em painéis de terceiros (Cloudflare, GitHub, Firebase) são do usuário, salvo se houver API e credencial já disponíveis.
4. Antes de apagar ou sobrescrever dados: backup em `data/_backup-<data>/` (fora do Git).

## Passo a passo
Identificadores fixos: projeto `tqsjysvjvszwv99ivy9znnam` (GAT; crie outro projeto para outro sistema), servidor `88ronivbi1cqrmy5snm9wf3n`, GitHub App `834t9krvsdtwjn6ygilbusli` (instalado só no repositório GAT: **o usuário precisa liberar o repositório novo** em GitHub → Settings → Applications → coolify-gat-techdante → Configure).

1. **Dockerfile no repositório.** Precisa escutar em `0.0.0.0`, rodar sem root e ter uma rota de saúde. Next.js: `output: 'standalone'`, Node Alpine, variáveis `NEXT_PUBLIC_*` como `ARG` no estágio de build. Modelo: o `Dockerfile` do GAT.
2. **Banco (se precisar).** No painel: projeto → ambiente → + New → PostgreSQL. Imagem `postgres:18`, volume em `/var/lib/postgresql` (**não** `/data`), "publicly available" desligado. Crie um usuário do app sem superuser e guarde a senha em `/root/gat-segredos/<nome>.env` (modo 600). URL para o app: `postgres://<usuario>:<senha>@<uuid do container>:5432/<banco>`, sem `sslmode`.
3. **DNS (usuário, Cloudflare):** registro `A <subdominio>` → `187.77.239.92`, proxy ligado.
4. **Criar o aplicativo** (sem deploy):
   ```
   POST /api/v1/applications/private-github-app
   {"project_uuid":"…","server_uuid":"…","environment_name":"production","github_app_uuid":"…",
    "git_repository":"dono/repo","git_branch":"main","build_pack":"dockerfile","ports_exposes":"3000",
    "name":"<nome>","domains":"https://<subdominio>.techdante.com.br","instant_deploy":false,
    "health_check_enabled":true,"health_check_host":"127.0.0.1","health_check_path":"/api/health","health_check_port":"3000",
    "limits_memory":"1g","custom_docker_run_options":"--cap-drop=ALL --security-opt=no-new-privileges --pids-limit=512"}
   ```
   Envie o JSON só com ASCII (acento no corpo dá "Invalid JSON" no Git Bash).
5. **Variáveis:** `POST /api/v1/applications/<uuid>/envs` com `{"key","value","is_literal":true,"is_buildtime":bool,"is_runtime":bool}` (`PATCH` no mesmo endereço para alterar). Build + runtime só para o que entra no bundle (`NEXT_PUBLIC_*`, `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY`); o resto só runtime. Chave privada em uma linha, com `\n` literais.
6. **Deploy:** `POST /api/v1/deploy` com `{"uuid":"<uuid>"}`; acompanhe em `GET /api/v1/deployments/<deployment_uuid>` até `finished` ou `failed` (os logs vêm no campo `logs`).
7. **Verificar:**
   - de fora: `curl https://<subdominio>.techdante.com.br/api/health`;
   - antes do DNS: `curl -k --resolve <host>:443:187.77.239.92 https://<host>/api/health`;
   - container: `docker inspect <nome> --format '{{.State.Health.Status}} {{.HostConfig.Memory}} {{json .HostConfig.PortBindings}}'` (saudável, com limite, sem portas).
8. **Migrações e carga inicial:** túnel `ssh -N -L 55432:<ip interno do container do banco>:5432 root@187.77.239.92` e rode o comando do projeto com `DATABASE_URL` **só na linha de comando**, sem `--env-file` (para não alcançar outro banco por engano).
9. **Registrar:** o que foi feito, como verificar e como voltar, num `estado.md` do projeto.

## Armadilhas já encontradas
| Sintoma | Causa e correção |
|---|---|
| Deploy falha com "Connection refused" no health check | O Coolify testa `localhost`, que no Alpine vira IPv6. Use `health_check_host: 127.0.0.1` |
| `GET /api/v1/deploy` responde "has changed to a POST" | Na 4.7.11 o deploy é `POST` com `{"uuid"}` |
| Dados do Postgres somem ao recriar o container | No `postgres:18` o volume é `/var/lib/postgresql` |
| Postgres não aceita conexão com configuração própria | Falta `listen_addresses = '*'` |
| `http://localhost:8000` não abre | O túnel fechou (janela fechada ou PC suspenso). Reabra |
| `187.77.239.92:8000` não abre | Esperado: o firewall bloqueia. Use o túnel |
| Navegador não aceita `--remote-debugging-port` | Chrome e Edge 136+ exigem `--user-data-dir` separado |
| Health check avisa "curl: not found" | Normal no Alpine: o Coolify cai no `wget`, que existe |
| 503 do Traefik no domínio | O aplicativo não existe, parou ou o domínio no Coolify está diferente do DNS |

## Como voltar
Parar ou apagar o aplicativo no Coolify e remover o registro DNS. Banco: apagar o recurso (depois de um dump, se tiver dado real).
