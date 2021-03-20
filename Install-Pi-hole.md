Install on a Raspberry 4 B

## Install Docker:
```
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker pi
```

Log out/in
```
docker version
docker ps
```

## Configure network
sudo vim /etc/network/interfaces.d

Bottom of /etc/dhcpcd.conf 
```
static domain_name_servers=208.67.222.222 208.67.220.220
```

## Install Docker
```bash
curl -fsSL get.docker.com -o get-docker.sh && sh get-docker.sh
sudo usermod -aG docker pi
sudo apt install docker-compose
docker-compose up --detach
```

## Docker config
```bash
cd ~
mkdir pi-hole
cd pi-hole/
wget https://gist.githubusercontent.com/philipf/af1951f5692e8d8d43d0fb3486fe8f08/raw/73f9b093a2eb3fb1c58e4e886dbdec194a0d309b/docker-compose.yml -O docker-compose.yml

```

## Docker-compose file
```yaml
# More info at https://github.com/pi-hole/docker-pi-hole/ and https://docs.pi-hole.net/
services:
  pihole:
    container_name: pihole
    image: pihole/pihole:latest
    ports:
      - "53:53/tcp"
      - "53:53/udp"
      - "67:67/udp"
      - "80:80/tcp"
      - "443:443/tcp"
    environment:
      TZ: 'Pacific/Auckland'
      WEBPASSWORD: '<secure-password-here>'
    # Volumes store your data between container upgrades
    volumes:
      - './etc-pihole/:/etc/pihole/'
      - './etc-dnsmasq.d/:/etc/dnsmasq.d/'
    # Recommended but not required (DHCP needs NET_ADMIN)
    #   https://github.com/pi-hole/docker-pi-hole#note-on-capabilities
    cap_add:
      - NET_ADMIN
    restart: unless-stopped
```
