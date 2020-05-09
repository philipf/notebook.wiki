# Web Protege

## Installation instructions for Web Protege using Docker on Windows

1. Create YAML file

```yaml
version: '3'                                           
                                                       
services:                                              
  wpmongo:                                             
    container_name: wpmongo                            
    image: mongo:4.1-bionic                            
    volumes:                                           
      - mongodata:/data/db                             
      - mongocfg:/data/configdb                        
  webprotege:                                          
    container_name: webprotege                         
    image: protegeproject/webprotege                   
    restart: "no"                                      
    environment:                                       
      - webprotege.mongodb.host=wpmongo                
    ports:                                             
      - 5000:8080                                      
    depends_on:                                        
      - wpmongo                                        
                                                       
volumes:                                               
  mongodata:                                           
  mongocfg:                                            
volumes:
  mongodata:
  mongocfg:
```

Note local volumes are created.  I am running this on Windows and cannot mount to Windows drives because MongoDB doesn't support it.

2. Run

```bash
docker-compose up -d
```

Confirm that it is running:

`docker ps`

```
CONTAINER ID        IMAGE                       COMMAND                  CREATED             STATUS              PORTS                    NAMES
bd87afd066dd        protegeproject/webprotege   "catalina.sh run"        2 minutes ago       Up 2 minutes        0.0.0.0:5000->8080/tcp   webprotege
307aa726001f        mongo:4.1-bionic            "docker-entrypoint.s…"   2 minutes ago       Up 2 minutes        27017/tcp                wpmongo
```
3. Create admin user

```bash
docker exec -it webprotege /bin/bash -c "java -jar /webprotege-cli.jar create-admin-account"
```

4. Navigate to settings

http://localhost:5000/#application/settings

### Sample OWL

http://protege.stanford.edu/ontologies/pizza/pizza.owl

### OWL primer 
https://www.w3.org/TR/owl2-primer/