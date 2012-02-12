Fabric installeras enklast med via terminalen med pip:

pip install fabric

För Fabric 1.0.1 på OS X 10.6 finns kända installationsproblem.
Denna workaround löser problemet:

export ARCHFLAGS="-arch i386 -arch x86_64"   # Need to set some GCC flags
pip install fabric   # Get the install on