# Process
NOTE: This is specific to A3 at the moment, this process will change when we have a better idea of how the Reforger/A4 system will work.
## Create Mission and add to missionDB
Upload to the missionDB will be via either the discord bot via the `/upload` command, or directly to the mission tool on the website.  
Expected to be primarily via discord similar to current set up. 

![image](https://user-images.githubusercontent.com/5899996/174461738-dad5e6d7-5a07-47ca-80ee-de4841ba8156.png)

## Ingest
* Ingest to the server will place the mission file on the `gameserver.bourbonwarfare.com`.  
* This will firstly check the misson file naming to see that it matches the required naming convention.  
* Feedback to the user at this time that the file has been uploaded and that the server is starting testing. This will happen behind the scene and report back to the user via discord when completed. 
* The mission file will be opened and the information from the mission files read. Information requried for the missionDB will be extracted. 
* Quick test to make sure that all required aspects of the mission are completed. 
* Feedback to user on the discord. 

![image](https://user-images.githubusercontent.com/5899996/174461745-f8fd90cb-24cd-492d-8904-72a8f3cd9739.png)

## Testing

![image](https://user-images.githubusercontent.com/5899996/174461754-008e5da9-be3c-400d-bd52-1580a1991b25.png)

![image](https://user-images.githubusercontent.com/5899996/174461762-6167a56b-501d-43f1-ab86-c878ed859fc2.png)