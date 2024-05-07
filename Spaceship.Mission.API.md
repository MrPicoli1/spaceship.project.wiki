# Program
* Has a Service to generate a list of Missions and a BackgroundService
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/ff01b33a-5bf6-43d1-9c08-e22e34d0e62c)

# Data
## IRabbitMQ
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/f9c20f26-a2fc-48e4-860f-0142fd509b8f)
## MessageQueue
* **Consume**: Connects to the Message Queue, gets one message from the Missions queue and retun the message
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/21cb3045-69c0-47dd-82be-30df8607495b)

* **Publish**: Recives a generic Class serialize to Json and publish the message to the Mission Queue
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/17e83518-4484-464a-9402-dfe1f1c19e9e)

# Domain
## Entity
### MissionModel
* Generates a Mission with Random atributes based on the Dificulty
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/0e31b073-0a4b-4cbb-bd23-dfb566ca59f9)
### Value Objects
* DificultyModel       
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/db3b6a68-42f6-4fd0-b0ec-9b4dedbb1cfe)
* MaterialModel         
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/b1d831e5-7974-4bda-9de8-683bca57b793)

# Extensions
## HttpClientExtensions
Post Recives a Url and a Generic object and sends it to specified Url, could return a Object
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/6aac6298-fc30-4c25-97ac-87b65a1a7fd2)


# Interfaces 
## IMissionServices
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/5163bb0b-416d-47b3-ae4d-f74270c532ad)
# Services
## BackgroudMissionService
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/d63b37e7-43ec-4831-bf59-45760322b04d)

* StartAsync : Create a Timer that will run the ProcessMission each 5 seconds
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/2db024ee-7027-45f5-9ab9-db8e97840de1)

* ProcessMission : Gets a Message from the Message Queue, if the message is not null, deserialize it into a MissionModel, if the EndMission is grater the DateTime.Now publish the mission again to the Queue, else send a request to the gateway to end the Mission 
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/e18da28d-4df5-4aa1-b329-7d0a173348c1)

* StopAsync : Stop the timer

![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/347c8cff-ae00-4e9f-a28e-ee98dc5bc723)

* Dispose : Dispose the timer

![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/805f89af-15bf-411e-9588-7739ef92bdcf)

## MissionService
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/1c91e1ab-b6d0-4d83-bb9e-57f3eeace69b)

