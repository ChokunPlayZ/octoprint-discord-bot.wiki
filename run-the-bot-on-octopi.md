
# Running the bot on Octopi
so running the bot on octopi is quite simple

## logging in to your octopi
open up Terminal or Command Prompt for windows user
type 
```
ssh pi@<your raspberry pi ip address>
```
then you will be ask for a password the default one is `raspberry`

when you're logged in, then update the pi
```
sudo apt update -y && sudo apt upgrade -y
```

## get all the required package
### install nodejs 16
download nodejs 16 package by typing the following command
 ```
  curl -sSL https://deb.nodesource.com/setup_16.x | sudo bash -
  ```
  then install it using this command
 ```
  sudo apt install -y nodejs
 ```
 verify your install by using this command
 ```
 node --version
 ```
 the version should be `v16.x.x`
## Downloading the code
type this following command into the octopi ssh session
```
git clone https://github.com/ChokunPlayZ/octoprint-discord-bot.git
```
the files should be saved in a folder named `octoprint-discord-bot`

## Setting the code to run at startup
you don't want to ssh into the pi every time you start it up so service is needed to make the bot start up as soon as the pi finish booting
first, let's create the service
type this following command into your raspberry terminal
```
sudo nano /lib/systemd/system/octoprintbot.service
```
"octoprintbot" bot can be replace with something you will remember!
then paste the following content into your ssh session
```
[Unit]
Description=Discord Octoprint Bot By ChokunPlayZ
After=multi-user.target

[Service]
Type=idle
ExecStart=/bin/bash -c 'exec /usr/bin/node /home/pi/octoprint-discord-bot/index.js >> /home/pi/octoprint-discord-bot/botlog.log 2>&1'
WorkingDirectory=/home/pi/octoprint-discord-bot

[Install]
WantedBy=multi-user.target
```
then save the file and run this following command
```
sudo chmod 644 /lib/systemd/system/alexa.service 
sudo systemctl daemon-reload
```

**BEFORE YOU CONTIUNE MAKE SURE THAT THE BOT IS CONFIGURE CORRECTLY**
see how to configure your bot

these commands will make sure that your system can see the file and run it!
next we will make the bot start at startup by running this command
```
sudo systemctl enable octoprintbot
```
and run the bot
```
sudo systemctl start octoprintbot
```
the bot should come online if not run this following command to see what is wrong
```
sudo systemctl status octoprintbot
```
to reload the bot run this command
```
sudo systemctl restart octoprintbot
```
