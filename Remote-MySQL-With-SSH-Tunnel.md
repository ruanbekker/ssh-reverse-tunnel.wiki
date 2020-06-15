Our remote mysql server only allow mysql connections from bastion.mydomain.com and we would like to access that mysql via the bastion server with a ssh tunnel.

Setup the tunnel:

```
$ ssh -f -p 22 ruan@bastion.mydomain.com -L 3306:remote-mysql.mydomain.com:3306 -N
```

Save the pid as an environment variable:

```
$ mysql_tunnel_pid=$(ps aux | grep '3306:remote-mysql.mydomain.com:3306' | grep -v grep | awk '{print $2}')
```

Now that our tunnel has been established, access mysql via the ssh tunnel:

```
$ mysql -u user -p -h 127.0.0.1
mysql>
```

Once you are done, close the ssh tunnel:

```
$ kill ${mysql_tunnel_pid}
```