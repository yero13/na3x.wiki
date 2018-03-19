# na3x

na3x is open-source MIT-licensed framework for data export-import, transformation and further processing.  It contains among other things:

* Wrapper for bulk import-export through REST API
* Data transformation according specified rules
* RelationalDB-like DAO classes for Mongo DB including triggers support
* Data processing functionality - aggregates, validation rules

## Install na3x

pip install na3x

## Init na3x application

### Code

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
* db.json defines all Mongo databases used in application
* triggers.json defines triggers actions for certain collections
* env.json defines environment variables for application

Files are described below. Also you can see example in [Agilego](https://github.com/yero13/agilego.be/tree/master/agilego/cfg)  

## Export-import


## Transformation


## DAO


## Data-processing
