# Mining Prexon (Bittensor SN137): our journey

Prexon is Bittensor subnet 137, a competition to make a large language model write faster. Miners train a small "draft" model that guesses the large model's next words: the better it guesses, the faster the large model produces text. The validator tests each new draft model on thousands of fresh prompts against the reigning champion, and a challenger takes the crown only if it wins by a clear, statistically checked margin. The three most recent champions share the miners' pay: 50%, 35% and 15%.

We joined on 15 December 2026, the day before the subnet's first paid round. This page tells the story through the validator's public results and the subnet's pay history on the Bittensor chain. How we train our models is not covered here. All times are UTC.

## Scoreboard

| | |
|---|---|
| Crowns won | **3**: rounds 2, 10 and 12 |
| First paid winner on the subnet | Yes (16 December 2026, round 2) |
| Largest share of the miners' pay | **85%**, with 1st and 2nd place at once (18 December 2026) |
| Paid places held | From 18 to 20 December 2026 |

## The journey

**Day 1 (15–16 December).** We built our training pipeline and live dashboards on the first day. A model from our team won round 2 and became the first model ever paid on the subnet, taking all of the miners' pay until the next round.

**Our crown (18 December).** Our model won round 10 by 2.03% over the reigning champion and kept the crown through round 11.

**Beating ourselves (18 December).** Round 12 went to another of our models, which beat our own champion by 1.89%. With first and second place, we took 85% of the miners' pay.

**A base for others (18–20 December).** In round 14 an outside miner took the crown with a model fine-tuned from our champion, whose weights are public under the subnet's rules. Our two models stayed in the paid places until 20 December.

**A near miss (19 December).** Our next model beat the champion by 1.72% in its round, but the margin did not clear the subnet's statistical bar.

## What it took

- **Speed from day one.** Our pipeline, dashboards and first submissions were ready within the subnet's first day.
- **Measured decisions.** Every model was checked against the current champion on held-out prompts before we submitted it.
- **Following every rule change.** The scoring changed several times in the first week, and we rebuilt our checks to match each time.
- **Inside the rules.** We competed only with our own models and followed the subnet's rules throughout.

## Status

We paused our training servers on 19 December and are preparing our next step.
