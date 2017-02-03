# Setup a 3 node cluster

Update the machine:
```
yum update
```

Add MariaDB official repository for CentOS
```
cat <<EOF > /etc/yum.repos.d/MariaDB.repo
[mariadb]
name = MariaDB
baseurl = http://yum.mariadb.org/10.1/centos7-amd64
gpgkey=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
gpgcheck=1
EOF
```

Install MariaDB:
```
yum install -y MariaDB-server MariaDB-client MariaDB-compat galera socat jemalloc
```

```
service mysql start
mysql_secure_installation
systemctl stop mysql
firewall-cmd --add-port=4567/tcp --permanent
firewall-cmd --add-port=4568/tcp --permanent
firewall-cmd --add-port=4444/tcp --permanent
firewall-cmd --add-port=3306/tcp --permanent
firewall-cmd --reload
```

```
wsrep_on=ON
wsrep_provider=/usr/lib64/galera/libgalera_smm.so
wsrep_cluster_address='gcomm://10.0.0.11,10.0.0.12,10.0.0.13'
wsrep_cluster_name='cluster1.tunts'
wsrep_node_address='10.0.0.11'
wsrep_node_name='gal1'
wsrep_sst_method=rsync
binlog_format=row
default_storage_engine=InnoDB
innodb_autoinc_lock_mode=2
```

```
#first node
galera_new_cluster
```

```
#other nodes
systemctl start mariadb
```