- Check kernel version
    - ```$ uname -a```
- Find software installed
    - ```$ whereis curl```
- Find which services are running
    - ```$ service --status-all```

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

### Resources

1. CheatSheet basic commands: http://files.fosswire.com/2007/08/fwunixref.pdf
2. One page Linux Manual: http://www.digilife.be/quickreferences/QRC/The%20One%20Page%20Linux%20Manual.pdf
3. Linux Filesystem hierarchy: https://en.wikipedia.org/wiki/Filesystem_Hierarchy_Standard