We are currently working on three different ideas to improve the data quality on Wikidata.

# Transparent error recognition

_Noticing errors at editing time and giving the user advice on how to avoid them by checking constraints and suggesting solutions to violations._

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



# Adding references
_Making it easier to enter new references, giving recommendations on how to reference a source and checking if a reference is necessary._

## Problems
* Missing references
  * Referenced item does not yet exist
  * User enters common knowledge - no specific source
* Wikipedia used as reference

## Solutions
* Ask / force the user to enter a reference when editing a property
* Suggest the references named in the Wikipedia article (if Wikipedia is used as a source)
* Search for other references (web crawl?)
* Check correctness/plausibility of given references by looking them up (like in search engine results)

***

## Adding new references
To figure out our next steps we asked ourselves what the difficulty in adding resources is.  
(We would like to remark that we are not the user-group and the problems might lay in completely different directions.)  
We identified the constant adding of items needed as values for the reference as one major problem.  
But while we are not able to autocomplete the record of a book just by its title and the aid of external databases, the item has to be created by the editor.  
We thought of simplifying the process by adding a "create item" drop-down list box that leads to a menu that contains the different types of sources (book, newspaper article, databases, ...).

<img src="https://github.com/WikidataQuality/WikidataQuality/blob/master/images/really_early_mockups/mockup_01.png" alt="suggestions" height="100"> <img src="https://github.com/WikidataQuality/WikidataQuality/blob/master/images/really_early_mockups/mockup_02.png" alt=""create item" box" height="100">

Selecting one triggers a partly predefined pop-up or something similar that already contains the at least demanded properties (e.g. a book is an instance of book and requires a title and an author).

<img src="https://github.com/WikidataQuality/WikidataQuality/blob/master/images/really_early_mockups/mockup_03.png" alt="menu" height="200"> <img src="https://github.com/WikidataQuality/WikidataQuality/blob/master/images/really_early_mockups/mockup_04.png" alt="pop-up" height="200">

## Hints while editing statements
To get users to add references when editing statements, a short notice can be shown, that informs the users about the importance of sources in Wikidata. In some cases sources are not required (see [help page](http://www.wikidata.org/wiki/Help:Sources#When_to_source_a_statement)). Then this notice must not be displayed.

As _Wikipedia is not a source_, another notice can be shown, if a users tries to add a Wikipedia page as a reference of a statement. As an alternate source the references of the Wikipedia entry can be listed so that the user can choose one of those.

## Making use of constraints
Some properties have constraints, which can be used to add sources to statements. To demonstrate this, the symmteric constraint is used as an example in the following. <br/>
If two items refer to each other by a symmetric property, but only one of them has a reference for that, this reference can be used for the second item, too. The user could be asked, if the reference should be taken for the second item, too.

The other existing constraints of Wikipedia have to be checked for applicability of the concept. 

## Importing references from external sources
There might be a suitable tool for creating references from PDFs, websites etc. that might be used for our purpose.  
In case of Wikipedia mentioned as a reference, it might be possible to provide the references in the regarding article as potentially suitable references as suggestions for the editor.



# Validation based on external data

_Using all kinds of external sources (i. e. web-accessible, open databases) to validate the data, test its plausibility and check the references._
_Note: Since we want to focus mainly on the data within Wikidata, we have agreed on postponing this idea temporarily._

## Problems:
* Different values (e.g. population), which makes them harder to verify
* Difficult to develop an overall solution for validation
  * It's possible to search for a single value, but not for all alternative values that might be correct (endless possibilities)

## Solutions:
* There is lots of (semi-structured) open data available on the web
  * specific subsets (like film) could be compared with other databases (IMDb)
* Search for other references (search engine results)
* Validate plausibility (like size of a planet, or few value possibilities like gender by web search)

***

Note: _Since we want to focus mainly on the data within Wikidata, we have agreed on postponing this idea temporarily._