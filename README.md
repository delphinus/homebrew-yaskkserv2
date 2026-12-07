# homebrew-yaskkserv2

[yaskkserv2](https://github.com/wachikun/yaskkserv2) の Homebrew Tap です。

## インストール

### Tap の追加

```bash
brew tap delphinus/yaskkserv2
```

### インストール

最新の開発版（推奨）:

```bash
brew install --HEAD yaskkserv2
```

安定版（上流 master の特定のコミットに固定したもの。下記「バージョンについて」参照）:

```bash
brew install yaskkserv2
```

## バージョンについて

このリポジトリには 2 種類のバージョンがあり、互いに連動しません。

| 種類 | 例 | 表すもの | どこで見るか |
| --- | --- | --- | --- |
| tap のバージョン | `v1.0.0` | このリポジトリ自体のバージョン。辞書の自動更新・watchdog などのスクリプトや Formula の変更をまとめたもの | git のタグと [Releases](https://github.com/delphinus/homebrew-yaskkserv2/releases) |
| Formula のバージョン | `0.1.7_3` | Homebrew が入れる yaskkserv2 本体のバージョン | `yaskkserv2.rb` の `version` と `revision`、`brew info yaskkserv2` |

- tap のバージョンは [Semantic Versioning](https://semver.org/lang/ja/) に従います。
- tap のバージョンは [release-please](https://github.com/googleapis/release-please) が決めます。main に入った [Conventional Commits](https://www.conventionalcommits.org/ja/) のコミットから、次のバージョンと `CHANGELOG.md` を書いたリリース PR が開いたままになり、それをマージするとタグと Release ができます。`version.txt` も tap のバージョンです (Formula のバージョンではありません)。
- 上流 yaskkserv2 の最後のリリースは 0.1.7 (2023 年 9 月) です。Formula は上流 master の特定のコミットに固定し、`version` は上流の `Cargo.toml` に合わせて `0.1.7` のままにしています。
- 固定するコミットを進めたり、`service` ブロックを変えたりしたときは、`revision` を 1 つ上げます。`version` が変わらないので、`revision` を上げないと `brew upgrade` が変更を検知しません。`brew info` では `0.1.7_3` のように `_<revision>` 付きで表示されます。

## 使い方

### 1. SKK 辞書のダウンロード

まず SKK 辞書をダウンロードします。例えば：

```bash
# SKK 辞書をダウンロード
curl -O https://raw.githubusercontent.com/skk-dev/dict/master/SKK-JISYO.L

# または複数の辞書を使用
curl -O https://raw.githubusercontent.com/skk-dev/dict/master/SKK-JISYO.jinmei
curl -O https://raw.githubusercontent.com/skk-dev/dict/master/SKK-JISYO.geo
```

### 2. yaskkserv2 用の辞書を作成

```bash
yaskkserv2_make_dictionary \
  --dictionary-filename=$(brew --prefix)/var/yaskkserv2/dictionary.yaskkserv2 \
  SKK-JISYO.L
```

複数の辞書をマージすることもできます：

```bash
yaskkserv2_make_dictionary \
  --dictionary-filename=$(brew --prefix)/var/yaskkserv2/dictionary.yaskkserv2 \
  SKK-JISYO.L SKK-JISYO.jinmei SKK-JISYO.geo
```

### 3. サービスの起動

```bash
# サービスとして起動（ログイン時に自動起動）
brew services start yaskkserv2

# または手動で起動
yaskkserv2 $(brew --prefix)/var/yaskkserv2/dictionary.yaskkserv2
```

### 4. SKK クライアントの設定

Emacs の ddskk などの SKK クライアントから `localhost:1178` で接続できます。

#### Emacs (ddskk) の設定例

```elisp
(setq skk-server-host "localhost")
(setq skk-server-portnum 1178)
```

## サービスの管理

```bash
# 起動
brew services start yaskkserv2

# 停止
brew services stop yaskkserv2

# 再起動
brew services restart yaskkserv2

# 状態確認
brew services list
```

## ログの確認

```bash
tail -f $(brew --prefix)/var/log/yaskkserv2.log
```

## 辞書の更新

辞書を手動で更新したい場合は、手順2を再度実行してサービスを再起動してください：

```bash
yaskkserv2_make_dictionary \
  --dictionary-filename=$(brew --prefix)/var/yaskkserv2/dictionary.yaskkserv2 \
  SKK-JISYO.L

brew services restart yaskkserv2
```

## 辞書の自動更新

複数の上流 SKK 辞書を取得して `dictionary.yaskkserv2` を再構築する処理を自動化する
スクリプトを同梱しています。AquaSKK が HTTP で行っていた辞書の自動更新を置き換えるものです。

各 Mac が上流を pull してローカルで再構築し (源辞書は git に持ちません)、変化があったときだけ
辞書を原子的に差し替えてサービスを再起動します。

### セットアップ

```bash
./bin/setup
```

これで以下が行われます (冪等):

- 源辞書キャッシュ `$(brew --prefix)/var/yaskkserv2/sources/` の作成
- LaunchAgent (`com.delphinus.yaskkserv2-dict`) を `~/Library/LaunchAgents/` にシンボリックリンクして登録 (1 時間ごとに起動し、上流の確認は 1 日 1 回。下記参照)
- LaunchAgent (`com.delphinus.yaskkserv2-watchdog`) を登録 (60 秒ごとに死活監視。下記参照)
- 初回ビルド (`bin/build-dict --force`)

ログは `~/Library/Logs/yaskkserv2-dict.log` に出力されます。

### 実行のタイミング

LaunchAgent は 1 時間ごと (とログイン時) に `bin/build-dict` を起動します。`build-dict` は
前回の確認から 20 時間経つまでは何もせずに終わるので、上流の確認は 1 日 1 回です。
ビルドレシピ (`bin/build-dict` など) が変わったときは 20 時間を待たずに再構築します。

さらに、入力中に yaskkserv2 を再起動しないよう、無操作が 60 秒に満たないときは確認を
見送り、次の 1 時間後に回します。

以前は毎日 04:23 の定時起動でしたが、launchd はスリープ中に逃した定時の分しか後から
実行しません。毎晩電源を切る Mac では一度も起動せず、辞書が更新されなくなっていました。

| 環境変数 | 既定値 | 意味 |
| --- | --- | --- |
| `YASKK_BUILD_CHECK_INTERVAL_SEC` | `72000` (20 時間) | 上流を確認する間隔 |
| `YASKK_BUILD_IDLE_THRESHOLD_SEC` | `60` | これ未満の無操作なら見送る (`0` で無効) |

### 手動実行 / 停止

```bash
# 今すぐ再構築 (変化が無くても強制)
./bin/build-dict --force

# 自動更新を止める
launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/com.delphinus.yaskkserv2-dict.plist
```

### 取り込む辞書

`bin/build-dict` 冒頭の `GIT_SOURCES` / `JISYO_FILES` で管理しています。
現在の取得元は以下のとおりです (`yaskkserv2_make_dictionary` は EUC-JP / UTF-8 をファイル単位で
自動判別するため、エンコーディングの変換は不要です)。

| 取得元 | 辞書 |
| --- | --- |
| [skk-dev/dict](https://github.com/skk-dev/dict) | L, jinmei, geo, propernoun, station, law, okinawa, assoc, edict, fullname, itaiji, itaiji.JIS3_4, JIS2, JIS3_4, JIS2004, mazegaki, china_taiwan, zipcode, office.zipcode |
| [uasi/skk-emoji-jisyo](https://github.com/uasi/skk-emoji-jisyo) | emoji |
| [ymrl/SKK-JISYO.emoji-ja](https://github.com/ymrl/SKK-JISYO.emoji-ja) | emoji-ja |
| [KeenS/SKK_JISYO.wiktionary](https://github.com/KeenS/SKK_JISYO.wiktionary) | shikakugoma (下記の合成の元) |
| [Unicode Unihan Database](https://www.unicode.org/charts/unihan.html) | shikakugoma (下記の合成の元。`Unihan.zip` を取得) |
| [happyDom/trimeSJHM](https://github.com/happyDom/trimeSJHM) | shikakugoma (下記の合成の元) |
| [tokuhirom/jawiki-kana-kanji-dict](https://github.com/tokuhirom/jawiki-kana-kanji-dict) | jawiki (GitHub Releases から取得) |

辞書を追加・削除したい場合は `bin/build-dict` の該当配列を編集してください。

### 四角号碼の辞書

Wiktionary から作られた四角号碼の辞書は約 7,000 字しか収録しておらず、「鰀」のような稀用漢字が
引けません。そこで `bin/make-shikakugoma` が次の 3 つを重ねて、約 74,000 字の辞書
(`sources/generated/SKK-JISYO.shikakugoma`) を作ります。

| 順 | データ | 字数 | 使い方 |
| --- | --- | --- | --- |
| 1 | Wiktionary の辞書 | 約 7,000 | そのまま使う。候補順も保つ |
| 2 | Unihan の `kFourCornerCode` | 約 16,900 | 1 に無い (字, コード) の組を足す |
| 3 | trimeSJHM (`sjhm_base.dict.yaml`) | 約 74,000 | 1・2 のどちらにも無い字と、附角が分からない字の補完にだけ使う |

trimeSJHM は中国の字形表に沿った独自の取り方 (新四角号码) で、附角が標準と食い違う字が
多いため、優先度を最も低くしています。4 桁しか載っていない字は 4 桁の見出しにだけ出ます。
同じコードの候補は 1 → 2 → 3 の順に並び、2・3 で足した字は JIS X 0213 で表せる字が先に来ます。

### macSKK で使う

[macSKK](https://github.com/mtgto/macSKK) は yaskkserv2 の辞書形式を読めないので、`bin/build-dict` は
再構築のたびに同じ内容を SKK-JISYO 形式 (UTF-8) で `$(brew --prefix)/var/yaskkserv2/SKK-JISYO.yaskkserv2.utf8`
に書き出し、macSKK の辞書フォルダ
(`~/Library/Containers/net.mtgto.inputmethod.macSKK/Data/Documents/Dictionaries/`) へコピーします。
macSKK は辞書フォルダの変更を検知して、差し替わった辞書を自分で読み直します。

- 最初の 1 回だけ、macSKK の設定の「辞書」で `SKK-JISYO.yaskkserv2.utf8` を有効にしてください。
  ファイル名に `utf8` を含めているので、文字コードは UTF-8 と判定されます。
- macSKK の辞書フォルダは他のアプリのサンドボックスの中なので、書き込むには
  **システム設定 → プライバシーとセキュリティ → フルディスクアクセス に `/bin/bash` を追加**
  する必要があります (ファイル選択ダイアログで `⌘⇧G` → `/bin/bash`)。LaunchAgent は `/bin/bash` で
  `build-dict` を起動するので、許可はこれに対して記録されます。
- 許可が無いとコピーだけを飛ばし、ログに `WARN: cannot write to macSKK dictionary dir` を出します。
  yaskkserv2 の辞書の更新は止まりません。コピーは次の実行でやり直します。
- macSKK を入れていない Mac (辞書フォルダが無い) では、コピーをしません。
- 前回コピーした辞書と同じなら、コピーをしません (`.macskk-export.sha` で比べます)。

| 環境変数 | 既定値 | 意味 |
| --- | --- | --- |
| `YASKK_BUILD_MACSKK_TIMEOUT_SEC` | `30` | 辞書フォルダへのコピーを打ち切るまでの秒数 (応答されない許可のプロンプトで止まらないように) |
## macSKK 用の karukan プロキシ

[karukan](https://github.com/togatoga/karukan) の karukan-server (ニューラルかな漢字変換、HTTP) を、
macSKK から skkserv として引くためのプロキシ `skkserv-karukan-proxy` を同梱しています
(`karukan-proxy/`、Go)。karukan-server は skkserv のプロトコルを話さないので、間に挟みます。

macSKK には「前の辞書で見つからなかったときだけ引く」設定が無いので、プロキシがそれを行います。

| 問い合わせ | 応答 |
| --- | --- |
| 送りなしの読み (ひらがなだけ) で、yaskkserv2 に候補がある | 見つからない (`4`)。karukan は引かない |
| 送りなしの読み (ひらがなだけ) で、yaskkserv2 に候補が無い | karukan の候補だけ (読みそのもの・重複・`/` や `;` を含む候補は除く) |
| 送りありの読み、英字や数字を含む読み、補完 | 見つからない (`4`) |
| yaskkserv2 か karukan-server に問い合わせられない | 見つからない (`4`) |

macSKK は skkserv の応答を変換のたびに待つ (タイムアウト 1 秒) ので、yaskkserv2 には 200 ミリ秒、
karukan-server には 600 ミリ秒で打ち切ります。karukan-server に繋がらなかったときは 5 秒間問い合わせません。
問い合わせた読みはログに出しません。

### セットアップ

`go` (`brew install go`) と karukan-server が要ります。karukan-server の常駐はこのリポジトリでは扱いません。

`./bin/setup` が `karukan-proxy/skkserv-karukan-proxy` をビルドし、LaunchAgent
(`com.delphinus.skkserv-karukan-proxy`、`127.0.0.1:1179` で待ち受け) を登録します。`go` が無ければ飛ばします。
ソースを変えたら `./bin/setup` を流し直してください。

macSKK の設定の「skkserv」で、次のように設定します。

- ホスト `127.0.0.1`、ポート `1179`
- 要求・応答の文字コード: UTF-8
- 「ユーザー辞書に保存」をオフ (karukan の候補を学習させないため)

辞書の候補は、上の「macSKK で使う」でメモリに持たせた辞書から出ます。

| オプション | 既定値 | 意味 |
| --- | --- | --- |
| `-listen` | `127.0.0.1:1179` | 待ち受けるアドレス |
| `-yaskkserv2` | `127.0.0.1:1178` | yaskkserv2 のアドレス |
| `-karukan` | `http://127.0.0.1:3000` | karukan-server の URL |
| `-num-candidates` | `5` | karukan に求める候補の数 |
| `-model` | (サーバの既定) | karukan のモデル |
| `-yaskkserv2-timeout` / `-karukan-timeout` | `200ms` / `600ms` | 問い合わせを打ち切る時間 |
| `-karukan-backoff` | `5s` | karukan-server に繋がらなかったとき、問い合わせを止める時間 |

ログは `~/Library/Logs/skkserv-karukan-proxy.log` に出力されます。

## 死活監視 (watchdog)

yaskkserv2 0.1.7 はシングルスレッドのブロッキング TCP サーバで、macOS のスリープ/復帰で
ソケット syscall にハマると、**プロセスは生きていてポートも LISTEN しているのに、accept や
応答だけが止まる** ことがあります。この「生きたまま hang」した状態は launchd の `KeepAlive`
(プロセスが終了したときだけ再起動する) では復旧できず、SKK クライアント (skkeleton / Neovim
など) が応答待ちのままフリーズします。

`bin/yaskkserv2-watchdog` は SKK プロトコルで実際に `localhost:1178` へ問い合わせ、無応答なら
プロセスを入れ替えて復旧します。`bin/setup` が LaunchAgent
(`com.delphinus.yaskkserv2-watchdog`) として 60 秒ごとに実行するよう登録します。

```bash
# 今の状態を確認するだけ (復旧はしない。健全=0 / 異常=1 を返す)
./bin/yaskkserv2-watchdog --check

# 応答しなければその場で復旧する
./bin/yaskkserv2-watchdog

# 監視を止める
launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/com.delphinus.yaskkserv2-watchdog.plist
```

ログは `~/Library/Logs/yaskkserv2-watchdog.log` に出力されます (健全なときは何も書きません)。

### 補助: `--max-connections` の引き上げ

hang の引き金は、デフォルトの接続上限 `--max-connections=16` が低いことです。yaskkserv2 には
接続/アイドルタイムアウトが無いため、スリープ/復帰で切れた接続のスロットが解放されずに溜まり、
16 個埋まると新規接続を accept 直後に切る (= 無応答) 状態に陥ります。Formula の `service` ブロックで
上限を `1024` に引き上げ、飽和までの猶予を稼いでいます (watchdog が主防御、これは補助)。

既存環境へ反映する手順。`brew services` は **インストール済み keg の formula 受信コピー**
(`<Cellar>/yaskkserv2/<version>/.brew/yaskkserv2.rb`) の `service` ブロックから plist を生成する
ため、tap を更新して `brew services restart` するだけでは反映されません。keg を作り直す
`brew reinstall` が必要です:

```bash
brew update
brew reinstall yaskkserv2          # keg の formula 受信コピーを更新 (HEAD は再ビルド)
brew services restart yaskkserv2   # 新しい引数で plist を再生成・再起動
```

未インストールの環境では `brew install --HEAD yaskkserv2` で最初から反映されます。

## Google 日本語入力との連携

yaskkserv2 は、辞書に無い読みを Google 日本語入力 API へ問い合わせることができます
(上流のデフォルトは `--google-japanese-input=notfound`)。本 Formula の `service` ブロック
では `--google-japanese-input=disable` を付けて**無効にしています**。読みを外部へ送らず、
辞書に無い読みの変換はクライアント側 (ローカルの変換エンジン等) に任せる方針です。

有効にしたい場合は、`brew services` を使わずに自分で起動してください:

```bash
yaskkserv2 \
  --no-daemonize \
  --midashi-utf8 \
  --google-japanese-input=notfound \
  --google-cache-filename=$(brew --prefix)/var/yaskkserv2/google.cache \
  $(brew --prefix)/var/yaskkserv2/dictionary.yaskkserv2
```

`--google-cache-filename` は問い合わせた結果をキャッシュし、同じ読みの 2 回目以降の往復を
省きます。詳しいオプションは `yaskkserv2 --help` を参照してください。

送りありの見出し (`かんがえr` など) も Google へ問い合わせられますが、Google は末尾の
アルファベットを解釈できず、送りなしの候補を返します。補完のように見出しを機械的に作って
問い合わせるクライアントでは、誤った候補が入力のたびに出ます。以前の Formula はこれを
避けるパッチを当てていましたが、Google を無効にしたので外しました。

## アンインストール

```bash
# サービスの停止
brew services stop yaskkserv2

# アンインストール
brew uninstall yaskkserv2

# 辞書ファイルとログを削除する場合
rm -rf $(brew --prefix)/var/yaskkserv2
rm -f $(brew --prefix)/var/log/yaskkserv2.log
```

## ライセンス

yaskkserv2 は Apache License 2.0 または MIT License のデュアルライセンスです。
