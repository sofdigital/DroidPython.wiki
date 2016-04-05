<p>Using your terminal program, enter <tt>adb shell</tt> to connect to your device. You may need to add the serial number for your emulator or device to that command. Also, the device may need to be rooted so that you have root permissions. </p><p>Enter this once connected: </p><pre class="prettyprint">

export PYTHONHOME=/data/data/com.android.python27/files/python
export PYTHONPATH=/data/data/com.android.python27/files/packages/python:/data/data/com.android.python27/files/python/lib/python2.7/lib-dynload:/data/data/com.android.python27/files/python/lib/python2.7
export PATH=$PYTHONHOME/bin:$PATH
export export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/data/data/com.android.python27/files/python/lib:/data/data/com.android.python27/files/python/lib/python2.7/lib-dynload
cd /data/data/com.android.python27/files
</pre><p>Now Python can be executed from the shell like: </p><p><tt>python hello.py</tt> </p><p>And if you need to test SL4A API from the shell, you just need to add this before launching python: </p><pre class="prettyprint">export AP_HOST=localhost
export AP_PORT=45777
am start -a com.android.python27.LAUNCH_RPC_SERVER -n com.android.python27/.RpcServerLauncher --ei com.android.python27.RPC_SERVER_PORT 45777</pre><p>Then you can import android ; droid = android.Android() etc... from the shell. </p>

Save some time and paste this whole code in once you logged in with **adb shell** and obtained superuser privileges with **su**

<pre>export PYTHONHOME=/data/data/com.android.python27/files/python;export PYTHONPATH=/data/data/com.android.python27/files/packages/python:/data/data/com.android.python27/files/python/lib/python2.7/lib-dynload:/data/data/com.android.python27/files/python/lib/python2.7;export PATH=$PYTHONHOME/bin:$PATH;export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/data/data/com.android.python27/files/python/lib:/data/data/com.android.python27/files/python/lib/python2.7/lib-dynload;cd /data/data/com.android.python27/files;export AP_HOST=localhost;export AP_PORT=45777;am start -a com.android.python27.LAUNCH_RPC_SERVER -n com.android.python27/.RpcServerLauncher --ei com.android.python27.RPC_SERVER_PORT 45777</pre>