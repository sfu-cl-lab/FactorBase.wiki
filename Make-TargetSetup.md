# Prerequisites

Assumes that a Bayes net structure has been learned and is stored in @database@_BN.Path_BayesNets .

# Dependencies

1. Calls [Markov Blanket Setup](https://github.com/sfu-cl-lab/FactorBase/wiki/MarkovBlanket) to set up Markov blanket in @database@_BN. There should be tables that list for each node

   + its  parents
   + its childre
   + its spouses (parents of children)

