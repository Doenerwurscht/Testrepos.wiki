# Klasse für MariaDB-Verbindung
In dieser Klasse wird die Kerninformation für die Verbindung zur Datenbank gespeichert um so immer wieder darauf zugreifen zu können.
```C#
class MariaDBConnection
    {
        private String Server = "Server=***;";
        private String UserID = "User ID=***;";
        private String Password = "Password=***;";
        private String Database = "Database=***";

        public MariaDBConnection()
        {

        }
}
```