
# Loco Joint API 利用ガイド

<br>

## はじめに

Loco Joint API は、Loco SDK 内で発生したイベントログ・任意の処理に組み込んだイベントログ、各種設定情報を取得し、分析等へご利用頂くためのAPI群となっています。

## 日付・時刻について

データの日付と時刻のタイムゾーンは全て JST（日本標準時）として扱われます。

## API Secret の取得方法

Loco Joint API は、呼び出しの際に API Secret というデータが必要です。API Secret は、管理画面のApps画面より取得が可能です。また、API Secret を元にアクセス制御が行われるため、お取り扱いにご注意ください。

## API へのアクセス方法

各種APIへのアクセス例として、curlコマンドによる例を以下に記載します。
「API Secret の取得方法」の項目にて、取得したAPI Secretをヘッダーにセットし
APIを呼び出して下さい。

```
$ curl  -X GET \
   -H "secret: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx" \
   https://api.bc-loco.jp/api/region_logs
```

<br>

## 各種ログデータ解説

<br>

## Device Log データについて

Device Log は、ユーザ端末の機種・OS・BlueToothの状態・Wifiの状態等が記録され、それらの情報を集計等にご利用頂けます。
また、アプリを起動した際に一意のDevice IDが割り当てられ、ユーザー別の集計等を行う為のキーとして利用可能です。

### Device Logs API の出力

返却データ（JSON形式）

|項目|型|説明|
|-|-|-|
|code|数値|HTTPステータスコード|
|message|文字列|HTTPステータスコードに伴うサーバメッセージ|
|payload|配列|ペイロード配列|
|&emsp;total|数値|トータル件数|
|&emsp;nbspper_page|数値|１ページあたりデータ件数|
|&emsp;current_page|数値|現在のページ数|
|&emsp;last_page|数値|最後のページ数|
|&emsp;next_page_url|文字列|次ページのURL|
|&emsp;prev_page_url|文字列|前ページのURL|
|&emsp;from|数値|始点行数|
|&emsp;to|数値|終点行数|
|&emsp;data|配列|データ配列|xxx
|&emsp;&emsp;id|文字列|データID|
|&emsp;&emsp;bundle_id|文字列|バンドルID（アプリのバンドルIDになります）|
|&emsp;&emsp;device_id|文字列|LocoSDKが割り当てた端末毎の一意となる識別ID|
|&emsp;&emsp;os_type|文字列|端末種別(iOS, Android)|
|&emsp;&emsp;os_version|文字列|端末OSバージョン|
|&emsp;&emsp;sdk_version|文字列|LocoSDK利用バージョン|
|&emsp;&emsp;model|文字列|端末モデル名|
|&emsp;&emsp;bluetooth|ブール型|端末のBlueTooth利用可否状態|
|&emsp;&emsp;location|ブール型|端末のGPS利用可否状態|
|&emsp;&emsp;detected|文字列|アプリでのイベント発生日時|
|&emsp;&emsp;arrived|文字列|データベースへの登録日時|

### 活用例

* ユーザー増加数やアクティブユーザー数の集計
* ユーザーのプラットホーム（iOS/Android）の割合を集計
* ユーザーのOSバージョン分布を集計

<br>

## Region Log データについて

Region Log はリージョンモニタリングイベント発生時に、ログデータが生成されます。
このデータは、アプリケーションが、ログ送信可能な状態であれば、最短1秒から最長3600秒の範囲（※管理画面の設定によりログ送信頻度は変更可能）で、データが送信されるため、ニアリアルタイムな分析処理が可能となっております。

### Region Logs API の出力

返却データ（JSON形式）

