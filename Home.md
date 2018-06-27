Welcome to the PROTrainer!

# How to setup and run PROTrainer

## Setup
### 1. Install python 3 and make sure to add it to your environment variables path.
Download and install link:
 - https://www.python.org/downloads/
    - In order to add things to your path follow this tutorial:
       - https://superuser.com/questions/949560/how-do-i-set-system-environment-variables-in-windows-10
       or
       - https://www.java.com/en/download/help/path.xml


### 2. Create a virtual environment:
`virtualenv -p python3 venv`
 - (Preferably you navigate to the PROTrainer directory.)


### 3. Activate your virtual environment:
`source venv/bin/activate`


### 4. Install requirements
Navigate to the PROTrainer directory.
`pip install -r requirements.txt`


### 5. Add the following directory to the environment variables path:
`<your_specific_path_to_the_protrainer_directory>\PROTrainer\radon\pytesseract`
 - e.x.: `C:\Users\<username>\Documents\GitHub\PROTrainer\radon\pytesseract`

## Run

