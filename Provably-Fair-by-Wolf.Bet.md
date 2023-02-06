## Fairness

Wolf.bet uses a cryptographic provably fair algorithm which allows users to check and analyze the legitimacy of every bet and confirm they are not manipulated. Our random numbers are generated through the use of two seeds (a server seed and a client seed) and nonce number.

## Server seed

After registration user is provided with an encrypted hash of that generated server seed. We provide you the hashed server seed to ensure that it cannot be changed by casino provider and that the player cannot calculate result beforehand. To verify your previous bets you have to reveal the server seed from its hashed version by generating new server seed in "Session" menu.

## Client seed

The client seed is used to ensure the player also has influence on the randomness of the bets results. Player is free to change their client seed anytime to create a new chain of random upcoming results. This ensures the player has absolute control over the generation of the result.

## Nonce

The nonce is simply a number that increments every new bet and it is reset back while the server seed is changed. This value allows to create a completely new result each time, without having to generate a new client seed and server seed.