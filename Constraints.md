Since it is now possible to create statements on properties, it is possible to move the constraints from the talk pages directly to the properties. To be able to find constraint violoations and create the violation reports, one has to recognize the constraints beside the other statements on properties. 

Therefore, the constraints should be defined in a specific way. We see two different kinds of constraints. Constraints, that link between properties and constraints that don't.

For the constraints that don't link between properties one should simply define it via 'instance of' 'xyz constraint', where 'xyz constraint should be an item with a statement 'subclass of' 'constraint'.  
This would be applicable for constraints like single value, unique value etc. It would mean, that we need multiple items that can be recognized as constraint items because they are subclasses of the abstract constraint-class. 
One example:
{{P|345}} 
: 'instance of' 'unique value constraint'
: 'instance of' 'single value constraint'

Unique value constraint (Q1987654321)
: 'subclass of' 'constraint'

Single value constraint (Q1987654322)
: 'subclass of' 'constraint'

For constraints that link between properties, like inverse or symmetric, one needs a different approach. Here, we should define new properties. For example:
{{P|361}}:
: 'inverse of' 'has part'

In order to recognize it as a constraint property, it should have a statement which says 'subproperty of' 'constraint' where constraint is a abstract property that is only used for recognizing properties as constraints.

{(P1696)}:
: 'subproperty of' 'constraint'

(Possibly, one could unify it so that both kinds of constraints get recognized via a 'subclass of' or 'subproperty of' instead of distinguis between them, but maybe this is a bit more intuitive.)

This would lay the foundations to migrate the constraints from templates to statements on properties (as discussed above and below) while enable us to create special pages in order to try to find constraint violations.

## Values

### Single value
... property generally contains a single value.
* 403 properties with constraint "Single value"
* Violation Example: date of birth - Violations count: 6668; Jesus Christ has two dates (-0002, -0007) instead of one
* improve that if a date is deprecated there is no violation anymore

### Unique value
... property should contain an unique value, usually used for identifiers.
* 381 properties with constraints on "Value constraints"
* Example: "Paris city digital code" has to have an unique value

### Bad value
_(missing template -- might not be used anymore)_

... the given value is not suitable or rather not accurate enough.
* 2 properties with constraints on "Bad value"
* Example: The date of birth of Gottfried Sellius is 1704 which is considered not accurate enough

### Multi value
... a property generally contains two or more values.
* 3 properties with constraints on "multi value"
* Example: "The Matrix" has "cast member" with values "Laurence Fishburne", "Keanu Reeves", "Carrie-Anne Moss", ...

### Range
... values should be in the range from {{{min}}} to {{{max}}}. (Works only with _time_ and _number_.)
* 63 properties with constraints on "Range"
* Example: Publication date values should be in the range from 1753 to current time.
* Most violations: Gini coefficient should be in range from 0 to 1 - 11 violations
* Violation example: Gini coefficient of the United States of America is +47.7

### Diff within range
... differences  to the {{{base property}}}'s value should be in the range from {{{min}}} to {{{max}}}. (Works only with _time_ and _number_.)
* 2 properties with constraints on "Diff within range"
* Example: The difference in the date of dissolution and the date of foundation or creation should be in the range from 0 to 2000.

## Relations between items

### One of
... One of {{{values}}}: value must be one of the specified items.
* 62 properties with constraints on "One of"
* Example: Country must be one of Afghanistan, Albania, Algeria, ..., Zimbabwe, ...
* Most violations: Country of citizenship must be one of ... - 17071 violations
* Violation Example: Franz Kafka has country of citizenship Austria-Hungary, which is no possible value

### Symmetric
... symmetric property: items linked with this property by item A should also have this property with item A as value.
* 13 properties with constraint "Symmetric"
* Violation Example: sister city - Violations count: 4586; Paris is sister city of Rome, Rome should be sister city of Paris

### Inverse
... if item A has property C with value item B, then item B should also have property D with value item A.
* 33 properties with constraints on "inverse"
* Example: "Plato" has "student of" with value "Socrates" => "Socrates" has "student" with value "Plato"
* Example: "South America" has "part of" with value "Earth" => "Earth" has "has part" with value "South America"

### Self link
_(missing template)_

... an item's property references itself.
* Most violations: Country - 192 violations
* Violation example: Norway has a property Country with value Norway

## Dependencies between items

### Item
... allows to check if items using a given property also use other properties. "Items with this property should also have item X as property."
* 314 properties with constraints on "item"
* Example: items with "date of birth" should also have "place of birth"

### Type
... an item that uses a property with a constraint on "Type" has to be "instance of" or "subclass of" of a specific type.
* 624 properties with constraints on "Type"
* Example:  when an item has "ticker symbol" it must contain property "instance of" that has to be "company" or "subclass of" company

### Value type
... an item that is value of property with constraint on "Value type" has to be "instance of" or "subclass of" a specific type
* 624 properties with constraints on "Type" (same category as "Type")
* Example: "founder" has to be "instance of" "person" or "subclass of" "person" or subclass thereof

### Conflicts with
... this property must not be used with listed properties and values.
* 37 properties with constraints on "Conflicts with"
* Example: Country conflicts with Instance of : human and Wikimedia disambiguation page

### Target required claim
... target items should have specified statement:  If item A has this property with value item B, item B is required to have specified statement.
* 83 properties with constraint "Target required claim"
* Violation Example: place of birth - Violations count: 14766; Target items of "place of birth" should have a statement with "country"; Barack Obama has place of birth Kapiolani Medical Center for Women and Children which isn't a country

## Technical Constraints

### Format
... value must be in the specified format (regular expression) and must not include leading or trailing whitespaces, non printable characters, %20 mark, etc.
* 377 properties with constrains on "Format"
* Example: ISBN-13 values have to be in the correct format

### Existing file
... value must be a well-formed name of an existing file (no underscores instead of spaces, no leading or trailing spaces, don't include full path of Commons, ...).
* 25 properties with constraints on "Existing Type"
* Example: references file have to exist

### Existing category
_(missing template)_

... value must be an existing Wikidata category.
* 1 property with constraint on "Existing category" (Commons category)
* Example: referenced Commons categories have to exist