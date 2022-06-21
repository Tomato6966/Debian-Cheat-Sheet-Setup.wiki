# What is Lavalink?
- Lavalink is an open-source Discord Queue Manager and Audioplayer, as well as scraper.

# Installation
- First download the [Lavalink executeable File](https://github.com/freyacodes/Lavalink/releases/download/3.5-rc1/Lavalink.jar): [from the releases page](https://github.com/freyacodes/Lavalink/releases)
```
wget https://github.com/freyacodes/Lavalink/releases/download/3.5-rc1/Lavalink.jar
```
- Then download my [example **configuration File** application.yml](https://raw.githubusercontent.com/Tomato6966/Debian-Cheat-Sheet-Setup/main/application.yml)
```
wget https://raw.githubusercontent.com/Tomato6966/Debian-Cheat-Sheet-Setup/main/application.yml
```
- Then download all the available Plugins: [List & Infos](https://github.com/freyacodes/Lavalink/blob/dev/PLUGINS.md#lavalink-plugins=)
```
mkdir plugins && cd plugins
# adds additional source managers that are not widely used
wget https://github.com/DuncteBot/skybot-lavalink-plugin/releases/download/1.3.3/skybot-lavalink-plugin-1.3.3.jar
# adds spotify (api) and apple music search support
wget https://github.com/Topis-Lavalink-Plugins/Topis-Source-Managers-Plugin/releases/download/v2.0.6/topis-source-managers-plugin-2.0.6.jar
```

Now everything should look like this:
![image](https://user-images.githubusercontent.com/68145571/174748554-c59cb465-0f60-4bec-aaac-134293b3340e.png)
![image](https://user-images.githubusercontent.com/68145571/174748583-9efed98a-decd-4ce0-aff6-ef83ca91bc50.png)

# Edit Application.yml
make sure to edit:
- **port** to access Lavalink from a different Port
- **password** so that you have a password
- **spotify** -> **clientId** & **clientSecret** [get them from here](https://developer.spotify.com/dashboard/applications)
- All other values to fit your needs

# Start Lavalink

in the folder of `Lavalink.jar` and `application.yml` execute the following
```
java -jar Lavalink.jar
```

# How to start it 24/7 - 2 Methods

- pm2:

```
npm i -g pm2; # add pm2 to the system
pm2 start --name Lavalink --max-memory-restart 4G java -- -jar Lavalink.jar
```

- screen:
screen -t Lavalink -s Lavalink
java -jar Lavalink # in the screen window:

# strg + alt + a + d -> to exit
# screen -ls to view all screens
# screen -r <ID> to re-enter a screen

# How to connect to it?

you need the following information:
- host: `localhost` | `127.0.0.1` | `IPV4 Address` (if the port is open)
- port: `2333` | `defined_port`
- password: `youshallnotpass` | `defined_port`

And then connect with a client-wrapper [list](https://github.com/freyacodes/Lavalink#client-libraries)

> for nodejs I recommend [erela.js fork by me](https://github.com/tomato6966/erela.js)

# Recommendation

Start using ipv6 routating, to prevent an ip ban from youtube!
check [here](https://github.com/freyacodes/Lavalink/issues/369) for more infos