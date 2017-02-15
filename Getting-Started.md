# Docker Install

See "Manual Install" section below if needed for troubleshooting...

## One-time setup

1. [Install Docker](https://docs.docker.com/engine/installation/), if not already installed (for Windows & Mac, [Install Docker Toolbox](https://docs.docker.com/toolbox/overview/))

2. Install Git if not already done, and create a `git` directory in C:/users/NAME (Windows NOT /c/cygwin64/home/NAME--required for mapping volumes with Docker) or /home/NAME (Linux/Mac) 

3. Set Environment variables.  Set the following.  To make them persist, you can put them in your ~/.bashrc or ~/.bash_profile file (or set them via Windows Control Panel and reboot).

   `export HUBOT_NAME=john-bot` # Use your own name here, and add to a sourced in file to persist it, as mentioned above.

   `export HUBOT_SLACK_TOKEN=oxob-102069746902-EhBO8a3WdEHEtvgDSL7kPBQ4` # Use your own token here...

4. `#` Clone this repo

   `cd $HOME`

   `cd $USERPROFILE` # This is for Windows, but if you're on Linux this will be a no-op, so running both cd commands in this order should work for any OS

   `cd git`

   `git clone https://github.com/HewlettPackard/hpe-oneview-hubot.git`

   `git config --global http.proxy http://proxy.somesite.net:8088`  # This may be required if you are behind a proxy and encountered issues trying to clone the repo in the previous step - replace the URL/port with your proxy information

   `cd hpe-oneview-hubot`

5. `#` Log into Docker

   `docker login` # Enter your Docker credentials

6. `#` Docker Pull

   `./docker_pull.sh` # This should take a minute or 2 if you have not done it before, then just seconds thereafter...

7. `#` Run ./docker_run.sh for your first time.  It will copy the config file to your $USERPROFILE (Windows--C:/user/NAME) or $HOME (/home/NAME for Linux) directory, and let you update it with your OneView IP... 

   `./docker_run.sh` # and follow the instructions, namely....

    Welcome!  Looks like you're just getting started with hubot...
     * I just created a hubot/ directory in /c/Users/JESSE...
     * I just copied a config file to that directory...
    Now go ahead and make any changes to it then save it,
    then I'll get the hubot started...

    Press ENTER to continue...

   `#` Now update the IP and credentials and save the file...  Then follow the rest of the instructions...

   `# Press [ENTER]`

   `@my-bot list all hardware` # use your own name, e.g. @john-bot instead of @my-bot

   `# TO EXIT:`

   `^C, ENTER, exit`

   `-OR-`

   `# TO RESTART after a code change:`

   `^C, ENTER, /go.sh`

## Each time you pull from Git

1. `#` Pull from Git

   `cd ~/git/hpe-oneview-hubot/`

   `git pull --rebase origin master` # or just `git pull --rebase`

3. Run the container

   `./docker_run.sh` # and follow the instructions, namely....

   `# Press [ENTER]`

   `@my-bot list all server hardware` # use your own name, e.g. @john-bot instead of @my-bot

   `exit` # or ^C

   `# Press [ENTER]` # or ^C

   `exit`

   NOTE: To run it in slack:

   `./docker_run.sh -a slack`

# Manual Install

NOTES for Windows (Cygwin) installs:
* Remove 'sudo' from any of the commands, or first run `alias sudo=""`
* Start Cygwin as Administrator by right-clicking the icon and selecting Run as administrator...

To get started with this project clone this repo, install node.js and npm and install Hubot.

1. `#` Clone this repo.

   `cd $HOME`

   `cd $USERPROFILE` # This is for Windows, but if you're on Linux this will be a no-op, so running both cd commands in this order should work for any OS

   `mkdir git` #if not already created...

   `cd git`

   `git clone https://github.com/HewlettPackard/hpe-oneview-hubot.git`

   `cd hpe-oneview-hubot`

2. `#` Install node.js v6.9.1 and npm v3.10.8: [https://docs.npmjs.com/getting-started/installing-node](https://docs.npmjs.com/getting-started/installing-node).

   For Windows, install [node.js](https://nodejs.org/en/download/current/)

   For Linux:

   `curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -`

   `sudo apt-get install -y nodejs npm`

    `#` If you run into issues with unmet dependencies:

   `sudo apt-get install aptitude`

   `sudo aptitude install -y nodejs npm`

3. `#`Install Hubot: [https://hubot.github.com/docs/](https://hubot.github.com/docs/).  This should be installed in a separate directory from where the _oneview-hubot_ source code was cloned.

   `sudo npm install -g yo generator-hubot`

   `mkdir hubot`

   `cd hubot`

   `yo hubot`

   * `#` Owner: `Your hpe email`

   * `#` Bot name: `jesse-bot` # but use your own name

   * `#` Description: (default is fine)

   * `#` Bot adapter: `slack` (default is `campfire`)


4. `#` From the _hpe-oneview-hubot_ directory install gulp.

   `cd ../hpe-oneview-hubot/`

   `sudo npm install --global gulp`

   `sudo npm install`

5. `#` Now copy the _hpe-oneview-hubot/oneview-configuration.json_ into the directory where Hubot was installed.

   `cp oneview-configuration.json ../hubot/`

6. `#` Modify the copied _oneview-configuration.json_ to point to your OneView instance .

   `cd ../hubot/`

   `vi oneview-configuration.json`  # Change IP to point to your OneView instance...

7. `#` From the _hpe-oneview-hubot_ directory run gulp watch.

   `cd ../hpe-oneview-hubot`

   `gulp watch` #If this doesn't work on Cygwin, try restarting the terminal first

8. `#` Now from the _hubot_ directory install the NPM modules and start Hubot.

   `cd ../hubot/`

   Install the required NPM modules:

   `npm install --save-dev babel-core`

   `npm install --save-dev babel-register`

   `npm install --save-dev gulp-babel`

   `npm install --save-dev gulp-task-listing`

   `npm install nlp_compromise`

   `npm install fuzzyset.js`

   `npm install d3`

   `npm install jsdom`

   `npm install svg2png`

   `npm install request-promise`

   `npm install amqp`

   `npm install hubot-conversation`

   Start hubot `bin/hubot`

   `#` Hubot should be running now with the OneView script.

9. `#` Test your bot...

   `@hubot list all server hardware`

   `#` If you got a large JSON back, congratulations!

