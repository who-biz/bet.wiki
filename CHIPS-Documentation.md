# Documentation for CHIPS Blockchain

CHIPS is a blockchain with an associated cryptocurrency.  The blockchain is used to record game moves via spending of UTXOs, and embeds game information in an `OP_RETURN` script.  Other relevant data is bucketed using tokens on the `chips` blockchain, such as `poker.chips`.  

Tokenization is entirely arbitrary, and generated tokens are used solely for the purpose of information nesting within different namespaces.  Previously, websockets were used to communicate data between dealers, cashiers, and players.  Instead, this approach allows us to publish information to addresses represented by a VerusID.  Publisher/subscriber-style behavior is emulated using each VerusID's `contentmultimap`, which allows us to publish user-specified data to a given identity.  Other nodes can then fetch this data from the blockchain.



