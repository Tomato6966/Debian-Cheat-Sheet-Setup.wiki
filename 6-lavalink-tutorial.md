# What is Lavalink?
- pm2 is a Process Manager tool, made for Windows, Linux and Mac
- [Website](https://pm2.keymetrics.io/) | [Docs](https://pm2.keymetrics.io/docs/usage/quick-start/)

- The Usage is everywhere the same

# Installation
- First install [nodejs v12.7 or higher (Suggest is current: 16.13)](https://github.com/Tomato6966/Debian-Cheat-Sheat-Setup/wiki/3.1-Install-nodejs-and-npm)
- Then type: <kbd>npm i -g pm2</kbd>


# Usage - node.js Processes
- It is really simple and based on a schema: <kbd>pm2 [command] [ID/NAMESPACE/all]</kbd>

# Starting a process
- go into the folder of the process you want to start
- type: <kbd>pm2 start index.js</kbd> (replace index.js with the file you want to start), 
- This also works: <kbd>pm2 start .</kbd>
- <kbd>pm2 start index.js --name My_Custom_Name_Process</kbd> (replace My_Custom_Name_Process with your wished process Name, NO SPACES ALLOWED)
- the #4 option is very recommended, because it gives your process a name which is shown in <kbd>pm2 list</kbd>
- You can also start already stopped processes: <kbd>pm2 start ID</kbd> (replace the ID with the PROCESS Id which you get from <kbd>pm2 list</kbd>, for example: <kbd>pm2 start 1</kbd>

# Showing all Processes
- type: <kbd>pm2 list</kbd>
- This will show you all Processes, with their Name, ID and current state online/offline
- Sorting them:
- <kbd>pm2 list --sort name:desc</kbd> Or in general: 
- <kbd>pm2 list --sort [name|id|pid|memory|cpu|status|uptime][:asc|desc]</kbd>

# Showing a specific Process:
- This Shows details about a specific Process
- <kbd>pm2 show ID</kbd> (replace the ID with the PROCESS Id which you get from <kbd>pm2 list</kbd>, for example: <kbd>pm2 show 1</kbd>

# Stopping a Process
- <kbd>pm2 stop ID</kbd> (replace the ID with the PROCESS Id which you get from <kbd>pm2 list</kbd>, for example: <kbd>pm2 stop 1</kbd>
- <kbd>pm2 stop all</kbd> (this stops all processes)
- You could also use the process name for this Command, but is not suggested..

# Deleting a Process
- <kbd>pm2 delete ID</kbd> (replace the ID with the PROCESS Id which you get from <kbd>pm2 list</kbd>, for example: <kbd>pm2 delete 1</kbd>
- <kbd>pm2 delete all</kbd> (this deletes all processes)
- You could also use the process name for this Command, but is not suggested..

# Restarting a Process
- This restarts a process, if it's already started / stopped
- <kbd>pm2 restart ID</kbd> (replace the ID with the PROCESS Id which you get from <kbd>pm2 list</kbd>, for example: <kbd>pm2 restart 1</kbd>
- <kbd>pm2 restart all</kbd> (this restarts all processes)

# Watching all Processes
- You can either use the [Website Dashboard](https://app.pm2.io/#/register), but this only monitors / shows up to 5 processes (for free)
- So use: <kbd>pm2 dash</kbd> / <kbd>pm2 monit</kbd>, there you can navigate through windows, but i would suggest you to "just" stay in the process window and use your arrow keys up and down, to show the logs of each single process

# Showing Logs 
- type: <kbd>pm2 log</kbd>, this will show all pm2 logs of all processes including the process name of each process + a few older log lines
- To few the logs of a specific process type:
- <kbd>pm2 log ID</kbd> (replace the ID with the PROCESS Id which you get from <kbd>pm2 list</kbd>, for example: <kbd>pm2 log1</kbd>

# Restarting the System, but keeping the processes?
- Very simple, before the restart type: <kbd>pm2 save</kbd>
- After the restart type: <kbd>pm2 resurrect</kbd> to get the proccesses + their current states back
- **ATTENTION** It is suggested to stop the processes before saving, especially if you have many, so that your vps / pc doesn't get overloaded
- <kbd>pm2 stop all</kbd> --- <kbd>pm2 save</kbd> --- <kbd>pm2 resurrect</kbd>
- You can type: <kbd>pm2 startup</kbd> If you don't want to use <kbd>pm2 resurrect</kbd>

# Starting Java / Python Processes
- Java: <kbd>pm2 start java -- -jar JavaFile.jar</kbd>, With name: <kbd>pm2 start java --name Process_Name -- -jar JavaFile.jar</kbd>
- Python: <kbd>pm2 start python -- File.py</kbd>, With name: <kbd>pm2 start python --name Process_Name -- File.py</kbd>

# Reset the ID Counters:
- <kbd>pm2 reset all</kbd> This resets the id, because if you deleted a process, the id don't change

# Other Useful Options:
- <kbd>pm2 start index.js --name Process_Name</kbd> gives the process a specific name
- <kbd>pm2 start index.js --max-memory-restart 2G</kbd> change the maximum allowed memory, before the process restarts (default 100M / 1G)
- <kbd>pm2 start index.js --cron-restart="0 0 * * *"</kbd> Restart the process every day at 0:0 , using [cronjob](--cron-restart="0 0 * * *") rules...
- <kbd>pm2 start index.js --watch</kbd> This auto restarts a process, on file changes
- <kbd>pm2 start index.js --restart-delay=3000</kbd> Set a delay between auto restart with the Restart Delay strategy
- <kbd>pm2 start index.js --no-autorestart</kbd> This is useful in case we wish to run 1-time scripts and don’t want the process manager to restart our script in case it’s completed running.
- <kbd>pm2 start index.js --exp-backoff-restart-delay=100</kbd> A new restart mode has been implemented on PM2 Runtime, making your application restarts in a smarter way. Instead of restarting your application like crazy when exceptions happens (e.g. database is down), the exponential backoff restart will increase incrementaly the time between restarts, reducing the pressure on your DB or your external provider… Pretty easy to use

# Using a Configuration File
When managing multiple applications with PM2, use a JS configuration file to organize them
- <kbd>pm2 init simple</kbd>This will generate a sample `ecosystem.config.js`
```js
module.exports = {
  apps : [{
    name   : "app1",
    script : "./app.js"
  }]
}
```
Now start the processes via: <kbd>pm2 start ecosystem.config.js</kbd> This will apply all options inside of the file!
Example completed file: [All options](https://pm2.keymetrics.io/docs/usage/application-declaration/)
```js
module.exports = {
  apps : [{
    name: `Discord_Bot_Milrato_Test_Bot`, //the Namespace
    script: 'index.js', //the path where to start
    //max_restarts: 5, //to limit the maximum restarts... not suggested
    cron_restart: "0 3 * * *", //to restart at 3:00
    max_memory_restart: "1G", //restart at 1GB of Ram
    watch: true, //restart on file changes
  }]
};
```

# IMPORTANT INFOS:

pm2 is making many logs, you should regularly clear them if u wanna save storage!
To clear them type:

```
pm2 flush
```

here is an automated script-module which clears those automatically every X time (cronjob timing system)
```
pm2 install pm2-logrotate
pm2 set pm2-logrotate:max_size 10M
pm2 set pm2-logrotate:compress true
pm2 set pm2-logrotate:rotateInterval '0 */1 * * *'
```