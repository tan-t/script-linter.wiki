# list of arguments
## function outline
```
function (sql /*,oracle */) {
  // ... your function here
}
```

## sql
represents the given sql file itself.

### sql.sqlText (string)
SQL本文です。


### sql.fileName (string)
SQLファイルのフルパスです。（たぶん）

## oracle
represents the oracle environment information.  
will be available in ver1.0 or above

### oracle.userTabColumns (object)

テーブル名:[{name:カラム名,type:型}]のオブジェクトを返します。

### oracle.userConsColumns (object)

テーブル名:[{name:制約名,type:制約タイプ,columns:[{name:カラム名,position:順序}]}] のオブジェクトを返します。
