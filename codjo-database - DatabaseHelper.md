### Description
Cette classe regroupe les méthodes ayant un comportement spécifique selon le type de base de données configuré.

<u>Exemple</u> : instanciation d'un DatabaseHelper
```java
private final DatabaseFactory databaseFactory = new DatabaseFactory();
private final DatabaseHelper databaseHelper = databaseFactory.createDatabaseHelper();
```

<u>Exemple</u> : delete d'une table
```java
public class MyClass {
   private final DatabaseFactory databaseFactory;
   private final DatabaseHelper databaseHelper;

   public MyClass() {
      databaseFactory = new DatabaseFactory();
      databaseHelper = databaseFactory.createDatabaseHelper();
   }
   
   public void deleteTable(Connection connection, String tableName) throws SQLException {
      databaseHelper.deleteTable(connection, tableName);
   }
}
```
