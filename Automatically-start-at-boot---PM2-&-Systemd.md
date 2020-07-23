[PM2](#module_nodejs-poolController--pm2), [Systemd](module_nodejs-poolController--systemd), [init.d](#module_nodejs-poolController--initd)

<a name="module_nodejs-poolController--pm2"></a>
# PM2
Thanks to @rerouted
How to get PM2 installed and running poolController on RPi or Linux

*Install PM2 with npm sudo npm install -g pm2*
Environment File method 
1. Quit nodejs-poolController if its running.
1. Put the script below in your home directory and call in `ecosystem.config.js`.
1. Launch nodejs-poolController with PM2 `pm2 start ecosystem.config.js`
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

<a name="module_nodejs-poolController--systemd"></a>
# Systemd

[Submitted by @dkossman](https://github.com/tagyoureit/nodejs-poolController/issues/191)
This systemd setup worked for me on Raspbian - can you add to the README? Seems like it might be helpful for others. This is based on a gitter post by @guru-florida, slightly adjusted for my configuration.

`pi> sudu vi /etc/systemd/system/poolController.service # or your favorite editor`

this file should contain the following. You may need to edit to adjust the user, working directory, or start command for your installation and OS:

```
[Unit]
Description=NodeJS Pool Controller
Documentation=https://github.com/tagyoureit/nodejs-poolController/
After=network.target

[Service]
Environment=NODE_ENV=production
Type=simple
User=pi
WorkingDirectory=/home/pi/nodejs-poolController
ExecStart=/usr/local/bin/node dist/app.js
Restart=on-failure
RestartSec=15s

[Install]
WantedBy=multi-user.target
```

Then run these commands:

```
pi> sudo systemctl daemon-reload
pi> sudo systemctl enable poolController
pi> sudo systemctl start poolController
```

To check the status of the service:
`pi> systemctl status poolController`

To tail the log:
`pi> sudo -n journalctl -o cat -n 2500 -f -u poolController # tail the poolController log, -u option is based on service name`

To stop, restart or disable the service, use the appropriate systemctl command:

```
pi> sudo systemctl stop poolController
pi> sudo systemctl restart poolController
pi> sudo systemctl disable poolController
```

<a name="module_nodejs-poolController--initd"></a>
# Another alternative method
Props to @antamy.  Another approach to an `etc/init.d` script.  The script is [runAtBoot.sh](https://github.com/tagyoureit/nodejs-poolController/blob/5.x-archive/scripts/runAtBoot.sh).  See https://github.com/chovy/node-startup for instructions to use this script.

