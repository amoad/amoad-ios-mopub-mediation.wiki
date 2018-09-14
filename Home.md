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
| Playable広告 | |

## 事前準備

### STEP1: AMoAd SDKの導入

- 詳しくは下記のリンク先の、amoad-ios-sdk概要・実装ガイドをご参考にしてください。

- [AMoAd SDK導入ガイド](https://github.com/amoad/amoad-ios-sdk/wiki/SDK-%E5%B0%8E%E5%85%A5%E3%82%AC%E3%82%A4%E3%83%89)

### STEP2: mopub-ios-sdkの導入

- 詳しくは下記のリンク先の、mopub-ios-sdk > README.md をご参考にしてください。

- [mopub-ios-sdk導入 参考](https://github.com/mopub/mopub-ios-sdk)

#### Bridging Header の設定 (Swift)
- mopub-ios-sdk導入後、 Bridging Headerに下記コードを追加しimportしてください。
```
@import MoPub;
```

#### Other Linker Flagsの設定
TARGETS → Build Settings → Other Linker Flagsにおいて、
```
$(inherited) -ObjC -framework "MoPub"
```
を追加してください。

### STEP3: AMoAdMoPubAdapterの導入
- Project Navigator を開き、 Modules フォルダ以下のファイルをすべてドラッグ＆ドロップします。

### STEP4: MoPub管理画面での各種設定
- [MoPub管理画面ガイド]( MoPub-管理画面ガイド )

## 実装ガイド

- 実装については、amoad-ios-mopub-mediation内の、AMoAdMoPubDemoを参考にしてください。

- Modulesの各CustomEventClassファイルは、ご要望に応じて編集可能となっております。

- AMoAd広告に対する各Propertyの割り当て、AMoAdSDK　Delegateメソッドからのmopub-ios-SDKのDelegateメソッドへの通知などは、自由にカスタマイズして使用する事が可能となっております。

- 詳しくは下記のリンク先の、amoad-ios-sdk概要・実装ガイドをご参考にしてください。

- [AMoAd SDK for iOS Wiki](https://github.com/amoad/amoad-ios-sdk/wiki)

### Adapterファイル一覧

| 広告種類        | Classファイル名 |
| ------------- |:-------------:|
| インライン広告      | AMoAdMoPubAdapterBanner.swift |
| インターステイシャル広告 | AMoAdMoPubAdapterInterstitial.swift |
| インフィード AfiO広告 | AMoAdMoPubAdapterInfeedAfio.swift |
| インタースティシャル AfiO広告 | AMoAdMoPubAdapterInterstitialAfio.swift |

### 初期設定

AppDelegate > didFinishLaunchingWithOptionsにおいて、下記のコードを参考に初期化処理を記述してください。

```
[swift]
    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
        // Override point for customization after application launch.
        let sdkConfig = MPMoPubConfiguration.init(adUnitIdForAppInitialization: "adUnitIdを指定してください")
        sdkConfig.globalMediationSettings = [];
        sdkConfig.mediatedNetworks = [];
        sdkConfig.advancedBidders = nil;
        MoPub.sharedInstance().initializeSdk(with: sdkConfig) {
            print("SDK initialization complete")
        }
        return true
    }
```

- adUnitIDの指定

adUnitIDには、MoPub管理画面で登録した広告ユニットIDを指定してください。
```
[例、swift]
let adUnitIDs = "管理画面から取得したAd unit IDを指定してください"
interstitial = MPInterstitialAdController(forAdUnitId: adUnitIDs)
```

### バナー広告に関して

#### ローテーションについて
- AMoAd 管理画面の枠の設定で、「自動更新間隔(秒)」を 0 に設定してください。（MoPub管理画面 > Apps > Ad unitsを選択 > Edit ad unit > Refresh intervalで設定した値でのローテーション間隔となります。）

### インフィードAfio広告に関して

- MPAdView、MPBannerCustomEventを利用した、バナー広告としての配信となります。
- MoPub管理画面 > Apps > Ad unitsを選択 > Edit ad unit > Refresh intervalで設定した値でのローテーション間隔となります。（手動update・clearには対応しておりません。）
- 使用するxibのファイル名を、MoPub管理画面 > Networks > Networkを選択 > Manage Network > App & ad unit setupにおいて、Custom Event Class Data欄にjsonのフォーマットで登録し、CustomEventに渡す仕様となります。

```
[例、json]
{
  "sid": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "file": "AfioView"
}
```

## その他、関連ドキュメント
- [MoPub iOS SDK](https://developers.mopub.com/docs/ios/)