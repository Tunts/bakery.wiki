disabling swap in all machines
```
swapoff -a
vi /etc/fstab
```
disabling firewall in all machines

```
systemctl stop firewalld
systemctl disable firewalld
```

adding kubernetes repository in all machines

```
cat <<EOF > /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-x86_64
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
EOF
```
installing and enabling docker in all machines

```
yum install -y docker
systemctl enable docker && systemctl start docker
```
enabling netfilter iptables rules in all machines
```
cat <<EOF >  /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF
```

installing kube tools in all machines
```
yum install -y kubelet-1.10.6-0 kubeadm-1.10.6-0 kubectl-1.10.6-0
systemctl enable kubelet && systemctl start kubelet
```

Initializing cluster on master
```
kubeadm init --kubernetes-version stable-1.10 --pod-network-cidr=10.244.0.0/16
mkdir -p $HOME/.kube
cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
```

Initializing network on master
```
kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/v0.10.0/Documentation/kube-flannel.yml
```