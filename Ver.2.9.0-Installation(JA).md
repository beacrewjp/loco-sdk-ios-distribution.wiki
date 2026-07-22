# 導入マニュアル

## 対応バージョン

本SDKを利用可能なiOSのバージョンはiOS15.0以降となっております。

## LocoSDKをご利用頂くには

LocoSDKをご利用頂くには、Locoの利用契約が必要となっております。
また、契約後に管理画面を解放致しますので、そちらを利用してビーコン等の設定が必要になります。

## SDKのインポート

LocoSDK v2.9.0 は CocoaPods もしくは Swift Package Manager を利用してプロジェクトへインポートする事が可能です。  
CocoaPodsを利用する場合はダイナミックリンク版のXCFrameworkがインポートされます  
Swift Package Manager を利用する場合、インポート時にスタティックリンク版かダイナミックリンク版を、ご利用のプロジェクトに合わせて選択するようにして下さい  

## CocoaPodsを使用したインストール

### CocoaPodsのインストール

* 既にCocoaPodsをご使用の場合は次のステップへ進んでください。

1.	ターミナルを起動し、下記コマンドを実行

    `$ sudo gem install cocoapods`

2.	インストールが終了したら下記コマンドを実行

    ` $ pod setup`

上記の手順によりCocoaPodsが利用可能になります。  
CocoaPodsのインストールが正常に終了しない場合は下記の公式サイトを参照してください。

https://guides.cocoapods.org/using/troubleshooting.html


### SDKのインポート

1. ご利用になるプロジェクトの.xcodeprojファイルと同階層へ配布している  
Podfileをコピーします（Podfileはリポジトリ内のdocフォルダ配下に有ります）

2. Podfileをエディタで開き、targetで指定されているプロジェクト名を  
ご利用になるプロジェクトの名（.xcodeprojの前半部分）に変更し上書き保存します。

    例) ご利用になるプロジェクト名がMyApplication.xcodeprojの場合  
          `taget ‘TargetProject’ do`　→　`target ‘MyApplication’ do`へ変更します。
 
3. ターミナルを開き.xcodeprojとPodfileが存在する階層へ  
移動します。

4. 下記コマンドを実行し、CocoaPodsによるインポートを行います。  

    `$ pod install`
    
5. インポートが正常に終了すると同階層にインポートを行ったプロジェクトと同名の  
.xcworkspaceファイルが生成されます。

以降は.xcworkspaceを指定してXcodeを立ち上げることによりSDKが利用可能となります。

    ※Locoフレームワークでは内部データベースとしてRealmを使用しております。既にプロジェクト内でRealmを使用している場合は  
    Podfile内のRealm指定行をコメントアウトして下さい。  

    ※Locoフレームワーク　v2.9.0　ではXcode26.4以降の環境でのビルドに対応する為、v20.0.4以降のRealmを使用する事を推奨しています。  
    v20.0.4より古いバージョンのRealmをXcode26.3以前の環境でビルドして利用したい場合はお問い合わせ下さい。  

    ※Realmの仕様により既存のスキーマ定義にLoco側で定義されているオブジェクトが入ってしまい、マイグレーション時に不具合を起こす場合が有ります。  
    これを防ぐ為にはプログラム側で使用オブジェクトの制限を行う必要が有ります。  
    詳細はドキュメント"プロジェクトで既にRealmを使用している場合の注意"を参照して下さい。  


### SDKをアップデートする場合

1. プロジェクトに配置しているPodfileを新しいバージョンの物と入れ替えます。

2. インストール時と同様にtargetの指定を変更します。

3. ターミナルを開き.xcodeprojとPodfileが存在する階層へ移動します。

4. 下記コマンドを実行し、CocoaPodsによりアップデートを行います。  

    `$ pod update`

<br>

## Swift Package Manager を使用する場合  

1. ご利用になるプロジェクトの.xcodeprojファイルをXcodeで開きます  

2. 上部メニューの [File] ＞ [Add Package Dependencies...] を選択します。  
 
