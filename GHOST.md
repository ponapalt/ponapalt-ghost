# GHOST.md

このゴーストに固有の情報です。AI エージェントは、作業の前に `AGENTS.md` とあわせて読みます。
作者が自由に書き換えるファイルで、スキル `ukagaka-developer` の更新で上書きされることはありません。

## このゴーストについて

- 名前（`ghost/master/descript.txt` の `name`）: `とらぶる☆ばぐとらっく`（英題 Trouble BUGTRAQ。`id,Ponapalt`、`title,UnsolvedBug`）
- キャラクター（`sakura.name` / `kero.name`）: 所長たん / ばぐたん
- 作者（`craftman` / `craftmanw`）: `MaintenanceShop/Couperin`（整備班/くーぷらん。`craftmanurl,https://ponadocs.shillest.net/ponapalt-ghost/`（公開ページ）。`ghost/master/descript.txt` と `.ukagaka/descript.txt` の 2 か所をそろえる。以前は `http://ms.shillest.net/`、その後 `https://github.com/ponapalt/ponapalt-ghost`）。`readme.txt` の「作者」は整備班
- 配布先・ネットワーク更新の URL（`homeurl`）: `https://ponadocs.shillest.net/ponapalt-ghost/`（GitHub Pages。ゴースト本体）、`https://ponadocs.shillest.net/ponapalt-ghost/niseSSP_verHa/`（同梱バルーン。`niseSSP_verHa/descript.txt`）。`ghost/master/descript.txt` の `homeurl` と、`ghost/master/yaya_homeurl.txt` の `On_homeurl` の 2 か所をそろえる。以前は `http://ms.shillest.net/housekeeper/couperin/ponapalt/`（`On_homeurl`。`descript.txt` の `updateurl,http://ms.shillest.net/ghost/ponapalt/` は仕様に無いキーで、効いていなかった）。配布の仕組みは「独自のルール」の「配布」を見る
- 元にしたテンプレートやゴースト: 汎用 SHIORI コアシステム「文」（umeici 氏。YAYA の前身 AYA）のゴーストテンプレート。ゴーストの原作者はくーぷらん氏。シェルとその設定は TJ 氏のもの。辞書の一部は、こーき氏（誕生日習得）、大盛林らいす氏（期日関係の関数、挨拶）、Ponapalt 氏（平行喋り）の作
- バルーン: `niseSSP_verHa`（偽SSPバルーン ver.Ha。はっぷん氏。同梱。`install.txt` の `balloon.directory`）
- SHIORI: `yaya.dll`（YAYA 6 = 600 系、Tc608-11。SHIORI/3.0）
- 動作環境: SSP。`readme.txt` は取扱種別フリーウェア、転載可否は要相談
- 管理: GitHub の `https://github.com/ponapalt/ponapalt-ghost` で git 管理している。もとは SVN（`svn://ssp.shillest.net/ponapalt/trunk`、r77）で管理していて、履歴なしで移行した

## ライセンス

- ゴースト（辞書）の著作権は整備班。2 次創作やスクリーンショットの掲載はすべて自由。使用による損害の責任は負わない（`readme.txt`）
- シェル `shell/master` の作者は `TJ`（`descript.txt` の `craftman`）。著作権は TJ 氏にある。シェルの画像を扱う作業の前に、`readme.txt` の「謝辞」と、TJ 氏のページ（http://seriko.nanika.jp/sstpviewer/）の条件を確かめる
- オーナードローメニュー（`shell/master/menu_*.png`）の画像は、一二戻氏の絵をうぃん氏が加工したもの（作者に確認済み）。`readme.txt` には、一二戻氏が使用を許可したことと、著作権がうぃん氏にあることが書かれている
- バルーン `niseSSP_verHa` の作者ははっぷん氏
- 音素材は「WEB WAVE LIB」からお借りしている（`readme.txt` の記述。ghost/master/mp3/ChaimG@16.wav がそれに当たるかは未確認）
- システム辞書 `ghost/master/system`（yaya-dic）は上流の `YAYA-shiori/yaya-dic`。上記とは別のライセンス（同フォルダの `LICENSE`）

## 辞書の構成

- 文字コード: **管理下のテキストはすべて UTF-8**（BOM なし、改行は LF）。`ghost/master/yaya.txt` の `charset.dic` も UTF-8。`descript.txt` / `install.txt` / シェルの `descript.txt` `surfaces.txt` `surfacetable.txt` は先頭の `charset,UTF-8` 行で宣言しているので、**この行を消したり書き換えたりしない**。`readme.txt` には宣言を書けないので、`ghost/master/descript.txt` と `niseSSP_verHa/descript.txt` の `readme.charset,UTF-8` で指定している
  - 例外: `ghost/master/mop/0unit.txt` と `1unit.txt` は外部ツール向けのデータなので **Shift_JIS(CP932) のまま**。編集するときは UTF-8 前提の道具を使わない
  - `yaya.txt` の `charset.file` / `charset.save.old` / `charset.extension` は Shift_JIS のまま。SAORI（`saori/` の `mciaudior.dll` `proxy.dll` `effect.dll` `gomi.dll`）との受け渡しと、旧セーブの読み込みに関わるので、変えるなら動作を確かめてから
