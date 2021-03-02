
## Install Octoprint
```bash
cd ~
mkdir octoprint
cd octoprint/
touch docker-compose.yml
```

## Compose file
```yaml
version: '2.4'

services:
  octoprint:
    image: philipf/octoprint
    restart: unless-stopped
    ports:
      - 88:80
    devices:
      - /dev/ttyUSB0:/dev/ttyUSB0
    #  - /dev/video0:/dev/video0
    volumes:
     - octoprint:/octoprint
    # uncomment the lines below to ensure camera streaming is enabled when
    # you add a video device
    environment:
      TZ: 'Pacific/Auckland'
    #  - ENABLE_MJPG_STREAMER=true

  ####
  # uncomment if you wish to edit the configuration files of octoprint
  # refer to docs on configuration editing for more information
  ####

  #config-editor:
  #  image: linuxserver/code-server
  #  ports:
  #    - 8443:8443
  #  depends_on:
  #    - octoprint
  #  restart: unless-stopped
  #  environment:
  #    - PUID=0
  #    - GUID=0
  #    - TZ=America/Chicago
  #  volumes:
  #    - octoprint:/octoprint

volumes:
  octoprint:
```

## Run
```
docker pull philipf/octoprint
docker-compose up -d
```