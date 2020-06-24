## With Docker
You can easily install Marketplace-Web on any OS using Docker.
Once you have Docker installed on your server, execute the command:
```sh
docker pull restoremonarchy/marketplace-web
```
This will download the latest of [Marketplace-Web](https://hub.docker.com/r/restoremonarchy/marketplace-web) Docker image, now run it as a container use:


```sh
docker run --name Marketplace-Web -p 5035:80 -e MSSQL_CONNECTION_STRING="Server=localhost;Database=database;User Id=user;Password=password;" -e ADMIN_STEAMID="YOUR_STEAMID" restoremonarchy/marketplace-web
```