- 読み込む辞書（`ghost/master/yaya.txt`）: `include, system_config.txt` → `include, lilith_config.txt` → `dic, yaya_homeurl.txt`、`ponapalt_*.dic` を 17 本列挙。`dicdir` はシステム辞書にだけ使っていて、**ゴーストの辞書を足したら `yaya.txt` に `dic,` 行を追記する必要がある**
- 緊急モード（`ghost/master/yaya_emerg.txt`）: `include, system_config.txt` と `dic, yaya_emerg_dic.txt`、`dic, yaya_homeurl.txt`。`yaya_emerg_dic.txt` には辞書エラーの原因になる記述を絶対に入れない
- システム辞書: `ghost/master/system/`（yaya-dic の現行構成。**git の submodule**。`.gitmodules` で `https://github.com/YAYA-shiori/yaya-dic.git` を指す）。`system_config.txt` が `dicdir, system/yaya_base` で、`lilith_config.txt` が `dicdir, system/aya_lilith` で読む。読み込む辞書は上流の各 `_loading_order.txt` が決める（`yaya_base/` は `config.dic` `shiori3.dic`、あれば `optional.dic` `compatible.dic` `lint.dic`。`aya_lilith/` は `aya_lilith.dic`、あれば `aya_lilith_ex.dic`）
- あやりりす: 本体と EX（簡易記法。`<<'` … `'>>` の台本形式）を使っている。`aya_lilith_ex_config.dic` が EX の設定（`\0` 側の頭は `[ぽポしシ所]`、`\1` 側は `[ばバ蟲]`、標準表情は 0 / 10）
- **読み込まれていないファイル**: `ghost/master/aya_lilith_config.dic`（あやりりす本体の設定）と `ghost/master/yaya_config.txt`（古い設定辞書。`TALK_INTERVAL` を 180 にしている）は、`yaya.txt` からも `lilith_config.txt` / `system_config.txt` からも読まれていない。SVN の r77 で `dic,` 行が外れたまま残っている。読み込むかどうかは作者が決める

## イベントと辞書ファイルの対応

| ファイル | 主な中身 |
|---|---|
| `ponapalt_word.dic` | 単語辞書（ランダム語句の供給） |
| `ponapalt_string.dic` | 文字列リソース辞書（`On_username`、リンク集など） |
| `ponapalt_aitalk.dic` | ランダムトーク（`OnAiTalk`、`OnTranslate`）。トークの本体。ここが一番大きい |
| `ponapalt_bootend.dic` | 起動・終了トーク（`初回起動`、`起動`、各時間帯の起動・終了）と、起動前の変数初期化 |
| `ponapalt_ghostchange.dic` | ゴースト切り替え（他ゴーストへ・から）のトーク |
| `ponapalt_communicate.dic` | コミュニケート |
| `ponapalt_mouse.dic` | マウス入力（ダブルクリック、なでなで、ホールド、ジェスチャー） |
| `ponapalt_menu.dic` | メニュー（`OpenMenu`、`MENUITEM` など） |
| `ponapalt_works.dic` | 「お仕事」メニュー（名前・誕生日を覚える、ごみ箱、設定、タイマー） |
| `ponapalt_know_a_name.dic` | 名前入力（`OnInputUsername`） |
| `ponapalt_birthday.dic` | 誕生日習得（こーき氏） |
| `ponapalt_timer.dic` | タイマー処理 |
| `ponapalt_aprication.dic` | 汎用アプリケーション / どりふ / きのこ |
| `ponapalt_etc.dic` | 種々のイベント（インストール、ネットワーク更新、ファイルドロップによる壁紙変更と音楽再生、ディスプレイ変更、プロパティなど） |
| `ponapalt_date_function.dic` / `ponapalt_greeting.dic` | 期日関係の関数 / 挨拶（大盛林らいす氏） |
| `ponapalt_paralleltalk.dic` | 平行喋り用スクリプト（Ponapalt 氏） |
| `yaya_homeurl.txt` | `On_homeurl`（ネットワーク更新の基準位置） |
| `aya_lilith_ex_config.dic` | あやりりす EX の設定 |

