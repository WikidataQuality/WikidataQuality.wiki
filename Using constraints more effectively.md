### Goals:
* show constraint violations directly at statement in order to give the users a reason to resolve the violations
* reduce the number of constraint violations per item

### Requirements:
As a user visiting an item's page, I want 
* to see possible constraint violations indicated by an icon showing the heavyness of the violation to estimate the qualtity of the information
As an editor of an item, I want 
* to edit a highlighted violation immediately
As a system administrator, I want
* to have a list of the statements of an item which saves the constraint violations effective (regarding insert/delete https://www.wikidata.org/wiki/Wikidata:Property_proposal/Property_metadata)

### Problems:
* Who should see the warnings? --> Overloaded sites and correctness of data is questionable
  --> firstly just show them to **users** that are **logged in** 
* Just clicking "Fix it" or "Ignore it" could lead to misuse
  --> make editing not too easy
* where to save constraint violations?
  * better not in the item, not very performant for queries like "show me all violations on this property"
  * in item and in table -> too many updates
  * so save in table --> pretty good performance although it would have to be called often (for design ask Daniel)  
    --> doing it right!

### Mockups:
* highlighting constraint violation
  https://github.com/WikidataQuality/WikidataQuality/blob/master/images/early_mockups/highlighting_constraint_violation_severeness.png
* dealing with highlighted constraint violation
  https://github.com/WikidataQuality/WikidataQuality/blob/master/images/early_mockups/highlighting_constraint_violations_edit.png

### Data Model
https://github.com/WikidataQuality/WikidataQuality/wiki/Constraint-Violation-Data-Model