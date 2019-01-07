# プログラミングガイド

<br>

## アプリケーションへLocoSDKを組み込む

以下の記述をソースコードに追加して使用します。

1. LocoモジュールをUIViewControllerサブクラスかUIApplicationDelegateサブクラスへ  
インポートします。

    `#import <BeacrewLoco/BeacrewLoco.h>`

2. 初期化メソッドを実行

    通常は`viewDidLoad`メソッドか`application:didFinishLaunchingWithOptions:`メソッドを使用します。  

    `[[BCLManager sharedManager] initWithApiKey:apiKey autoScan:YES];`   
    ※apiKeyには配布されたAPIキー文字列をセットして下さい

    上記の手順によりサーバから必要な情報が取り込まれ、ビーコンの検知（Beacon RangingおよびRegion Monitoring）とロギングが  
自動的に開始されます。

* 端末の Bluetooth 設定が OFF にされている場合、初期化時に Bluetooth の設定変更を促すダイアログが表示されますが、[BCLManager showBluetoothDialog:NO]を初期化前に呼び出す事により抑制する事が出来ます。  

<br>

## アクションの検知

管理コンソールにてビーコン検知、リージョン進入、リージョン退出に割り当てられたアクションの情報は  
BCLManagerDelegateプロトコルを通して取得できます。  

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

## イベントログ機能を利用する

EventLog機能を用いる事により、アプリからSDKに対して好きなタイミングで任意の文字列を記録することができます。
アプリ上での操作をEventLogにより記録することで、LocoSDKが自動的に記録するビーコンログ、リージョンログと紐付けてユーザの操作とロケーションを絡めた分析などへの応用が可能です。  

```
1. ログを記録したい処理の中に addEventLog:value: メソッドを追加します。
- (IBAction)cancelButtonPushed {
   // 通常の処理
   [self cancelMethod];

   // 追加：Locoにキャンセル操作ログを記録する
   [[BCLManager sharedManager] addEventLog:@”mainView” value:@”cancel”]; 
}
```

記録されたEventLogはSDK内部で蓄積され、定期的にサーバに送信されるので、別途送信処理を実装する必要はありません。  
またサーバに蓄積されたEventLogはJointAPIを使用して取得可能です。

<br>

## レンジング機能を利用する

通常Locoではアクション機能を利用してビーコンの検知をハンドリングする事が出来ますが、BCLManagerDelegateプロトコルを通して直接、Rengingにによるビーコン検知情報を取得する事も可能です。  
ただし、LocoのSDKで検知可能なビーコンは管理画面でアプリに紐付けられているビーコンに限定されています。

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

## リージョンモニタリング機能をを利用する

通常Locoではアクション機能を利用してリージョンIn/Outをハンドリングする事ができますが、BCLManagerDelegateプロトコルを通して直接、Region MonitoringによるIn/Out情報を取得する事も可能です。  

なお、アプリが全く立ち上がっていない状態（`*1`）であっても、Region Monitoringによる検知でアプリは一時的に非表示状態で立ち上がります。UIViewControllerにdelegateを設定した場合、当該Viewが立ち上がっていない場合が想定されますので、リージョンIn/Outに伴うdelegateを確実に処理するにはUIApplicationDelegateサブクラスへの実装が推奨されます。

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
