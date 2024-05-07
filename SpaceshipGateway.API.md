# Spaceship.Gateway.API
## User

* **Login**: Recives the credential for login and return a JWT Key (work in progress)
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/1b7147b4-0138-4c1d-aa49-56152e55366f)

* **PostUser**: Recives a UserModel to create a new User, if there are any problens when creating the User, it will return a Bad Request wuth the problens with the entity
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/0e283f34-cfd8-4b48-9e7d-b1831c5484db)

* **PutInfoUser**: Recives a UpdateInfoModel that conteins the Information to update the information of the User, it will return a Bad Request wuth the problens with the entity or Not Found if the User doesn't exists
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/be458456-4cc9-4ea8-918b-7794853da5f8)

* **PutLoginUser**: Recives a UpdateLoginModel that conteins the Information to update the login of the User, it will return a Bad Request wuth the problens with the entity or Not Found if the User doesn't exists
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/ee8fc474-abaa-4abd-b0b7-732dc4364621)

* **DeleteUser**: will reccive a Guid and retuns No Content if the user was deleted or Bad Request if not
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/143cf964-c2c0-4777-9ff3-4e5b65988092)


## Spaceship
* **CreateSpaceship**: Recives a SpaceshipModel to create a new User, if there are any problens when creating the Spaceship, it will return a Bad Request wuth the problens with the entity
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/25ee3e52-dd61-482b-9d7a-525af84c4be2)

* **GetNewSpaceships**: Returns a list of 3 spaceships whith random stats, otherwise retuns a Bad Request
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/5345bdf5-45a8-4a96-b44d-7b2e365f876e)

* **RankUp**: Returns a Spaceship with the rank upgraded, otherwise returns a Bad Request with the problens of the entity
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/9621b35f-940a-43e4-b8d2-1105a294ff89)

* **Repair**: Returns a repaired Spaceship, otherwise returns a Bad Request with the problens of the entity
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/6b40b031-5499-42cb-a2dd-24c7f4f2bf69)

* **DeleteSpaceship**: will reccive a Guid and retuns No Content if the user was deleted or Bad Request if not
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/00c36438-32b7-408b-ae01-65c3f03845f2)

## Mission

* **GetMission**: Retuns a list of 3 MissionModel with random Dificulty and Materials
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/6eeedbbb-e8c9-4d9f-a43d-9b36186311f4)

* **StartMission**: Recives a MissionModel and retuns No Content
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/06121646-19cb-4799-8759-3f91871ad533)

* **EndMission**: Recives a Guid and returns No Content if the mission ended or Not Found if the mission wasn't found
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/4ee08b51-bc33-4e8f-8037-f464748056d6)

# Spaceship.Gateway.Data
## RabbitMq
* **IMessageProducer**: Interface for Producing a generic message
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/4173e80c-c8b6-441f-83a9-93de42bdf3cd)

* **MQProducer**: Implements a generic message publisher
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/e6a46e36-e314-4dc9-baa7-8c076d6a91e5)

## Repositories
* **SpaceshipMongDbSettings**: Settings for the connections with MongoDB repository
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/db6100c3-d265-4d25-a392-fb14f3e454d6)

* **SpaceshipMySQLContext**: Configuration Of Entity Framework and relations
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/79b91f29-40c0-4f2d-b4ef-ddccb4a492ca)

# Domain

## Entities

### User
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/60dc991d-5781-49bd-90b5-8ce965e9bd44)

* **UpdateInfo**: Recives a name and Address, updates the Name and Address of the User and verifis if its is valid, if not, adds the respective notifications to the Notification List
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/24719940-7ff4-4ee6-94dd-54a60240c1cd)

* **Update Login**: Recives a Login, updates the Login of the User and verifis if its is valid, if not, adds the respective notifications to the Notification List
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/5090696a-2d79-4a42-9404-0041f7d94167)

* **AddMaterial**: Recives a Material and adds Material to the User
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/a0d87289-89c6-470a-be83-d1e84a67dc5d)

* **RepairSpaceship**: Recives the cost of the repair,if you have 0 Currency adds a notification and return 0, if the cost is grater than the Currency owned set the currency to 0 and returns the residual amount, the user has enough Currency subtract the cost and return the cost
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/ba7201e0-50dd-49bc-8cae-b31ac4dd1aec)

* **RankUpSpaceship**: Recives a Material, verofies if the User has enough material to Rank Up the spaceship, if not add a Notification, if it has, Remove the Material cost from the User
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/6e3bbdca-e025-4a38-a90e-b687dc83e12e)

