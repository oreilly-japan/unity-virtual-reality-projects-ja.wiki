# 付録A Gear VR用のビルドとタッチパッドからの入力

> _高橋 憲一●株式会社カブク_

本付録は日本語版オリジナルの記事です。本稿では、Samsung Galaxy S6やS7等のAndroid端末と組み合わせてVRを実現するGear VR用にビルドする方法とそのタッチパッドからの入力について解説します。

## A.1 Gear VRとは

Gear VRはSamsungとOculusが共同で開発したVRデバイスで一般向け製品版は2015年の12月に発売開始されました。スマートフォンをHMDに装着するスタイル（**図A-1**）は他のモバイル系のVRデバイスと同じですが、向きの検出はスマートフォン側のセンサーではなく、HMD側に内蔵した9軸のジャイロセンサーを使用するようになっており、レイテンシーも低く抑えられ安定したVR体験を得ることができます。また、[図A-1](#fig_a_1)のような操作用のタッチパッドを右側面に備えています。

![図A-1 Samsung Galaxy S6 edgeをGear VRに装着したところ](images/ch12a/fig12a01.jpg)

<a name="fig_a_1">図A-1</a> Samsung Galaxy S6 edgeをGear VRに装着したところ

## A.2 Gear VR用にビルドするための設定

前提として、Androidアプリのビルドができる環境が整っていることとします。

### A.2.1 署名ファイル

Gear VRにGalaxy端末をつないで実行するアプリケーションをビルドする際にはOculus Signature Fileという署名ファイルが必要です。

#### A.2.1.1 署名ファイルの取得方法

1.  テストのためにアプリを実行する端末をPCもしくはMacにUSBケーブルで接続します（Androidアプリをビルドして端末に転送できる設定は済んでいるものとします）。

2.  キーボードからコマンドを入力して実行できる環境（ターミナル、コマンドプロンプト等）で次のように入力してEnterキーを押して実行します。
    ```
    adb devices
    ```

3.  すると、次のように表示されます。`XXXXXXX`の部分（端末によって異なる英数字の組み合わせ）がDevice IDです。
    ```
    List of devices attached
      XXXXXXX devices
    ```

4.  ウェブブラウザで<https://developer.oculus.com/osig/>を開きます（Oculus VRのアカウントでのログインが必要ですが、Gear VRユーザーの場合は初期設定でそのアカウントを作成しているはずです）。

5.  `Device ID`の欄に3の手順で取得したDevice IDを入力して［Download File］ボタンを押すと、`oculussig_XXXXXXX`（`XXXXXXX`は端末により変わります）という名前で署名ファイルがダウンロードされます。

あとはプロジェクトのフォルダーの下にある`Assets/Plugins/Android`の下に`assets`というフォルダーがまだなければ作成して、ダウンロードした署名ファイルを`assets`の下にコピーします。

### A.2.2 Unityのビルド設定

Unity側で必要なのは、Android用アプリとしてのビルド設定と通常の`Main Camera`を使って［Virtual Reality Supported］のチェックボックスをONにすることです。

1.  Unityでプロジェクトを開き、メインメニューの［File］→［Build  Settings...］を選択します。

2.  ［Scenes In Build］に現在のシーンがない場合は、［Add Open Scenes］をクリックします。

3.  左側のPlatformの一覧から［Android］を選択して、［Switch Platform］をクリックします。

4.  それから、［Player Settings...］をクリックします。InspectorパネルにPlayer Settingsが表示されます。

5.  ［Other Settings］の中にある［Virtual Reality Supported］のチェックをONにします [(注1)](#note1) 。

<a name="note1">注1:</a> Unityのバージョン5.4の場合は［Virtual Reality Supported］チェックボックスがチェックされていることに加えて、その下に［Oculus］の文字が表示されていることも確認します。もしなければ［＋］ボタンを押して選択肢の中から追加します。

### A.2.3 メインカメラの設定

本書ではメインカメラのためのプレハブとして、通常のUnityのカメラとGoogle VR SDKが用意する`GvrViewerMain`の両方を含めた`MeMyselfEye`を使用してきました。Gear VR用の場合にもこのプレハブを使用できますが、`GvrViewerMain`のほうはInspectorパネルの左上のチェックボックスをOFFにして無効にします。

## A.3 Gear VR用プロジェクトの作成

ここでは7章で作成したプロジェクトのPhysicsWorldシーンをGear VRで実行できるように改造していきます。

### A.3.1 タッチパッドをクリッカーとして認識させる

Gear VRの右側面のタッチパッドをクリッカーとして使用できるようにします。Projectパネルの`Assets/Scripts`フォルダーの下の階層にある`Clicker.cs`をダブルクリックしてエディターで開き、次のように修正します。

```csharp
using UnityEngine;
using System.Collections;

public class Clicker {
    public bool clicked() {
        bool triggerDown = Input.anyKeyDown;
#if UNITY_HAS_GOOGLEVR && (UNITY_ANDROID || UNITY_EDITOR)
        // Google VRにネイテイブ対応したUnityで且つ、AndroidもしくはUnityのエディタ上の場合
        // Daydreamコントローラーのタッチパッドボタンの状態を取得
        triggerDown |= GvrController.ClickButtonDown;
#endif
        return triggerDown;
    }
}
```

Gear VRのタッチパッドは、Unityでは基本的なキータッチの一つとして認識されるようになっているため`Input.anyKeyDown`で状態を取得できます。

VRで試してみましょう。

対応端末をPCにつないで、Unityのメニューから［Build & Run］を選択するとビルドが行われ、アプリが端末に転送されます。その際、端末側に「このアプリケーションを起動するには、端末をGear VRに挿入します」というダイアログが表示されるので、Gear VRに端末を挿入すると実行することができます。

右側面のタッチパッドをタッチすると、一人称視点としての自分のキャラクターが歩き出すはずです。

### A.3.2 タッチパッドでジャンプの動作を起動する

Gear VRで動作させることに成功はしましたが、これだけでは少々物足りません。「位置トラッキングを持たないモバイルVRデバイスのために、ジャンプをするための何か別の手法を試す」という7章の挑戦課題をGear VRのタッチパッドを使ってできるようにしてみましょう。

7.8節では「カメラの位置のY座標の急な変化を検出することでプレイヤーが現実世界で実際にジャンプしたかどうか」を検出していました。Gear VRやGoogle Cardboardでは位置トラッキングができないために同様の手法が実現できなかったわけですが、ここではタッチパッドの操作で上下動（Y座標の変化）をするようにしてみます。

> _機能_：タッチパッドで上から下にドラッグして、タッチパッドから指を話すとジャンプする。

1.  7章で作成したプロジェクトをUnityで開きます（まだ7章のプロジェクトをまだ完成させていない場合は、完成させてから本稿に取り組みましょう）。

2.  Hierarchyパネルで`MeMyselfEye`を選択した状態で、InspectorパネルのJumpGestureをダブルクリックしてエディターで開きます。

`JumpGesture.cs`を次のように修正します（+から始まる緑色の行を追加します。行頭の+は入力しないでください）。

```diff
using UnityEngine;
using System.Collections;

public class JumpGesture : MonoBehaviour {
  public bool isJump = false;
  public float jumpForce = 1000.0f;

  private float jumpRate = 1.0f;
  private float previousHeight;
  private HeadLookWalkBounce walkBounce;

  // Use this for initialization
  void Start () {
    previousHeight = Camera.main.transform.position.y;
    walkBounce = GetComponent<HeadLookWalkBounce> ();
  }

  // Update is called once per frame
  void Update () {
    if (DetectJump ()) {
      walkBounce.bounceForce = jumpForce;
    }
  }

+ #if UNITY_ANDROID
+  private Vector3 prevTouchPos;
+  private bool DetectJump() {
+    if (Input.GetMouseButtonDown (0)) {
+      prevTouchPos = Input.mousePosition;
+    }
+    if (Input.GetMouseButtonUp (0)) {
+      Vector3 touchPos = Input.mousePosition;
+      if ((prevTouchPos.y - touchPos.y) > 30.0f) {
+        return true;
+      }
+    }
+    return false;
+  }
+#else
  private bool DetectJump() {
    float height = Camera.main.transform.localPosition.y;
    float deltaHeight = height - previousHeight;
    float rate = deltaHeight / Time.deltaTime;
    previousHeight = height;
    return (rate >= jumpRate);
  }
+#endif
}
```

タッチパッドに触れている指の位置は`Input.mousePosition`で`Vector3`型の値として取得できます。タッチパッドの下方向に指をスライドすると、そのタッチ位置のy軸の値は減っていきます。

ここで行っていることは、タッチパッドに指が触れた時（`Input.GetMouseButtonDown(0)`）のタッチ位置を保持しておき、タッチパッドから指が離れた時（`Input.GetMouseButtonUp(0)`）の位置との差分を見て、指が触れた時より下の位置にあるならばジャンプを開始するようにしています。

ただし、このままではタッチパッドに触れた時のクリッカー起動によって歩き出す動作と干渉してしまいます。そこで`Cliker.cs`を次のように修正して、タッチパッドに触れて、指を動かさずに離した時にのみ反応するようにします。

```diff
using UnityEngine;
using System.Collections;

public class Clicker {
+ private Vector3 prevTouchPos;
  public bool clicked() {
+   if (Input.GetMouseButtonDown (0)) {
+     prevTouchPos = Input.mousePosition;
+   }
+   if (Input.GetMouseButtonUp (0)) {
+     Vector3 touchPos = Input.mousePosition;
      // 前回タッチした位置との距離を求める
+     float diff = (touchPos - prevTouchPos).magnitude;
+     if (diff < 30.0f) {
        // 距離がジャンプする判定値より小さければクリックとする
+       return true;
+     }
+   }
+   return false;
  }
}
```

`JumpGesture.cs`で実装した処理と似ていますが、ここではタッチパッドに触れた時と離す時の位置との距離がジャンプする判定値（ここでは30.0）より小さい場合はクリックが有効となるようにしています。

VRで試してみましょう。

タッチパッドに軽く触れて動かさずに指を離すと自分のキャラクターが歩き出し、タッチパッドに触れて下方向にスライドさせてから指を離すとその場所でジャンプできるようになったはずです。
