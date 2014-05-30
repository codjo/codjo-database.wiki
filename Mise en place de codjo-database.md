\\

### Intégration dans le pom :
Dans le fichier ```pom.xml``` du module utilisant ```codjo-database```, ajouter la dépendance suivante :

```xml
<dependency>
    <groupId>com.agf.database</groupId>
    <artifactId>codjo-database-main</artifactId>
</dependency>
```

Cette dépendance va lier le module courant avec ```codjo-database-common``` ainsi que l'implémentation spécifique (```agf-database-sybase```, ```agf-database-mysql```, ...) en fonction du type de base de données paramétrée.

### Paramétrage du type de base de données :
Le type base de données est paramétré via la propriété ```databaseType```. Les valeurs possibles sont ```sybase```, ```mysql```, ```oracle``` et ```hsqldb```.
Pour les lib, la valeur par défaut sera hsqldb.
Pour les applications, elle doit être configurée dans le settings.xml ainsi que dans le ```pom.xml``` de l'application.

<u>settings.xml</u> : dans le profile ```database-developer```
```xml
<profile>
  <id>database-developer</id>
  <activation>
    <property>
      <name>!database</name>
    </property>
  </activation>
  <properties>
    <!-- Type de base utilisée -->
    <databaseType>sybase</databaseType>

    <!-- Paramètres de connexion -->
    <databaseServer></databaseServer>
    <databasePort></databasePort>
    <databaseCatalog></databaseCatalog>
    <databaseBase></databaseBase>
    <databaseUser></databaseUser>
    <databasePassword></databasePassword>
  </properties>
</profile>
```

<u>pom.xml</u> : dans le profil ```database-integration```
```xml
<profile>
  <id>database-integration</id>
  <activation>
    <property>
      <name>database</name>
      <value>integration</value>
    </property>
  </activation>
  <properties>
    <!-- Type de base utilisée -->
    <databaseType>sybase</databaseType>

    <!-- Paramètres de connexion -->
    <databaseServer></databaseServer>
    <databasePort></databasePort>
    <databaseCatalog></databaseCatalog>
    <databaseBase></databaseBase>
    <databaseUser></databaseUser>
    <databasePassword></databasePassword>
  </properties>
</profile>
```