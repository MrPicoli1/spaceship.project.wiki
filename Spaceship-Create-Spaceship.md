# Spaceship.GAteway.API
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


