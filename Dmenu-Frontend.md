Here is a small dmenu script for opening recent files/directories
```
#!/bin/bash
exec xdg-open "$(fasd -al |\
    tac |\
    sed "s:$HOME:~:" |\
    dmenu "$@" |\
    sed "s:~:$HOME:")"
```