# 1 Install firewall
```
apt-get install ufw
```

# 2 Change ssh port
```
nano /etc/ssh/sshd_config
```
 - in there find `#Port=22`
 - change it to: `Port=yourwishedport` e.g. `Port=5050`, the default port is 22, so you will need to specify the new connection port in your ssh like this: `ssh username@hostname -p <port>`

# 3 apply ssh settings
```
systemctl restart ssh
systemctl restart sshd
```

# 4 adjust firewall

```
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

```
sudo ufw allow ssh
```

```
sudo ufw allow 22
```

```
sudo ufw allow <sshPort>
```

### If you need a port range:

```
sudo ufw allow 3000:3100/tcp
sudo ufw allow 3000:3100/udp
```

# 5 enable firewall
```
sudo ufw enable
```

Further examples and more detailled explanations: [digital ocean blog](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu-20-04)