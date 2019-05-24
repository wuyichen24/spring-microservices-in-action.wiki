## Overview
- [**Step 1: Sign Up on Splunk Website**](#step-1-sign-up-on-splunk-website)
- [**Step 2: Download Splunk Free**](#step-2-download-splunk-free)
- [**Step 3: Install Splunk Enterprise on Mac OS**](#step-3-install-splunk-enterprise-on-mac-os)
   - [Step 3.1: Open `dmg` file](#step-31-open-dmg-file)
   - [Step 3.2: Click the Install Splunk icon and follow the steps](#step-32-click-the-install-splunk-icon-and-follow-the-steps)
   - [Step 3.3: Set up the administrator's username and password](#step-33-set-up-the-administrators-username-and-password)
- [**Step 4: Login Splunk Web Portal**](#step-4-login-splunk-web-portal)
- [**Manage Splunk by CLI**](#manage-splunk-by-cli-command-line-interface)
- [**References**](#references)

---

## Step 1: Sign Up on Splunk Website
![](https://github.com/wuyichen24/spring-microservices-in-action/blob/master/readme/pics/splunk/splunk-signup.png)
- [Create Your Account](https://www.splunk.com/page/sign_up?redirecturl=https://www.splunk.com/)

## Step 2: Download Splunk Free
- [Splunk Enterprise 7.2.6](https://www.splunk.com/en_us/download/splunk-enterprise.html)
![](https://github.com/wuyichen24/spring-microservices-in-action/blob/master/readme/pics/splunk/splunk-download.png)

## Step 3: Install Splunk Enterprise on Mac OS
### Step 3.1: Open `dmg` file
### Step 3.2: Click the Install Splunk icon and follow the steps
![](https://github.com/wuyichen24/spring-microservices-in-action/blob/master/readme/pics/splunk/splunk-open-dmg.png)

### Step 3.3: Set up the administrator's username and password
![](https://github.com/wuyichen24/spring-microservices-in-action/blob/master/readme/pics/splunk/splunk-set-administrator.png)

## Step 4: Login Splunk Web Portal
- http://localhost:8000
![](https://github.com/wuyichen24/spring-microservices-in-action/blob/master/readme/pics/splunk/splunk-login.png)
- Use the administrator's username and password to log in.

---

## Manage Splunk by CLI (Command-Line Interface)
### The path of Splunk CLI file (Mac OS): 
`/Applications/splunk/bin/splunk`

### Common commands
- **Manage Splunk server**
   - Start server: `./splunk start`
   - Stop server: `./splunk stop`
   - Restart server: `./splunk restart`
   - Check server's status: `./splunk status`
- **Manage apps**
   - Add an app: `./splunk create app [appname] -auth <username>:<password>`
   - Remove an app: `./splunk remove app [appname] -auth <username>:<password>`
- **Manage data inputs**
   - Add a data input
      - UDP: `./splunk add udp [portnumber]`
      - TCP: `./splunk add tcp [portnumber]` 
   - Remove a data input:
      - UDP: `./splunk remove udp [portnumber]` 
      - TCP: `./splunk remove tcp [portnumber]`
- **Run a command with authentication**
   - Append `-auth <username>:<password>` at the end of the command.

---

## References
- [About the CLI](https://docs.splunk.com/Documentation/Splunk/7.2.6/Admin/AbouttheCLI)
- [Get data from TCP and UDP ports](https://docs.splunk.com/Documentation/Splunk/7.2.4/Data/Monitornetworkports)
- [Manage app and add-on objects](https://docs.splunk.com/Documentation/Splunk/7.2.6/Admin/Managingappobjects)
