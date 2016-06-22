
#### Setup Jmeter Master for SL-Dev
- Master and slaves should use the same Jmeter version
- Add following properties in bin/jmeter.properties
    - remote_hosts=xxxx
    - client.rmi.localport=51000
- ssh into all slave nodes (start vpn for private network)
    - ```ssh -R 51000:localhost:51000 jmeter@x.x.x.x```
- start jmeter
    - export JVM_ARGS="-Djava.rmi.server.hostname=localhost"
    - bin/jmeter.sh
- make sure you copy any referenced data files on specified paths on all slave nodes
- jmeter gui -> Run -> Remote Start -> x.x.x.x


#### Set up Distributed Jmeter Notes
- Follow instructions in:
    - https://rolfje.wordpress.com/2012/02/16/distributed-jmeter-through-vpn-and-ssl/
    - https://jmeter.apache.org/usermanual/jmeter_distributed_testing_step_by_step.pdf
- Make sure you open ports in iptables using "eth0" interface
    - ``` sudo iptables -I INPUT {lineNo} -i {interface} -p tcp --dport 4000 -j ACCEPT```
``` 
sudo iptables -I INPUT 3 -i eth0 -p tcp --dport 4000 -j ACCEPT 
sudo iptables -I INPUT 3 -i eth0 -p udp --dport 4000 -j ACCEPT 
sudo iptables -I INPUT 3 -i eth0 -p tcp --dport 1099 -j ACCEPT 
sudo iptables -I INPUT 3 -i eth0 -p udp --dport 1099 -j ACCEPT 
```
- Test that ports are open from other machine using telnet
    - ```telnet x.x.x.x 4000 ```
- Check jmeter log file on slave /bin/jmeter-server.log
    - jmeter.engine.RemoteJMeterEngineImpl: Remote client host: x.x.x.x
- Check jmeter log file on master /bin/jmeter.log
    - jmeter.engine.DistributedRunner: Starting remote engines 
- start jmeter slave
    - JMETER_HOME/bin$ SERVER_PORT=4000 ./jmeter-server

##### Errors
- error while loading shared libraries: libXft.so.2:
    - ```sudo apt-get install libxft2 libxft2:i386 lib32ncurses5```

#### IP Tables Help
```
sudo iptables -h
sudo iptables --list
```    
