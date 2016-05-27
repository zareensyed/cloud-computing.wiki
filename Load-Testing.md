#### Set up Distributed Jmeter
- Follow instructions in:
    - https://rolfje.wordpress.com/2012/02/16/distributed-jmeter-through-vpn-and-ssl/
    - https://jmeter.apache.org/usermanual/jmeter_distributed_testing_step_by_step.pdf
- Make sure you open ports in iptables using "eth0" interface
- Test that ports are open from other machine using telnet
- Check jmeter log file on slave /bin/jmeter-server.log
    - jmeter.engine.RemoteJMeterEngineImpl: Remote client host: x.x.x.x
- Check jmeter log file on master /bin/jmeter.log
    - jmeter.engine.DistributedRunner: Starting remote engines 