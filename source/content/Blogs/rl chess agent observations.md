---
title: "From Random Moves to Forced Mates: Building an RL Chess Agent"
date: 2026-10-07
tags:
  - Reinforcement_Learning
  - MCTS
---
I began this project in December 2023, hoping to build a chess engine from scratch that works like AlphaZero. I managed to create a board representation, a small value network and half of a Monte Carlo Tree Search. Then I left it alone for almost two years. In September 2026 I resumed work and finally made the engine play. This post tells what I built and the part I liked most: watching the agent move from random shuffling to calculating threats, grabbing free material and ending games with forced mates.

The code and architecture details are on the [[Projects/rlchessagent|project page]].

## What the agent looks like

The board is stored as a 42 by 8 by 8 array. It contains information about whose turn it is, where every piece is, which squares are under attack, castling rights, en passant rights and the last eight moves of the game. A ten‑layer transformer encoder with about thirty million parameters, sized for my RTX 3080, looks at the 64 squares as tokens and sends the data to two heads. The policy head scores all 4,672 moves. The value head gives one number from minus one to one that tells how good the position is for the side that's to move.

For every move, the engine runs 400 Monte Carlo Tree Search simulations, using the two heads to guide the search, then chooses the move that was visited the most. Training happens in two steps. First, the network is supervised‑pre‑trained on grandmaster games from the KingBase2019 dataset. Second, the network learns through self‑play reinforcement learning. When seven or fewer pieces remain, a classic alpha‑beta solver takes over from the network.

None of this was part of the plan. I added each feature after watching the agent play and spotting where it needed improvement.

## Stage 1: Random moves and a network that couldn't see

The first version that ran all the way from start to finish made only random moves, which is normal when the weights are not trained. After a few games against it, I noticed a bigger problem: the agent had no idea about long‑range threats. The network was built from a stack of 2‑D convolution layers. A bishop on a1 pointing to h8 would be invisible to a convolution unless enough layers were stacked to cover the board.

So I swapped the backbone for a transformer. With self‑attention, every square can look at every square within one layer, so the a1–h8 diagonal is as simple to see as two adjacent squares. I also let the policy and value heads share that backbone, like AlphaZero, instead of training two separate networks.

## Stage 2: Giving it a head start

I had planned to train from self‑play. The problem is that the reward in chess is very sparse: the only signal is +1, -1 or 0 at the end of the game. Two random players can play thousands of games without ever reaching a checkmate, so the network would almost never learn what a win looks like. AlphaZero solved this with thousands of TPUs. I only have one GPU.

So I first pre‑trained on human games. KingBase contains millions of grandmaster moves. Training the policy head to predict those moves (and the value head to predict the winner) teaches the network about development, king safety and normal opening play before self‑play starts. I discovered a problem later. KingBase files are sorted by opening code and feeding them in order caused the network to learn one opening system, then forget it once the next file was loaded. Randomly sampling from a 100,000‑position buffer solved the issue.

## Stage 3: Learning to calculate

With a better network, the agent began to make threats, which revealed another problem. It would play a threatening move, the opponent would block, the agent would retreat and then it would play the same threat again and again. The value estimates also fluctuated wildly: the same position could score 0.93 on one move and -0.72 two moves later.

Three causes explained this. First, the search did not know about repetition, so returning to an earlier position seemed like a new chance instead of a draw. Second, the network had no memory. I rebuilt the search tree from a FEN string every turn, which erased the move history and left the history planes in the input permanently zero. Third, the search was too shallow, using 30 to 50 simulations per move, so it could not look beyond the immediate threat and find a real plan.

Now every tree node holds a copy of the board, including the move stack, so threefold repetition and the fifty‑move rule are detected correctly and the budget is set to 400 simulations per move. The loops vanished. The deeper search also allowed the agent to tell a one‑move threat that gets parried apart from a plan that actually leads somewhere. This was the first time the agent looked as if it was calculating.

## Stage 4: The bugs that were hiding everything

Even then, the agent was learning far more slowly than it should have. I examined every file line by line and discovered eight separate problems, some of which meant that parts of the training had never worked at all. Four of them mattered most:

- The policy was trained with mean squared error against a one‑hot target. Of the 4672 outputs, 4671 are pushed toward zero and only one toward one, so the correct move's signal is drowned out and the network settles on near‑zero everywhere, which amounts to a uniform random policy. Switching to cross‑entropy was the single biggest improvement in the project; suddenly the network could learn which move to play.

- The value signs were inverted in checkmate positions. The side that got mated received a positive value, so the agent was literally being taught to lose.

- The history was still empty, for a different reason. I had initialised it with `[np.zeros((4, 64))] * 8`, which in Python creates eight references to one array, not eight arrays. Pushing a frame left seven of the eight slots pointing at the original zeros. It was a one‑line fix with a large effect.

- All four promotion types shared one move index. Promoting to a queen and promoting to a knight looked identical to the network, so the agent could not prefer either.

With those issues fixed, games finally looked like chess through the opening and middlegame.

## Stage 5: Learning to take free material

A reward that only arrives at the end of the game is still slow for the agent to learn from. In self‑play the agent walked past hanging pieces and pawns that reached the seventh rank with a clear path would not promote. So I added small shaping rewards on top of the game result:

- +0.1 for capturing an undefended piece

- +0.05 for moving to a square defended by one of the agent's own pieces

- +0.2 for promoting a pawn, plus another +0.1 if the promotion square is undefended

The total is clamped so the game result still dominates. With a new action encoding that gives the knight, bishop and rook underpromotions their own indices, this is where the agent's play changed: the agent started picking off loose pieces and pushing pawns through to promotion, both things that the agent used to ignore.

## Stage 6: The endgame

One problem remained. In a position like king and rook against a lone king, the value head knew the agent was winning, but the agent could not convert. The agent shuffled the rook around without making any progress toward mate.

That fits what the network is good at. Pattern recognition works well in crowded middlegames, but forcing mate in a sparse endgame can take fifteen exact moves and a sense that the position looks good will not find them.

So when seven or fewer pieces remain, the engine hands over to a deterministic negamax search with alpha‑beta pruning and iterative deepening. It tries captures of the most valuable piece by the least valuable attacker first and its evaluation rewards driving the losing king to the edge and advancing passed pawns. A transposition table keyed by Zobrist hashes stores positions the agent has already evaluated, which matters because the same endgame positions keep appearing through different move orders; without the cache, deep searches cost too much. The other key piece is mate‑distance scoring. If mate in two and mate in twenty both score as a win, the search has no reason to prefer the faster one and starts wandering again, so a mate scores as "win minus depth" and the shortest route wins.

This was the most satisfying change to watch. When the solver takes over, `[SOLVER]` appears in the logs. The agent goes from aimless shuffling to clean mating sequences.

## A sample game

A game between two versions of the agent, one trained for 300,000 episodes and one trained for 700,000:

![[pics/Projects/lichess-game-Tq6OQwwC-white.gif|322]]\
White - 300000 episodes\
Black - 700000 episodes

## Looking back

Every fix started when I watched a chess game and wondered why the agent had made a silly move. The loops of repetition made me realize I was missing history; the ignored captures showed me a sparse reward; and the aimless rook exposed the limits of the neural network in the endgame. The result is a hybrid: a network that judges the opening and middlegame and a plain search that relies on calculation rather than intuition.