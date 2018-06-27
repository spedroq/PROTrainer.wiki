```
               _____  _____   ____ _______        _                    
              |  __ \|  __ \ /____\__   __|      (_)                   
              | |__) | |__) |______| | | |_ __ __ _ _ _    ___ _ __    
              |  ___/|  _  /|_(__)_| | | '__/ _` | | '_ \ / _ \ '__| 
              | |    | | \ \|      | | | | | (_| | | | | |  __/ |    
              |_|    |_|  \_\\____/  |_|_|  \__,_|_|_| |_|\___|_|    
                                                                             
                               @@@@@@@@@@@@@@    
                            @@@@############@@@@    
                           @@@################@@@        
                          @@####################@@   
                         @@######################@@  
                        @@########################@@   
                       @@#########@@@@@@@@#########@@  
                       @@########@@      @@########@@   
                       @@#######@@  @@@@  @@#######@@   
                       @@@@@@@@@@@  @@@@  @@@@@@@@@@@ 
                       @@       @@  @@@@  @@       @@    
                       @@        @@      @@        @@    
                       @@         @@@@@@@@         @@     
                        @@                        @@     
                         @@                      @@      
                          @@                    @@  
                           @@@                @@@   
                            @@@@            @@@@     
                               @@@@@@@@@@@@@@  
```   
                                                                               

## Setup
### 1. Install python 3 and make sure to add it to your environment variables path.
Download link:
 - https://www.python.org/downloads/

In order to add things to your path follow this tutorial:
 - https://superuser.com/questions/949560/how-do-i-set-system-environment-variables-in-windows-10
or
 - https://www.java.com/en/download/help/path.xml


### 2. Create a virtual environment and activate it:
To create a virtual environment run the following command:
 - `virtualenv -p python3 venv`
 - (Preferably you navigate to the PROTrainer directory.)

To activate your virtual environment run the following command:
 - `source venv/bin/activate`


### 3. Install requirements
Navigate to the PROTrainer directory.

Run the following command to install the required packages:
 - `pip install -r requirements.txt`


### 4. Add the following directory to the environment variables path:
Add the the directory `radon\pytesseract` to your environment variables path:
 - `<your_specific_path_to_the_protrainer_directory>\PROTrainer\radon\pytesseract`
    - e.x.: `C:\Users\<username>\Documents\GitHub\PROTrainer\radon\pytesseract`

## Run

You need to run `main.py`.

## Controls

#### `CAPS LOCK`
Toggles between Pause and Play. If you press `CAPS LOCK` and the bot is paused it will continue its sequence, otherwise it pauses the bot.

NOTE: The bot starts paused by default, you need to press `CAPS LOCK` to start it.

#### `P`
Cycles through the different Run Modes.
   - Check [Run Modes](https://github.com/spedroq/PROTrainer/wiki/Run-Modes) for more details about all possible modes.
