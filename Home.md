# na3x

na3x is open-source MIT-licensed framework for data export-import, transformation and further processing.  It contains among other things:

* Wrapper for bulk import-export through REST API
* Data transformation according specified rules
* DAO classes for Mongo DB including triggers support
* Data processing functionality - aggregates, validation rules

You can see example of usage in [agilego](https://github.com/yero13/agilego.be/tree/master/agilego/) or pythondoc in source code 

## Export-import

* **na3x.integration.request.Field** - response parser
* **na3x.integration.request.Request** - base class for REST API requests
* **na3x.integration.request.ImportRequest** - base class for GET requests
* **na3x.integration.request.SingleObjectImportRequest** - performs GET request that returns single object and parses response according to configuration
* **na3x.integration.request.ListImportRequest** - performs GET request that returns list of objects and parses response according to configuration
* **na3x.integration.request.ExportRequest** - base class for PUT, POST, DELETE requests
* **na3x.integration.request.CreateEntityRequest** - performs POST request that returns result
* **na3x.integration.request.CreateRelationRequest** - performs POST request
* **na3x.integration.request.DeleteEntityRequest** - performs DELETE request
* **na3x.integration.request.SetFieldValueRequest** - performs PUT request
* **na3x.integration.request.SetFieldValueRequest** - performs PUT request
* **na3x.integration.integrator.Integrator** - base class for bulk export-import operations
* **na3x.integration.importer.Importer** - performs bulk import according to configuration
* **na3x.integration.exporter.Exporter** - performs bulk export according to configuration

## Transformation

* **na3x.transformation.Transformation** - base class for transformations
* **na3x.transformation.Doc2XTransformation** - Transformation class with single document (object) source
* **na3x.transformation.Col2XTransformation** - Transformation class with single collection source
* **na3x.transformation.MultiCol2XTransformation** - Transformation class with multiple collection source
* **na3x.transformation.MultiDoc2XTransformation** - Transformation class with multiple documents (objects) source
* **na3x.transformation.MultiColDoc2XTransformation** - Transformation class with multiple documents and collections source
* **@transformer: group_singles2array, ungroup_array2singles, filter_set, sort_set, copy, regexp, format, left_join, union, update_doc, update_col, replace, rename_fields** - transformer functions used in Transformer
* **na3x.transformation.TransformationSet** - performs set of transformations on given source and destination
* **na3x.transformation.Transformer** - performs bulk transformation with several transformation sets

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
* **db** defines all Mongo databases used in application
* **triggers** defines trigger actions for certain collections
* **env** defines environment variables for application
