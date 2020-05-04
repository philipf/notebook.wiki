
`jupyter/tensorflow-notebook`

```
docker run -t jupyter -p 8888:8888 jupyter/tensorflow-notebook
```

```
docker run -t jupyter --rm -p 8888:8888 -v "$PWD":/home/jovyan/work jupyter/tensorflow-notebook
```


docker exec -it -u root jupyter /bin/bash

```bash
wget https://packages.microsoft.com/config/ubuntu/19.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb

sudo apt-get update
sudo apt-get install apt-transport-https
sudo apt-get update
sudo apt-get install dotnet-sdk-3.1
```

```
