DARwIp-OP provides a standalone network configuration over RJ45 cables. So far, so good, but sometimes the robot needs to be connected to a wider network. In this case, the network configuration needs to be changed on the robot.

By default, the network configuration uses fixed IP adresses but this configuration can easily be switched to dynamic IP. This configuration is stored in <tt>/etc/network/interfaces</tt>. We recommand that you keep the old configuration file and use symbolic links for selecting active network configuration.

In order to backup the existing network configuration, you need to execute the following commands:
<pre>$ sudo mv /etc/network/interfaces /etc/network/interfaces.static
$ sudo ln -s /etc/network/interfaces.static /etc/network/interfaces</pre>

You can now create the new configuration file for dynamic IP:
<pre>$ sudo gedit /etc/network/interfaces.dynamic</pre>

This file content shall be set as follows:
<pre>auto lo
iface lo inet loopback

auto eth0
iface eth0 inet dhcp</pre>

Now you have two configuration files and the symbolic link <tt>/etc/network/interface</tt> can be set to select one configuration or the other.
When you want to switch to dynamic IP configuration, run the following command:
<pre>$ sudo rm /etc/network/interfaces && sudo ln -s /etc/network/interfaces.dynamic /etc/network/interfaces</pre>
The command to switch to static IP configuration is:
<pre>$ sudo rm /etc/network/interfaces && sudo ln -s /etc/network/interfaces.static /etc/network/interfaces</pre>