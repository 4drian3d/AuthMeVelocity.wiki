```HOCON
# AuthmeVelocity Proxy
# 
# Original Developer: xQuickGlare
# Actual Developer: 4drian3d

# List of login/registration servers
authservers=[
    auth1
    auth2
]
send {
    # Send logged in players to another server?
    send-to-server-on-login=false
    # List of servers to send
    # One of these servers will be chosen at random
    teleport-servers=[
        lobby1,
        lobby2
    ]
}

```