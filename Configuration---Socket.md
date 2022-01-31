Hey, this page is about **socket** configuration.
***


## Connection section
- Type: Should be "socket" in this case. Not socKet or SOCKET.
- Host: "localhost"
- Port: Not spigot-server's port, your socket port. Can be everything but it has be valid. (1 - 65535). For me its 1
- Password: Your socket password. Can be everything. For me its "supersecretsocketpass!!!". Do not forget to change this, it is really import.
- Secure: Setting to block griefs / hackers. I do not recommend you to disable this option.

## Servers section
Servers to send commands. If you just want to listen for new commands, you can leave this section empty.

- Host: Your connection host to send commands. "localhost" for most case. 
- Port: Not spigot-server's port, your socket port. Can be everything but it has be valid. (1 - 65535). For me its 1
- Password: Your socket password. Can be everything. For me its "supersecretsocketpass!!!". Do not forget to change this, it is really import.
- Secure: Setting to block griefs / hackers. I do not recommend you to disable this option.

## Config template

```
# The name you will specify to execute commands.
# eg: /sync hub <command>
serverName: "hub" # server name, can be everything.

connection:
  type: socket
  host: "localhost"
  port: 1
  password: "supersecretsocketpass!!!"
  secure: true

servers:
  bungee:
    host: "localhost"
    port: 2
    password: "supersecretsocketpass!!!"
    secure: true
  testserver:
    host: "localhost"
    port: 3
    password: "supersecretsocketpass!!!"
    secure: true
```