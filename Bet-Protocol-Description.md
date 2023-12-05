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

# Card Deck Creation

## Overview of Cryptographic Fundamentals Employed by Bet

Pangea and Bet use [_curve25519_ for high-speed elliptic-curve cryptography](https://cr.yp.to/ecdh.html). Below, you will find a fundamental _curve25519_ operation, which takes (as input) a 256-bit scalar and a compressed field element. Not all 256 values are valid, so a few bits need to be hard-coded:
```
bits256 curve25519(bits256 mysecret,bits256 basepoint)
{
    bits320 bp,x,z;
    mysecret.bytes[0] &= 0xf8, mysecret.bytes[31] &= 0x7f, mysecret.bytes[31] |= 0x40;
    bp = fexpand(basepoint);
    cmult(&x,&z,mysecret,bp);
    return(fcontract(fmul(x,crecip(z))));
}
```
The compressed field element is then expanded, and a complex multiplication is done to create `X` and `Z` values. Finally `X/Z` is calculated by doing a field multiplication between `X` and the reciprocal of `Z`.  This field element is compressed.  

Below is a 32-bit CPU compatible equivalent function, where the basepoint is hard-coded to the generator `{ 9, 0, 0, 0, 0, 0, 0, 0 }`.  From this operation, a public key results, generated from private key `a`:
```
bits256 xoverz_donna(bits256 a)
{
    limb x[10],zmone[10],z[10],bp[10],out[11]; bits256 result,basepoint;
    memset(basepoint.bytes,0,sizeof(basepoint)), basepoint.bytes[0] = 9;
    fexpand32(bp,basepoint.bytes);
    cmult32(x,z,a.bytes,bp);
    crecip32(zmone,z);
    fmul32(out,x,zmone);
    fcontract32(result.bytes,out);
    return(result);
}
```
The key mathematical aspect utilized by `bet` is that a _curve25519_ public key is based on a field division of the two parts of the complex number: `X/Z`.  It is assumed that calculating the reverse is mathematically hard (i.e. going from the value of `X/Z` to find the individual `X` and `Z` elements requires a lot of brute force, or a quantum computer).  As _curve25519_ encryption is based upon the same assumption, it is likely valid. PANGEA makes a further assumption that `Z/X` is equally mathematically hard. 

A simple proof that this is true follows:

If calculating `Z/X` is not mathematically hard, we could simply calculate the reciprocal of `X/Z` to find `Z/X` and solve for _curve25519_ private keys. Since the reciprocal that converts between `X/Z` and `Z/X` does not make these reverse _curve25519_ calculations mathematically easier, it follows that the `Z/X` form should possess the same security.

We also know that a _curve25519_ shared secret provides a secure way for two independent keypairs to communicate with each other:
```
curve25519(privA,pubB) == curve25519(privB,pubA)
 
X/Z.privA*pubB == X/Z.privB*pubA
```
PANGEA designates specifically chosen keypairs as cards.  Additionally, it requires that the second byte of the private key is the card index 0 to 51. To create a deck, we need 52 private keys.  These private keys are defined such that no two keys/cards have the same second byte (located at offset 1).

Players are also designated by their public keys (which should be a session based keypair). This allows encoding each card, for each player. Essentially, each "card" is a vector of field elements with a special property such that: _only the designated player can decode the private key to determine second byte's value (card identity)_.

Fundamentally, card encryption is a field multiplication between data and a standard _curve25519_ shared secret:
```
bits256 cards777_initcrypt(bits256 data,bits256 privkey,bits256 pubkey,int32_t invert)
{
    bits256 hash;
    hash = curve25519_shared(privkey,pubkey);
    if ( invert != 0 )
        hash = crecip_donna(hash);
    return(fmul_donna(data,hash));
}
```
The creator of the deck will thus generate a set of vectors, such that: all card index values `[0,51]` are present _once, and only once_.  All cards are field element vectors, such that the corresponding player can decode the vector element and determine the value of the second byte.
```
cards777_initcrypt(privkey,privkey,playerpubs[j],0);
```
Player `j` can therefore determine a specific card's face value, by iterating through each card's public key (known to all) until finding one it can properly decode:
```
for (i=0; i<numcards; i++)
{
    cardpriv = cards777_initcrypt(cipher,playerpriv,cardpubs[i],1);
    checkpub = curve25519(cardpriv,curve25519_basepoint9());
    if ( bits256_cmp(checkpub,cardpubs[i]) == 0 )
        return(cardpriv);
}
```

The function `cards777_initcrypt` is called with the inverse flag so that `Z/X` is used in the field multiplication. This cancels out the `X/Z` reciprocal, resulting in the given card's private key. Only the public key for the matching card would generate a proper public key from the reverse calculated card private key.

## Additional Considerations and Requirements in Deck Creation

Above we have covered all tools needed to create and validate the cards for gameplay.  However, we must also ensure that we are re-creating the proper deck (and not a different one), since all values are encrypted.

### Deck Commitment, Backup, and Restoration

To ensure restoration of the proper deck, a commitment value or `sha256` hash of the full deck is necessary. A commitment is used in this scheme, as the probability of a separate deck existing with the correct properties (while also having the same field product of all cards) is quite low and based on hardness of discrete log problem.

In order to prevent the deck creator from being able to decode any of the cards, layered encryption and rounds of card shuffling must be present.  Additionally, any player that manages to acquire a record of the raw deck would be able to fully decode all cards.  To prevent this scenario, a blinding value is created from a high-entropy field element.  This high-entropy field element is then multiplied into each card vector element.

This raw deck will be encoded with an `M-of-N` Shamir's secret for each of the players. Since it has been shown that all players are able to decode any card vector in its raw form... each card's ability to be reconstructed from the `M-of-N` Shamir's secret shards is sufficient to allow `M-of-N` reconstruction of any card. This assumes we have knowledge of how the original deck was shuffled.

It is possible that the deck creator falsifies the `M-of-N` backup deck, so it is necessary to obtain decks from a financially disinterested source. This source must be negatively incentivized against creation of a faulty deck. Additionally, these negative incentives must outweigh the positive incentives of faulty deck creation.  Inability to reconstruct a deck from the backup is a failure of a secondary mode; therefore, it is not something that can be relied upon by a deck creating attacker.  Furthermore, gains from doing so would only be realized by a participant seeking to nullify a specific game's result. If the consequence of a faulty deck is forfeiture of all funds, and liability of this scenario falls onto the deck creator, financial incentive of creating a faulty deck can be treated as having been fully removed. Additionally, a strong financial incentive to create only valid decks is created by the same means.

The other half of the required data to reconstruct a group shuffled deck is the permutation applied by each player. The requirement to obtain valid `M-of-N` data from each player is avoided if the deck creator also adds the blinding values to the `M-of-N` data.

The published deck is essentially the total of facedown cards, combined with the exact shuffling permutation from each player. Without knowing the actual card index encoded in the privkey, any participant received *no benefit* by knowing the original location of a card in the blinded deck.

### Collusion Problem, Impact on Deck Recovery and Mitigation

The possibility of collusion between the deck creator and any specific player, can still taint the security and fairness of a game. In order to remove this, an independent vendor of blinding factors is utilized. These blinding values are put into the `M-of-N` shards and can be reconstructed after a hand is completed, to verify proper usage by all the players.

The node responsible for deck creation is not able to cheat independently, without knowledge of the blinding factors.

The blinding value vendor is not able to cheat independently, without control over the permutation applied by each node. This is strengthened by the fact that blinding vendor is oblivious to which deck is being shuffled.

With knowledge of the entire set of blinding factors assigned to each player, it becomes possible to bruteforce the encrypted values for the entire deck. Therefore, recovery is possible in the event of a single player disconnection. If two players disconnect, bruteforcing is stil possible, but at a dramatically increased computational cost. With current processing capabilities, it is estimated that two player disconnects can be reconstructed. But, disconnection of three players remains prohibitively costly to reconstruct.

In order to minimize the workload at the blockchain level, all nodes will provide `M-of-N` shards for its blinding factors and applied permutations so that the deck can be the decoded from blockchain data. This divides the work required between 1.) the p2p table nodes and 2.) the blockchain. This way, the blockchain only handles fully transparent decks and the p2p table nodes ensure that such data can be reconstructed. This, of course, assumes honest deck creators and blinding value vendors.

