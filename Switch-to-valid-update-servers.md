DARwIn-OP ships with Ubuntu Karmic (9.10), this operating system has been actively developed by the Ubuntu community on 2009 and 2010. The software has been quite stable until now but it is now out-dated and not supported anymore. This means that Ubuntu main servers do not host update files anymore.

DARwIn-OP has a minimal embedded operating system and you might need to install additional software on it. Because of missing software mirrors, <tt>apt-get</tt> will fail while downloading software lists and while fetching software packages.

Actually, the software mirrors were just moved to other Ubuntu servers. The switch to these new servers is really simple, you need to edit the file <tt>/etc/apt/source.list</tt>:

<pre>$ sudo gedit /etc/apt/sources.list</pre>

In this file, you need to replace all occurences of <tt>http://archive.ubuntu.com/</tt> by <tt>http://old-releases.ubuntu.com/</tt>. After this change, <tt>apt-get</tt> will now work again.