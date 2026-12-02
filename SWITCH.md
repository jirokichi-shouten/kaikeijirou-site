# kaikeijirou.com を新しいサイトに切り替える手順

2026-12-02 に調べた内容をもとにした手順。

## 今の状態

- ドメインの登録先とDNS：お名前.com（ネームサーバーは 01〜04.dnsv.jp）
- 登録しているレコード：A `kaikeijirou.com` → `150.60.157.246`（旧サーバー、TTL 3600秒）
- MX（メール）・TXT・www はない。メールには影響しない
- 新しいサイト：https://jirokichi-shouten.github.io/kaikeijirou-site/ （GitHub Actions で公開中）

## 切り替えの前に決めること

- [x] 古いマニュアル：v4（/dcc4_man/）だけ移す（wat 12/02）。v3 と旧版の青色申告は移さない
- [ ] 下書きの内容に OK を出す

## 切り替えの日にすること

1. **（前日まで）TTL を短くする**：お名前.com で A レコードの TTL を 300 にする。切り替えがすぐ広まり、戻すときも早い
2. **DRAFT を外す**：`build.py` の `DRAFT = True` を `False` にして、コミットし、GitHub Desktop で push する
   - 黄色い下書きの帯と noindex が消え、404 ページが本番用のパスになる
3. **GitHub にドメインを登録する**：リポジトリの Settings → Pages → Custom domain に `kaikeijirou.com` を入れて Save する
   - この時点から github.io のアドレスは kaikeijirou.com に転送される
4. **DNS を変える**：お名前.com で A レコード `150.60.157.246` を消し、次の4つを足す
   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`
   - （任意）www も使うなら、CNAME `www` → `jirokichi-shouten.github.io`
5. **https を有効にする**：DNS が広まると、GitHub が証明書を自動で取る（数分〜1時間ほど）。Settings → Pages の「Enforce HTTPS」に印を付ける

## 切り替えたあとに確かめること

- [ ] http://kaikeijirou.com/ と https://kaikeijirou.com/ が新しいサイトになる
- [ ] アプリが案内する `http://kaikeijirou.com/?page_id=636` がお問い合わせ（/contact/）に移る
- [ ] /dcc5_man/・/dc140man/・/dcc4_man/ のマニュアル、/invoice/ の PDF が開く
- [ ] Google Search Console に sitemap.xml（https://kaikeijirou.com/sitemap.xml）を送る

旧サーバーは、新しいサイトが落ち着くまで消さずに残す。何かあれば A レコードを `150.60.157.246` に戻せば元どおりになる。

## 移していないもの（旧サーバーにだけある）

切り替えると、これらは kaikeijirou.com から見えなくなる（wat の判断で移さない、12/02）。

| パス | 中身 |
|---|---|
| /dcc3_man/ | 会計ジロウ法人 v3 の操作マニュアル |
| /dc_man/ | 旧版の会計ジロウ青色申告のマニュアル（別の WordPress、10ページ） |

旧サイトの記事からリンクされている /invoice/ の説明ページ（HTML）は、新しいサイトの /invoice/ のページに置き換えた。PDF は同じ URL で移した。v4 のマニュアル（/dcc4_man/）は旧サーバーの中身をそのまま static/dcc4_man/ に写した。
