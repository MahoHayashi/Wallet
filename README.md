# MyProfilePass

自分のプロフィールを **Apple Wallet のパス（.pkpass）** にして、iPhone のウォレットに入れたり、AirDrop で友だちに渡したりできるようにするプロジェクトです。

名前・学校・誕生日・好きなもの・QR コード（SNS の URL など）を載せた「名刺代わりのプロフィールカード」を作ります。

## しくみ

```
Pass Designer          PassGenerator (Mac)              Wallet (iOS アプリ)
テンプレートを作る  →  プロフィールを差し込んで署名  →  ウォレットに追加 / AirDrop で共有
                        MyProfile.pkpass を出力
```

1. **Pass Designer** でカードの見た目（Poster Generic スタイル、背景、QR コード、フィールドの KEY）を作り、テンプレートとして保存します。
2. **PassGenerator**（Swift のコマンドラインツール）が、テンプレートに `Profile.swift` の内容を差し込み、Pass Type ID の証明書で署名して `Wallet/MyProfile.pkpass` を書き出します。
3. **Wallet**（SwiftUI の iOS アプリ）が、同梱された `MyProfile.pkpass` を読み込んで表示し、
   - 「Apple Wallet に追加」ボタンでウォレットに追加
   - 「AirDropで渡す」ボタンで友だちに共有

   できるようにします。

## フォルダ構成

| 場所 | 内容 |
|---|---|
| `PassGenerator/` | `.pkpass` を作る Mac 用ツール（Swift Package、[pass-builder](https://github.com/apple/pass-builder) を使用） |
| `PassGenerator/Template/MyProfile.pkpasstemplate` | Pass Designer で作ったテンプレート |
| `PassGenerator/Sources/PassGenerator/Profile.swift` | カードに載せるプロフィールの内容 |
| `PassGenerator/Certificates/` | 署名用の証明書を置く場所（Git には含めない） |
| `Wallet/` | iOS アプリ本体（`ContentView.swift` にウォレット追加・共有の画面） |

## 使い方

1. `PassGenerator/README.md` の手順で、Pass Type ID・証明書・テンプレートを用意する
2. `Profile.swift` の `Profile.mine` を自分のプロフィールに書き換える
3. `PassGenerator` フォルダで実行して `.pkpass` を作る

   ```bash
   cd PassGenerator
   read -s "PASS_CERTIFICATE_PASSWORD?p12のパスワード: " && export PASS_CERTIFICATE_PASSWORD && swift run
   ```

4. Xcode で `Wallet.xcodeproj` を開き、iPhone にビルドして実行する

## 注意

- 証明書（`.p12` / `.cer`）と、個人情報が入った署名済みの `.pkpass` は `.gitignore` で除外しています。コミットしないでください。
- Poster Generic スタイルのパスは iOS 27 以降で表示されます。
