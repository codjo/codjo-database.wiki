### Description
Cette classe permet de construire des requêtes SQL selon les spécificités des différentes bases de données.

<u>Exemple</u> : instanciation d'un DatabaseQueryHelper
```java
private final DatabaseFactory databaseFactory = new DatabaseFactory();
private final DatabaseQueryHelper queryHelper =
                          databaseFactory.createDatabaseQueryHelper();
```

### Construction des requêtes
* table : [[select|#select], [create|#create table], [drop|#drop table], [insert|#insert], [update|#update], [alter|#add column]]
* view : [[create|#create view]]
* index : [[create|#create index]]
* constraint : [[foreign key|#create foreign key], [drop|#drop constraint]]

#### _Table_
{anchor:select}
h5. select COL_A, COL_B from MA_TABLE
```java
queryHelper.buildSelectQuery(new SqlTable("MA_TABLE"),
                             new SqlField("COL_A"),
                             new SqlField("COL_B"));
```

h5. select * from MA_TABLE
```java
queryHelper.buildSelectQuery(new SqlTable("MA_TABLE"),
                             SelectType.ALL);
```

h5. select 1 from MA_TABLE
```java
queryHelper.buildSelectQuery(new SqlTable("MA_TABLE"),
                             SelectType.ONE);
```

{anchor:create table}
h5. create table MA_TABLE ( COL_A varchar(255) )
```java
queryHelper.buildCreateTableQuery(new SqlTable("MA_TABLE"),
                                  "COL_A varchar(255)");
```

{anchor:drop table}
h5. drop table MA_TABLE
```java
queryHelper.buildDropTableQuery(new SqlTable("MA_TABLE"));
```

h5. insert into MA_TABLE ( COL_A, COL_B) values ( 'UNE_CHAINE', 10 )
```java
queryHelper.buildInsertQuery(new SqlTable("MA_TABLE"),
                             new SqlField("COL_A", "UNE_CHAINE"),
                             new SqlField("COL_B", 10));
```

{anchor:insert}
h5. insert into MA_TABLE ( COL_A, COL_B) values ( ?, ? )
```java
queryHelper.buildInsertQuery(new SqlTable("MA_TABLE"),
                             new SqlField("COL_A"),
                             new SqlField("COL_B"));
```

h5. insert into MA_TABLE values ( 'UNE_CHAINE', 10 )
```java
queryHelper.buildInsertQuery(new SqlTable("MA_TABLE"),
                             new SqlField((Object)"UNE_CHAINE"),
                             new SqlField(10));
```

{anchor:update}
h5. update MA_TABLE set COL_A='UNE_CHAINE'
```java
queryHelper.buildCreateViewQuery(new SqlView("VU_MA_TABLE"),
                             new SqlField("COL_A", "UNE_CHAINE"));
```

{anchor:add column}
h5. alter table MA_TABLE add COL_A varchar(255)
```java
SqlField maCol = new SqlField("COL_A");
maCol.setDefinition("varchar(255)")
queryHelper.buildAddColumnQuery(new SqlTable("MA_TABLE"), maCol);
```

#### _View_
{anchor:create view}
h5. create view VU_MA_TABLE as select * from MA_TABLE
```java
queryHelper.buildUpdateQuery(new SqlTable("MA_TABLE",
                                          "select * from MA_TABLE"));
```

#### _Index_
{anchor:create index}
h5. create unique index X1_MA_TABLE on MA_TABLE ( COL_A )
```java
queryHelper.buildCreateIndexQuery(new SqlIndex("X1_MA_TABLE",
                                               Type.UNIQUE,
                                               new SqlTable("MA_TABLE"),
                                               new SqlField("COL_A")));
```

#### _Constraint_
{anchor:create foreign key}
h5. alter table MA_TABLE add constraint FK_MERE_MA_TABLE foreign key ( COL_A ) references MERE_MA_TABLE (COL_B)
```java
queryHelper.buildCreateConstraintQuery(new SqlConstraint("FK_MERE_MA_TABLE",
                                                         new SqlTable("MA_TABLE"),
                                                         new SqlTable("MERE_MA_TABLE"),
                                                         new SqlField[[]] {
                                                             new SqlField("COL_A"),
                                                             new SqlField("COL_B")}));
```

{anchor:drop constraint}
h5. alter table MA_TABLE drop constraint FK_MERE_MA_TABLE
```java
queryHelper.buildDropConstraintQuery(new SqlConstraint("FK_MERE_MA_TABLE"));
```