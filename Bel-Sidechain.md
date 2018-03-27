Welcome to the bel-sidechain wiki!

### Sidechain (dapps)

Dapps are blockchain-based applications which operate on their own custom sidechain. All dapps has its own private sidechain. Dapps sidechain is managed by 101 (master delegates) master nodes. Dapps sidechain runs in master node as another process. Mainchain and sidechain communicate with each other through a listener called a sandbox.

### How it works

Sidechain runs in master node. One master node can have multiple sidechain. Forgers of sidechain is decided by sidechain owner. Every genesis blog of sidechain contains the list of delegates who will generate the blocks. Forgers of sidechain can be changed at any given point. Transfer coin from mainchain to sidechain can be done through the deposit transaction type. The transferred coin is converted into BEL token in sidechain with saving amount. We can create multiple tokens and decide the ratio of a new token with BEL token. Tokens can be transferred from one address to another inside sidechain. When any block generated in mainchain and the generator exists in sidechain, the block will sync in sidechain. All the unconfirmed transactions exist in transaction pool. When new block comes in sidechain, it gets the all unconfirmed transaction and verifies them. If all is good (all transactions are valid) ,all transaction will added into the block and broadcast to the other connected peers. First all peers validate the block and block generator’s turn. If the block is invalid, peers rejected the blog. If block is valid, peers process to validate the transactions of the block. If all is good, peers accept the block and updated into DB. If peers found any invalid transaction, the peer rejected the block. Sidechain never generates the blocks, only mainchain generates. Sidechain takes the only block’s signature, height, id, generator, timestamp. And with these details sidechain makes own block object and added the transactions. Sidechain needs mainchain’s block height to sync the blocks in case of crash when sidechain runs on single node. The block height is very useful when sidechain validates delegates and blocks (by block height, sidechain gets the round (tern) of delegates and validate with the current delegate). Sidechain transactions exists only in sidechain network. Sidechain doesn’t provide any rewards for the block because no blocks are generated in sidechain. Forgers only get the transaction fee as rewards.


### Merged-mining

Sidechain follows merged mining concept to mine the blocks. Merged mining allows the miner to mine multiple blocks with the same hash. A miner of mainchain can mine the block in sidechain with same hash (The hash that minier mines in mainchain. So miner can mine in multiple sidechains by same block hash). For more details go through https://bitcoin.stackexchange.com/questions/273/how-does-merged-mining-work  



### Why need sidechain?

Sidechain is useful for the many purposes. Here are the some

There are too many transactions happen in mainchain. Sidechain can helps to decrease the server load of mainchain if some transactions happen in sidechain.
 Lets an organization wants to hide the transaction from the public network, sidechain can be used there.
Creating tokens and selling them.

There are three types of transaction in sidechain (I’m not considering sidechain creation transaction here).
### Deposit (outside-transfer)
### In-transfer
### Withdraw

### Deposit
Deposit, a special type of transaction, is used to send fund from mainchain to sidechain (All funds transferred from sidechain owners accounts). In the case of a deposit, this special transaction is broadcast from the mainchain to the dapp's sidechain. Where a new transaction (outside-transfer), along with a reference to the mainchain's transaction id, is saved to dapp's sidechain, preventing double-spending attacks. To prevent any theft of these funds, Belrium provides the option of using a multi-signature account. Which for openly sourced sidechain is highly recommended, as it requires all signees to a sign any withdrawal requests before they can be authorized.

### In-transfer

In-transfer transaction type is used for all transactions that happen inside sidechain. 
It is used to transfer token from one account to other inside sidechain.
Note: in-transfer transaction exists inside sidechain. It will not sync in mainchain.

### Withdraw
Withdraw is used to get fund back from sidechain to mainchain.

### Security
Public blockchain has two types of transactions for securing the account. one is Second passphrase (Second passphrase is used to secure an account) and other is Multisignature (Second passphrase is used to secure an organization account where multiple accounts are connected. If any transaction happens on this account, it needs approval from other connected account. If the transaction didn’t get the approval from other accounts, it will become invalid.) account.


   	
### Second passphrase
There is an additional layer of security for the user. Using a specific class of transaction, the user can register a second passphrase that is associated with the key pair. This relationship requires that all subsequent transactions to be signed using the second passphrase in order to be considered valid.
  Note: A account must have the second passphrase to prevent any theft of private key.
### Multisignature
Belrium supports multisignature accounts as another security system for users requiring even greater security. A multisignature account is an account that requires multiple signers to submit signature transactions. Any user may enable multisignature on their account by issuing a special transaction and the require minimum amount of signatures required to confirm a transaction as valid. It is then mandated in the blockchain that any transactions originating from this account must be signed by a minimum quorum of associated accounts before any transaction from the account may be processed.
   The multisignature account is very useful for sidechain owner. Sidechain owner must have a Multisignature account.
### Dapp password
In config file of a master node, there is an option to set the dapps password. This password will ask while installing, launching and uninstalling dapps. So without a password, no one can install/launch/uninstall dapps.

### Why need mainchain’s delegates?
Mainchain is managed by top trusted (101) delegates. So it is secure to have same miners on sidechain because they are trusted.

### In case Sidechain needs own miners (Sidechain has mining capability)
Sidechain has no miners. It is possible that sidechain has own miners as mainchain have. There are many logics need to change for the sidechain miners. 
Here are some modules that need to be implemented.

### Round
Every delegate has a slot to mine the block and in every round, the slot of the delegate is changed. If any active delegate missed his slot, the next delegate in the slot generates two blocks (one for missed delegate and one for himself). 
Here are some calculation need to be done in every round.
Calculate delegate round
Calculate round fee and distribute to every round delegate
Calculate round reward and distribute to every round delegate

### Voting
Delegate rank is decided by the average of the vote and weight of voters. One user can vote to the 33 delegate in one transaction. 
Here is some operation is required for the vote.
Rank the delegate by the vote
Vote to delegate
Remove vote from the delegate
  Voting functionality can be removed if sidechain has the static delegates. But it will become a centralized system. Because application has the fix delegates who can mine the blocks.
### Block Rewards
Block generator gets a fixed amount of coin per block if successfully generated and accepted by the system. The block reward decreases over the lifetime of the network (Rewards are categorized by the milestones).
Here are some operation is required for the
Get the reward according to the block height (milestones)
Update the reward to the block generator

These functionality required if sidechain mines blocks.




