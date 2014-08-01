There is really no secret to it considering yum does it all. Copy and paste commands follow though.

install EPEL
```
yum install -y http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
```

Install Docker
```
yum install -y docker-io
```

Start the Docker daemon
```
service docker start
```

You gotta register Docker to come up on startup, you can do it either using [setup](Using-Setuptool-to-control-your-startup-processes-on-Centos-6) or just typing `chkconfig docker on` on the console.

If you see this on your console(Are you running a Linode?)
```
Starting cgconfig service: Error: cannot mount memory to /cgroup/memory: No such file or directory
/sbin/cgconfigparser; error loading /etc/cgconfig.conf: Cgroup mounting failed
Failed to parse /etc/cgconfig.conf                         [FAILED]
```
Edit `/etc/cgconfig.conf` with your favorite editor, comment the line bellow and issue a `service docker restart` and you should be fine.
```
#       memory  = /cgroup/memory;
```