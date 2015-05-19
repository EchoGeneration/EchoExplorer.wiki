### Data Collection Infrastructure ###

![](https://github.com/EchoGeneration/ProjectDocuments/blob/master/Data%20Collection%20Infrastructure.jpg?raw=true)

### Terminology ###
    * Evaluation Activities - The evaluation that the user is currently on, which is simply a test.
    * Data Collection Activity - Receives the appropriate data from the Evaluation Activity, formats the data (into "response data"), then writes it to both databases.
    * Local Database - Contains all of the response data since the application was installed.
    * Delta Database - Contains all of the response data which has not yet been added to the global database on the server.
    * Global Database Synchronization Activity - Synchronizes this application's database with the global database on the server, by reading from the delta database. After confirmation, it removes the sent data from the delta database.
    * Global Database Activity (Website) - The website that hosts the global database. The global database contains the response data from all instances of the applications. This is a server that accepts requests (likely HTML) from various applications, adding the data to the database. It then sends confirmations to the synchronization activities for the data it receives.

### Overview ###

    1. The user enters a response into some evaluation. The evaluation activity generates some "event" (likely a function call) to collect data, providing the needed information.
    2. This causes a write to both the local and delta databases.
    3. Periodically, the synchronization activity runs. It reads from the delta database until it is empty. It pushes all of the entries into the delta database to the global database server, adding to that database.
    4. The synchronization activity waits for some sort of confirmation from the server, then deletes the entry in the delta database. The next entry from the database is read, then the process repeats.

