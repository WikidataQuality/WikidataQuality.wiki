# First ideas
## Hints while editing statements
To get users to add references when editing statements, a short notice can be shown, that informs the users about the importance of sources in wikidata. In some cases sources are not required (see [help page](http://www.wikidata.org/wiki/Help:Sources#When_to_source_a_statement)). Then this notice must not be displayed.

As wikipedia is not a source, another notice can be shown, if a users tries to add a wikipedia page as a reference of a statement. As an alternate source the references of the wikipedia entry can be listed so that the user can choose one of those.

## Make use of contraints
Some properties have contraints, which can be used to add sources to statements. To demonstarte this, the symmteric contraint is used as an example in the following. <br/>
If two items refer to each other by a symmetric property, but only one of them has a reference for that, this reference can be used for the second item, too. The user could be asked, if the reference should be taken for the second item, too.

The other existing contraints of wikipedia have to be checked for applicability of the concept. 