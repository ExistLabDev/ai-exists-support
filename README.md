# AI.exists のサポートと規約

Google Play が求める 2 枚（サポート・プライバシーポリシー）と利用規約を置く場所。
**アプリのソースは別のリポジトリ**（非公開）で、ここには HTML になる文書しか
置かない。この置き場は、本体リポジトリ（RockmanEXE）の `support-site/`。
本体の git には入れず（`.gitignore`）、ここだけが別の git リポジトリ。

```
index.md        入り口
support-ja.md   サポート        日本語
support-en.md   Support         英語
privacy-ja.md   プライバシー     日本語
privacy-en.md   Privacy Policy  英語
terms-ja.md     利用規約         日本語
terms-en.md     Terms of Use    英語
```

## 直すときは

**利用規約（terms-ja.md・terms-en.md）の正本は、アプリの中の全文**
（本体リポジトリの `src/companion/ui/shell/terms/terms-ja.md`・`terms-en.md`）。
ここだけ直すと、アプリの画面から読める全文と食い違う。**元を直してから写すこと。**
写すときに変えてよいのは、お問い合わせの Issues の URL の 1 行だけ（公開の URL は
今は変えない、というユーザーの決定。2026-12-06）。
2026-12-30に、お問い合わせの行をメールに替えた。アプリの中の全文も同じ文に替えること。

**プライバシーポリシー・サポートの本文の出所は、アプリのコードと突き合わせた記録。**
主張ごとの根拠は、スマートフォンの AndroidManifest.xml の権限、PC の通信を止める
`page-scheme.ts` と、外へ出る口（`web-search.ts`・`move-net.ts`・`move-find.ts`）にある。
アプリの権限や通信が変わったら、ここも同じ変更で直すこと。

## 連絡はメールで

ユーザーからの連絡は support@existlab.net で受ける（2026-12-30 ユーザー決定）。GitHub の Issues では受けない。
