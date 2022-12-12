![chips_logo_bluebg](https://user-images.githubusercontent.com/37732338/207048489-faf8af6e-026c-4af2-a117-1fccd4f6d585.png)

# Welcome to the Wiki for Bet and CHIPS!
This wiki is a work in progress, and will be updated periodically throughout design phase of the new `chips` blockchain, which leverages VerusCoin's PBaaS (Public Blockchain as a Service) technology.

## Introduction
Bet is an implementation of the Pangea protocol.  It serves as an engine behind card-based games and records game state to a blockchain, in order to arrive at consensus between: players, dealers, and cashiers.

Pangea is a decentralized protocol for emulating card games. Pangea uses cryptographic tools to ensure fair games and provides schemes for secure deck-shuffling, face-up/face-down card orientations, and more, using _curve25519_.  Originally, Pangea Poker used lightning network for payment channels as block times were too slow for turn-based game development.  Chips new PBaaS-based chain has 10 second blocks, and therefore dependency on LN has been removed.

## Relevant Repositories

[Bet - Implementation in C of Pangea Protocol](https://github.com/chips-blockchain/bet)

[Chips - Underlying blockchain based on VerusCoin](https://github.com/chips-blockchain/chips)

[Pangea Poker GUI - Reference implementation frontend for Pangea Poker](https://github.com/chips-blockchain/pangea-poker)

## Documentation

[Bet](https://github.com/who-biz/bet/wiki/Bet-Documentation)

[CHIPS](https://github.com/who-biz/bet/wiki/CHIPS-Documentation)
