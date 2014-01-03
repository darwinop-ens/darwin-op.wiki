The demo program usually requires root privileges to execute correctly because it uses hardware peripherals and other functions requiring root level.

***

###Webcam

By default, the user “darwin” does not have the rights to use the webcam, in order to enable the webcam, you need to enter the following command in a shell window:

<pre>$ sudo adduser darwin video</pre>

Then, you need to log off/log on again or to restart the robot in order to make this change active.

***

###Real-time threads

By default, non-root users cannot create real-time threads like the LinuxMotionTimer one. You need to enter the following commands in a shell window:

<pre>$ sudo addgroup realtime
$ sudo adduser darwin realtime</pre>

Then you need to higher the thread priority limit for the group <tt>realtime</tt>. It can be done by editing the file <tt>/etc/security/limits.conf</tt>:

<pre>$ sudo nano /etc/security/limits.conf</pre>

Add the following to the end of this file:

<pre>#domain   type   item   value
@realtime soft   rtprio 100
@realtime hard   rtprio 100</pre>

Then, you need to log off/log on again or to restart the robot in order to make this change active.

***

###Launch demo as normal user

After the two previous modifications, the demo program is now able to execute as non-root user. You can modify the launch script <tt>/etc/rc.local</tt> to launch the program <tt>/darwin/Linux/project/demo/demo</tt> as normal user:

<pre>$ sudo nano /etc/rc.local</pre>

Then, by the end of this file, modify the line <tt>/darwin/Linux/project/demo/demo</tt> with the following one:

<pre>sudo -u darwin /darwin/Linux/project/demo/demo</pre>
