# Firebase Analyticsの利用

## 概要

### Firebase Analyticsのインストール

以下Googleのインストールマニュアルを参照してください。

https://firebase.google.com/docs/analytics/ios/start?hl=ja

## 各イベントでのFirebase Analyticsへのイベント送信方法

### ビーコンレンジング時のイベント送信方法

``` obj-c
- (void)didRangeBeacons:(NSArray *)beacons {    
    BCLBeacon *beacon = [beacons firstObject];
    // Sending ranging event log to firebase
    [FIRAnalytics logEventWithName:@"Ranging"
                        parameters:@{
                                     @"name": beacon.name
                                     }];
}
```

### リージョンIN時のイベント送信方法

``` obj-c
- (void)didEnterRegion:(BCLRegion *)region {
    // Sending region in event log to firebase
    [FIRAnalytics logEventWithName:@"RegionIn"
                        parameters:@{
                                     @"name": region.name
                                     }];
}

```

### リージョンOUT時のイベント送信方法

``` obj-c
- (void)didExitRegion:(BCLRegion *)region {
    // Sending region out event log to firebase
    [FIRAnalytics logEventWithName:@"RegionOut"
                        parameters:@{
                                     @"name": region.name
                                     }];
}
```

### アクション発生時のイベント送信方法

``` obj-c
- (void)didActionCalled:(BCLAction *)action type:(NSString *)type source:(id)source {
    // Sending action event log to firebase
    [FIRAnalytics logEventWithName:@"Action"
                        parameters:@{
                                     @"name": action.name
                                     }];
}
```
