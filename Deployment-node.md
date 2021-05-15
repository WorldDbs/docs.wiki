# Installation


```
cd /
wget https://github.com/WorldDbs/Lotus/releases/download/v0.1.0/wd-master.zip
apt install unzip -y
unzip wd-master.zip
chmod -R 777 wd
cd wd
```

# Environment variable configuration

```
source $HOME/.cargo/env
export RUSTFLAGS="-C target-cpu=native -g"
```

# Optional multi-window
```
apt install screen
```

* Configuration in China
```
export IPFS_GATEWAY=https://proof-parameters.s3.cn-south-1.jdcloud-oss.com/ipfs/
```
* Installed purge data
```
rm -rf ~/.lotus/
rm -rf ~/.lotusminer/
```