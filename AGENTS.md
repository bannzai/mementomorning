# Memento Morning

毎朝「今日死ぬとしたら何をやりたいか」に答えてアラームを止める目覚ましアプリ。

## 概要
@documents/PROJECT.md

## Xcode プロジェクト構成の変更

- `MementoMorning.xcodeproj` をプロジェクト構成の唯一の正とする。XcodeGen と `project.yml` は使わず、`xcodegen generate` を実行しない（理由: [ADR 0002](documents/adr/0002-manage-xcode-project-directly.md)）
- ターゲット、ファイル、Build Settings、Build Phases、Scheme、Swift Package の変更は Xcode の GUI で行う。自動化が必要な場合は、プロジェクト構成を `MementoMorning.xcodeproj/project.pbxproj`、Scheme を `MementoMorning.xcodeproj/xcshareddata/xcschemes/*.xcscheme` で直接編集する
- 変更後は `git diff -- MementoMorning.xcodeproj` で意図した差分だけであることを確認し、下記のビルドとテストを実行する

## 検証方法

ビルド・テスト・Simulator をどのマシンで動かすかは、このリポジトリでは決めず、ユーザー設定 (`~/.claude/CLAUDE.md` と、verify skill `~/.claude/skills/verify/SKILL.md` の「実行場所の判定」、ios-simulator skill `~/.claude/skills/ios-simulator/SKILL.md` の Phase 1) に従う。下は、このリポジトリに固有の入口だけを書く。

- ユニットテスト・シミュレータビルド: xcodebuild (ログは ./tmp/build.log に保存し、全文を warning / error で検査する)
- 動作確認 (UI・挙動): `/ios-simulator` skill を起点にする
  - simtunnel (GitHub Actions の macOS runner 上のリモート iOS Simulator) を使う時: caller workflow は `.github/workflows/simulator-session.yml`
  - Maestro E2E・XCUITest と、`xcrun simctl` が検証の本体である手順は simtunnel では実行できない。ios-simulator skill の `scripts/decide-route.sh` にはそれぞれ `--reason maestro`・`--reason xcuitest`・`--reason simctl` で申告する。経路は decide-route.sh の出力 (ROUTE・NEXT) に従い、ROUTE=local の時は NEXT に従って `/sim-manager` (`sim-boot`) で simulator を用意する
- アラーム発火の確認は「1〜2分後のアラーム」で行う。発火判定は画面表示で行う (シミュレータは sound `.default` だと鳴らない癖がある)
- 課金 (商品の価格・購入・復元) の確認: Debug ビルドは既定で RevenueCat Test Store の API key を使う (Config.xcconfig) ため、ペイウォールの価格表示・購入・復元は simulator でそのまま検証できる (simtunnel を含む。購入は SDK がモーダルでシミュレートし、StoreKit を通らない)
  - CLI から検査する (経路の判定では decide-route.sh に `--reason storekit` を申告する): `xcodebuild -project MementoMorning.xcodeproj -scheme MementoMorning -only-testing:MementoMorningTests/StoreKitConfigurationTests -destination 'platform=iOS Simulator,id=<UDID>' test` (SKTestSession が `MementoMorning.storekit` を読み、3 商品の価格・年額のみの 7 日間無料トライアル・購入による entitlement 付与まで検査する)。destination の runtime は iOS 26.2 以下にする (iOS 26.5 の simulator は StoreKit Testing が機能せず、テストが skip される)
  - 実ストア相当 (StoreKit) の挙動を確認する: `Config.local.xcconfig` に App Store 用の実キー (appl_) を置き、Xcode で MementoMorning スキームを Run する (scheme の StoreKit Configuration は Xcode の Run と `xcodebuild test` しか反映せず、`xcrun simctl launch` には渡す手段が無い)

<!-- ai-review-config begin -->
<!--
このブロックは自動生成です。直接編集せず、テンプレートを更新してから再生成してください。
内容は AI コードレビュー時の挙動指示であり、コードベース自体への規約ではありません。
-->

## レビュー時の応答スタイル

- 応答は日本語で行う

## レビュー範囲外

以下は自動レビューで指摘しない (別の検出経路があるため):

- コンパイルエラー・型エラー (ローカル/CI のビルドで検出される)
- Lint/フォーマット違反 (リンター・フォーマッターで検出される)
<!-- ai-review-config end -->
