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
                                                                               
WARNING: DO NOT RUN THIS FOR PROLONGED PERIODS OF TIME, YOU MIGHT GET BANNED IF YOU ARE NOT CAREFUL AND WE ARE NOT RESPONSIBLE FOR IT. THIS WAS JUST MADE AS A JOKE BACAUSE WE CAN. LOL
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
Remember to restart the terminal (cmd) after adding paths to your environment variables path in order to use them. 😄 

## Run

You need to run `main.py`.

## Controls

#### `CAPS LOCK`
Toggles between Pause and Play. If you press `CAPS LOCK` and the bot is paused it will continue its sequence, otherwise it pauses the bot.

NOTE: The bot starts paused by default, you need to press `CAPS LOCK` to start it.

#### `P`
Cycles through the different Run Modes.
   - Check [Run Modes](https://github.com/spedroq/PROTrainer/wiki/Run-Modes) for more details about all possible modes.

#### `F7` & `F8`
Creates and deletes a window to limit the area viewed by the bot. 
 - This is extremely useful to reduce noise in the image that hinders the text recognition reliability. This also makes the image recognition faster since it reduces the number of pixels it has to analyse. So this makes the bot faster and more reliable at reacting to events such as recognising a Pokemon or that your have ran out of PP.

##### Usage
To make a window:
* Press `F7` and press the `left-mouse button` on the top left corner of your desired window.
* Press `F7` and press the `left-mouse button` on the bottom right corner of your desired window.

To reset the window:
* Press `F8` and press the `left-mouse button` anywhere to reset the window that was previously set.
