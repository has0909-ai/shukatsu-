<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>KAIROS</title>
<link href="https://fonts.googleapis.com/css2?family=Noto+Serif+JP:wght@300;400;700&family=Space+Mono:wght@400;700&family=Noto+Sans+JP:wght@300;400;500&display=swap" rel="stylesheet">
<style>
:root{--bg:#0a0a0f;--surface:#111118;--surface2:#1a1a24;--border:rgba(255,255,255,0.07);--accent:#c8a96e;--accent2:#6e9ec8;--text:#e8e4dc;--text-dim:#8a8578;--red:#c86e6e;--green:#6ec887;--purple:#9e6ec8;}
*{margin:0;padding:0;box-sizing:border-box;}
body{background:var(--bg);color:var(--text);font-family:"Noto Sans JP",sans-serif;min-height:100vh;overflow-x:hidden;}
body::before{content:"";position:fixed;inset:0;background-image:linear-gradient(rgba(200,169,110,0.03) 1px,transparent 1px),linear-gradient(90deg,rgba(200,169,110,0.03) 1px,transparent 1px);background-size:60px 60px;pointer-events:none;z-index:0;}
.app{position:relative;z-index:1;display:grid;grid-template-columns:260px 1fr;min-height:100vh;}
.sidebar{background:var(--surface);border-right:1px solid var(--border);display:flex;flex-direction:column;position:sticky;top:0;height:100vh;overflow-y:auto;}
.logo{padding:22px 20px 16px;border-bottom:1px solid var(--border);}
.logo-mark{font-family:"Space Mono",monospace;font-size:20px;letter-spacing:4px;color:var(--accent);display:block;}
.logo-sub{font-size:9px;color:var(--text-dim);letter-spacing:2px;text-transform:uppercase;margin-top:3px;}
.sidebar-section{padding:16px 12px 8px;}
.sidebar-label{font-size:9px;letter-spacing:3px;text-transform:uppercase;color:var(--text-dim);padding:0 8px;margin-bottom:8px;}
.ind-btn{width:100%;background:none;border:none;padding:9px 10px;border-radius:6px;cursor:pointer;display:flex;align-items:center;gap:8px;color:var(--text-dim);font-family:"Noto Sans JP",sans-serif;font-size:12px;text-align:left;transition:all 0.2s;margin-bottom:2px;}
.ind-btn:hover{background:rgba(200,169,110,0.08);color:var(--text);}
.ind-btn.active{background:rgba(200,169,110,0.12);color:var(--accent);font-weight:500;}
.ind-icon{font-size:15px;width:18px;text-align:center;}
.main{display:flex;flex-direction:column;overflow:hidden;}
.topbar{padding:16px 28px;border-bottom:1px solid var(--border);display:flex;align-items:center;justify-content:space-between;background:rgba(10,10,15,0.9);backdrop-filter:blur(10px);position:sticky;top:0;z-index:10;}
.page-title{font-family:"Noto Serif JP",serif;font-size:18px;font-weight:300;}
.topbar-right{display:flex;gap:8px;}
.tab-btn{background:none;border:1px solid var(--border);color:var(--text-dim);padding:6px 14px;border-radius:4px;cursor:pointer;font-family:"Noto Sans JP",sans-serif;font-size:11px;transition:all 0.2s;}
.tab-btn.active,.tab-btn:hover{border-color:var(--accent);color:var(--accent);background:rgba(200,169,110,0.06);}
.content{padding:24px 28px;flex:1;overflow-y:auto;}
.ov-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-bottom:24px;}
.ov-card{background:var(--surface);border:1px solid var(--border);border-radius:8px;padding:16px;}
.ov-label{font-size:9px;letter-spacing:2px;color:var(--text-dim);text-transform:uppercase;margin-bottom:6px;}
.ov-value{font-family:"Space Mono",monospace;font-size:22px;margin-bottom:3px;}
.ov-change{font-size:10px;font-family:"Space Mono",monospace;}
.up{color:var(--green);}.down{color:var(--red);}
.sec-hdr{display:flex;align-items:baseline;justify-content:space-between;margin-bottom:16px;}
.sec-title{font-family:"Space Mono",monospace;font-size:10px;letter-spacing:3px;text-transform:uppercase;color:var(--accent);}
.sec-meta{font-size:10px;color:var(--text-dim);}
.news-grid{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-bottom:28px;}
.news-card{background:var(--surface);border:1px solid var(--border);border-radius:8px;padding:18px;cursor:pointer;transition:all 0.2s;position:relative;overflow:hidden;}
.news-card::before{content:"";position:absolute;left:0;top:0;bottom:0;width:3px;background:var(--accent);opacity:0;transition:opacity 0.2s;}
.news-card:hover{border-color:rgba(200,169,110,0.3);background:var(--surface2);transform:translateY(-2px);}
.news-card:hover::before{opacity:1;}
.news-card.feat{grid-column:1/-1;display:grid;grid-template-columns:1fr auto;gap:16px;align-items:start;}
.news-meta{display:flex;align-items:center;gap:8px;margin-bottom:8px;}
.news-tag{font-size:9px;letter-spacing:2px;text-transform:uppercase;padding:2px 7px;border-radius:2px;font-family:"Space Mono",monospace;}
.tag-hot{background:rgba(200,110,110,0.15);color:var(--red);}
.tag-trend{background:rgba(110,200,135,0.15);color:var(--green);}
.tag-new{background:rgba(110,158,200,0.15);color:var(--accent2);}
.tag-warn{background:rgba(158,110,200,0.15);color:var(--purple);}
.news-time{font-size:10px;color:var(--text-dim);font-family:"Space Mono",monospace;}
.news-title{font-family:"Noto Serif JP",serif;font-size:14px;line-height:1.6;color:var(--text);margin-bottom:6px;font-weight:400;}
.news-summary{font-size:11px;color:var(--text-dim);line-height:1.7;}
.sent-box{display:flex;flex-direction:column;align-items:flex-end;gap:3px;}
.sent-lbl{font-size:8px;letter-spacing:2px;color:var(--text-dim);text-transform:uppercase;}
.sent-val{font-family:"Space Mono",monospace;font-size:20px;font-weight:700;}
.sent-pos{color:var(--green);}.sent-neg{color:var(--red);}
.co-list{display:flex;flex-direction:column;gap:10px;margin-bottom:28px;}
.co-row{background:var(--surface);border:1px solid var(--border);border-radius:8px;padding:14px 18px;display:grid;grid-template-columns:36px 1fr auto auto;align-items:center;gap:14px;transition:all 0.2s;}
.co-row:hover{border-color:rgba(200,169,110,0.25);background:var(--surface2);}
.rank-n{font-family:"Space Mono",monospace;font-size:18px;color:var(--text-dim);text-align:center;}
.rank-n.t1{color:var(--accent);font-size:22px;}.rank-n.t2{color:#c0c0c0;}.rank-n.t3{color:#cd7f32;}
.co-info{display:flex;flex-direction:column;gap:5px;}
.co-name{font-size:14px;font-weight:500;color:var(--text);}
.co-tags{display:flex;gap:5px;flex-wrap:wrap;}
.co-tag{font-size:9px;padding:2px 7px;border-radius:2px;background:rgba(255,255,255,0.05);color:var(--text-dim);border:1px solid var(--border);}
.co-metrics{display:flex;flex-direction:column;align-items:flex-end;gap:3px;}
.bar-wrap{width:100px;height:3px;background:rgba(255,255,255,0.06);border-radius:2px;overflow:hidden;}
.bar{height:100%;border-radius:2px;background:linear-gradient(90deg,var(--accent2),var(--accent));transition:width 0.8s cubic-bezier(0.23,1,0.32,1);}
.co-score{font-family:"Space Mono",monospace;font-size:12px;color:var(--accent);}
.co-slbl{font-size:8px;color:var(--text-dim);letter-spacing:1px;}
.det-btn{background:rgba(200,169,110,0.1);border:1px solid rgba(200,169,110,0.3);color:var(--accent);padding:6px 12px;border-radius:5px;cursor:pointer;font-size:10px;font-family:"Noto Sans JP",sans-serif;transition:all 0.2s;white-space:nowrap;}
.det-btn:hover{background:rgba(200,169,110,0.2);}
.ai-box{background:var(--surface);border:1px solid var(--border);border-radius:10px;padding:18px;margin-bottom:20px;position:relative;}
.ai-box::before{content:"AI";position:absolute;right:18px;top:16px;font-family:"Space Mono",monospace;font-size:9px;letter-spacing:2px;color:var(--accent);opacity:0.4;}
.ai-row{display:flex;gap:8px;align-items:center;}
.ai-in{flex:1;background:rgba(255,255,255,0.04);border:1px solid var(--border);border-radius:6px;padding:9px 12px;color:var(--text);font-family:"Noto Sans JP",sans-serif;font-size:12px;outline:none;transition:border-color 0.2s;}
.ai-in:focus{border-color:rgba(200,169,110,0.4);}
.ai-in::placeholder{color:var(--text-dim);}
.ai-btn{background:var(--accent);color:var(--bg);border:none;padding:9px 18px;border-radius:6px;cursor:pointer;font-family:"Noto Sans JP",sans-serif;font-size:12px;font-weight:500;transition:all 0.2s;white-space:nowrap;}
.ai-btn:hover{background:#d4ba80;}
.ai-btn:disabled{opacity:0.5;cursor:not-allowed;}
.ai-resp{margin-top:14px;padding:14px;background:rgba(255,255,255,0.03);border-radius:6px;font-size:12px;line-height:1.85;color:var(--text);display:none;border-left:2px solid var(--accent);}
.ai-resp.show{display:block;animation:fadeIn 0.3s ease;}
.dots{display:inline-flex;gap:4px;}
.dots span{width:5px;height:5px;background:var(--accent);border-radius:50%;animation:dp 1.2s ease-in-out infinite;}
.dots span:nth-child(2){animation-delay:0.2s;}
.dots span:nth-child(3){animation-delay:0.4s;}
@keyframes dp{0%,80%,100%{transform:scale(0.6);opacity:0.4;}40%{transform:scale(1);opacity:1;}}
@keyframes fadeIn{from{opacity:0;transform:translateY(4px);}to{opacity:1;transform:translateY(0);}}
.tab-view{display:none;}.tab-view.active{display:block;}
::-webkit-scrollbar{width:4px;}::-webkit-scrollbar-track{background:transparent;}::-webkit-scrollbar-thumb{background:rgba(200,169,110,0.2);border-radius:2px;}
.live-dot{width:6px;height:6px;background:var(--green);border-radius:50%;display:inline-block;animation:pulse 2s infinite;}
@keyframes pulse{0%,100%{opacity:1;}50%{opacity:0.3;}}
/* MODAL */
.modal-ov{display:none;position:fixed;inset:0;background:rgba(5,5,10,0.88);backdrop-filter:blur(8px);z-index:1000;overflow-y:auto;padding:20px;}
.modal-ov.open{display:flex;justify-content:center;align-items:flex-start;animation:fadeIn 0.2s ease;}
.modal{background:var(--surface);border:1px solid rgba(200,169,110,0.2);border-radius:12px;width:100%;max-width:860px;margin:auto;overflow:hidden;box-shadow:0 40px 100px rgba(0,0,0,0.7);}
.modal-hdr{padding:24px 28px 18px;border-bottom:1px solid var(--border);display:flex;justify-content:space-between;align-items:flex-start;background:linear-gradient(135deg,rgba(200,169,110,0.06) 0%,transparent 60%);}
.modal-co-name{font-family:"Noto Serif JP",serif;font-size:24px;font-weight:400;margin-bottom:5px;}
.modal-co-meta{display:flex;align-items:center;gap:8px;flex-wrap:wrap;}
.modal-co-ind{font-size:10px;letter-spacing:2px;color:var(--accent);text-transform:uppercase;}
.modal-close{background:rgba(255,255,255,0.05);border:1px solid var(--border);color:var(--text-dim);width:34px;height:34px;border-radius:50%;cursor:pointer;font-size:15px;display:flex;align-items:center;justify-content:center;transition:all 0.2s;flex-shrink:0;}
.modal-close:hover{background:rgba(200,110,110,0.15);color:var(--red);border-color:var(--red);}
.modal-tabs{display:flex;border-bottom:1px solid var(--border);padding:0 28px;overflow-x:auto;}
.modal-tab{background:none;border:none;border-bottom:2px solid transparent;color:var(--text-dim);padding:12px 16px;cursor:pointer;font-family:"Noto Sans JP",sans-serif;font-size:11px;white-space:nowrap;transition:all 0.2s;}
.modal-tab.active{color:var(--accent);border-bottom-color:var(--accent);}
.modal-body{padding:24px 28px;}
.modal-tv{display:none;}.modal-tv.active{display:block;animation:fadeIn 0.2s ease;}
.info-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-bottom:20px;}
.info-card{background:var(--surface2);border:1px solid var(--border);border-radius:8px;padding:14px;position:relative;overflow:hidden;}
.info-card::after{content:"";position:absolute;bottom:0;left:0;right:0;height:2px;background:linear-gradient(90deg,var(--accent2),var(--accent));opacity:0.4;}
.info-lbl{font-size:8px;letter-spacing:2px;color:var(--text-dim);text-transform:uppercase;margin-bottom:6px;}
.info-val{font-family:"Space Mono",monospace;font-size:15px;color:var(--text);line-height:1.3;}
.info-sub{font-size:9px;color:var(--text-dim);margin-top:3px;}
.det-sec{margin-bottom:24px;}
.det-sec-ttl{font-family:"Space Mono",monospace;font-size:9px;letter-spacing:3px;text-transform:uppercase;color:var(--accent);margin-bottom:12px;padding-bottom:6px;border-bottom:1px solid var(--border);display:flex;align-items:center;gap:6px;}
.ai-badge{font-size:7px;letter-spacing:1px;padding:2px 5px;background:rgba(200,169,110,0.1);border:1px solid rgba(200,169,110,0.2);border-radius:2px;color:var(--accent);}
.skel{background:linear-gradient(90deg,var(--surface2) 25%,rgba(255,255,255,0.04) 50%,var(--surface2) 75%);background-size:200% 100%;animation:shimmer 1.5s infinite;border-radius:4px;height:13px;margin-bottom:7px;}
@keyframes shimmer{0%{background-position:200% 0;}100%{background-position:-200% 0;}}
.skel.h2{height:20px;margin-bottom:10px;}
.skel.wf{width:100%;}.skel.w3{width:75%;}.skel.wh{width:50%;}
.ai-out{font-size:12px;line-height:1.85;color:var(--text-dim);}
.ai-out .ah{font-family:"Space Mono",monospace;font-size:9px;letter-spacing:2px;color:var(--accent);text-transform:uppercase;margin:14px 0 7px;padding-bottom:5px;border-bottom:1px solid var(--border);}
.ai-out .al{display:flex;gap:7px;margin-bottom:6px;}
.ai-out .ad{color:var(--accent);flex-shrink:0;}
.ai-out .at{color:var(--text-dim);}
.ai-out b{color:var(--text);font-weight:500;}
.warn-box{background:rgba(200,169,110,0.05);border:1px solid rgba(200,169,110,0.12);border-radius:7px;padding:12px 16px;font-size:11px;color:var(--text-dim);line-height:1.7;margin-top:16px;}

.km-gear{position:fixed;top:14px;right:16px;z-index:100;background:rgba(200,169,110,0.12);border:1px solid rgba(200,169,110,0.25);color:#c8a96e;border-radius:6px;padding:6px 12px;font-size:11px;cursor:pointer;font-family:"Noto Sans JP",sans-serif;transition:all 0.2s;}
.km-gear:hover{background:rgba(200,169,110,0.22);}
</style>
</head>
<body>
<div class="app">
<aside class="sidebar">
  <div class="logo"><span class="logo-mark">KAIROS</span><span class="logo-sub">業界研究プラットフォーム</span></div>
  <div class="sidebar-section">
    <div class="sidebar-label">業界を選択</div>
    <button class="ind-btn active" onclick="selInd('it',this)"><span class="ind-icon">💻</span>IT・テクノロジー</button>
    <button class="ind-btn" onclick="selInd('finance',this)"><span class="ind-icon">🏦</span>金融・保険</button>
    <button class="ind-btn" onclick="selInd('consulting',this)"><span class="ind-icon">📊</span>コンサルティング</button>
    <button class="ind-btn" onclick="selInd('manufacturing',this)"><span class="ind-icon">🏭</span>製造・メーカー</button>
    <button class="ind-btn" onclick="selInd('trading',this)"><span class="ind-icon">🌐</span>商社</button>
    <button class="ind-btn" onclick="selInd('media',this)"><span class="ind-icon">📡</span>メディア・広告</button>
    <button class="ind-btn" onclick="selInd('healthcare',this)"><span class="ind-icon">🏥</span>医療・製薬</button>
    <button class="ind-btn" onclick="selInd('real_estate',this)"><span class="ind-icon">🏢</span>不動産・建設</button>
    <button class="ind-btn" onclick="selInd('retail',this)"><span class="ind-icon">🛍️</span>小売・流通</button>
    <button class="ind-btn" onclick="selInd('energy',this)"><span class="ind-icon">⚡</span>エネルギー</button>
  </div>
</aside>
<main class="main">
  <div class="topbar">
    <div class="page-title"><span id="ind-name">IT・テクノロジー</span> 業界研究</div>
    <div class="topbar-right">
      <button class="tab-btn active" onclick="swTab('news',this)">📰 最新ニュース</button>
      <button class="tab-btn" onclick="swTab('companies',this)">🏆 企業ランキング</button>
      <button class="tab-btn" onclick="swTab('ask',this)">🤖 AIに質問</button>
    </div>
  </div>
  <div class="content">
    <div class="ov-grid">
      <div class="ov-card"><div class="ov-label">市場規模</div><div class="ov-value" id="ov-m">¥48.2兆</div><div class="ov-change up" id="ov-g">▲ 12.3% (前年比)</div></div>
      <div class="ov-card"><div class="ov-label">就職人気度</div><div class="ov-value" id="ov-p">#1</div><div class="ov-change up" id="ov-pc">文理共に人気 ↑</div></div>
      <div class="ov-card"><div class="ov-label">平均初任給</div><div class="ov-value" id="ov-s">¥26.4万</div><div class="ov-change up" id="ov-sc">▲ 8.1% (前年比)</div></div>
    </div>
    <div class="tab-view active" id="tab-news">
      <div class="sec-hdr"><span class="sec-title">最新ニュース</span><span class="sec-meta"><span class="live-dot"></span> <span id="news-time">—</span></span></div>
      <div class="ai-box" style="margin-bottom:16px;">
        <div style="font-size:11px;color:var(--text-dim);margin-bottom:10px;">🔍 AIが業界の最新動向を分析・生成します</div>
        <button class="ai-btn" onclick="fetchNews()" id="fetch-btn" style="width:100%;">最新ニュースを取得する</button>
        <div class="ai-resp" id="news-resp"></div>
      </div>
      <div id="news-grid" class="news-grid"></div>
    </div>
    <div class="tab-view" id="tab-companies">
      <div class="sec-hdr"><span class="sec-title">企業ランキング</span><span class="sec-meta">総合スコア順 — 詳細をクリックで企業情報</span></div>
      <div id="co-list" class="co-list"></div>
    </div>
    <div class="tab-view" id="tab-ask">
      <div class="sec-hdr"><span class="sec-title">AIアナリストに質問</span></div>
      <div class="ai-box">
        <div style="font-size:11px;color:var(--text-dim);margin-bottom:10px;">業界・志望動機・ES対策など何でも聞いてください</div>
        <div class="ai-row">
          <input class="ai-in" id="ask-in" type="text" placeholder="例：この業界で求められるスキルは？志望動機の書き方は？" onkeydown="if(event.key==='Enter')doAsk()"/>
          <button class="ai-btn" onclick="doAsk()" id="ask-btn">質問する</button>
        </div>
        <div class="ai-resp" id="ask-resp"></div>
      </div>
      <div style="margin-top:14px;">
        <div class="sec-hdr"><span class="sec-title">よく聞かれる質問</span></div>
        <div style="display:flex;flex-wrap:wrap;gap:7px;margin-top:4px;">
          <button class="tab-btn" onclick="quickAsk('この業界の将来性は？')">将来性は？</button>
          <button class="tab-btn" onclick="quickAsk('求める人物像を教えて')">求める人物像</button>
          <button class="tab-btn" onclick="quickAsk('志望動機の書き方のコツ')">志望動機のコツ</button>
          <button class="tab-btn" onclick="quickAsk('この業界のデメリットは？')">デメリットは？</button>
          <button class="tab-btn" onclick="quickAsk('面接でよく聞かれる質問')">面接質問</button>
        </div>
      </div>
    </div>
  </div>
</main>
</div>

<!-- MODAL -->
<div class="modal-ov" id="modal-ov" onclick="closeModalBg(event)">
<div class="modal">
  <div class="modal-hdr">
    <div><div class="modal-co-name" id="m-name">—</div><div class="modal-co-meta"><span class="modal-co-ind" id="m-ind">—</span><span id="m-score" style="font-size:9px;padding:2px 7px;background:rgba(200,169,110,0.12);border:1px solid rgba(200,169,110,0.3);border-radius:2px;color:var(--accent);font-family:'Space Mono',monospace;"></span></div></div>
    <button class="modal-close" onclick="closeModal()">✕</button>
  </div>
  <div class="modal-tabs">
    <button class="modal-tab active" onclick="swMTab('base',this)">📋 基本情報</button>
    <button class="modal-tab" onclick="swMTab('about',this)">📝 会社概略</button>
    <button class="modal-tab" onclick="swMTab('news',this)">📰 最新ニュース</button>
    <button class="modal-tab" onclick="swMTab('sns',this)">💬 SNS評価</button>
    <button class="modal-tab" onclick="swMTab('sel',this)">📅 選考情報</button>
    <button class="modal-tab" onclick="swMTab('str',this)">🎯 選考対策</button>
  </div>
  <div class="modal-body">
    <div class="modal-tv active" id="mt-base">
      <div class="info-grid">
        <div class="info-card"><div class="info-lbl">① 平均年収</div><div class="info-val" id="mi-sal">—</div><div class="info-sub" id="mi-sals">—</div></div>
        <div class="info-card"><div class="info-lbl">② 年間休日数</div><div class="info-val" id="mi-hol">—</div><div class="info-sub" id="mi-hols">—</div></div>
        <div class="info-card"><div class="info-lbl">③ 主な手当</div><div class="info-val" style="font-size:11px;line-height:1.6;" id="mi-all">—</div></div>
        <div class="info-card"><div class="info-lbl">④ 従業員数</div><div class="info-val" id="mi-emp">—</div><div class="info-sub" id="mi-emps">—</div></div>
        <div class="info-card"><div class="info-lbl">⑤ 時価総額</div><div class="info-val" id="mi-cap">—</div><div class="info-sub">概算</div></div>
        <div class="info-card"><div class="info-lbl">⑥ 株価</div><div class="info-val" id="mi-stk">—</div><div class="info-sub" id="mi-stks">—</div></div>
      </div>
      <div class="warn-box">⚠️ 掲載データは概算値・参考値です。正確な情報は各社の採用ページ・有価証券報告書でご確認ください。</div>
    </div>
    <div class="modal-tv" id="mt-about"><div class="det-sec"><div class="det-sec-ttl">⑦ 会社概略 <span class="ai-badge">AI生成</span></div><div id="ai-about"></div></div></div>
    <div class="modal-tv" id="mt-news"><div class="det-sec"><div class="det-sec-ttl">⑧ 会社ニュース <span class="ai-badge">AI生成</span></div><div id="ai-news"></div></div></div>
    <div class="modal-tv" id="mt-sns"><div class="det-sec"><div class="det-sec-ttl">⑩ SNS上での評価 <span class="ai-badge">AI生成</span></div><div id="ai-sns"></div></div></div>
    <div class="modal-tv" id="mt-sel"><div class="det-sec"><div class="det-sec-ttl">⑨ 選考情報 <span class="ai-badge">AI生成</span></div><div id="ai-sel"></div></div></div>
    <div class="modal-tv" id="mt-str"><div class="det-sec"><div class="det-sec-ttl">⑪ 選考対策 <span class="ai-badge">AI生成</span></div><div id="ai-str"></div></div></div>
  </div>
</div>
</div>

<script>
const INDUSTRIES = {
  it:{name:"IT・テクノロジー",market:"¥48.2兆",growth:"▲ 12.3% (前年比)",popularity:"#1",popChange:"文理共に人気 ↑",salary:"¥26.4万",salChange:"▲ 8.1% (前年比)",
    companies:[
      {name:"NTTデータ",score:94,tags:["SIer","公共","グローバル"],special:"安定×規模NO.1",salary:"約787万円",salSub:"初年度：約28万/月",holiday:"120日",holSub:"土日祝+特別休暇",employees:"約15万人",empSub:"連結グループ全体",cap:"約3.2兆円",stock:"2,340円",stockSub:"(2026/03 概算)",allowance:"住宅/通勤/資格手当"},
      {name:"野村総合研究所(NRI)",score:91,tags:["金融IT","コンサル","上流工程"],special:"高年収",salary:"約1,050万円",salSub:"初年度：約32万/月",holiday:"125日",holSub:"完全週休2日+祝日",employees:"約6,700人",empSub:"単体",cap:"約2.1兆円",stock:"3,850円",stockSub:"(2026/03 概算)",allowance:"住宅/通勤/資格/裁量手当"},
      {name:"富士通",score:88,tags:["DX推進","クラウド","グローバル"],special:"変革中",salary:"約815万円",salSub:"初年度：約27万/月",holiday:"123日",holSub:"土日祝+年次有給",employees:"約12万人",empSub:"連結",cap:"約4.8兆円",stock:"3,280円",stockSub:"(2026/03 概算)",allowance:"住宅/通勤/家族手当"},
      {name:"日立製作所",score:86,tags:["社会インフラ","Lumada","グローバル"],special:"安定大手",salary:"約883万円",salSub:"初年度：約27万/月",holiday:"122日",holSub:"土日祝+特別休暇",employees:"約28万人",empSub:"連結",cap:"約14.2兆円",stock:"4,560円",stockSub:"(2026/03 概算)",allowance:"住宅/通勤/扶養手当"},
      {name:"日本IBM",score:85,tags:["コンサル","AI","クラウド"],special:"外資系",salary:"約901万円",salSub:"初年度：約30万/月",holiday:"120日",holSub:"フレックス+リモート",employees:"約16,000人",empSub:"単体",cap:"(外資系)",stock:"—",stockSub:"米NYSE上場",allowance:"通勤/資格/ストックオプション"},
      {name:"サイバーエージェント",score:82,tags:["ゲーム","広告","AI"],special:"自社サービス",salary:"約673万円",salSub:"初年度：約25万/月",holiday:"120日",holSub:"土日祝+特別休暇",employees:"約6,700人",empSub:"単体",cap:"約5,200億円",stock:"892円",stockSub:"(2026/03 概算)",allowance:"住宅/通勤/書籍購入"},
      {name:"楽天グループ",score:80,tags:["EC","フィンテック","モバイル"],special:"事業多角化",salary:"約580万円",salSub:"初年度：約23万/月",holiday:"118日",holSub:"土日祝",employees:"約28,000人",empSub:"単体",cap:"約1.1兆円",stock:"845円",stockSub:"(2026/03 概算)",allowance:"通勤/社員割引/語学支援"},
    ],
    newsItems:[
      {tag:"hot",tagText:"注目",time:"2時間前",title:"生成AI需要急拡大でIT人材不足が深刻化、2030年には79万人の供給不足",summary:"経産省の最新報告では、AI・クラウド領域での人材不足が特に深刻で、企業は採用競争を激化させている。",sentiment:"+82",sentClass:"sentiment-pos"},
      {tag:"trend",tagText:"トレンド",time:"5時間前",title:"国内クラウド市場が前年比35%成長、AWS・Azure・GCPが三つ巴の競争",summary:"企業のDX加速により、クラウドへの移行需要が爆発的に拡大。ITエンジニアの市場価値が急騰。",sentiment:"+91",sentClass:"sentiment-pos"},
      {tag:"new",tagText:"新着",time:"8時間前",title:"大手SIer各社が初任給を一斉に30万円超に引き上げ、IT業界の給与水準が大幅改善",summary:"エンジニア争奪戦の激化を背景に、NTTデータ・富士通・日立などが給与体系を大幅に見直した。",sentiment:"+76",sentClass:"sentiment-pos"},
      {tag:"warn",tagText:"注意",time:"12時間前",title:"SES・派遣型ビジネスモデルの企業で離職率が高止まり、就活生は注意を",summary:"自社開発vs客先常駐の働き方の違いが改めて注目。就活生は企業選びの際に事業モデルの確認が必要。",sentiment:"-32",sentClass:"sentiment-neg"},
    ]
  },
  finance:{name:"金融・保険",market:"¥75.8兆",growth:"▲ 3.2% (前年比)",popularity:"#3",popChange:"文系人気TOP3 →",salary:"¥24.8万",salChange:"▲ 2.1% (前年比)",
    companies:[
      {name:"三菱UFJフィナンシャルG",score:96,tags:["メガバンク","グローバル","安定"],special:"国内最大手",salary:"約788万円",salSub:"初年度：約25万/月",holiday:"120日",holSub:"土日祝+特別休暇",employees:"約10万人",empSub:"連結",cap:"約18.9兆円",stock:"1,624円",stockSub:"(2026/03 概算)",allowance:"住宅/通勤/家族/資格手当"},
      {name:"三井住友フィナンシャルG",score:94,tags:["メガバンク","証券","保険"],special:"総合金融",salary:"約792万円",salSub:"初年度：約25万/月",holiday:"120日",holSub:"完全週休2日+祝日",employees:"約9.5万人",empSub:"連結",cap:"約14.3兆円",stock:"3,890円",stockSub:"(2026/03 概算)",allowance:"住宅/通勤/扶養/資格手当"},
      {name:"みずほフィナンシャルG",score:91,tags:["メガバンク","IT強化中"],special:"DX推進",salary:"約739万円",salSub:"初年度：約24万/月",holiday:"120日",holSub:"土日祝",employees:"約8万人",empSub:"連結",cap:"約8.6兆円",stock:"3,340円",stockSub:"(2026/03 概算)",allowance:"住宅/通勤/家族手当"},
      {name:"野村証券",score:89,tags:["証券","投資銀行","高収入"],special:"証券トップ",salary:"約1,280万円",salSub:"初年度：約30万/月",holiday:"115日",holSub:"土日祝(繁忙期あり)",employees:"約2.7万人",empSub:"単体",cap:"約4.5兆円",stock:"680円",stockSub:"(2026/03 概算)",allowance:"通勤/インセンティブ/資格手当"},
      {name:"東京海上ホールディングス",score:87,tags:["損保","グローバル","安定"],special:"保険最大手",salary:"約891万円",salSub:"初年度：約26万/月",holiday:"122日",holSub:"土日祝+有給",employees:"約4万人",empSub:"連結国内",cap:"約10.1兆円",stock:"5,140円",stockSub:"(2026/03 概算)",allowance:"住宅/通勤/家族/資格手当"},
      {name:"日本生命保険",score:85,tags:["生保","安定","大規模採用"],special:"採用数最大",salary:"約650万円",salSub:"初年度：約22万/月",holiday:"118日",holSub:"土日祝",employees:"約7万人",empSub:"単体",cap:"(相互会社)",stock:"非上場",stockSub:"相互会社形態",allowance:"住宅/通勤/家族/資格手当"},
      {name:"オリックス",score:82,tags:["総合金融","多角化","海外"],special:"ユニーク事業",salary:"約792万円",salSub:"初年度：約27万/月",holiday:"120日",holSub:"土日祝+特別休暇",employees:"約3.3万人",empSub:"連結",cap:"約3.5兆円",stock:"3,240円",stockSub:"(2026/03 概算)",allowance:"通勤/資格/事業投資優待"},
    ],
    newsItems:[
      {tag:"hot",tagText:"注目",time:"3時間前",title:"日銀の利上げ継続で銀行収益が改善、メガバンク3行の純利益が過去最高水準に",summary:"金利上昇環境の恩恵を受けて、銀行セクター全体で収益が大幅改善。採用計画も増加傾向。",sentiment:"+79",sentClass:"sentiment-pos"},
      {tag:"trend",tagText:"トレンド",time:"6時間前",title:"フィンテック台頭で伝統的金融機関がDX加速、文系でもITスキルが必須に",summary:"各メガバンクはIT人材の内製化を進めており、金融×テクノロジーの両軸が求められる時代へ。",sentiment:"+55",sentClass:"sentiment-pos"},
      {tag:"new",tagText:"新着",time:"1日前",title:"保険業界で少子高齢化対応の新商品ラッシュ、介護・健康保険市場が拡大",summary:"人口動態の変化を見据えた商品開発が活発化。保険会社の中長期成長への期待が高まっている。",sentiment:"+48",sentClass:"sentiment-pos"},
      {tag:"warn",tagText:"注意",time:"1日前",title:"証券・銀行窓口のデジタル化で総合職の配属先が変化、ノルマ文化に変革の兆し",summary:"従来型の営業職から、提案型・コンサル型のビジネスモデルへ転換が進んでいる。",sentiment:"-18",sentClass:"sentiment-neg"},
    ]
  },
  consulting:{name:"コンサルティング",market:"¥1.8兆",growth:"▲ 22.1% (前年比)",popularity:"#2",popChange:"東大・早慶から人気急上昇 ↑↑",salary:"¥32.1万",salChange:"▲ 15.3% (前年比)",
    companies:[
      {name:"マッキンゼー・アンド・カンパニー",score:99,tags:["戦略","グローバル","超難関"],special:"世界トップ",salary:"約1,500万円+",salSub:"初年度：約80万/月(推定)",holiday:"非公開",holSub:"成果主義・フレックス",employees:"約3万人",empSub:"(世界全体)",cap:"非上場",stock:"非上場",stockSub:"パートナーシップ制",allowance:"通勤/医療/研修費全額"},
      {name:"ボストンコンサルティングG",score:98,tags:["戦略","DX","グローバル"],special:"戦略最高峰",salary:"約1,400万円+",salSub:"初年度：約75万/月(推定)",holiday:"非公開",holSub:"成果主義・フレックス",employees:"約3万人",empSub:"(世界全体)",cap:"非上場",stock:"非上場",stockSub:"パートナーシップ制",allowance:"通勤/医療/研修費"},
      {name:"デロイトトーマツコンサルティング",score:95,tags:["総合","監査","大規模"],special:"採用数最大",salary:"約850万円",salSub:"初年度：約35万/月",holiday:"120日",holSub:"土日祝+有給",employees:"約1.2万人",empSub:"国内",cap:"非上場",stock:"非上場",stockSub:"パートナーシップ制",allowance:"通勤/研修/資格補助"},
      {name:"アクセンチュア",score:93,tags:["IT×コンサル","DX","大規模採用"],special:"文理共歓迎",salary:"約765万円",salSub:"初年度：約30万/月",holiday:"125日",holSub:"完全週休2日+祝日",employees:"約2.2万人",empSub:"国内",cap:"(外資上場)",stock:"$315",stockSub:"NYSE上場(ACN)",allowance:"通勤/健康/研修費/資格"},
      {name:"PwCコンサルティング",score:91,tags:["戦略","会計","監査"],special:"総合力",salary:"約820万円",salSub:"初年度：約33万/月",holiday:"120日",holSub:"土日祝",employees:"約8,500人",empSub:"国内",cap:"非上場",stock:"非上場",stockSub:"パートナーシップ制",allowance:"通勤/研修費/資格補助"},
      {name:"EYストラテジー・アンド・コンサルティング",score:89,tags:["戦略","M&A","グローバル"],special:"トランザクション",salary:"約800万円",salSub:"初年度：約32万/月",holiday:"120日",holSub:"土日祝+有給",employees:"約7,000人",empSub:"国内",cap:"非上場",stock:"非上場",stockSub:"パートナーシップ制",allowance:"通勤/研修/医療費補助"},
      {name:"Roland Berger",score:86,tags:["戦略","欧州系","少数精鋭"],special:"独立系",salary:"約1,200万円+",salSub:"初年度：約60万/月(推定)",holiday:"非公開",holSub:"成果主義",employees:"約4,500人",empSub:"(世界全体)",cap:"非上場",stock:"非上場",stockSub:"独立系コンサルティング",allowance:"通勤/研修費全額"},
    ],
    newsItems:[
      {tag:"hot",tagText:"注目",time:"1時間前",title:"コンサル各社が採用を大幅増、アクセンチュアは新卒採用2,000人超の計画",summary:"DX需要の急拡大でコンサルへの引き合いが増加。採用基準も多様化し、理系・文系問わず積極採用。",sentiment:"+88",sentClass:"sentiment-pos"},
      {tag:"trend",tagText:"トレンド",time:"4時間前",title:"戦略コンサルからIT・DXコンサルへの需要シフトが加速、AI活用力が差別化に",summary:"AI・データ分析スキルを持つコンサルタントへの需要が急増。未経験でも研修体制が充実した企業も。",sentiment:"+72",sentClass:"sentiment-pos"},
      {tag:"new",tagText:"新着",time:"10時間前",title:"外資戦略コンサルの初年度年収が1,500万円超、国内企業との格差が鮮明に",summary:"マッキンゼー・BCG・ベインの3社は新卒から高水準の報酬体系を維持、人材獲得競争が激化。",sentiment:"+61",sentClass:"sentiment-pos"},
      {tag:"warn",tagText:"注意",time:"2日前",title:"コンサル業界の過酷な労働環境が再び話題に、Up-or-Out文化への対応が必要",summary:"高報酬の裏にある厳しい評価制度と長時間労働。働き方改革は進んでいるが、体力・精神力は必須。",sentiment:"-41",sentClass:"sentiment-neg"},
    ]
  },
  manufacturing:{name:"製造・メーカー",market:"¥106.2兆",growth:"▲ 4.8% (前年比)",popularity:"#4",popChange:"理系に根強い人気 →",salary:"¥23.8万",salChange:"▲ 3.2% (前年比)",
    companies:[
      {name:"トヨタ自動車",score:97,tags:["自動車","EV転換中","グローバル"],special:"売上高日本一",salary:"約958万円",salSub:"初年度：約27万/月",holiday:"121日",holSub:"土日祝+夏冬休暇",employees:"約37万人",empSub:"連結",cap:"約44.8兆円",stock:"3,200円",stockSub:"(2026/03 概算)",allowance:"住宅/通勤/家族/海外赴任手当"},
      {name:"ソニーグループ",score:95,tags:["エンタメ","半導体","グローバル"],special:"コンテンツ×技術",salary:"約956万円",salSub:"初年度：約28万/月",holiday:"123日",holSub:"完全週休2日+祝日",employees:"約9万人",empSub:"連結国内",cap:"約21.5兆円",stock:"2,986円",stockSub:"(2026/03 概算)",allowance:"通勤/住宅/資格/書籍購入"},
      {name:"キーエンス",score:94,tags:["センサー","高年収","少数精鋭"],special:"平均年収NO.1",salary:"約2,132万円",salSub:"初年度：約80万/月(推定)",holiday:"125日",holSub:"土日祝+リフレッシュ休暇",employees:"約8,800人",empSub:"単体",cap:"約16.1兆円",stock:"58,000円",stockSub:"(2026/03 概算)",allowance:"通勤/住宅/成果報酬(インセンティブ)"},
      {name:"デンソー",score:90,tags:["自動車部品","電動化","研究開発"],special:"技術力NO.1",salary:"約831万円",salSub:"初年度：約26万/月",holiday:"120日",holSub:"土日祝+特別休暇",employees:"約16万人",empSub:"連結",cap:"約5.8兆円",stock:"2,100円",stockSub:"(2026/03 概算)",allowance:"住宅/通勤/家族/資格手当"},
      {name:"パナソニック",score:87,tags:["総合電機","EV電池","DX"],special:"幅広い事業",salary:"約791万円",salSub:"初年度：約25万/月",holiday:"122日",holSub:"土日祝",employees:"約24万人",empSub:"連結",cap:"約3.3兆円",stock:"1,312円",stockSub:"(2026/03 概算)",allowance:"住宅/通勤/家族/資格手当"},
      {name:"村田製作所",score:85,tags:["電子部品","グローバル","B2B"],special:"グローバルシェア",salary:"約844万円",salSub:"初年度：約26万/月",holiday:"122日",holSub:"土日祝+夏冬休暇",employees:"約7.8万人",empSub:"連結",cap:"約3.7兆円",stock:"2,640円",stockSub:"(2026/03 概算)",allowance:"住宅/通勤/家族/研究費補助"},
      {name:"ブリヂストン",score:83,tags:["タイヤ","グローバル","安定"],special:"世界首位",salary:"約807万円",salSub:"初年度：約25万/月",holiday:"120日",holSub:"土日祝+有給",employees:"約13万人",empSub:"連結",cap:"約3.4兆円",stock:"5,430円",stockSub:"(2026/03 概算)",allowance:"住宅/通勤/家族/海外赴任手当"},
    ],
    newsItems:[
      {tag:"hot",tagText:"注目",time:"2時間前",title:"EV・自動運転開発加速でトヨタが国内エンジニア採用を過去最大規模に拡大",summary:"電動化シフトに対応するため、ソフトウェアエンジニアの採用が急増。文系でもデジタル人材は歓迎。",sentiment:"+74",sentClass:"sentiment-pos"},
      {tag:"trend",tagText:"トレンド",time:"7時間前",title:"半導体・部品不足問題が一服、製造業の設備投資が再加速へ",summary:"サプライチェーン問題が緩和され、製造大手が国内外への投資を再開。採用意欲も回復傾向。",sentiment:"+58",sentClass:"sentiment-pos"},
      {tag:"new",tagText:"新着",time:"1日前",title:"キーエンスが2026年度の新卒採用でも高額報酬を維持、入社初年度から800万円超",summary:"独自のビジネスモデルを背景に業界最高水準の報酬を継続。選考の難易度も高い。",sentiment:"+81",sentClass:"sentiment-pos"},
      {tag:"warn",tagText:"注意",time:"2日前",title:"中国経済減速の影響で輸出製造業に逆風、地政学リスクへの対応が急務",summary:"中国依存度の高い企業を中心に業績への影響が懸念。サプライチェーンの多元化が進んでいる。",sentiment:"-47",sentClass:"sentiment-neg"},
    ]
  },
  trading:{name:"商社",market:"¥22.5兆",growth:"▲ 6.1% (前年比)",popularity:"#5",popChange:"文系TOP就職先 ↑",salary:"¥28.3万",salChange:"▲ 5.4% (前年比)",
    companies:[
      {name:"三菱商事",score:98,tags:["総合","資源","グローバル"],special:"純利益業界一",salary:"約1,460万円",salSub:"初年度：約30万/月",holiday:"120日",holSub:"土日祝+有給",employees:"約6,000人",empSub:"単体",cap:"約10.8兆円",stock:"2,710円",stockSub:"(2026/03 概算)",allowance:"海外赴任/住宅/家族/語学手当"},
      {name:"伊藤忠商事",score:97,tags:["総合","食品","非資源強化"],special:"就職人気NO.1",salary:"約1,396万円",salSub:"初年度：約28万/月",holiday:"120日",holSub:"土日祝+有給",employees:"約4,200人",empSub:"単体",cap:"約10.5兆円",stock:"7,800円",stockSub:"(2026/03 概算)",allowance:"海外赴任/住宅/家族手当"},
      {name:"三井物産",score:95,tags:["総合","資源","インフラ"],special:"資源ポートフォリオ",salary:"約1,428万円",salSub:"初年度：約29万/月",holiday:"120日",holSub:"土日祝",employees:"約5,700人",empSub:"単体",cap:"約9.2兆円",stock:"3,100円",stockSub:"(2026/03 概算)",allowance:"海外赴任/住宅/家族/語学手当"},
      {name:"住友商事",score:92,tags:["総合","メディア","不動産"],special:"事業投資型",salary:"約1,331万円",salSub:"初年度：約27万/月",holiday:"120日",holSub:"土日祝+特別休暇",employees:"約6,000人",empSub:"単体",cap:"約5.3兆円",stock:"3,480円",stockSub:"(2026/03 概算)",allowance:"海外赴任/住宅/家族手当"},
      {name:"丸紅",score:90,tags:["農業","電力","グローバル"],special:"食料・穀物",salary:"約1,298万円",salSub:"初年度：約27万/月",holiday:"120日",holSub:"土日祝",employees:"約4,400人",empSub:"単体",cap:"約4.2兆円",stock:"2,580円",stockSub:"(2026/03 概算)",allowance:"海外赴任/住宅/家族手当"},
      {name:"豊田通商",score:86,tags:["自動車","アフリカ","素材"],special:"アフリカ最強",salary:"約1,050万円",salSub:"初年度：約25万/月",holiday:"120日",holSub:"土日祝",employees:"約7,200人",empSub:"連結",cap:"約2.8兆円",stock:"2,200円",stockSub:"(2026/03 概算)",allowance:"海外赴任/住宅/家族手当"},
      {name:"双日",score:82,tags:["化学品","航空機","成長中"],special:"中堅商社",salary:"約990万円",salSub:"初年度：約25万/月",holiday:"122日",holSub:"土日祝+有給",employees:"約2,200人",empSub:"単体",cap:"約7,200億円",stock:"3,080円",stockSub:"(2026/03 概算)",allowance:"海外赴任/住宅/家族手当"},
    ],
    newsItems:[
      {tag:"hot",tagText:"注目",time:"3時間前",title:"資源価格高騰で5大商社が過去最高益を更新、バフェットも追加投資を継続",summary:"総合商社の稼ぎ頭となった資源事業と、非資源領域への投資が実を結び、記録的な決算が続く。",sentiment:"+87",sentClass:"sentiment-pos"},
      {tag:"trend",tagText:"トレンド",time:"5時間前",title:"商社各社がスタートアップ投資・事業創出に注力、従来の仲介モデルから転換",summary:"事業投資型へのシフトが加速。就活生にも起業家精神や新規事業への関心が求められる時代に。",sentiment:"+63",sentClass:"sentiment-pos"},
      {tag:"new",tagText:"新着",time:"9時間前",title:"伊藤忠商事が就職人気ランキング8年連続1位を達成、強い企業文化が評価",summary:"非財閥系の独自路線と「三方よし」の企業文化が就活生から高く評価されている。",sentiment:"+77",sentClass:"sentiment-pos"},
      {tag:"warn",tagText:"注意",time:"2日前",title:"商社の採用枠は毎年30〜100名程度、競争率は数百倍に達する難関",summary:"人気に反して採用人数は少なく、選考突破には万全の準備とOB・OG訪問が必要不可欠。",sentiment:"-28",sentClass:"sentiment-neg"},
    ]
  },
  media:{name:"メディア・広告",market:"¥6.4兆",growth:"▲ 7.3% (前年比)",popularity:"#8",popChange:"デジタル系は人気 ↑",salary:"¥22.1万",salChange:"▲ 1.8% (前年比)",
    companies:[
      {name:"電通グループ",score:93,tags:["広告","グローバル","デジタル"],special:"広告国内最大",salary:"約1,023万円",salSub:"初年度：約30万/月",holiday:"120日",holSub:"土日祝+リフレッシュ休暇",employees:"約5,600人",empSub:"単体",cap:"約4,800億円",stock:"4,200円",stockSub:"(2026/03 概算)",allowance:"通勤/住宅/研修/書籍"},
      {name:"博報堂DYホールディングス",score:91,tags:["広告","デジタル","クリエイティブ"],special:"2強の一角",salary:"約921万円",salSub:"初年度：約27万/月",holiday:"122日",holSub:"土日祝+特別休暇",employees:"約4,800人",empSub:"単体",cap:"約2,100億円",stock:"1,840円",stockSub:"(2026/03 概算)",allowance:"通勤/住宅/書籍/研修費"},
      {name:"サイバーエージェント",score:89,tags:["デジタル広告","ゲーム","AI"],special:"デジタルトップ",salary:"約673万円",salSub:"初年度：約25万/月",holiday:"120日",holSub:"土日祝+特別休暇",employees:"約6,700人",empSub:"単体",cap:"約5,200億円",stock:"892円",stockSub:"(2026/03 概算)",allowance:"住宅/通勤/書籍購入"},
      {name:"リクルートホールディングス",score:88,tags:["人材","メディア","DX"],special:"事業多角化",salary:"約874万円",salSub:"初年度：約27万/月",holiday:"120日",holSub:"完全週休2日+祝日",employees:"約5,400人",empSub:"単体",cap:"約10.2兆円",stock:"9,600円",stockSub:"(2026/03 概算)",allowance:"通勤/書籍/副業OK/研修"},
      {name:"フジテレビ",score:82,tags:["テレビ","コンテンツ","安定"],special:"民放トップ",salary:"約1,135万円",salSub:"初年度：約28万/月",holiday:"120日",holSub:"土日祝+特別休暇",employees:"約1,950人",empSub:"単体",cap:"約1,100億円",stock:"1,420円",stockSub:"(2026/03 概算)",allowance:"通勤/住宅/家族手当"},
      {name:"日本テレビ放送網",score:81,tags:["テレビ","Hulu","デジタル"],special:"動画配信強化",salary:"約1,218万円",salSub:"初年度：約29万/月",holiday:"120日",holSub:"土日祝",employees:"約1,300人",empSub:"単体",cap:"約5,400億円",stock:"2,350円",stockSub:"(2026/03 概算)",allowance:"通勤/住宅/家族手当"},
      {name:"集英社",score:79,tags:["出版","マンガ","デジタル"],special:"ONE PIECE等",salary:"約1,088万円",salSub:"初年度：約28万/月",holiday:"120日",holSub:"土日祝+夏冬休暇",employees:"約800人",empSub:"単体(非上場)",cap:"非上場",stock:"非上場",stockSub:"同族非上場企業",allowance:"通勤/住宅/家族手当"},
    ],
    newsItems:[
      {tag:"hot",tagText:"注目",time:"1時間前",title:"デジタル広告費がテレビ広告費を大幅に上回り、メディア業界のデジタルシフトが加速",summary:"インターネット広告費が5兆円を突破。テレビ・新聞の広告収入は引き続き減少傾向が続く。",sentiment:"+52",sentClass:"sentiment-pos"},
      {tag:"trend",tagText:"トレンド",time:"6時間前",title:"生成AI活用でコンテンツ制作コストが大幅削減、クリエイターの役割が変化",summary:"AI活用により制作効率が向上する一方、人間ならではの創造性やディレクション力の価値が高まっている。",sentiment:"+44",sentClass:"sentiment-pos"},
      {tag:"new",tagText:"新着",time:"11時間前",title:"電通・博報堂がデジタルマーケティング人材の採用を大幅強化、理系歓迎の方針に",summary:"データ分析やAI活用ができるマーケターへの需要が急増。広告業界の採用基準が変わりつつある。",sentiment:"+69",sentClass:"sentiment-pos"},
      {tag:"warn",tagText:"注意",time:"1日前",title:"テレビ局・新聞社の採用数が軒並み減少、業界構造の変化が採用にも影響",summary:"マスメディア離れの加速で、従来型メディア企業の採用枠が縮小。入社後のキャリアパスも要確認。",sentiment:"-51",sentClass:"sentiment-neg"},
    ]
  },
  healthcare:{name:"医療・製薬",market:"¥47.6兆",growth:"▲ 5.9% (前年比)",popularity:"#6",popChange:"理系・薬学系に人気 ↑",salary:"¥24.2万",salChange:"▲ 4.1% (前年比)",
    companies:[
      {name:"武田薬品工業",score:96,tags:["製薬","グローバル","希少疾患"],special:"国内製薬最大",salary:"約855万円",salSub:"初年度：約27万/月",holiday:"124日",holSub:"土日祝+特別休暇",employees:"約1.4万人",empSub:"国内",cap:"約6.5兆円",stock:"4,060円",stockSub:"(2026/03 概算)",allowance:"通勤/住宅/研究費補助/資格"},
      {name:"アステラス製薬",score:93,tags:["製薬","泌尿器科","グローバル"],special:"研究開発力",salary:"約818万円",salSub:"初年度：約26万/月",holiday:"123日",holSub:"完全週休2日+祝日",employees:"約8,000人",empSub:"国内",cap:"約2.6兆円",stock:"1,530円",stockSub:"(2026/03 概算)",allowance:"通勤/住宅/研究費補助"},
      {name:"第一三共",score:91,tags:["製薬","抗体薬物複合体","成長中"],special:"ADC技術世界最高",salary:"約875万円",salSub:"初年度：約28万/月",holiday:"122日",holSub:"土日祝+有給",employees:"約1.5万人",empSub:"連結国内",cap:"約13.1兆円",stock:"5,050円",stockSub:"(2026/03 概算)",allowance:"通勤/研究費/資格補助"},
      {name:"中外製薬",score:90,tags:["製薬","ロシュ傘下","バイオ"],special:"利益率最高",salary:"約934万円",salSub:"初年度：約27万/月",holiday:"124日",holSub:"土日祝+特別休暇",employees:"約7,800人",empSub:"単体",cap:"約9.5兆円",stock:"5,030円",stockSub:"(2026/03 概算)",allowance:"通勤/研究費補助/株式報酬"},
      {name:"エーザイ",score:87,tags:["製薬","認知症","グローバル"],special:"アルツハイマー薬",salary:"約861万円",salSub:"初年度：約26万/月",holiday:"123日",holSub:"土日祝",employees:"約4,600人",empSub:"国内",cap:"約2.1兆円",stock:"4,370円",stockSub:"(2026/03 概算)",allowance:"通勤/研究費補助/資格"},
      {name:"大塚ホールディングス",score:85,tags:["製薬","精神科","食品"],special:"事業多角化",salary:"約812万円",salSub:"初年度：約25万/月",holiday:"122日",holSub:"土日祝+有給",employees:"約1.9万人",empSub:"連結",cap:"約3.4兆円",stock:"6,830円",stockSub:"(2026/03 概算)",allowance:"通勤/住宅/家族手当"},
      {name:"テルモ",score:83,tags:["医療機器","グローバル","安定"],special:"医療機器最大手",salary:"約793万円",salSub:"初年度：約26万/月",holiday:"122日",holSub:"土日祝+特別休暇",employees:"約3万人",empSub:"連結",cap:"約4.8兆円",stock:"3,084円",stockSub:"(2026/03 概算)",allowance:"通勤/住宅/家族/研究補助"},
    ],
    newsItems:[
      {tag:"hot",tagText:"注目",time:"2時間前",title:"第一三共のADC(抗体薬物複合体)が世界で大ヒット、時価総額10兆円超えの快挙",summary:"がん治療の新技術で世界中の製薬会社と提携が進み、日本の製薬会社として異例の急成長を記録。",sentiment:"+92",sentClass:"sentiment-pos"},
      {tag:"trend",tagText:"トレンド",time:"4時間前",title:"AI創薬が本格化、製薬会社がデータサイエンティスト・AIエンジニアを積極採用",summary:"従来の研究職に加え、AI・データ活用の人材需要が急増。薬学・理工系学生への引き合いが強い。",sentiment:"+76",sentClass:"sentiment-pos"},
      {tag:"new",tagText:"新着",time:"8時間前",title:"少子高齢化で国内医療費増大、ヘルスケア業界全体の市場拡大が続く見通し",summary:"人口の高齢化を背景に、医療・介護・予防医学の需要は長期的に拡大する見込み。業界の安定性は高い。",sentiment:"+64",sentClass:"sentiment-pos"},
      {tag:"warn",tagText:"注意",time:"1日前",title:"薬価改定の影響で国内製薬市場は横ばい、グローバル展開の有無で明暗",summary:"国内のみで事業を展開する中小製薬メーカーは収益圧迫。グローバル志向の有無が将来性に直結。",sentiment:"-35",sentClass:"sentiment-neg"},
    ]
  },
  real_estate:{name:"不動産・建設",market:"¥57.3兆",growth:"▲ 4.4% (前年比)",popularity:"#9",popChange:"インフラ系は安定 →",salary:"¥23.1万",salChange:"▲ 3.7% (前年比)",
    companies:[
      {name:"三菱地所",score:95,tags:["デベロッパー","丸の内","グローバル"],special:"都市開発最大手",salary:"約1,052万円",salSub:"初年度：約27万/月",holiday:"122日",holSub:"土日祝+有給",employees:"約1,100人",empSub:"単体",cap:"約3.5兆円",stock:"2,342円",stockSub:"(2026/03 概算)",allowance:"通勤/住宅/家族手当"},
      {name:"三井不動産",score:94,tags:["デベロッパー","商業施設","物流"],special:"総合力NO.1",salary:"約1,021万円",salSub:"初年度：約27万/月",holiday:"122日",holSub:"完全週休2日+祝日",employees:"約2,000人",empSub:"単体",cap:"約3.8兆円",stock:"1,812円",stockSub:"(2026/03 概算)",allowance:"通勤/住宅/家族手当"},
      {name:"住友不動産",score:91,tags:["マンション","オフィス","安定"],special:"マンション首位",salary:"約901万円",salSub:"初年度：約25万/月",holiday:"120日",holSub:"土日祝",employees:"約1,700人",empSub:"単体",cap:"約2.8兆円",stock:"5,240円",stockSub:"(2026/03 概算)",allowance:"通勤/住宅手当"},
      {name:"鹿島建設",score:88,tags:["ゼネコン","海外","技術力"],special:"スーパーゼネコン",salary:"約888万円",salSub:"初年度：約25万/月",holiday:"118日",holSub:"土日祝+週休2日",employees:"約1.1万人",empSub:"単体",cap:"約3,100億円",stock:"3,100円",stockSub:"(2026/03 概算)",allowance:"住宅/通勤/家族/海外赴任手当"},
      {name:"大成建設",score:87,tags:["ゼネコン","土木","グローバル"],special:"プラント強い",salary:"約864万円",salSub:"初年度：約25万/月",holiday:"118日",holSub:"土日祝",employees:"約1万人",empSub:"単体",cap:"約4,000億円",stock:"9,430円",stockSub:"(2026/03 概算)",allowance:"住宅/通勤/家族/海外赴任手当"},
      {name:"清水建設",score:86,tags:["ゼネコン","木造","DX"],special:"木造建築先進",salary:"約878万円",salSub:"初年度：約25万/月",holiday:"119日",holSub:"土日祝+特別休暇",employees:"約1万人",empSub:"単体",cap:"約3,200億円",stock:"1,460円",stockSub:"(2026/03 概算)",allowance:"住宅/通勤/家族手当"},
      {name:"野村不動産",score:83,tags:["住宅","物流","開発"],special:"PROUD分譲",salary:"約880万円",salSub:"初年度：約26万/月",holiday:"121日",holSub:"土日祝+有給",employees:"約2,400人",empSub:"連結",cap:"約5,400億円",stock:"3,480円",stockSub:"(2026/03 概算)",allowance:"通勤/住宅/家族手当"},
    ],
    newsItems:[
      {tag:"hot",tagText:"注目",time:"3時間前",title:"東京都心のオフィス・マンション価格が過去最高を更新、外資系ファンドの買いが続く",summary:"円安と低金利を背景に、外国人投資家の日本不動産への投資が急増。都心物件の資産価値が上昇中。",sentiment:"+71",sentClass:"sentiment-pos"},
      {tag:"trend",tagText:"トレンド",time:"6時間前",title:"大阪万博・リニア新幹線開業に向けた建設需要が旺盛、ゼネコンは人手不足に",summary:"大型プロジェクトが集中し、建設業界全体で深刻な人手不足が続く。処遇改善・働き方改革が急務。",sentiment:"+58",sentClass:"sentiment-pos"},
      {tag:"new",tagText:"新着",time:"12時間前",title:"物流施設・データセンター需要が爆発的に増加、新興デベロッパーも参入",summary:"EC拡大とDX推進を背景に、物流倉庫とデータセンターの開発競争が活発化。安定収益が期待される。",sentiment:"+66",sentClass:"sentiment-pos"},
      {tag:"warn",tagText:"注意",time:"2日前",title:"建設業の残業規制で工期遅延のリスク高まる、DXによる生産性向上が急務",summary:"時間外労働の上限規制適用後、建設現場での人手不足と工期管理が課題に。",sentiment:"-43",sentClass:"sentiment-neg"},
    ]
  },
  retail:{name:"小売・流通",market:"¥147.6兆",growth:"▲ 2.8% (前年比)",popularity:"#10",popChange:"規模は最大 →",salary:"¥21.8万",salChange:"▲ 1.4% (前年比)",
    companies:[
      {name:"ファーストリテイリング",score:95,tags:["アパレル","ユニクロ","グローバル"],special:"時価総額1位",salary:"約890万円",salSub:"初年度：約25万/月",holiday:"120日",holSub:"土日祝+有給",employees:"約4,700人",empSub:"国内単体",cap:"約14.2兆円",stock:"49,800円",stockSub:"(2026/03 概算)",allowance:"通勤/住宅/グローバル赴任手当"},
      {name:"セブン&アイHD",score:91,tags:["コンビニ","グローバル","金融"],special:"コンビニ世界首位",salary:"約762万円",salSub:"初年度：約23万/月",holiday:"120日",holSub:"土日祝",employees:"約4,500人",empSub:"持株会社単体",cap:"約5.8兆円",stock:"2,580円",stockSub:"(2026/03 概算)",allowance:"通勤/住宅/社員購入優待"},
      {name:"イオングループ",score:92,tags:["総合小売","GMS","全国展開"],special:"売上高最大",salary:"約623万円",salSub:"初年度：約21万/月",holiday:"121日",holSub:"土日祝+有給",employees:"約8,000人",empSub:"イオン単体",cap:"約4.2兆円",stock:"3,440円",stockSub:"(2026/03 概算)",allowance:"通勤/住宅/社員購入優待"},
      {name:"アマゾンジャパン",score:90,tags:["EC","物流","AWS"],special:"EC覇者(外資)",salary:"約810万円",salSub:"初年度：約30万/月",holiday:"非公開",holSub:"フレックス+リモートOK",employees:"約1万人",empSub:"推定(非公開)",cap:"(米NASDAQ)",stock:"$187",stockSub:"NASDAQ上場(AMZN)",allowance:"通勤/RSU(株式報酬)/医療"},
      {name:"楽天グループ",score:87,tags:["EC","フィンテック","エコシステム"],special:"EC国内最大",salary:"約580万円",salSub:"初年度：約23万/月",holiday:"118日",holSub:"土日祝",employees:"約2.8万人",empSub:"単体",cap:"約1.1兆円",stock:"845円",stockSub:"(2026/03 概算)",allowance:"通勤/社員割引/語学支援"},
      {name:"良品計画(無印良品)",score:84,tags:["ライフスタイル","グローバル","ブランド"],special:"ブランド力",salary:"約640万円",salSub:"初年度：約22万/月",holiday:"120日",holSub:"土日祝+有給",employees:"約3,800人",empSub:"単体",cap:"約4,600億円",stock:"1,460円",stockSub:"(2026/03 概算)",allowance:"通勤/社員購入優待/海外赴任"},
      {name:"ニトリホールディングス",score:83,tags:["家具","製造小売","成長続く"],special:"36期連続増収",salary:"約622万円",salSub:"初年度：約21万/月",holiday:"120日",holSub:"土日祝+有給",employees:"約1.4万人",empSub:"連結",cap:"約1.7兆円",stock:"16,620円",stockSub:"(2026/03 概算)",allowance:"通勤/社員購入優待/資格補助"},
    ],
    newsItems:[
      {tag:"hot",tagText:"注目",time:"2時間前",title:"ファーストリテイリングが世界売上高3兆円超を達成、アパレル世界2位に",summary:"ユニクロのグローバル展開が加速し、アジアや欧米での売上が急増。日本企業として異例の快進撃が続く。",sentiment:"+85",sentClass:"sentiment-pos"},
      {tag:"trend",tagText:"トレンド",time:"5時間前",title:"コンビニ各社がAI・ロボット活用で省人化を加速、セルフレジ・自動発注が標準に",summary:"人手不足対応と収益向上のため、テクノロジー投資が急増。ITスキルを持つ小売業人材の需要が拡大。",sentiment:"+53",sentClass:"sentiment-pos"},
      {tag:"new",tagText:"新着",time:"10時間前",title:"EC市場が25兆円を超え、物流・ラストワンマイル領域での競争が激化",summary:"即日配送・翌日配送の標準化が進み、配送インフラの整備が各社の競争力を左右する時代に。",sentiment:"+60",sentClass:"sentiment-pos"},
      {tag:"warn",tagText:"注意",time:"1日前",title:"物価高による消費者の節約志向が続き、中価格帯の小売が苦境、二極化が鮮明に",summary:"高価格帯ブランドと低価格帯の間で客が二分化。ターゲットと価格戦略が明確でない企業は苦戦。",sentiment:"-38",sentClass:"sentiment-neg"},
    ]
  },
  energy:{name:"エネルギー",market:"¥28.4兆",growth:"▲ 9.2% (前年比)",popularity:"#7",popChange:"インフラ重視で再評価 ↑",salary:"¥25.7万",salChange:"▲ 6.8% (前年比)",
    companies:[
      {name:"ENEOS Holdings",score:89,tags:["石油","再エネ","多角化"],special:"石油元売り最大",salary:"約840万円",salSub:"初年度：約26万/月",holiday:"121日",holSub:"土日祝+有給",employees:"約5万人",empSub:"連結",cap:"約1.7兆円",stock:"770円",stockSub:"(2026/03 概算)",allowance:"通勤/住宅/家族/安全手当"},
      {name:"関西電力",score:90,tags:["電力","原子力","再エネ"],special:"原発稼働で収益改善",salary:"約780万円",salSub:"初年度：約25万/月",holiday:"120日",holSub:"土日祝+特別休暇",employees:"約8,800人",empSub:"単体",cap:"約3.5兆円",stock:"2,820円",stockSub:"(2026/03 概算)",allowance:"通勤/住宅/家族手当"},
      {name:"東京電力ホールディングス",score:88,tags:["電力","インフラ","再エネ"],special:"東日本最大",salary:"約700万円",salSub:"初年度：約24万/月",holiday:"121日",holSub:"土日祝",employees:"約7,300人",empSub:"単体",cap:"約1.4兆円",stock:"440円",stockSub:"(2026/03 概算)",allowance:"通勤/住宅/家族手当"},
      {name:"三菱商事(エネルギー事業)",score:91,tags:["LNG","再エネ","グローバル"],special:"LNG世界最大",salary:"約1,460万円",salSub:"初年度：約30万/月",holiday:"120日",holSub:"土日祝+有給",employees:"約6,000人",empSub:"商社全体",cap:"約10.8兆円",stock:"2,710円",stockSub:"(2026/03 概算)",allowance:"海外赴任/住宅/家族/語学手当"},
      {name:"出光興産",score:86,tags:["石油","固体電池","再エネ"],special:"全固体電池開発",salary:"約805万円",salSub:"初年度：約26万/月",holiday:"120日",holSub:"土日祝+有給",employees:"約1.5万人",empSub:"連結国内",cap:"約1.3兆円",stock:"3,310円",stockSub:"(2026/03 概算)",allowance:"通勤/住宅/家族手当"},
      {name:"レノバ",score:82,tags:["再エネ","成長株","洋上風力"],special:"再エネ専門",salary:"約640万円",salSub:"初年度：約25万/月",holiday:"125日",holSub:"土日祝+有給",employees:"約350人",empSub:"単体(少数精鋭)",cap:"約500億円",stock:"1,200円",stockSub:"(2026/03 概算)",allowance:"通勤/書籍/フレックス"},
      {name:"東芝エネルギーシステム",score:80,tags:["原子力","水力","インフラ"],special:"原発保守",salary:"約751万円",salSub:"初年度：約24万/月",holiday:"120日",holSub:"土日祝",employees:"約7,000人",empSub:"単体",cap:"(東芝傘下)",stock:"(東芝HD)",stockSub:"東芝グループ傘下",allowance:"通勤/住宅/家族/資格手当"},
    ],
    newsItems:[
      {tag:"hot",tagText:"注目",time:"1時間前",title:"日本政府が原子力発電の再稼働を加速、電力大手の収益改善と脱炭素が同時進行",summary:"エネルギー安全保障と脱炭素の両立に向け、原発再稼働と再生可能エネルギー拡大が政策の両輪に。",sentiment:"+69",sentClass:"sentiment-pos"},
      {tag:"trend",tagText:"トレンド",time:"4時間前",title:"洋上風力発電の国内市場が急拡大、2030年に10GW目標で関連企業が活況",summary:"政府の再エネ目標達成に向け、洋上風力への投資が加速。建設・維持管理の技術者需要が急増中。",sentiment:"+78",sentClass:"sentiment-pos"},
      {tag:"new",tagText:"新着",time:"8時間前",title:"全固体電池の量産化が近づき、EVシフトに向けたエネルギー貯蔵技術への注目が高まる",summary:"出光興産・トヨタが連携する全固体電池が2027年量産開始へ向けて進展。業界の構造変化が加速。",sentiment:"+82",sentClass:"sentiment-pos"},
      {tag:"warn",tagText:"注意",time:"2日前",title:"電力自由化後の新電力倒産が続出、エネルギー小売の事業リスクが顕在化",summary:"卸電力市場の価格高騰と燃料費上昇のダブルパンチで、体力のない新電力が次々と事業撤退。",sentiment:"-52",sentClass:"sentiment-neg"},
    ]
  }
};

let curInd='it', curCo=null;
const cache={};

const PROMPTS={
  about: c=>`就活生向けに「${c.name}」(${c.indName}業界)の会社概略を300字程度で書いてください。事業内容・業界ポジション・強み・就活生が知るべきポイントを含めてください。`,
  news:  c=>`就活生向けに「${c.name}」(${c.indName})の2025〜2026年の動向を以下の形式でまとめてください。\n【最近の主なトピック】\n・（2〜3件、各2文）\n【業績・財務】\n（2文）\n【就活生への示唆】\n（2文）`,
  sns:   c=>`「${c.name}」のSNS・口コミ評価を就活生向けに分析してください。\n【ポジティブな評判】\n・（3点）\n【ネガティブな評判】\n・（3点）\n【OpenWork評価】★?/5\n【転職会議評価】★?/5\n【社員のリアルな声】（2文）`,
  sel:   c=>`「${c.name}」(${c.indName})の2026〜2027年度新卒採用の選考情報を書いてください。\n【採用スケジュール】\n・インターン募集・本選考エントリー・ES締切・内定時期\n【採用情報】採用人数・対象学部・文理\n【選考フロー】番号付きで\n【採用職種】箇条書き3〜5つ\n【注意点】2文`,
  str:   c=>`「${c.name}」(${c.indName})の新卒採用選考対策を書いてください。\n【求める人物像】3点\n【ES対策】よく問われる設問と書き方2〜3点\n【Webテスト対策】種類と対策2文\n【面接・GD対策】よく聞かれる質問と対策3点\n【志望動機のポイント】3文\n【差別化のコツ】2文`
};

async function callAI(prompt){
  const res = await fetch("/functions/claude", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ prompt })
  });
  if(!res.ok){
    const e = await res.json().catch(()=>({}));
    throw new Error(e.error || "HTTP " + res.status);
  }
  const d = await res.json();
  if(!d.text) throw new Error("応答が空でした");
  return d.text;
}

</script>

</body>
</html>