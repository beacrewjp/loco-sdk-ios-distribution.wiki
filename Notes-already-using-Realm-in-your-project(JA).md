# プロジェクトで既にRealmを使用している場合の注意

Locoフレームワークでは内部データベースとしてRealmを使用しております。

既にプロジェクト内でRealmを使用している場合、Podfile内のRealm指定行をコメントアウトして下さい。

Locoフレームワークではv2系のRealmを使用しておりますが、v3系、v4系、v5系のRealmを使用した場合でも正常に動作する事を確認しています。  

データベースファイルはLoco独自の物を使用する様になっており、既存のデータベースへデータが混入して記録される事は有りません。  

Realmの仕様により、既存のスキーマ定義にLoco側で定義されているオブジェクトが入ってしまい、マイグレーション時に不具合を起こす場合が有ります。  
これを防ぐ為にはプログラム側で使用オブジェクトの制限を行う必要が有ります。  

## Realmで使用するオブジェクトを制限する方法

Realmで使用するオブジェクトを制限するには、コンフィグレーションの設定時に使用するオブジェクトの一覧を設定する必要が有ります。
例えば既存プロジェクトでCompanyというオブジェクトとEmployeeというオブジェクトを定義してRealmで使用している場合、次のようにコンフィグレーションへ設定します。

### objective-c 
```
RLMRealmConfiguration *config = [RLMRealmConfiguration defaultConfiguration];
config.objectClasses = @[[Company class], [Employee class]];
```
### swift 
```
var config = Realm.Configuration.defaultConfiguration
config.objectTypes = [Company.self, Employee.self]
```
## Loco側のRealmでマイグレーションが失敗してしまう場合

何らかの理由（上記オブジェクト制限などをしていなかった場合など）で、Loco側のRealmでマイグレーションが発生し、動作が止まってしまう場合は、BCLManagerの生成前（sharedManager呼び出し前）にdeleteRealmIfMigrationNeededメソッドでYESを設定してから生成する事によりデータベースファイルを初期化する事が出来ます。  

※この処理を実行した場合、LocoSDKにより生成されるデバイスIDが初期化され、別の値になります。また、内部に保持していたサーバー未送信のログ情報も失われます。