|項目|型|説明|
|-|-|-|
|code|数値|HTTPステータスコード|
|message|文字列|HTTPステータスコードに伴うサーバメッセージ|
|payload|配列|ペイロード配列|
|&emsp;total|数値|トータル件数|
|&emsp;per_page|数値|１ページあたりデータ件数|
|&emsp;current_page|数値|現在のページ数|
|&emsp;last_page|数値|最後のページ数|
|&emsp;next_page_url|文字列|次ページのURL|
|&emsp;prev_page_url|文字列|前ページのURL|
|&emsp;from|数値|始点行数|
|&emsp;to|数値|終点行数|
|&emsp;data|配列|データ配列|
|&emsp;&emsp;id|文字列|データ番号|
|&emsp;&emsp;bundle_id|文字列|バンドルID（アプリのバンドルIDになります）|
|&emsp;&emsp;device_id|文字列|LocoSDKが割り当てた端末毎の一意となる識別ID|
|&emsp;&emsp;region_id|文字列|リージョンID|
|&emsp;&emsp;in_out|ブール型|リージョンIN/OUT種別（true: in, false: out)|
|&emsp;&emsp;detected|文字列|アプリでのイベント発生日時|
|&emsp;&emsp;arrived|文字列|データベースへの登録日時|

### 活用例

* リージョンインのユニークデバイスIDを集計して当該リージョンへの来訪者数を分析
* リージョンイン、アウトのイベント発生時間を元にユーザーの滞留時間を分析

<br>

## Beacon Logデータについて

Beacon Log はビーコンレンジングイベント発生時に、ログデータが生成されます。
このデータは、アプリケーションが、ログ送信可能な状態であれば、最短1秒から最長3600秒の範囲（※管理画面の設定によりログ送信頻度は変更可能）で、データが送信されるため、ニアリアルタイムな分析処理が可能となっております。

### Beacon Logs API の出力

返却データ（JSON形式）

|項目|型|説明|
|-|-|-|
|code|数値|HTTPステータスコード
|message|文字列|HTTPステータスコードに伴うサーバメッセージ
|payload|配列|ペイロード配列
|&emsp;total|数値|トータル件数
|&emsp;per_page|数値|１ページあたりデータ件数
|&emsp;current_page|数値|現在のページ数
|&emsp;last_page|数値|最後のページ数
|&emsp;next_page_url|文字列|次ページのURL
|&emsp;prev_page_url|文字列|前ページのURL
|&emsp;from|数値|始点行数
|&emsp;to|数値|終点行数
|&emsp;data|配列|データ配列
|&emsp;&emsp;id|文字列|データID
|&emsp;&emsp;bundle_id|文字列|バンドルID（アプリのバンドルIDになります）
|&emsp;&emsp;device_id|文字列|LocoSDKが割り当てた端末毎の一意となる識別ID
|&emsp;&emsp;beacon_id|文字列|ビーコンID
|&emsp;&emsp;rssi|数値|電波強度（dBm)
|&emsp;&emsp;abs_height|数値|絶対高度
|&emsp;&emsp;latitude|数値|緯度
|&emsp;&emsp;longitude|数値|軽度
|&emsp;&emsp;detected|文字列|アプリでのイベント発生日時
|&emsp;&emsp;arrived|文字列|データベースへの登録日時

### 活用例

* デバイスID毎のビーコンログを集計することによりユーザーの回遊分析をする事が可能に
* イベントログ（後述）と組み合わせる事によりユーザーがアプリで行った操作と位置を紐付けて分析する事が可能に

<br>

## Event Log データについて

Event Log を用いると、アプリからSDKに対して好きなタイミングで任意の文字列を記録することができ、APIでログデータとして取り出す事が出来ます。
送信時のKey, Value値は255文字までの任意の文字列の指定が可能となっており、お客様側の各種ID等を格納することで、容易に独自パラメータによる、集計等が可能になります。
このデータは、アプリケーションが、ログ送信可能な状態であれば、最短1秒から最長3600秒の範囲（※管理画面の設定によりログ送信頻度は変更可能）で、データが送信されるため、ニアリアルタイムな分析処理が可能となっております。

