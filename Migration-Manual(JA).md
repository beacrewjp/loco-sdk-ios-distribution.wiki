## 目次

- [LocoSDK Ver1.xからLocoSDK Ver2.0.1への移行方法](#locosdk-ver1xからlocosdk-ver201への移行方法)
- [LocoSDK Ver2.0.0からLocoSDK Ver2.0.1への移行方法](#locosdk-ver200からlocosdk-ver201への移行方法)
- [LocoSDK Ver2.1.0への移行方法](#locosdk-ver210への移行方法)

## LocoSDK Ver1.xからLocoSDK Ver2.0.1への移行方法

1. ご利用になるプロジェクトの.xcodeprojファイルと同階層へ配布している  
PodfileとBeacrewLocoディレクトリをコピーします

2. ターミナルを開き.xcodeprojとPodfile、BeacrewLocoディレクトリが存在する階層へ  
移動します。

3. 下記コマンドを実行し、CocoaPodsによるアップデートを行います。  

    `$ pod update`

## LocoSDK Ver2.0.0からLocoSDK Ver2.0.1への移行方法

1. ご利用になるプロジェクトの.xcodeprojファイルと同階層へ配布している  
PodfileとBeacrewLocoディレクトリをコピーします

2. ターミナルを開き.xcodeprojとPodfile、BeacrewLocoディレクトリが存在する階層へ  
移動します。

3. 下記コマンドを実行し、CocoaPodsによるアップデートを行います。  

    `$ pod update`

## LocoSDK Ver2.1.0への移行方法

Ver2.1.0より、CocoaPodsの公開リポジトリからBeacrewLocoを利用できる様になりました
frameworkファイルの手動コピーは不要となります。

1. ご利用になるプロジェクトの.xcodeprojファイルと同階層へ配布している  
Podfileをコピーします

2. ターミナルを開き.xcodeprojとPodfileが存在する階層へ移動します。

3. 下記コマンドを実行し、CocoaPodsによるアップデートを行います。  

    `$ pod update`
