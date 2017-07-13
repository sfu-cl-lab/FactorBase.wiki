[Source Code](https://github.com/sfu-cl-lab/FactorBase/blob/master/src/lattice/short_rnid_LatticeGenerator.java)

# Method generate()

## Input 
Connection: con to `_BN` database

## Output 
Integer: max number of members

## Called at
In BayesBaseCT_SortMerge.buildCT()
after transfer.sql
before metadata_2.sql (deprecated) 
i.e. functorNode.sql, contingencyTables.sql, bayesNetLearnin.sql

