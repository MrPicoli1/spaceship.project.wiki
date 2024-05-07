# Spaceship.GAteway.API
## User

###Implements a Login, Post User, Put Info user, Put Login User and Delete User

* **Login **: Recives the credential for login and return a JWT Key (work in progress)
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/1b7147b4-0138-4c1d-aa49-56152e55366f)

* **Post User**: Recives a UserModel to create a new User, if there are any problens when creating the User, it will return a Bad Request wuth the problens with the entity
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/0e283f34-cfd8-4b48-9e7d-b1831c5484db)

* **Put Info User**: Recives a UpdateInfoModel that conteins the Information to update the information of the User, it will return a Bad Request wuth the problens with the entity or Not Found if the User doesn't exists
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/be458456-4cc9-4ea8-918b-7794853da5f8)

* **Put Login User**: Recives a UpdateLoginModel that conteins the Information to update the login of the User, it will return a Bad Request wuth the problens with the entity or Not Found if the User doesn't exists
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/ee8fc474-abaa-4abd-b0b7-732dc4364621)

* **Delete User**: will reccive a Guid and retuns No Content if the user was deleted or Bad Request if not
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/143cf964-c2c0-4777-9ff3-4e5b65988092)


## Spaceship

### Implements a Create Spaceship, Get New Spaceships, Rank Up, Repair and Delete Spaceship 

* **Create Spaceship**: Recives a SpaceshipModel to create a new User, if there are any problens when creating the Spaceship, it will return a Bad Request wuth the problens with the entity
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/25ee3e52-dd61-482b-9d7a-525af84c4be2)

* **Get New Spaceships**: Returns a list of 3 spaceships whith random stats, otherwise retuns a Bad Request
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/5345bdf5-45a8-4a96-b44d-7b2e365f876e)

* **Rank Up**: Returns a Spaceship with the rank upgraded, otherwise returns a Bad Request with the problens of the entity
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/9621b35f-940a-43e4-b8d2-1105a294ff89)

* **Repair**: Returns a repaired Spaceship, otherwise returns a Bad Request with the problens of the entity
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/6b40b031-5499-42cb-a2dd-24c7f4f2bf69)

* **Delete Spaceship**: will reccive a Guid and retuns No Content if the user was deleted or Bad Request if not
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/00c36438-32b7-408b-ae01-65c3f03845f2)

## Mission

### Implements Get Mission, Start Mission and End Mission

* **Get Mission**: Retuns a list of 3 MissionModel with random Dificulty and Materials
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/6eeedbbb-e8c9-4d9f-a43d-9b36186311f4)

* **Start Mission**: Recives a MissionModel and retuns No Content
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/06121646-19cb-4799-8759-3f91871ad533)

* **End Mission**: Recives a Guid and returns No Content if the mission ended or Not Found if the mission wasn't found
![image](https://github.com/MrPicoli1/spaceship.project/assets/83010918/4ee08b51-bc33-4e8f-8037-f464748056d6)

# 
