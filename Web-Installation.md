## With Docker
You can easily install Marketplace-Web on any OS using Docker.
Once you have Docker installed on your server, execute the command:
```sh
docker pull restoremonarchy/marketplace-web
```
This will download the latest of [Marketplace-Web](https://hub.docker.com/r/restoremonarchy/marketplace-web) Docker image, now run it as a container use:


```sh
docker run --name Marketplace-Web -p 5035:80 -e MSSQL_CONNECTION_STRING="Server=restoremonarchy.com;Database=MarketplaceDev;User Id=development;Password=swinka;" -e ADMIN_STEAMID="76561198285897058" restoremonarchy/marketplace-dev
```