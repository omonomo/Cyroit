<img alt="Title" src="./images/Title.png" width="468">

# 全角英数や半角カナが判別しやすい、文字間隔調整機能付き等幅フォント「Cyroit」

Cyroit (しろいと) はコーディングにもお使いいただける日本語等幅フォントです。  
プログラミング向け合成フォントとして評価の高い [Ricty](https://rictyfonts.github.io) の生成スクリプトで遊んでいるうちに、フォント製作の沼にはまってしまったことで誕生しました。

全角英数記号や半角カナ等にアンダーラインが引いてあるため、全角・半角の組み合わせになっている括弧や、誤って使われている全角チルダなどをすぐに見つけることができます。  
全角スペースや半角・ノーブレークスペースを可視化したバージョンも用意してあり、使い分けて使用できます。

フォント生成用のスクリプトを利用すれば、必要な機能のみ実装したフォントをご自身で作っていただくこともできます。

- [Commit Mono](https://commitmono.com) に影響を受け、calt を利用したカーニング機能を実装しました (v1.1.0以降)。
- [mottainaiDTP](http://mottainaidtp.seesaa.net) さんの [3桁ごとにカンマが発生するフォント](http://mottainaidtp.seesaa.net/article/395328634.html) を応用し、桁区切りマークを表示するバージョンを追加しました (v1.6.0以降)。
- スタイルセットに対応したことで、機能や見た目について柔軟にカスタマイズできるようになりました (v2.0.0以降)。
- 変体仮名と小書き仮名拡張の表示に対応しました (v2.1.0以降)。
- 点字の表示に対応しました (v2.4.0以降)。
- 英数字の間隔にゆとりを持たせるために、半角と全角の横幅の比率を9:16にしたバージョンを追加しました (v3.0.0以降)。
- カラー絵文字フォントとの併用を前提に、絵文字のグリフを減らしたバージョンを追加しました (v3.2.0以降)。
- Cyroit に [Meslo LG](https://github.com/andreberg/Meslo-Font) と [Hack](https://sourcefoundry.org/hack/) を合成した姉妹フォント「[Meroit](https://omonomo.github.io/Meroit/)」を作成しました (v3.2.6以降を使用)。
- Cyroit に [JetBrains Mono](https://www.jetbrains.com/ja-jp/lp/mono/) を合成した姉妹フォント「[Jeroit](https://omonomo.github.io/Jeroit/)」を作成しました (v3.3.0以降を使用)。
- Cyroit に [Ubuntu Mono](https://design.ubuntu.com/font) を合成した姉妹フォント「[Ubroit](https://omonomo.github.io/Ubroit/)」を作成しました (v3.3.0以降を使用)。
- Cyroit に [Source Code Pro](https://adobe-fonts.github.io/source-code-pro/) と [Hasklig](https://github.com/i-tu/Hasklig) を合成した姉妹フォント「[Soroit](https://omonomo.github.io/Soroit/)」を作成しました (v3.4.2以降を使用)。
- Cyroit に [Roboto Mono](https://github.com/googlefonts/robotomono) と [Noto Sans Mono](https://github.com/notofonts/NotoSansMono) を合成した姉妹フォント「[Roroit](https://omonomo.github.io/Roroit/)」を作成しました (v3.5.0以降を使用)。
- Cyroit に [Victor Mono](https://rubjo.github.io/victor-mono/) を合成した姉妹フォント「[Viroit](https://omonomo.github.io/Viroit/)」を作成しました (v3.5.1以降を使用)。
- Cyroit に [Monoid](https://larsenwork.com/monoid/) を合成した姉妹フォント「[Idroit](https://omonomo.github.io/Idroit/)」を作成しました (v3.5.1以降を使用)。
- 私用領域以外の中立・曖昧幅の文字を半角にしたターミナル対応版を追加しました (v3.7.0以降)。
- Cyroit に [iA Writer Quattro](https://github.com/iaolo/iA-Fonts) と [IBM Plex Mono](https://github.com/IBM/plex) を合成した姉妹フォント「[Awroit](https://omonomo.github.io/Awroit/)」を作成しました (v3.7.3以降を使用)。
- cv フィーチャによる異体字表示に対応したことで、より細かく見た目のカスタマイズが出来るようになりました。(v4.0.0以降)。

## フォントサンプル

[CotEditor](https://coteditor.com) にて  
<img alt="ScreenShot" src="./images/SS_0.png" width="650">

[warp](https://www.warp.dev) + [Starship](https://starship.rs/ja-JP/) + [lsd](https://github.com/lsd-rs/lsd) にて  
<img alt="ScreenShot" src="./images/SS_1.png" width="780">

[egword Universal2](https://www.monokakido.jp/ja/mac/egworduniversal2/) にて  
<img alt="ScreenShot" src="./images/SS_2.png" width="420">

カーニングサンプル  
<img alt="ScreenShot" src="./images/SS_3.gif" width="670">

桁区切り表示サンプル  
<img alt="ScreenShot" src="./images/SS_4.gif" width="165">

半角幅の違いサンプル (上: 1/2、下: 9/16)  
<img alt="ScreenShot" src="./images/SS_5.png" width="602"><br>
<img alt="ScreenShot" src="./images/SS_6.png" width="602">

追加した記号等のコードポイント  
<img alt="ScreenShot" src="./images/SS_7.png" width="498">

## ダウンロード

最新版 v5.0.0 (2026-11-03)

| リンク                                                                                                      | 説明                                            |
| ------------------------------------------------------------------------------------------------------------| ----------------------------------------------- |
| [フォント (Cyroit)](https://github.com/omonomo/Cyroit/releases/download/v5.0.0/Cyroit_v5.0.0.zip)           | 通常版。半角幅が全角の1/2。                     |
| [フォント (CyroitLoose)](https://github.com/omonomo/Cyroit/releases/download/v5.0.0/CyroitLoose_v5.0.0.zip) | 文字間隔ゆるい版。半角幅が全角の9/16。          |
| [ソースコード](https://github.com/omonomo/Cyroit/archive/refs/tags/v5.0.0.zip)                              | 使用方法は[下の方](#基本的な使い方)にあります。 |

[Homebrew](https://brew.sh/ja/) でもインストールできます。[こちら](https://github.com/omonomo/homebrew-tap)をご参照下さい。

フォントやスクリプトの使用は自己責任にてお願いいたします。  
各ファイルを使用することで生じた不具合・損害等について omonomo は責任を負いません。  
[ライセンス](#ライセンス)に従ってのご使用をお願いいたします。

過去のバージョンや更新履歴は[こちら](https://github.com/omonomo/Cyroit/releases)をご参照ください。

## その他の特徴

- 主にラテン文字のグリフは [Inconsolata](https://levien.com/type/myfonts/inconsolata.html) を使用しています。
- 主に仮名文字、ギリシア文字、キリル文字のグリフは [Circle M+ 1m](https://itouhiro.github.io/mixfont-mplus-ipa/) を使用しています。
- 主に漢字のグリフは [BIZ UDゴシック](https://github.com/googlefonts/morisawa-biz-ud-gothic) を使用しています。
- 主に変体仮名のグリフは [NINJAL 変体仮名フォント](https://cid.ninjal.ac.jp/kana/font/) を使用しています。
- [Nerd Fonts](https://www.nerdfonts.com) を追加しています。
- [ricty_generator](https://rictyfonts.github.io) を Fork したスクリプトで自動生成させています。
- フォント生成時にグリフの改変や調整、追加を行っています。新規追加分も含め、全てのグリフは素材フォントの組み合わせだけで作られています。

### ラテン文字について

- 小文字の g をオープンテールに改変しています。
- アスタリスクのスポークを6本に増やしています。
- チルダの波が強調されています。
- 数字の7の先端を折り曲げています。
- その他のグリフについても、視認性向上や他の素材フォントとのバランスをとるための微調整を施しています。

### 仮名文字について

- 一部のひらがなを教科書体っぽく改変 (跳ねたり突き抜けたり別れたり) しています。
- 濁点、半濁点の大きさや位置を変更しています。
- イコールと区別しやすいようにダブルハイフンの先端を少し折っています。
- その他のグリフについても、他の素材フォントとのバランスをとるため等の微調整を施しています。
- 小書き仮名拡張に対応しています。また見た目に統一感はないですが、変体仮名の表示にも対応しています。

### 漢字について

- カタカナや図形の○などと区別しやすいように一部の漢字にウロコを追加しています。
- いわゆる土吉 (吉の異体字) を追加しています。
- その他のグリフについても、他の素材フォントとのバランスをとるための微調整を施しています。

### 記号類について

- ダッシュや縦棒など、形状の似た記号と区別しやすいように実線を破線に改変している記号があります。
- 点字や漢字構成記述文字、キーボードショートカット、製図記号などを少し追加しています。
- Nerd Fonts は他の素材フォントとのバランスをとるために、一部を除いてサイズを調整しています。
- また Nerd Fonts には、Ver.3.3.0 から [Fira Code](https://github.com/tonsky/FiraCode) 由来の[プログレスバー](https://github.com/tonsky/FiraCode/blob/master/extras/progress.png)のグリフが加わっていますが、独自に製作したグリフに置き換えています。

### 機能的なものについて

- IVS を利用した漢字の異体字表示に対応しています。
- ccmp によるアイヌ語カナ表記に対応しています。
- vert のみですが、縦書き表示に対応しています。
- calt を利用して、等幅のままでラテン文字 (一部除く) の文字間隔を調整するようにしています。
- 同じく calt を利用して整数に桁区切りマークを表示させています。また桁区切り表示版は小数が少し小さく表示されます。
- 桁区切りマークは、上の表示が4桁区切り (36桁まで)、下の表示が3桁区切り (39桁まで) です。4桁区切りは0と1が続いた時のみ表示されます。
- 一部のバージョンに限りますが、各 ss を有効にすることで機能や見た目をカスタマイズすることができます。
- 記号を置き換えるタイプのリガチャには対応していません。
- 素材元のフォントにあった GSUB、GPOS のフィーチャは大幅に削ってあります。

### Loose (文字間隔ゆるい) 版について

- Cyroit は全角幅の値を1024に設定してあります。Loose 版は半角幅を半分の512ではなく、576に設定しました。
- 全角幅と半角幅の最小公倍数は9216になるため、理論上は全角9文字と半角16文字でちょうど同じ幅になります。
- 実際は環境や文字の大きさ等の条件によって誤差が生じ、表示がずれることがあります。
- 拡がった文字間隔に合わせて半角英数字の大きさや縦横比を調整しています。

## 収録フォントの違い

見た目が少し違うだけなのに種類を増やしたため、無駄にファイルサイズが大きくなってしまい大変申しわけございません。  
それぞれにレギュラー、オブリーク、ボールド、ボールドオブリークの書体が含まれています。  
Loose 版は名称が 「CyroitLoose...」 になります。

| 名称      | サンプル                                                 | 説明                                                                                                                    |
| --------- | -------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Cyroit    | <img alt="Normal" src="./images/Normal.png" width="266"> | 通常版。スタイルセット対応。<br> 内容については後述。                                                                   |
| Cyroit EH | <img alt="EH" src="./images/EH.png" width="266">         | 絵文字減らした版。スタイルセット対応。別の絵文字フォントとの併用推奨。<br>(サンプルの㊙は Apple Color Emoji のものです) |
| Cyroit BS | <img alt="BS" src="./images/BS.png" width="266">         | 基本版。Ver.1.x.x までの通常版。<br> 全角スペースを可視化しています。                                                   |
| Cyroit SP | <img alt="SP" src="./images/SP.png" width="266">         | スペシャルスペース版。<br> 半角スペース、ノーブレークスペースや em スペース等も可視化したバージョン。                   |
| Cyroit DG | <img alt="DG" src="./images/DG.png" width="266">         | 桁区切り表示版。<br> たくさん並んだ数字とにらめっこする時間を短縮できます。                                             |
| Cyroit FX | <img alt="TS" src="./images/FX.png" width="266">         | 文字間隔固定版。calt と相性が悪いソフト用。<br> また他のバージョンよりも軽快に動作します。                              |
| Cyroit HB | <img alt="HB" src="./images/HB.png" width="266">         | 平凡版。全てのスペースが不可視でグリフ改変も抑えたバージョン。<br> プリントアウト用にどうぞ。                           |
| Cyroit TM | <img alt="TM" src="./images/TM.png" width="266">         | ターミナル対応版。<br>中立・曖昧幅の文字を半角にしたバージョン。                                                        |

### 通常版、絵文字減らした版のスタイルセット、異体字について

設定方法については、[Fira Code の説明](https://github.com/tonsky/FiraCode/wiki/How-to-enable-stylistic-sets)が分かりやすいと思います。

| タグ名 | サンプル                                             | 内容                                                                                                                   |
| ------ | ---------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| ss01   | <img alt="ss01" src="./images/ss01.png" width="266"> | 全角スペース可視化                                                                                                     |
| ss02   | <img alt="ss02" src="./images/ss02.png" width="266"> | 半角スペース、ノーブレークスペース可視化                                                                               |
| ss03   | <img alt="ss03" src="./images/ss03.png" width="266"> | 3桁区切りマーク表示                                                                                                    |
| ss04   | <img alt="ss04" src="./images/ss04.png" width="266"> | 4桁区切りマーク表示                                                                                                    |
| ss05   | <img alt="ss05" src="./images/ss05.png" width="266"> | 小数小文字化                                                                                                           |
| ss06   | <img alt="ss06" src="./images/ss06.png" width="266"> | 全角・半角形の下線、点字の外枠消去                                                                                     |
| ss07   | <img alt="ss07" src="./images/ss07.png" width="266"> | 識別性向上グリフ無効                                                                                                   |
| ss08   | <img alt="ss08" src="./images/ss08.png" width="266"> | DQVZ のグリフ変更                                                                                                      |
| ss09   | <img alt="ss09" src="./images/ss09.png" width="266"> | JIS に含まれる罫線を全角化、矢印を細線化<br> (環境によって全角にならないことがあります)                                |
| ss10   | <img alt="ss10" src="./images/ss10.png" width="266"> | 0のスラッシュ消去                                                                                                      |
| ss11   | <img alt="ss11" src="./images/ss11.png" width="266"> | 全角、半角以外のスペース可視化<br> (環境によって可視化されないことがあります)                                          |
| ss12   | <img alt="ss12" src="./images/ss12.png" width="266"> | ファイル名に使われがちな曖昧幅の文字を半角化<br> (環境によって半角にならないことがあります)                            |
| ss13   | <img alt="ss13" src="./images/ss13.png" width="266"> | バックスラッシュ細線化<br> (2つ並んだ場合、右側は通常の太さになります)                                                 |
| ss14   | <img alt="ss14" src="./images/ss14.png" width="266"> | 2つ並んだイコールを太字化                                                                                              |
| ss15   | <img alt="ss15" src="./images/ss15.png" width="266"> | 2つ以上並んだ半角スペース可視化<br> (ss02が優先されます)                                                               |
| ss16   | <img alt="ss16" src="./images/ss16.png" width="266"> | 基本ラテン文字と形が似ているギリシア文字、キリル文字や<br>マイナスサイン、フィギュアダッシュ、ハイフンに判別マーク表示 |
| ss17   | <img alt="ss17" src="./images/ss17.png" width="266"> | 大文字とほぼ同じ形状の小文字に判別マーク表示<br> (基本ラテン文字のみ)                                                  |
| ss18   | <img alt="ss18" src="./images/ss18.png" width="266"> | アロー演算子とパイプライン演算子にリガチャ適用                                                                         |
| ss20   | <img alt="ss20" src="./images/ss20.png" width="266"> | ドット0に置き換え<br> (ss10が優先されます)                                                                             |

cv タグを有効にすることでより細かく見た目をカスタマイズできます。

<img alt="ScreenShot" src="./images/SS_8.png" width="516">

## ライセンス

- フォント : [SIL Open Font License 1.1](https://github.com/omonomo/Cyroit/blob/main/build/Cyroit/OFL.txt)
- スクリプト : [The MIT License](https://github.com/omonomo/Cyroit/blob/main/LICENSE.txt)

素材元のフォントやスクリプトはライセンスが異なる場合があります。

## 生成スクリプトの使い方

### ビルド環境

Cyroit は以下の環境でビルドできることを確認しています。

- macOS Golden Gate 27.2
- GNU bash, version 5.3.20(1)-release (aarch64-apple-darwin25.6.0)
- Python 3.14.8
- FontForge 20251009
- FontTools 4.68.0
- SkiaPathOps 0.9.2

または上記 macOS 上にて

- Docker Desktop 4.97.0 (Engine 29.9.2, Compose v5.6.1)
  - Ubuntu 26.04 LTS
  - GNU bash, version 5.3.9(1)-release (aarch64-unknown-linux-gnu)
  - Python 3.14.4
  - FontForge 20230101
  - FontTooles 4.68.0
  - SkiaPathOps 0.9.2

### 基本的な使い方

#### 1. [Docker (および Docker Compose)](https://www.docker.com) を使用する場合

スクリプトのある場所をカレントディレクトリにして

```
docker compose run --rm font ./run_ff_ttx.sh -F S
```

異常なく完了した場合、直下の `build` フォルダに通常版のフォントが保存されます。

- Docker 内に「fontcaches」「karningcaches」という名前を含むボリュームが作成されますのでご注意ください。
- 「fontcaches」「karningcaches」には、コマンドを複数回実行する際にビルド時間を短縮するためのキャッシュファイルが保存されます。
- ソースコードに変更があった場合は先に `docker compose build` を実行してください。

#### 2. Docker を使用しない場合

あらかじめパッケージマネージャ等を利用して [FontForge](https://fontforge.org/en-US/) と [FontTools](https://github.com/fonttools/fonttools) CLI をインストールし、使える状態にしておいてください。  
また [FontTools](https://github.com/fonttools/fonttools)、[SkiaPathOps](https://github.com/fonttools/skia-pathops) パッケージをインストールした Python 実行環境を用意してください。

スクリプトのある場所をカレントディレクトリにして

```
./run_ff_ttx.sh -F S
```

異常なく完了した場合、直下の `build` フォルダに通常版のフォントが保存されます。

### 各スクリプトの説明

Cyroit の生成には、主に5つの Shell スクリプトと1つの Python スクリプト、2つの設定ファイルを使用します。

#### 1. `run_ff_ttx.sh`

一連の処理を自動化します。全スクリプトの中のリーダーです。  
`-F` オプションを付けずに生成したフォントは、表示確認用の未完成品になります。  
パラメータとして引数に font_generator のオプション (`hVxXfNn` 以外) をハイフン無しで羅列することにより、生成フォントをカスタマイズすることができます。

(例) 接尾語に「NoNF」を付けて、Nerd Fonts 抜きの基本版 (完成品) を生成する場合

```
./run_ff_ttx.sh -F -n "NoNF" zytse
```

- オプション  
  `-h` ヘルプを表示します。  
  `-x` スクリプトと同じフォルダにあるフォントと一時作成ファイルの削除のみ行って終了します。  
  `-X` スクリプトと同じフォルダにあるフォントと一時作成ファイル、保存してあるキャッシュファイルの削除のみ行って終了します。  
  `-l` 一時作成ファイルを残したままにします。`-d` `-C` `-p` の場合、`-l` に関係なく一時作成ファイルを残します。  
  `-N string` フォントファミリー名を _string_ にします。省略すると「Cyroit」になります。  
  `-n string` フォントファミリー名の接尾語 (「BS」や「SP」の部分) を _string_ にします。  
  `-w` 生成フォントを Loose 版にします。  
  `-k` calt 作成時にカーニング以外の設定 (桁区切り、記号の移動) のみ作成します。  
  &emsp; &emsp; 生成されるフォントは文字間隔を調整しませんが、動作が軽くなります。  
  `-r` cmap や calt 用のテーブルファイルがすでに存在していた場合、作り直さずにそのファイルを使用します。  
  `-d` 下書きモード。時間のかかる処理を飛ばします。改変したグリフの確認用です。  
  &emsp; &emsp; フォント情報を書き換える前に終了します。パラメータ無しの場合 `ldoP` を有効にしたフォントを生成します。  
  `-C` calt を設定する直前で処理を終了します。パラメータ無しの場合 `lSeo` を有効にしたフォントを生成します。  
  `-p` `-C` オプションの続きから実行します。元のフォントを残すので、調整を繰り返す時に重宝します。  
  &emsp; &emsp;カーニング設定は基本ラテン文字限定になります。フォントは合成済みのため、パラメータの内容は意味を成しません。  
  `-F` 完成品を生成します。時間がかかりますので気長にお待ちください。完成したフォントは `build` フォルダに保存されます。  
  &emsp; &emsp;カーニング設定はラテン文字拡張 A までになります。  
  &emsp; &emsp;・パラメータ有りの場合、パラメータに応じたフォントのみ生成します。  
  &emsp; &emsp;・パラメータ無し、`-n` 有りの場合、スタイルセットに対応した (`S` を有効にした) フォントのみ生成します。  
  &emsp; &emsp;・パラメータ無し、`-n` 無しの場合、デフォルトの全てのバージョンから絵文字減らした版、ターミナル対応版以外を生成します。  
  `オプション無し`  
  &emsp; &emsp;カーニング設定は基本ラテン文字限定になります。パラメータ無しの場合 `lo` を有効にしたフォントを生成します。

#### 2. `font_generator.sh`

通常、直接実行する必要はありません。  
FontForge のスクリプト機能を利用してフォントの合成とグリフの改変を行います。  
オプションを指定することでフォントの見た目や機能を変更することができます。  
オプションの最後に素材にするフォントのファイル名を指定する必要がありますが、基本的に `auto` で問題ありません。  
スクリプト内で clean_points.py を実行します。  
合成したフォントを完成させるには、table_modificator を実行してフォント情報を書き換える必要があります。  
合成途中のフォントファイルはキャッシュされます。font_generator.sh、settings.txt 、clean_points.py、exclusions.txt を更新した場合は始めから作り直します。

(例) 下書きモードで平凡版を生成する場合

```
./font_generator.sh -dZzyubts auto
```

- オプション  
  `-h` ヘルプを表示します。  
  `-V` 生成するフォントのバージョンナンバーを表示します。`settings.txt` の内容を参照します。  
  `-x` スクリプトと同じフォルダにある一時作成ファイルの削除のみ行って終了します。  
  `-X` スクリプトと同じフォルダにある一時作成ファイルとキャッシュファイルの削除のみ行って終了します。  
  `-f /path/to/fontforge` _/path/to/fontforge_ に存在する FontForge を使用します。  
  `-v` 合成時の経過を詳しく表示します。  
  `-l` 一時作成ファイルを残したままにします。  
  `-N string` フォントファミリー名を _string_ にします。省略すると「Cyroit」になります。  
  `-n string` フォントファミリー名の接尾語 (「BS」や「SP」の部分) を _string_ にします。  
  `-w` 合成フォントを Loose 版にします。  
  `-a` 中立・曖昧な幅の文字を半角にします。  
  `-Z` 全角スペースを可視化しません。  
  `-z` 半角スペースを可視化しません。  
  `-y` その他のスペースを可視化しません。ノーブレークスペース (U+00A0) を不可視にする場合は `-xy` を指定してください。  
  `-u` 全角・半角形に下線を付けません。また点字に外枠を付けません。  
  `-b` 識別性を向上させるためのグリフ改変をしません。  
  `-t` D Q V Z のグリフを変更 (ストローク等を追加) しません。  
  `-s` 桁区切りマークを表示させません。  
  `-O` 数字の0にスラッシュを付けません。  
  `-Q` 数字の0をドットタイプにします。  
  `-c` calt に対応させません。文字間隔を調整しないフォントになります。`-s` も有効にしたことになります。  
  `-e` Nerd Fonts を追加しません。また Nerd Fonts を利用して作成・改変されたグリフも追加されません。  
  `-o` オブリーク体を生成しません。  
  `-j` 絵文字のグリフを減らします。  
  `-S` ss 対応のフォントにします。自動的に `-Zzyts` が有効、`-ubOQc` が無効になります。  
  `-d` 下書きモードで合成します。時間のかかる処理を飛ばしますが、完成品と見た目が少し異なる文字があります。  
  &emsp; &emsp;`-o` も有効になります。改変したグリフの確認用です。  
  `-P` font_generator は一旦全ての機能を実装した後にオプションに従って機能を削っていきますが、その直前で処理を終了します。  
  &emsp; &emsp;そのため一部のオプションは指定しても有効になりません。合成フォントの拡張子は `.nopatch.ttf` になります。  
  `-p` `-P` オプションの続きから実行します。

#### 3. `table_modificator.sh`

通常、直接実行する必要はありません。  
font_generator で合成したフォントの情報を FontTools の ttx コマンドを使用して書き換えます。  
またカーニングや桁区切り表示等の設定ファイルを作成して登録します。  
とりあえずオプション無し、もしくは `-o` のみ付けて実行すれば必要な情報を書き換えてフォントを完成させてくれます。  
`-r` を付けていないか必要なテーブルファイルが存在しない場合、スクリプト内で uvs_table_maker と calt_table_maker を実行します。

- オプション  
  `-h` ヘルプを表示します。  
  `-x` スクリプトと同じフォルダにある一時作成ファイルの削除のみ行って終了します。  
  `-l` 一時作成ファイルを残したままにします。  
  `-N string` ファミリー名が _string_ のフォントを処理します。省略すると「Cyroit」になります。  
  `-k` calt 作成時にカーニング以外の設定 (桁区切り、記号の移動) のみ作成します。  
  `-b` calt 作成時のカーニング設定を基本ラテン文字に限定します。表示確認用です。  
  `-o` カーニング作成時になんちゃって最適化処理を実行します。重複している設定を削除することで生成フォントを心持ち軽量化させます。  
  `-r` cmap や calt 用のテーブルファイルがすでに存在していた場合、作り直さずにそのファイルを使用します。  
  `-m` cmap を書き換えません。  
  `-g` GSUB (calt を含む) を書き換えません。  
  `-t` その他のテーブル (head、OS/2、post、hhea、htmx) を書き換えません。  
  `-C` calt を書き換える直前で処理を終了します。  
  `-p` `-C` オプションの続きから実行します。

#### 4. `uvs_table_maker.sh`

通常、直接実行する必要はありません。  
フォント合成時に失われた IVS 関連の cmap テーブルを作り直します。  
作成したデータは table_modificator で使用します。

- オプション  
  `-h` ヘルプを表示します。  
  `-x` スクリプトと同じフォルダにある一時作成ファイルの削除のみ行って終了します。  
  `-l` 一時作成ファイルを残したままにします。  
  `-N string` 名前が _string_-Regular のフォントに対するテーブルを作成します。  
  &emsp; &emsp;省略すると「Cyroit-Regular」が対象になります。

#### 5. `calt_table_maker.sh`

通常、直接実行する必要はありません。  
calt テーブル (前後の文字によってグリフ置換を行う設定) を作成します。作成したデータは table_modificator で使用します。  
作成したファイルはキャッシュされます。calt_table_maker.sh を更新した場合やフォントのグリフ数の変更があるとテーブルを作り直します。

- オプション  
  `-h` ヘルプを表示します。  
  `-x` スクリプトと同じフォルダにある一時作成ファイルの削除のみ行って終了します。  
  `-X` スクリプトと同じフォルダにある一時作成ファイルとキャッシュファイルの削除のみ行って終了します。  
  `-l` 一時作成ファイルを残したままにします。  
  `-n number` calt で置換する先頭のグリフ (左に動いた A になります) を示す番号に _number_ を指定します。  
  &emsp; &emsp;先に uvs_table_maker を実行し、`gsubList.txt` が生成されていれば省略しても問題ありません。  
  `-k` カーニング以外の設定 (桁区切り、記号の移動) のみ作成します。  
  `-b` カーニング設定を基本ラテン文字に限定します。表示確認用です。  
  `-O` カーニング設定作成時に、全ての設定についてなんちゃって最適化処理を実行します。  
  &emsp; &emsp;重複している設定を削除することで生成フォントを心持ち軽量化させます。  
  `-o` カーニング設定作成時に、任意の設定 (ソースコードにて指定) に限りなんちゃって最適化処理を実行します。  
  &emsp; &emsp;最適化の効果がない設定をスキップするため、ビルド時間が若干短縮されます。

#### 6. `clean_points.py`

通常、直接実行する必要はありません。  
輪郭線上にある不要な点を削除します。またオプションを有効にすることで、グリフ加工時に意図せず発生した亀裂やヒゲ状の輪郭線を削除します。

- オプション  
  `--tol number` 削除しても問題ないと判断する直線上の中間点の許容値を _number_ に指定します (初期値 0.0ユニット)。  
  &emsp; &emsp;0より大きくすると削除する点が増えますがグリフ形状が変化します。  
  `--allow-half` 削除しても問題ないと判断する曲線上の中間点の許容値を緩めます。  
  &emsp; &emsp;有効にすると削除する点が増えますがグリフ形状が変化します。  

  `--spikes` ヒゲ状の細い輪郭線を削除します。下記条件を全て満たした輪郭線を削除対象とします。  
  `--spike-width number` ヒゲの平均幅が _number_ 以下 (初期値 1.0ユニット)。  
  `--spike-max-width number` ヒゲの最大幅が _number_ 以下 (初期値 3.0ユニット)。  
  `--spike-join number` ヒゲの根元となる2点の距離が _number_ 以下 (初期値 32.0ユニット)。  
  `spike-min-reach number` ヒゲの長さが _number_ 以上 (初期値 8.0ユニット)。  

  `--fix-cracks` 亀裂状の細い輪郭線を削除します。輪郭線に近接した点が原因であるため、それを輪郭線に吸着させて削除します。  
  `--crack-snap number` グリフの各輪郭線からの距離が _number_ 以下であれば近接点とします (初期値 1.0ユニット)。  

  `--force` GPOS のアンカーや GDEF の合字キャレットが点番号を参照していても処理を続けます。  
  &emsp; &emsp;強制的に処理した場合、点番号がずれてグリフが崩れる可能性があります。  
  `-v` `--verbose` 処理内容を詳しく表示します。  
  `--report filename` ヒゲや亀裂を削除した文字の一覧をファイル名 _filename_ に出力します。  

#### 7. `exclusions.txt`

clean_points.py の処理対象から除外するグリフのコードポイント、またはグリフ名を記述します。

#### 8. `settings.txt`

生成フォントのバージョン番号やラテン文字の拡大・縮小率、カーニングの移動量などが記述されています。  
テキストを変更することで、スクリプトを直接編集せずに一部の設定を調整することができます。

## メモ

- 使用するソフトウェアによって縦書きや異体字、桁区切りマークが正しく表示されない、また文字間隔が調整されないことがあります。
- 「前後関係に依存する字形」や「リガチャ」などの設定項目がある場合、それを有効にすることで桁区切りマークや文字間隔調整機能が働く場合があります。
- 一部グリフに不統一なところがありますが、複数のフォントを合成しているためであり、仕様となります。
- 行間を広めにとっています。ダイアクリティカルマークがたくさん付いた文字もきちんと表示させるためです。
- メイン表示に文字間隔調整機能付きのフォントを指定すると、動作がもっさりになってしまうソフトウェアがあります。その場合は文字間隔固定版をお試しください。
- Loose 版は半角幅が全角の1/2ではありませんが、属性は等幅フォントとしています。使用される方にとってはそのほうが分かりやすいと判断したためです。
- スクリプト実行時、ttx にて「Attempting to fix OTLOffsetOverflowError…」という警告が出る場合がありますが、生成フォントに影響は無いと認識しております。

## リンク

- [GitHub リリースページ](https://github.com/omonomo/Cyroit/releases): 過去のバージョンや更新履歴はこちらをご参照ください。
- [全角英数や半角カナが判別しやすい、文字間隔調整機能付き等幅フォント「Meroit」](https://omonomo.github.io/Meroit/): 一つ下の妹さんフォントです。
- [全角英数や半角カナが判別しやすい、文字間隔調整機能付き等幅フォント「Jeroit」](https://omonomo.github.io/Jeroit/): 三番目の妹さんフォントです。
- [全角英数や半角カナが判別しやすい、文字間隔調整機能付き等幅フォント「Ubroit」](https://omonomo.github.io/Ubroit/): 四番目の妹さんフォントです。
- [全角英数や半角カナが判別しやすい、文字間隔調整機能付き等幅フォント「Soroit」](https://omonomo.github.io/Soroit/): 五番目の妹さんフォントです。
- [全角英数や半角カナが判別しやすい、文字間隔調整機能付き等幅フォント「Roroit」](https://omonomo.github.io/Roroit/): 六番目の妹さんフォントです。
- [全角英数や半角カナが判別しやすい、文字間隔調整機能付き等幅フォント「Viroit」](https://omonomo.github.io/Viroit/): 七番目の妹さんフォントです。
- [全角英数や半角カナが判別しやすい、文字間隔調整機能付き等幅フォント「Idroit」](https://omonomo.github.io/Idroit/): 八番目の妹さんフォントです。
- [全角英数や半角カナが判別しやすいプロポーショナルフォント「Awroit」](https://omonomo.github.io/Awroit/): 末っ子の妹さんフォントです。
- [日本語フォント開発用途化計画](https://github.com/omonomo/JPMonoFonts): Google Fonts で配布中の日本語フォントを開発用途向けにカスタマイズ。
- [TwemojiTT](https://github.com/omonomo/TwemojiTT): CJK等幅フォント用にサイズ調整したカラー絵文字フォント (Twemoji) です。
- [NCemojiTT](https://github.com/omonomo/NCemojiTT): CJK等幅フォント用にサイズ調整したカラー絵文字フォント (Noto Color Emoji) です。
