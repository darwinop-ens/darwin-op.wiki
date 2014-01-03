The demo program usually requires root privileges to execute correctly because it uses hardware peripherals and other functions requiring root level.

***

1. Webcam

By default, the user “darwin” does not have the rights to use the webcam, in order to enable the webcam, you need to enter the following command in a shell window:

<pre>$ sudo adduser darwin video</pre>

Then, you need to log off/log on again or to restart the robot in order to make this change active.

***

2. Real-time threads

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