3. 画面右上の検索フィールドに、下記のLocoSDK iOSの公開リポジトリのURLを貼り付けます。  

    `https://github.com/beacrewjp/loco-sdk-ios-distribution`

4. 検索結果にloco-sdk-ios-distributionが表示されたら、それを選択します。
    
5. Dependency Rule は、「Up to Next Major Version」、「2.9.0」を指定していただく事を推奨いたします。  

6. 右下の [Add Package] をクリックします。

7. ライブラリ内のどのパッケージ（ダイナミックリンク版かスタティックリンク版）をどのターゲット（アプリ本体など）に追加するかを確認する画面が出るので、選択して下さい。  

8. 再度 [Add Package] をクリックすると、プロジェクトの「Package Dependencies」セクションにBeacrewLocoライブラリと依存ライブラリであるRealm、RealmDatabaseが追加されます。  

    ※Locoフレームワークでは内部データベースとしてRealmを使用しております。既にプロジェクト内でRealmを使用している場合は  
    通常はSPMが自動的に適合するバージョンを選択してインストールを行いますが、問題が発生した場合はお問い合わせ下さい。  

    ※Locoフレームワーク　v2.9.0　ではXcode26.4以降の環境でのビルドに対応する為、v20.0.4以降のRealmを使用する事を推奨しています。  
    v20.0.4より古いバージョンのRealmをXcode26.3以前の環境でビルドして利用したい場合はお問い合わせ下さい。  

    ※Realmの仕様により既存のスキーマ定義にLoco側で定義されているオブジェクトが入ってしまい、マイグレーション時に不具合を起こす場合が有ります。  
    これを防ぐ為にはプログラム側で使用オブジェクトの制限を行う必要が有ります。  
    詳細はドキュメント"プロジェクトで既にRealmを使用している場合の注意"を参照して下さい。  


### SDKをアップデートする場合

Xcode メニューの [File] ＞ [Packages] ＞ [Update to Latest Package Versions] を実行します。
または、Xcode 左側のプロジェクトナビゲータで、BeacrewLocoのパッケージを 右クリック し、[Update Package] を選択して下さい   

<br>

## Info.plistにキーを設定する

### 1.	位置情報サービスへのアクセス許可

iOS11以降、位置情報のへのアクセスを（常に許可）と（使用中のみ許可）のどちらで利用するか  
必ず選択する仕様となりました。従いまして、ご利用になるプロジェクトのInfo.plistへ  
以下の２つのキーを設定する必要があります。

|項目  |                 値              |
|:-----|:-------------------------------|
|key	 |NSLocationAlwaysAndWhenInUseUsageDescription|
|string|`#使用目的`|                     |

|項目  |                 値              |
|:-----|:-------------------------------|
|key	 |NSLocationWhenInUseUsageDescription|
|string|`#使用目的`|       

`#使用目的`には、どのような目的で位置情報を使用するかを記述して下さい。  
設定した文言はアプリ起動後にユーザーへの許可を求めるダイアログに表示されます。  
例としては、「ビーコンへの接近を検知する為に位置情報を使用します」  
「位置情報に基づいた情報の配信に使用します」等の文言を設定します。 

XcodeでInfo.plistを編集する場合は+ボタンで項目を増やし、  
`Privacy – Location When In Use And Always Usage Description`と  
`Privacy – Location When In Use Usage Description`の２つの項目を選択し  
文言を設定して下さい。

**<重要>  
ユーザーが位置情報の利用を（使用中のみ許可）に設定した場合 Region Monitoringによるイベントが発生しなくなります。この場合、リージョンイン、リージョンアウトにアクションを設定していてもアクションイベントが呼ばれなくなり、アプリがフォアグラウンドで無いとビーコンを検知する事が出来なくなります。**  

### 2.	Bluetoothインターフェースへのアクセス許可

iOS13以降CoreBluetoothの全てのAPIが実行時にユーザーへの許可を必要とする様になりました。

