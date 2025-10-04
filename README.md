# 🐳 Atividade: Docker + MongoDB

Este projeto demonstra como subir um servidor **MongoDB** utilizando **Docker Compose**, permitindo conexão externa e persistência dos dados.

---

## 🚀 Passo a passo para executar

### 1️⃣ Verifique se o Docker está instalado

Execute no terminal:

```bash
docker --version
docker compose version
```

2️⃣ Crie um diretório para o projeto

Abra o Prompt de Comando (CMD) e execute:
```
cd D:\
mkdir mongo-docker
cd mongo-docker
```

3️⃣ Crie o arquivo docker-compose.yml

Crie um novo arquivo chamado docker-compose.yml dentro da pasta e cole o conteúdo abaixo:
```
services:
  mongodb:
    image: mongo:6.0.14
    container_name: meu-mongo
    restart: always
    ports:
      - "27017:27017"
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: senha
    volumes:
      - ./data:/data/db
```
4️⃣ Suba o container do MongoDB

No mesmo diretório onde está o arquivo docker-compose.yml, execute:
```
docker compose up -d
```
5️⃣ Verifique se está rodando
```
docker ps
```
6️⃣ Acesse o MongoDB pelo terminal
```
docker exec -it meu-mongo mongosh -u admin -p senha
```

8️⃣ Encerrar o container

Quando quiser parar o servidor MongoDB:
```
docker compose down
