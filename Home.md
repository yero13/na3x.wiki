# na3x

na3x is open-source MIT-licensed framework for data export-import, transformation and further processing.  It contains among other things:

* Wrapper for bulk import-export through REST API
* Data transformation according specified rules
* DAO classes for Mongo DB including triggers support
* Data processing functionality - aggregates, validation rules

## Install na3x

pip install na3x

## Init na3x application

    from na3x.cfg import init
    CFG_NA3X = './cfg/na3x.json'
    with open(CFG_NA3X) as na3x_cfg_file:
        init(json.load(na3x_cfg_file, strict=False))

### na3x.json
    {
         "db": "./cfg/db.json",
         "triggers": "./cfg/dependency/triggers.json",
         "env": "./cfg/env.json"
     }
* "db" defines all Mongo databases used in application
* "triggers" defines trigger actions for certain collections
* "env" defines environment variables for application

Files are described below. Also you can see example in [agilego](https://github.com/yero13/agilego.be/tree/master/agilego/cfg)  

## Export-import


## Transformation



## DAO

* **na3x.connect.MongoDB** - instantiate MongoDB connection
* **na3x.data.Accessor** - allows to read, update and delete data in/from MongoDB
* **na3x.data.Trigger** - triggers implementation, triggers action executes before or after Accessor upsert/delete
* **na3x.data.CRUD** - wrapper for PyMongo collection level CRUD operations 

## Data-processing

* **na3x.validation.validator.Check** - compares input value or its derivative with constraint value
* **@getter: const, return_input, extract, aggregate** - functions for getting validated values
* **@comparator: limit_exceed, no_intersection** - functions for comparing validated values 
* **na3x.validation.validator.Validator** - performs bulk validation
* **na3x.aggregator.Aggregator** -  calculates aggregates on given dataset 
