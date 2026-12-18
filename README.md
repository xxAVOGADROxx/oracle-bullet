# Oracle-Bullet

A design for running a Cardano price oracle on top of **Bullet**, a UTxO-native
account-abstraction framework, written while I was an engineer at Charli3 (2024).

> **Status: design only, not implemented.** This repository holds the
> specification and the slides I presented to the team. There is no code here.

- [`SPEC.md`](SPEC.md): the design, written out as a specification with a threat model.
- [`docs/presentation.pdf`](docs/presentation.pdf): the original 37-slide presentation.

## The idea in one paragraph

A classic Cardano oracle spreads its logic across several validators
(aggregation, node update, settings), and every input UTxO pays to run its own
script. Bullet routes every *spend intention* through one small proxy script and
the **zero-ADA withdrawal trick**: the shared logic runs once, in a stake
validator, instead of once per input. Oracle-Bullet applies that to an oracle.
A consumer signs one intent such as *"give me the ADA/USD price and pay with
C3"*, and a single transaction validates the feed read and the payment together.
Funds live in a **vault UTxO** controlled by a multi-signature datum, and a
**sequential nonce UTxO** makes each signed intent single-use.

## Credits

Bullet is not my work. This design builds on the Bullet framework and its
authors; I only designed the oracle model on top of it.

José Luis Seraquive Cuenca, [github.com/xxAVOGADROxx](https://github.com/xxAVOGADROxx)
