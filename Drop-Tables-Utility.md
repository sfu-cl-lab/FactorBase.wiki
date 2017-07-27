Utility function for dropping auxilliary tables

+ Inputs: Connection con,String dbname,ArrayList<String> tablenames
+ Output: Drop all tables from `dbname` _except_ for those listed in `tablenames`