# Common
1. If a skill-record is added to an employee, the employee will not be permitted to update the same of the skill. If he thinks that the current skill that is added is supposed to be modified to another skill - Example: Java to PHP, then he should remove Java record and add a PHP record rather than updating Java to PHP. He can only update the details of other columns of the record except the primary key column.
Applicable to similar situations.

Technical Issue: Since SkillId is used as Primary Key.
# Employee Education:
1. Data format: 
Description: Self explainatory
Levels: Server Side, Front End
2. Minimum 3 education records:
Description: One for SSC, One for +2, one for Under-Grad. Additional are optional.
Levels: Server side, Front End
3. Education Period overlap:
Description: The education periods should never overlap
Levels: Server side, Front End
4. Percentage:
Description: 70 for Percentage, 7.00 for CGPA
Levels: Server Side, Front End

# Employee Previous Employment History
1. Each record should be uniquely identifiable with Company and Start Date.
Note: Start Date is included as part of Primary Key since an employee can have multiple employment periods at one company
