1. ifconfig
   - eth0
1. Ping
    - ```ping hostname```
2. telnet
    - ```telnet hostname port```
3. netstat 
    - ``` netstat -nlp```
4. nmap [1]
    - Show specific port: ```nmap –p portnumber hostname```
    - Show all open TCP ports: ```sudo nmap -sT -p- hostname```
5. iptables
    - show rules with line numbers: ```iptables -nL --line-numbers```
    - open port: ``` sudo iptables -A INPUT -p tcp --dport <PORT> -j ACCEPT ```
    - insert rule at specific line ``` sudo iptables -I INPUT {line} -i lo -p tcp --dport <PORT> -j ACCEPT ```
    - open port to external interface, (param -i eth0) : ``` sudo iptables -I INPUT 3 -i eth0 -p tcp --dport 4000 -│Created remote object: UnicastServerRef [liveRef: [endpoint:[10.109.223.136:34600](lo
j ACCEPT```
#### References
1. nmap: http://gree2.github.io/tool/2015/04/11/tool-nmap
