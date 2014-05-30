### Description
Cette classe permet de construire des scripts SQL selon les spécificités des différentes bases de données.

<u>Exemple</u> : instanciation d'un DatabaseScriptHelper
```java
private final DatabaseFactory databaseFactory = new DatabaseFactory();
private final DatabaseScriptHelper scriptHelper =
                          databaseFactory.createDatabaseScriptHelper();
```

### Construction des requêtes
* table : [[drop|#drop table], [check|#check table]]
* view : [[create|#create view], [drop|#drop view], [check|#check view]]
* index : [[create|#create index], [drop|#drop index], [check|#check index]]
* constraint : [[create|#create constraint], [drop|#drop constraint], [check|#check constraint]]

#### _Table_
{anchor:drop table}
```java
scriptHelper.buildDropTableScript(new SqlTable("MA_TABLE"));
```

{anchor:check table}
```java
scriptHelper.buildLogTableCreationScript(new SqlTable("MA_TABLE"));
```

#### _View_
{anchor:create view}
```java
scriptHelper.buildCreateViewScript(new SqlView("VU_MA_TABLE",
                                               "select * from MA_TABLE"));
```

{anchor:drop view}
```java
scriptHelper.buildDropViewScript(new SqlView("VU_MA_TABLE"));
```

{anchor:check view}
```java
scriptHelper.buildLogViewCreationScript(new SqlView("VU_MA_TABLE"));
```

#### _Index_
{anchor:create index}
```java
scriptHelper.buildCreateIndexScript(new SqlIndex("X1_MA_TABLE",
                                                 Type.UNIQUE,
                                                 new SqlTable("MA_TABLE"),
                                                 new SqlField("MA_COL")));
```

{anchor:drop index}
```java
scriptHelper.buildDropIndexScript(new SqlIndex("X1_MA_TABLE"));
```

{anchor:check index}
```java
scriptHelper.buildLogIndexCreationScript(new SqlIndex("X1_MA_TABLE"));
```

#### _Constraint_
{anchor:create constraint}
```java
scriptHelper.buildCreateConstraintScript(new SqlConstraint("FK_MERE_MA_TABLE",
                                                           new SqlTable("MA_TABLE"),
                                                           new SqlTable("MERE_MA_TABLE"),
                                                           new SqlField[[]] {
                                                               new SqlField("COL_A"),
                                                               new SqlField("COL_B")}));
```

{anchor:drop constraint}
```java
scriptHelper.buildDropConstraintScript(new SqlConstraint("FK_MERE_MA_TABLE"));
```

{anchor:check constraint}
```java
scriptHelper.buildLogConstraintCreationScript(new SqlConstraint("FK_MERE_MA_TABLE"));
```

