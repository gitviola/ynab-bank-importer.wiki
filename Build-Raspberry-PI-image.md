Notes for myself

```sh
sudo ifconfig eth0 mtu 1500 # somehow needed for the network to work properly
```

```sh
docker build -f Dockerfile.rpi .
docker tag %%ID%% schurig/ynab-bank-importer:latest-rpi # remember to replace the %%ID%%
docker push schurig/ynab-bank-importer:latest-rpi
```