# Run node (based on test network)

Run in new window
```
screen -S daemon
cd /wd
./lotus daemon --genesis=devgen.car --bootstrap=false
```

Return to main window
```
CTRL+A
CTRL+D
screen -ls Query all running windows
screen -r Window name Restoring window
```
```
./lotus net connect /ip4/15.197.182.242/tcp/35569/p2p/12D3KooWRQwkeyMhpZKKfJ1gUcCP184P6YM5nhvRZKobsgA5vy1P
```

# Create a wallet

```
./lotus wallet new bls
```
Get wallet address

# Request pledged coins
[Get test coins](https://hose.worlddb.io/)

# Run Miner

```
./lotus-miner init --owner=<Wallet address> --sector-size=512MiB --no-local-storage --nosync
```
Get miner id  
Run in new window
```
screen -S miner
cd /wd
./lotus-miner run --nosync
```


# Set package temporary directory and seal to final storage directory

```
cd /
mkdir lotus
cd lotus
mkdir s1
mkdir s2
cd /wd
./lotus-miner storage attach --init --seal ~/lotus/s1
./lotus-miner storage attach --init --store /lotus/s2
```

# Send file request
```
./lotus client import File
./lotus client deal File id Miner id 0.0000001 518400
./lotus client list-deals
```