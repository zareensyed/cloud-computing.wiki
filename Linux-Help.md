- Check kernel version
    - ```$ uname -a```
- Find software installed
    - ```$ whereis curl```
- Find which services are running
    - ```$ service --status-all```
- Find specific process
    - ``` ps aux | grep cassandra```
- Locate binary
    - ```which python```
- Send running process to background
    - Hit CTRL+Z
    - type ```bg```
- Setup ssh login without password
    - Create public key if not present: ```ssh-keygen```
    - ``` cat ~/.ssh/id_rsa.pub | ssh -p 22 zsyed@asg64.pok.ibm.com "cat - >> ~/.ssh/authorized_keys" ```
    - http://www.linuxproblem.org/art_9.html
    - Setup aliases https://scotch.io/quick-tips/how-to-create-an-ssh-shortcut
- Directory size
    - du -sh

### Debugging & Networking
- Check which processes are listening on which port
    - sudo netstat -nlp | grep xyz
- Check port
    - telnet ip port
- http://javarevisited.blogspot.sg/2010/10/basic-networking-commands-in-linuxunix.html
- Memory - Which processes are using most memory
    - ``` ps aux --sort=-%mem | awk 'NR<=10{print $0}' ```

### String Handling
- head/tail file
- cat file | grep str
- Print specific line
    - sed -n "5p" file
- Find Replace string
    - sed -i 's/find/replace/g'

### tmux
- New session
    - ```tmux new -s myname```
- Detach session
    - ```(CTRL+b) d```
- Attach session
    - ```tmux attach -t myname```
- List sessions
    - ```tmux ls```
- Panes Shortcuts with (CTRL + b)
    - Vertical Split: **%**
    - Horizontal Split: **"**
    - Move in panes : **arrow keys**
    - Scroll inside pane: **[**  (press **q** to quit)
    - Zoom : Select your pane then 'z' to zoom in as well as out

### Nano Shortcuts
- Ctrl+X Exit the editor. If you've edited text without saving, you'll be prompted as to whether you really want to exit.
- Ctrl+K Cut a line into the clipboard. You can press this repeatedly to copy multiple lines, which are then stored as one chunk.
- Ctrl+U Uncut text, or rather, paste it from the clipboard. Note that after a Justify operation, this turns into unjustify.
- Ctrl+J Justify (fill out) a paragraph of text. By default, this reflows text to match the width of the editing window.
- Ctrl+W Find a word or phrase. At the prompt, use the cursor keys to go through previous search terms, or hit Ctrl+R to move into replace mode. Alternatively you can hit Ctrl+T to go to a specific line.
- Ctrl+C Show current line number and file information.
- Ctrl+G Get help; this provides information on navigating through files and common keyboard commands.

### Resources

1. CheatSheet basic commands: http://files.fosswire.com/2007/08/fwunixref.pdf
2. One page Linux Manual: http://www.digilife.be/quickreferences/QRC/The%20One%20Page%20Linux%20Manual.pdf
3. Linux Filesystem hierarchy: https://en.wikipedia.org/wiki/Filesystem_Hierarchy_Standard