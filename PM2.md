Thanks to @rerouted
How to get PM2 installed and running poolController on RPi or Linux

*Install PM2 with npm sudo npm install -g pm2*
Environment File method 
1. Quit nodejs-poolController if its running.
1. Put the script below in your home directory and call in `ecosystem.config.json`.
1. Launch nodejs-poolController with PM2 `pm2 start ecosystem.config.json`
1. Run `pm2 ls` to see your app(s) running with pm2. It will show uptime of the app and reset counter.
1. Type `pm2 startup` If you want pm2 to auto-start at boot (recommended). This command will give you a command based on your platform to run so pm2 starts on its own. `pm2 unstartup` will reverse this behavior.
   * Optional, but highly recommended.  Install [logrotate](https://github.com/keymetrics/pm2-logrotate#configure) to make sure that your logs don't consume all of your disk space.
1. Finally run `pm2 save` to save what apps you have running so if your machine reboots or crashes, it when PM2 starts back up again it will launch your saved apps again.

```
module.exports = {
 apps: [
         {
             "name": "poolController",
             "script": "npm",
             "args": [
                 "start"
             ],
             "cwd": "/home/pi/nodejs-poolController",
             "autorestart": false,
             "restart_delay": 10000,
             "env": {
                 "NODE_ENV": ""
             },
             "watch": true,
             "ignore_watch": ["data", "config.json", "node_modules", "logs", "dist", "replay", ".cache"],
             "listen_timeout": 60000

         },
         {
             "name": "poolController-webClient",
             "script": "npm",
             "args": [
                 "start"
             ],
             "cwd": "/home/pi/nodejs-poolController-webClient",
             "autorestart": false,
             "restart_delay": 10000,
             "env": {
                 "NODE_ENV": ""
             },
             "watch": true,
             "ignore_watch": ["node_modules", "config.json", "src", "dist", ".cache"]
         }
     ],
   deploy : {
     production : {
       user : 'SSH_USERNAME',
       host : 'SSH_HOSTMACHINE',
       ref  : 'origin/master',
       repo : 'GIT_REPOSITORY',
       path : 'DESTINATION_PATH',
       'pre-deploy-local': '',
       'post-deploy' : 'npm install && pm2 reload ecosystem.config.js --env production',
       'pre-setup': ''
     }
   }
};
```

`pm2 logs` is useful for looking at the console logs of your app(s) for troubleshooting.

### Another alternative method
Props to @antamy.  Another approach to an `etc/init.d` script.  The script is `runAtBoot.sh`.  See https://github.com/chovy/node-startup for instructions to use this script.
