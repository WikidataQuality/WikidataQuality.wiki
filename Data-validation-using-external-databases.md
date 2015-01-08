## Motivation
Due to the given identifiers of many external databases, we thought of cross-checking our data with theirs and possibly adding the databases as references (depending on their reliability).

## Prototype
We have developed a small command line tool that requests data from Wikidata and MusicBrainz via their APIs and compares it.  
The actual system should work with data dumps because API-queries would cause too much traffic.

## Different possibilities for the implementation
The tool could be available as a live tool (mockups below) or run as a cronjob, where found mismatches could be treated as constraint violations (see [[Using constraints more effectively]]).

## Mockups
### cross-checking button (only appears if cross-checking possible)
  ![](https://github.com/WikidataQuality/WikidataQuality/blob/master/images/early_mockups/cross-checking_button.png)
### green bar: all right / yellow bar: list of missing references + help to add them / red bar: list of errors
  ![](https://github.com/WikidataQuality/WikidataQuality/blob/master/images/early_mockups/cross-checking_bars.png)
### identifier is neccessary for cross-checking; give identifier
  ![](https://github.com/WikidataQuality/WikidataQuality/blob/master/images/early_mockups/cross-checking_identifier.png)  
  ![](https://github.com/WikidataQuality/WikidataQuality/blob/master/images/early_mockups/cross-checking_id-result.png)

## Problems:
We need data dumps in suitable formats (RDF, JSON, ...) that are unfortunately not commonly provided.