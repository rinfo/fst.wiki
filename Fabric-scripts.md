Det finns kända problem med att installera Fabric 1.0.1 på OS X 10.6.

Denna workaround från shell fungerar: 

export ARCHFLAGS="-arch i386 -arch x86_64"   # Need to set some GCC flags


pip install fabric   # Get the install on