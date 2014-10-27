# First ideas

## Adding new references
To figure out our next steps we asked ourselves what the difficulty in adding resources is.  
(We would like to remark that we are not the user-group and the problems might lay in completely different directions.)  
We identified the constant adding of items needed as values for the reference as one major problem.  
But while we are not able to autocomplete the record of a book just by its title and the aid of external databases, the item has to be created by the editor.  
We thought of simplifying the process by adding a "create item" drop-down list box that leads to a menu that contains the different types of sources (book, newspaper article, databases, ...).

<img src="https://github.com/WikidataQuality/WikidataQuality/blob/master/images/mockup_01.png" alt="suggestions" height="100"> <img src="https://github.com/WikidataQuality/WikidataQuality/blob/master/images/mockup_02.png" alt=""create item" box" height="100">

Selecting one triggers a partly predefined pop-up or something similar that already contains the at least demanded properties (e.g. a book is an instance of book and requires a title and an author).

<img src="https://github.com/WikidataQuality/WikidataQuality/blob/master/images/mockup_03.png" alt="menu" height="200"> <img src="https://github.com/WikidataQuality/WikidataQuality/blob/master/images/mockup_04.png" alt="pop-up" height="200">

## Hints while editing statements
To get users to add references when editing statements, a short notice can be shown, that informs the users about the importance of sources in wikidata. In some cases sources are not required (see [help page](http://www.wikidata.org/wiki/Help:Sources#When_to_source_a_statement)). Then this notice must not be displayed.

As wikipedia is not a source, another notice can be shown, if a users tries to add a wikipedia page as a reference of a statement. As an alternate source the references of the wikipedia entry can be listed so that the user can choose one of those.

## Make use of contraints
Some properties have contraints, which can be used to add sources to statements. To demonstarte this, the symmteric contraint is used as an example in the following. <br/>
If two items refer to each other by a symmetric property, but only one of them has a reference for that, this reference can be used for the second item, too. The user could be asked, if the reference should be taken for the second item, too.

The other existing contraints of wikipedia have to be checked for applicability of the concept. 

## Import references from external sources
There might be a suitable tool for creating references from PDFs, websites etc. that might be used for our purpose.  
In case of Wikipedia mentioned as a reference, it might be possible to provide the references in the regarding article as potentially suitable references as suggestions for the editor.