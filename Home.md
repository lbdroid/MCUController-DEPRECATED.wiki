Installing a clean update;<br>
<br>
1) Build an Allapp.pkg with a bogus text file in it and nothing else.<br>
2) Install the update
3) From terminal run...<br>
$ setprop persist.adp.tcp.port 5555<br>
$ setprop persist.service.adb.enable 1<br>
<br>
Create file /system/bin/install-recovery.sh with following lines;<br>
```
#!/system/bin/sh
chmod 777 /dev/ttyS0
chmod 777 /dev/i2c-4
```

Install THIS package, and the BD37033Controller