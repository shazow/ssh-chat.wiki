This page documents how to deploy ssh-chat using various methods.

You can run ssh-chat on port 22, but then you'll need to change the port of OpenSSH to something else like 2022. You can do this in `/etc/ssh/sshd_config`. Two services can't run on the same port like this.

## OpenRC

`/etc/init.d/openrc`:

    #!/sbin/openrc-run
    
    name="$RC_SVCNAME"
    description="Chat server over SSH"
    command="/usr/local/bin/ssh-chat"
    command_args="-i '$server_ident' --bind='$port' --admin='$admin_fingerprint' --whitelist='$whitelist' --motd='$motdfile' --log=$logfile"
    pidfile="/run/$RC_SVCNAME.pid"
    command_background="yes"
    command_user="nobody"  # If you want to secure your keyfile, you should change this to a
                           # user specifically for running ssh-chat

`/etc/conf.d/openrc`:

    # Config for /etc/init.d/ssh-chat
    # See `/usr/bin/ssh-chat --help` for more details
    
    # The admin's key fingerprint
    #admin_fingerprint=SHA256:[INSERT HERE]
    
    # The server's private key (path)
    server_ident=[INSERT HERE]
    
    # The port to bind to
    # port=22
    
    # The whitelist file
    # whitelist=""
    
    # The MOTD (Message Of The Day) file
    # motd=""
    
    # The logfile location
    log="/var/log/ssh-chat.log"

# systemd

(Replace `/PATH/TO/`)

`/etc/systemd/system/ssh-chat.service`:

```
[Unit]
Description=ssh-chat
After=network.target

[Service]
Type=simple
User=nobody
ExecStart=/PATH/TO/ssh-chat --bind=":22" -i="/PATH/TO/host_key" --admin="/PATH/TO/authorized_keys"
AmbientCapabilities=CAP_NET_BIND_SERVICE
Restart=always

[Install]
WantedBy=multi-user.target
```

Additional resources:

- https://impactcore.blogspot.ca/2017/09/ssh-chat-irc-like-chat-client-over-ssh.html