新しいイベントに反応させるときに書く場所: 単発のイベントなら `ponapalt_etc.dic`。マウス反応は `ponapalt_mouse.dic`、ランダムトークは `ponapalt_aitalk.dic`。**どの辞書に足す場合も、新規ファイルを作ったら `ghost/master/yaya.txt` への `dic,` 行の追記を忘れないこと。**

## キャラクターとサーフェス

| スコープ | キャラクター | 人物像（一人称、口調、性格） | 使えるサーフェス |
|---|---|---|---|
| `\0`（`\h`） | 所長たん | 天使。ばぐとら事務所 / 研究所の所長で、ゴースト達の面倒を見る立場。よくバグる。ちょっと変（`readme.txt`）。一人称は「ボク」で、ユーザーには丁寧語 | 0 素 / 1 赤面 / 2 驚き / 3 不安 / 4 はうー / 5 微笑 / 6 目閉じ / 7 怒り / 8 苦笑 / 20 不在 / 21 不在（低迷） / 22 興味津々 / 23 興味オーバーフロー / 24 「バグはそこかーッ！！」 / 65 ひどい落ち込み / 101 すくーるみじゅぎ / 650 さいしゅうへいき / 651 さいしゅうへいき後 |
| `\1`（`\u`） | ばぐたん | 悪魔。いたずら好きで、所長たんとは腐れ縁（`readme.txt`）。くだけた口調で、所長たんにも遠慮なくツッコむ | 10 素 / 11 刮目 / 12 冷笑 / 13 浮遊・素 / 14 浮遊・（・∀・） / 15 浮遊・驚愕 / 16 バグ報告紙持ち / 17 紙持ち反応見る / 18 逃走 / 19 （´･ω･｀） / 30 箱入り / 31 はぅー / 32 紙持ちはぅー / 33 浮遊・はぅー / 34 驚愕 |

- 年齢、性別、好みなど、上の `readme.txt` と既存のトークから読み取れない人物像は、作者が書き足す
- 当たり判定（`shell/master/surfaces.txt` の `collision`、全 23 サーフェス定義）: `Head` `Face` `Bust` `Ring` `Wing` `Weapon` `Libretto` `Thigh` `Crotch`（`Crotch` はマウスダウンで `system:grip` のカーソルを出す）ほか。サーフェスの一覧と名前は `shell/master/surfacetable.txt` にグループ分けして書かれている。新しい表情を使う前にここを見る
- `surfacetable.txt` の `group,__disabled` は空。パーツ用の番号は定義していない

## トークの書き方

- ランダムトークは `ponapalt_aitalk.dic` の配列関数に、`'`（シングルクォート）で囲んで 1 トークずつ書く。`"` は `%(username)` などの埋め込みが要るときだけ
- 冒頭でスコープと初期サーフェスを決める。`\u\s[10]\0\s[5]`（ばぐたんを出してから所長たんが話し始める）が定型で、`\h\s[0]\1\s[31]` のように所長たん側から始めるものもある
- 話し手の交代は `\1` / `\0` / `\u` / `\h` の直後に `\n\n` を置く。同じ側で続けるときは `\n`
- 間は `\w5`（短い間）と `\w9`（長い間）。**文節の区切りに `\w5`、文の終わりに `\w9`、話し手の交代前に `\w9\w9`** というのが基本形
- 言いよどみ・沈黙は `…\w5…\w5` と書く
- トークの終端は必ず `\e`
- ユーザーの呼び方は `%(username)`（`ponapalt_know_a_name.dic` の名前入力を通る）
- 芸風は、所長たんがボケたりバグったりして、ばぐたんが冷めた調子でツッコむ掛け合い。事務所・バグ・エンバグ（バグを混入すること）・仕様変更といったソフトウェア開発の小ネタが多い
- あやりりす EX の台本形式（`<<'` … `'>>`）も使える。行頭の `ぽ`（所長たん）/ `ば`（ばぐたん）の後ろにサーフェス番号を書く（`ぽ６５：…`）。例は `ponapalt_aitalk.dic` の「iDOL M@STER」のトーク

短い例（`ponapalt_aitalk.dic` より）:

```
'\u\s[10]\0\s[5]さあ！\w9開発を始めますよ！\w9\nバグたん、\w5いつものを一発お願いしますよ。\w9\w9\1\s[31]またやるの、\w5あれ…\w5…\w5\w9\s[10]\nイナヅマトモウシマス。\e'
```

## 独自のルール

