---
title: こづかいポチ
---

<style>
  .pochi-site { --ink:#514d47; --muted:#817a70; --paper:#fbfaf7; --line:#e9e3d9; color:var(--ink); font-family:-apple-system,BlinkMacSystemFont,"Hiragino Kaku Gothic ProN","Noto Sans JP",Meiryo,sans-serif; line-height:1.85; }
  .pochi-site * { box-sizing:border-box; }
  .pochi-hero { background:linear-gradient(145deg,#fbf8ef,#f5f0e6); border:1px solid var(--line); border-radius:28px; padding:clamp(28px,6vw,64px) 22px; text-align:center; }
  .pochi-mark { display:block; width:76px; height:76px; margin:0 auto 18px; border-radius:20px; object-fit:cover; box-shadow:0 5px 14px #514d471c; }
  .pochi-hero h1 { font-size:clamp(2rem,6vw,3.1rem); line-height:1.45; margin:8px 0 18px; letter-spacing:.02em; }
  .pochi-hero p { max-width:600px; margin:0 auto; color:var(--muted); }
  .pochi-section { max-width:780px; margin:58px auto; padding:0 8px; }
  .pochi-section h2 { text-align:center; font-size:1.45rem; margin:0 0 12px; }
  .pochi-lead { text-align:center; color:var(--muted); margin:0 auto 28px; }
  .pochi-cards { display:grid; grid-template-columns:repeat(auto-fit,minmax(190px,1fr)); gap:14px; }
  .pochi-card { background:#fff; border:1px solid var(--line); border-radius:18px; padding:20px; }
  .pochi-card .num { display:inline-grid; place-items:center; width:32px; height:32px; border-radius:50%; background:#f7edcf; color:#8b7957; font-weight:700; }
  .pochi-card h3 { font-size:1.04rem; margin:10px 0 5px; }
  .pochi-card p { color:var(--muted); font-size:.92rem; margin:0; }
  .pochi-note { background:var(--paper); border:1px solid var(--line); border-radius:18px; padding:22px; color:var(--muted); font-size:.92rem; }
  .pochi-footer { border-top:1px solid var(--line); margin-top:58px; padding:24px 8px 8px; text-align:center; color:var(--muted); font-size:.88rem; }
  .pochi-links { display:flex; flex-wrap:wrap; justify-content:center; gap:10px 22px; margin-bottom:10px; }
  .pochi-site a { color:#82704e; text-decoration:underline; text-underline-offset:3px; }
</style>

<div class="pochi-site">
  <section class="pochi-hero">
    <img class="pochi-mark" src="https://raw.githubusercontent.com/akinonnote/kodukai_pochi/main/web/icons/Icon-192.png" alt="こづかいポチのアプリアイコン">
    <h1>お手伝いの記録を、<br>もっとかんたんにしませんか。</h1>
    <p>「こづかいポチ」は、子どものお手伝いやお小遣いを、少ないタップで記録できるアプリです。毎日のちょっとした頑張りを、気軽に残していけます。</p>
  </section>

  <section class="pochi-section">
    <h2>こづかいポチで、こんなことができます</h2>
    <p class="pochi-lead">むずかしい操作をしなくても、記録や確認をかんたんに行えます。</p>
    <div class="pochi-cards">
      <article class="pochi-card">
        <span class="num">1</span>
        <h3>タップしてかんたん記録</h3>
        <p>金額ボタンを押すだけで、お手伝いなどの記録を追加できます。</p>
      </article>
      <article class="pochi-card">
        <span class="num">2</span>
        <h3>子どもごとに管理</h3>
        <p>子どもを切り替えながら、それぞれのお小遣いをまとめて確認できます。</p>
      </article>
      <article class="pochi-card">
        <span class="num">3</span>
        <h3>記録を振り返って精算</h3>
        <p>カレンダーや一覧から記録を確認して、たまった金額を精算できます。</p>
      </article>
    </div>
  </section>

  <section class="pochi-section">
    <h2>毎日の「できた」を、気軽に残していきましょう。</h2>
    <p class="pochi-lead">がんばった日も、ちょっとだけお手伝いした日も。<br>家族のお小遣い管理を、気負わず続けられるようにお手伝いします。</p>
    <div class="pochi-note">
      <strong>データの保存について</strong><br>
      子どもの情報やお小遣いの記録は、お使いの端末内に保存されます。大切な記録を残しておくために、アプリのバックアップ機能もご利用ください。詳しくはプライバシーポリシーをご確認ください。
    </div>
  </section>

  <footer class="pochi-footer">
    <nav class="pochi-links" aria-label="関連ページ">
      <a href="./privacy-policy">プライバシーポリシー</a>
      <a href="./terms-of-use">利用規約</a>
      <a href="./tokushoho">特定商取引法に基づく表記</a>
      <a href="mailto:akinonnote@gmail.com">お問い合わせ</a>
    </nav>
    <div>© 2026 Akino</div>
  </footer>
</div>
