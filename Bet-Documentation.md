# Introduction

This portion of the documentation will give an overview of game mechanics, all driven by [Bet](https://github.com/chips-blockchain/bet).  Documentation covering blockchain implementation will be limited in this section, and will instead be covered in [CHIPS Documentation](https://github.com/who-biz/bet/wiki/CHIPS-Documentation).

# Glossary Terms

**CHIPS** - game token and the name of the poker project

**DCV** - Deck Creating Vendor, the Dealer node

**BVV** - Blinding Value Vendor, the component that helps securely shuffle the deck

**Cashier** - Trusted nodes in the network that are chosen by the community.  Future plans may include decentralized cashier registration.

# What Problems Does the Pangea Protocol Solve?

Decentralized card games are one of the most difficult challenges in the crypto world. Until PANGEA, this problem has remained unsolved. The critical technology for this protocol is divided between: card deck handling, and funds handling.  Each will be described independently.

## Deck Tampering
In card games, ensuring that the deck has not been tampered with is of paramount importance. To achieve this, PANGEA uses a method similar to coin shuffle. All game participants are involved in this process and if just one single player is honest, then the deck is properly shuffled.

## Protocol Speed and Bandwidth Usage
The problem with the other known methods for [Mental Poker](https://people.csail.mit.edu/rivest/ShamirRivestAdleman-MentalPoker.pdf) protocols are that they require excessive of bandwidth, and are time-intensive. PANGEA achieves a sufficient speed by using a single _curve25519_ field multiply, for the vast majority of its encryption and decryption functions. This also greatly reduces bandwidth consumption.

## Recovering from Player Disconnection
The final major problem is recovering from a player disconnection. All players are involved in the shuffling and decryption process. Therefore, if any player disconnects, there is no way to decrypt any more cards. For this reason, a backup method for deck recovery is necessary.

In this event, we also need to verify that the correct deck was recovered. This can be done by making a commitment to the deck's pubkeys before game initialization. [Shamir's Shared Secret](https://www.cs.tau.ac.il/~bchor/Shamir.html) is used to distribute shards to all players in game. Then, as a group `M-of-N`, the players are able to reconstruct any (or all) player's cards. Play can then continue, albeit at a slower pace.

Each hand (re)distributes the total funds (in CHIPS) according to the result of each game. Under normal conditions, the majority of players sign an M-of-N multisignature transaction to release the funds at the conclusion of a table. However, if more than N-M players refuse to sign, there are two major problems. First, funds are distributed incorrectly. Secondly, and even worse, funds are stuck. In the event where more than N-M players end up without any CHIPS, they have no financial incentive to stay online to approve the M-of-N multisignature transaction.

One way to mitigate this is to have an M-of-N transaction signed after each round, limiting unaccounted results to a single game. Various situations may result in all players (except the winner) disconnecting prior the game's end. Financial self-interest and players' frustration at losing a game, among other factors, can motivate this outcome. As such, relying on the losing players to approve a payout is unacceptable. By recording each turn on the blockchain and enforcing blockchain-based payouts, some of this risk can be mitigated effectively.
