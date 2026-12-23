# Mining NOVA (Bittensor SN68) with our own algorithm, DPEX-DJA

NOVA is Bittensor subnet 68, run by Metanova Labs: an open drug-discovery competition. Miners search a vast space of candidate molecules for ones predicted to bind strongly to a target protein while binding weakly to proteins they should avoid. Submissions stay sealed until a round closes; then the validator scores them, and the round's best submission takes the miners' pay.

For NOVA we designed and published our own search algorithm, **DPEX-DJA**, and mined with it. All times are UTC.

## DPEX-DJA: a new search algorithm

DPEX-DJA (Dual-Population EXchange with Discrete Jaya) is a hybrid metaheuristic for discrete search problems. We published it on 27 February 2026: [Aldiendix/nova-first](https://github.com/Aldiendix/nova-first) (algorithm description in [DPEX_DJA_algorithm.md](https://github.com/Aldiendix/nova-first/blob/main/DPEX_DJA_algorithm.md)).

- **Two populations, two jobs.** Population A explores the whole search space with a discrete version of the Jaya rule: every candidate moves toward the best solution found so far and away from the worst. Population B refines promising solutions with tabu-guided local search, which keeps it from circling back to places it has just visited.
- **Regular exchange.** At fixed intervals the best solutions from A replace the weakest solutions in B. B refines what A discovers, and both populations stay diverse.
- **Problem-independent.** The method needs only a way to score a solution and a way to make a small change to it. Beyond molecule search, we have also tested it on classic graph problems such as graph coloring.

## Results on NOVA

| | |
|---|---|
| DPEX-DJA published | 27 February 2026 |
| First NOVA round win | **1 March 2026**, two days after publishing the algorithm |
| Our miners on NOVA | Up to 9 at once (March–April 2026) |

Our NOVA miners went live at the end of February 2026 and ran DPEX-DJA. On 1 March 2026 one of them won a round and took that round's miners' pay. In NOVA only one miner wins each round, and many miners compete in every round.

## Status

We are no longer mining NOVA. DPEX-DJA remains our general-purpose optimizer, and we keep developing it.
