# Create the network topology

Instantiate the topology with the following command and leave the terminal open: 
```
sudo python2 utils/ci/topology_integration.py
```

# Create the network service

Prepare your network service by pushing the SONATA service package in `son-emu` using `son-access`.
```
foo@bar:/tmp$ son-access --platform emu push --upload /tmp/eu.sonata-nfv.package.sonata-empty-service.0.1.son
/tmp/eu.sonata-nfv.package.sonata-empty-service.0.1.son
Pushing package
SIGN = False
Upload succeeded (201): '{\n    "error": null, \n    "service_uuid": "5476dc24-0585-4e90-b10e-74944479afcf", \n    "sha1": "bed74cb7d957196cfe7279a69e9928172613373e", \n    "size": 7186\n}\n'
```

Then start the network service. The `son-emulator` will instantiate the various VNFs and chain them.
```
foo@bar:/tmp$ son-access --platform emu push --deploy latest
foo@bar:/tmp$ son-access --platform emu push --deploy latest
latest
2017-09-01 17:34:55 Sydney son.access.push[14557] INFO Deployment URL='http://127.0.0.1:5000/api/v2/requests?'
{
    "service_instance_uuid": "ee6cc7d5-ae25-4e6b-9b59-786d75ba383f"
}
```


# Generating traffic

For this tutorial, we generate manually some traffic between the VNFs.

First open a terminal inside the `empty_vnf1` VNF running inside the `mn.empty_vnf1` Docker container.
We list all interfaces then we start to ping to the `empty_vnf2` input interface:
```
foo@bar:~$ docker exec -it mn.empty_vnf1 /bin/bash
root@empty_vnf1:/# ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default 
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
276: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default 
    link/ether 02:42:ac:11:00:07 brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.7/16 scope global eth0
       valid_lft forever preferred_lft forever
279: mgmt: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether 6a:bb:ab:a0:01:13 brd ff:ff:ff:ff:ff:ff
    inet 10.20.0.1/24 brd 10.20.0.255 scope global mgmt
       valid_lft forever preferred_lft forever
281: input: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether 92:f5:17:10:29:c5 brd ff:ff:ff:ff:ff:ff
    inet 10.0.0.11/8 brd 10.255.255.255 scope global input
       valid_lft forever preferred_lft forever
283: output: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether ce:5b:b1:c8:12:00 brd ff:ff:ff:ff:ff:ff
    inet 10.30.0.1/30 brd 10.30.0.3 scope global output
       valid_lft forever preferred_lft forever

root@empty_vnf1:/# ping 10.30.0.2
PING 10.30.0.2 (10.30.0.2): 56 data bytes
64 bytes from 10.30.0.2: icmp_seq=0 ttl=64 time=0.283 ms
64 bytes from 10.30.0.2: icmp_seq=1 ttl=64 time=0.212 ms
64 bytes from 10.30.0.2: icmp_seq=2 ttl=64 time=0.211 ms
```

Same for the `empty_vnf2` VNF inside the `mn.empty_vnf2` container, where we ping the `empty_vnf1` output interface:
```
foo@bar:~$ docker exec -it mn.empty_vnf2 /bin/bash
root@empty_vnf2:/# ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default 
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
260: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default 
    link/ether 02:42:ac:11:00:05 brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.5/16 scope global eth0
       valid_lft forever preferred_lft forever
263: mgmt: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether a6:f5:ea:c9:5d:3c brd ff:ff:ff:ff:ff:ff
    inet 10.20.0.2/24 brd 10.20.0.255 scope global mgmt
       valid_lft forever preferred_lft forever
265: input: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether 8e:ba:78:ce:66:bd brd ff:ff:ff:ff:ff:ff
    inet 10.30.0.2/30 brd 10.30.0.3 scope global input
       valid_lft forever preferred_lft forever
267: output: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether 4a:57:51:30:dc:f9 brd ff:ff:ff:ff:ff:ff
    inet 10.30.1.1/30 brd 10.30.1.3 scope global output
       valid_lft forever preferred_lft forever

root@empty_vnf2:/# ping -i 11 10.30.0.1
PING 10.30.0.1 (10.30.0.1): 56 data bytes
64 bytes from 10.30.0.1: icmp_seq=0 ttl=64 time=1.097 ms
```


# Start monitoring with son-monitor

## Creating a msd file

