### Description
Cette classe permet d'instancier des classes ayant un comportement spécifique selon le type de base de données configuré.

<u>Exemple</u> : instanciation d'un ```SQLFieldList```
```java
public class MyClass {
   private final DatabaseFactory databaseFactory = new DatabaseFactory();
   
   public SQLFieldList getSQLFieldList(...) throws SQLException {
      return databaseFactory.createSQLFieldList(...);
   }
}
```

<u>Exemple</u> : instanciation d'un ```JdbcFixture```
```java
public class MyClass {
   private final DatabaseFactory databaseFactory = new DatabaseFactory();
   
   public JdbcFixture getJdbcFixture(...) throws SQLException {
      return databaseFactory.createJdbcFixture(...);
   }
}
```