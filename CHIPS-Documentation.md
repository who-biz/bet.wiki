# Introduction
<img src="https://github.com/who-biz/bet/assets/37732338/9b6de9db-9b32-4c92-8f25-84912b9130f7" width="380" height="265">
<img src="https://github.com/who-biz/bet/assets/37732338/eed39f47-8648-451d-baaa-256e951349a0" width="450" height="265">

### History of CHIPS Blockchain

**[CHIPS](https://chips.cash)** is a blockchain with an associated cryptocurrency.  Historically speaking, CHIPS was originally based on a Bitcoin backend (0.16.0, later migrated to v21.0) and planned to use the Lightning Network (LN) for recording moves in card games.

We will only cover Poker in the documentation included here.

When CHIPS was based on Bitcoin, the blockchain was used to record game moves via spending of UTXOs, and embedding of gamestate information into an `OP_RETURN` script.  Some of this functionality has been preserved for ease of integration with existing `bet` logic. However, much has also changed since the decision was made to migrate to a [VerusCoin (VRSC)](https://verus.io) PBaaS blockchain.

### Future of CHIPS on VRSC

Migration to a PBaaS chain on VRSC (`chips10sec`) has enabled us to entirely drop usage of the Lightning Network, and much of the prior reliance on `OP_RETURN` scripts.  Additionally, VerusIDs and blockchain publishing have removed entirely the need for WebSockets.

Instead, this data is structured and managed using VerusIDs, VDXF (Verus Data Exchange Format), and arbitrary tokens (tied to VerusIDs) that are issued on the `chips10sec` L1 (i.e. `poker.chips10sec`). 

Verus subIDs are issued on these tokens for publishing of cashier, dealer, table, etc information (i.e. `cashiers.poker.chips10sec`, `dealers.poker.chips10sec`, etc).  SubID usage serves the purposes of: 1.) minimizing transaction (ID update) costs, and 2.) representing data in neatly organized namespaces. 

This approach allows us to publish information to addresses represented by a VerusID.  Publisher/subscriber-style behavior is emulated using each VerusID's `contentmultimap`, which allows us to publish user-specified data to a given identity, and for others to fetch it from the blockchain (or even mempool).

## Page/Topic Navigation
  * **[ID Creation & Usage](https://github.com/who-biz/bet/wiki/ID-Creation-and-Usage)**
  * **[VDXF Keys, IDs, and Data Structuring](https://github.com/who-biz/bet/wiki/VDXF-Keys,-IDs,-and-Data-Structuring)**
  * **[Player Joining & Tables](https://github.com/who-biz/bet/wiki/Player-Joining-&-Tables)**

