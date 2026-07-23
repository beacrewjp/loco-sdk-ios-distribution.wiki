## 目次

- [LocoSDK Ver2.9.0への移行方法](#locosdk-ver290への移行方法)
- [LocoSDK Ver2.8.2への移行方法](#locosdk-ver282への移行方法)
- [LocoSDK Ver2.8.1への移行方法](#locosdk-ver281への移行方法)
- [LocoSDK Ver2.8.1へ手動でアップデートを行う方法](#locosdk-ver281へ手動でアップデートを行う方法)
- [LocoSDK Ver2.8.0への移行方法](#locosdk-ver280への移行方法)
- [LocoSDK Ver2.8.0へ手動でアップデートを行う方法](#locosdk-ver280へ手動でアップデートを行う方法)
- [LocoSDK Ver2.7.1への移行方法](#locosdk-ver271への移行方法)
- [LocoSDK Ver2.7.1へ手動でアップデートを行う方法](#locosdk-ver271へ手動でアップデートを行う方法)
- [LocoSDK Ver2.7.0への移行方法](#locosdk-ver270への移行方法)
- [LocoSDK Ver2.7.0へ手動でアップデートを行う方法](#locosdk-ver270へ手動でアップデートを行う方法)
- [LocoSDK Ver2.6.2への移行方法](#locosdk-ver262への移行方法)
- [LocoSDK Ver2.6.2へ手動でアップデートを行う方法](#locosdk-ver262へ手動でアップデートを行う方法)

## LocoSDK Ver2.9.0への移行方法

LocoSDK v2.9.0 は cocoapods と　Swift Package Manager のどちらを利用してもプロジェクトへのインポートが可能になっています。  

### cocoapodsを利用する場合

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
  
   ※LocoSDK Ver2.9.0ではXcodeバージョン26.4以降でのRealmのビルドエラーに対応する為  
     依存するRealmのバージョンをv20.0.4 以降に設定しております  
     ご利用になられる環境でv20.0.4 以前のバージョンのRealmを使用している場合はご注意下さい

### Swift Package Managerを利用する場合

cocoapodsを利用してv2.9.0以前のSDKをインポートしている場合は下記手順でプロジェクトより取り除いて下さい。  
利用していない場合は、1、2、の手順は必要ありませんので、3より手順を進めて下さい

1. ターミナルを開き、古いSDKをご利用中の.xcworkspaceファイルと同階層へ移動します。  

2. 下記コマンドを実行し、CocoaPodsによってインポートされたライブラリを取り除きます。  

    `$ pod deintegrate`

　　※.xcworkspace、Podfile、Podfile.lockは以後、不要となるので削除しても問題ありません  

3. ご利用になるプロジェクトの.xcodeprojファイルをXcodeで開きます  

4. 上部メニューの [File] ＞ [Add Package Dependencies...] を選択します。  
 
5. 画面右上の検索フィールドに、下記のLocoSDK iOSの公開リポジトリのURLを貼り付けます。  

    `https://github.com/beacrewjp/loco-sdk-ios-distribution`

6. 検索結果にloco-sdk-ios-distributionが表示されたら、それを選択します。
    
7. Dependency Rule は、「Up to Next Major Version」、「2.9.0」を指定していただく事を推奨いたします。  

8. 右下の [Add Package] をクリックします。

9. ライブラリ内のどのパッケージ（ダイナミックリンク版かスタティックリンク版）をどのターゲット（アプリ本体など）に追加するかを確認する画面が出るので、選択して下さい。  

10. 再度 [Add Package] をクリックすると、プロジェクトの「Package Dependencies」セクションにBeacrewLocoライブラリと依存ライブラリであるRealmとRealmDatabaseが追加されます。  

    ※Locoフレームワークでは内部データベースとしてRealmを使用しております。既にプロジェクト内でRealmを使用している場合は  
    通常はSPMが自動的に適合するバージョンを選択してインストールを行いますが、問題が発生した場合はお問い合わせ下さい。  

    ※Locoフレームワーク v2.9.0 では Xcode26.4 以降の環境でのビルドに対応する為、v20.0.4以降のRealmを使用する事を推奨しています。
    v20.0.4より古いバージョンのRealmを Xcode26.3 以前の環境でビルドして利用したい場合はお問い合わせ下さい。

    ※Realmの仕様により既存のスキーマ定義にLoco側で定義されているオブジェクトが入ってしまい、マイグレーション時に不具合を起こす場合が有ります。  
    これを防ぐ為にはプログラム側で使用オブジェクトの制限を行う必要が有ります。  
    詳細はドキュメント"プロジェクトで既にRealmを使用している場合の注意"を参照して下さい。  

    ※パッケージの導入に失敗する場合、プロジェクト設定の Package Dependencies より一度 BeacrewLoco を削除して頂き、手順4からやり直していただく事で解決する事が有ります  

## LocoSDK Ver2.8.2への移行方法

LocoSDK v2.8.2 は Swift Package Manager を利用してプロジェクトへインポートします。  
cocoapodsを利用してv2.8.1以前のSDKをインポートしている場合は下記手順でプロジェクトより取り除いて下さい。  

1. ターミナルを開き、古いSDKをご利用中の.xcworkspaceファイルと同階層へ移動します。  

2. 下記コマンドを実行し、CocoaPodsによってインポートされたライブラリを取り除きます。  

    `$ pod deintegrate`

　　※.xcworkspace、Podfile、Podfile.lockは以後、不要となるので削除しても問題ありません  

3. ご利用になるプロジェクトの.xcodeprojファイルをXcodeで開きます  

4. 上部メニューの [File] ＞ [Add Package Dependencies...] を選択します。  
 
5. 画面右上の検索フィールドに、下記のLocoSDK iOSの公開リポジトリのURLを貼り付けます。  

    `https://github.com/beacrewjp/loco-sdk-ios-distribution`

6. 検索結果にloco-sdk-ios-distributionが表示されたら、それを選択します。
    
7. Dependency Rule は、「Up to Next Major Version」、「2.8.2」を指定していただく事を推奨いたします。  

8. 右下の [Add Package] をクリックします。

9. ライブラリ内のどのパッケージをどのターゲット（アプリ本体など）に追加するかを確認する画面が出るので、選択して下さい。  

10. 再度 [Add Package] をクリックすると、プロジェクトの「Package Dependencies」セクションにBeacrewLocoライブラリと依存ライブラリであるRealmとRealmDatabaseが追加されます。  

    ※Locoフレームワークでは内部データベースとしてRealmを使用しております。既にプロジェクト内でRealmを使用している場合は  
    通常はSPMが自動的に適合するバージョンを選択してインストールを行いますが、問題が発生した場合はお問い合わせ下さい。  

    ※Realmの仕様により既存のスキーマ定義にLoco側で定義されているオブジェクトが入ってしまい、マイグレーション時に不具合を起こす場合が有ります。  
    これを防ぐ為にはプログラム側で使用オブジェクトの制限を行う必要が有ります。  
    詳細はドキュメント"プロジェクトで既にRealmを使用している場合の注意"を参照して下さい。  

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
