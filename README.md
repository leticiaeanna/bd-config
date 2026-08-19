1º passo:
Abrir o docker aplicação.

2º passo:
Executar na tela preta do windows/powershell:

aqui eu baixo uma imagem no bd mysql 8.0:
docker pull mysql: 8.0

3º docker run --name qualquer-nome -e
MYSQL_ROOT_PASSWORD=minha_senha -p 3306:3306 -d
mysql: 8.0