* **AddNotification**: Recives a key and a message, concatenate the string and adds it to the Notifications List
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/249b8b78-1314-4cf9-91e7-cee413499040)

* **IsValid**: Verifies if the user information is valid
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/655420a6-8aea-4807-8a25-dc6cea98cd12)

### Spaceship
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/722afba1-e0f3-4c22-b569-2e9877528577)

* **Repair**: Recives a porcentage of the repaiar and set the repiar porcentage to that amount
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/45c40929-133b-47a6-afce-442981185a48)

* **TakeDamage**: Recives a damage and updates the Stats 
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/a766c0dd-547c-4b67-8114-edd188aea309)

* **RankUp**: If the Rank is at 5 add a notification, else Rank Up the spaceship and return the material cost to Rank Up
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/50e01b7c-55bb-46d9-9145-b617c10ece7d)

* **SendOnMission**: Recives a Mission, set the MissionEnd to equals the Mission.MissionEnd, set the idle to false
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/172ff839-7495-42ab-8df0-5d4b99909eaa)

* **ReturnFromMission**: Set the Idle to true
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/112412ef-dd40-4f5a-92c2-9b277bea61a5)

* **AddNotification**: Recives a key and a message, concatenate the string and adds it to the Notifications List
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/a3900d74-f845-4dfb-af3d-0089c4625986)

* **IsValid**: Verifies if the user information is valid
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/99c158f0-2287-4553-b167-38f820d4e2f7)

### Mission
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/abc36c51-7c8e-42c7-b1ab-08e6619fa80a)
 
* **FailChace**: Recives the spaceship Status and calculates if the Mission faliled or not
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/298a08d1-7b49-48d3-b897-5a07cf1ecc2b)

* **DamageTaken**: Recives the spaceship Status and calculates the damage the spaceship will recive
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/b7e6e9e0-320a-4fac-b120-cc7c40c40c36)

* **Reward**: Calculates and returns the Materiel that the Mission yielded
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/a227e545-6677-47f8-b289-67acf0d5931d)

## Profiles

* **SpaceshipProfiles**: Implements the mapping betwing Models and Domain Entities
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/a7afb248-6fe9-4075-ac19-8dd6b673b423)

## ValueObjects

### Address
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/15e4a2b7-b318-4534-890e-5fe844775e2a)

### Dificulty
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/52616238-9b7f-4653-ba37-7b77268f1145)
### Email
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/37692f1d-1a44-45fc-9530-8e4b993229bd)
* **IsValid**: Implements a Regex to validate the email
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/f55a6e5e-8985-42c1-b691-3351ee3fb3e4)

### Login
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/c33cd9aa-e7cb-4967-8cb6-4899780a2a0d)

### Material
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/15b1a717-e32f-426c-94f6-c08f9021c3d3)

* **AddMaterial**: Recives the currency, cristal and metal to add to the Material
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/0be4083e-3be4-46cd-a13b-49fa6383974e)

* **RemoveMaterial**: Recives the currency, cristal and metal to remove from the Material
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/d2d7a04f-d664-471b-a330-8243e8b38fd0)

## Name 
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/69942fa6-cccf-4320-92a0-f423ef0ab74f)

## Status
Calculates the Repair on Entity creation
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/6dce6d24-b98d-473b-b06c-7580da0ef34a)

* **Repair**: Recives a porcetage and calculates the HP replenished
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/a4e426b7-b20b-4313-a576-98d6fdfecc2a)

* **TakeDamage**: Recives the amount of damage and if its grater then the CurrentHP setis the HP to 0 else tkases out of th CurrentHP
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/77169ca8-18f7-45d0-8afa-9f9d3e10e190)

* **RankUp**: Adds one Rank and Damage to the Status
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/54bde3a5-9cef-4aa3-9995-19b92da2be90)

# Spaceship.Gateway.Services
##Interfaces
* **IMissonService**
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/32f40682-6b22-4d19-aea6-81221cb806b0)
* **ISpaceshipService**
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/70506163-9eed-445b-bd48-cc7e850866de)
* **IUserService**
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/b63e6006-f7da-4c1e-9d10-7c8a955bbc0e)

## Services

### MissionService
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/6ee586a0-9942-4354-b3ec-4af5ed0df7f4)

* **CreateMissionsAsync**: Gets a IEnumerable of MissionModel from a url and returns the IEnumerable
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/372be4b2-813e-45be-ad06-c264abfba324)

