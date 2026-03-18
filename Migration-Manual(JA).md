## 目次

- [LocoSDK Ver1.xからLocoSDK Ver2.0.1への移行方法](#locosdk-ver1xからlocosdk-ver201への移行方法)
- [LocoSDK Ver2.0.0からLocoSDK Ver2.0.1への移行方法](#locosdk-ver200からlocosdk-ver201への移行方法)
- [LocoSDK Ver2.1.0への移行方法](#locosdk-ver210への移行方法)
- [LocoSDK Ver2.2.0への移行方法](#locosdk-ver220への移行方法)
- [LocoSDK Ver2.3.0への移行方法](#locosdk-ver230への移行方法)
- [LocoSDK Ver2.4.0への移行方法](#locosdk-ver240への移行方法)
- [LocoSDK Ver2.5.1への移行方法](#locosdk-ver251への移行方法)
- [LocoSDK Ver2.6.0への移行方法](#locosdk-ver260への移行方法)
- [LocoSDK Ver2.6.1への移行方法](#locosdk-ver261への移行方法)
- [LocoSDK Ver2.6.1.1への移行方法](#locosdk-ver2611への移行方法)
- [LocoSDK Ver2.6.1.1へ手動でアップデートを行う方法](#locosdk-ver2611へ手動でアップデートを行う方法)
- [LocoSDK Ver2.6.2への移行方法](#locosdk-ver262への移行方法)
- [LocoSDK Ver2.6.2へ手動でアップデートを行う方法](#locosdk-ver262へ手動でアップデートを行う方法)
- [LocoSDK Ver2.7.0への移行方法](#locosdk-ver270への移行方法)
- [LocoSDK Ver2.7.0へ手動でアップデートを行う方法](#locosdk-ver270へ手動でアップデートを行う方法)
- [LocoSDK Ver2.7.1への移行方法](#locosdk-ver271への移行方法)
- [LocoSDK Ver2.7.1へ手動でアップデートを行う方法](#locosdk-ver271へ手動でアップデートを行う方法)
- [LocoSDK Ver2.8.0への移行方法](#locosdk-ver280への移行方法)
- [LocoSDK Ver2.8.0へ手動でアップデートを行う方法](#locosdk-ver280へ手動でアップデートを行う方法)
- [LocoSDK Ver2.8.1への移行方法](#locosdk-ver281への移行方法)
- [LocoSDK Ver2.8.1へ手動でアップデートを行う方法](#locosdk-ver281へ手動でアップデートを行う方法)

## LocoSDK Ver1.xからLocoSDK Ver2.0.1への移行方法

1. ご利用になるプロジェクトの.xcodeprojファイルと同階層へ配布している  
PodfileとBeacrewLocoディレクトリをコピーします

2. Podfileをエディタ等で開き、targetで指定されているターゲット名を  
プロジェクトで使用するターゲット名へ変更します  
（初期状態では'TargetProject'となっています）

3. ターミナルを開き.xcodeprojとPodfile、BeacrewLocoディレクトリが存在する階層へ  
移動します。

4. 下記コマンドを実行し、CocoaPodsによるアップデートを行います。  

    `$ pod update`

## LocoSDK Ver2.0.0からLocoSDK Ver2.0.1への移行方法

1. ご利用になるプロジェクトの.xcodeprojファイルと同階層へ配布している  
PodfileとBeacrewLocoディレクトリをコピーします

2. Podfileをエディタ等で開き、targetで指定されているターゲット名を  
プロジェクトで使用するターゲット名へ変更します  
（初期状態では'TargetProject'となっています）

3. ターミナルを開き.xcodeprojとPodfile、BeacrewLocoディレクトリが存在する階層へ  
移動します。

4. 下記コマンドを実行し、CocoaPodsによるアップデートを行います。  

    `$ pod update`

## LocoSDK Ver2.1.0への移行方法

Ver2.1.0より、CocoaPodsの公開リポジトリからBeacrewLocoを利用できる様になりました
frameworkファイルの手動コピーは不要となります。

1. ご利用になるプロジェクトの.xcodeprojファイルと同階層へ配布している  
Podfileをコピーします

2. Podfileをエディタ等で開き、targetで指定されているターゲット名を  
プロジェクトで使用するターゲット名へ変更します  
（初期状態では'TargetProject'となっています）

3. ターミナルを開き.xcodeprojとPodfileが存在する階層へ移動します。

4. 下記コマンドを実行し、CocoaPodsによるアップデートを行います。  

    `$ pod update`

## LocoSDK Ver2.2.0への移行方法

Ver2.1.0より、CocoaPodsの公開リポジトリからBeacrewLocoを利用できる様になりました
frameworkファイルの手動コピーは不要となります。

1. ご利用になるプロジェクトの.xcodeprojファイルと同階層へ配布している  
Podfileをコピーします

2. Podfileをエディタ等で開き、targetで指定されているターゲット名を  
プロジェクトで使用するターゲット名へ変更します  
（初期状態では'TargetProject'となっています）

3. ターミナルを開き.xcodeprojとPodfileが存在する階層へ移動します。

4. 下記コマンドを実行し、CocoaPodsによるアップデートを行います。  

    `$ pod update`

5. Ver2.2.0ではBCLInitStateがBCLStateへと変更された為、既存コード内で  
使用している箇所が有りましたら修正して下さい。また同時に  
`- (void)didChangeInitStatus:(BCLInitState)status`  
デリゲートメソッドが、  
`- (void)didChangeStatus:(BCLState)status`  
へと変更となっています。こちらも合わせて修正して下さい。

6. Ver2.2.0ではアクションの発生源がデリゲートメソッド内で直ぐに判定できる様  
`- (void)didActionCalled:(BCLAction *)action`  
デリゲートメソッドへ発生源の情報が引数として追加され、  
`- (void)didActionCalled:(BCLAction *)action type:(NSString *)type source:(id)source`  
へと変更されています。ソースコード中の該当箇所を修正して下さい。

## LocoSDK Ver2.3.0への移行方法

Ver2.1.0より、CocoaPodsの公開リポジトリからBeacrewLocoを利用できる様になりました
frameworkファイルの手動コピーは不要となります。

1. ご利用になるプロジェクトの.xcodeprojファイルと同階層へ配布している  
Podfileをコピーします

2. Podfileをエディタ等で開き、targetで指定されているターゲット名を  
プロジェクトで使用するターゲット名へ変更します  
（初期状態では'TargetProject'となっています）

3. ターミナルを開き.xcodeprojとPodfileが存在する階層へ移動します。

4. 下記コマンドを実行し、CocoaPodsによるアップデートを行います。  

    `$ pod update`

## LocoSDK Ver2.4.0への移行方法

Ver2.1.0より、CocoaPodsの公開リポジトリからBeacrewLocoを利用できる様になりました
frameworkファイルの手動コピーは不要となります。

1. ご利用になるプロジェクトの.xcodeprojファイルと同階層へ配布している  
Podfileをコピーします

2. Podfileをエディタ等で開き、targetで指定されているターゲット名を  
プロジェクトで使用するターゲット名へ変更します  
（初期状態では'TargetProject'となっています）

3. ターミナルを開き.xcodeprojとPodfileが存在する階層へ移動します。

4. 下記コマンドを実行し、CocoaPodsによるアップデートを行います。  

    `$ pod update`

## LocoSDK Ver2.5.1への移行方法

Ver2.1.0より、CocoaPodsの公開リポジトリからBeacrewLocoを利用できる様になりました
frameworkファイルの手動コピーは不要となります。

1. ご利用になるプロジェクトの.xcodeprojファイルと同階層へ配布している  
Podfileをコピーします

2. Podfileをエディタ等で開き、targetで指定されているターゲット名を  
プロジェクトで使用するターゲット名へ変更します  
（初期状態では'TargetProject'となっています）

3. ターミナルを開き.xcodeprojとPodfileが存在する階層へ移動します。

4. 下記コマンドを実行し、CocoaPodsによるアップデートを行います。  

    `$ pod update`

## LocoSDK Ver2.6.0への移行方法

Ver2.1.0より、CocoaPodsの公開リポジトリからBeacrewLocoを利用できる様になりました
frameworkファイルの手動コピーは不要となります。

1. ご利用になるプロジェクトの.xcodeprojファイルと同階層へ配布している  
Podfileをコピーします

2. Podfileをエディタ等で開き、targetで指定されているターゲット名を  
プロジェクトで使用するターゲット名へ変更します  
（初期状態では'TargetProject'となっています）

3. ターミナルを開き.xcodeprojとPodfileが存在する階層へ移動します。

4. 下記コマンドを実行し、CocoaPodsによるアップデートを行います。  

    `$ pod update`

## LocoSDK Ver2.6.1への移行方法

Ver2.1.0より、CocoaPodsの公開リポジトリからBeacrewLocoを利用できる様になりました
frameworkファイルの手動コピーは不要となります。

1. ご利用になるプロジェクトの.xcodeprojファイルと同階層へ配布している  
Podfileをコピーします

2. Podfileをエディタ等で開き、targetで指定されているターゲット名を  
プロジェクトで使用するターゲット名へ変更します  
（初期状態では'TargetProject'となっています）

3. ターミナルを開き.xcodeprojとPodfileが存在する階層へ移動します。

4. 下記コマンドを実行し、CocoaPodsによるアップデートを行います。  

    `$ pod update`

## LocoSDK Ver2.6.1.1への移行方法

1. ご利用になるプロジェクトの.xcodeprojファイルと同階層へ配布している  
Podfileをコピーします

2. Podfileをエディタ等で開き、targetで指定されているターゲット名を  
プロジェクトで使用するターゲット名へ変更します  
（初期状態では'TargetProject'となっています）

3. ターミナルを開き.xcodeprojとPodfileが存在する階層へ移動します。

4. 下記コマンドを実行し、CocoaPodsによるアップデートを行います。  

    `$ pod update`

## LocoSDK Ver2.6.1.1へ手動でアップデートを行う方法

1. ご利用になるプロジェクトの.xcodeprojファイルと同階層へ配布している  
PodfileとBeacrewLocoディレクトリをコピーします

2. Podfileをエディタ等で開き、targetで指定されているターゲット名を  
プロジェクトで使用するターゲット名へ変更します  
（初期状態では'TargetProject'となっています）  
また、BeacrewLoco の pod 設定行を以下の様に書き換えます  
  pod 'BeacrewLoco', :path => 'BeacrewLoco'

3. ターミナルを開き.xcodeprojとPodfile、BeacrewLocoディレクトリが存在する階層へ  
移動します。

4. 下記コマンドを実行し、CocoaPodsによるアップデートを行います。  

    `$ pod update`


## LocoSDK Ver2.6.2への移行方法

1. ご利用になるプロジェクトの.xcodeprojファイルと同階層へ配布している  
Podfileをコピーします

2. Podfileをエディタ等で開き、targetで指定されているターゲット名を  
プロジェクトで使用するターゲット名へ変更します  
（初期状態では'TargetProject'となっています）

3. ターミナルを開き.xcodeprojとPodfileが存在する階層へ移動します。

4. 下記コマンドを実行し、CocoaPodsによるアップデートを行います。  

    `$ pod update`

## LocoSDK Ver2.6.2へ手動でアップデートを行う方法

1. ご利用になるプロジェクトの.xcodeprojファイルと同階層へ配布している  
PodfileとBeacrewLocoディレクトリをコピーします

2. Podfileをエディタ等で開き、targetで指定されているターゲット名を  
プロジェクトで使用するターゲット名へ変更します  
（初期状態では'TargetProject'となっています）  
また、BeacrewLoco の pod 設定行を以下の様に書き換えます  
  pod 'BeacrewLoco', :path => 'BeacrewLoco'

3. ターミナルを開き.xcodeprojとPodfile、BeacrewLocoディレクトリが存在する階層へ  
移動します。

4. 下記コマンドを実行し、CocoaPodsによるアップデートを行います。  

    `$ pod update`

## LocoSDK Ver2.7.0への移行方法

1. ご利用になるプロジェクトの.xcodeprojファイルと同階層へ配布している  
Podfileをコピーします

2. Podfileをエディタ等で開き、targetで指定されているターゲット名を  
プロジェクトで使用するターゲット名へ変更します  
（初期状態では'TargetProject'となっています）

3. ターミナルを開き.xcodeprojとPodfileが存在する階層へ移動します。

4. 下記コマンドを実行し、CocoaPodsによるアップデートを行います。  

    `$ pod update`

   ※該当バージョンが見つからない場合は下記コマンドを実行し、リポジトリを更新して下さい。  
    `$ pod repo update`

## LocoSDK Ver2.7.0へ手動でアップデートを行う方法

1. ご利用になるプロジェクトの.xcodeprojファイルと同階層へ配布している  
PodfileとBeacrewLocoディレクトリをコピーします

2. Podfileをエディタ等で開き、targetで指定されているターゲット名を  
プロジェクトで使用するターゲット名へ変更します  
（初期状態では'TargetProject'となっています）  
また、BeacrewLoco の pod 設定行を以下の様に書き換えます  
  pod 'BeacrewLoco', :path => 'BeacrewLoco'

3. ターミナルを開き.xcodeprojとPodfile、BeacrewLocoディレクトリが存在する階層へ  
移動します。

4. 下記コマンドを実行し、CocoaPodsによるアップデートを行います。  

    `$ pod update`

## LocoSDK Ver2.7.1への移行方法

1. ご利用になるプロジェクトの.xcodeprojファイルと同階層へ配布している  
Podfileをコピーします

2. Podfileをエディタ等で開き、targetで指定されているターゲット名を  
プロジェクトで使用するターゲット名へ変更します  
（初期状態では'TargetProject'となっています）

3. ターミナルを開き.xcodeprojとPodfileが存在する階層へ移動します。

4. 下記コマンドを実行し、CocoaPodsによるアップデートを行います。  

    `$ pod update`

   ※該当バージョンが見つからない場合は下記コマンドを実行し、リポジトリを更新して下さい。  
    `$ pod repo update`

   ※LocoSDK Ver2.7.1では使用するRealmのバージョンをプライバシーマニフェストに対応する為  
     Podfileでの指定をv10.46.0以降を使用するように変更しています。  
     お客様のプロジェクトでRealmを使用している場合はご注意下さい。  

## LocoSDK Ver2.7.1へ手動でアップデートを行う方法

1. ご利用になるプロジェクトの.xcodeprojファイルと同階層へ配布している  
PodfileとBeacrewLocoディレクトリをコピーします

2. Podfileをエディタ等で開き、targetで指定されているターゲット名を  
プロジェクトで使用するターゲット名へ変更します  
（初期状態では'TargetProject'となっています）  
また、BeacrewLoco の pod 設定行を以下の様に書き換えます  
  pod 'BeacrewLoco', :path => 'BeacrewLoco'

3. ターミナルを開き.xcodeprojとPodfile、BeacrewLocoディレクトリが存在する階層へ  
移動します。

4. 下記コマンドを実行し、CocoaPodsによるアップデートを行います。  

    `$ pod update`

   ※LocoSDK Ver2.7.1では使用するRealmのバージョンをプライバシーマニフェストに対応する為  
     Podfileでの指定をv10.46.0以降を使用するように変更しています。  
     お客様のプロジェクトでRealmを使用している場合はご注意下さい。  

## LocoSDK Ver2.8.0への移行方法

1. ご利用になるプロジェクトの.xcodeprojファイルと同階層へ配布している  
Podfileをコピーします

2. Podfileをエディタ等で開き、targetで指定されているターゲット名を  
プロジェクトで使用するターゲット名へ変更します  
（初期状態では'TargetProject'となっています）

3. ターミナルを開き.xcodeprojとPodfileが存在する階層へ移動します。

4. 下記コマンドを実行し、CocoaPodsによるアップデートを行います。  

    `$ pod update`

   ※該当バージョンが見つからない場合は下記コマンドを実行し、リポジトリを更新して下さい。  
    `$ pod repo update`
  
   ※LocoSDK Ver2.8.0をご使用になる場合、シミュレーター用バイナリはx86_64でのご利用になります  
     Apple Silicon搭載Macでご使用になる場合、シミュレーターはRosetta 2経由となります  

   ※LocoSDK Ver2.8.0では使用するRealmのバージョンをプライバシーマニフェストに対応する為  
     Podfileでの指定をv10.46.0以降を使用するように変更しています。  
     お客様のプロジェクトでRealmを使用している場合はご注意下さい。  

## LocoSDK Ver2.8.0へ手動でアップデートを行う方法

1. ご利用になるプロジェクトの.xcodeprojファイルと同階層へ配布している  
PodfileとBeacrewLocoディレクトリをコピーします

2. Podfileをエディタ等で開き、targetで指定されているターゲット名を  
プロジェクトで使用するターゲット名へ変更します  
（初期状態では'TargetProject'となっています）  
また、BeacrewLoco の pod 設定行を以下の様に書き換えます  
  pod 'BeacrewLoco', :path => 'BeacrewLoco'

3. ターミナルを開き.xcodeprojとPodfile、BeacrewLocoディレクトリが存在する階層へ  
移動します。

4. 下記コマンドを実行し、CocoaPodsによるアップデートを行います。  

    `$ pod update`
  
   ※LocoSDK Ver2.8.0をご使用になる場合、シミュレーター用バイナリはx86_64でのご利用になります  
     Apple Silicon搭載Macでご使用になる場合、シミュレーターはRosetta 2経由となります  

   ※LocoSDK Ver2.8.0では使用するRealmのバージョンをプライバシーマニフェストに対応する為  
     Podfileでの指定をv10.46.0以降を使用するように変更しています。  
     お客様のプロジェクトでRealmを使用している場合はご注意下さい。  

## LocoSDK Ver2.8.1への移行方法

1. ご利用になるプロジェクトの.xcodeprojファイルと同階層へ配布している  
Podfileをコピーします

2. Podfileをエディタ等で開き、targetで指定されているターゲット名を  
プロジェクトで使用するターゲット名へ変更します  
（初期状態では'TargetProject'となっています）

3. ターミナルを開き.xcodeprojとPodfileが存在する階層へ移動します。

4. 下記コマンドを実行し、CocoaPodsによるアップデートを行います。  

    `$ pod update`

   ※該当バージョンが見つからない場合は下記コマンドを実行し、リポジトリを更新して下さい。  
    `$ pod repo update`
  
   ※LocoSDK Ver2.8.1では使用するRealmのバージョンをプライバシーマニフェストに対応する為  
     Podfileでの指定をv10.46.0以降を使用するように変更しています。  
     お客様のプロジェクトでRealmを使用している場合はご注意下さい。  

## LocoSDK Ver2.8.1へ手動でアップデートを行う方法

1. ご利用になるプロジェクトの.xcodeprojファイルと同階層へ配布している  
PodfileとBeacrewLocoディレクトリをコピーします

2. Podfileをエディタ等で開き、targetで指定されているターゲット名を  
プロジェクトで使用するターゲット名へ変更します  
（初期状態では'TargetProject'となっています）  
また、BeacrewLoco の pod 設定行を以下の様に書き換えます  
  pod 'BeacrewLoco', :path => 'BeacrewLoco'

3. ターミナルを開き.xcodeprojとPodfile、BeacrewLocoディレクトリが存在する階層へ  
移動します。

4. 下記コマンドを実行し、CocoaPodsによるアップデートを行います。  

    `$ pod update`
  
   ※LocoSDK Ver2.8.1では使用するRealmのバージョンをプライバシーマニフェストに対応する為  
     Podfileでの指定をv10.46.0以降を使用するように変更しています。  
     お客様のプロジェクトでRealmを使用している場合はご注意下さい。  
