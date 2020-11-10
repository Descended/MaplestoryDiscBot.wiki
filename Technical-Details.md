### Technical Details
Changelog: [changelog.md](changelog.md)

|  | Targeted | Tested |
|---|---|---|
| Python | 3.6 | 3.6 |  

As of the time of writing, the Discord Python API only fully supports **Python 3.6**.  
This project is developed using **PyCharm Community Edition 2020**.  
The appropriate **requirements.txt** for setting up the **venv** has been included as part of the repository for your convenience.  

Do note that this bot works best with **HeavenMS**-based sources. There is a set of proprietary APIs that can be appended to a **HeavenMS**-based source to improve the functionality of this bot. (Details pending)  
Feature-rich APIs for **SwordieMS**-based sources may come in the future if there is sufficient demand.  

### About Commands

Notice that in `main.py` there is a client event `on_message(ctx)`. It passes incoming messages to the static method `CommandHandler.handle_commands(client, message)` in `command_handler.py`. The `handle_commands(client, message)` method then proceeds to loop through all commands in `command.py` and attempts for pass the message through all of them. When attempting to pass a message through a command, the decorator for commands `command_decorator.py` will have checks for whether the command name is correct, as well as other checks (courtesy of **Asura**).

#### Writing Commands

Commands in this bot follow a specific format (courtesy of **Asura**):

```py
@staticmethod
@command(
    cmd=["anycommandnamehere"],  # required; list of command aliases - single String allowed: cmd="my_command"
    toggle=Config.TOGGLE_ON_OFF['handle_foo'],  # optional; enable toggle on/off in config - MUST BE BOOL
    role = ["anyrole"]  # optional; restrict usage to this list of roles - single String allowed
    excl_channel = ["anychanel"]  # optional; ban the use of this command in these channels - single String allowed
    channel = ["anychanel"]  # optional; restrict usage to certain channels - single String allowed
)
async def handle_foo(client, txt_channel, author, msg, message) \
        -> "Description of commands go here":
    # CODE GOES HERE
    # await txt_channel.send("Some message")  # text sends are the reason for async command functions
    # return True for success
    # return False for failure
```

A gentle reminder that sending text to the Discord channel is quite a slow process, and Python is restricted by the GIL. So please, please, please remember to use `async` for all text sending.

### Verbose Advanced Logger

This bot has KOOKIIE's logger implemented as `generic_logger.py`.  
This is useful for debugging whilst developing new functionality.  
Most modules should already have it imported, so you can simply use the following functions:  
```py
# In increasing levels:
spirit_logger.debug("Debug message")
spirit_logger.info("Info message")
spirit_logger.warn("Warning message")
spirit_logger.error("Error message")
spirit_logger.critical("Critical message")
```

To use the logger in a new Python module, import it like this:  
```py
import src.generic_logger as logger

spirit_logger = logger.get_logger("anyname")
```

Note that you can also do `logger.get_logger("anyname.othername")` where the logger `anyname.othername` has a parent logger: `anyname`.  
This is currently implemented in the bot by having all non-`main` loggers to be children of the `command` logger. That way, we can turn these loggers on and off via the command logger.  

The commands for turning the logger on and off can be found in the [full command list](https://github.com/Descended/MaplestoryDiscBot/wiki/List-of-Commands).  