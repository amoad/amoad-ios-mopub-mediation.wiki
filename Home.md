<div>
<img width="172" height="61" src="https://www.amoad.com/images/logo.png">
</div>

# AMoAd MoPub Mediation for iOS

## 対応バージョン
iOS 8.0 以降、 Xcode 9 以降

## 対応広告一覧
| 広告種類        | 対応可否 |
| ------------- |:-------------:|
| インライン広告      | ○ |
| インターステイシャル広告 | ○ |
| ネイティブ HTML広告     | |
| インフィード広告 | |
| プリロール広告 | |
| インフィード AfiO広告 | ○ |
| インタースティシャル AfiO広告 | ○ |
| WebView広告 | |

## 事前準備

### STEP1: AMoAd SDKの導入
- <a href="https://github.com/amoad/amoad-ios-sdk/wiki/SDK-%E5%B0%8E%E5%85%A5%E3%82%AC%E3%82%A4%E3%83%89">AMoAd SDK導入ガイド</a>

### STEP2: mopub-ios-sdkの導入
- <a href="https://github.com/mopub/mopub-ios-sdk">mopub-ios-sdk導入 参考</a>
- Bridging Header の設定 (Swift) （ mopub-ios-sdk導入後、 AMoAd SDK用に用意した Bridging Header に
@import MoPub; を追加してください。　）

### STEP3: AMoAdMoPubAdapterの導入
- Project Navigator を開き、 Modules フォルダ以下のファイルをすべてドラッグ＆ドロップします。

### STEP4: MoPub管理画面での各種設定
- [MoPub管理画面ガイド]( MoPub-管理画面ガイド )

## 実装ガイド

### Adapterファイル一覧

| 広告種類        | Classファイル名 |
| ------------- |:-------------:|
| インライン広告      | AMoAdMoPubAdapterBanner.swift |
| インターステイシャル広告 | AMoAdMoPubAdapterInterstitial.swift |
| インフィード AfiO広告 | AMoAdMoPubAdapterInfeedAfio.swift |
| インタースティシャル AfiO広告 | AMoAdMoPubAdapterInterstitialAfio.swift |

- 実装については、AMoAdMoPubDemoを参考にしてください。

- 各Adapterファイルは、ご要望に応じて編集可能です。AMoAd広告に対するPropertyの割り当てなど、自由にカスタマイズして使用する事が可能となっております。

- インフィード AfiO広告は、自動更新に対応していないため、MPAdViewのstopAutomaticallyRefreshingContents()を指定してください。

- 詳しくは下記のリンク先の、amoad-ios-sdk概要・実装ガイドをご参考にしてください。

- [AMoAd SDK for iOS Wiki](https://github.com/amoad/amoad-ios-sdk/wiki)

## その他、関連ドキュメント
- [MoPub iOS SDK](https://developers.mopub.com/docs/ios/)