### Event Logs API の出力

返却データ（JSON形式）

|項目|型|説明|
|-|-|-|
|code|数値|HTTPステータスコード
|message|文字列|HTTPステータスコードに伴うサーバメッセージ
|payload|配列|ペイロード配列
|&emsp;total|数値|トータル件数
|&emsp;per_page|数値|１ページあたりデータ件数
|&emsp;current_page|数値|現在のページ数
|&emsp;last_page|数値|最後のページ数
|&emsp;next_page_url|文字列|次ページのURL
|&emsp;prev_page_url|文字列|前ページのURL
|&emsp;from|数値|始点行数
|&emsp;to|数値|終点行数
|&emsp;data|配列|データ配列
|&emsp;&emsp;id|文字列|データID
|&emsp;&emsp;bundle_id|文字列|バンドルID（アプリのバンドルIDになります）
|&emsp;&emsp;device_id|文字列|LocoSDKが割り当てた端末毎の一意となる識別ID
|&emsp;&emsp;event_key|文字列|イベントキー値
|&emsp;&emsp;event_value|文字列|イベントバリュー値
|&emsp;&emsp;detected|文字列|アプリでのイベント発生日時
|&emsp;&emsp;arrived|文字列|データベースへの登録日時

### 活用例

* ボタンなどのUIが押された時に発行する事によりユーザーの操作ログとして使用
* ビーコンログ、リージョンログと組み合わせ特定位置でのアプリの利用状況の統計に利用

<br>

## Battery Logデータについて

BatteryLogデータはLocoSDKがビーコンに反応すると、生成されます。
BatteryLogデータを用いると各ビーコンの電池残量を取得する事が出来ます。

### Battery Logs API の出力

返却データ（JSON形式）

|項目|型|説明
|-|-|-|
|code|数値|HTTPステータスコード
|message|文字列|HTTPステータスコードに伴うサーバメッセージ
|payload|配列|ペイロード配列
|&emsp;total|数値|トータル件数
|&emsp;per_page|数値|１ページあたりデータ件数
|&emsp;current_page|数値|現在のページ数
|&emsp;last_page|数値|最後のページ数
|&emsp;next_page_url|文字列|次ページのURL
|&emsp;prev_page_url|文字列|前ページのURL
|&emsp;from|数値|始点行数
|&emsp;to|数値|終点行数
|&emsp;data|配列|データ配列
|&emsp;&emsp;id|文字列|データID
|&emsp;&emsp;bundle_id|文字列|バンドルID（アプリのバンドルIDになります）
|&emsp;&emsp;device_id|文字列|LocoSDKが割り当てた端末毎の一意となる識別ID
|&emsp;&emsp;beacon_id|文字列|ビーコンID
|&emsp;&emsp;batteryf|文字列|バッテリー残量（％）
|&emsp;&emsp;detected|文字列|アプリでのイベント発生日時
|&emsp;&emsp;arrived|文字列|データベースへの登録日時

### 活用例

* 電池残量の状況を取得し、アラートメールを出す処理などに利用

<br>

## Clusters, Beacons, Regions, Actions データについて

Clusters, Beacons, Regions, Actions APIは、各種ログに出力されるClusterID, BeaconID, RegionID, ActionIDをキーとして、それぞれの設定の詳細情報を取得することが出来ます。

### Clusters API の出力（一覧）

返却データ（JSON形式）

