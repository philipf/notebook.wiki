# Installation

Shortened from here: 
https://blog.setapp.pl/sonarqube_introduction

## Docker

1. Run with docker on port 9090
```bash
docker run -d --name sonarqube -p 9090:9000 sonarqube:community
```

2. Navigate to

http://localhost:9090
Login with user `admin` and password `admin`


3. Generate token

http://localhost:9090/account/security/
Copy token for later use.

```bash
alias sq='docker exec -u root sonarqube'

sq apt update
sq apt install wget
sq wget https://packages.microsoft.com/config/ubuntu/19.10/packages-microsoft-prod.deb -O packages-microsoft-prod.deb 
sq dpkg -i packages-microsoft-prod.deb

sq apt-get update -y
sq apt-get install apt-transport-https  -y
sq apt-get update -y
sq apt-get install dotnet-sdk-3.1 -y
```


