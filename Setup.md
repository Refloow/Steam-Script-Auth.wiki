
#### **`Download the bot master branch by going to main page and click on code > Download ZIP`**
![Download Image](https://github.com/OSL-Works/Steam-Card-Bot-PRO/blob/master/.github/guideIMGS/img1.png?raw=true)<br> <br> _Don't forget to leave an star on the repo,
 without that bot wont work, but for real tho we push updates based on the engagement_<br>
**Now when that's done lets start with the installation** <br> <br>  ![Leave an star on the github repo](https://github.com/OSL-Works/Steam-Card-Bot-PRO/blob/master/.github/guideIMGS/LeaveAnStar.png?raw=true)<br><br>

## Prerequisites (What bot require to start)

<br>

<img src="https://github.com/OSL-Works/Steam-Card-Bot-PRO/blob/master/.github/guideIMGS/LogoNodeJS.png?raw=true" alt="NodeJS" width="236" height="144.4">

<br>

### **`NodeJS`**
_Download and install nodejs_<br>

**Windows / Mac / Linux**<br>
**Download from https://nodejs.org/ <br>(Version recommended for most users) - this can change.**

**Stabile version for the project is v15.2.1, there might be issues with v14.**
[node-v15.2.1-x64.msi](https://nodejs.org/dist/v15.2.1/node-v15.2.1-x64.msi)

<br>

### **`Text Editor`**

_Download and install text editor by choice_<br>

**Windows / Mac / Linux**<br>
**Recommended: https://www.sublimetext.com/3**

<br>

## Essentials (What you need to run the app)

**Steam Account**: <br>
**Shared Secret code** <br>
**Identity Secret code** <br>

edit the config in !authenticator/SETTINGS/config.js <br>
    // Account Credentials AREA <br>
<br>
    //----------------------------------------------------------------------------------------------- <br>
    USERNAME: "", // Name used to login to the account <br>
    PASSWORD: "", // Steam Account Password <br>
    SHAREDSECRET: "", // Code that can be found in {Steam64ID}maFile in SDA(Steam desktop Auth) <br>
    IDENTITYSECRET: "" // Code that can be found in {Steam64ID}maFile in SDA(Steam desktop Auth) <br>
<br>
<br>
Run install.bat (only first time you are setting up) <br>
than in !authenticator to use it to confirm all trades run <br>
<br>
accept_and_exit.bat (use this one if you know everything will work and u confirm a lot of trades in short amounts of time so the window auto closes) <br>
or <br>
accept_and_pause.bat (this one is recommended as it wont close it will report if any issues) <br>
<br>
