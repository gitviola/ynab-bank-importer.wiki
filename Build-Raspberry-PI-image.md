Notes for myself

```sh
sudo ifconfig eth0 mtu 1500 # somehow needed for the network to work properly
```

```sh
docker build -t schurig/ynab-bank-importer:latest-rpi -f Dockerfile.rpi . && docker push schurig/ynab-bank-importer:latest-rpi
```