## Protocol Description (Deck Shuffling and Card Dealing)

**Step-wise description of protocol:**

1. A fixed number of players, at a given table, provide pubkeys for the deck.
2. Independent deck creating vendor (`DCV`) creates a shuffled deck as specified, along with `M-of-N` shards for backup reconstruction.
3. Independent blinding value vendor (`BVV`) generates high entropy blinding values for each player, along with `M-of-N` shards for backup reconstruction.
4. `player 0` sends encrypted messages to each player for all the blinding values for player 0 (**B0<sub>j</sub>**).
5. Players apply their blinding values and permutations to the deck from step `2`, to arrive at the final shuffled deck that is published. The encrypted values sent to the subsequent node are stored.
6. Dealt cards are taken in sequence from the final shuffled deck and sent to the designated player (or face up for table). In order to support a broadcast to all protocol for table communications, it is necessary to provide one final encryption layer prior to the last player receiving.

### Decrypting Card Values

Each player (excluding the final player) searches the encrypted values it sent to find a matching value and multiplies by the inverse of the blinding value to send to the prior player.

The second to last player will receive an encrypted card that is of the form:

```
B1 * B0 * card vector element
```

When the second player receives this value, the `B0 * card vector element` can be discerned.

### Security & Collusion Considerations

If collusion occurs between the deck creator and the first player, they would collectively be able to decode the card.

