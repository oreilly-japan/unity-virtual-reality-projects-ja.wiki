# 付録B Daydreamコントローラーを使ってみる

> _高橋 憲一●株式会社カブク_

本付録は日本語版オリジナルの記事です。本稿では、Google I/O 2016で発表された新たなVRプラットフォームであるDaydream用の開発について解説します。

## B.1 Daydreamとは

Googleは2016年5月に開催されたGoogle I/OにてVRの新しいプラットフォームを発表しました。Googleはすでに2014年から本書でも扱っているCardboardというVRプラットフォームを展開していましたが、Daydreamはより良いVR体験を得るための高性能なモバイル端末の仕様と、それを装着するためのヘッドセット、そして手元でコンテンツを操作するためのコントローラーから構成されます。ハードウェアの発売は2016年の秋の予定ですが[(注1)](#note0)、CardboardとDaydreamに対応するSDK（Cardboard SDKからGoogle VR SDKと名前が変わりました）はすでに公開されています。

<a name="note0">注1:</a> 2016年10月4日に[対応ヘッドセットと端末が正式に発表](https://vr.google.com/daydream/)されました。Daydream対応の端末も徐々に増えてきており、筆者はDaydream ViewとMoto Zの組合せで検証しています。
さらに2018年5月にはスタンドアロンのDaydreamヘッドセットである[Lenovo Mirage Solo](https://www3.lenovo.com/jp/ja/vr-smartdevices/augmented-reality/lenovo-mirage-solo/Mirage-Solo/p/ZZIRZRHVR01)が発売されました。こちらは6DoF（回転だけでなく、前後左右と上下）のポジショントラッキング機能を備えています。その対応方法についても[こちら](#fig_b_3)に追記しました。

本稿では、Daydreamの解説も兼ねて5章で作成したダッシュボードのUIを視線の代わりにDaydreamのコントローラーを使って操作するよう改造し、さらにゾンビのEthanを撃退するための散水ホースの向きと位置も操作できるようにしてみます。

## B.2 コントローラー

Daydreamには手に持って操作できるコントローラーがあります。このコントローラーはタッチパッド（クリック機能付き）、アプリケーションボタン、ホーム（再センタリング機能も持つ）ボタンの3つのボタンと、回転と方向を高い精度で取得できるセンサーを備えています。これらの操作をUnityのプロジェクトで扱う際にはGoogle VR SDK for Unityの`GvrControllerMain`というプレハブをシーンの中に追加して使用します（コントローラーの実機の代わりに、VRアプリを実行する端末とは別のAndroid端末にインストールして使うことができる[コントローラーのエミュレーター](https://developers.google.com/vr/concepts/controller-emulator)でも試すことができるようになっています [(注2)](#note1)。）

<a name="note1">注2:</a> コントローラーのエミュレーター設定方法は、[Daydreamコントローラーのテスト環境の設定](Daydreamコントローラー)を参照してください。

[図B-1](#fig_b_1)はコントローラーエミュレーターの画面で、上から順にタッチパッド、アプリケーションボタン、再センタリングボタンが並びます。

![図B-1 コントローラーのエミュレーター画面](images/ch13b/fig13b01.png)

<a name="fig_b_1">図B-1</a> コントローラーのエミュレーター画面


## B.3 コントローラーを使ってみる

それでは実際にコントローラーを使った操作を5章のプロジェクトに組み込んでいきます。SDK自体はCardboardもDaydreamも同じGoogle VR SDK for Unityを使います。5章のプロジェクトができていれば、すでに必要なアセットをインポートしてあるはずです（5章のプロジェクトをまだ完成させていない場合は、完成させてから本稿に取り組みましょう）。

### B.3.0 使用するUnityのバージョンと設定

Daydream用のビルドにはUnityの2017.4以降のバージョンが推奨されています。

設定で必要なのは、Android用アプリとしてのビルド設定と［Virtual Reality Supported］のチェックボックスをONにすることです。（紙面のバージョンではこのチェックボックスはOFFにしていましたが、Unityがバージョン5.6でDaydreamにネイティブ対応したことにより、この設定が必要になります）

1.  Unityでプロジェクトを開き、メインメニューの［File］→［Build  Settings...］を選択します。

2.  ［Scenes In Build］に現在のシーンがない場合は、［Add Open Scenes］をクリックします。

3.  左側のPlatformの一覧から［Android］を選択して、［Switch Platform］をクリックします。

4.  それから、［Player Settings...］をクリックします。InspectorパネルにPlayer Settingsが表示されます。

5. ［XR Settings］の中にある［Virtual Reality Supported］のチェックをONにします 。

6. [図B-2](#fig_b_2)のように［Virtual Reality Supported］チェックボックスの下の［Virtual Reality SDKs］に［Daydream］の文字が表示されていることも確認します。もしなければ［＋］ボタンを押して選択肢の中から追加します。

![図B-2 Virtual Reality Supportedのチェックボックス](images/ch13b/xr_settings_1.png)

<a name="fig_b_2">図B-2</a> Virtual Reality Supportedのチェックボックス

7. スタンドアロンDaydreamヘッドセットのポジショントラッキングを使用する場合は[図B-3](#fig_b_3)のように［Positional Head Tracking］を［Supported］もしくは［Required］に設定します

    - Disabled … ポジショントラッキングを使用しない（どのデバイスでも回転操作のみ有効な状態で動作する）
    - Supported … ポジショントラッキングを使用する（対応デバイスではポジショントラッキングが有効な状態で動作し、非対応デバイスでは回転動作のみ有効な状態で動作する）
    - Required … ポジショントラッキングを使用する（対応デバイスではポジショントラッキングが有効な状態で動作し、非対応デバイスでの動作は許可しない）

![図B-3 Positional Head Trackingの選択肢](images/ch13b/xr_settings_2.png)

<a name="fig_b_3">図B-3</a> Positional Head Trackingの選択肢


### B.3.1 ポインティングデバイスとして使う

5章で取り組んだUIの実装では、頭を動かすことで視線をダッシュボード上のボタンに合わせるという操作をしていました。ここではコントローラーをポインティングデバイスとして扱えるようにしてみましょう。

> _機能_：コントローラーをポインティングデバイスとしてダッシュボードのボタンを操作できるようにする。

コントローラーで指し示した先を表示するカーソルとして5章で追加した`ReticleCursor`を活用します。

1.  Unityで5章のプロジェクトを開きます（5章のオリジナルの状態を残しておきたい場合は別フォルダー等にバックアップを取っておくとよいでしょう）。

2.  Projectパネルの`Assets/GoogleVR/Prefabs/Controller`フォルダーにある`GvrControllerMain`をHierarchyパネルにドラッグします。

3.  5章では`Main Camera`の子要素として追加した`ReticleCursor`を最上位の階層に移します。それには`Main Camera`の階層を開き、`ReticleCursor`をドラッグして移動します。

4.  `ReticleCursor`を選択した状態で、InspectorパネルのCursor Positioner (Script)のチェックボックスのチェックを外して無効化します（カメラの向きの影響を受けないようにするためです）。

5.  目立つ大きさにするために、`ReticleCursor`の下の階層にあるRaw Imageを選択し、InspectorパネルのRect TransformコンポーネントのWidth、Heightを64に設定します。

6.  Hierarchyパネルで`GameController`を選択し、InspectorパネルのButton Execute (Script)のチェックボックスのチェックを外して無効化します（カメラの視線によるコントロールの影響を受けないようにするためです）。

7.  引き続きHierarchyパネルで`GameController`を選択した状態で、Inspectorパネルで［Add Component］→［New Script］の順に操作し、`ExtControllerExecute`と名前を付けて［Create and Add］を押してスクリプトを作成し、ダブルクリックしてエディターで開きます。

以下のように`ExControllerExecute.cs`スクリプトを編集します。少々長めですが既存の`ButtonExecute.cs`スクリプトを元にコントローラーからの値を受け取るよう修正したものとなっています。

```csharp
using UnityEngine;
using UnityEngine.EventSystems;
using System.Collections;

public class ExtControllerExecute : MonoBehaviour {
  public GameObject cursorObject;
  public float cursorDistance = 0.5f;
  private GameObject currentButton;
  private Clicker clicker = new Clicker ();

  // Use this for initialization
  void Start () {
    cursorObject.SetActive (false);
  }

  // Update is called once per frame
  void Update () {
    ControlPointer ();
  }

  void ControlPointer() {
    if (GvrController.TouchUp) {
      // Daydream コントローラーのタッチパッドから指が離れた時カーソルを非表示にする
      cursorObject.SetActive (false);
    } else if (GvrController.TouchDown) {
      // Daydream コントローラーのタッチパッドにタッチした時カーソルを表示する
      cursorObject.SetActive (true);
    }

    if (cursorObject.activeSelf) { // カーソルが表示状態の時
      Transform camera = Camera.main.transform;
      // Daydream コントローラーの向き
      Vector3 rayDir = GvrController.Orientation * Vector3.forward;
      // カメラ位置を起点としたコントローラーの向きのRay
      Ray ray = new Ray (camera.position, rayDir);

      // カーソルをRayの一定距離の位置に設定
      cursorObject.transform.position = ray.GetPoint (cursorDistance);
      cursorObject.transform.LookAt (camera.position);

      RaycastHit hit;
      GameObject hitButton = null;
      PointerEventData data = new PointerEventData (EventSystem.current);
      if (Physics.Raycast (ray, out hit)) {
        if (hit.transform.gameObject.tag == "Button") {
          hitButton = hit.transform.parent.gameObject;
        }
      }
      if (currentButton != hitButton) {
        if (currentButton != null) { // ハイライトを外す
          ExecuteEvents.Execute<IPointerExitHandler> (currentButton,
            data, ExecuteEvents.pointerExitHandler);
        }
        currentButton = hitButton;
        if (currentButton != null) { // ハイライトする
          ExecuteEvents.Execute<IPointerEnterHandler> (currentButton,
            data, ExecuteEvents.pointerEnterHandler);
        }
      }
      if (currentButton != null) {
        if (clicker.clicked ()) {
          ExecuteEvents.Execute<IPointerClickHandler> (currentButton, data,
            ExecuteEvents.pointerClickHandler);
        }
      }
    }
  }
}
```

さらに、`Cliker.cs`も以下のように修正してDaydreamコントローラーのタッチパッドのクリックに反応するようにします（こうしておくことで、他の章のプロジェクトでのクリック操作にも使うことができます）。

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

Hierarchyパネルで`GameController`を選択した状態で、InspectorパネルのExt Controller Execute (Script)コンポーネントの`Cursor Object`に、Hierarchyパネルにある`Reticle Cursor`をドラッグします。これで`public`変数として定義した`cursorObject`にカーソルのオブジェクトがセットされます。

VRで試してみましょう。5章と同様に、頭を動かして下を向く動作を素早く行うとダッシュボードが現れます。今度はさらに頭を動かして視線をボタンに合わせるのではなく、コントローラーのタッチパッドをタッチしながら向きを変えてカーソルをボタンに合わせます。ボタンがハイライトされたらタッチパッドをさらに押し込みます（コントローラーのエミュレーターの場合はダブルタップ）。散水ホースのON/OFFができるようになったはずです。

[図B-4](#fig_b_4)はダッシュボード上のボタンにコントローラーを操作してポインターを合わせている様子です。

![図B-3 ダッシュボードとコントローラーで操作されるカーソル](images/ch13b/fig13b02.png)

<a name="fig_b_4">図B-4</a> ダッシュボードとコントローラーで操作されるカーソル

### B.3.2 散水ホースの向きを操作する

コントローラーをポインティングデバイスとして、ダッシュボード上のボタンから散水ホースのON/OFFができるようになりました。ここでさらにコントローラーを活用して、散水ホースの向きを操作できるようにします。まずは散水が始まった状態でアプリケーションボタンを押すと、コントローラーの向きに連動して散水ホースから水が噴き出す方向が変わるようにしてみます。

> _機能_：散水ホースの向きをコントローラーで操作できるようにする。

ここでコントローラーのアプリケーションボタンを使って先ほど追加したポインターと散水ホースの2つのツールを切り替えられるようにします。初期状態はポインターにコントロールが割り当てられていて、アプリケーションボタンを押すと散水ホースのコントロールに切り替わります。もう一度ボタンを押すとポインターのコントロールに戻るように実装します。SDKのドキュメントには「アプリケーションボタンの実装は各アプリに任せられているが、メニューや一時停止、ツールの選択等のために使われるべきである」とあります。今回実装しようとするポインターと散水ホースのコントロールの切り替えもツール選択に該当します。

以下の手順で行います。

1.  Hierarchyパネルで`Hose`を選択した状態で、InspectorパネルのRotationの値を (–5, 0, 0) に修正します。もともとは向かって右（x軸の正方向）の斜め上方向に向かって水が噴き出すような値になっていますが、コントローラーを向けた方向に水が噴き出すようにするためです。

2.  Hierarchyパネルで`GameController`を選択し、InspectorパネルのExt Controller Execute (Script)コンポーネントのExtControllerExecuteをダブルクリックしてエディターで開いてスクリプトを編集します。

`ExtControllerExecute.cs`スクリプトを次のように修正します（+から始まる緑色の行を追加します。行頭の+は入力しないでください）。

```diff
using UnityEngine;
using UnityEngine.EventSystems;
using System.Collections;

public class ExtControllerExecute : MonoBehaviour {
  public GameObject cursorObject;
  public float cursorDistance = 0.5f;
+ public GameObject controlObject;
  private GameObject currentButton;
  private Clicker clicker = new Clicker ();

+ enum Tools {
+   Pointer = 0,  // ポインターを示す値
+   Hose,         // 散水ホースを示す値
+   Num           // ツールの種類数を示す値
+ };
+ private Tools currentTool = Tools.Pointer;  // ツール選択の初期状態はポインターを設定

  // Use this for initialization
  void Start () {
    cursorObject.SetActive (false);
  }

  // Update is called once per frame
  void Update () {
+   if (GvrController.AppButtonDown) {
+     ChangeTool ();  // コントローラーのAPPボタンが押されたらツールを切り替える
+   }

+   switch (currentTool) {  // 現在のツールの選択状態で必要な処理を呼び分ける
+   case Tools.Pointer:
+     ControlPointer (); // ポインターの処理
+     break;
+   case Tools.Hose:
+     ControlHose ();  // 散水ホースの処理
+     break;
+   }
  }

+ Tools ChangeTool() {
    // 呼び出される度に選択中のツールを切り替える
+   currentTool++;  // ツールの選択状態の値を加算して次のツールの値にする
+   if (currentTool >= Tools.Num) {
      // ツールの種類数以上になったらポインターを示す値に戻す
+     currentTool = Tools.Pointer;
+   }
+   return currentTool;
+ }

  void ControlPointer() {
    if (GvrController.TouchUp) {
      cursorObject.SetActive (false);
    } else if (GvrController.TouchDown) {
      cursorObject.SetActive (true);
    }
    if (cursorObject.activeSelf) {
      Transform camera = Camera.main.transform;
      Vector3 rayDir = GvrController.Orientation * Vector3.forward;
      Ray ray = new Ray (camera.position, rayDir);

      cursorObject.transform.position = ray.GetPoint (cursorDistance);
      cursorObject.transform.LookAt (camera.position);

      RaycastHit hit;
      GameObject hitButton = null;
      PointerEventData data = new PointerEventData (EventSystem.current);
      if (Physics.Raycast (ray, out hit)) {
        if (hit.transform.gameObject.tag == "Button") {
          hitButton = hit.transform.parent.gameObject;
        }
      }
      if (currentButton != hitButton) {
        if (currentButton != null) { // ハイライトを外す
          ExecuteEvents.Execute<IPointerExitHandler> (currentButton,
            data, ExecuteEvents.pointerExitHandler);
        }
        currentButton = hitButton;
        if (currentButton != null) { // ハイライトする
          ExecuteEvents.Execute<IPointerEnterHandler> (currentButton,
            data, ExecuteEvents.pointerEnterHandler);
        }
      }
      if (currentButton != null) {
        if (clicker.clicked ()) {
          ExecuteEvents.Execute<IPointerClickHandler> (currentButton,
            data, ExecuteEvents.pointerClickHandler);
        }
      }
    }
  }

+ void ControlHose() {
    // 散水ホースの回転にコントローラーの方向をセット
+   controlObject.transform.rotation = GvrController.Orientation;
+ }
}
```

スクリプトの編集が終わったら、Hierarchyパネルで`GameController`を選択した状態で、InspectorパネルのExt Controller Execute (Script)コンポーネントのControl Objectに、Hierarchyパネルにある`Hose`をドラッグします。これで`public`変数として定義した`controlObject`にカーソルのオブジェクトがセットされます。

VRで試してみましょう。散水ホースをONにして水が噴き出している状態でコントローラーのアプリケーションボタンを1回押すと散水ホースの向きを操作するモードに切り替わります。コントローラーの向きに合わせて散水ホースから水が噴き出る方向が変わるようになっているはずです。もう1回アプリケーションボタンを押すとポインティングデバイスのモードに戻ります。

### B.3.3 散水ホースの位置を操作する

これまで固定だった散水ホースの向きを操作できるようにはなりましたが、ゾンビのEthanを撃退するにはまだ機能が足りません。コントローラーからはタッチパッドのどこをタッチしているかという情報を取得することができますので、それを使って散水ホースの位置を動かすことができるようにしてみましょう。

> _機能_：散水ホースの位置をコントローラーのタッチパッドで操作できるようにする。

タッチパッドからは現在タッチしている場所の座標（タッチパッド上のXとYの2次元座標）を取得することができます。タッチパッド上で指をずらした時の座標の差分を使って、散水ホースを地面上で移動させます。

1.  Hierarchyパネルで`GameController`を選択し、InspectorパネルのExt Controller Execute (Script)コンポーネントのExtControllerExecuteをダブルクリックしてエディターで開いてスクリプトを編集します。

`ExtControllerExecute.cs`スクリプトは次のように修正します（+から始まる緑色の行を追加します。行頭の+は入力しないでください）。

```diff
using UnityEngine;
using UnityEngine.EventSystems;
using System.Collections;

public class ExtControllerExecute : MonoBehaviour {
  public GameObject cursorObject;
  public float cursorDistance = 0.5f;
  public GameObject controlObject;
  private GameObject currentButton;
  private Clicker clicker = new Clicker ();

  enum Tools {
    Pointer = 0,
    Hose,
    Num
  };
  private Tools currentTool = Tools.Pointer;
+ private Vector2 prevTouchPos;  // 前回タッチした位置を保持する

  // Use this for initialization
  void Start () {
    cursorObject.SetActive (false);
  }

  // Update is called once per frame
  void Update () {
    if (GvrController.AppButtonDown) {
      ChangeTool ();
    }

    switch (currentTool) {
    case Tools.Pointer:
      ControlPointer ();
      break;
    case Tools.Hose:
      ControlHose ();
      break;
    }
  }

  Tools ChangeTool() {
    currentTool++;
    if (currentTool >= Tools.Num) {
      currentTool = Tools.Pointer;
    }
    return currentTool;
  }

  void ControlPointer() {
    if (GvrController.TouchUp) {
      cursorObject.SetActive (false);
    } else if (GvrController.TouchDown) {
      cursorObject.SetActive (true);
    }
    if (cursorObject.activeSelf) {
      Transform camera = Camera.main.transform;
      Vector3 rayDir = GvrController.Orientation * Vector3.forward; // Daydream
      Ray ray = new Ray (camera.position, rayDir); // Daydream

      cursorObject.transform.position = ray.GetPoint (cursorDistance);
      cursorObject.transform.LookAt (camera.position);

      RaycastHit hit;
      GameObject hitButton = null;
      PointerEventData data = new PointerEventData (EventSystem.current);
      if (Physics.Raycast (ray, out hit)) {
        if (hit.transform.gameObject.tag == "Button") {
          hitButton = hit.transform.parent.gameObject;
        }
      }
      if (currentButton != hitButton) {
        if (currentButton != null) { // ハイライトを外す
          ExecuteEvents.Execute<IPointerExitHandler> (currentButton,
            data, ExecuteEvents.pointerExitHandler);
        }
        currentButton = hitButton;
        if (currentButton != null) { // ハイライトする
          ExecuteEvents.Execute<IPointerEnterHandler> (currentButton,
            data, ExecuteEvents.pointerEnterHandler);
        }
      }
      if (currentButton != null) {
        if (clicker.clicked ()) {
          ExecuteEvents.Execute<IPointerClickHandler> (currentButton,
            data, ExecuteEvents.pointerClickHandler);
        }
      }
    }
  }

  void ControlHose() {
    controlObject.transform.rotation = GvrController.Orientation;
+   if (GvrController.TouchDown) {  // タッチされた瞬間のみtrueになる
      // コントローラーのタッチパネルにタッチした時の位置を保存する
+     prevTouchPos = GvrController.TouchPos;
+   }
+   if (GvrController.IsTouching) {  // タッチされている時は常にtrueになる
      // タッチされたままの状態なら散水ホースの位置を動かす
      // 前回のタッチ位置との差分
+     Vector2 touchPosDelta = GvrController.TouchPos - prevTouchPos;
      // 現在の散水ホースの位置を取得
+     Vector3 position = controlObject.transform.position;
      // 散水ホースの位置を設定
+     position.x += touchPosDelta.x;  // X座標をタッチ位置のX座標の値で設定
+     position.z -= touchPosDelta.y;  // Z座標をタッチ位置のY座標の値で設定
+     controlObject.transform.position = position;

+     prevTouchPos = GvrController.TouchPos;  // 現在のタッチ位置を前回の位置として設定
+   }
  }
}
```

VRで試してみましょう。コントローラーで散水ホースの向きだけでなく、そのタッチパッドに指をタッチしながらスライドすると散水ホースの位置が動くようになったはずです。[図B-5](#fig_b_5)は散水ホースの位置と向きをコントローラーで操って、迫り来るEthanを撃退している様子です。


![図B-5 散水ホースの位置と向きを変えてEthanを撃退](images/ch13b/fig13b03.png)

<a name="fig_b_5">図B-5</a> 散水ホースの位置と向きを変えてEthanを撃退

また、スタンドアロンのDaydreamヘッドセットでポジショントラッキングを有効にした場合は、上下左右にも動けることを活かして、[図B-6](#fig_b_6)のように物陰に隠れながらEthanを攻撃することができるようになります。

![図B-6 物陰に隠れてEthanを攻撃](images/ch13b/daydream_6dof.png)

<a name="fig_b_6">図B-6</a> 物陰に隠れてEthanを攻撃

いかがでしょうか。VRの世界の中のものを操作できると楽しくなってきますね。Cardboardではトリガーボタンを押す操作があるのみでしたが、コントローラーを使ってさまざまな操作ができるようになることでVRの体験性が一気に高まったと思います。
