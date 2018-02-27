# Packet capture

In order to have a full picture of what is happening, and what is broken, it is necessary to see the full packet information that is output from the system.

## What to include

1. What version of the code are you using
1. What is causing the error
1. All output from the file log (See below)
1. Any errors that are in the console
1. Your `config.json` or in-use configuration file
1. Your pool equipment

### Setup your file log
In your `config.json`, there are a number of sections that you should enable:

```
        "log": {
            "logLevel": "info",
            "socketLogLevel": "info",
            "fileLog": {
                "enable": 1,   // Turn on the file log
                "fileLogLevel": "silly",  // leave this on 'silly' to capture everything
                "fileName": "output.log"
            },
            "logPumpMessages": 1,  // set all log variables to 1 to capture everything
            "logDuplicateMessages": 1,
            "logConsoleNotDecoded": 1,
            "logConfigMessages": 1,
            "logMessageDecoding": 1,
            "logChlorinator": 1,
            "logIntellichem": 1,
            "logPacketWrites": 1,
            "logPumpTimers": 1,
            "logReload": 01,
            "logApi": 1
```

##  Capture the error
Once you have the above setup, restart the app, wait for it to finish the configuration process (i.e. with Intellitouch) and then replicate the error.  Everything (except the error) should be captured in the logs.