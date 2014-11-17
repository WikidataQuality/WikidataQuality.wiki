# Transparent error recognition
Detailed Example: sister city --> symmetric (other improvement suggestions on constraint violations [here](https://github.com/WikidataQuality/WikidataQuality/wiki/Constraints)

### While editing
* When adding a totally new sister city:
![adding totally new sister city](https://github.com/WikidataQuality/WikidataQuality/blob/master/images/really_early_mockups/Buxtehude.jpg)
* The user can let us automatically add the symmetric value or first add a reference for it that we would adopt when he has finished

* When you are on a page that has a sister city, but the sister city doesn't reference back or the city is a sister city of itself
![editing a page with missing back-references](https://github.com/WikidataQuality/WikidataQuality/blob/master/images/really_early_mockups/Washington.jpg)
* Paris doesn't reference back --> red exclamation mark
 * user can let us automatically add the the current city as a sister city of the referenced item or ignore the warning or reports us that the warning is unnecessairy
 * same for self-reference: delete, ignore or report

* When you are on a page that is referenced by other pages but doesn't list them itself
![missing cities ](https://github.com/WikidataQuality/WikidataQuality/blob/master/images/really_early_mockups/Paris.jpg) 
* red exclamation mark makes the user aware that there might be a problem
 * popup describes problem and gives the user a dropdown menu to add missing cities
 * when he clicks on one of those cities, he gets back to the familiar adding menue
* alternative to the exclamation mark: a link that says "there are \<a number of\> more possible values" that opens the mentioned menu


***
### Example
See examples/wikidata_paris or [here](http://jonas.keutel.de/WikidataQuality/Paris%20-%20Wikidata.htm)

***
### When beeing on the violation-report-site

* instead of Q61 : Q90 write Washington, D.C. (Q61) : Paris (Q90) so both human and machine can read it
* if clicking on it redirect to the sister-city-part of the page where the red exclamation mark indicated the problem

* 3 constraints are not used anymore!? Template:Constraint:Self_link, Template:Constraint:Bad_value, Template:Constraint:Existing_category

***
### Data Profiling

General idea: If we track some metadata about certain item/properties/…, (like min, max, average, data type) we could build some constraints automatically. They could be checked when someone enters a value, so he gets prompted, when he tries to enter a value that seems to be different* from those that already are in our database.

For Example:

Every property has a DataType. If it is a QuantityValue, one could save the minimum, maximum and average value, maybe also some statistic sugar like variance etc. If there is a significant amount of data, the user gets a warning like “The value you entered is lower than the lowest value/higher than the highest value that someone has entered before. Are you sure about it?” when he tries to enter a value without a reference.

Same idea if the DataType is Item: One could safe, which items get usually entered and compare them to what the user tries to enter. 

As described in the paper "Detecting Errors in Numerical Linked Data using Cross-Checked Outlier Detection" one could try to identify outliers by calculating an average not only over the property "population" for example, but the average on the population of cities, villages, countries, continents etc. to avoid finding "false positives". These results could be written down in a nice human-readible list so that the community might check and validate the results.

Of course there are "natural" outliers. To avoid that these appear on the list of possibly wrong values, we could try to cross-check those values (or even all values) with external data sources like DBpedia, ... 

*What is a different value, an outlier?  
When working on numerical data, we can assume an underlying distribution of the values. This will in many cases be a gaussian distribution, but could also be modelled with a low-degree polynomial (i. e. fitting a smooth curve to the data, that is neither under- nor overfit). Values that differ very much from the distribution are considered outliers.