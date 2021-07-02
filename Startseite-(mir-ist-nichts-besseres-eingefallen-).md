# Welcome to the Testrepos wiki!
Hier teste ich mal alles fuer die Hausarbeit.

## Code-Test
In dieser Methode wird die Verbindung zur Datenbank hergestellt und bei erfolgreichem Verlauf die Rückmeldung "_Verbindung steht, Captain!_" ausgegeben.
Bei erfolgloser Verbindung wird die Meldung _"Verbindung fehlgeschlagen:"_ ausgegeben die zusätzlich die Fehlerinformationen enthält. 
```C#
public void test()
        {
            using (MySqlConnection connection = new MySqlConnection(Server + UserID + Password + Database))
            {
                try
                {
                    connection.Open();
                    MessageBox.Show("Verbindung steht, Captain!");
                }
                catch (Exception ex)
                {
                    MessageBox.Show("Verbindung fehlgeschlagen: " + ex.Message.ToString());
                }
            }
            
            
        }
```