### Description
Cette classe permet de construire des scripts SQL selon les spécificités des différentes bases de données.

<u>Exemple</u> : instanciation d'un DatabaseScriptHelper
```java
private final DatabaseFactory databaseFactory = new DatabaseFactory();
private final DatabaseScriptHelper scriptHelper =
                          databaseFactory.createDatabaseScriptHelper();
```

### Construction des requêtes
* table : [[drop|#drop table]], [[check|#check table]]
* view : [[create|#create view]], [[drop|#drop view]], [[check|#check view]]
* index : [[create|#create index]], [[drop|#drop index]], [[check|#check index]]
* constraint : [[create|#create constraint]], [[drop|#drop constraint]], [[check|#check constraint]]

#### _Table_
<a id="drop table">drop table</a>
```java
scriptHelper.buildDropTableScript(new SqlTable("MA_TABLE"));
```

<a id="check table">check table</a>
```java
scriptHelper.buildLogTableCreationScript(new SqlTable("MA_TABLE"));
```

#### _View_
<a id="create view">create view</a>
```java
scriptHelper.buildCreateViewScript(new SqlView("VU_MA_TABLE",
                                               "select * from MA_TABLE"));
```

<a id="drop view">drop view</a>
```java
scriptHelper.buildDropViewScript(new SqlView("VU_MA_TABLE"));
```

<a id="check view">check view</a>
```java
scriptHelper.buildLogViewCreationScript(new SqlView("VU_MA_TABLE"));
```

#### _Index_
<a id="create index">create index</a>
```java
scriptHelper.buildCreateIndexScript(new SqlIndex("X1_MA_TABLE",
                                                 Type.UNIQUE,
                                                 new SqlTable("MA_TABLE"),
                                                 new SqlField("MA_COL")));
```

<a id="drop index">drop index</a>
```java
scriptHelper.buildDropIndexScript(new SqlIndex("X1_MA_TABLE"));
```

<a id="check index">check index</a>
```java
scriptHelper.buildLogIndexCreationScript(new SqlIndex("X1_MA_TABLE"));
```

#### _Constraint_
<a id="create constraint">create constraint</a>
```java
scriptHelper.buildCreateConstraintScript(new SqlConstraint("FK_MERE_MA_TABLE",
                                                           new SqlTable("MA_TABLE"),
                                                           new SqlTable("MERE_MA_TABLE"),
                                                           new SqlField[[]] {
                                                               new SqlField("COL_A"),
                                                               new SqlField("COL_B")}));
```

<a id="drop constraint">drop constraint</a>
```java
scriptHelper.buildDropConstraintScript(new SqlConstraint("FK_MERE_MA_TABLE"));
```

<a id="check constraint">check constraint</a>
```java
scriptHelper.buildLogConstraintCreationScript(new SqlConstraint("FK_MERE_MA_TABLE"));
```