A `msd` file is needed to control `son-monitor`. It describes what metrics to gather.
The `msd` used in this example is:
```
---
service_name: "sonata-example"
version: "0.1"
author: "SONATA"
description: "Monitor descriptor example"
dashboard: "son-example"
vnf_metrics:
  - metric_type: "cpu"
    description: "cpu load (%)"
    vnf_ids:
      - vnf: "empty_vnf1"
      - vnf: "empty_vnf2"
##
## Metrics for an NSD link
##
nsd_links:
  - metric_type: "packet_count"
    description: "packet_count of links"
    link_ids:
      - description: "example tx traffic"
        link_id: "link-12"
        source: "empty_vnf1:output"
        destination: "empty_vnf3:input"
        direction: "tx"
      - description: "example rx traffic"
        link_id: "link-12"
        source: "empty_vnf2:input"
        destination: "empty_vnf1:output"
        direction: "rx"
```


We use the `son-monitor` component to start gathering metrics on VNFs.
First `son-monitor` has to be started:
```
foo@bar:/tmp$ son-monitor init start
INFO:son_monitor:son-monitor init
INFO:root:Start son-monitor containers: /tmp/son-monitor/docker
Creating network "sonmonitor_default" with the default driver
Creating prometheus
Creating grafana
INFO:root:son-monitor started
son-monitor started
```

Then we push a monitoring descriptor (`msd`) in `son-monitor`:
```
foo@bar:/tmp$ son-monitor msd -f b.yml start
INFO:root:prometheus is already running
INFO:root:grafana is already running
parsing msd: b.yml
INFO:msd:parsing msd: b.yml
INFO:root:init dahsboard: <Response [200]>
metric_type:cpu
INFO:msd:metric_type:cpu
metric_type:packet_count
INFO:msd:metric_type:packet_count
start link metric ret:"Started monitoring: tx_packets on empty_vnf1:output"

INFO:msd:start link metric ret:"Started monitoring: tx_packets on empty_vnf1:output"

start link metric ret:"Started monitoring: rx_packets on empty_vnf1:output"

INFO:msd:start link metric ret:"Started monitoring: rx_packets on empty_vnf1:output"

INFO:root:installed metric: empty_vnf1 {'last_value': nan, 'query': 'sum(rate(container_cpu_usage_seconds_total{name="mn.empty_vnf1"}[5s]))*100', 'sum': 0, 'metric_type': 'cpu', 'unit': '%', 'desc': 'empty_vnf1', 'len': 0, 'CI': (nan, nan), 'average': nan, 'metric_name': 'cpu@empty_vnf1', 'list_values': []}
INFO:root:installed metric: empty_vnf2 {'last_value': nan, 'query': 'sum(rate(container_cpu_usage_seconds_total{name="mn.empty_vnf2"}[5s]))*100', 'sum': 0, 'metric_type': 'cpu', 'unit': '%', 'desc': 'empty_vnf2', 'len': 0, 'CI': (nan, nan), 'average': nan, 'metric_name': 'cpu@empty_vnf2', 'list_values': []}
INFO:root:post new dashboard: <Response [200]>
INFO:root:installed metric: test traffic {'last_value': nan, 'query': 'sonemu_tx_count_packets{flow_id="None",vnf_name="empty_vnf1",vnf_interface="output"}', 'sum': 0, 'metric_type': 'tx_packet_count', 'unit': 'packets', 'desc': 'test traffic', 'len': 0, 'CI': (nan, nan), 'average': nan, 'metric_name': 'tx_packet_count@empty_vnf1:output', 'list_values': []}
INFO:root:installed metric: icmpv4 ping echo messages {'last_value': nan, 'query': 'sonemu_rx_count_packets{flow_id="None",vnf_name="empty_vnf1",vnf_interface="output"}', 'sum': 0, 'metric_type': 'rx_packet_count', 'unit': 'packets', 'desc': 'icmpv4 ping echo messages', 'len': 0, 'CI': (nan, nan), 'average': nan, 'metric_name': 'rx_packet_count@empty_vnf1:output', 'list_values': []}
INFO:root:post new dashboard: <Response [200]>
'msd metrics installed'
end of EMU command: msd
```
The metrics are now collected by the internal components of `son-monitor`.


# Querying the metrics inside son-analyze

To fetch and work with the metrics of VNFs running in the SONATA emulator, you can look at:
* [On Nbviwer - son-analyze & service's metrics within son-emu](https://nbviewer.jupyter.org/github/sonata-nfv/son-analyze/blob/master/son-scikit/src/son_scikit/resources/tutorials/Basic_quering_emulator.ipynb)
* [On GitHub - son-analyze & service's metrics within son-emu](https://github.com/sonata-nfv/son-analyze/blob/master/son-scikit/src/son_scikit/resources/tutorials/Basic_quering_emulator.ipynb)


[ [[images/Basic_quering_emulator.png]] ](https://nbviewer.jupyter.org/github/sonata-nfv/son-analyze/blob/master/son-scikit/src/son_scikit/resources/tutorials/Basic_quering_emulator.ipynb)
