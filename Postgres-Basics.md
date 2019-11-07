#Postgres Basics

## Create Connection
```Java
Class.forName("org.postgresql.Driver"); 
c = DriverManager .getConnection("jdbc:postgresql://localhost:5432/testdb",  "postgres", "aspartame");
```


## Create SQL Statement

```Java
Statement stmt = = c.createStatement();  String sql = "SQL statement"; 
stmt.executeUpdate(sql);
stmt.close(); 
```

## Close Connection
```Java
c.close();
```