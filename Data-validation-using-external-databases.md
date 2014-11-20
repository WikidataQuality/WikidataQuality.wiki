### Goals:
* securing the correctness of the data of items where external DB identifiers are given (implemented for some good and widely used DBs using a consistent interface)
* crosschecking values within Wikidata using third-party databases (if an ID for those DBs is given)
* validating values using given DB identifiers and further adding the DB as reference (if validated) or give the possibility to correct the value (if not validated); maybe create an "external constraint violation" if data is not validated.

### Requirements:
As a member of the Wikidata community, I want  
* to be able to add more DBs so more data can be validated. (--> provide architecture)
As an editor of an item, I want  
* to be able to cross-check (all) the data via given external DBs to see, wheather the statements are correct.
* to see a list of statements which are not correct, in order to correct these statements.
* to add references easily to statements that were verified via cross-checking.
As a system administrator, I want  
* to have a list of the  statements of an item that could/could not be verified via cross-checking with external DBs.
* (for example) that all movies have an IMDB identifier so that the statements can be verified.
  * i.e., when the systems recognizes that the user wants to edit or add an item, where we usually have an DB identifier, the user should get prompted to add it (maybe we find it for him)

###Problems:
* different names for properties --> we need something like an equivalent statement (intended for statements on properties)
* finding suitable databases
  * free use,
  * accessible,
  * trustworthy (how to measure that?!),
  * commonly used in Wikidata

###Mockups:
* cross-checking button (only appears if cross-checking possible)
  https://github.com/WikidataQuality/WikidataQuality/blob/master/images/early_mockups/cross-checking_button.png
* green bar: all right / yellow bar: list of missing references + help to add them / red bar: list of errors
  https://github.com/WikidataQuality/WikidataQuality/blob/master/images/early_mockups/cross-checking_bars.png
* identifier is neccessary for cross-checking; give identifier
  https://github.com/WikidataQuality/WikidataQuality/blob/master/images/early_mockups/cross-checking_identifier.png  
  https://github.com/WikidataQuality/WikidataQuality/blob/master/images/early_mockups/cross-checking_id-result.png