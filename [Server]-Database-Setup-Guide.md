# Summary

In this section, We explain how to setup your **SQL** database server


## BAETAVERSE EER Diagram

![배타버스eer](https://user-images.githubusercontent.com/31983961/169705188-637a11ef-93a3-4db0-a829-2b7db471633f.jpg)


# Create Tables by DDL script file

You can define Tables by executing [sql file](https://github.com/kookmin-sw/capstone-2022-43/blob/master/baetaverseDBquery.sql)

Be careful as data may be **lost** if a table with the same name exists

# Connect to Express server

Express (API) server have to know your database server informations

```
...
MYSQL_SERVER_HOST=
MYSQL_SERVER_PORT=
MYSQL_SERVER_USER=
MYSQL_SERVER_PASSWORD=
MYSQL_SERVER_DATABASE=
```

So, Remember the database server information and enter the information when _building_ the [API server](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-Install-and-Running-Guide)


## Use Another SQL database

The API server uses **typeorm** and is tailored to the **MySQL** database

However, Other sql databases, which supported by typeorm, can also be used (eg postgreSQL, mariaDB)

If you want to use other SQL database, need to edit [data-source](https://github.com/kookmin-sw/capstone-2022-43/blob/master/server/src/data-source.ts) file
