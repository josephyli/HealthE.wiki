# Set up
* Download and open [Netbeans](https://netbeans.org/downloads/)
* Import the files as a project
* Set up your Postgres Server
- If you have a Mac, it's easiest to download [Postgres the app](http://postgresapp.com)
- Create two tables: Users and SleepTime (we love [Postico](https://eggerapps.at/postico/), since it makes editing tables super simple!)
![sleeptime table structure](https://dl.dropboxusercontent.com/u/2766981/ICS%20491%20images/sleeptime-structure.png)
![user table structure](https://dl.dropboxusercontent.com/u/2766981/ICS%20491%20images/users-structure.png)
- Import the Postgresql library into Netbeans

![library import](https://dl.dropboxusercontent.com/u/2766981/ICS%20491%20images/netbeans-import.png)

- Set up the server as a database connection in Netbeans' Services tab

![database services](https://dl.dropboxusercontent.com/u/2766981/ICS%20491%20images/netbeans-postgres.png)

# Use
* Register for a new account with a username and password
![log in window](https://dl.dropboxusercontent.com/u/2766981/ICS%20491%20images/login.png)
* Once logged in, enter using date picker and number of hours slept (decimals allowed)
![logged in](https://dl.dropboxusercontent.com/u/2766981/ICS%20491%20images/sleep1.png)
* Click generate graph to update the chart
![sleeptime window](https://dl.dropboxusercontent.com/u/2766981/ICS%20491%20images/sleep2.png)
* Do not leave the date blank or enter more negative numbers or >24 hours for sleep time.
* Enjoy!