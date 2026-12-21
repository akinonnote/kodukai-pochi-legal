---
title: プライバシーポリシー
---

<style>
:root {
  --pochi-ink: #514d47;
  --pochi-muted: #817a70;
  --pochi-paper: #fbfaf7;
  --pochi-line: #e9e3d9;
  --pochi-accent: #c9b98f;
  --pochi-accent-deep: #89764f;
}
html, body {
  min-height: 100%;
  background: var(--pochi-paper) !important;
}
body {
  color: var(--pochi-ink);
  font-family: -apple-system, BlinkMacSystemFont, "Hiragino Kaku Gothic ProN", "Noto Sans JP", Meiryo, sans-serif;
  line-height: 1.9;
}
header, .page-header, .project-name, .page-header h1, .page-header h2 {
  display: none !important;
}
.main-content {
  box-sizing: border-box;
  max-width: 820px !important;
  margin: 42px auto !important;
  padding: clamp(28px, 5vw, 58px) clamp(22px, 6vw, 68px) !important;
  background: #fff !important;
  border: 1px solid var(--pochi-line);
  border-radius: 26px;
  box-shadow: 0 12px 36px rgba(81, 77, 71, .055);
  color: var(--pochi-ink);
  font-size: 15px !important;
  line-height: 1.95 !important;
}
.main-content::before {
  content: "こづかいポチ  ·  INFORMATION";
  display: inline-block;
  margin: 0 0 22px;
  color: var(--pochi-accent-deep);
  font-size: 11px;
  font-weight: 700;
  letter-spacing: .12em;
}
.main-content h1 {
  margin: 0 0 38px !important;
  padding: 0 0 24px !important;
  border: 0 !important;
  border-bottom: 1px solid var(--pochi-line) !important;
  color: var(--pochi-ink);
  font-size: clamp(24px, 4vw, 29px) !important;
  font-weight: 700;
  letter-spacing: .025em;
  line-height: 1.5;
}
.main-content h2 {
  margin: 42px 0 17px !important;
  padding: 11px 16px !important;
  border: 1px solid #eee8dc !important;
  border-left: 4px solid var(--pochi-accent) !important;
  border-radius: 0 12px 12px 0;
  background: #fbf9f4;
  color: #625b51;
  font-size: 17px !important;
  font-weight: 700;
  line-height: 1.65;
}
.main-content h3 {
  margin: 28px 0 10px !important;
  color: #625b51;
  font-size: 15px !important;
  font-weight: 700;
}
.main-content p, .main-content li {
  color: #625d55;
  font-size: 14px !important;
  line-height: 1.95;
}
.main-content p { margin: 0 0 17px; }
.main-content ul, .main-content ol { padding-left: 1.5em; }
.main-content li { margin: 6px 0; padding-left: .15em; }
.main-content a, .main-content a:visited {
  color: var(--pochi-accent-deep) !important;
  text-decoration-color: #cfc2a8 !important;
  text-underline-offset: 3px;
}
.main-content a:hover { color: #6e5b38 !important; }
.main-content hr {
  height: 1px;
  margin: 34px 0;
  background: var(--pochi-line);
  border: 0;
}
.main-content strong { color: var(--pochi-ink); }
@media (max-width: 600px) {
  .main-content {
    margin: 16px 12px !important;
    padding: 26px 20px 32px !important;
    border-radius: 20px;
    font-size: 14px !important;
  }
  .main-content::before { margin-bottom: 18px; font-size: 10px; }
  .main-content h1 {
    margin-bottom: 30px !important;
    padding-bottom: 19px !important;
    font-size: 23px !important;
  }
  .main-content h2 {
    margin-top: 34px !important;
    padding: 10px 12px !important;
    font-size: 16px !important;
  }
  .main-content h3 { font-size: 14px !important; }
  .main-content p, .main-content li { font-size: 13px !important; }
}
</style>

# プライバシーポリシー

「こづかいポチ」（以下「本アプリ」）は、お子さまのお小遣いを記録するためのアプリです。本アプリにおける情報の取り扱いは、以下のとおりです。

## １．保存する情報

本アプリは、次の情報をお使いの端末の中にだけ保存します。

- 子どもの名前、アイコン、テーマカラー
- お小遣いの記録（日付、タイトル、金額）、精算の状態
- 通知の設定、購入の状態

## ２．開発者が受け取る情報

開発者は、上記の情報を受け取りません。本アプリは、保存した情報（子どもの名前や記録など）を開発者のサーバーや第三者へ送信しません。

本アプリは、次の Google の Firebase を使います。

- クラッシュレポート：アプリが異常終了したときに、エラーの内容、アプリのバージョン、OSの種類などを Google に送ります。お子さまの名前、金額、記録の内容は送りません。
- アナリティクス：画面の表示（ホーム・お小遣い管理・カレンダー）と、記録の追加・精算・バックアップ・復元・プレミアムの購入などの操作を、決めた名前だけで Google に送ります。金額、名前、記録の内容は送りません。
- 設定の取得（Remote Config）：強制アップデートの案内とお知らせの内容を、Google から取得します。取得の際に、アプリのバージョンやOSなどが Google に届きます。お子さまの名前や記録は送りません。

これらの送信では、端末を区別するための識別子（Firebase が自動で作るもの）、アプリのバージョン、OSなどが Google に届きます。開発者は、これらを個人を特定するために使いません。

## ３．情報の利用目的

保存した情報は、端末の中で記録の表示、精算、通知のためにだけ使います。

## ４．バックアップと復元

「バックアップ」で書き出したファイルは、保存先をご自身で選んで保存されます。ファイルの保管と管理は、ご自身の責任でお願いします。「復元」で読み込んだ情報は、端末の中の子どもの情報や記録を置き換えます。ただし、プレミアムの購入状態は置き換えません。購入の状態は、「購入復元」で確認します。

## ５．通知

未精算の記録がある場合にお知らせするため、端末の通知の許可を使います。通知の内容は端末の中で作られます。通知は、設定からいつでも変更できます。

## ６．購入

追加機能（プレミアム）の購入と購入の復元は、Apple（App Store）が処理します。開発者は、クレジットカード情報などの支払い情報を受け取りません。

## ７．広告・分析・クラッシュレポート

本アプリは、広告には利用していません。分析（アナリティクス）とクラッシュレポートには、上記「２．開発者が受け取る情報」の Firebase を使います。

## ８．お子さまの情報について

本アプリには、お子さまの名前などを入力します。これらの情報は、端末の中にだけ保存されます。保護者の方の管理のもとでご利用ください。

## ９．情報の削除

本アプリを削除すると、本アプリが端末の中に保存した情報は削除されます。ただし、「バックアップ」で書き出したファイルや、端末のバックアップ（OSの機能によるもの）は、本アプリを削除しても消えるとは限りません。これらの扱いは、ご自身で管理してください。削除の前に、必要な記録はバックアップをお取りください。

## １０．ポリシーの変更

この内容は、必要に応じて変更することがあります。変更した場合は、本アプリ内または本ページでお知らせします。

## １１．問い合わせ先

akinonnote@gmail.com

---

制定日：2026年11月29日

運営者：Akino
