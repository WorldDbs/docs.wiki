#enterroottable of Contents

`cd /root`

#Download the installation environment script （If there is a mount disk, please mount it firstsetting/datatable of Contents）

`wget https://worlddbs.s3.amazonaws.com/script.sh`

#Set environment script permissions

`chmod +x script.sh`

#Execute environment script Wait for the installation to complete

`./script.sh`
 
#Download and compile the miner file package

`wget https://worlddbs.s3.amazonaws.com/runlotus.sh`
 
#Set script permissions

`chmod +x runlotus.sh`
 
#Execute script Generate wallet address Waiting for block synchronization

`./runlotus.sh`
 
#Go to the faucet to get test coins

[Faucet address](https://www1.worlddb.io/mobile/index.html#/faucetAddress)

#Query whether the test currency has arrived

`./lotus wallet list`
 
#Download the miner running script after receipt

`wget https://worlddbs.s3.amazonaws.com/runminer.sh`
 
#Set script permissions

`chmod +x runminer.sh`
 
#Execute miner run script

`./runminer.sh [Wallet address]`
 
#After successfully running the miner script enterlotustable of Contents Download the automatic packaging script

`cd lotus
wget https://worlddbs.s3.amazonaws.com/deal.sh`
 
#Set package script permissions

`chmod +x deal.sh`
 
#Import file to get fileCID

`./lotus client import hanzawa0.mp4`

#Get the miner number

`./lotus-miner info`
 
#Get the fileCID And miner number Execute automatic packaging script （Please calculate the size of the hard disk space before filling in the number of cycles）

`nohup ./deal.sh [CID] [Miner id] 0.0000001 [Number of cycles]`
 
#View retrieval order

`./lotus-miner retrieval-deals list`
 
#View storage order

`./lotus-miner storage-deals list`
 
#ViewdealList

`./lotus client list-deals`
 
#View node connection

`./lotus net peers`
 
#View synchronization status

`./lotus sync status`
 
#Viewworker

`./lotus-miner sealing workers`
 
 
#View synchronization time

`./lotus-miner sectors list --fast --seal-time`
 
#View sector

`./lotus-miner storage list`
 
#Viewtokenwithendpoint

`./lotus-miner auth api-info --perm admin`
 
#Miner withdrawal

`./lotus-miner actor withdraw Amount`