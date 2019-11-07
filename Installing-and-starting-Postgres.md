
## Installation

[Postgres MacOS](https://www.enterprisedb.com/thank-you-downloading-postgresql?anid=1256971)

  1. When installing, remember the following
	  1. Set the password to "aspartame"
	  2. remember where you create your database
	  3. Dont bother downloading enything from stackedit

## Starting the DB
1. `run pg_ctl -D /path/to/data/not/program/folder/ start`
	1. google any errors you get

## Getting it to work
1. Add the postgres bin dir to your path variable
2. start pgAdmin, it was downloaded with the installer. 
	1. It is in the same directory as the bin dir
	2. This is a cool GUI for viewing what youve done, 
		1. Poke around and learn

## Checking to make sure you did it all right
Copy this code into a maven project along with the following int the POM
```XML
<dependency>
    <groupId>postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <version>9.1-901-1.jdbc4</version>
</dependency>
```

``` Java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class JDBCExample {

    public static void main(String[] args) {

		// https://docs.oracle.com/javase/8/docs/api/java/sql/package-summary.html#package.description
        // auto java.sql.Driver discovery -- no longer need to load a java.sql.Driver class via Class.forName

        // register JDBC driver, optional, since java 1.6
        /*try {
            Class.forName("org.postgresql.Driver");
        } catch (ClassNotFoundException e) {
            e.printStackTrace();
        }*/
		
        // auto close connection
        try (Connection conn = DriverManager.getConnection(
                "jdbc:postgresql://127.0.0.1:5432/postgres", "postgres", "aspartame")) {

            if (conn != null) {
                System.out.println("Connected to the database!");
            } else {
                System.out.println("Failed to make connection!");
            }

        } catch (SQLException e) {
            System.err.format("SQL State: %s\n%s", e.getSQLState(), e.getMessage());
        } catch (Exception e) {
            e.printStackTrace();
        }

    }
}
```



