In case you want to switch to our version of DARwIn-OP embedded software, you will need an up-to-date version of GIT in order to download and synchronize to the github servers. Unfortunately, Ubuntu Karmic ships with an outdated version of GIT which is not compatible with current GIT servers.

First, you need to [[switch to valid update servers]], and install the legacy <tt>git</tt> package:
<pre>$ sudo apt-get install git-core</pre>

In order to install a more recent version of <tt>git</tt>, it needs to be built from source. The source can be downloaded from github servers using the following command:
<pre>$ wget https://github.com/git/git/archive/v1.7.10.4.zip</pre>

This source package requires several dependencies to be built, here is the command needed to install them:
<pre>$ sudo apt-get install libcurl4-gnutls-dev libexpat1-dev gettext libz-dev libssl-dev</pre>

We can now build everything locally:
<pre>$ unzip v1.7.10.4.zip
$ cd git-1.7.10.4/
$ make prefix=/usr all
$ sudo make prefix=/usr install</pre>

After these steps, <tt>git</tt> should be this one:
<pre>$ which git
/usr/bin/git
$ git --version
git version 1.7.10.3</pre>