* **StartMission**: Recives a MissionModel, Maps to the Mission Entity, gets the spaceship from the database, send the spaceship on mission, send the message to Rabbit MQ, update the Spaceship and insert the Mission into MongoDb
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/75185934-b131-4318-97e6-3c9e4c9f3abf)

* **EndMission**: Recives a Mission Guid, gets the mission from MongoDb, and the respective Spaceship and User from MySQL, calculates the failchance, if it fails calculates the damege, aplies to the spaceship and updates it, els calculates the damage taken, adds the reward to the user and updates both on MySQL and retuns true
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/fbee9d84-e41a-408b-913d-be06ab9ea6b7)

### SpaceshipServices
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/5220d1ea-b02c-4d71-8f37-8349c6ebbbaa)

* **DeleteSpaceshipAsync**: Verifies if a Spaceship exists, if not return false, else Delete the Spaceship, updates the Spaceship on MySQL and return true
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/93eaeab6-3146-45ed-9f9c-9d44055a11e2)

* **GetAllSpaceshipsAsync**: Gets all Spaceships of a User
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/c9871a2c-4ba1-4300-b0af-83019c5536eb)

* **GetNewSpaceshipsAsync**: Gets a List of spaceships from a URL and returns it
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/66b67b7d-e462-4269-a501-00edefccad3d)

* **PostSpaceAsync**: Recives a SpaceshipModel, finds the User, uf the user is not found retur null, else map the Model to a Spaceship Entity, if there are any Notifications return the spaceship, else, add the spaceship o the Mysql Database and returns the Spaceship
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/97846a97-62e1-4f79-8491-ba96453844a1)

* **RankUp** Recives a Spaceship Id, find the spaceship and the user on the database, if the spaceship or user are null return null, rank the Spaceship up and get the necessary Material, take the Material cost from the User, if there are any notifications from the User, add then to the Spaceship and return it, else update the Databases and return the spaceship
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/a2ee8239-b54e-4315-b3a5-6148aa7e9156)

* **Repair** Recives a Spaceship Guid,find the spaceship and the user on the database, if the spaceship or user are null return null,verifies if the Spaceship is at full HP, if it is, add a notification and return the Spaceship, else calculate the porcentage of the damage repairedand repairs the Spaceship, if there are any notifications from the User, add then to the Spaceship and return it, else update the Databases and return the spaceship
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/e399d993-961d-4ce5-a916-76f4ffcd5874)

## UserService
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/88acacf0-3500-4441-89ee-6e89a074c1d5)

* **AddUserAsync**: Recives a UserModel, Map it to User Entity, Verifies if there is a User with the same Username, if it does, add a Notification and return the User else, verifies agin if there are any Notifications, if there are, return the user, if not add the user to the MySQL Database and retirn the user
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/dfcd9dde-2e9e-4a2d-9499-bd1196861e24)

* **DeleteUserAsync**: Recives a User Guid, verifies if the user exisists, if not return false, else delete the User, update the database and return true
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/267cb8b6-07d6-48c8-b558-6c8529974604)

* **UpdateInfoUserAsync**: Recives a UpdateInfoModel, verifies if the user exists and if not return null, map the Name and Address and update the user information, if the User has any notifications return the user, else updathe the User on the database and return the User
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/05f08a6e-03e7-4be0-979a-61af0ac7d663)

* **UpdateLoginUserAsync**: Recives a UpdateLoginModel, verifies if the user exists and if not return null, map the Login and update the User Login, if the User has any notifications return the User, else updathe the User on the database and return the User
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/596b109d-d8b6-4060-8b05-da663078f78b)

# Spaceship.Gateway.Security (work in progress)

# Spaceship.Gateway.Extensions

## HttpClientExtensions
* **GetList** Recives a Url and returns a IEnumerable of a generic Class
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/a63621e3-8e69-48fc-be95-94e652da26de)

* **Get** Recives a URL and retuns a Generic Class
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/41a138eb-88b8-464d-b892-d2bf24bcb65f)

* **Post** Recives a Url and a Generic object and sends it to specified Url, i could return a Object
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/adc61a0d-782c-43b5-9105-11e4c9dca78a)

# Spaceship.Gateway.Models

* Represents the models that the API Recives
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/245303a8-8ac6-4d57-bddf-b37a34e2da08)

# Spaceship.Gateway.Shared

## Entity
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/0a03548d-58f4-4254-bd90-6c1da400032d)
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/06145c49-0acf-4e97-ab90-7a5ab30552b5)

## ValueObjects
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/f57202c7-2f92-4318-9f41-e4a4f5273426)
