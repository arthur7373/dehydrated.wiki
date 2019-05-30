In
/etc/apparmor.d/usr.sbin.named
change line:
~~~
/etc/bind/** r,
~~~
to look like:
~~~
/etc/bind/** rw,
~~~
Restart apparmor and bind9
~~~
systemctl restart apparmor
systemctl restart bind9
~~~
