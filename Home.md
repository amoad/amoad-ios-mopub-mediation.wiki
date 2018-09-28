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

- [AMoAd SDK導入ガイド](https://github.com/amoad/amoad-ios-sdk/wiki/SDK-%E5%B0%8E%E5%85%A5%E3%82%AC%E3%82%A4%E3%83%89) を参考に amoad-ios-sdk を導入してください。

### STEP2: MoPub iOS SDKの導入

- [MoPub iOS SDK > Getting Started](https://developers.mopub.com/docs/ios/getting-started/) を参考に MoPub iOS SDK を導入してください。

#### Bridging Header の設定 (Swift)

- MoPub iOS SDK 導入後 Bridging Headerに下記コードを追加しimportしてください。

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

- Project Navigator を開き、 amoad-ios-mopub-mediation > Modules フォルダ以下のファイルをすべてドラッグ＆ドロップしてください。

### STEP4: MoPub管理画面での各種設定

- 詳しくは [MoPub管理画面ガイド]( MoPub-管理画面ガイド ) を参考にしてください。

## その他、関連ドキュメント

- [MoPub iOS SDK](https://developers.mopub.com/docs/ios/)

## 実装ガイド

### メディエーションの仕様について

1. ViewControllerにおいて MoPub iOS SDK を利用して広告枠を作成する。  
2. 作成した広告枠をload -> CustomEventClass がcallされる。  
3. CustomEventClassにおいて AMoAd SDK を利用してAMoAd広告枠が作成される。  
上記のような流れになっております。  

- 詳しくは [MoPub iOS SDK](https://developers.mopub.com/docs/ios/) ・
 [AMoAd SDK for iOS Wiki](https://github.com/amoad/amoad-ios-sdk/wiki) を参考にしてください。

- また amoad-ios-mopub-mediation > AMoAdMoPubDemoを参考に実装してください。

- Modulesの各CustomEventClassファイルは、ご要望に応じて編集可能となっております。  
広告枠に対するプロパティの割り当てなど、必要に応じて編集し使用してください。

### CustomEventClass一覧

| 広告種類        | CustomEventClass名 |
| ------------- |:-------------:|
| インライン広告      | AMoAdMoPubAdapterBanner |
| インターステイシャル広告 | AMoAdMoPubAdapterInterstitial |
| インフィード AfiO広告 | AMoAdMoPubAdapterInfeedAfio |
| インタースティシャル AfiO広告 | AMoAdMoPubAdapterInterstitialAfio |

### 初期設定

- 初期設定については [MoPub iOS SDK > MoPub SDK Initialization](https://developers.mopub.com/docs/ios/initialization/) を参考に実装してください。  

AppDelegate > didFinishLaunchingWithOptions において、下記のコードを参考に初期化処理を記述してください。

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

### バナー広告に関して

- [MoPub iOS SDK > Banner Ads](https://developers.mopub.com/docs/ios/banner/) を参考に実装してください。

- AMoAd 管理画面の枠の設定で、「自動更新間隔(秒)」を 0 に設定してください。  
MoPub管理画面 > Apps > Ad unitsを選択 > Edit ad unit > Refresh intervalで設定した値でのローテーション間隔となります。  

### インターステイシャル広告に関して

- [MoPub iOS SDK > Interstitial Ads](https://developers.mopub.com/docs/ios/interstitial/) を参考に実装してください。

### インフィードAfio広告に関して

- [MoPub iOS SDK > Banner Ads](https://developers.mopub.com/docs/ios/banner/) を参考に実装してください。

- MPAdView、MPBannerCustomEventを利用した、バナー広告としての配信となります。
- MoPub管理画面 > Apps > Ad unitsを選択 > Edit ad unit > Refresh intervalで設定した値でのローテーション間隔となります。
- 使用する xibファイル名を MoPub管理画面 > Networks > Networkを選択 > Manage Network > App & ad unit setupにおいて Custom Event Class Data欄に jsonフォーマットで登録し、CustomEventClassに渡す仕様となります。

```
[例、json （fileの拡張子の指定は必要ありません）]
{
  "sid": "AMoAd広告枠sid",
  "file": "AfioView"
}
```

### インターステイシャルAfio広告に関して

- [MoPub iOS SDK > Interstitial Ads](https://developers.mopub.com/docs/ios/interstitial/) を参考に実装してください。

#### 実装に関しては amoad-ios-mopub-mediation > AMoAdMoPubDemoを参考に実装してください。