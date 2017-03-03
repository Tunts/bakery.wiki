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

All
```
vim /etc/kubernetes/config
```
```
KUBE_LOGTOSTDERR="--logtostderr=true"
KUBE_LOG_LEVEL="--v=0"
KUBE_ALLOW_PRIV="--allow-privileged=false"
KUBE_MASTER="--master=http://kubemaster:8080"
```
```
vim /etc/sysconfig/flanneld
```
```
FLANNEL_ETCD_ENDPOINTS="http://kubemaster:2379"
FLANNEL_ETCD_PREFIX="/kube-centos/network"
```


Master
```
vim /etc/kubernetes/apiserver
```
```
KUBE_API_ADDRESS="--address=0.0.0.0"
KUBE_API_PORT="--port=8080"
KUBELET_PORT="--kubelet-port=10250"
KUBE_ETCD_SERVERS="--etcd-servers=http://kubemaster:2379"
KUBE_SERVICE_ADDRESSES="--service-cluster-ip-range=10.200.0.0/16"
KUBE_API_ARGS=""
```

Slaves
```
vim /etc/kubernetes/kubelet
```
```
KUBELET_ADDRESS="--address=0.0.0.0"
KUBELET_HOSTNAME="--hostname-override=kubeslave1"
KUBELET_API_SERVER="--api-servers=http://kubemaster:8080"
KUBELET_ARGS="--config=/etc/kubernetes/manifests --cluster-dns=10.200.0.10 --resolv-conf=/etc/resolv-kube.conf"
```
```
vim /etc/resolv-kube.conf
```
```
search default.svc.cluster.local svc.cluster.local cluster.local
nameserver 192.168.233.17
nameserver 192.168.1.18
```
```
for service in kube-proxy kubelet docker flanneld; do     systemctl enable $service;     systemctl restart $service;     systemctl status $service ; done
```