|項目|型|説明|
|-|-|-|
|code|数値|HTTPステータスコード
|message|文字列|HTTPステータスコードに伴うサーバメッセージ
|payload|配列|ペイロード配列
|&emsp;total|数値|トータル件数
|&emsp;per_page|数値|１ページあたりデータ件数
|&emsp;current_page|数値|現在のページ数
|&emsp;last_page|数値|最後のページ数
|&emsp;next_page_url|文字列|次ページのURL
|&emsp;prev_page_url|文字列|前ページのURL
|&emsp;from|数値|始点行数
|&emsp;to|数値|終点行数
|&emsp;data|配列|データ配列
|&emsp;&emsp;id|文字列|データ番号
|&emsp;&emsp;name|文字列|名称
|&emsp;&emsp;tag|文字列|タグ
|&emsp;&emsp;image|文字列|イメージPATH
|&emsp;&emsp;cm_per_pixel|数値|１ピクセル辺りの距離(cm)（ビーコンによる位置測定用）
|&emsp;&emsp;att_coef|数値|距離補正係数（ビーコンによる位置測定用）
|&emsp;&emsp;parent_id|文字列|親クラスタID
|&emsp;&emsp;beacons|配列|ビーコン配列
|&emsp;&emsp;&emsp;id|文字列|ビーコンID
|&emsp;&emsp;created|文字列|データ作成日
|&emsp;&emsp;updated|文字列|データ更新日
|&emsp;&emsp;enabled|文字列|データの状態

### Clusters API の出力（詳細）

返却データ（JSON形式）

|項目|型|説明|
|-|-|-|
|code|数値|HTTPステータスコード
|message|文字列|HTTPステータスコードに伴うサーバメッセージ
|payload|配列|ペイロード配列
|&emsp;id|文字列|データ番号
|&emsp;name|文字列|名称
|&emsp;tag|文字列|タグ
|&emsp;image|文字列|イメージPATH
|&emsp;cm_per_pixel|数値|１ピクセル辺りの距離(cm)（ビーコンによる位置測定用）
|&emsp;att_coef|数値|距離補正係数（ビーコンによる位置測定用）
|&emsp;parent_id|文字列|親クラスタID
|&emsp;beacons|配列|ビーコン配列
|&emsp;&emsp;id|文字列|ビーコンID
|&emsp;created|文字列|データ作成日
|&emsp;updated|文字列|データ更新日
|&emsp;enabled|文字列|データの状態

### Actions API の出力（一覧）

返却データ（JSON形式）

|項目|型|説明|
|-|-|-|
|code|数値|HTTPステータスコード
|message|文字列|HTTPステータスコードに伴うサーバメッセージ
|payload|配列|ペイロード配列
|&emsp;total|数値|トータル件数
|&emsp;per_page|数値|１ページあたりデータ件数
|&emsp;current_page|数値|現在のページ数
|&emsp;last_page|数値|最後のページ数
|&emsp;next_page_url|文字列|次ページのURL
|&emsp;prev_page_url|文字列|前ページのURL
|&emsp;from|数値|始点行数
|&emsp;to|数値|終点行数
|&emsp;data|配列|データ配列
|&emsp;&emsp;id|文字列|データ番号
|&emsp;&emsp;name|文字列|名称
|&emsp;&emsp;uri|文字列|URI
|&emsp;&emsp;interval|数値|アクションのイベント発生間隔（秒）
|&emsp;&emsp;params|配列|パラメータ
|&emsp;&emsp;&emsp;key|文字列|キー値
|&emsp;&emsp;&emsp;value|文字列|バリュー値
|&emsp;&emsp;created|文字列|データ作成日
|&emsp;&emsp;updated|文字列|データ更新日
|&emsp;&emsp;enabled|文字列|データの状態

### Actions API の出力（詳細）

返却データ（JSON形式）

|項目|型|説明|
|-|-|-|
|code|数値|HTTPステータスコード
|message|文字列|HTTPステータスコードに伴うサーバメッセージ
|payload|配列|ペイロード配列
|&emsp;id|文字列|データID
|&emsp;name|文字列|名称
|&emsp;uri|文字列|URI
|&emsp;interval|数値|アクションのイベント発生間隔（秒）
|&emsp;params|配列|パラメータ
|&emsp;&emsp;key|文字列|キー値
|&emsp;&emsp;value|文字列|バリュー値
|&emsp;created|文字列|データ作成日
|&emsp;updated|文字列|データ更新日
|&emsp;enabled|文字列|データの状態

