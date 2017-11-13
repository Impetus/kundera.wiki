## This is an experimental feature. 

# Ethereum

[Ethereum](https://www.ethereum.org) is a decentralized platform that runs smart contracts: applications that run exactly as programmed without any possibility of downtime, censorship, fraud or third party interference.

These apps run on a custom built blockchain, an enormously powerful shared global infrastructure that can move value around and represent the ownership of property. 

## Problem with querying Ethereum Public data 

It is not possible to perform queries on ethereum public data using various native client. Also there is an overhead of learning new API and writing your own layer. 

# Kundera 

Kundera fetches various blocks' data using **[Web3j](https://github.com/web3j/web3j)** API and create [`Block`](https://github.com/impetus-opensource/Kundera/blob/trunk/src/kundera-ethereum/src/main/java/com/impetus/kundera/blockchain/entities/Block.java) and [`Transaction`](https://github.com/impetus-opensource/Kundera/blob/trunk/src/kundera-ethereum/src/main/java/com/impetus/kundera/blockchain/entities/Transaction.java) objects and persist them via JPA route. Finally your data will be stored in the Kundera supported database of your choice. 

Now you can perform any queries on your favorite database!

Additinally, you can perform JPA queries via Kundera on that database. 

## Supported Databases

Ideally all the databases supported by Kundera can be used to import ethereum blocks. But we have tested - 

- MongoDB
- HBase

Feel free to use any database. Let [us](https://gitter.im/impetus-opensource/Kundera) know if you face any issue in it.


# How to use

- Add 







 