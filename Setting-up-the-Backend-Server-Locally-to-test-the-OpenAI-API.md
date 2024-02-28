Hi guys! I wanted to make a tutorial to get you set up with trying the OpenAI API. Here's what you need to do to get it up and running locally.

## Set up the OpenAI API Key
You can ask me for my API Key for this. You will need to set this key up as an environmental value named 'OPENAI_API_KEY' in your .zshrc file (if you are on MAC). Here is a [link](https://help.openai.com/en/articles/5112595-best-practices-for-api-key-safety) directly from OpenAI on how to do this in both Windows and Mac. Since I believe all of us use Macs in our group, I'll give a quick tutorial here.

DO NOT SET THIS VARIABLE IN THE CODE YOU PUSH TO GITHUB, if you push code with the OPENAI_API_KEY, OpenAI will block the key and we'll need to set up another key. 

If on Mac, open your .zshrc, which should be in your '~' root directory. Open it in the terminal with VIM or whatever text editor tool you want.

Insert the line 

"export OPENAI_API_KEY='<api-key-ask-cris-for-this>'" (EXCLUDING THE "s)

and save + exit the file.

Then in the terminal, run 

source ~/.zshrc 

to update your shell. Congrats! Your environmental variable is now all set up!

## Checkout the openai_api branch
First, checkout the openai_api branch, and go to the flask_backend directory.

## Set up a python .venv
Now it's time to set up our Python Virtual Environment (venv).

Run this command in your terminal. Make sure you are in the 'flask_backend' directory!

python3 -m venv .venv

You should have you're .venv! The '.' in front of the name of the file will make it so that the file will not show if you do the 'ls' command as the '.' indicates that the file is a hidden file. Regardless, the file will be there and should be visible in VSCode or whatever IDE you are using.

## Activate your venv
To activate your new .venv, run the command 

source .venv/bin/activate

in the same directory as your .venv file (which should be in your 'flask_backend' directory), which will activate your virtual environment. To deactivate it, simply type 

deactivate

in the terminal.

## Download the dependencies for the backend server
Once your .venv is on, run the command "pip install -r requirements.txt". This should fully install all the dependencies needed to run the backend server.

## Run the app.py file
You can do this by running the command:

python3 app.py

Make sure again that you are in the 'flask_backend' directory. 

If everything is all set, you should be all set to test your OpenAI API!
You can do this by running cURL commands in the following form/with the following headers:
<img width="620" alt="Screenshot 2024-02-28 at 1 15 25 AM" src="https://github.com/SCBSSS/SCBSSS/assets/135974225/e86083e9-59b3-465a-8e0a-178a9e530cf3">

Follow in the following form: 
"curl -X POST http://127.0.0.1:5000/summarize-entry ...
The first part you see in the picture is a journal entry I made up, and the second part is the output from the OpenAI API, which is the summary of the journal entry I input.

### NOTE
Don't use the OpenAI API call too much - the key has a certain amounts of credits on it before it won't allow further use without paying for extra credits for the month. 

Have fun playing with around with it/developing with it, and reach out with any questions if you need anything.

DM me on Discord if you want the API key to play around with for now.

Worm regards,

CS