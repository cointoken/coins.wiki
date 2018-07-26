= bitcoin
port:8332
rpcport：8332
url: https://bitcoin.org

bitcoind  -conf=/.chaindatas/.bitcoin/bitcoin.conf -datadir=/.chaindatas/.bitcoin  -prune=10000


= bch
port:8336
rpcport:8332
url: https://www.bitcoincash.org

/home/deploy/coins/BUcash-1.3.0.1/bin/bitcoind -port=8336 -conf=/.chaindatas/.bch/bitcoin.conf -datadir=/.chaindatas/.bch -prune=1000


= litecoin
port: 8337
rpcport:8332
url: https://litecoin.org/

litecoind  -port=8337 -conf=/.chaindatas/.litecoin/litecoind.conf -datadir=/.chaindatas/.litecoin


= usdt
port:8338
rpcport:8332
/home/deploy/coins/omnicore/src/omnicored -port=8338 -datadir=/.chaindatas/.omnicoin -conf=/.chaindatas/.omnicoin/omnicoin.conf


= eth
port:30303
rpcport:8545
url: https://www.ethereum.org/

geth --datadir=/.chaindatas/.eth --verbosity 4 --rpc --light --rpcaddr=0.0.0.0 --rpcport=8545 --rpcapi eth,personal,net,web3,db


= etc
port:30304
rpcport:8545
url: https://ethereumclassic.org/

/home/deploy/coins/gceth --datadir=/.chaindatas/.etc --verbosity 4 --rpc --fast --rpcaddr=0.0.0.0 --rpcport=8545 --rpcapi eth,personal,net,web3,db --port 30304  



