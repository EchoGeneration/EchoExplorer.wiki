# Data Collection Infrastructure

![](https://github.com/EchoGeneration/ProjectDocuments/blob/master/Data%20Collection%20Infrastructure.jpg?raw=true)

## Terminology

- __Evaluation Activities__ - The evaluation that the user is currently on, which is simply a test.
- __Data Collection Activity__ - Receives the appropriate data from the Evaluation Activity, formats the data (into "response data"), then writes it to both databases.
- __Local Database__ - Contains all of the response data since the application was installed.
- __Delta Database__ - Contains all of the response data which has not yet been added to the global database on the server.
- __Global Database Synchronization Activity__ - Synchronizes this application's database with the global database on the server, by reading from the delta database. After confirmation, it removes the sent data from the delta database.
- __Global Database Activity (Website)__ - The website that hosts the global database. The global database contains the response data from all instances of the applications. This is a server that accepts requests (likely HTML) from various applications, adding the data to the database. It then sends confirmations to the synchronization activities for the data it receives.

## Overview

1. The user enters a response into some evaluation. The evaluation activity generates some "event" (likely a function call) to collect data, providing the needed information.
2. This causes a write to both the local and delta databases.
3. Periodically, the synchronization activity runs. It reads from the delta database until it is empty. It pushes all of the entries into the delta database to the global database server, adding to that database.
4. The synchronization activity waits for some sort of confirmation from the server, then deletes the entry in the delta database. The next entry from the database is read, then the process repeats.

## Response Data Format
* Anonymizing ID
    * Device Number?
    * Timestamp of Application Download?
    * MAC Address?
* Timestamp (of User Response)
* Lesson ID
* Evaluation Step
* Statistics fields (Simply the response selected by the user? Maybe correct or not)

## Storing Data
1. Store on a per-instance basis:
    * Timestamp
    * Response
    * Other Data
    * __Advantages:__ Simpler to do
    * __Disadvantages:__ Will take up a lot more space
2. Store on a per-tutorial basis (aggregate statistics over time)
    * Response
    * Number of Times Response is Selected
    * __Advantages:__ More efficient, much less storage
    * __Disdvantages:__ Many more potential concurrency issues, more difficult to do, this format can be calculated via database queries with option 1.