# Comments 
+ Errors at CREATE TABLE unielwin_target_final_CT.`diff(course0)_CT` like unielwin_target_db.`local_CT`;
as Table 'unielwin_target_db.local_CT' doesn't exist.
+ ToDo : local_CT tables
# Calls
+ Creates Target Database by invoking the method `runMakeTargetSetup()` in [MakeTargetSetup](https://github.com/sfu-cl-lab/FactorBase/wiki/MakeTargetSetup)
+ Read configuration file for TestWrapper
+ Preprocessing 
  * Drop the `mult` column in `@database@_BN.*_cp` tables
  * Remap the `rnid` with `orig_rnid`
+ Stores each functor in an ArrayList of strings (as returned by method [GetFunctors()](https://github.com/sfu-cl-lab/FactorBase/wiki/GetFunctors()) )
+ Creates new schema and connects to following databases :
  * @database@_target_final_CT
  * @database@_target_final
+ For each functor, 
  * Calls:
     * [ProcessTargetParent()](https://github.com/sfu-cl-lab/FactorBase/wiki/ProcessTargetParent())
     * [ProcessTargetChildren()]()
  * Extends the final_CT tables for each functorId with all possible values by invoking [Extend_Final_CT()]() <!-- Run time reported -->
  * Removes the not applicable ones by Computing the Frequency [Update_CT()](https://github.com/sfu-cl-lab/FactorBase/wiki/Update_CT())<!-- Run time reported --> 
  * Calls [createSubFinal2_zqian()]()
  * Calls [createFinal3_zqian()]()
  * ~! [ToDo for Performance Analysis]()
  * Cleanup for next functor by dropping tables 
    * 1Nodes  
    * 2Nodes  
    * RNodes