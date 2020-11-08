## 1. Get the files

### Option A: The latest and greatest! (Git clones)
Here are 3 ways you can do this:
#### GitHub Desktop Route (GUI)  
  - Make sure you have GitHub Desktop installed
  - In the toolbar, click `File` -> `Clone repository...`
    - Alternatively use the keyboard shortcut **Ctrl+Shift+O**
  - Click on the **URL** tab, and paste in `https://github.com/Descended/MaplestoryDiscBot`
  - Set the **Local path** as the folder where you want the bot source code to be stored
  - Click **Clone**

#### Sourcetree Route (GUI)  
  - Make sure you have Sourcetree installed
  - In the toolbar, click `File` -> `Clone/New...`
    - Alternatively use the keyboard shortcut **Ctrl+N**
  - In the **Source Path/URL** field, paste in `https://github.com/Descended/MaplestoryDiscBot`
  - In the **Destination Path** field, select the folder where you want the bot source code to be stored
  - Click **Clone**

#### Command Line Route
  - Make sure you have `Git` installed
    - You can use the following command: `choco install git` if you are using Chocolatey to manage your software
    - Otherwise, install using the instructions from the [Git Website](https://git-scm.com/)
  - Navigate to the folder you want to use
    - E.g. `cd server_tools/my_bot`
  - Clone the repository
    - HTTPS: `git clone https://github.com/Descended/MaplestoryDiscBot.git`
    - SSH: `git clone git@github.com:Descended/MaplestoryDiscBot.git`
    - GitHub CLI: `gh repo clone Descended/MaplestoryDiscBot`


### Option B: Official releases (zip files)
Alternatively, you may choose to download the stable releases.  
Go to the [release page](https://github.com/Descended/MaplestoryDiscBot/releases) to find all the source code archives.

---
## 2. Generate A Token  
#### Creating a New Discord Application/Bot:  
  - Visit the [Discord Developer Portal](https://discord.com/developers/applications).
    - Login (if applicable).
  - Click on the **New Application** button, at the top right of the page.
    - Enter your desired application name.
  - Make sure the new application that you've just created is currently selected (which should automatically be the case)
    - Select **Bot** in the left side-panel.
  - Click on the **Add Bot** button (under the **Build-A-Bot** section), at the top right of the page. 
  - Under **Token**, click on the **Copy** button to have it added to your clipboard. :octocat:
    - Note: Scroll down to `SERVER MEMBER INTENTS` and enable it for the bot to access role adding feature!
---
## 3. Configure The Bot
**PLEASE CONFIGURE THE BOT PRIOR TO FIRST USE**  
You will need to fill in the required fields in the config file before running the bot for the first time.  

**Configuration file path: `src/settings/Config.py`**  
  - The config file has all the required fields marked out as **REQUIRED**.  
  - The config file has all its fields explained with comments.   
  
**NOTE:** This bot assumes that it is run on the same machine as the private server & its database.
  - This behaviour may be altered in the config file as well.  

## 4. Installing the Web Api
  **The Web Api is used to establish a connection between the Discord bot and the Maplestory Source.**
### Option A: Maven-based Project
  - Head to [start.spring.io](https://start.spring.io/#!type=maven-project&language=java&platformVersion=2.3.5.RELEASE&packaging=jar&jvmVersion=1.8&groupId=com.Spirit&artifactId=API&name=Spirit&description=Web%20Api&packageName=com.Spirit.API&dependencies=web)  
    - Change the java version to the one you're using and make sure "Spring Web" is in the dependencies list.  
    - If your project is not a maven project visit [this](https://www.jetbrains.com/help/idea/convert-a-regular-project-into-a-maven-project.html) tutorial by Jetbrains  
    - Grab the pom.xml from the generated zip file.
    - Put the contents in the pom.xml of your Maplestory source
    - Maven should automatically import everything thats needed, if this is not the case opent he Maven tab and click on "Reimport all Maven Projects"

### Option B: Manual Dependency Management
... You're on your own for this (unless someone wishes to contribute documentation).


## 4.1. Setting up the Web Api

  - After installing make a new folder where you handle everything for the Api.
  - Make a new file called ApiApplication with the following code:
  
```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
   
@SpringBootApplication
public class ApiApplication { 
    public static void init() {
        SpringApplication.run(ApiApplication.class);
    }
}  
```
  - Now head to this [page](https://github.com/Descended/MaplestoryDiscBot/releases/tag/v0.1.1-alpha) and download the premade Api functions or make your own

  - After that go to the class that launches your Maplestory server and add: 
```java
ApiApplication.init();
```
  




