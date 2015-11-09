In the following, it is assumed that you&#x27;re changing the package name from &#x27;com.android.python27&#x27; to &#x27;com.android.myapp&#x27; and the app name from PythonAPK to MyAPK. </p><p>1. Open &#x27;PythonAPK&#x27;, right click on it, and select &#x27;Copy&#x27; and then enter a new name, like &#x27;MyAPK&#x27;. Then right click somewhere below and select &#x27;Paste&#x27;. Close the &#x27;PythonAPK&#x27; project. </p><p>2. On the files under &#x27;src/&#x27; </p><pre class="prettyprint">a) On the first file &#x27;com.android.python27&#x27; right click and select &#x27;Refactor -&gt; Rename&#x27; and change the package name from &#x27;com.android.python27&#x27; to &#x27;com.android.myapp&#x27;

b) Check &quot;Update references&quot; and &quot;Rename subpackages&#x27; and click OK.</pre><p>3. In <tt>AndroidManifest.xml</tt> change: </p><pre class="prettyprint">a) &#x27;package=&quot;com.android.python27&#x27; to &#x27;package=&quot;com.android.myapp&#x27;

b) &lt;action android:name=&quot;com.android.python27.ScriptService&quot;/&gt;  to  &lt;action android:name=&quot;com.android.myapp.ScriptService&quot; /&gt;</pre><p>(or you can do a Find/Replace for &#x27;com.android.python27&#x27; to &#x27;com.android.myapp&#x27;) </p><p>5. In strings.xml change: </p><pre class="prettyprint">&lt;string name=&quot;app_name&quot;&gt;PythonAPK&lt;/string&gt;
&lt;string name=&quot;loading&quot;&gt;PythonAPK running...&lt;/string&gt;

to

&lt;string name=&quot;app_name&quot;&gt;MyAPK&lt;/string&gt;
&lt;string name=&quot;loading&quot;&gt;MyAPK running...&lt;/string&gt;</pre><p>6. In <tt>GlobalConstants.java</tt> change: </p><pre class="prettyprint">public static final String LOG_TAG = &quot;PythonAPK&quot;; 
	
to
	
public static final String LOG_TAG = &quot;MyAPK&quot;;</pre>