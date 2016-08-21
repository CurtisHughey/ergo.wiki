Welcome to the ergo wiki!  Will give an actual explanation of what's going on in the program, but for now here's a todo list that I'm working on, in no particular order:

* Test the AMAF/RAVE implementation.  Probably only will have a noticeable difference when we include patterns
* Make multi-threading better (condition variables?).  At any rate, the effect will be better when we do heuristics
* Add undo move for KGS
* Add cleanup for KGS
* Add time control handling for KGS
* Add some heuristics to prioritize certain moves in MCTS (implement patterns)
* Pondering (running simulations while opponent thinks)
* Using the move tree from previous moves
* Neural network
* Make the hash value updated through xor's, rather than completely recalculated
* Send living/dead stones at end of KGS match
* Use faster log approximation function in calcReward
* Have the board struct contain much more info e.g. liberties
* Make uct.c/h comprehensible.  In part, pass config further into functions (have to resolve bestChild respect/atRoot stuff)
* Add graphing to chart performance with different thread counts

If one of these look interesting to tackle on your own, feel free to contact me!