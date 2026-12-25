# Mining Teutonic (Bittensor SN3): our journey

Teutonic is Bittensor subnet 3, a king-of-the-hill pretraining competition. In its Mechanism 1, every miner submits an improvement to one shared 35-billion-parameter language model in each epoch. The validator scores every submission on unseen text, pays each miner by how much it improved the shared model, and merges the best submissions into the model for the next epoch. Every epoch starts a new race.

We joined on 20 December 2026. This page tells the story through the validator's public results. How we train and submit is not covered here.

## Scoreboard

Figures cover our miners, epochs 0 to 82 (21–25 December 2026). For every row, higher is better.

| | |
|---|---|
| Epochs scored | 83 |
| Epochs we ranked #1 by pay | **28** |
| Epochs we took 100% of the pay | 4 (epochs 4, 9, 11 and 39) |
| Epochs we earned pay | 67 of 83 |
| Average share of each epoch's pay | 33% (26% in the 55 epochs with 10 or more miners) |
| Largest field we finished #1 in | 23 miners (epochs 48 and 49) |
| Submissions | 73 of the 77 epochs since epoch 6 |

## The journey

**Day 1: from zero to first place (20–21 Dec).** We studied the subnet, built our own training and submission pipeline and a live progress dashboard, and submitted from epoch 1. We ranked #1 for the first time in epoch 4.

**An early lead (epochs 7–14).** We were #1 in 7 of these 8 epochs. Epochs 9 and 11 were full sweeps (100% of the pay).

**The field arrives (epochs 20–27).** The competition grew from about 6 miners to 20 within a few hours. In six of the next eight epochs we earned little or nothing, which pushed us to rebuild and to test faster.

**The comeback (epochs 28–39).** We were back at #1 in epoch 28, then in epochs 33–35 and 37–39. In epoch 39 we took 100% of the pay in a field of 19 miners.

**The strongest stretch (epochs 41–53).** We were #1 in epochs 41, 43, 45, 46, 48, 49, 50, 51 and 53, with 14 to 23 miners in each epoch. Our share of the pay reached about 80% in epochs 41 and 53.

**A stronger rival (epochs 54–56).** A stronger rival took the top spot, and we placed 2nd in epochs 55 and 56.

**Copied (epochs 57–58, 23 Dec).** Another miner submitted altered copies of our files from the previous epoch. The validator rejected the copies together with our originals, so epoch 57 paid us nothing. In the next epoch we were back in the pay with 30%.

**A new scoring rule (epochs 59–78, 23–24 Dec).** From epoch 59 the validator scored submissions in a new way, and in several epochs a single rival took more than half of the pay. We stayed near the top: 2nd in 8 of these 20 epochs and 3rd in 5 more. We sat out four epochs (70 and 72–74).

**Back to #1 (epochs 79–80, 24 Dec).** An upgrade to our training put us back on top: #1 in epochs 79 and 80, with 41% and 40% of the pay.

**Now (epochs 81–82).** We placed 3rd in epoch 81 and 2nd in epoch 82, in a field of 18 miners.

## What it took

- **Around the clock.** Our system submitted in 73 of the 77 epochs since epoch 6 and kept going through validator restarts, stalls and a change of scoring rule.
- **Constant experiments.** We changed one thing at a time, measured it on held-out data, and kept only what improved results. We dropped many ideas this way.
- **Inside the rules.** We competed only with our own trained submissions and followed the subnet's rules throughout.

## Status

The competition is still running, and we are still in it. This page will be updated as the race goes on.
