### SoftLayer vs AWS

SoftLayer is a hosting provider. Some differences from AWS: [2]
- It offers **bare metal, non-virtualised servers**, with some of them available on an hourly basis with a fixed configuration.
- The bare metal monthly servers can be provisioned with custom hardware configuration.
- It focuses on Infrastructure-as-a-Service (IaaS) and doesn't have many Platform-as-a-Service (PaaS) features. Expect to run most of the services yourself. (They do offer OpenStack Swift object storage but I haven't tried)
- It doesn't have software-defined networking like Amazon VPC, rather it has a internal and external VLANs.
- It doesn't have firewalls built in like Amazon VPC, you need to set up a virtual router, otherwise you need to harden your individual servers.
- Its VPN access (at least in the US) is provided on separate network providers from production traffic.
- It provides the IP transit between data centres, even international, much like Google Compute Engine.

### References

1. http://blog.softlayer.com/2014/softlayer-and-aws-whats-difference
2. https://www.quora.com/Is-IBMs-SoftLayer-platform-better-or-worse-than-AWS-and-why
3. Free Trial http://www.softlayer.com/info/free-cloud