##What we want to achieve by storing constraint violations

* being able to show visitors of a page that there are constraint violations (highlight them)

* having a place where we manage constraint violations

  * automatically adding new violations found by bots

  * manually adding new violations found by humans (?)

  * checking if violations still subsist ("graylist" ?)

  * checking if a violation occurs/is resolved when something is edited

  * removing violations if the conflicts have been resolved

* maintaining a "whitelist" for intentional violations

##Where and how to store constraint violations in order to be able to use them for transparent error recognition and to maintain them
store in ...
* statement on property (as qualifier ??)
* additional table

###Data Model in Item Structure
```
<item>    
   <name />    
   <statement/claim>  
      <property />
      <value>  
         ...  
      </value>  
      <violation>  
          <constraint = "..."/>  
          <value>  
             ...  
          </value>  
      </violation>  
      <violation>  
         ...  
      </violation> 
   </statement/claim>  
</item>
```

###Data Model in an Additional Table


##Difficulty of Checking Constraint Violations

* Single value  
--> should be possible to check in real-time: if one tries to enter a statement with this constraint, one can see how many values there are

* Unique value  
--> difficult to maintain; one would need to go through every item with this property to find violations

* Bad value  
--> should be possible, but maybe irrelevant since it isn't used at all

* Multi value  
--> should be possible to check in real-time: if one tries to enter a statement with this constraint, one can see how many values there are

* Range  
--> should be possible to check in real-time

* Diff within range  
--> should be possible to check in real-time

* One of  
--> should be possible to check in real-time

* Symmetric  
--> a bit more complicated: one has to run a simple query against the database (should be possible...)  
--> difficulty in maintainance: if someone deletes a statement, the opposite part has to get updated; if someone deletes an item, one has to check it for every statement

* Inverse  
--> very similar to symmetric, but one has to pay attention to the fact that different properties are involved 

* Self link  
--> should be possible

* Item
--> should be possible
--> if someone enters one property with this constraint, he should get advice to enter the other property as well

* Type  
--> very difficult to maintain since there could be a violation if someone changes something in the "subclass-chain" --> maybe don't highlight them   
--> possible to check when user enters value

* Value type  
--> very difficult to maintain since there could be a violation if someone changes something in the "subclass-chain" --> maybe don't highlight them   
--> possible to check when user enters value

* Conflicts with  
--> similar to "one of" --> should be possible

* Target required claim  
--> should be possible

* Format  
--> should be possible

* Existing file  
--> should be possible

* Existing category  
--> should be possible