Locoでは周辺ビーコンの電池残量を把握する為、Bluetoothインターフェースへのアクセスを  
行いますので、ご利用になるプロジェクトのInfo.plistへ以下のキーを設定する必要があります。

|項目  |                 値              |
|:-----|:-------------------------------|
|key	 |NSBluetoothAlwaysUsageDescription|
|string|`#使用目的`|       

`#使用目的`には、お使いになるアプリで他にBluetoothインターフェースを使用していなければ  
「ビーコンの電池残量の取得に使用します」等の文言を設定して下さい。  

設定した文言はアプリ起動後にユーザーへの許可を求めるダイアログに表示されます。

XcodeでInfo.plistを編集する場合は+ボタンで項目を増やし  
`Privacy – Bluetooth Always Usage Description`を選択し、文言を設定して下さい。

<br>

## アプリにLocoを追加する

以下の記述をソースコードに追加して使用します。

1. LocoモジュールをUIViewControllerサブクラスかUIApplicationDelegateサブクラスへ  
インポートします。

    `#import <BeacrewLoco/BeacrewLoco.h>`

2. 初期化メソッドを実行

    通常は`viewDidLoad`メソッドか`application:didFinishLaunchingWithOptions:`メソッドを使用します。  

    `[[BCLManager sharedManager] initWithApiKey:apiKey autoScan:YES];`   
    ※apiKeyには配布されたAPIキー文字列をセットして下さい

上記の手順によりサーバから必要な情報が取り込まれ  
ビーコンの検知（Beacon RangingおよびRegion Monitoring）とロギングが  
自動的に開始されます。

* 端末の Bluetooth 設定が OFF にされている場合、初期化時に Bluetooth の設定変更を促すダイアログが表示されますが、[BCLManager showBluetoothDialog:NO]を初期化前に呼び出す事により抑制する事が出来ます。

<br>

## SDKの実装例1 - 発生したアクションの情報を取得する

管理コンソールにてビーコン検知、リージョン進入、リージョン退出に割り当てられたアクションの情報は  
delegateプロトコルを通して取得できます。  

```
1. 使用するクラスにデリゲートのプロトコルを宣言
@interface MyViewController : UIViewController <BCLManagerDelegate>

2. 使用するクラス内でデリゲートを指定
- (void)viewWillAppear:(BOOL)animated {
    [super viewWillAppear:animated];
    [BCLManager sharedManager].delegate = self;
}

3. 同クラス内に didActionCalled メソッドを追加
- (void)didActionCalled:(BCLAction *)action type:(NSString *)type source:(id)source {
    // アクション発生時の処理をここに実装
    // 下記の例ではアクションパラメータ"kind"にアクションの種別が
    // パラメータ"page"もしくは"push"に各アクション実行時に使用する情報がサーバへ設定されている場合を想定しています
    NSMutableDictionary *mdic = [NSMutableDictionary dictionary];
    for (BCLParam *param in action.params) {
        [mdic setObject:param.value forKey:param.key];
    }
    NSString *kind = mdic[@"kind"];
    if ([kind isEqualToString:@"web"]) {
        NSString *page = mdic[@"page"];
        [self showPage:page];
    } else if ([kind isEqualToString:@"push"]) {
        NSString *message = mdic[@"message"];
        [self pushMessage:message];
    }
}
```

<br>

## SDKの実装例2 - Rangingで検知されたビーコンの情報を取得する

アプリがフォアグラウンド時に動作可能なBeacon Rangingで検知されたビーコンの情報は  
delegateプロトコルを通して取得できます。  
なおLocoのSDKで検知可能なビーコンは、管理画面に登録されているものに限られます。