### Regions API の出力（一覧）

返却データ（JSON形式）

|項目|型|説明|
|-|-|-|
|code|数値|HTTPステータスコード
|message|文字列|HTTPステータスコードに伴うサーバメッセージ
|payload|配列|ペイロード配列
|&emsp;total|数値|トータル件数
|&emsp;per_page|数値|１ページあたりデータ件数
|&emsp;current_page|数値|現在のページ数
|&emsp;last_page|数値|最後のページ数
|&emsp;next_page_url|文字列|次ページのURL
|&emsp;prev_page_url|文字列|前ページのURL
|&emsp;from|数値|始点行数
|&emsp;to|数値|終点行数
|&emsp;data|配列|データ配列
|&emsp;&emsp;id|文字列|データ番号
|&emsp;&emsp;name|文字列|名称
|&emsp;&emsp;type|文字列|リージョン種別（Beacon、Geofence）
|&emsp;&emsp;uuid|文字列|UUID値
|&emsp;&emsp;major|数値|メジャー値
|&emsp;&emsp;minor|数値|マイナー値
|&emsp;&emsp;in|文字列|リージョンIN時のアクションID
|&emsp;&emsp;out|文字列|リージョンOUT時のアクションID
|&emsp;&emsp;created|文字列|データ作成日
|&emsp;&emsp;updated|文字列|データ更新日
|&emsp;&emsp;enabled|文字列|データの状態

### Regions API の出力（詳細）

返却データ（JSON形式）

|項目|型|説明|
|-|-|-|
|code|数値|HTTPステータスコード
|message|文字列|HTTPステータスコードに伴うサーバメッセージ
|payload|配列|ペイロード配列
|&emsp;id|文字列|データ番号
|&emsp;name|文字列|名称
|&emsp;type|文字列|リージョン種別（Beacon、Geofence）
|&emsp;uuid|文字列|UUID値
|&emsp;major|数値|メジャー値
|&emsp;minor|数値|マイナー値
|&emsp;in|文字列|リージョンIN時のアクションID
|&emsp;out|文字列|リージョンOUT時のアクションID
|&emsp;created|文字列|データ作成日
|&emsp;updated|文字列|データ更新日
|&emsp;enabled|文字列|データの状態

### Beacons API の出力（一覧）

返却データ（JSON形式）

|項目|型|説明|
|-|-|-|
|code|数値|HTTPステータスコード|
|message|文字列|HTTPステータスコードに伴うサーバメッセージ|
|payload|配列|ペイロード配列|
|&emsp;total|数値|トータル件数|
|&emsp;per_page|数値|１ページあたりデータ件数|
|&emsp;current_page|数値|現在のページ数|
|&emsp;last_page|数値|最後のページ数|
|&emsp;next_page_url|文字列|次ページのURL|
|&emsp;prev_page_url|文字列|前ページのURL|
|&emsp;from|数値|始点行数|
|&emsp;to|数値|終点行数|
|&emsp;data|配列|データ配列|
|&emsp;&emsp;id|文字列|データ番号|
|&emsp;&emsp;name|文字列|名称|
|&emsp;&emsp;uuid|文字列|UUID値|
|&emsp;&emsp;major|数値|メジャー値|
|&emsp;&emsp;minor|数値|マイナー値|
|&emsp;&emsp;tx_power|数値|ビーコン出力値|
|&emsp;&emsp;baterry|数値|バッテリー残量（%）|
|&emsp;&emsp;local_name|文字列|ローカル名称|
|&emsp;&emsp;module_id|文字列|ビーコンユニークID|
|&emsp;&emsp;model|文字列|モデル名|
|&emsp;&emsp;manufacturer|文字列|製造メーカー|
|&emsp;&emsp;note|文字列|ノート|
|&emsp;&emsp;x|数値|座標x（位置測位向け）|
|&emsp;&emsp;y|数値|座標y（位置測位向け）|
|&emsp;&emsp;h|数値|設置高度（cm）（位置測位向け）|
|&emsp;&emsp;latitude|数値|緯度|
|&emsp;&emsp;longitude|数値|経度|
|&emsp;&emsp;abs_height|数値|絶対高度|
|&emsp;&emsp;action|文字列|ビーコン検知時のアクションID|
|&emsp;&emsp;created|文字列|データ作成日|
|&emsp;&emsp;updated|文字列|データ更新日|
|&emsp;&emsp;enabled|文字列|データの状態|

