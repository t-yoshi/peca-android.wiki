## 開発者向けの情報 (v3.0-)
   
   
### PeerCast for Androidを自分のアプリから制御するには
 jitpackを用いて[libpeercast](https://jitpack.io/#t-yoshi/peca-android/3.0.0-alpha00)をインポートしてください。  
PeerCastControllerでサービスに接続することができます。 

   ```kotlin
//アプリのメイン・アクティビティ
class YourMainActivity : Activity(), PeerCastController.EventListener {

    private lateinit var pecaController: PeerCastController 

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        pecaController = PeerCastController.from(this)

        //開始・終了時に呼ばれるイベントリスナーを登録。
        pecaController.addEventListener(this)

        //もし、インストールされていれば、
        if (pecaController.isInstalled) {
            //PeerCastを開始します。
            pecaController.bindService()
        }
    }


    override fun onDestroy() {
        //アプリ終了なのでアンバインドする。
        if (pecaController.isConnected)
            pecaController.unbindService()
        super.onDestroy()
    }

    override fun onConnectService(controller: PeerCastController) {
        //bindServiceに成功した場合に呼ばれます。
        Log.i(TAG, "PeerCastが開始されました。")
    }

    override fun onDisconnectService(controller: PeerCastController) {
        //アンバインドした後、またはサービスがKillされた場合に呼ばれます。
        Log.i(TAG, "PeerCastが停止しました。")
    }
}
```

  

### ストリームを再生するには
  vlcやMX等、ffmpeg系動画プレーヤーで視聴するにはリンクをmms://ではなく、<br><br>
    **mmsh**://localhost:7144/stream/1234..DF.wmv?tip=xxx:7144<br> <br>
  としてMMS(HTTP)で開くのが良いです。<br>
  mms://だとプレーヤー側からピアキャスが対応してないMMS(TCP)で接続してくる為、再生できないことが多いです。

<br>



クラス[PeerCastServiceController](https://github.com/t-yoshi/peca-android/blob/master/app/src/main/java/org/peercast/core/PeerCastServiceController.java)をコピーして使ってください。
  

 * PeerCastを開始する。
```java
//アプリのメイン・アクティビティ
  
public class YourMainActivity extends Activity 
    implements PeerCastServiceController.OnPeerCastEventListener {
  
  private PeerCastServiceController pecaController; 
 
  @Override  
  protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
   
    pecaController = new PeerCastServiceController(getApplicationContext());
    
    //開始・終了時に呼ばれるイベントリスナーを登録。
    pecaController.setOnPeerCastEventListener(this);

    //もし、インストールされていれば、
    if (pecaController.isInstalled()) {
      //PeerCastを開始します。
      pecaController.bindService();
    }
  }
 
  
  @Override
  protected void onDestroy() {
    //アプリ終了なのでアンバインドする。
    if (pecaController.isConnected())
      pecaController.unbindService();
    super.onDestroy();  
  }
    
  @Override
  public void onConnectPeerCastService() {
    //bindServiceに成功した場合に呼ばれます。
    Log.i(TAG, "PeerCastが開始されました。");
  }
 
  @Override
  public void onDisconnectPeerCastService() {
    //アンバインドした後、またはサービスがKillされた場合に呼ばれます。
    Log.i(TAG, "PeerCastが停止しました。");
  }
  
}
```
 
 
 * 動作ポートを取得する例 
```java
 
@Override
public void onConnectPeerCastService() {
  Log.i(TAG, "PeerCastが開始されました。");
  
  pecaController.sendCommand(
    PeerCastServiceController.MSG_GET_APPLICATION_PROPERTIES,
    new PeerCastServiceController.OnServiceResultListener() {
      @Override
      public void onServiceResult(int what, Bundle data) {
        int peca_run_port = data.getInt("port"); //例: 7144
      }
  });
}
```
  
  
 * アクティブなチャンネル情報を取得する例 
```java
pecaController.sendCommand(PeerCastService.MSG_GET_CHANNELS,
  new PeerCastServiceController.OnServiceResultListener() {
    @Override
    public void onServiceResult(int what, Bundle data) {
      //Channel.java参照。配信内容、リレー数などが得られる。
      List<Channel> channels = Channel.fromNativeResult(data);
    }
});
```


###動作権限
 AndroidManifest.xmlにネット接続の権限を追加します。  
```xml
  <uses-permission android:name="android.permission.INTERNET" />
```
 
###Androidコード部分のライセンスについて
  PeerCastServiceController.javaをはじめとするJavaのコード部分については、<br>
  GPL・MITのデュアルライセンスです。<br>
  (例えば、上のコードを利用したYPアプリは非GPLでの公開も可能)
