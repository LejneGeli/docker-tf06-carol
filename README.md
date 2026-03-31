# Docker TF06 - Caroline

## Descrição
Projeto usando Docker Compose para orquestrar dois serviços:
- **web**: servidor Nginx com build customizado
- **cache**: serviço Redis com persistência em volume nomeado

## Estrutura do projeto
- `docker-compose.yml`
- `nginx/Dockerfile`
- `nginx/index.html`

## Comando para subir o ambiente
```bash
sudo docker-compose up -d