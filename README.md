# Evolution API Railway Wrapper

Dockerfile minimo para subir a Evolution API no Railway via GitHub repo, forçando `linux/amd64`.

## Railway

- Source: GitHub Repo
- Builder: Dockerfile
- Dockerfile Path: `Dockerfile`
- Build Command: vazio
- Start Command: vazio
- Healthcheck: vazio no primeiro deploy

## Imagem

```txt
evoapicloud/evolution-api:v2.2.3
```

## Env minima para teste

```env
PORT=8080
SERVER_PORT=8080
SERVER_URL=https://evolution-api-production.up.railway.app
AUTHENTICATION_API_KEY=troque_por_uma_senha_grande
CACHE_REDIS_ENABLED=false
CACHE_LOCAL_ENABLED=true
LOG_LEVEL=ERROR
```

Depois que o container subir, adicione banco/Redis com calma.
