[Source Code](https://github.com/sfu-cl-lab/FactorBase/blob/master/src/lattice/LatticeGenerator.java)

# Method generate()

## Input 
Connection: con to `_BN` database

## Output 
Integer: max number of members

## Calls 
1. [readFirstSets()]() read first sest from RFunctors
2. [init()]() init createdSet + truncate tables + add first sets to db
3. [generateTree()]() generate lattice tree
 
## Called at
In BayesBaseCT_SortMerge.buildCT()
after transfer.sql
before metadata_2.sql (deprecated) 
i.e. functorNode.sql, contingencyTables.sql, bayesNetLearnin.sql


