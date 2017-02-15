## Server Installation

The following procedure outlines the procedure to install tendrl server components

1. Install CentOS 7.3

2. Enable the following repositories

   `wget https://copr.fedorainfracloud.org/coprs/tendrl/tendrl/repo/epel-7/tendrl-tendrl-epel-7.repo`

    `cp tendrl-tendrl-epel-7.repo /etc/yum.repos.d`

    `yum install epel-release`

3. Install Etcd

   `yum install etcd`

4. Configure etcd

   Edit the below etcd configurations for allowing the clients to connect to the etcd server

   `Open /etc/etcd/etcd.conf`

   `Update ETCD_LISTEN_CLIENT_URLS="http://<IP of etcd server>:2379"`
  
   `Update ETCD_ADVERTISE_CLIENT_URLS="http://<IP of etcd server>:2379"`

5. Enable and start the etcd service

   `systemctl enable etcd`

   `systemctl start etcd`

6. Install tendrl API

   `yum install tendrl-api`

7. Configure tendrl API

   Edit the below configurations for connecting to the etcd server

   `Open /etc/tendrl/etcd.yml`
   
   `update -->`
   
      `:production:`

          :base_key: ''

          :host: '<IP of etcd server>'

          :port: 2379

          :user_name: ''

          :password: ''

8. Enable and start API service

   `systemctl enable tendrl-apid`

   `systemctl start tendrl-apid`

9. Install tendrl dashboard

   `yum install tendrl-dashboard`

10. Restart httpd
   
    `systemctl restart httpd`

11. Firewall configurations

    `firewall-cmd --permanent --zone=public --add-port=2379/tcp`

    `firewall-cmd --permanent --zone=public --add-port=9292/tcp`

    `firewall-cmd --permanent --zone=public --add-port=80/tcp`

    `firewall-cmd --reload`

12. Open the following URL in the browser

    `http://<IP of the server>`

## Performance Monitoring installation

```
Note:
    This can be installed either on
        1. Node where etcd is installed
                or
        2. New node
            Please follow steps 1 and 2 above in addition to below steps
```

1. Install Performance Monitoring
    `yum install tendrl-performance-monitoring`

2. Init graphite-db
    `/usr/lib/python2.7/site-packages/graphite/manage.py syncdb --noinput`
    `chown apache:apache /var/lib/graphite-web/graphite.db`

3. Start carbon-cache service
    `service carbon-cache start`

4.  Restart httpd
    `service httpd restart`

5. Edit performance-monitoring config file with etcd location and graphite server location
    `Open /etc/tendrl/performance-monitoring/performance-monitoring.conf.yaml`

    `Update →`

   `etcd_connection = <IP of etcd server>`

   `time_series_db_server = <IP of current node>`

6. Start performance monitoring service

    `service tendrl-performance-monitoring start`

## Storage Node Installation

1. Install CentOS 7.3

2. Enable the following repositories

   `wget https://copr.fedorainfracloud.org/coprs/tendrl/tendrl/repo/epel-7/tendrl-tendrl-epel-7.repo`

    `cp tendrl-tendrl-epel-7.repo /etc/yum.repos.d`

    `yum install epel-release`

3. Install Node Agent

   `yum install tendrl-node-agent`

4. Configure Node Agent

   Edit the below configurations for connecting to the etcd server

   `Open /etc/tendrl/node-agent/node-agent.conf.yaml`

   `Update →`

   `etcd_connection = <IP of etcd server>`

5. Enable and start Node Agent

   `systemctl enable tendrl-node-agent`

   `systemctl start tendrl-node-agent`

6. Now the node gets registered to etcd server and the same will be listed in the UI

7. Install node-monitoring

    `yum install tendrl-node-monitoring`

8. Configure node-monitoring

    `Open /etc/tendrl/node-monitoring/node-monitoring.conf.yaml`

   `Update →`

   `etcd_connection = <IP of etcd server>`

9. Start node-monitoring

    `service tendrl-node-monitoring start`

```
Note:

1. Monitoring stack involves following components:
    a. tendrl-performance-monitoring
    b. tendrl-node-monitoring

2. Monitoring stack has no existence without tendrl-core stack involving:
    a. etcd, tendrl-api and tendrl-dashboard
    b. tendrl-node-agent

3. Due to 2 above, node-monitoring should be started only after node-agent is started.

4. Since monitoring stack is an optional stack to the end-user, steps under
    `Performance Monitoring installation` and steps 7 to 9 under
    `Storage Node Installation` are optional.
```

## SELinux Configuration

   Tendrl does not currently support running on SELinux enabled systems. In case there are problems
   running tendrl on such systems, please set SELinux to 'Permissive' mode.

   