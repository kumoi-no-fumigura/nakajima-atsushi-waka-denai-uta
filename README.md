# 和歌でない歌（わかでないうた）

雲居の文庫（くもゐのふみぐら）の一作品です。著作権の保護期間が満了した刊本から起こした本文を、誰でも読み・使い・直せるように置いています。

**サイトで読む：[和歌でない歌（雲居の文庫（くもゐのふみぐら））](https://informanellica.com/kumoi-no-fumigura/read.html?work=nakajima-atsushi-waka-denai-uta)**（訳との対訳、修正案の送信ができます）

| | |
|---|---|
| 分類 | 近代歌集 |
| 分量 | 111段落・2,896字 |
| 状態 | 下校正済み |

## 底本

- [中島敦全集第二卷](https://www.aozora.gr.jp/cards/000119/card43043.html)（入力: 川向直樹、校正: 小林繁雄、門田裕志・青空文庫・筑摩書房・1976年）

底本は上の URL のテキストです。

## 本文の作り方

人が入力・校正したテキスト（パブリックドメイン）を取り込み、プログラムで歌ごと（詞書・作者・左注を分けて）に段落に分けました。振り仮名は本文から外し、JSON の ruby に残しています。それ以外は手を加えていません。

## ファイル

| パス | 中身 |
|---|---|
| `honbun/` | 本文。1 行が 1 首で、`段落ID<TAB>番号<TAB>詞書<TAB>作者<TAB>歌<TAB>左注` の形です。番号は、この作品の中での歌の通し番号（1 から。序などの歌でない段落は空）です。50段落ごとにファイルを分けています（3ファイル）。 |
| `yaku/` | 現代語訳。1 行が 1 段落（歌集は 1 首）で、`段落ID<TAB>訳<TAB>出典` の形です。出典の欄が空の訳は、このプロジェクトで作ったものです（AI を使っています）。本文と同じファイル分けです。 |
| `nakajima-atsushi-waka-denai-uta.json` | 本文・底本・作品の説明・作中歌のデータをまとめた JSON（訳は入れず、`yaku/` だけに置いています）。 |

段落ID（例: `nakajima-atsushi-waka-denai-uta-000001`）は、本文を直しても変わりません。

## 誤りを見つけたら

訳の誤りや、もっとよい訳は、[「訳の誤り」の Issue](https://github.com/kumoi-no-fumigura/nakajima-atsushi-waka-denai-uta/issues/new?template=yaku.yml) か、`yaku/` の該当行を直した Pull Request で知らせてください。


- **Issue で知らせる**：[「本文の誤り」の Issue を作る](https://github.com/kumoi-no-fumigura/nakajima-atsushi-waka-denai-uta/issues/new?template=teisei.yml)。段落ID・いまの本文・直した本文・根拠を書いてください。
- **直接直す**：`honbun/` の該当行を直して Pull Request を送ってください。段落IDと行の順番は変えないでください。

受け取った修正は、底本と照らして確かめてから取り込みます。

## ライセンス

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/deed.ja)。自由に使えます。出典として「雲居の文庫（くもゐのふみぐら）」と、底本の刊本を書いてもらえると助かります。