### Beacons API の出力（詳細）

返却データ（JSON形式）  

|項目|型|説明|
|-|-|-|
|code|数値|HTTPステータスコード|
|message|文字列|HTTPステータスコードに伴うサーバメッセージ|
|payload|配列|ペイロード配列|
|&emsp;id|文字列|データ番号|
|&emsp;name|文字列|名称|
|&emsp;uuid|文字列|UUID値|
|&emsp;major|数値|メジャー値|
|&emsp;minor|数値|マイナー値|
|&emsp;tx_power|数値|ビーコン出力値|
|&emsp;baterry|数値|バッテリー残量（%）|
|&emsp;local_name|文字列|ローカル名称|
|&emsp;module_id|文字列|ビーコンユニークID|
|&emsp;model|文字列|モデル名|
|&emsp;manufacturer|文字列|製造メーカー|
|&emsp;note|文字列|ノート|
|&emsp;x|数値|座標x（位置測位向け）|
|&emsp;y|数値|座標y（位置測位向け）|
|&emsp;h|数値|設置高度（cm）（位置測位向け）|
|&emsp;latitude|数値|緯度|
|&emsp;longitude|数値|経度|
|&emsp;abs_height|数値|絶対高度|
|&emsp;action|文字列|ビーコン検知時のアクションID|
|&emsp;created|文字列|データ作成日|
|&emsp;updated|文字列|データ更新日|
|&emsp;enabled|文字列|データの状態|

### 活用例

* 各種ログのIDとマッチングさせ詳細情報を取得する事でより高度な分析に利用

<br>

## API 一覧

|項目|URL|説明|
|-|-|-|
|Region Logs API|https://api.bc-loco.jp/api/region_logs|DeviceID毎のリージョンIN/OUT情報|
|Beacon Logs API|https://api.bc-loco.jp/api/beacon_logs|DeviceID毎のビーコン受信情報|
|Device Logs API|https://api.bc-loco.jp/api/device_logs|DeviceID毎の詳細情報|
|Event Logs API|https://api.bc-loco.jp/api/event_logs|DeviceID毎のイベント発生情報|
|Battery Logs API|https://api.bc-loco.jp/api/battery_logs|BeaconID毎のバッテリー残量情報|
|Clusters(list) API|https://api.bc-loco.jp/api/clusters|クラスタの一覧情報を取得できます|
|Clusters(detail) API|https://api.bc-loco.jp/api/clusters/{ID}|クラスタの詳細情報を取得できます|
|Actions(list) API|https://api.bc-loco.jp/api/actions|アクションの一覧情報を取得できます|
|Actions(detail) API|https://api.bc-loco.jp/api/actions/{ID}|アクションの詳細情報を取得できます|
|Regions(list) API|https://api.bc-loco.jp/api/regions|リージョンの一覧情報を取得できます|
|Regions(detail) API|https://api.bc-loco.jp/api/regions/{ID}|リージョンの詳細情報を取得できます|
|Beacons(list) API|https://api.bc-loco.jp/api/beacons|ビーコンの一覧情報を取得できます|
|Beacons(detail) API|https://api.bc-loco.jp/api/beacons/{ID}|ビーコンの詳細情報を取得できます|
