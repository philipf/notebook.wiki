
`jupyter/tensorflow-notebook`

```
docker run -p 8888:8888 jupyter/tensorflow-notebook
```

```
docker run --rm -p 8888:8888 -v "$PWD":/home/jovyan/work jupyter/tensorflow-notebook
```


docker exec -it -u root eb8 /bin/bash