### 1st step
Download and start Linux application using compiled binaries.
```
wget https://localcoin.is/sources/witness-wallet_linuxbin_v1.tar.gz
tar -xvf witness-wallet_linuxbin_v1.tar.gz
cd witness-wallet_linuxbin/witness_node
```
### 2nd step
Starting the node and witness registration process, read this: http://dev.localcoin.is/en/latest/llc_guide/tutorials/witness_node.html#howto-become-active-witness
но в первой строчке замени код на такой:
```
$ programs/witness_node/witness_node --genesis-json genesis.json -s moscow.localcoin.is:11010 --rpc-endpoint 127.0.0.1:8090
```

### 3rd step
Setup NGINX read this: https://dev.localcoin.is/en/latest/llc_guide/tutorials/distributed-access-hosting.html#install-nginx

### 4th step
install the SSL sertificate https://dev.localcoin.is/en/latest/llc_guide/tutorials/distributed-access-hosting.html#install-letsencrypt

### 5th step
Add SSL to Nginx settings https://dev.localcoin.is/en/latest/llc_guide/tutorials/distributed-access-hosting.html#add-ssl-to-nginx-settings

### 6th step
SSL test https://dev.localcoin.is/en/latest/llc_guide/tutorials/distributed-access-hosting.html#ssl-test



## also recommend reading additional information
https://dev.localcoin.is/en/latest/llc_guide/tutorials/witness-create-xxxx.html
https://dev.localcoin.is/en/latest/llc_guide/tutorials/witness-howto.html
https://dev.localcoin.is/en/latest/llc_guide/tutorials/index.html#witness-full-node-guide
