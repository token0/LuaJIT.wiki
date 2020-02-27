## Compile LuaJIT on OpenWRT 18.06.2 linux mipsel-sf/mips74kc


`cd ~`

`git clone git://github.com/token0/LuaJIT.git`

`cd LuaJIT`

`make CFLAGS="-Ofast"`


## Install


`cp src/luajit /usr/bin/`

`cp src/libluajit.so /usr/lib/`

`cd /usr/bin`

`mv lua lua.bin`



`cat <<"TAGTEXTFILE" > lua`

`#!/bin/sh`

`if [ -x "/usr/bin/luajit" ]; then`

`exec /usr/bin/luajit "$@"`

`else`

`exec /usr/bin/lua.bin "$@"`

`fi`

`TAGTEXTFILE`


`chmod +x lua`




***






