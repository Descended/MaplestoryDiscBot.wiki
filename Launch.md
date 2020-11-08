# Instructions to start running the bot
### Auto-launch Method:
Run the batch file `start.bat`  
  - Follow through the on-screen instructions.  

Note: If you would like the bot to restart itself on crashes, un-comment out lines 26-27 & 34-35.

---
### Manual launch Method:
#### Option A: Using the virtual environment
The virtual environment is part of the repository (as of time of writing).  
You may use it after cloning without needing to set it up yourself.
##### Command Prompt route:
  - Activate the virtual environment using the following command: `call venv\scripts\activate.bat`
    - Note: You can deactivate the venv by using the command `deactivate`
  - Use the command `venv\scripts\python src/Main.py` to run
##### PowerShell route: 
  - Activate the virtual environment using the following command: `venv\scripts\activate`
    - Note: You can deactivate the venv by using the command `deactivate`
  - Use the command `venv\scripts\python src/Main.py` to run  
    
  
#### Option B: Using the global environment
  - `python src/Main.py`