<div>
<img width="172" height="61" src="https://www.amoad.com/images/logo.png">
</div>

# AMoAd MoPub Mediation for iOS

## 事前準備

### STEP1: AMoAd SDKの導入
- <a href="https://github.com/amoad/amoad-ios-sdk/wiki/SDK-%E5%B0%8E%E5%85%A5%E3%82%AC%E3%82%A4%E3%83%89">AMoAd SDK導入ガイド</a>

### STEP2: mopub-ios-sdkの導入
- <a href="https://github.com/mopub/mopub-ios-sdk">mopub-ios-sdk導入 参考</a>
- Bridging Header の設定 (Swift) （ mopub-ios-sdk導入後、 AMoAd SDK用に用意した Bridging Header に
@import MoPub; を追加してください。　）

### STEP3: MoPubAdapterの導入
- Project Navigator を開き、 Modules フォルダ以下のファイルをすべてドラッグ＆ドロップします。

### STEP4: MoPub管理画面での各種設定
- [MoPub管理画面ガイド]( MoPub-管理画面ガイド )

## ディスプレイ広告
- インライン広告 [ [概要](Inline), [実装ガイド](CodingGuide) ]
- インタースティシャル広告 [ [概要](Interstitial), [実装ガイド](InterstitialCodingGuide) ]

## AfiO 広告
- インフィード AfiO 広告 [ [実装ガイド](InFeed-AfiO-Coding-Guide) ]
- インタースティシャル AfiO 広告 [ [実装ガイド](インタースティシャル-AfiO-実装ガイド) ]

