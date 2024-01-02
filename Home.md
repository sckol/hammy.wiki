**Hammy** is a software to experiment with random walks and pipeline to run them.

## Running
The program requires large stack size for simulation. So you have to increase it in your system or set to unlimited.

Open `/etc/security/limits.conf` file in a text editor
```
sudo nano /etc/security/limits.conf
```

Add the following lines to set unlimited stack size for all users
```
*       hard    stack   unlimited
*       soft    stack   unlimited
```

When running, either run in your bash terminal `ulimit -s unlimited` or execute hammy with the wrapper `hammy_unlimited_stack`.

Save and exit the text editor and reboot your system.