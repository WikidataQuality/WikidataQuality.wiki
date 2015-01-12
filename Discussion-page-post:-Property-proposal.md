Since it is now possible to create statements on properties, it is possible to define constraints that are far easier to maintain than templates. To be able to find constraint violations and create the violation reports, one has to be able to tell the constraints from the other statements on properties.

Therefore, the constraints should be defined in a specific way. We see two different kinds of constraints. Constraints that link between properties and constraints that don't.


For '''constraints that do link between properties''', like {{tl|Constraint:Inverse}} or {{tl|Constraint:Symmetric}}, one needs a different approach. Here, we should define new properties.

''For example:
{{P|361}}:
: {{P|1696}} {{P|527}}''

In order to recognize it as a constraint property, it should have a statement which says {{P|1647}} 'Constraint' where 'Constraint' is an abstract property that is only used for recognizing properties as constraints.

''{(P1696)}:
: {{P|1647}} 'Constraint' ''


The '''constraints that don't link between properties''' should simply be defined as {{P|31}} 'xyz property', where 'xyz property' should be an item with a statement {{P|279}} 'Constraint'.
This would be applicable for constraints like {{tl|Constraint:Single value}}, {{tl|Constraint:Unique value}} etc. It would mean that we need multiple items, each of which can be recognized as a constraint item because it is a subclass of the abstract constraint-class.
 
''One example:
{{P|345}} 
: {{P|31}} 'Unique value property'
: {{P|31}} 'Single value property'

'Unique value property'
: {{P|279}} 'Constraint'

'Single value property'
: {{P|279}} 'Constraint' ''


(Possibly, one could unify it so that both kinds of constraints get recognized via a {{P|279}} or {{P|1647}} instead of distinguishing between them, but maybe this is a bit more intuitive.)

This would lay the foundations to migrate the constraints from templates to statements on properties (as discussed above and below) and enable us to create special pages in order to try to find constraint violations.


----


Here is (in a bit more detail) what we think we need in order to implement those new constraints:

As described, some can be mapped more or less directly to '''new properties'''. These are our suggestions:
{| class="wikitable sortable"
! class="unsortable" | Proposed Property !! Type !! class="unsortable" | Constraint is currently represented by
|-
| Min date || {{datatype|date}} || "min" property of {{tl|Constraint:Range}}<ref name="Problems with Diff within range">Please note that it is not possible to model {{tl|Constraint:Diff within range}} like that, because it is neccessary to provide two pieces of information: firstly the other property, the value of which differs from this property's value, and secondly the minimum or maximum allowed difference. We would hence need to use a complex datatype, whereas we can only use either {{datatype|property}} or {{datatype|date}}/{{datatype|quantity}}. This applies to max and min as well as to date and quantity. </ref>
|-
| Max date || {{datatype|date}} || "max" property of {{tl|Constraint:Range}}
|-
| Min quantity || {{datatype|quantity}} || "min" property of {{tl|Constraint:Range}}
|-
| Max quantity || {{datatype|quantity}} || "max" property of {{tl|Constraint:Range}}
|-
| Pattern || {{datatype|string}} || "pattern" property of {{tl|Constraint:Format}}
|-
| {{P|1696}} || {{datatype|property}} || {{tl|Constraint:Inverse}}<ref name="Inverse expresses Symmetric">We think that modeling a property as inverse to itself is also a suitable way to express that it is symmetric.</ref>
|-
| Type || {{datatype|item}} || {{tl|Constraint:Type}}
|-
| Value type || {{datatype|item}} || {{tl|Constraint:Value type}}<br />{{tl|Constraint:One of}}<ref name="Value type vs One of">It appears that most - if not all - {{tl|Constraint:One of}} constraints can be expressed more elegantly using {{tl|Constraint:Value type}}.</ref><ref name="Target required claim">Moreover, {{tl|Constraint:Value type}} seems to be generalized by {{tl|Constraint:Target required claim}}, which unfortunately is not so easy to model. The reason is the same as for {{tl|Constraint:Range}}: We need two values - a property and another value in this case.</ref>
|-
| Implies || {{datatype|property}} || {{tl|Constraint:Item}}
|-
| Forbids || {{datatype|property}} || {{tl|Constraint:Conflicts with}}
|-
|}

<references />


Some other constraints can be modeled as {{P|31}} a specific class<ref name="Using Instance of">You might ask: Why don't we just model them as properties on properties, e.g. in a way that an identifier has a property 'Unique value'? The answer simply is, that a property can only have a property in the context of a statement, which means that a value has to be assigned to it. Lacking a data type 'void', all we can do is making the detour and expressing this as 'instance of' the respective class item.</ref>. That is, we may also need '''new items''' to be introduced.

As can be seen above, some have already been created: {{Q|18647515}}, {{Q|18647518}}, {{Q|18647519}}, {{Q|18647520}}, {{Q|18647521}}, {{Q|18647522}}<br />
These are our proposals:

{| class="wikitable"
! Proposed Item !! Constraint is currently represented by
|-
| Single value property || {{tl|Constraint:Single value}}
|-
| Unique value property || {{tl|Constraint:Unique value}}
|-
| Multi value property || {{tl|Constraint:Multi value}}
|-
| {{Q|18647518}} || {{tl|Constraint:Symmetric}}
|-
|}

<references />


It also turns out that there are constraints that can not be mapped by this approach. Here is a list:
* {{tl|Constraint:Diff within range}}, two values are needed: min/max {{datatype|time}}/{{datatype|quantity}} and the other property {{datatype|property}}
* {{tl|Constraint:Target required claim}}, two values are needed: property {{datatype|property}} and some value

Additionally, there are some constraints that we ignored so far. These are the following:
* {{tl|Constraint:Bad value}}, missing template, is not used any more (as of Dec 2014)
* {{tl|Constraint:Commons link}}, is not enforced by [[User:KrBot|KrBot]] (as of Nov 2014)
* {{tl|Constraint:Existing file}} and {{tl|Constraint:Existing category}} as they were replaced by {{tl|Constraint:Commons link}}
* {{tl|Constraint:Self link}}, missing template, is not used (as of Dec 2014)
* {{tl|Constraint:Taxon}}, only consists of a set of other constraints
* {{tl|Constraint:Qualifier}} and {{tl|Constraint:Qualifiers}}, both are not enforced by [[User:KrBot|KrBot]] (as of Nov 2014)

--~~~~