# リリースチェックリスト

`DVS_Setup_<version>.exe` をローカル PC で手動ビルドして公開するまでの手順。

ビルドが自動化されていないため、**「公開した exe がどのコミットから作られたか」を保証する責任は、この手順を実行する人にある。** 各ステップの確認を省略しない。

ブランチ運用のルールは [BRANCH_STRATEGY.md](BRANCH_STRATEGY.md) を参照。

> **前提の未整備について**: 現時点の `dvs-src` は、タグを checkout してのクリーンビルドが成立しない（`voice_vox/` がリポジトリに未収録、依存バージョンのピン留めなし）。詳細と対応方針は [BRANCH_STRATEGY.md](BRANCH_STRATEGY.md#前提-タグから再ビルドできない) を参照。整備が済むまでは、ビルド機のローカル環境に依存した手順である点に留意すること。

---

## 1. リリース内容の確定

- [ ] 前回リリース以降の変更を確認し、リリースノートに書く内容を把握する

  ```bash
  git log v1.1.0..main --oneline
  ```

- [ ] バージョン番号を決める（[BRANCH_STRATEGY.md](BRANCH_STRATEGY.md#バージョン番号の付け方) の基準に従う）
  - 互換性が壊れる変更 → MAJOR
  - 機能追加・改善 → MINOR
  - 不具合修正のみ → PATCH

以降、決めたバージョンを `1.2.0` として記載する。

## 2. バージョン番号の更新（`dvs-src`）

> **現状、バージョン番号の定義は `dvs-setup.iss` の1箇所のみ。** 書き換えを忘れると、前バージョンと同じファイル名のインストーラーが出来上がり、Release への添付時に取り違える。**タグを打つ前に**必ず実施すること。

- [ ] `dvs-setup.iss` の `MyAppVersion` を更新する

  ```
  #define MyAppVersion "1.2.0"
  ```

- [ ] 変更をコミットして `main` に反映する

  ```bash
  git add dvs-setup.iss
  git commit -m "バージョンを 1.2.0 に更新"
  git push origin main
  ```

  > `main` は PR 経由が原則だが、バージョン番号の更新はリリース作業の一部として直接 push してよい（[BRANCH_STRATEGY.md](BRANCH_STRATEGY.md#main-ブランチ) の管理者バイパスを参照）。

## 3. ソースの状態確認（`dvs-src`）

- [ ] `main` が最新であること

  ```bash
  git switch main
  git pull origin main
  ```

- [ ] **ワーキングツリーがクリーンであること**（出力が空であること）

  ```bash
  git status --porcelain
  ```

  > 出力がある場合は、コミットするか `git stash` で退避する。未コミットの変更を含んだままビルドすると、公開する exe がタグのソースと一致しなくなる。

## 4. タグを打つ

- [ ] タグを作成して push する

  ```bash
  git tag v1.2.0
  git push origin v1.2.0
  ```

- [ ] **タグを打ったコミット上にいることを確認する**（`v1.2.0` と表示されること）

  ```bash
  git describe --exact-match --tags HEAD
  ```

  > `fatal: no tag exactly matches ...` と出る場合、タグと異なるコミットにいる。ビルドを進めてはいけない。

- [ ] ビルド元のコミット SHA を控える（ステップ 9 で Release 本文に記載する）

  ```bash
  git rev-parse HEAD
  ```

## 5. クリーンビルドの準備

- [ ] 前回のビルド成果物を削除する（古いオブジェクトファイルの混入を防ぐ）

  ```powershell
  Remove-Item -Recurse -Force x64\Release -ErrorAction SilentlyContinue
  Remove-Item -Recurse -Force installer_output -ErrorAction SilentlyContinue
  ```

## 6. ビルド

- [ ] `Release` / `x64` 構成でビルドする

  ```powershell
  # 開発者用コマンドプロンプト（Developer PowerShell for VS）から実行
  msbuild src.sln /p:Configuration=Release /p:Platform=x64 /m
  ```

  > Visual Studio の GUI からビルドする場合は、構成を `Release`、プラットフォームを `x64` にすること。`Debug` や `Win32` でビルドした成果物は、`dvs-setup.iss` が参照する `x64\Release` には出力されない。

- [ ] ビルドがエラーなく完了したこと
- [ ] `x64\Release\dvs.exe` が生成されていること
- [ ] `x64\Release` に OpenCV 等の DLL が揃っていること（`dvs.vcxproj` のポストビルドイベントが vcpkg から xcopy する）
- [ ] `x64\Release\resources\` が生成されていること

## 7. インストーラーの生成

- [ ] Inno Setup でインストーラーをビルドする

  ```powershell
  # ISCC.exe は既定で C:\Program Files (x86)\Inno Setup 6\ISCC.exe
  iscc dvs-setup.iss
  ```

- [ ] `installer_output\DVS_Setup_1.2.0.exe` が生成されていること
- [ ] ファイル名のバージョンが、ステップ 2 で設定した値と一致していること

## 8. 動作検証

- [ ] **クリーンな環境**（アプリ未インストールの Windows 10/11 64bit）でインストーラーを実行できること
- [ ] 管理者権限なしでインストールが完了すること
- [ ] インストール後、スタートメニューから起動できること
- [ ] Windows の「設定 → アプリ」に表示されるバージョンが `1.2.0` であること

  > `dvs.exe` 自体にはバージョン情報が埋め込まれていないため、アプリ画面や exe のプロパティからはバージョンを確認できない。現状はインストーラーが登録するこの値が唯一の確認手段。改善方針は [BRANCH_STRATEGY.md](BRANCH_STRATEGY.md#2-バイナリへのバージョン埋め込み) を参照。

- [ ] 今回のリリースの主要な変更点が実際に動作すること
- [ ] カメラ映像の表示とラップ検出が動作すること（主要機能のリグレッション確認）
- [ ] 既存インストールへの上書きインストールで、設定ファイルが保持されること
- [ ] アンインストールが正常に完了すること

- [ ] SHA256 を算出して控える

  ```powershell
  Get-FileHash installer_output\DVS_Setup_1.2.0.exe -Algorithm SHA256
  ```

## 9. 公開

インストーラーリポジトリ（`drone-view-studio-installer`）で作業する。

- [ ] タグ `v1.2.0` で Release を作成する
- [ ] `DVS_Setup_1.2.0.exe` を添付する
- [ ] Release 本文に以下を記載する
  - 変更点（ステップ 1 で把握した内容）
  - **ビルド元となった `dvs-src` のコミット SHA**（ステップ 4 で控えたもの）
  - インストーラーの SHA256（ステップ 8 で控えたもの）

  Release 本文の例:

  ```markdown
  ## 変更点

  - ラップ検出のマーカー判定精度を改善
  - カメラ切断時のクラッシュを修正

  ## ビルド情報

  - dvs-src: `a1b2c3d4e5f6...`
  - SHA256: `1234abcd...`
  ```

## 10. 公開後の確認

- [ ] [Releases](../../../releases/latest) ページから `DVS_Setup_1.2.0.exe` をダウンロードできること
- [ ] ダウンロードしたファイルの SHA256 が、ステップ 8 で控えた値と一致すること
- [ ] `dvs-src` のタグとインストーラーリポジトリの Release タグが、いずれも `v1.2.0` で一致していること

---

## 緊急修正（hotfix）の場合

ステップ 2〜4 を以下に差し替える。それ以外の手順は同じ。

- [ ] 対象のリリースタグから hotfix ブランチを切る（`main` からではない）

  ```bash
  git switch -c hotfix/v1.2.1 v1.2.0
  ```

- [ ] 修正する
- [ ] `dvs-setup.iss` の `MyAppVersion` を `1.2.1` に更新する
- [ ] 修正とバージョン更新をコミットする
- [ ] ワーキングツリーがクリーンであることを確認する（`git status --porcelain` が空）
- [ ] タグを打って push する

  ```bash
  git tag v1.2.1
  git push origin hotfix/v1.2.1 v1.2.1
  ```

- [ ] `git describe --exact-match --tags HEAD` が `v1.2.1` を返すこと

公開完了後（ステップ 10 のあと）:

- [ ] **修正を `main` に取り込む**

  ```bash
  git switch main
  git cherry-pick <修正のコミットSHA>
  git push origin main
  ```

  > これを忘れると、次のリリースで同じ不具合が復活する。hotfix 運用で最も頻繁に起きる事故。
  >
  > `dvs-setup.iss` のバージョン更新コミットは cherry-pick しないこと（`main` は次の機能リリースの番号を持つため）。

- [ ] hotfix ブランチを削除する

  ```bash
  git push origin --delete hotfix/v1.2.1
  git branch -d hotfix/v1.2.1
  ```
