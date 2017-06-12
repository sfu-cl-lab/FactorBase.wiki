# Prerequisites

Assumes that a Bayes net structure has been learned and is stored in @database@_BN.Path_BayesNets .

# Dependencies

1. Calls [Markov Blanket Setup](https://github.com/sfu-cl-lab/FactorBase/wiki/MarkovBlanket) to set up Markov blanket in @database@_BN. 

2. Calls [Make Setup](https://github.com/sfu-cl-lab/FactorBase/wiki/MakeSetup)  to create setup database (i.e., the metadata database). If the metadata database already exists, this can be skipped by specifying the right option in the config file. 

[Does it make sense to create a setup database, because we don't seem to use it?]

3. Transfer metadata from BN database to new target setup database called target_setup using [this script](https://github.com/sfu-cl-lab/FactorBase/blob/master/src/scripts/transfer_to_target.sql).

4. Copy tables and data from databaseName_test to databaseName1. [What would be examples of those?]



