By default, the DARwIn-OP robot is linked to the source repository of the <tt>darwinop</tt> project at sourceforge: <tt>http://sourceforge.net/projects/darwinop/</tt>.

After having [[installed git|install git on DARwIn-OP]] on the robot, this reference can be moved to our source repository at github: <tt>https://github.com/darwinop-ens/darwin-op</tt>.

First, you need to stop the built-in demo program or any program of your own running from <tt>/darwin</tt>:
<pre>$ sudo killall demo</pre>

We suggest that you keep the old SVN source tree beside the new GIT source tree. The original <tt>/darwin</tt> can be renomed <tt>/darwin-svn</tt>:
<pre>$ sudo mv /darwin /darwin-svn</pre>

After that, you can create a new directory <tt>/darwin</tt> and give its ownership to darwin:
<pre>$ sudo mkdir /darwin
$ sudo chown -R darwin:darwin /darwin</pre>

You're now ready to import our source code (make sure you don't forget the trailing . at the end of the second command line):
<pre>$ cd /darwin/
$ git clone https://github.com/darwinop-ens/darwin-op.git .</pre>

In the future, you can keep your software up-to-date, with the following command:
<pre>$ cd /darwin/
$ git pull</pre>

After the initial import or after any update, the library can be built with the following command:
<pre>$ cd /darwin/Linux/build
$ mkdir ../lib
$ make
$ cd /darwin/Linux/project
$ make all</pre>

And you're now done!