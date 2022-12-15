## Configuration 
When the application starts, user will be prompted with a dialog to select a wfe-navigator configuration file.

config file must use the `.config.wfen` extension, and uses the following format:
```js
{
  "database": {
    "filePath": "C:/path/to/database.db",  // escape each backslash
    "client": "sqlite3"
  },
  "media": {
    "directoryPath": "C:/path/to/media/directory"
  },
  "querybuilder" : {
    "fields" : []   //follows queryBuilder's format
  }
}
```
where the query builder's fields can be specified following this [format](https://react-querybuilder.js.org/docs/api/valueeditor#example)

## Save/Load application state

## Querying the database
Note that SQLite is case-sensitive, and the query builder in WFE-Navigator does not support case-insensitive queries.

Using the [React Query Builder](https://react-querybuilder.js.org/), there is a set of [operators available by default](https://react-querybuilder.js.org/docs/api/querybuilder#operators). The following are some pointers of what they are equivalent to:
```
contains            : LIKE '%value%'
beginsWith          : LIKE 'value%'
endsWith            : LIKE '%value'
doesNotContain      : NOT LIKE '%value%'
doesNotBeginWith    : NOT LIKE 'value%'
doesNotEndWith      : NOT LIKE '%value'
in                  : IN ('value1', 'value2')
notIn               : NOT IN ('value1', 'value2')
between             : BETWEEN 'value1' AND 'value2'         // takes only 2 values
notBetween          : NOT BETWEEN 'value1' AND 'value2'     // takes only 2 values
```

## Add/Remove streams to timeline view



