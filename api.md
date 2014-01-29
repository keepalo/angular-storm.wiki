# angular-storm
## Getting Started

  - [Configure](#stormconfigprovider-methods) storm for your rest endpoint by:
    - providing initial setup in *stormConfigProvider.setup([config](#stormconfigprovider-methods))* 	
    - adding [model definitions](#model-definitions) with:
      - *stormConfigProvider.define(modelDef)* 
      - *storm.add(modelDef)*

---

- The angular module: `'storm'` has:
  - a provider: `'stormConfigProvider'` for configuration
  - a service: `'stormEvent'` for events
  - the service: `'storm'` for data

--- 
## stormConfigProvider Methods

  - **setup** (object) with key-value pairs: ( all are optional / as needed ) 
    - **basePath**: (string) 
      - default: `''` ie. relative url
      - eg. `'https://api.myapp.com'`
      - preceding and trailing slashes ignored
    - **version** (number || string)
      - default: `0`
      - describe version of models
    - **key** (string)
	  - default: `'id'`
	  - primary key on ALL of your rest entities    
    - **split** (string)
      - default: `''` 
      - delimiter between name and primary key. used for configuration
      - eg. in `"task_id"` the `'_'` is the delimiter because primary key is `'id'`	 
	- **eager** (boolean)
	  - default: `false` 
	  - Resource collections are eager loaded as they are defined. This occurs for nested resources as well.  
	- **persist** (boolean)
	  - default: `false` 
	  - enable local syncronization with fallbacks (IndexedDB | WebSQL | localstorage | errors silently)	
	
    multiple calls to *stormConfigProvider#setup* produce aggregates of the following config keys: 
	- [**queryBuilder**](#Query Builders): (object || string)	  
    - [**save**](#Automatic Execution): (array(string)) 
    - [**view**](#Automatic Execution): (array(string)) 
    - [**remote**](#Remote Configuration): (object) 
    - [**local**](#Local Configuration): (object) 
	
- **define** ([modelDefinition](#Model Definition) || [ modelDefinitions ])
  - Queue models for addition (processed at app run-time) or dynamically using [storm#add](#Storm)  

---

## Model Definitions 

A model definition is a plain javascript object. optional fields are either computed by convention or, an explicit value can be used over the convention
```javascript
{	
	$name: 'taskList', 			//REQUIRED model name

	taskListName: 'string',		//NECESSARY see #property-descriptors
	tasks: 'nested', 			//NECESSARY see #property-descriptors

	//Computed by convention or overridden by Configuration
	$collection: 'taskLists',	//OPTIONAL, pluralized $name
	$rest: 'tasklists', 		//OPTIONAL, pluralized lower $name
	
	$remote: {},				//OPTIONAL (object) see #remote-config
	$local: {}					//OPTIONAL (object) see #local-config	
    $entityActions: {}, 		//OPTIONAL (object) see #actions
	$collectionActions: {}, 	//OPTIONAL (object) see #actions
	$entityExtensions: {},	 	//OPTIONAL (object) see #extensions	 
}
```

## Property Descriptors
Describe a property simply with a string from ***Types***. Or more robustly with added attributes

### Types:
  - `Collection` 
  - `Entity`
  - `ForeignKey` 
  - `ForeignKeys`  
  - `Array`
  - `Date`
  - `RegExp`
  - `Scalar` 


Interceptor
Type Conversion
Custom Constructor
...doodlydoo
Deconstructor
Type Conversion
Interceptor
#### But I have other types...
Custom types
```javascript
//So you use momentjs for date objects accross all your classes.. 
stormConfigProvider.setup({types:{ moment: [
	
}});
//Setting non-scalar properties with #setup multiple times is OK! (only at one level in) 
//eg.
```









Actions (collection & entity):
	- 


Extensions:



StormService Api
- add  ( modelDefinition || [ modelDefinitions ] )

COLLECTION API (methods)
- #add
- #saveChanges
- #instance get a detached instance
- #get 
	query builder object
	-where,
	-skip
	-etc...
	-promise
	-resource
- #find (id | [ids] ) returns a promise for the local (or remote) attached instances of the entity/entities

COLLECTION API  (properties)
- $base


ENTITY API
- save - Saves entity Locally in whatever storage is implemented (IndexedDB,WebSQL,LocalStorage) async
                        a. On Success some subtle message somewhere happens.
                        b. On Error... alert error. erase db
                    2- If online it posts or puts based on state. 
                        a. On Success an Id-fixup occurs including ids in step 1
                        b. On Error. They're silent. 
- destroy
	- Sets entity for deletion and 'trashes' it. Revert will undelete. Entity is deleted 			onSave.
    - invokes a save (conditional)
- validate 
	- returns mapped object with an additional key isValid. if IsValid is false. Messages are put in mapped object. Otherwise mapped object contains true for all keys
- update 
	- If called without args requests entity from server otherwise uses refreshWith to update properties.
- revert - aka Cancel, reverts to last saved copy of entity
- undo - NOT IMPLEMENTED

- $dto - - Projects a pojo to be compared with data from, and sent, over the wire 

Entity API  (properties)
- $base
