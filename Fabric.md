Fabric installeras enklast med via terminalen med pip:

```
pip install fabric
```

Fabric 1.0.1 på OS X 10.6 har kända installationsproblem.
Denna workaround löser problemen:

```
export ARCHFLAGS="-arch i386 -arch x86_64"   # Need to set some GCC flags
pip install fabric  # Get the install on
```