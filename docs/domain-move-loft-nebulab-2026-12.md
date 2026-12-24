# nrt-loft.jp → loft.nebulab.jp への引っ越し（2026-12-24 経営会議）

決定と理由は `~/company/meetings/2026-12-24.md`。nrt-loft.jp（.jp、年 3,344円、期限 2027-01-31）を手放し、nebulab.jp のサブドメインに移す。サイトの作りは変えない。

## 順番（この順で。前の段が済んでから次へ）

| # | 誰 | やること | 確かめ方 |
|---|---|---|---|
| 0 | 社長 | hello@nrt-loft.jp など nrt-loft.jp のメールで登録しているサービスを洗い出し、要るものは nebulab.jp のアドレス（または個人のアドレス）に変える | 洗い出した一覧を Claude に伝える |
| 1 | 社長 | ムームードメインのコントロールパネル →「ムームーDNS」→ nebulab.jp の設定に、サブドメイン `loft`・種別 `CNAME`・内容 `cname.vercel-dns.com.` を足す（Vercel がほかの値を示したらそちら） | `dig +short loft.nebulab.jp` で Vercel の値が返る |
| 2 | 社長 | Vercel → nrt-loft のプロジェクト → Settings → Domains → `loft.nebulab.jp` を Add | Vercel の画面で Valid Configuration |
| 3 | Claude→社長 | この PR（SITE_URL を https://loft.nebulab.jp に）をマージ | canonical・サイトマップ・OGP が loft.nebulab.jp になる |
| 4 | 社長 | Vercel → Domains で `www.nrt-loft.jp` と `nrt-loft.jp` を「Redirect to loft.nebulab.jp（308/301）」に変える | `curl -sI https://www.nrt-loft.jp/learn/start-small` が loft.nebulab.jp の同じパスへ転送 |
| 5 | 社長＋Claude | Search Console に loft.nebulab.jp を登録（nebulab.jp のドメインプロパティがあればそれで足りる）→ 旧プロパティ（www.nrt-loft.jp）の設定 →「アドレス変更」で新しいアドレスを指定 | Search Console に「移転処理中」 |
| 6 | 社長 | 1/25 ごろ、ムームードメインで nrt-loft.jp の自動更新を止める | ドメイン一覧で「自動更新しない」 |

- 利用規約などに書いた hello@nrt-loft.jp は、0 の結果（新しいアドレス）が決まってから直す
- 期限の後は転送も止まる。検索の評価の引き継ぎは 1/31 までの約5週間でできる範囲になる
