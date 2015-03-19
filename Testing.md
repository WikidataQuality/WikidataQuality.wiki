For testing run the phpunit.php (Unix) or the runTests.bat (Windows) script in mediawiki-directory/tests with the parameter -c and our phpunit.xml.dist (in the WikidataQuality directory). 

```bash
# Unix
cd mediawiki-directory
php tests/phpunit/phpunit.php -c extensions/Wikidata/extensions/WikidataQuality/phpunit.xml.dist

# Windows
cd mediawiki-directory/tests/phpunit
run-tests.bat -c ../../extensions/Wikidata/extensions/WikidataQuality/phpunit.xml.dist
```