```
1. 使用するクラスにデリゲートのプロトコルを宣言
@interface MyViewController : UIViewController <BCLManagerDelegate>

2. 使用するクラス内でデリゲートを指定
- (void)viewWillAppear:(BOOL)animated {
    [super viewWillAppear:animated];
    [BCLManager sharedManager].delegate = self;
}

3. 同クラス内に didRangeBeacons: メソッドを追加
- (void)didRangeBeacons:(NSArray<BCLBeacon*> *)beacons {
    // Rangingで検知したBeaconについての処理をここに実装
    for (BCLBeacon *beacon in beacons) {
        NSLog(@”ranged: %@”, beacon.localName);
    }
}
```
didRangeBeacons:の間隔は  
Core Location FrameworkのBeacon Rangingと同様に毎秒単位となっています。

<br>

## SDKの実装例3 - Region MonitoringでリージョンへのIn/Out情報を取得する

アプリがバックグラウンド時でも動作可能なRegion Monitoringにて  
リージョンIn/Out情報を取得するには、delegateプロトコルを通して取得します。  

なお、アプリが全く立ち上がっていない状態（`*1`）でも  
Region Monitoringでアプリは一時的にバックグラウンド状態で立ち上がりますので  
リージョンIn/Outに伴うdelegateはUIApplicationDelegateサブクラスへの実装が推奨されます。

`*1`: App Switcher一覧に表示されていないTerminated状態

```
1. 使用するクラスにデリゲートのプロトコルを宣言
@interface AppDelegate : UIApplicationDelegate <BCLManagerDelegate>

2. 使用するクラス内でデリゲートを指定
- (BOOL)application:(UIApplication *)application 
 didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    [BCLManager sharedManager].delegate = self;
    return YES;
}

3. 同クラス内に didEnterRegion: および didExitRegion: メソッドを追加
- (void)didEnterRegion:(BCLRegion *)region {
    // Region Monitoringで検知したRegion Inについての処理をここに実装
    // 例: ローカル通知でRegion INメッセージを表示
    NSString *body = [NSString stringWithFormat:@”%@ にようこそ！”, region.name];
    UILocalNotification *notif = [[UILocalNotification alloc] init];
    notif.fireDate = [NSDate date];
    notif.alertBody = body;
    [[UIApplication sharedApplication] scheduleLocalNotification:notif];
}

- (void)didExitRegion:(BCLRegion *)region {
    // Region Monitoringで検知したRegion Outについての処理をここに実装
}
```

<br>

## SDKの実装例4 – EventLogを活用して任意の情報を記録する

EventLogを用いると、アプリからSDKに対して好きなタイミングで  
任意の文字列を記録することが出来ますので、記録されたログを使用した分析などに活用できます。

ケース1. アプリ上での操作のログを記録することで、ビーコン・リージョンログと絡め、特定位置でのユーザー行動に活用する事が可能になります  
```
ログを記録したい処理の中に addEventLog:value: メソッドを追加します。
- (IBAction)cancelButtonPushed {
   // 通常の処理
   [self cancelMethod];

   // 追加：Locoにキャンセル操作ログを記録する
   [[BCLManager sharedManager] addEventLog:@”mainView” value:@”cancel”]; 
}
```

ケース2. アプリで管理しているユーザーIDをLocoのイベントログとして記録することでLocoのデバイスIDと共にログとして記録される為
アプリ側で保持しているユーザー属性とビーコン・リージョンログの情報を、アプリユーザーIDとLocoデバイスIDを使って付き合わせる事が可能になり
特定位置で活動しているユーザー属性の傾向などの分析に活用する事が可能になります  
```
LocoSDKの初期化が完了しており、アプリのユーザー情報が取得できる状態である事を前提に addEventLog:value: メソッドを使用してログを記録します
- (void)loggingUserID（LocoSDKの初期化完了後、メイン画面のスタート時などに実行しておく） {
   // アプリのユーザーID取得
   NSString *userId = [（アプリのユーザーID取得処理）];

   // LocoのイベントログとしてアプリのユーザーIDを記録する
   [[BCLManager sharedManager] addEventLog:@”APP_USER_ID” value:userId]; 
}
```

記録されたEventLogはSDK内で蓄積し定期的にサーバに送信されるので  
別途送信処理を実装する必要はありません。  
またサーバに蓄積されたEventLogはAPIから取得可能です。