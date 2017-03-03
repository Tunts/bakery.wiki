```
yum update -y
```

Master
```
yum install etcd -y
```

All
```
systemctl stop firewalld
systemctl mask firewalld
yum install kubernetes flannel docker-logrotate -y
```

Master
```
vim /etc/etcd/etcd.conf
```
```
# [member]
ETCD_NAME=default
ETCD_DATA_DIR="/var/lib/etcd/default.etcd"
ETCD_LISTEN_CLIENT_URLS="http://0.0.0.0:2379"
```
```
systemctl start etcd
systemctl enable etcd
etcdctl mk /kube-centos/network/config "{ \"Network\": \"10.200.0.0/16\", \"SubnetLen\": 24, \"Backend\": { \"Type\": \"vxlan\" } }"
```
