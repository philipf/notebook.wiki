## Configure network
sudo vim /etc/network/interfaces.d
cat /etc/resolv.conf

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
curl https://gist.githubusercontent.com/philipf/af1951f5692e8d8d43d0fb3486fe8f08/raw/315be77c408ba5efe96c4d45059fa14d04b730c0/docker-compose.yml -O docker-compose.yml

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