To mitigate this, the second player will create a `tweetnacl` encrypted message to the destination player, which holds the value of `B0 * card vector element`. Separately, the destination player will receive from the blinding values vendor an encypted message with all the possible **B0<sub>j</sub>** blinding values. With both of 1.) the `B0 * card vector element`, and 2.) all the possible **B0<sub>j</sub>** values used, the destination node can properly decode the card. No other player is able to.

To analyze the potential impact of all the players knowing the **B0<sub>j</sub>** values for them:

- Only the second player can benefit directly from the knowledge of the **B0<sub>j</sub>** values. Other players are incapable of reversing the `B1` blinding value.
- However, the **B0<sub>j</sub>** disclosed values only contain cards that are dealt to each player. Therefore, the second player has the **B0<sub>j</sub>** values that were applied to its vector elements, but only for their own cards. Decoding solely the `B1 * B0 * card vector element` intended for the player in question gains this player no benefit.

*Section in italics below is hard to understand - ask sg777 for clarification*

- *Face up cards are matter for the destination player to be all players, or for efficiency, the first player can simply disclose the decrypted card to the table. The constraints of the privkey second byte and its pubkey known is sufficient to be able to know it is valid when the deck is fully reconstructed. To prevent such cheating, either all faceup cards should be sent to all players and/or any payouts be after the deck is reconstructed and its checksum/hash value verified.*

### Potential Extension of Protocol to Other Games

Card decks created with this protocol contain two important properties for security and deck integrity: 1.) decks are shuffled by all players, and 2.) player disconnection allows for deck recovery.

The encoding method used in our protocol allows random "card" values of `[0, 255]`, by extension of the privkey bytes, to an arbitrarily large number.  Computational cost is linear with respect to the range of the "card" index values.

As a result, the same method can be used to emulate the following games/scenarios:

1. A multi-deck blackjack chute can be group shuffled.
2. Roullette is a straightforward 37 value deck with everything "faceup".
3. All dice based games can be emulated with "decks of power of 6 values", based on how many dice (i.e. `6*6 = 36` for two dice, `6*6*6*6*6 = 7776` for five dice).
4. A <a href="https://wizardofodds.com/games/slots/appendix/5/">21 bell slot machine can be emulated</a> with a `20*20*20 = 8000` sized deck.
5. A "guess the number" type of game is verifiable by all players, with winner being the player who's guess is numericaly closest.
6. A realtime lotto can be emulated, with a different deck for each numbered "ball".

While the originating context is: Texas Hold'em Poker, with requirements of a standard card deck including: 1.) face-up, 2.) face-down and 3.) table cards, the PANGEA "deck" is a generalized method to have `N` players capable of verifying a random number selected from a predetermined set of known size.  It is, therefore, quite extensible to other uses.