- **文字コードは UTF-8 に統一済み。** かつて Shift_JIS だった辞書・設定・`descript.txt` / `install.txt` / `readme.txt` / シェルの `surfaces.txt` `surfacetable.txt` / バルーンの `descript.txt` `install.txt` `readme.txt` も UTF-8 化してある。`charset,UTF-8` と `readme.charset,UTF-8` の宣言行に手を入れないこと。Shift_JIS のまま残しているのは `ghost/master/mop/0unit.txt` と `1unit.txt` だけ（`yaya.txt` の `charset.file` `charset.save.old` `charset.extension` の指定も残している）
- **改行コードは、リポジトリ（git）の中では LF。** `.gitattributes` の `* text=auto eol=lf` で正規化している（SVN 時代の作業コピーは CRLF だった）。`ghost/master/system/` は上流 yaya-dic の submodule なので触らない
- **`ghost/master/system/` は上流（yaya-dic）の submodule。** 中のファイルは編集しない（編集すると submodule が dirty になり、clone した先に反映されない）。更新はスキルの `update-shiori.ps1`（submodule を最新のコミットに進める）。進めたら、ゴーストのリポジトリで `ghost/master/system` の変更もコミットしないと、新しいバージョンが記録されない。clone した直後は `git submodule update --init` が要る（`git clone --recurse-submodules` でもよい）
- **git 管理（GitHub）。** バージョン管理は `git` を使う（SVN からは移行済み）。コミットと push は作者が頼んだときだけ行い、勝手にしない
- **配布は GitHub Pages。** `main` / `master` への push で `auto check` が通ると、`auto deploy`（`.github/workflows/auto_deploy.yml`）が `build-site.ps1` でサイトを作って Pages に出す。ゴースト本体の nar（`ponapalt.nar`）と `updates2.dau`、バルーン（`niseSSP_verHa/`）のそれぞれが、別の `updates2.dau` を持つ。バルーンのフォルダ `/niseSSP_verHa/` はゴースト本体の更新ファイルに入れない（`.updateignore`）。載せるのは git が追跡しているファイルだけ。ローカルでは `scripts/build-site.ps1 -ListOnly` で一覧、`scripts/build-site.ps1` で `build/site/` に作って確かめられる。**nar は 2 つ**作る: `ponapalt.nar`（ゴースト本体。バルーン同梱。`build-site.ps1` が作る）と `niseSSP_verHa.nar`（バルーン単体。`build-nar.ps1` がゴーストのルートしか受け付けないので、ワークフローの `git archive --format=zip`（`HEAD:niseSSP_verHa`）で作る。`niseSSP_verHa/install.txt` が zip の最上位に来る）。2 つとも Pages のサイトのルートと Releases（タグ `latest`）に置かれ、Releases のメモは英語と日本語を併記している（`auto_deploy.yml` の `release-notes.md`）
- **紹介ページは `site/index.html`。** `build-site.ps1` が `build/site/` の直下に写し、<https://ponadocs.shillest.net/ponapalt-ghost/> のトップになる。nar と更新ファイルには入れない（`.narignore` の `/site/`）。画像と `readme.txt` は配布物のもの（`.ukagaka/preview/`、`thumbnail.png` など）を相対パスで参照しているので、`site/` から直接開くと画像が出ない。`scripts/build-site.ps1` のあと `build/site/index.html` を開いて確かめる。ページの掛け合いは `ponapalt_aitalk.dic` のトークから取ったもの
- **metainfo（`.ukagaka/`）は Web アプリ向けのゴースト情報で、SSP も SHIORI も読まない。** 規格: <https://ukatech.shillest.net/metainfo-standard/README_JA>。nar と更新ファイルにも入る。置き場所の URL は `https://ponadocs.shillest.net/ponapalt-ghost/.ukagaka/` で、`ghost/master/descript.txt` の `metainfo` が指す。**`.ukagaka/descript.txt` の `uuid` はこの URL の文字列から計算した値（URL を UTF-8 にして MD5、そのバイト列を base64）なので、URL を変えたら計算し直す**（公式ツール: <https://ukatech.shillest.net/metainfo-standard/uuid-genner/>）。`languages` は `Japanese` のみ。`tags` は作者が決めた（全年齢 `all-ages`、オリジナル `original`、人外 `non-human`、ギャグ `comedy`、ファンタジー `fantasy`）。機能系のタグ（`timer`、`tool`、`communicate`、`learning`、`work-support` など）は付けていない。`preview/` の画像は `shell/master` の立ち絵を `scripts/dump-surface.ps1 -Surface 0,10` で SSP に合成させたもの（`sakura.png` = サーフェス 0、`kero.png` = 10）。立ち絵を変えたら作り直す。`icon.ico` が小さいので `icon.png` は置いていない
- **配布物に影響する変更は `delete.txt` に反映する。** ネットワーク更新で配布しているため、ファイルを消したり改名したりしたら `delete.txt` に消えたファイルを書き足す
- `ghost/master/yaya_variable.cfg` は保存された変数（実行時データ）。リポジトリには入れない（`.gitignore`）。**Hidden 属性が付くと YAYA が保存に失敗する**ので、属性を付けない
