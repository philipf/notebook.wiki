
`jupyter/tensorflow-notebook`

```
docker run -t jupyter -p 8888:8888 jupyter/tensorflow-notebook
```

```
docker run -t jupyter --rm -p 8888:8888 -v "$PWD":/home/jovyan/work jupyter/tensorflow-notebook
```


docker exec -it -u root jupyter /bin/bash


## Install .NET kernel

```bash
wget https://packages.microsoft.com/config/ubuntu/19.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb

sudo apt-get update
sudo apt-get install apt-transport-https
sudo apt-get update
sudo apt-get install dotnet-sdk-3.1

dotnet tool install --global dotnet-try

dotnet try jupyter install

PATH=$PATH:/home/jovyan/.dotnet/tools

dotnet try jupyter install

```

## Confirm installation
```bash
jupyter kernelspec list
```

Should show
```bash
root@eb831e1afe4a:~# jupyter kernelspec list
Available kernels:
  .net-csharp    /home/jovyan/.local/share/jupyter/kernels/.net-csharp
  .net-fsharp    /home/jovyan/.local/share/jupyter/kernels/.net-fsharp
  python3        /opt/conda/share/jupyter/kernels/python3
```