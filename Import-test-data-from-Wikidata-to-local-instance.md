## Preparation
### Prerequisites
* Python 2.7.*
* latest version of MediaWiki and Wikibase extensions

### Download and configure import tool
Clone _PropertySuggester-Python_ to your local system.
```
git clone https://github.com/Wikidata-lib/PropertySuggester-Python.git
```

Checkout _propertyImporter_ branch.
```
cd PropertySuggester-Python
git checkout propertyImporter
```
Install dependencies.
```
pip install -r requirements.txt
```

### Deactivate wikibase validators
**Comment the following lines out:**
* Line 124 & 139 in _extensions/Wikibase/lib/includes/WikibaseDataTypeBuilders.php_
* Line 58 in _extensions/Wikibase/repo/includes/Validators/EntityConstraintProvider.php_
* Line 155 in _extensions/Wikibase/repo/includes/Validators/TermValidatorFactory.php_
* Line 802-806 in _extensions/Wikibase/repo/includes/api/EditEntity.php_

**Insert following statement:**

```php
return new Result::newSuccess();
```

* Before line 160 in _extensions/Wikibase/repo/includes/Validators/SnakValidator.php_
* Before line 63 in _extensions/Wikibase/lib/includes/Validators/DataFieldValidator.php_ 

## Usage
```
python propertyimporter.py [options] <API_URL>
```

**Parameters**:
* _\<API\_URL\>_: URL of the API page of the wikibase installation. (e.g. _http://localhost/wiki/api.php)_

**Options:**
* _--start \<id\>_: Entity id, at which the importer tool should start. (default: 1)
* _--end \<id\>_: Entity id, at which the importer tool should stop. (default: 1700)
* _--loaditems_: Load items instead of properties.
* _--writejustdummies_: Override all entities with dummy entries.

## Troubleshooting
If you encounter problems, try one of these procedures.

### Delete old properties and items
In some cases PropertyImporter fails because of existing items and/or properties. You can try to delete them first.

Run the following SQL statements on your mediawiki database. Maybe you should backup your database first.
```sql
DELETE FROM page WHERE page_namespace IN (120, 121, 122, 123);
DELETE FROM wb_changes;
DELETE FROM text;
DELETE FROM wb_entity_per_page;
DELETE FROM wb_id_counters;
DELETE FROM wb_property_info;
DELETE FROM wb_terms;
```
Now run maintenance script in mediawiki root directory:
```
php maintenance/rebuildall.php
```