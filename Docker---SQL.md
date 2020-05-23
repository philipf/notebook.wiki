
## SQL Server 2017 
Run in background with no mounted volumes

```bash
sudo docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=<YourStrong@Passw0rd>" \
   -p 1433:1433 --name sql1 \
   -d \
   mcr.microsoft.com/mssql/server:2017-latest
```