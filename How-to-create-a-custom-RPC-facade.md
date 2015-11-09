<a name="Tutorial:_How_to_create_a_custom_RPC_facade"></a>Tutorial: How to create a custom RPC facade<a href="#Tutorial:_How_to_create_a_custom_RPC_facade" class="section_anchor"></a>
<p>A custom RPC template has been added in the project package <tt>com.googlecode.android_scripting</tt>, this can be used as basis to create your own facade definition,</p>
<pre class="prettyprint">@RpcMinSdk(4)
public class ACustomFacade extends RpcReceiver {
          
  private final CountDownLatch mOnInitLock;

  public ACustomFacade(FacadeManager manager) {
    super(manager);
    mOnInitLock = new CountDownLatch(1);
    mOnInitLock.countDown();
  }

  public void shutdown() {
  }

  @Rpc(description = &quot;Print hello in logcat&quot;)
  public void aHelloFonction(@RpcParameter(name = &quot;message&quot;) String message) throws InterruptedException {
    mOnInitLock.await();
    Log.i(GlobalConstants.LOG_TAG, &quot;ACustomFacade received: &quot; + message);
  }
}</pre><p>- Adjust <tt>@RpcMinSdk(4)</tt> and add any needed permission used by the new code in <tt>AndroidManifest.xml</tt>. </p><p>Once your facade is created you need to register it in <tt>FacadeConfiguration.java</tt>, see: <a href="https://code.google.com/p/android-python27/source/browse/apk/src/com/googlecode/android_scripting/facade/FacadeConfiguration.java" rel="nofollow">https://code.google.com/p/android-python27/source/browse/apk/src/com/googlecode/android_scripting/facade/FacadeConfiguration.java</a> </p><pre class="prettyprint">sFacadeClassList.add(ACustomFacade.class);</pre><p>Then from Python code you can call the newly created RPC: </p><pre class="prettyprint">import android
droid = android.Android()
droid.aHelloFonction(&quot;hello rpc&quot;)</pre><hr/><p><strong>Note</strong>: you can extend the range of native code accessible through Python by using: </p><ul><li>a RPC facade and JNI + your own cross-compiled C code </li><li>or directly without RPC use, by using <a href="http://docs.python.org/library/ctypes.html" rel="nofollow">ctypes</a> and your own cross-compiled C code in a shared object (take care using the fullpath to your .so when loading it with ctypes: <tt>cdll.LoadLibrary(&quot;full_path_to_the_so&quot;)</tt>) </li></ul>
 </div>
 </div>
 </td><tr>
</table>