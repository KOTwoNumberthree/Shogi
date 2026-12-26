<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>将棋 — オフライン対局</title>
<link rel="icon" href="data:,">
<style>
:root{
  --bg:#0c111c; --bg2:#141b2a; --panel:#182134; --line:#2c3850; --text:#e8e4d8; --sub:#9ba6bd;
  --accent:#c9a35b; --red:#e0503f; --ok:#5fb98a; --cw:44px; --ch:48px;
  --mincho:"Yu Mincho","YuMincho","Hiragino Mincho ProN","Noto Serif CJK JP","MS Mincho",serif;
}
*{box-sizing:border-box;margin:0;padding:0}
html,body{background:var(--bg);color:var(--text);font-family:"Hiragino Kaku Gothic ProN","Yu Gothic UI","Meiryo",sans-serif;font-size:14px}
body{min-height:100vh;background-image:radial-gradient(ellipse at 30% 0%,#1c2740 0%,transparent 60%);-webkit-tap-highlight-color:transparent}
button,select,input,textarea{font:inherit;color:inherit}
button{background:linear-gradient(#263250,#1b2439);border:1px solid #3a486a;border-radius:6px;padding:6px 10px;cursor:pointer;white-space:nowrap}
button:hover:not(:disabled){border-color:var(--accent)}
button:disabled{opacity:.38;cursor:default}
button.primary{background:linear-gradient(#d8b36a,#a98440);color:#1a1205;border-color:#e6c580;font-weight:bold}
button.lit{background:linear-gradient(#e2614f,#a3291c);border-color:#ffb3a8;color:#fff;animation:pulse 1.1s infinite}
select,input[type=number],textarea{background:#0e1524;border:1px solid var(--line);border-radius:6px;padding:5px 8px}
[hidden]{display:none!important}

header{display:flex;align-items:center;gap:8px;padding:6px 10px;border-bottom:1px solid var(--line);min-height:44px}
header h1{font-family:var(--mincho);font-size:20px;letter-spacing:.3em;color:var(--accent)}
#checkBadge{background:var(--red);color:#fff;border-radius:99px;padding:1px 10px;font-weight:bold;font-size:12px}
header .sp{flex:1}
header button{padding:4px 8px}
#soundBox{display:flex;align-items:center;gap:8px;background:var(--panel);border:1px solid #3a486a;border-radius:8px;padding:2px 12px 2px 2px}
#btnMute{display:flex;align-items:center;justify-content:center;width:34px;height:28px;padding:0;color:var(--accent)}
.icon{width:20px;height:20px;fill:none;stroke:currentColor;stroke-width:1.8;stroke-linecap:round}
#volume{width:80px}
input[type=range]{-webkit-appearance:none;appearance:none;background:transparent;height:24px;cursor:pointer}
input[type=range]::-webkit-slider-runnable-track{height:6px;border-radius:3px;border:1px solid #3a486a;background:linear-gradient(90deg,var(--accent) var(--v,50%),#0e1524 var(--v,50%))}
input[type=range]::-webkit-slider-thumb{-webkit-appearance:none;width:15px;height:18px;margin-top:-7px;background:linear-gradient(135deg,#fbe6b4,#c9953f);clip-path:polygon(50% 0,88% 18%,100% 100%,0 100%,12% 18%)}
input[type=range]::-moz-range-track{height:6px;border-radius:3px;border:1px solid #3a486a;background:#0e1524}
input[type=range]::-moz-range-progress{height:6px;border-radius:3px;background:var(--accent)}
input[type=range]::-moz-range-thumb{width:15px;height:18px;border:0;border-radius:3px;background:linear-gradient(135deg,#fbe6b4,#c9953f)}
input[type=radio],input[type=checkbox]{accent-color:var(--accent)}
input[type=file]{color:var(--sub);max-width:100%}
input[type=file]::file-selector-button{font:inherit;color:var(--text);background:linear-gradient(#263250,#1b2439);border:1px solid #3a486a;border-radius:6px;padding:6px 10px;margin-right:8px;cursor:pointer}
button:focus-visible,input:focus-visible,select:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
select{color-scheme:dark}
input[type=number],textarea{color-scheme:dark}
.rotated{transform:rotate(180deg)}
.rotated .piece.rot svg{transform:none;filter:drop-shadow(1px 2px 1px rgba(40,20,0,.45))}
.fctl,#btnFaceMenu{display:none}
body.face .fctl{display:flex;gap:6px;width:calc(var(--cw)*9 + 32px)}
body.face .fctl button{flex:1;min-height:40px}
body.face #btnFaceMenu{display:block}
body.face #right,body.face #evalWrap{display:none}
body.face main{flex-direction:column;align-items:center}
body.face #boardCol{align-items:center}
#resMirror{border-bottom:1px solid var(--line);padding-bottom:10px;margin-bottom:12px;font-size:16px;font-weight:bold}
.banner{display:flex;flex-wrap:wrap;gap:8px;align-items:center;justify-content:center;padding:6px 10px;background:#3b3015;border-bottom:1px solid var(--accent)}
#viewBanner{background:#1d3550}

main{display:flex;gap:16px;justify-content:center;align-items:flex-start;padding:10px}
#left{display:flex;gap:8px;align-items:stretch}
#right{width:390px;max-width:100%;display:flex;flex-direction:column;gap:8px}

#evalWrap{width:30px;display:flex;flex-direction:column;align-items:center;gap:4px}
#evalBar{position:relative;flex:1;width:18px;background:#e9e6dc;border-radius:4px;overflow:hidden;border:1px solid #555}
#evalFill{position:absolute;left:0;right:0;bottom:0;height:50%;background:#20242e;transition:height .4s,width .4s}
#evalBar.flip #evalFill{bottom:auto;top:0}
#evalBar::after{content:"";position:absolute;left:0;right:0;top:50%;height:2px;background:var(--red)}
#evalText{font-size:10px;color:var(--sub);text-align:center;white-space:nowrap}

#boardCol{display:flex;flex-direction:column;gap:6px}
.pbar{display:flex;align-items:center;gap:8px;background:var(--panel);border:1px solid var(--line);border-radius:8px;padding:3px 8px;min-height:44px;width:calc(var(--cw)*9 + 32px)}
.pbar.turn{border-color:var(--accent);box-shadow:0 0 0 1px var(--accent) inset}
.pinfo{font-size:12px;line-height:1.35;white-space:nowrap}
.pinfo b{display:block;font-size:13px}
.slot{flex:1;min-width:0}
.clock{font-variant-numeric:tabular-nums;font-size:18px;font-weight:bold;text-align:right;white-space:nowrap}
.clock small{display:block;font-size:10px;color:var(--sub);font-weight:normal}
.clock.warn{color:#fff;background:var(--red);border-radius:6px;padding:0 6px}

#boardFrame{padding:4px 6px 8px 8px;border-radius:8px;background:linear-gradient(135deg,#d9a85a,#b98234 60%,#cf9d4e);box-shadow:0 8px 24px #000a,inset 0 0 0 1px #f3d395}
#files{display:grid;grid-template-columns:repeat(9,var(--cw));height:14px;font-size:10px;color:#3a2408;text-align:center;line-height:14px}
#boardRow{display:flex}
#ranks{display:grid;grid-template-rows:repeat(9,var(--ch));width:16px;font-size:10px;color:#3a2408;align-items:center;justify-items:center;font-family:var(--mincho)}
#board{position:relative;display:grid;grid-template-columns:repeat(9,var(--cw));grid-template-rows:repeat(9,var(--ch));
  border-top:1px solid #4a2f0c;border-left:1px solid #4a2f0c;
  background:repeating-linear-gradient(92deg,transparent 0 7px,rgba(120,70,10,.07) 7px 9px,transparent 9px 17px,rgba(255,235,180,.12) 17px 20px),
  repeating-linear-gradient(88deg,transparent 0 23px,rgba(110,60,5,.08) 23px 25px,transparent 25px 41px),
  linear-gradient(100deg,#e8bf74,#dba95a 40%,#e6b96c 70%,#d6a352);
  touch-action:manipulation;user-select:none}
.cell{position:relative;border-right:1px solid #4a2f0c;border-bottom:1px solid #4a2f0c;cursor:pointer}
.star{position:absolute;width:6px;height:6px;border-radius:50%;background:#2c1a04;transform:translate(-50%,-50%);pointer-events:none}
.cell.last{background:rgba(255,120,30,.34)}
.cell.lastFrom{background:rgba(255,140,40,.18)}
.cell.sel{background:rgba(60,150,90,.55)}
.cell.tgt::before{content:"";position:absolute;left:50%;top:50%;width:28%;aspect-ratio:1;border-radius:50%;background:rgba(30,110,70,.6);transform:translate(-50%,-50%);z-index:3;pointer-events:none}
.cell.tgt.cap::before{width:88%;background:transparent;border:3px solid rgba(190,40,30,.75)}
.cell.check{animation:checkPulse .9s infinite}
.cell.hintFrom{box-shadow:inset 0 0 0 3px #1f6fd0}
.cell.hintTo{box-shadow:inset 0 0 0 3px #1f6fd0;background:rgba(40,120,230,.4)}
@keyframes checkPulse{0%,100%{background:rgba(220,30,20,.25)}50%{background:rgba(230,30,20,.75)}}
@keyframes pulse{50%{filter:brightness(1.35)}}

.piece{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;pointer-events:none;z-index:1}
.piece svg{width:96%;height:96%;overflow:visible;filter:drop-shadow(1px 2px 1px rgba(40,20,0,.45))}
.piece text{font-family:var(--mincho);font-weight:bold;fill:#1d1206;text-anchor:middle}
.piece.pro text{fill:#c0200f}
.piece.rot svg{transform:rotate(180deg);filter:drop-shadow(-1px -2px 1px rgba(40,20,0,.45))}
.piece.moving{z-index:5;transition:transform .22s ease-out}

.hand{display:flex;flex-wrap:wrap;gap:2px;align-items:center;min-height:38px;padding:2px 4px;border-radius:6px;
  background:repeating-linear-gradient(91deg,transparent 0 9px,rgba(80,45,5,.12) 9px 11px),linear-gradient(#b9823a,#a06c2a);box-shadow:inset 0 1px 4px #0007}
.hp{position:relative;width:34px;height:36px;cursor:pointer;border-radius:4px}
.hp.sel{background:rgba(60,170,100,.75)}
.hp .badge{position:absolute;right:-2px;bottom:-1px;z-index:2;min-width:15px;height:15px;border-radius:8px;background:#7c170d;color:#fff;font-size:10px;font-weight:bold;line-height:15px;text-align:center;border:1px solid #ffd9b0}
.hand .lbl{font-size:10px;color:#2a1803;margin-right:2px}
.handRow{margin-bottom:4px}

.box{background:var(--panel);border:1px solid var(--line);border-radius:8px;padding:8px}
.box h3{font-size:12px;color:var(--accent);margin-bottom:4px;font-weight:bold}
.btns{display:flex;flex-wrap:wrap;gap:6px}
#controls button{flex:1 0 auto}
#think{font-size:12px;line-height:1.6;min-height:52px}
#thinkMove{font-size:15px;font-weight:bold}
#tabs{display:none}
#kifuList{height:200px;overflow-y:auto;font-variant-numeric:tabular-nums;border:1px solid var(--line);border-radius:6px;margin-top:6px;background:#0f1626}
.kr{display:flex;gap:8px;padding:2px 8px;cursor:pointer}
.kr:hover{background:#22304c}
.kr.cur{background:#6a5220}
.kr span:first-child{width:34px;text-align:right;color:var(--sub)}
.kr span:last-child{margin-left:auto;color:var(--sub);font-size:11px}
#graph{width:100%;height:150px;display:block;background:#0f1626;border-radius:6px;cursor:crosshair}

.modal{position:fixed;inset:0;background:rgba(3,6,12,.78);display:flex;align-items:center;justify-content:center;z-index:50;padding:10px}
.dlg{background:var(--bg2);border:1px solid var(--accent);border-radius:12px;width:560px;max-width:100%;max-height:94vh;overflow:auto;padding:16px;box-shadow:0 20px 60px #000c}
.dlg h2{font-family:var(--mincho);color:var(--accent);margin-bottom:10px;letter-spacing:.12em;font-size:20px}
.dlg.small{width:380px;text-align:center}
.row{display:flex;flex-wrap:wrap;gap:6px 10px;align-items:center;margin:8px 0}
.row>label.h{width:110px;color:var(--sub)}
.dlg .foot{display:flex;gap:8px;justify-content:flex-end;flex-wrap:wrap;margin-top:12px}
.dlg.small .foot{justify-content:center}
textarea{width:100%;height:120px;font-family:ui-monospace,Consolas,monospace;font-size:12px;resize:vertical}
.itabs button.on{background:var(--accent);color:#1a1205}
#ioError{color:#ff9b8f;white-space:pre-wrap;margin-top:6px}
table{width:100%;border-collapse:collapse;font-variant-numeric:tabular-nums;font-size:12px}
td,th{border-bottom:1px solid var(--line);padding:4px;text-align:right}
td:first-child,th:first-child{text-align:left}
#promo{position:fixed;z-index:40;display:flex;gap:4px;background:#111a2c;border:2px solid var(--accent);border-radius:8px;padding:4px;box-shadow:0 8px 24px #000c}
#promo button{display:flex;flex-direction:column;align-items:center;padding:4px;font-weight:bold}
#promo .pv{position:relative;width:44px;height:48px}
#promoShade{position:fixed;inset:0;z-index:39}
#toast{position:fixed;left:50%;bottom:74px;transform:translateX(-50%);background:#000d;border:1px solid var(--accent);border-radius:8px;padding:8px 16px;z-index:60;max-width:92vw;text-align:center}
.coins{display:flex;gap:6px;justify-content:center;margin:10px 0}
.coins span{width:40px;height:44px;display:flex;align-items:center;justify-content:center;background:#e8c887;color:#1d1206;font-family:var(--mincho);font-size:22px;font-weight:bold;clip-path:polygon(50% 0,85% 16%,100% 100%,0 100%,15% 16%)}
.coins span.to{color:#c0200f}

@media (max-width:959px){
  header h1{font-size:16px;letter-spacing:.1em}
  #volume{width:54px}
  header{gap:5px;padding:6px}
  #statusText{font-size:11px}
  #soundBox{gap:4px;padding-right:8px}
  body.face header h1,body.face #statusText,body.face #checkBadge{display:none}
  main{flex-direction:column;align-items:center;gap:6px;padding:4px}
  #left{flex-direction:column;gap:4px;align-items:center}
  #evalWrap{width:calc(var(--cw)*9 + 32px);flex-direction:row;height:16px}
  #evalBar{height:12px;width:auto;background:#e9e6dc}
  #evalFill{top:0;bottom:0;right:auto;height:auto;width:50%}
  #evalBar.flip #evalFill{left:auto;right:0;top:0;bottom:0}
  #evalBar::after{top:0;bottom:0;left:50%;right:auto;width:2px;height:auto}
  #boardCol{gap:3px}
  .pbar{padding:2px 4px;gap:4px;min-height:46px}
  .pinfo{font-size:10px;max-width:58px;overflow:hidden}
  .pinfo b{font-size:11px}
  .clock{font-size:14px}
  .hand{gap:0;min-height:38px;padding:1px 2px}
  .hp{width:26px;height:30px}
  .hand .lbl{display:none}
  #right{width:100%;max-width:520px;padding-bottom:50px}
  #handsPanel{display:none}
  #controls{padding:4px}
  #controls{display:grid;grid-template-columns:repeat(7,1fr);gap:3px}
  #controls button{padding:6px 0;font-size:11px;min-height:40px;white-space:normal;line-height:1.2;min-width:0}
  #tabs{display:flex;position:fixed;left:0;right:0;bottom:0;z-index:30;background:var(--bg2);border-top:1px solid var(--line)}
  #tabs button{flex:1;border-radius:0;border:0;padding:12px 2px;background:transparent}
  #tabs button.on{color:var(--accent);border-top:2px solid var(--accent)}
  .sec:not(.on){display:none}
}
@media (min-width:960px){ #secStats{display:none} #kifuList{height:180px} }
</style>
</head>
<body>
<svg width="0" height="0" style="position:absolute" aria-hidden="true">
  <defs><linearGradient id="tsuge" x1="0" y1="0" x2="1" y2="1">
    <stop offset="0" stop-color="#fbe6b4"/><stop offset=".5" stop-color="#edcb85"/><stop offset="1" stop-color="#d3a558"/>
  </linearGradient></defs>
</svg>

<div id="resumeBanner" class="banner" hidden>
  <span>前回の対局が途中です。</span>
  <button id="btnResume" class="primary">前回の対局を再開する</button><button id="btnDiscard">破棄する</button>
</div>
<header>
  <h1>将棋</h1>
  <span id="statusText"></span><span id="checkBadge" hidden>王手！</span>
  <span class="sp"></span>
  <button id="btnText" title="駒の文字表記を切替">二字</button>
  <button id="btnFaceMenu" class="openLobby">対局設定</button>
  <div id="soundBox"><button id="btnMute" title="ミュート" aria-label="ミュート"></button>
  <input id="volume" type="range" min="0" max="100" aria-label="音量"></div>
</header>
<div id="viewBanner" class="banner" hidden>
  <span id="viewMsg"></span>
  <button id="btnLatest">最新手へ戻る</button><button id="btnRestart">この局面から対局再開（以降を上書き）</button>
</div>

<main>
  <section id="left">
    <div id="evalWrap"><div id="evalBar"><div id="evalFill"></div></div><span id="evalText"></span></div>
    <div id="boardCol">
      <div class="fctl rotated" id="faceTop"><button>待った</button><button>投了</button><button>入玉宣言</button></div>
      <div class="pbar" id="barTop"><div class="pinfo"></div><div class="slot"></div><div class="clock"></div></div>
      <div id="boardFrame"><div id="files"></div><div id="boardRow"><div id="board"></div><div id="ranks"></div></div></div>
      <div class="pbar" id="barBot"><div class="pinfo"></div><div class="slot"></div><div class="clock"></div></div>
      <div class="fctl" id="faceBot"><button>待った</button><button>投了</button><button>入玉宣言</button></div>
    </div>
  </section>

  <section id="right">
    <div id="handsPanel" class="box"><h3>持ち駒（駒台）</h3><div id="slotTop" class="handRow"></div><div id="slotBot" class="handRow"></div></div>
    <div id="controls" class="box btns">
      <button id="btnUndo" title="Z">待った</button>
      <button id="btnRedo" title="Y">やり直し</button>
      <button id="btnHint" title="H">ヒント</button>
      <button id="btnResign">投了</button>
      <button id="btnDeclare" disabled>入玉宣言</button>
      <button id="btnFlip" title="F">反転</button>
      <button id="btnNew" class="primary">新規対局</button>
    </div>
    <div id="watchCtl" class="box" hidden>
      <h3>観戦コントロール</h3>
      <div class="btns">
        <button id="btnPause" title="Space">一時停止</button><button id="btnStep">1手進める</button>
        <button id="btnTakeS">先手を引き継ぐ</button><button id="btnTakeG">後手を引き継ぐ</button>
      </div>
      <div class="row"><label for="delay">手番間の待ち</label><input id="delay" type="range" min="3" max="20"><span id="delayText"></span></div>
    </div>
    <div id="think" class="box">
      <div id="thinkHead">思考情報</div>
      <div id="thinkMove"></div>
      <div id="thinkSub"></div>
      <button id="btnForce" hidden>今すぐ指させる</button>
    </div>

    <div id="secKifu" class="sec box on">
      <h3>棋譜</h3>
      <div class="btns"><button id="navFirst">|&lt;</button><button id="navPrev">&lt;</button><button id="navNext">&gt;</button><button id="navLast">&gt;|</button></div>
      <div id="kifuList"></div>
    </div>
    <div id="secGraph" class="sec box">
      <h3>評価値の推移（上が先手有利）</h3>
      <svg id="graph" viewBox="0 0 600 180" preserveAspectRatio="none"></svg>
      <div id="graphNote"></div>
    </div>
    <div id="secIO" class="sec box">
      <h3>棋譜入出力・戦績</h3>
      <div class="btns"><button class="openIO">KIF / CSA / SFEN 入出力</button><button class="openStats">戦績・バックアップ</button></div>
    </div>
    <div id="secStats" class="sec box">
      <h3>戦績・設定</h3>
      <div class="btns"><button class="openStats">戦績・バックアップ</button><button class="openLobby">対局設定・新規対局</button><button id="btnText2">駒の文字表記を切替</button></div>
    </div>
    <nav id="tabs">
      <button data-tab="secKifu" class="on">棋譜</button><button data-tab="secGraph">グラフ</button>
      <button data-tab="secIO">入出力</button><button data-tab="secStats">戦績・設定</button>
    </nav>
  </section>
</main>

<div id="mLobby" class="modal" hidden><div class="dlg">
  <h2>対局設定</h2>
  <div class="row"><label class="h">対局モード</label>
    <label><input type="radio" name="mode" value="cpu"> CPU対戦（1人用）</label>
    <label><input type="radio" name="mode" value="pvp"> 2人対戦（この端末で交互に指す）</label>
    <label><input type="radio" name="mode" value="watch"> CPU同士の観戦</label></div>
  <div class="row pvpOnly"><label class="h">座り方</label>
    <label><input type="radio" name="seat" value="face"> 向かい合って指す（端末を間に置く）</label>
    <label><input type="radio" name="seat" value="turn"> 同じ向きで交代（盤が回転）</label></div>
  <div class="row cpuOnly"><label class="h">あなたの手番</label>
    <label><input type="radio" name="turn" value="sente"> 先手</label>
    <label><input type="radio" name="turn" value="gote"> 後手</label>
    <label><input type="radio" name="turn" value="random"> 振り駒</label></div>
  <div class="row cpuOnly"><label class="h" for="cfgLevel">CPUの強さ</label><select id="cfgLevel" class="lv"></select></div>
  <div class="row watchOnly"><label class="h" for="cfgSente">先手CPU</label><select id="cfgSente" class="lv"></select></div>
  <div class="row watchOnly"><label class="h" for="cfgGote">後手CPU</label><select id="cfgGote" class="lv"></select></div>
  <div class="row"><label class="h" for="cfgTime">持ち時間</label><select id="cfgTime">
    <option value="unlimited">時間無制限</option><option value="3m">3分切れ負け</option><option value="10m">10分切れ負け</option>
    <option value="10m30">10分＋秒読み30秒</option><option value="1m10">1分＋秒読み10秒</option><option value="custom">カスタム</option></select></div>
  <div class="row" id="customTime"><label class="h">カスタム</label>
    持ち時間<input type="number" id="cfgMain" min="0" max="600" style="width:76px">分
    秒読み<input type="number" id="cfgByo" min="0" max="600" style="width:76px">秒</div>
  <div class="row"><label class="h" for="cfgUndo">待った</label><select id="cfgUndo">
    <option value="unlimited">無制限</option><option value="3">3回まで</option><option value="0">禁止</option></select></div>
  <div class="row"><label class="h">真剣勝負</label><label><input type="checkbox" id="cfgSerious"> 対局中はヒント・評価値バー・グラフを隠す</label></div>
  <div class="row"><label class="h" for="cfgMax">引き分け上限</label><select id="cfgMax">
    <option value="256">256手</option><option value="500">500手</option><option value="0">無制限</option></select></div>
  <div class="row"><label class="h" for="cfgText">駒の文字</label><select id="cfgText">
    <option value="two">二文字（玉将・歩兵）</option><option value="one">一文字（玉・歩）</option></select></div>
  <div class="foot"><button class="openIO">棋譜・局面を読み込む</button><button class="openStats">戦績</button>
    <button data-close>閉じる</button><button id="btnStart" class="primary">対局開始</button></div>
</div></div>

<div id="mIO" class="modal" hidden><div class="dlg">
  <h2>棋譜入出力</h2>
  <div class="btns itabs"><button data-f="kif" class="on">KIF</button><button data-f="csa">CSA</button><button data-f="sfen">SFEN</button></div>
  <h3 style="margin-top:10px">エクスポート</h3>
  <textarea id="ioOut" readonly></textarea>
  <div id="sfenNow"></div>
  <div class="btns"><button id="btnCopy">コピー</button><button id="btnDownload">ファイル保存</button></div>
  <h3 style="margin-top:12px">インポート</h3>
  <textarea id="ioIn" placeholder="ここに棋譜または局面を貼り付けてください"></textarea>
  <div class="row"><input type="file" id="ioFile" accept=".kif,.kifu,.csa,.sfen,.txt"></div>
  <div class="btns"><button id="btnImportReview" class="primary">読み込んで感想戦</button><button id="btnImportPlay">読み込んでCPUと対局</button><button id="btnImportPvp">読み込んで2人対戦</button><button data-close>閉じる</button></div>
  <div id="ioError" role="alert"></div>
</div></div>

<div id="mStats" class="modal" hidden><div class="dlg">
  <h2>戦績</h2>
  <div style="overflow-x:auto"><table id="statsTable"></table></div>
  <div class="foot">
    <button id="btnStatsReset">戦績リセット</button><button id="btnBackup">JSONバックアップ</button>
    <button id="btnRestore">JSONから復元</button><input type="file" id="restoreFile" accept=".json" hidden><button data-close>閉じる</button>
  </div>
</div></div>

<div id="mConfirm" class="modal" hidden style="z-index:55"><div class="dlg small">
  <h2 id="cfTitle">確認</h2><div id="cfBody"></div>
  <div class="foot"><button id="cfCancel">キャンセル</button><button id="cfOk" class="primary">OK</button></div>
</div></div>

<div id="mResult" class="modal" hidden><div class="dlg small">
  <div id="resMirror" class="rotated" hidden><p id="resMirrorText"></p></div>
  <h2 id="resTitle"></h2><p id="resBody"></p>
  <div class="foot"><button id="btnReview" class="primary">感想戦へ</button><button class="openIO">棋譜を保存</button><button class="openLobby">新規対局</button></div>
</div></div>

<div id="promoShade" hidden></div>
<div id="promo" hidden></div>
<div id="toast" hidden></div>
<script>
function createShogiEngine() {
  'use strict';
  /* ===== 定数・座標: sq = row*9+col, row0=一段, col0=9筋 ===== */
  const SENTE = 1, GOTE = -1;
  const FU = 1, KY = 2, KE = 3, GI = 4, KI = 5, KA = 6, HI = 7, OU = 8, TO = 9, NY = 10, NK = 11, NG = 12, UM = 14, RY = 15;
  const START_SFEN = 'lnsgkgsnl/1r5b1/ppppppppp/9/9/9/PPPPPPPPP/1B5R1/LNSGKGSNL b - 1';
  const MATE = 30000, MATE_BOUND = 29000, INF = 32000, MAXPLY = 48;
  const ZEN = ['', '１', '２', '３', '４', '５', '６', '７', '８', '９'];
  const KAN = ['', '一', '二', '三', '四', '五', '六', '七', '八', '九'];
  const NAME = [];
  NAME[FU] = '歩'; NAME[KY] = '香'; NAME[KE] = '桂'; NAME[GI] = '銀'; NAME[KI] = '金'; NAME[KA] = '角'; NAME[HI] = '飛'; NAME[OU] = '玉';
  NAME[TO] = 'と'; NAME[NY] = '成香'; NAME[NK] = '成桂'; NAME[NG] = '成銀'; NAME[UM] = '馬'; NAME[RY] = '龍';
  const CSA = [];
  ['FU', 'KY', 'KE', 'GI', 'KI', 'KA', 'HI', 'OU', 'TO', 'NY', 'NK', 'NG', '', 'UM', 'RY'].forEach((c, i) => { if (c) CSA[i + 1] = c; });
  const LETTER = ['', 'P', 'L', 'N', 'S', 'G', 'B', 'R', 'K'];
  const MAXCOUNT = [0, 18, 4, 4, 4, 4, 2, 2, 2];

  const rowOf = sq => (sq / 9) | 0;
  const colOf = sq => sq % 9;
  const cidx = c => (c > 0 ? 0 : 1);
  const unpromoted = t => (t > 8 ? t - 8 : t);
  const canPromoteType = t => t <= HI && t !== KI;
  const inZone = (c, sq) => (c > 0 ? sq < 27 : sq >= 54);
  const isDeadSquare = (c, t, sq) => {
    const r = c > 0 ? rowOf(sq) : 8 - rowOf(sq);
    return ((t === FU || t === KY) && r === 0) || (t === KE && r <= 1);
  };
  const mkMove = (from, to, promo) => to | (from << 7) | (promo << 14);
  const mvTo = m => m & 127;
  const mvFrom = m => (m >> 7) & 127;
  const mvPromo = m => (m >> 14) & 1;
  const isDrop = m => mvFrom(m) >= 81;

  /* ===== 移動テーブル ===== */
  const DIRS = [[-1, 0], [-1, 1], [0, 1], [1, 1], [1, 0], [1, -1], [0, -1], [-1, -1]];
  const RAY = [];
  for (let sq = 0; sq < 81; sq++) {
    RAY[sq] = DIRS.map(([dr, dc]) => {
      const a = [];
      let r = rowOf(sq) + dr, c = colOf(sq) + dc;
      while (r >= 0 && r < 9 && c >= 0 && c < 9) { a.push(r * 9 + c); r += dr; c += dc; }
      return a;
    });
  }
  const KNIGHT = [[], []];
  [SENTE, GOTE].forEach(color => {
    for (let sq = 0; sq < 81; sq++) {
      const a = [], r = rowOf(sq) - 2 * color;
      if (r >= 0 && r < 9) for (const dc of [-1, 1]) { const c = colOf(sq) + dc; if (c >= 0 && c < 9) a.push(r * 9 + c); }
      KNIGHT[cidx(color)][sq] = a;
    }
  });
  const gold = [0, 1, 2, 4, 6, 7], diag = [1, 3, 5, 7], orth = [0, 2, 4, 6];
  const STEP_DEF = { 1: [0], 4: [0, 1, 3, 5, 7], 5: gold, 8: [0, 1, 2, 3, 4, 5, 6, 7], 9: gold, 10: gold, 11: gold, 12: gold, 14: orth, 15: diag };
  const SLIDE_DEF = { 2: [0], 6: diag, 7: orth, 14: diag, 15: orth };
  const STEPS = [[], []], SLIDES = [[], []], CANSTEP = [[], []], CANSLIDE = [[], []];
  for (let ci = 0; ci < 2; ci++) {
    for (let t = 1; t <= 15; t++) {
      const rot = d => (ci ? (d + 4) % 8 : d);
      STEPS[ci][t] = (STEP_DEF[t] || []).map(rot);
      SLIDES[ci][t] = (SLIDE_DEF[t] || []).map(rot);
      CANSTEP[ci][t] = []; CANSLIDE[ci][t] = [];
      for (let d = 0; d < 8; d++) {
        CANSLIDE[ci][t][d] = SLIDES[ci][t].indexOf(d) >= 0;
        CANSTEP[ci][t][d] = CANSLIDE[ci][t][d] || STEPS[ci][t].indexOf(d) >= 0;
      }
    }
  }

  /* ===== Zobrist (Uint32 2本 = 64bit相当) ===== */
  let seed = 0x9e3779b9;
  const rand32 = () => { seed ^= seed << 13; seed >>>= 0; seed ^= seed >>> 17; seed ^= seed << 5; seed >>>= 0; return seed; };
  const ZB_HI = new Uint32Array(81 * 32), ZB_LO = new Uint32Array(81 * 32);
  const ZH_HI = new Uint32Array(2 * 8 * 19), ZH_LO = new Uint32Array(2 * 8 * 19);
  for (let i = 0; i < ZB_HI.length; i++) { ZB_HI[i] = rand32(); ZB_LO[i] = rand32(); }
  for (let i = 0; i < ZH_HI.length; i++) { if (i % 19) { ZH_HI[i] = rand32(); ZH_LO[i] = rand32(); } }
  const ZS_HI = rand32(), ZS_LO = rand32();
  const zb = (sq, p) => sq * 32 + p + 16;
  const zh = (ci, t, n) => (ci * 8 + t) * 19 + n;

  function computeHash(pos) {
    let hi = 0, lo = 0;
    for (let sq = 0; sq < 81; sq++) { const p = pos.board[sq]; if (p) { hi ^= ZB_HI[zb(sq, p)]; lo ^= ZB_LO[zb(sq, p)]; } }
    for (let ci = 0; ci < 2; ci++) for (let t = 1; t < 8; t++) { const k = zh(ci, t, pos.hands[ci][t]); hi ^= ZH_HI[k]; lo ^= ZH_LO[k]; }
    if (pos.turn === GOTE) { hi ^= ZS_HI; lo ^= ZS_LO; }
    pos.hi = hi >>> 0; pos.lo = lo >>> 0;
  }
  function findKings(pos) {
    pos.king = [-1, -1];
    for (let sq = 0; sq < 81; sq++) { const p = pos.board[sq]; if (p === OU) pos.king[0] = sq; else if (p === -OU) pos.king[1] = sq; }
  }
  function clonePos(p) {
    return { board: new Int8Array(p.board), hands: [new Int8Array(p.hands[0]), new Int8Array(p.hands[1])], turn: p.turn,
      moveNo: p.moveNo, hi: p.hi, lo: p.lo, king: p.king.slice(), stack: [] };
  }

  /* ===== 利き・王手 ===== */
  function attacked(pos, sq, by) {
    if (sq < 0) return false;
    const b = pos.board, ci = cidx(by), rays = RAY[sq];
    for (let d = 0; d < 8; d++) {
      const ray = rays[d];
      for (let k = 0; k < ray.length; k++) {
        const p = b[ray[k]];
        if (p === 0) continue;
        if (p * by > 0) {
          const r = (d + 4) & 7, t = p * by;
          if (k === 0 ? CANSTEP[ci][t][r] : CANSLIDE[ci][t][r]) return true;
        }
        break;
      }
    }
    const nr = rowOf(sq) + 2 * by;
    if (nr >= 0 && nr < 9) {
      const c = colOf(sq);
      if (c > 0 && b[nr * 9 + c - 1] === KE * by) return true;
      if (c < 8 && b[nr * 9 + c + 1] === KE * by) return true;
    }
    return false;
  }
  const inCheck = (pos, color) => attacked(pos, pos.king[cidx(color)], -color);

  /* ===== 指し手の適用・巻き戻し ===== */
  function setHand(pos, ci, t, n) {
    const a = zh(ci, t, pos.hands[ci][t]), b = zh(ci, t, n);
    pos.hi = (pos.hi ^ ZH_HI[a] ^ ZH_HI[b]) >>> 0; pos.lo = (pos.lo ^ ZH_LO[a] ^ ZH_LO[b]) >>> 0;
    pos.hands[ci][t] = n;
  }
  function setSquare(pos, sq, p) {
    const o = pos.board[sq];
    if (o) { pos.hi = (pos.hi ^ ZB_HI[zb(sq, o)]) >>> 0; pos.lo = (pos.lo ^ ZB_LO[zb(sq, o)]) >>> 0; }
    if (p) { pos.hi = (pos.hi ^ ZB_HI[zb(sq, p)]) >>> 0; pos.lo = (pos.lo ^ ZB_LO[zb(sq, p)]) >>> 0; }
    pos.board[sq] = p;
  }
  function makeMove(pos, m) {
    const c = pos.turn, ci = cidx(c), from = mvFrom(m), to = mvTo(m);
    const cap = pos.board[to];
    pos.stack.push(pos.hi, pos.lo);
    if (from >= 81) {
      const t = from - 81;
      setHand(pos, ci, t, pos.hands[ci][t] - 1);
      setSquare(pos, to, t * c);
    } else {
      const p = pos.board[from];
      if (cap) { const t = unpromoted(cap * -c); if (t !== OU) setHand(pos, ci, t, pos.hands[ci][t] + 1); }
      setSquare(pos, from, 0);
      setSquare(pos, to, mvPromo(m) ? p + 8 * c : p);
      if (p === OU * c) pos.king[ci] = to;
      if (cap === -OU * c) pos.king[1 - ci] = -1;
    }
    pos.turn = -c; pos.moveNo++;
    pos.hi = (pos.hi ^ ZS_HI) >>> 0; pos.lo = (pos.lo ^ ZS_LO) >>> 0;
    return cap;
  }
  function unmakeMove(pos, m, cap) {
    const c = -pos.turn, ci = cidx(c), from = mvFrom(m), to = mvTo(m);
    if (from >= 81) {
      pos.board[to] = 0;
      pos.hands[ci][from - 81]++;
    } else {
      let p = pos.board[to];
      if (mvPromo(m)) p -= 8 * c;
      pos.board[from] = p;
      pos.board[to] = cap;
      if (cap) { const t = unpromoted(cap * -c); if (t !== OU) pos.hands[ci][t]--; }
      if (p === OU * c) pos.king[ci] = from;
      if (cap === -OU * c) pos.king[1 - ci] = to;
    }
    pos.turn = c; pos.moveNo--;
    pos.lo = pos.stack.pop(); pos.hi = pos.stack.pop();
  }

  /* ===== 指し手生成 ===== */
  function addBoardMove(out, c, t, from, to) {
    if (canPromoteType(t) && (inZone(c, from) || inZone(c, to))) {
      out.push(mkMove(from, to, 1));
      if (!isDeadSquare(c, t, to)) out.push(mkMove(from, to, 0));
    } else out.push(mkMove(from, to, 0));
  }
  function pseudoMoves(pos, tacticalOnly) {
    const out = [], c = pos.turn, ci = cidx(c), b = pos.board;
    const push = (t, from, to) => {
      const q = b[to];
      if (q * c > 0) return;
      if (tacticalOnly && !q && !(canPromoteType(t) && (inZone(c, from) || inZone(c, to)))) return;
      addBoardMove(out, c, t, from, to);
    };
    for (let sq = 0; sq < 81; sq++) {
      const p = b[sq];
      if (p * c <= 0) continue;
      const t = p * c;
      if (t === KE) { for (const to of KNIGHT[ci][sq]) push(t, sq, to); continue; }
      const st = STEPS[ci][t];
      for (let i = 0; i < st.length; i++) { const ray = RAY[sq][st[i]]; if (ray.length) push(t, sq, ray[0]); }
      const sl = SLIDES[ci][t];
      for (let i = 0; i < sl.length; i++) {
        const ray = RAY[sq][sl[i]];
        for (let k = 0; k < ray.length; k++) { push(t, sq, ray[k]); if (b[ray[k]]) break; }
      }
    }
    if (tacticalOnly) return out;
    const hand = pos.hands[ci];
    let pawnFiles = 0;
    for (let sq = 0; sq < 81; sq++) if (b[sq] === FU * c) pawnFiles |= 1 << colOf(sq);
    for (let t = 1; t < 8; t++) {
      if (!hand[t]) continue;
      for (let to = 0; to < 81; to++) {
        if (b[to] || isDeadSquare(c, t, to)) continue;
        if (t === FU && (pawnFiles & (1 << colOf(to)))) continue;
        out.push(mkMove(81 + t, to, 0));
      }
    }
    return out;
  }
  /* 合法なら指した状態のまま true。王手放置・打ち歩詰めは戻して false */
  function tryMove(pos, m) {
    const c = pos.turn, cap = makeMove(pos, m);
    let ok = !inCheck(pos, c);
    if (ok && mvFrom(m) === 81 + FU) {
      const ek = pos.king[cidx(-c)];
      if (ek >= 0 && ek === mvTo(m) - 9 * c && !hasLegalMove(pos)) ok = false;
    }
    if (!ok) { unmakeMove(pos, m, cap); return null; }
    return { cap };
  }
  function isLegalPseudo(pos, m) {
    const r = tryMove(pos, m);
    if (!r) return false;
    unmakeMove(pos, m, r.cap);
    return true;
  }
  function hasLegalMove(pos) {
    const list = pseudoMoves(pos, false);
    for (let i = 0; i < list.length; i++) if (isLegalPseudo(pos, list[i])) return true;
    return false;
  }
  const legalMoves = pos => pseudoMoves(pos, false).filter(m => isLegalPseudo(pos, m));

  /* ===== SFEN ===== */
  function validatePosition(pos) {
    const count = new Array(9).fill(0), kings = [0, 0];
    const pawns = [new Set(), new Set()];
    for (let sq = 0; sq < 81; sq++) {
      const p = pos.board[sq];
      if (!p) continue;
      const c = p > 0 ? 1 : -1, t = p * c, where = ZEN[9 - colOf(sq)] + KAN[rowOf(sq) + 1];
      count[unpromoted(t)]++;
      if (t === OU) kings[cidx(c)]++;
      if (t === FU) {
        if (pawns[cidx(c)].has(colOf(sq))) throw new Error('二歩があります（' + where + '）');
        pawns[cidx(c)].add(colOf(sq));
      }
      if (isDeadSquare(c, t, sq)) throw new Error('行き所のない駒があります（' + where + NAME[t] + '）');
    }
    for (let t = 1; t < 8; t++) count[t] += pos.hands[0][t] + pos.hands[1][t];
    for (let t = 1; t <= 8; t++) if (count[t] > MAXCOUNT[t]) throw new Error(NAME[t] + 'の枚数が多すぎます');
    if (kings[0] > 1 || kings[1] > 1) throw new Error('玉が2枚以上あります');
    if (kings[0] + kings[1] === 0) throw new Error('玉がありません');
    if (inCheck(pos, -pos.turn)) throw new Error('手番でない側の玉に王手がかかっています');
  }
  function newPosition() {
    return { board: new Int8Array(81), hands: [new Int8Array(8), new Int8Array(8)], turn: 1, moveNo: 1, hi: 0, lo: 0, king: [-1, -1], stack: [] };
  }
  function finalizePosition(pos) { findKings(pos); computeHash(pos); validatePosition(pos); return pos; }
  function parseSfen(sfen) {
    const f = String(sfen).trim().split(/\s+/);
    if (f.length < 2) throw new Error('SFENの項目が不足しています（盤面 手番 持ち駒 手数）');
    const pos = newPosition();
    const rows = f[0].split('/');
    if (rows.length !== 9) throw new Error('SFENの盤面は9段必要です（' + rows.length + '段あります）');
    rows.forEach((line, r) => {
      let c = 0, promo = false;
      for (const ch of line) {
        if (ch >= '1' && ch <= '9' && !promo) { c += Number(ch); continue; }
        if (ch === '+' && !promo) { promo = true; continue; }
        const t = LETTER.indexOf(ch.toUpperCase());
        if (t < 1) throw new Error('SFEN ' + (r + 1) + '段目: 存在しない駒「' + ch + '」');
        if (promo && !canPromoteType(t)) throw new Error('SFEN ' + (r + 1) + '段目: 成れない駒に+があります');
        if (c > 8) throw new Error('SFEN ' + (r + 1) + '段目: マスが9を超えています');
        pos.board[r * 9 + c] = (promo ? t + 8 : t) * (ch === ch.toUpperCase() ? 1 : -1);
        c++; promo = false;
      }
      if (c !== 9 || promo) throw new Error('SFEN ' + (r + 1) + '段目のマス数が9ではありません');
    });
    if (f[1] !== 'b' && f[1] !== 'w') throw new Error('SFENの手番は b か w で指定してください');
    pos.turn = f[1] === 'b' ? 1 : -1;
    const hs = f[2] || '-';
    if (hs !== '-') {
      if (!/^(\d*[PLNSGBRplnsgbr])+$/.test(hs)) throw new Error('SFENの持ち駒「' + hs + '」が不正です');
      for (const m of hs.matchAll(/(\d*)([A-Za-z])/g)) {
        const t = LETTER.indexOf(m[2].toUpperCase()), ci = m[2] === m[2].toUpperCase() ? 0 : 1;
        const n = pos.hands[ci][t] + Number(m[1] || 1);
        if (n > MAXCOUNT[t]) throw new Error('持ち駒の' + NAME[t] + 'が多すぎます');
        pos.hands[ci][t] = n;
      }
    }
    if (f[3] !== undefined) {
      if (!/^\d+$/.test(f[3])) throw new Error('SFENの手数が数字ではありません');
      pos.moveNo = Math.max(1, Number(f[3]));
    }
    return finalizePosition(pos);
  }
  function toSfen(pos) {
    const rows = [];
    for (let r = 0; r < 9; r++) {
      let s = '', e = 0;
      for (let c = 0; c < 9; c++) {
        const p = pos.board[r * 9 + c];
        if (!p) { e++; continue; }
        if (e) { s += e; e = 0; }
        const t = Math.abs(p), l = LETTER[unpromoted(t)];
        s += (t > 8 ? '+' : '') + (p > 0 ? l : l.toLowerCase());
      }
      rows.push(s + (e || ''));
    }
    let hs = '';
    for (let ci = 0; ci < 2; ci++) for (const t of [HI, KA, KI, GI, KE, KY, FU]) {
      const n = pos.hands[ci][t];
      if (n) hs += (n > 1 ? n : '') + (ci ? LETTER[t].toLowerCase() : LETTER[t]);
    }
    return rows.join('/') + ' ' + (pos.turn > 0 ? 'b' : 'w') + ' ' + (hs || '-') + ' ' + pos.moveNo;
  }
  const usiSq = sq => (9 - colOf(sq)) + 'abcdefghi'[rowOf(sq)];
  const toUsi = m => isDrop(m) ? LETTER[mvFrom(m) - 81] + '*' + usiSq(mvTo(m)) : usiSq(mvFrom(m)) + usiSq(mvTo(m)) + (mvPromo(m) ? '+' : '');
  function parseUsi(s) {
    let r = /^([PLNSGBR])\*([1-9])([a-i])$/.exec(s);
    const sqOf = (f, k) => 'abcdefghi'.indexOf(k) * 9 + 9 - Number(f);
    if (r) return mkMove(81 + LETTER.indexOf(r[1]), sqOf(r[2], r[3]), 0);
    r = /^([1-9])([a-i])([1-9])([a-i])(\+?)$/.exec(s);
    if (r) return mkMove(sqOf(r[1], r[2]), sqOf(r[3], r[4]), r[5] ? 1 : 0);
    return null;
  }

  /* ===== 日本語棋譜表記 ===== */
  function moveText(pos, m, prevTo) {
    const c = pos.turn, to = mvTo(m), from = mvFrom(m);
    let s = c > 0 ? '▲' : '△';
    s += to === prevTo ? '同 ' : ZEN[9 - colOf(to)] + KAN[rowOf(to) + 1];
    const work = clonePos(pos);
    if (from >= 81) {
      const t = from - 81;
      const ambiguous = legalMoves(work).some(x => !isDrop(x) && mvTo(x) === to && pos.board[mvFrom(x)] === t * c);
      return s + NAME[t] + (ambiguous ? '打' : '');
    }
    const piece = pos.board[from], t = piece * c;
    s += NAME[t];
    const froms = Array.from(new Set(legalMoves(work)
      .filter(x => !isDrop(x) && mvTo(x) === to && pos.board[mvFrom(x)] === piece).map(mvFrom)));
    if (froms.length > 1) s += relativeText(c, t, from, to, froms);
    if (canPromoteType(t) && (inZone(c, from) || inZone(c, to))) s += mvPromo(m) ? '成' : '不成';
    return s;
  }
  function relativeText(c, t, from, to, froms) {
    const motion = f => { const d = (rowOf(to) - rowOf(f)) * c; return d < 0 ? '上' : d > 0 ? '引' : '寄'; };
    const right = f => colOf(f) * c;
    const extreme = (f, set) => {
      const others = set.filter(x => x !== f);
      if (others.every(x => right(f) > right(x))) return '右';
      if (others.every(x => right(f) < right(x))) return '左';
      return '';
    };
    const mine = motion(from), same = froms.filter(f => motion(f) === mine);
    if (same.length === 1) return mine;
    const goldLike = t === GI || t === KI || (t >= TO && t <= NG);
    if (goldLike && colOf(from) === colOf(to) && mine === '上') return '直';
    const side = extreme(from, froms);
    if (side) return side;
    const side2 = extreme(from, same);
    if (side2) return side2 + mine;
    return (right(from) > right(to) ? '右' : '左') + mine;
  }

  /* ===== 対局記録 ===== */
  const histEntry = pos => ({ hi: pos.hi, lo: pos.lo, turn: pos.turn, check: inCheck(pos, pos.turn) });
  function newGame(startSfen) {
    const pos = parseSfen(startSfen || START_SFEN);
    return { startSfen: toSfen(pos), pos, hist: [histEntry(pos)], moves: [], texts: [], lastTo: -1 };
  }
  function pushMove(g, m) {
    g.texts.push(moveText(g.pos, m, g.lastTo));
    makeMove(g.pos, m);
    g.pos.stack.length = 0;
    g.moves.push(m);
    g.lastTo = mvTo(m);
    g.hist.push(histEntry(g.pos));
    return g;
  }
  function replay(startSfen, moves) {
    const g = newGame(startSfen);
    for (const m of moves) pushMove(g, m);
    return g;
  }
  function repetition(hist) {
    const n = hist.length - 1, last = hist[n];
    let first = -1, count = 0;
    for (let i = 0; i <= n; i++) if (hist[i].hi === last.hi && hist[i].lo === last.lo) { if (first < 0) first = i; count++; }
    if (count < 4) return null;
    for (const c of [1, -1]) {
      let moved = 0, all = true;
      for (let j = first + 1; j <= n; j++) if (-hist[j].turn === c) { moved++; if (!hist[j].check) all = false; }
      if (moved && all) return { winner: -c, reason: 'perpetual' };
    }
    return { winner: 0, reason: 'sennichite' };
  }
  function status(g, maxMoves) {
    const pos = clonePos(g.pos);
    if (!hasLegalMove(pos)) return { winner: -pos.turn, reason: 'mate' };
    const rep = repetition(g.hist);
    if (rep) return rep;
    if (maxMoves && g.moves.length >= maxMoves) return { winner: 0, reason: 'maxmoves' };
    return null;
  }
  /* 入玉宣言法（27点法） */
  function declarationInfo(pos) {
    const c = pos.turn, ci = cidx(c), k = pos.king[ci];
    let pieces = 0, points = 0;
    for (let sq = 0; sq < 81; sq++) {
      const t = pos.board[sq] * c;
      if (t <= 0 || t === OU || !inZone(c, sq)) continue;
      pieces++;
      const u = unpromoted(t);
      points += (u === KA || u === HI) ? 5 : 1;
    }
    for (let t = 1; t < 8; t++) points += pos.hands[ci][t] * ((t === KA || t === HI) ? 5 : 1);
    const need = c > 0 ? 28 : 27;
    const ok = k >= 0 && inZone(c, k) && !inCheck(pos, c) && pieces >= 10 && points >= need;
    return { ok, pieces, points, need };
  }

  /* ===== 入出力 ===== */
  const RESULT_KIF = { resign: '投了', mate: '詰み', sennichite: '千日手', maxmoves: '持将棋', timeout: '切れ負け', declare: '入玉勝ち' };
  const pad2 = n => (n < 10 ? '0' : '') + n;
  function bodText(pos) {
    const KN = n => n <= 10 ? '一二三四五六七八九十'[n - 1] : '十' + '一二三四五六七八'[n - 11];
    const hand = ci => {
      const a = [];
      for (const t of [HI, KA, KI, GI, KE, KY, FU]) if (pos.hands[ci][t]) a.push(NAME[t] + (pos.hands[ci][t] > 1 ? KN(pos.hands[ci][t]) : ''));
      return a.join('　') || 'なし';
    };
    const short = t => ({ 10: '杏', 11: '圭', 12: '全' })[t] || NAME[t];
    const out = ['後手の持駒：' + hand(1), '  ９ ８ ７ ６ ５ ４ ３ ２ １', '+---------------------------+'];
    for (let r = 0; r < 9; r++) {
      let s = '|';
      for (let c = 0; c < 9; c++) { const p = pos.board[r * 9 + c]; s += p ? (p < 0 ? 'v' : ' ') + short(Math.abs(p)) : ' ・'; }
      out.push(s + '|' + KAN[r + 1]);
    }
    out.push('+---------------------------+', '先手の持駒：' + hand(0));
    if (pos.turn < 0) out.push('後手番');
    return out;
  }
  function exportKIF(rec) {
    const g = newGame(rec.startSfen), names = rec.names || ['先手', '後手'];
    const out = ['# KIF version=2.0 encoding=UTF-8'];
    if (g.startSfen === toSfen(parseSfen(START_SFEN))) out.push('手合割：平手');
    else out.push(...bodText(g.pos));
    out.push('先手：' + names[0], '後手：' + names[1], '手数----指手---------消費時間--');
    const total = [0, 0];
    let prevTo = -1;
    rec.moves.forEach((m, i) => {
      const from = mvFrom(m), to = mvTo(m), ci = cidx(g.pos.turn);
      let s = to === prevTo ? '同　' : ZEN[9 - colOf(to)] + KAN[rowOf(to) + 1];
      if (from >= 81) s += NAME[from - 81] + '打';
      else s += NAME[Math.abs(g.pos.board[from])] + (mvPromo(m) ? '成' : '') + '(' + (9 - colOf(from)) + (rowOf(from) + 1) + ')';
      const t = Math.round((rec.times && rec.times[i]) || 0);
      total[ci] += t;
      out.push(String(i + 1).padStart(4) + ' ' + s + '   (' + String((t / 60) | 0).padStart(2) + ':' + pad2(t % 60) + '/' +
        pad2((total[ci] / 3600) | 0) + ':' + pad2(((total[ci] / 60) | 0) % 60) + ':' + pad2(total[ci] % 60) + ')');
      makeMove(g.pos, m); prevTo = to;
    });
    const res = rec.result;
    if (res) {
      const n = rec.moves.length;
      let word = RESULT_KIF[res.reason];
      if (res.reason === 'perpetual') word = res.winner === g.pos.turn ? '反則勝ち' : '反則負け';
      if (word) out.push(String(n + 1).padStart(4) + ' ' + word);
      out.push(res.winner ? 'まで' + n + '手で' + (res.winner > 0 ? '先手' : '後手') + 'の勝ち' : 'まで' + n + '手で引き分け');
    }
    return out.join('\n') + '\n';
  }
  function exportCSA(rec) {
    const g = newGame(rec.startSfen), names = rec.names || ['先手', '後手'], p = g.pos;
    const out = ['V2.2', 'N+' + names[0], 'N-' + names[1]];
    if (g.startSfen === toSfen(parseSfen(START_SFEN))) out.push('PI');
    else {
      for (let r = 0; r < 9; r++) {
        let s = 'P' + (r + 1);
        for (let c = 0; c < 9; c++) { const q = p.board[r * 9 + c]; s += q ? (q > 0 ? '+' : '-') + CSA[Math.abs(q)] : ' * '; }
        out.push(s);
      }
      for (let ci = 0; ci < 2; ci++) {
        let s = '';
        for (let t = 7; t >= 1; t--) for (let i = 0; i < p.hands[ci][t]; i++) s += '00' + CSA[t];
        if (s) out.push('P' + (ci ? '-' : '+') + s);
      }
    }
    out.push(p.turn > 0 ? '+' : '-');
    const sq2 = sq => '' + (9 - colOf(sq)) + (rowOf(sq) + 1);
    rec.moves.forEach((m, i) => {
      const from = mvFrom(m), c = p.turn;
      const t = from >= 81 ? from - 81 : Math.abs(p.board[from]) + (mvPromo(m) ? 8 : 0);
      out.push((c > 0 ? '+' : '-') + (from >= 81 ? '00' : sq2(from)) + sq2(mvTo(m)) + CSA[t]);
      out.push('T' + Math.round((rec.times && rec.times[i]) || 0));
      makeMove(p, m);
    });
    const res = rec.result;
    if (res) {
      const map = { resign: '%TORYO', mate: '%TSUMI', sennichite: '%SENNICHITE', maxmoves: '%MAX_MOVES', timeout: '%TIME_UP', declare: '%KACHI' };
      if (res.reason === 'perpetual') out.push('%' + (res.winner > 0 ? '-' : '+') + 'ILLEGAL_ACTION');
      else if (map[res.reason]) out.push(map[res.reason]);
    }
    return out.join('\n') + '\n';
  }
  function exportSFEN(rec) {
    const g = newGame(rec.startSfen);
    const std = g.startSfen === toSfen(parseSfen(START_SFEN));
    return 'position ' + (std ? 'startpos' : 'sfen ' + g.startSfen) + (rec.moves.length ? ' moves ' + rec.moves.map(toUsi).join(' ') : '');
  }

  function illegalReason(pos, m) {
    const c = pos.turn, ci = cidx(c), from = mvFrom(m), to = mvTo(m), work = clonePos(pos);
    if (from >= 81) {
      const t = from - 81;
      if (!pos.hands[ci][t]) return '持ち駒に' + NAME[t] + 'がありません';
      if (pos.board[to]) return '駒のあるマスには打てません';
      if (isDeadSquare(c, t, to)) return '行き所のないマスには打てません';
      if (t === FU) for (let r = 0; r < 9; r++) if (pos.board[r * 9 + colOf(to)] === FU * c) return '二歩です';
    } else {
      if (pos.board[from] * c <= 0) return '移動元に手番の駒がありません';
    }
    if (pseudoMoves(work, false).indexOf(m) < 0) {
      if (from < 81 && !mvPromo(m) && isDeadSquare(c, pos.board[from] * c, to)) return '行き所のない駒になるため成る必要があります';
      return 'その駒はそのように動けません';
    }
    const cap = makeMove(work, m), selfCheck = inCheck(work, c);
    unmakeMove(work, m, cap);
    return selfCheck ? '王手を放置しています（自玉が取られます）' : '打ち歩詰めです';
  }
  function applyChecked(g, m, label, text) {
    if (repetition(g.hist)) throw new Error(label + '「' + text + '」: 千日手成立後の指し手です');
    if (pseudoMoves(g.pos, false).indexOf(m) < 0 || !isLegalPseudo(g.pos, m))
      throw new Error(label + '「' + text + '」は非合法手です: ' + illegalReason(g.pos, m));
    pushMove(g, m);
  }
  function resultFromWord(word, stm) {
    if (/投了/.test(word)) return { winner: -stm, reason: 'resign' };
    if (/詰み/.test(word)) return { winner: -stm, reason: 'mate' };
    if (/千日手/.test(word)) return { winner: 0, reason: 'sennichite' };
    if (/持将棋/.test(word)) return { winner: 0, reason: 'maxmoves' };
    if (/切れ負け|時間切れ/.test(word)) return { winner: -stm, reason: 'timeout' };
    if (/入玉勝ち|勝ち宣言/.test(word)) return { winner: stm, reason: 'declare' };
    if (/反則勝ち/.test(word)) return { winner: stm, reason: 'perpetual' };
    if (/反則負け/.test(word)) return { winner: -stm, reason: 'perpetual' };
    return null;
  }
  const HANDICAPS = {
    '平手': START_SFEN,
    '香落ち': 'lnsgkgsn1/1r5b1/ppppppppp/9/9/9/PPPPPPPPP/1B5R1/LNSGKGSNL w - 1',
    '右香落ち': '1nsgkgsnl/1r5b1/ppppppppp/9/9/9/PPPPPPPPP/1B5R1/LNSGKGSNL w - 1',
    '角落ち': 'lnsgkgsnl/1r7/ppppppppp/9/9/9/PPPPPPPPP/1B5R1/LNSGKGSNL w - 1',
    '飛車落ち': 'lnsgkgsnl/7b1/ppppppppp/9/9/9/PPPPPPPPP/1B5R1/LNSGKGSNL w - 1',
    '飛香落ち': 'lnsgkgsn1/7b1/ppppppppp/9/9/9/PPPPPPPPP/1B5R1/LNSGKGSNL w - 1',
    '二枚落ち': 'lnsgkgsnl/9/ppppppppp/9/9/9/PPPPPPPPP/1B5R1/LNSGKGSNL w - 1',
    '四枚落ち': '1nsgkgsn1/9/ppppppppp/9/9/9/PPPPPPPPP/1B5R1/LNSGKGSNL w - 1',
    '六枚落ち': '2sgkgs2/9/ppppppppp/9/9/9/PPPPPPPPP/1B5R1/LNSGKGSNL w - 1'
  };
  const KIF_PIECES = [['成香', NY], ['成桂', NK], ['成銀', NG], ['歩', FU], ['香', KY], ['桂', KE], ['銀', GI], ['金', KI], ['角', KA], ['飛', HI],
    ['玉', OU], ['王', OU], ['と', TO], ['杏', NY], ['圭', NK], ['全', NG], ['馬', UM], ['龍', RY], ['竜', RY]];
  function parseKanjiNumber(s) {
    if (!s) return 1;
    if (/^\d+$/.test(s)) return Number(s);
    const d = ch => '一二三四五六七八九'.indexOf(ch) + 1;
    if (s[0] === '十') return 10 + (s[1] ? d(s[1]) : 0);
    return d(s);
  }
  function importKIF(text) {
    const lines = text.replace(/^\uFEFF/, '').split(/\r\n?|\n/);
    const names = ['先手', '後手'];
    let handicap = null, bodRows = [], hands = ['', ''], bodTurn = 1, g = null, result = null, expected = 1;
    const times = [];
    const startGame = lineNo => {
      if (bodRows.length) {
        if (bodRows.length !== 9) throw new Error('局面図は9段必要です（' + bodRows.length + '段あります）');
        const pos = newPosition();
        bodRows.forEach(({ body, no }, r) => {
          const cells = Array.from(body);
          if (cells.length !== 18) throw new Error(no + '行目: 局面図の段の長さが不正です');
          for (let c = 0; c < 9; c++) {
            const mark = cells[c * 2], ch = cells[c * 2 + 1];
            if (ch === '・') continue;
            const found = KIF_PIECES.find(x => x[0] === ch);
            if (!found) throw new Error(no + '行目: 存在しない駒「' + ch + '」');
            pos.board[r * 9 + c] = found[1] * (mark === 'v' ? -1 : 1);
          }
        });
        hands.forEach((h, ci) => {
          for (const tok of h.trim().split(/[\s　]+/)) {
            if (!tok || tok === 'なし') continue;
            const t = NAME.indexOf(tok[0]), n = parseKanjiNumber(tok.slice(1));
            if (t < 1 || t > 7 || !(n >= 1 && n <= MAXCOUNT[t])) throw new Error('持駒「' + tok + '」が不正です');
            pos.hands[ci][t] = n;
          }
        });
        pos.turn = bodTurn;
        finalizePosition(pos);
        return newGame(toSfen(pos));
      }
      if (handicap && !HANDICAPS[handicap]) throw new Error(lineNo + '行目: 対応していない手合割「' + handicap + '」です');
      return newGame(HANDICAPS[handicap || '平手']);
    };
    for (let i = 0; i < lines.length; i++) {
      const line = lines[i], no = i + 1, s = line.trim();
      if (!s || s[0] === '#' || s[0] === '*' || s[0] === '&') continue;
      if (/^変化[：:]/.test(s)) break;
      let m;
      if ((m = /^(先手|下手)[：:](.*)$/.exec(s))) { names[0] = m[2].trim() || '先手'; continue; }
      if ((m = /^(後手|上手)[：:](.*)$/.exec(s))) { names[1] = m[2].trim() || '後手'; continue; }
      if ((m = /^手合割[：:](.*)$/.exec(s))) { handicap = m[1].trim().replace(/[\s　]/g, ''); continue; }
      if ((m = /^(先手|下手)の持駒[：:](.*)$/.exec(s))) { hands[0] = m[2]; continue; }
      if ((m = /^(後手|上手)の持駒[：:](.*)$/.exec(s))) { hands[1] = m[2]; continue; }
      if (/^(後手番|上手番)$/.test(s)) { bodTurn = -1; continue; }
      if (s[0] === '|') { const e = s.lastIndexOf('|'); bodRows.push({ body: s.slice(1, e), no }); continue; }
      if (/^(\+-|９|手数----|まで|先手番|下手番)/.test(s) || /^[\s　]*９ ８/.test(line)) continue;
      m = /^(\d+)\s+(.*)$/.exec(s);
      if (!m) {
        if (/^[^\d▲△]+[：:]/.test(s)) continue;
        throw new Error(no + '行目: 解釈できない行です「' + s.slice(0, 30) + '」');
      }
      if (!g) g = startGame(no);
      const num = Number(m[1]);
      let body = m[2], spent = 0;
      const tm = /\(\s*(\d+):(\d+)(?:\.\d+)?\s*\/[\d:\s]*\)\s*\+?$/.exec(body);
      if (tm) { spent = Number(tm[1]) * 60 + Number(tm[2]); body = body.slice(0, tm.index); }
      body = body.trim().replace(/\+$/, '').trim();
      const label = no + '行目（' + num + '手目）';
      if (/^(中断|投了|詰み|不詰|千日手|持将棋|切れ負け|時間切れ|入玉勝ち|勝ち宣言|反則勝ち|反則負け|不戦)/.test(body)) {
        result = resultFromWord(body, g.pos.turn); break;
      }
      if (num !== expected) throw new Error(label + ': 手数が連続していません（' + expected + '手目のはずです）');
      let to, rest;
      const same = /^同[\s　]*/.exec(body);
      if (same) {
        if (g.lastTo < 0) throw new Error(label + ': 直前の手がないのに「同」があります');
        to = g.lastTo; rest = body.slice(same[0].length);
      } else {
        const d = /^([１-９1-9])([一二三四五六七八九])/.exec(body);
        if (!d) throw new Error(label + ': 移動先が読み取れません「' + body + '」');
        const suji = '１２３４５６７８９'.indexOf(d[1]) + 1 || Number(d[1]);
        to = '一二三四五六七八九'.indexOf(d[2]) * 9 + 9 - suji;
        rest = body.slice(d[0].length);
      }
      const found = KIF_PIECES.find(x => rest.startsWith(x[0]));
      if (!found) throw new Error(label + ': 存在しない駒です「' + body + '」');
      rest = rest.slice(found[0].length);
      const tail = /^(不成|成|打)?(?:\(([1-9])([1-9])\))?$/.exec(rest);
      if (!tail) throw new Error(label + ': 指し手の書式が不正です「' + body + '」');
      let move;
      if (tail[1] === '打') {
        if (found[1] > HI) throw new Error(label + ': その駒は打てません');
        move = mkMove(81 + found[1], to, 0);
      } else {
        if (!tail[2]) throw new Error(label + ': 移動元 (77) の形式がありません');
        const from = (Number(tail[3]) - 1) * 9 + 9 - Number(tail[2]);
        if (Math.abs(g.pos.board[from]) !== found[1]) throw new Error(label + '「' + body + '」: 移動元の駒が一致しません');
        move = mkMove(from, to, tail[1] === '成' ? 1 : 0);
      }
      applyChecked(g, move, label, body);
      times.push(spent); expected++;
    }
    if (!g) g = startGame(lines.length);
    if (!g.moves.length && !bodRows.length && !handicap) throw new Error('KIFの指し手も局面図も見つかりません');
    return { startSfen: g.startSfen, moves: g.moves, times, result, names };
  }
  function importCSA(text) {
    const items = [];
    text.replace(/^\uFEFF/, '').split(/\r\n?|\n/).forEach((line, i) => {
      if (line[0] === "'" || line[0] === '$' || line[0] === 'V' || line[0] === 'N') { items.push({ s: line, no: i + 1 }); return; }
      for (const s of line.split(',')) if (s.trim()) items.push({ s: s.replace(/\s+$/, ''), no: i + 1 });
    });
    const names = ['先手', '後手'], times = [];
    const pos = newPosition();
    let g = null, result = null, gotBoard = false;
    const codeType = code => CSA.indexOf(code);
    const sqFrom = (s, no) => {
      if (!/^[1-9][1-9]$/.test(s)) throw new Error(no + '行目: マス指定「' + s + '」が不正です');
      return (Number(s[1]) - 1) * 9 + 9 - Number(s[0]);
    };
    for (const { s, no } of items) {
      if (s[0] === "'" || s[0] === '$' || s[0] === 'V') continue;
      if (s.startsWith('N+')) { names[0] = s.slice(2) || '先手'; continue; }
      if (s.startsWith('N-')) { names[1] = s.slice(2) || '後手'; continue; }
      if (s.startsWith('PI')) {
        const init = parseSfen(START_SFEN);
        pos.board.set(init.board); gotBoard = true;
        for (let i = 2; i + 4 <= s.length; i += 4) pos.board[sqFrom(s.substr(i, 2), no)] = 0;
        continue;
      }
      if (/^P[1-9]/.test(s)) {
        const r = Number(s[1]) - 1;
        gotBoard = true;
        for (let c = 0; c < 9; c++) {
          const cell = s.substr(2 + c * 3, 3);
          if (cell === '' || /^ ?\* ?$/.test(cell) || cell.trim() === '') continue;
          const t = codeType(cell.slice(1));
          if ((cell[0] !== '+' && cell[0] !== '-') || t < 0) throw new Error(no + '行目: 存在しない駒「' + cell + '」');
          pos.board[r * 9 + c] = cell[0] === '+' ? t : -t;
        }
        continue;
      }
      if (/^P[+-]/.test(s)) {
        const c = s[1] === '+' ? 1 : -1;
        gotBoard = true;
        for (let i = 2; i + 4 <= s.length; i += 4) {
          const at = s.substr(i, 2), code = s.substr(i + 2, 2);
          if (at === '00' && code === 'AL') {
            const used = new Array(9).fill(0);
            for (const p of pos.board) if (p) used[unpromoted(Math.abs(p))]++;
            for (let t = 1; t < 8; t++) pos.hands[cidx(c)][t] = Math.max(0, MAXCOUNT[t] - used[t] - pos.hands[0][t] - pos.hands[1][t]) + pos.hands[cidx(c)][t];
            continue;
          }
          const t = codeType(code);
          if (t < 0) throw new Error(no + '行目: 存在しない駒「' + code + '」');
          if (at === '00') { if (t > 7) throw new Error(no + '行目: 持ち駒にできない駒です'); pos.hands[cidx(c)][t]++; }
          else pos.board[sqFrom(at, no)] = t * c;
        }
        continue;
      }
      if (s === '+' || s === '-') {
        if (g) throw new Error(no + '行目: 手番指定が重複しています');
        if (!gotBoard) throw new Error(no + '行目: 局面指定（PI または P1〜P9）がありません');
        pos.turn = s === '+' ? 1 : -1;
        finalizePosition(pos);
        g = newGame(toSfen(pos));
        continue;
      }
      if (s[0] === 'T') { if (g && g.moves.length) times[g.moves.length - 1] = parseFloat(s.slice(1)) || 0; continue; }
      if (s[0] === '%') {
        const stm = g ? g.pos.turn : 1;
        if (s === '%TORYO') result = { winner: -stm, reason: 'resign' };
        else if (s === '%TSUMI') result = { winner: -stm, reason: 'mate' };
        else if (s === '%SENNICHITE') result = { winner: 0, reason: 'sennichite' };
        else if (s === '%JISHOGI' || s === '%MAX_MOVES' || s === '%HIKIWAKE') result = { winner: 0, reason: 'maxmoves' };
        else if (s === '%TIME_UP') result = { winner: -stm, reason: 'timeout' };
        else if (s === '%KACHI') result = { winner: stm, reason: 'declare' };
        else if (s === '%+ILLEGAL_ACTION') result = { winner: -1, reason: 'perpetual' };
        else if (s === '%-ILLEGAL_ACTION') result = { winner: 1, reason: 'perpetual' };
        break;
      }
      const m = /^([+-])(\d\d)(\d\d)([A-Z]{2})$/.exec(s);
      if (!m) throw new Error(no + '行目: 解釈できない行です「' + s.slice(0, 30) + '」');
      if (!g) throw new Error(no + '行目: 手番指定（+ / -）より前に指し手があります');
      const label = no + '行目（' + (g.moves.length + 1) + '手目）';
      if ((m[1] === '+' ? 1 : -1) !== g.pos.turn) throw new Error(label + ': 手番が違います');
      const t = codeType(m[4]);
      if (t < 0) throw new Error(label + ': 存在しない駒「' + m[4] + '」');
      const to = sqFrom(m[3], no);
      let move;
      if (m[2] === '00') {
        if (t > 7) throw new Error(label + ': その駒は打てません');
        move = mkMove(81 + t, to, 0);
      } else {
        const from = sqFrom(m[2], no), cur = Math.abs(g.pos.board[from]);
        if (cur === t) move = mkMove(from, to, 0);
        else if (canPromoteType(cur) && cur + 8 === t) move = mkMove(from, to, 1);
        else throw new Error(label + '「' + s + '」: 移動元の駒が一致しません');
      }
      applyChecked(g, move, label, s);
    }
    if (!g) throw new Error('CSA形式の局面・手番指定が見つかりません');
    for (let i = 0; i < g.moves.length; i++) times[i] = times[i] || 0;
    return { startSfen: g.startSfen, moves: g.moves, times, result, names };
  }
  function importSFEN(text) {
    let tok = text.replace(/^\uFEFF/, '').trim().split(/\s+/).filter(Boolean);
    if (tok[0] === 'position') tok = tok.slice(1);
    if (!tok.length) throw new Error('SFEN文字列が空です');
    let sfen;
    if (tok[0] === 'startpos') { sfen = START_SFEN; tok = tok.slice(1); }
    else {
      if (tok[0] === 'sfen') tok = tok.slice(1);
      const k = tok.indexOf('moves');
      const head = k < 0 ? tok : tok.slice(0, k);
      if (head.length > 4) throw new Error('SFENの項目が多すぎます（' + head[4] + '）');
      sfen = head.join(' ');
      tok = tok.slice(head.length);
    }
    const g = newGame(sfen);
    if (tok.length) {
      if (tok[0] !== 'moves') throw new Error('「moves」の位置に不明な語「' + tok[0] + '」があります');
      tok.slice(1).forEach((u, i) => {
        const m = parseUsi(u);
        if (m === null) throw new Error((i + 1) + '手目「' + u + '」: 指し手の書式が不正です');
        applyChecked(g, m, (i + 1) + '手目', u);
      });
    }
    return { startSfen: g.startSfen, moves: g.moves, times: g.moves.map(() => 0), result: null, names: ['先手', '後手'] };
  }
  const importText = (text, format) => format === 'kif' ? importKIF(text) : format === 'csa' ? importCSA(text) : importSFEN(text);

  /* ===== 評価関数 ===== */
  const VAL = [0, 90, 315, 405, 495, 540, 850, 990, 0, 540, 530, 540, 530, 0, 1150, 1300];
  const HANDVAL = [0, 105, 350, 450, 560, 620, 950, 1100];
  const PST = [];
  for (let t = 1; t <= 15; t++) {
    PST[t] = new Int16Array(81);
    for (let sq = 0; sq < 81; sq++) {
      const r = rowOf(sq), c = colOf(sq), adv = 8 - r, mid = 4 - Math.abs(c - 4);
      let v = 0;
      switch (t) {
        case FU: v = [0, 30, 24, 16, 8, 4, 0, 0, 0][r] + (r <= 5 ? mid * 2 : 0) + ((c === 7 || c === 1 || c === 2) && r === 5 ? 6 : 0); break;
        case KY: v = r === 8 ? 8 : (r <= 2 ? 10 : -adv * 2); break;
        case KE: v = [0, 0, 20, 8, 6, 10, 8, -4, 0][r] + (c === 0 || c === 8 ? -12 : mid * 2); break;
        case GI: v = [8, 14, 22, 18, 20, 20, 16, 8, -6][r] + mid * 4; break;
        case KI: v = [6, 10, 14, -4, -2, 4, 14, 16, 0][r] + mid * 4; break;
        case KA: v = [10, 14, 16, 8, 12, 12, 8, 6, -8][r] + mid * 3; break;
        case HI: v = [36, 36, 32, 10, 4, 4, 0, 4, 0][r] + ((c === 7 || c === 3 || c === 4) ? 8 : 0); break;
        case OU: v = 0; break;
        case UM: case RY: v = (r <= 3 ? 20 : 0) + mid * 4; break;
        default: v = [20, 28, 30, 18, 6, -4, -12, -18, -24][r] + mid * 2;
      }
      PST[t][sq] = v;
    }
  }
  /* 囲いパターン: [玉の位置, [駒, 位置]...]（先手視点の 筋,段） */
  const at = (s, d) => (d - 1) * 9 + 9 - s;
  const CASTLES = [
    { k: at(2, 8), p: [[GI, at(3, 8)], [KI, at(4, 9)], [KI, at(5, 8)]], bonus: 40 },
    { k: at(8, 8), p: [[KI, at(7, 8)], [KI, at(6, 7)], [GI, at(7, 7)]], bonus: 45 },
    { k: at(7, 8), p: [[GI, at(7, 9)], [KI, at(6, 9)], [KI, at(5, 8)]], bonus: 30 },
    { k: at(8, 8), p: [[GI, at(7, 9)], [KI, at(6, 9)], [KI, at(5, 8)]], bonus: 30 },
    { k: at(3, 8), p: [[GI, at(3, 9)], [KI, at(4, 9)], [KI, at(5, 8)]], bonus: 25 }
  ];
  const THREAT = [0, 8, 10, 16, 24, 26, 18, 22, 0, 30, 26, 26, 28, 0, 36, 42];
  function kingSafety(pos, c) {
    const ci = cidx(c), k = pos.king[ci];
    if (k < 0) return 0;
    const b = pos.board, kr = rowOf(k), kc = colOf(k);
    const home = c > 0 ? kr : 8 - kr;
    let v = 0, danger = 0, defenders = 0;
    for (let r = Math.max(0, kr - 3); r <= Math.min(8, kr + 3); r++) {
      for (let col = Math.max(0, kc - 3); col <= Math.min(8, kc + 3); col++) {
        const p = b[r * 9 + col];
        if (!p) continue;
        const d = Math.max(Math.abs(r - kr), Math.abs(col - kc));
        if (p * c > 0) {
          const t = p * c;
          if (d === 0 || d > 2) continue;
          if (t === KI || t === GI || (t >= TO && t <= NG)) { v += d === 1 ? (t === GI ? 38 : 44) : 18; defenders++; }
          else if (t === FU && d <= 2) v += 9;
          else if (t === UM) v += 30;
        } else danger += THREAT[-p * c] * (4 - d);
      }
    }
    let hand = 0;
    const eh = pos.hands[1 - ci];
    for (let t = 2; t < 8; t++) hand += eh[t] * (t >= KA ? 3 : 2);
    hand += Math.min(3, eh[FU]);
    v -= (danger * (10 + hand)) / 20 + hand * Math.max(0, 3 - defenders) * 5;
    if (home >= 6) v += (home - 6) * 18 + Math.abs(kc - 4) * 12;
    else if (home >= 3) v -= (6 - home) * 30;
    else v += 40 + (3 - home) * 40;
    let best = 0;
    for (const cs of CASTLES) {
      const sq = c > 0 ? cs.k : 80 - cs.k;
      if (sq !== k) continue;
      let n = 0;
      for (const [t, s] of cs.p) if (b[c > 0 ? s : 80 - s] === t * c) n++;
      best = Math.max(best, (cs.bonus * n) / cs.p.length);
    }
    return v + best;
  }
  function evaluate(pos) {
    let s = 0;
    const b = pos.board;
    for (let sq = 0; sq < 81; sq++) {
      const p = b[sq];
      if (p > 0) s += VAL[p] + PST[p][sq];
      else if (p < 0) s -= VAL[-p] + PST[-p][80 - sq];
    }
    for (let ci = 0; ci < 2; ci++) {
      const h = pos.hands[ci];
      let v = 0;
      for (let t = 1; t < 8; t++) v += h[t] * HANDVAL[t];
      if (h[FU] > 3) v -= (h[FU] - 3) * 35;
      s += ci ? -v : v;
    }
    s += kingSafety(pos, 1) - kingSafety(pos, -1);
    return Math.round(s * pos.turn) + 12;
  }

  /* ===== 定跡 ===== */
  const BOOK_LINES = [
    '7g7f 8c8d 7i6h 3c3d 6g6f 7a6b 5g5f 5c5d 3i4h 3a4b',
    '7g7f 8c8d 2g2f 8d8e 8h7g 3c3d 7i8h 4a3b 6i7h 2b7g+ 8h7g 3a2b',
    '2g2f 8c8d 2f2e 8d8e 6i7h 4a3b 2e2d 2c2d 2h2d P*2c 2d2f',
    '7g7f 3c3d 6g6f 8c8d 2h6h 7a6b 5i4h 5a4b 4h3h 4b3b',
    '7g7f 3c3d 2g2f 4c4d 3i4h 8b4b 5i6h 5a6b 6h7h 6b7b',
    '5g5f 3c3d 2h5h 8c8d 7g7f 8d8e 8h7g 7a6b 5i4h 5a4b',
    '7g7f 3c3d 2g2f 5c5d 3i4h 8b5b 5i6h 5d5e 6h7h 5a6b',
    '2g2f 3c3d 7g7f 4c4d 3i4h 3a3b 5i6h 4a5b 6h7h 5c5d',
    '2g2f 8c8d 7g7f 4a3b 6i7h 8d8e 8h7g 3c3d 7i6h 2b7g+ 6h7g 3a2b',
    '7g7f 8c8d 6g6f 3c3d 7i7h 7a6b 7h6g 5c5d 2h6h 5a4b',
    '2g2f 3c3d 2f2e 2b3c 7g7f 4c4d 3i4h 3a3b'
  ];
  const book = new Map(), bookErrors = [];
  BOOK_LINES.forEach(line => {
    const pos = parseSfen(START_SFEN);
    for (const u of line.split(' ')) {
      const m = parseUsi(u);
      if (m === null || pseudoMoves(pos, false).indexOf(m) < 0 || !isLegalPseudo(pos, m)) { bookErrors.push(line + ' @ ' + u); break; }
      const key = pos.hi + ':' + pos.lo;
      let e = book.get(key);
      if (!e) book.set(key, e = new Map());
      e.set(m, (e.get(m) || 0) + 1);
      makeMove(pos, m);
    }
  });
  function bookMove(pos) {
    const e = book.get(pos.hi + ':' + pos.lo);
    if (!e) return null;
    let total = 0;
    for (const w of e.values()) total += w;
    let x = Math.random() * total;
    for (const [m, w] of e) { x -= w; if (x < 0) return isLegalPseudo(pos, m) ? m : null; }
    return null;
  }

  /* ===== 探索 ===== */
  const LEVELS = [null,
    { depth: 1, time: 300, random: 0.45, noise: 0, book: 0, q: false, adv: false },
    { depth: 2, time: 800, second: 0.25, noise: 0, book: 0, q: false, adv: false },
    { depth: 2, time: 800, noise: 120, book: 0, q: false, adv: false },
    { depth: 3, time: 800, noise: 60, book: 0.5, q: false, adv: false },
    { depth: 4, time: 1500, noise: 25, book: 1, q: true, adv: false },
    { depth: 32, time: 2500, noise: 10, book: 1, q: true, adv: true },
    { depth: 32, time: 4500, noise: 5, book: 1, q: true, adv: true },
    { depth: 32, time: 7000, noise: 3, book: 1, q: true, adv: true }
  ];
  const now = () => (typeof performance !== 'undefined' ? performance.now() : Date.now());
  const ABORT = { abort: true };
  const EXACT = 1, LOWER = 2, UPPER = 3;

  function createSearcher(pos, hist, cfg, ctl, bits) {
    const TT_SIZE = 1 << (bits || 18), TT_MASK = TT_SIZE - 1;
    const ttHi = new Uint32Array(TT_SIZE), ttLo = new Uint32Array(TT_SIZE), ttScore = new Int16Array(TT_SIZE);
    const ttDepth = new Int8Array(TT_SIZE), ttFlag = new Uint8Array(TT_SIZE), ttMove = new Int32Array(TT_SIZE);
    const killers = [], history = new Map();
    const path = hist.map(h => ({ hi: h.hi, lo: h.lo, check: h.check }));
    const S = { nodes: 0, lastYield: 0, start: now(), deadline: Infinity, canAbort: false };

    function tick() {
      S.nodes++;
      if ((S.nodes & 255) === 0 && S.canAbort && (ctl.stop || now() > S.deadline)) throw ABORT;
    }
    function repetitionScore(ply) {
      const n = path.length - 1, me = path[n];
      for (let i = n - 4; i >= 0; i -= 2) {
        if (path[i].hi !== me.hi || path[i].lo !== me.lo) continue;
        let checked = true, checking = true;
        for (let j = i; j <= n; j += 2) if (!path[j].check) checked = false;
        for (let j = i + 1; j <= n; j += 2) if (!path[j].check) checking = false;
        if (checked) return 20000 - ply;
        if (checking) return -20000 + ply;
        return 0;
      }
      return null;
    }
    function givesDirectCheck(m) {
      const c = pos.turn, ci = cidx(c), k = pos.king[1 - ci];
      if (k < 0) return false;
      const to = mvTo(m), from = mvFrom(m);
      let t = from >= 81 ? from - 81 : pos.board[from] * c;
      if (mvPromo(m)) t += 8;
      if (t === KE) return KNIGHT[ci][to].indexOf(k) >= 0;
      for (let d = 0; d < 8; d++) {
        if (!CANSTEP[ci][t][d]) continue;
        const ray = RAY[to][d];
        for (let i = 0; i < ray.length; i++) {
          if (ray[i] === k) return i === 0 || CANSLIDE[ci][t][d];
          if (pos.board[ray[i]] && ray[i] !== from) break;
        }
      }
      return false;
    }
    function orderScore(m, ttm, ply) {
      if (m === ttm) return 1e7;
      const to = mvTo(m), from = mvFrom(m), victim = pos.board[to];
      const t = from >= 81 ? from - 81 : Math.abs(pos.board[from]);
      let s = 0;
      if (victim) s += 1e6 + VAL[Math.abs(victim)] * 16 - (t === OU ? 2000 : VAL[t]);
      if (mvPromo(m)) s += 500000 + (VAL[t + 8] - VAL[t]);
      if (givesDirectCheck(m)) s += 300000;
      const k = killers[ply];
      if (k) { if (k[0] === m) s += 200000; else if (k[1] === m) s += 190000; }
      s += history.get(m) || 0;
      if (from >= 81) s -= 10;
      return s;
    }
    function ordered(list, ttm, ply) {
      const a = list.map(m => [orderScore(m, ttm, ply), m]);
      a.sort((x, y) => y[0] - x[0]);
      return a.map(x => x[1]);
    }
    function quiesce(alpha, beta, ply, qd) {
      tick();
      const chk = inCheck(pos, pos.turn);
      let best = -INF, stand = 0;
      if (!chk) {
        stand = evaluate(pos);
        if (stand >= beta || qd >= 6 || ply >= MAXPLY) return stand;
        best = stand;
        if (stand > alpha) alpha = stand;
      } else if (qd >= 6 || ply >= MAXPLY) return evaluate(pos);
      const list = ordered(pseudoMoves(pos, !chk), 0, ply);
      let legal = 0;
      for (let i = 0; i < list.length; i++) {
        const m = list[i];
        if (!chk) {
          const victim = Math.abs(pos.board[mvTo(m)]);
          const t = Math.abs(pos.board[mvFrom(m)]);
          let gain = victim ? VAL[victim] + HANDVAL[unpromoted(victim)] || 0 : 0;
          if (mvPromo(m)) gain += VAL[t + 8] - VAL[t];
          if (stand + gain + 150 < alpha) continue;
          if (!victim && !mvPromo(m)) continue;
          if (!mvPromo(m) && canPromoteType(t) && (t === FU || t === KA || t === HI) && (inZone(pos.turn, mvTo(m)) || inZone(pos.turn, mvFrom(m)))) continue;
        }
        const r = tryMove(pos, m);
        if (!r) continue;
        legal++;
        const score = -quiesce(-beta, -alpha, ply + 1, qd + 1);
        unmakeMove(pos, m, r.cap);
        if (score > best) {
          best = score;
          if (score > alpha) alpha = score;
          if (alpha >= beta) break;
        }
      }
      if (chk && !legal) return -MATE + ply;
      return best;
    }
    function* negamax(depth, alpha, beta, ply, allowNull) {
      tick();
      if (S.nodes - S.lastYield > 300) { S.lastYield = S.nodes; yield; }
      const rep = repetitionScore(ply);
      if (rep !== null) return rep;
      alpha = Math.max(alpha, -MATE + ply);
      beta = Math.min(beta, MATE - ply - 1);
      if (alpha >= beta) return alpha;
      const chk = path[path.length - 1].check;
      if (chk && cfg.q && ply < 16) depth++;
      if (ply >= MAXPLY) return evaluate(pos);
      if (depth <= 0) return cfg.q ? quiesce(alpha, beta, ply, 0) : evaluate(pos);

      const idx = pos.lo & TT_MASK;
      let ttm = 0;
      if (ttFlag[idx] && ttHi[idx] === pos.hi && ttLo[idx] === pos.lo) {
        ttm = ttMove[idx];
        if (ttDepth[idx] >= depth) {
          let s = ttScore[idx];
          if (s > MATE_BOUND) s -= ply; else if (s < -MATE_BOUND) s += ply;
          const f = ttFlag[idx];
          if (f === EXACT || (f === LOWER && s >= beta) || (f === UPPER && s <= alpha)) return s;
        }
      }
      if (cfg.adv && allowNull && !chk && depth >= 3 && Math.abs(beta) < MATE_BOUND && evaluate(pos) >= beta) {
        const hi = pos.hi, lo = pos.lo;
        pos.turn = -pos.turn; pos.hi = (pos.hi ^ ZS_HI) >>> 0; pos.lo = (pos.lo ^ ZS_LO) >>> 0;
        path.push({ hi: pos.hi, lo: pos.lo, check: false });
        const s = -(yield* negamax(depth - 3, -beta, -beta + 1, ply + 1, false));
        path.pop();
        pos.turn = -pos.turn; pos.hi = hi; pos.lo = lo;
        if (s >= beta && s < MATE_BOUND) return beta;
      }
      const list = ordered(pseudoMoves(pos, false), ttm, ply);
      const alpha0 = alpha;
      let best = -INF, bestMove = 0, legal = 0;
      for (let i = 0; i < list.length; i++) {
        const m = list[i];
        const quiet = !pos.board[mvTo(m)] && !mvPromo(m) && !givesDirectCheck(m);
        const r = tryMove(pos, m);
        if (!r) continue;
        legal++;
        path.push({ hi: pos.hi, lo: pos.lo, check: inCheck(pos, pos.turn) });
        let score;
        if (cfg.adv && legal > 4 && depth >= 3 && quiet && !chk) {
          const red = (legal > 20 && depth >= 4) ? 2 : 1;
          score = -(yield* negamax(depth - 1 - red, -alpha - 1, -alpha, ply + 1, true));
          if (score > alpha) score = -(yield* negamax(depth - 1, -beta, -alpha, ply + 1, true));
        } else if (cfg.adv && legal > 1) {
          score = -(yield* negamax(depth - 1, -alpha - 1, -alpha, ply + 1, true));
          if (score > alpha && score < beta) score = -(yield* negamax(depth - 1, -beta, -alpha, ply + 1, true));
        } else score = -(yield* negamax(depth - 1, -beta, -alpha, ply + 1, true));
        path.pop();
        unmakeMove(pos, m, r.cap);
        if (score > best) { best = score; bestMove = m; }
        if (score > alpha) alpha = score;
        if (alpha >= beta) {
          if (quiet) {
            const k = killers[ply] || (killers[ply] = [0, 0]);
            if (k[0] !== m) { k[1] = k[0]; k[0] = m; }
            history.set(m, Math.min(100000, (history.get(m) || 0) + depth * depth));
          }
          break;
        }
      }
      if (!legal) return -MATE + ply;
      let stored = best;
      if (stored > MATE_BOUND) stored += ply; else if (stored < -MATE_BOUND) stored -= ply;
      ttHi[idx] = pos.hi; ttLo[idx] = pos.lo; ttScore[idx] = stored; ttDepth[idx] = depth; ttMove[idx] = bestMove;
      ttFlag[idx] = best <= alpha0 ? UPPER : best >= beta ? LOWER : EXACT;
      return best;
    }
    return { S, path, negamax };
  }

  /* 反復深化。ジェネレータなのでメインスレッドでも分割実行できる。
     opts: {level, timeMs, analysis} / ctl: {stop} / report(progress) */
  function* search(rootPos, hist, opts, ctl, report) {
    const base = LEVELS[opts.level];
    const cfg = opts.analysis ? Object.assign({}, LEVELS[8]) : base;
    const noiseRange = opts.analysis ? 0 : cfg.noise;
    const timeMs = Math.max(80, opts.timeMs || cfg.time);
    const pos = clonePos(rootPos);
    const sign = pos.turn;
    let moves = legalMoves(pos);
    const result = (move, score, depth, nodes, start, extra) => {
      const t = Math.max(1, now() - start);
      const mate = Math.abs(score) > MATE_BOUND ? (MATE - Math.abs(score)) * (score > 0 ? 1 : -1) * sign : 0;
      return Object.assign({ move, score: score * sign, mate, depth, nodes, nps: Math.round(nodes * 1000 / t) }, extra || {});
    };
    if (!moves.length) return result(null, -MATE, 0, 0, now());
    if (!opts.analysis) {
      if (cfg.book && Math.random() < cfg.book) {
        const m = bookMove(pos);
        if (m !== null) return result(m, evaluate(pos), 0, 0, now(), { book: true });
      }
      if (cfg.random && Math.random() < cfg.random) {
        const m = moves[(Math.random() * moves.length) | 0];
        return result(m, evaluate(pos), 1, moves.length, now());
      }
    }
    const second = !opts.analysis && cfg.second && Math.random() < cfg.second;
    const sr = createSearcher(pos, hist, cfg, ctl), S = sr.S;
    S.deadline = S.start + timeMs;
    const capScore = m => pos.board[mvTo(m)] ? VAL[Math.abs(pos.board[mvTo(m)])] + 1000 : mvPromo(m) ? 500 : isDrop(m) ? -10 : 0;
    moves.sort((a, b) => capScore(b) - capScore(a));
    const noise = new Map(moves.map(m => [m, noiseRange ? Math.round((Math.random() * 2 - 1) * noiseRange) : 0]));
    let bestMove = moves[0], bestScore = evaluate(pos), doneDepth = 0;
    let lastReport = 0;
    const emit = (move, score, depth) => { lastReport = now(); if (report) report(result(move, score, depth, S.nodes, S.start)); };
    emit(bestMove, bestScore, 0);
    const maxDepth = cfg.depth;
    try {
      for (let d = 1; d <= maxDepth; d++) {
        let alpha = -INF, iterBest = null, iterScore = -INF;
        const scored = [];
        for (let i = 0; i < moves.length; i++) {
          const m = moves[i];
          const n = Math.abs(alpha) < MATE_BOUND ? noise.get(m) : 0;
          const r = tryMove(pos, m);
          if (!r) continue;
          sr.path.push({ hi: pos.hi, lo: pos.lo, check: inCheck(pos, pos.turn) });
          const lower = second || alpha === -INF ? -INF : alpha - n;
          let score;
          if (cfg.adv && lower > -INF) {
            score = -(yield* sr.negamax(d - 1, -lower - 1, -lower, 1, true));
            if (score > lower) score = -(yield* sr.negamax(d - 1, -INF, -lower, 1, true));
          } else score = -(yield* sr.negamax(d - 1, -INF, -lower, 1, true));
          sr.path.pop();
          unmakeMove(pos, m, r.cap);
          const adj = Math.abs(score) > MATE_BOUND ? score : score + n;
          scored.push([adj, score, m]);
          if (adj > alpha) {
            alpha = adj; iterBest = m; iterScore = score;
            if (d > 1) { bestMove = m; bestScore = score; emit(bestMove, bestScore, d - 1); }
          } else if (now() - lastReport > 250) emit(bestMove, bestScore, doneDepth);
          yield;
        }
        if (iterBest !== null) { bestMove = iterBest; bestScore = iterScore; }
        doneDepth = d;
        S.canAbort = true;
        scored.sort((a, b) => b[0] - a[0]);
        moves = scored.map(x => x[2]);
        if (second && d === maxDepth && scored.length > 1) {
          const k = 1 + ((Math.random() * Math.min(3, scored.length - 1)) | 0);
          bestMove = scored[k][2]; bestScore = scored[k][1];
        }
        emit(bestMove, bestScore, d);
        if (Math.abs(bestScore) > MATE_BOUND && d >= MATE - Math.abs(bestScore)) break;
        if (moves.length === 1 && d >= 3) break;
        if (ctl.stop) break;
        if (d >= 2 && now() - S.start > timeMs * (cfg.depth > 8 ? 0.55 : 1)) break;
      }
    } catch (e) {
      if (e !== ABORT) throw e;
    }
    return result(bestMove, bestScore, doneDepth, S.nodes, S.start);
  }

  /* 静止探索だけの即時評価（先手視点） */
  function quickEval(g) {
    const pos = clonePos(g.pos);
    if (!hasLegalMove(pos)) return -pos.turn * MATE;
    const sr = createSearcher(pos, g.hist, LEVELS[5], { stop: false }, 10);
    const it = sr.negamax(0, -INF, INF, 0, false);
    let r = it.next();
    while (!r.done) r = it.next();
    return r.value * pos.turn;
  }

  return {
    SENTE, GOTE, FU, KY, KE, GI, KI, KA, HI, OU, START_SFEN, MATE, MATE_BOUND, LEVELS, NAME, ZEN, KAN,
    mkMove, mvTo, mvFrom, mvPromo, isDrop, rowOf, colOf, inZone, canPromoteType, isDeadSquare,
    parseSfen, toSfen, clonePos, legalMoves, hasLegalMove, makeMove, unmakeMove, inCheck, attacked,
    toUsi, parseUsi, moveText, newGame, pushMove, replay, repetition, status, declarationInfo,
    exportKIF, exportCSA, exportSFEN, importText, evaluate, quickEval, search, bookErrors
  };
}
</script>
<script>
'use strict';
/* ================= 安全ストレージ ================= */
const Store = (() => {
  const mem = new Map();
  return {
    get(key, fallback) {
      let raw = mem.has(key) ? mem.get(key) : null;
      try { const v = window.localStorage.getItem(key); if (v !== null && !mem.has(key)) raw = v; } catch (e) { /* インメモリを使用 */ }
      if (raw === null) return fallback;
      try { const v = JSON.parse(raw); return v === null ? fallback : v; } catch (e) { return fallback; }
    },
    set(key, value) {
      const raw = JSON.stringify(value);
      try { window.localStorage.setItem(key, raw); mem.delete(key); } catch (e) { mem.set(key, raw); }
    },
    remove(key) {
      mem.delete(key);
      try { window.localStorage.removeItem(key); } catch (e) { mem.set(key, 'null'); }
    }
  };
})();
const K_SET = 'shogi.settings', K_STATS = 'shogi.stats', K_SAVE = 'shogi.saved';

/* ================= 木の駒音シンセ ================= */
/* 乾いた木の板どうしが瞬間的に密着する「ピシッ」「パチン」。音程が出ないよう、すべてノイズで作る */
function synthClack(sr, kind) {
  const heavy = kind === 'capture' || kind === 'check';
  const length = { move: 0.060, capture: 0.075, promote: 0.078, check: 0.078 }[kind] || 0.060;
  const len = Math.floor(sr * length);
  const out = new Float32Array(len);
  const biquad = (x, type, freq, q) => {
    const w = 2 * Math.PI * freq / sr, c = Math.cos(w), alpha = Math.sin(w) / (2 * q);
    const b = type === 'lp' ? [(1 - c) / 2, 1 - c, (1 - c) / 2] : type === 'hp' ? [(1 + c) / 2, -1 - c, (1 + c) / 2] : [alpha, 0, -alpha];
    let x1 = 0, x2 = 0, y1 = 0, y2 = 0;
    for (let i = 0; i < x.length; i++) {
      const y = (b[0] * x[i] + b[1] * x1 + b[2] * x2 + 2 * c * y1 - (1 - alpha) * y2) / (1 + alpha);
      x2 = x1; x1 = x[i]; y2 = y1; y1 = y;
      x[i] = y;
    }
    return x;
  };
  /* 指定の長さと減衰を持つノイズ */
  const noise = (seconds, attack, decay) => {
    const x = new Float32Array(Math.floor(sr * seconds));
    for (let i = 0; i < x.length; i++) {
      const t = i / sr;
      x[i] = (Math.random() * 2 - 1) * Math.min(1, (i + 1) / (sr * attack)) * Math.exp(-t / decay);
    }
    return x;
  };
  /* 層ごとに最大値をそろえてから混ぜる（音量比を毎回一定にする） */
  const mix = (at, x, gain) => {
    let peak = 0;
    for (let i = 0; i < x.length; i++) peak = Math.max(peak, Math.abs(x[i]));
    const start = Math.floor(at * sr);
    for (let i = 0; i < x.length && start + i < len; i++) out[start + i] += x[i] * gain / (peak || 1);
  };
  const tap = (at, g) => {
    /* ① 0〜3ms: 3〜8kHzを強調した鋭い破裂（ピシッ） */
    mix(at, biquad(biquad(noise(0.003, 0.00005, 0.0007), 'hp', 3000, 0.7), 'lp', 8000, 0.7), 1.0 * g);
    /* ② 約25ms: 1.5〜3kHzの乾いた木の質感 */
    mix(at + 0.001, biquad(noise(0.028, 0.0003, heavy ? 0.0065 : 0.0050), 'bp', 2100, 1.2), 0.85 * g);
    /* ③ 低域のノイズだけで作る鈍い衝撃（ゴツッ） */
    mix(at, biquad(biquad(noise(0.045, 0.0008, heavy ? 0.011 : 0.008), 'lp', 380, 0.8), 'lp', 420, 0.7), (heavy ? 0.42 : 0.25) * g);
  };
  tap(0, 1);
  if (heavy) tap(0.014, 0.55);                /* 駒どうしが当たる */
  if (kind === 'promote') tap(0.030, 0.6);    /* 裏返して置き直す */
  if (kind === 'check') tap(0.032, 0.8);      /* 王手は鋭く二度打ち */
  let peak = 0;
  for (let i = 0; i < len; i++) peak = Math.max(peak, Math.abs(out[i]));
  const level = (heavy ? 0.98 : 0.92) / (peak || 1), cut = Math.floor(sr * 0.006);
  for (let i = 0; i < len; i++) out[i] *= level * Math.min(1, (len - 1 - i) / cut);
  return out;
}
const Sound = (() => {
  let ctx = null, master = null, volume = 0.6, muted = false;
  function ensure() {
    try {
      if (!ctx) {
        const AC = window.AudioContext || window.webkitAudioContext;
        if (!AC) return false;
        ctx = new AC();
        master = ctx.createGain();
        master.connect(ctx.destination);
      }
      if (ctx.state === 'suspended') ctx.resume();
      master.gain.value = muted ? 0 : volume;
      return true;
    } catch (e) { return false; }
  }
  function play(kind) {
    if (muted || !ensure()) return;
    const t = ctx.currentTime;
    if (kind === 'tick') {
      const o = ctx.createOscillator(), g = ctx.createGain();
      o.frequency.value = 1050;
      g.gain.setValueAtTime(0.25, t);
      g.gain.exponentialRampToValueAtTime(0.0001, t + 0.09);
      o.connect(g); g.connect(master);
      o.start(t); o.stop(t + 0.1);
      return;
    }
    const data = synthClack(ctx.sampleRate, kind);
    const buf = ctx.createBuffer(1, data.length, ctx.sampleRate);
    buf.getChannelData(0).set(data);
    const src = ctx.createBufferSource();
    src.buffer = buf;
    src.playbackRate.value = 0.98 + Math.random() * 0.04; /* 毎回わずかに違う打ち味 */
    src.connect(master);
    src.start(t);
  }
  return {
    play, unlock: ensure,
    set(v, m) { volume = v; muted = m; if (master) master.gain.value = muted ? 0 : volume; }
  };
})();

/* ================= エンジンと探索ランナー ================= */
const engine = createShogiEngine();

function workerDriver() {
  self.onmessage = ev => {
    const d = ev.data;
    const g = engine.replay(d.startSfen, d.moves);
    const it = engine.search(g.pos, g.hist, d.opts, { stop: false }, p => self.postMessage({ id: d.id, type: 'progress', data: p }));
    let r = it.next();
    while (!r.done) r = it.next();
    self.postMessage({ id: d.id, type: 'done', data: r.value });
  };
}
const Runner = (() => {
  let worker = null, workerUrl = null, useWorker = true, job = null, serial = 0;
  const channel = typeof MessageChannel !== 'undefined' ? new MessageChannel() : null;
  const queue = [];
  if (channel) channel.port1.onmessage = () => { const f = queue.shift(); if (f) f(); };
  const defer = f => { if (channel) { queue.push(f); channel.port2.postMessage(0); } else setTimeout(f, 0); };

  function killWorker() { if (worker) { worker.terminate(); worker = null; } }
  function makeWorker() {
    if (!workerUrl) {
      const code = 'const engine=(' + createShogiEngine.toString() + ')();\n(' + workerDriver.toString() + ')();';
      workerUrl = URL.createObjectURL(new Blob([code], { type: 'application/javascript' }));
    }
    const w = new Worker(workerUrl);
    w.onmessage = ev => {
      const d = ev.data;
      if (!job || d.id !== job.id) return;
      if (d.type === 'progress') progress(job, d.data);
      else finish(job, d.data);
    };
    w.onerror = ev => {
      if (ev && ev.preventDefault) ev.preventDefault();
      useWorker = false; killWorker();
      if (job) runMain(job);
    };
    return w;
  }
  function progress(j, data) {
    j.last = data;
    if (j.onProgress) j.onProgress(data);
    if (j.forceRequested && data.move !== null && data.depth >= 1) finish(j, data);
  }
  function finish(j, data) {
    if (job !== j) return;
    job = null;
    if (j.busyWorker) { j.busyWorker = false; if (data === j.last) killWorker(); }
    j.onDone(data);
  }
  function runMain(j) {
    j.busyWorker = false;
    const g = engine.replay(j.startSfen, j.moves);
    j.ctl = { stop: !!j.forceRequested };
    const it = engine.search(g.pos, g.hist, j.opts, j.ctl, p => { if (job === j) progress(j, p); });
    const chunk = () => {
      if (job !== j) return;
      const t = performance.now();
      let r;
      do { r = it.next(); } while (!r.done && performance.now() - t < 14);
      if (r.done) finish(j, r.value);
      else if ((j.turns = (j.turns || 0) + 1) % 4 === 0) setTimeout(chunk, 0);
      else defer(chunk);
    };
    setTimeout(chunk, 0);
  }
  return {
    start(spec) {
      this.cancel();
      const j = Object.assign({ id: ++serial }, spec);
      job = j;
      if (useWorker) {
        try {
          if (!worker) worker = makeWorker();
          j.busyWorker = true;
          worker.postMessage({ id: j.id, startSfen: j.startSfen, moves: j.moves, opts: j.opts });
          return;
        } catch (e) { useWorker = false; killWorker(); }
      }
      runMain(j);
    },
    /* 今すぐ指させる */
    force() {
      if (!job) return;
      job.forceRequested = true;
      if (job.ctl) job.ctl.stop = true;
      if (job.last && job.last.move !== null && job.last.depth >= 1) finish(job, job.last);
    },
    cancel() {
      if (!job) return;
      if (job.busyWorker) killWorker();
      if (job.ctl) job.ctl.stop = true;
      job = null;
    },
    get mode() { return useWorker ? 'worker' : 'main'; }
  };
})();

/* ================= 状態 ================= */
const $ = id => document.getElementById(id);
const DEFAULTS = { mode: 'cpu', turn: 'sente', level: 3, slv: 5, glv: 5, time: 'unlimited', main: 10, byo: 30, undo: 'unlimited',
  serious: false, maxMoves: 500, text: 'two', volume: 0.6, mute: false, delay: 0.8, seat: 'turn' };
const LEVEL_LABEL = ['', 'Lv1 超入門（15級相当）', 'Lv2 入門（10級相当）', 'Lv3 初級下（7級相当）', 'Lv4 初級上（4級相当）',
  'Lv5 中級下（1級相当）', 'Lv6 中級上（初段相当）', 'Lv7 上級（二段相当）', 'Lv8 最強（有段相当）'];
const TIME_PRESET = { unlimited: null, '3m': [180, 0], '10m': [600, 0], '10m30': [600, 30], '1m10': [60, 10] };
const oneOf = (...a) => v => a.includes(v);
const within = (lo, hi) => v => typeof v === 'number' && v >= lo && v <= hi;
const isLevel = v => Number.isInteger(v) && v >= 1 && v <= 8;
const VALID = {
  mode: oneOf('cpu', 'pvp', 'watch'), turn: oneOf('sente', 'gote', 'random'), level: isLevel, slv: isLevel, glv: isLevel,
  time: oneOf('unlimited', '3m', '10m', '10m30', '1m10', 'custom'), main: within(0, 600), byo: within(0, 600),
  undo: oneOf('unlimited', '3', '0'), serious: oneOf(true, false), maxMoves: oneOf(0, 256, 500), text: oneOf('one', 'two'),
  volume: within(0, 1), mute: oneOf(true, false), delay: within(0.3, 2), seat: oneOf('face', 'turn')
};
/* 壊れた値は捨てて既定値を保つ */
function mergeSettings(target, source) {
  if (source && typeof source === 'object') for (const k in VALID) if (VALID[k](source[k])) target[k] = source[k];
  return target;
}
const settings = mergeSettings(Object.assign({}, DEFAULTS), Store.get(K_SET, {}));
const saveSettings = () => Store.set(K_SET, settings);

const G = {
  cfg: Object.assign({}, settings), game: engine.newGame(), times: [], evals: [0], mates: [0],
  players: { '1': { type: 'human' }, '-1': { type: 'cpu', level: 3 } },
  clocks: null, undoLeft: Infinity, redo: [], result: null, active: false, countStats: false,
  viewPly: null, branch: null, flipped: false, sel: null, hint: null,
  thinking: false, thinkPurpose: null, think: null, paused: false, stepOnce: false,
  timer: null, flipTimer: null, undoBy: { '1': Infinity, '-1': Infinity }, turnSpent: 0, lastTick: performance.now(), names: null, animate: null, viewCache: null
};
const sideName = c => c > 0 ? '先手' : '後手';
const isWatch = () => G.players['1'].type === 'cpu' && G.players['-1'].type === 'cpu';
const isPvp = () => G.players['1'].type === 'human' && G.players['-1'].type === 'human';
/* 2人対戦の「待った」は各自の回数（戻すのは直前に指した側） */
const undoRemaining = () => isPvp() ? G.undoBy[-G.game.pos.turn] : G.undoLeft;
function useUndo() {
  if (isPvp()) { const c = -G.game.pos.turn; if (G.undoBy[c] !== Infinity) G.undoBy[c]--; }
  else if (G.undoLeft !== Infinity) G.undoLeft--;
}
const undoPlies = () => !isPvp() && G.game.pos.turn === humanSide() ? 2 : 1;
const isFace = () => isPvp() && G.cfg.seat === 'face';
const faceLayout = () => document.body.classList.contains('face');
function syncLayout() {
  const want = isFace() && (G.active || !$('mResult').hidden);
  if (want === faceLayout()) return;
  document.body.classList.toggle('face', want);
  $('barTop').classList.toggle('rotated', want);
  closePromo(); resize(); placeHands();
}
/* 2人対戦（交代）では指す側を手前にする。向かい合いでは盤を固定 */
function orient() {
  clearTimeout(G.flipTimer); G.flipTimer = null;
  if (!isPvp() || !G.active || G.viewPly !== null || G.branch) return;
  G.flipped = !isFace() && G.game.pos.turn === -1;
  closePromo(); placeHands();
}
const humanSide = () => G.players['1'].type === 'human' ? 1 : G.players['-1'].type === 'human' ? -1 : 0;
const modalOpen = () => ['mLobby', 'mIO', 'mStats', 'mConfirm', 'mResult'].some(id => !$(id).hidden);
const suspended = () => ['mLobby', 'mIO', 'mStats', 'mConfirm'].some(id => !$(id).hidden);
const hideAids = () => G.cfg.serious && G.active && !isWatch();

/* 画面に表示中の局面 */
function view() {
  if (!G.branch && G.viewPly === null) return G.game;
  const moves = G.branch ? G.game.moves.slice(0, G.branch.base).concat(G.branch.moves) : G.game.moves.slice(0, G.viewPly);
  const key = G.game.startSfen + '|' + moves.join(',');
  if (!G.viewCache || G.viewCache.key !== key) G.viewCache = { key, g: engine.replay(G.game.startSfen, moves) };
  return G.viewCache.g;
}
const viewedPly = () => G.viewPly === null ? G.game.moves.length : G.viewPly;

/* ================= 駒の描画 ================= */
const TWO = { 1: '歩兵', 2: '香車', 3: '桂馬', 4: '銀将', 5: '金将', 6: '角行', 7: '飛車', 9: 'と', 10: '成香', 11: '成桂', 12: '成銀', 14: '龍馬', 15: '龍王' };
const ONE = { 1: '歩', 2: '香', 3: '桂', 4: '銀', 5: '金', 6: '角', 7: '飛', 9: 'と', 10: '杏', 11: '圭', 12: '全', 14: '馬', 15: '龍' };
const SCALE = { 1: .84, 2: .88, 3: .9, 4: .94, 5: .94, 6: .98, 7: .98, 8: 1.02, 9: .84, 10: .88, 11: .9, 12: .94, 14: .98, 15: .98 };
function pieceHTML(piece) {
  const t = Math.abs(piece), one = settings.text === 'one';
  const label = t === 8 ? (piece > 0 ? (one ? '玉' : '玉将') : (one ? '王' : '王将')) : (one ? ONE[t] : TWO[t]);
  const rot = (piece < 0) !== G.flipped;
  const text = label.length === 1
    ? '<text x="50" y="80" font-size="58">' + label + '</text>'
    : '<text x="50" y="56" font-size="37">' + label[0] + '</text><text x="50" y="96" font-size="37">' + label[1] + '</text>';
  const s = SCALE[t];
  return '<div class="piece' + (t > 8 ? ' pro' : '') + (rot ? ' rot' : '') + '"><svg viewBox="0 0 100 110">' +
    '<g transform="translate(50 55) scale(' + s + ') translate(-50 -55)">' +
    '<path d="M50 3 L84 19 L96 106 L4 106 L16 19 Z" fill="url(#tsuge)" stroke="#7d5722" stroke-width="2.5" stroke-linejoin="round"/>' +
    '<path d="M50 8 L80 23 L91 101" fill="none" stroke="#fff4d0" stroke-width="2" opacity=".6"/>' + text + '</g></svg></div>';
}

/* ================= 盤面 ================= */
const cells = [];
function buildBoard() {
  const board = $('board');
  for (let i = 0; i < 81; i++) {
    const d = document.createElement('div');
    d.className = 'cell';
    d.addEventListener('click', () => onCell(G.flipped ? 80 - i : i));
    board.appendChild(d);
    cells.push({ el: d, key: '' });
  }
  for (const x of [3, 6]) for (const y of [3, 6]) {
    const s = document.createElement('div');
    s.className = 'star'; s.style.left = (x * 100 / 9) + '%'; s.style.top = (y * 100 / 9) + '%';
    board.appendChild(s);
  }
}
const cellOf = sq => cells[G.flipped ? 80 - sq : sq].el;
function renderBoard() {
  const g = view(), pos = g.pos;
  const last = g.moves.length ? g.moves[g.moves.length - 1] : null;
  const targets = new Set(G.sel ? G.sel.moves.map(engine.mvTo) : []);
  const checkSq = engine.inCheck(pos, pos.turn) ? pos.board.indexOf(8 * pos.turn) : -1;
  for (let sq = 0; sq < 81; sq++) {
    const idx = G.flipped ? 80 - sq : sq, c = cells[idx], p = pos.board[sq];
    const key = p + ':' + settings.text + ':' + G.flipped;
    if (c.key !== key) { c.el.innerHTML = p ? pieceHTML(p) : ''; c.key = key; }
    let cls = 'cell';
    if (last !== null && engine.mvTo(last) === sq) cls += ' last';
    if (last !== null && engine.mvFrom(last) === sq) cls += ' lastFrom';
    if (G.sel && G.sel.from === sq) cls += ' sel';
    if (targets.has(sq)) cls += p ? ' tgt cap' : ' tgt';
    if (checkSq === sq) cls += ' check';
    if (G.hint && G.hint.ply === g.moves.length) {
      if (engine.mvTo(G.hint.move) === sq) cls += ' hintTo';
      if (engine.mvFrom(G.hint.move) === sq) cls += ' hintFrom';
    }
    c.el.className = cls;
  }
  $('files').innerHTML = Array.from({ length: 9 }, (_, i) => '<span>' + (G.flipped ? i + 1 : 9 - i) + '</span>').join('');
  $('ranks').innerHTML = Array.from({ length: 9 }, (_, i) => '<span>' + engine.KAN[G.flipped ? 9 - i : i + 1] + '</span>').join('');
  $('checkBadge').hidden = checkSq < 0;
}
const handEls = { '1': document.createElement('div'), '-1': document.createElement('div') };
function renderHands() {
  const pos = view().pos;
  for (const c of [1, -1]) {
    const el = handEls[c], ci = c > 0 ? 0 : 1;
    el.className = 'hand';
    el.innerHTML = '<span class="lbl">' + (c > 0 ? '☗先手' : '☖後手') + '</span>';
    for (let t = 7; t >= 1; t--) {
      const n = pos.hands[ci][t];
      if (!n) continue;
      const d = document.createElement('div');
      const selected = G.sel && G.sel.drop === t && pos.turn === c;
      d.className = 'hp' + (selected ? ' sel' : '');
      d.dataset.t = t;
      d.innerHTML = pieceHTML(t * c) + (n > 1 ? '<span class="badge">' + n + '</span>' : '');
      d.addEventListener('click', () => onHand(c, t));
      el.appendChild(d);
    }
  }
}
const wide = window.matchMedia('(min-width:960px)');
function placeHands() {
  const top = G.flipped ? 1 : -1;
  const host = wide.matches && !faceLayout() ? [$('slotTop'), $('slotBot')] : [$('barTop').children[1], $('barBot').children[1]];
  host[0].appendChild(handEls[top]);
  host[1].appendChild(handEls[-top]);
}
function resize() {
  const vw = document.documentElement.clientWidth, vh = window.innerHeight;
  let cw;
  if (faceLayout()) {
    cw = Math.min(Math.floor((Math.min(vw, 800) - 36) / 9), Math.floor((vh - 44 - 2 * 50 - 2 * 46 - 48) / 9 / 1.08), 70);
    cw = Math.max(cw, 28);
  } else if (wide.matches) {
    cw = Math.min(Math.floor((vh - 44 - 2 * 50 - 50) / 9 / 1.08), Math.floor((vw - 390 - 120) / 9), 70);
    cw = Math.max(cw, 40);
  } else {
    const byWidth = Math.floor((Math.min(vw, 600) - 36) / 9);
    const byHeight = Math.floor((vh - 44 - 20 - 2 * 50 - 30 - 100) / 9 / 1.08);
    cw = Math.min(byWidth, Math.max(byHeight, 31));
  }
  document.documentElement.style.setProperty('--cw', cw + 'px');
  document.documentElement.style.setProperty('--ch', Math.round(cw * 1.08) + 'px');
}

function animateMove(m, mover) {
  const to = engine.mvTo(m), dest = cellOf(to), piece = dest.querySelector('.piece');
  if (!piece) return;
  let src;
  if (engine.isDrop(m)) src = handEls[mover].querySelector('.hp[data-t="' + (engine.mvFrom(m) - 81) + '"]') || handEls[mover];
  else src = cellOf(engine.mvFrom(m));
  const a = src.getBoundingClientRect(), b = dest.getBoundingClientRect();
  piece.style.transform = 'translate(' + (a.left + a.width / 2 - b.left - b.width / 2) + 'px,' + (a.top + a.height / 2 - b.top - b.height / 2) + 'px)';
  piece.getBoundingClientRect();
  piece.classList.add('moving');
  piece.style.transform = '';
  setTimeout(() => piece.classList.remove('moving'), 260);
}

/* ================= 表示全般 ================= */
const fmtClock = sec => { const s = Math.ceil(sec - 1e-6); return Math.floor(s / 60) + ':' + String(s % 60).padStart(2, '0'); };
function renderClocks() {
  const turn = G.game.pos.turn;
  for (const c of [1, -1]) {
    const bar = (c === (G.flipped ? 1 : -1)) ? $('barTop') : $('barBot'), el = bar.children[2];
    bar.classList.toggle('turn', G.active && turn === c);
    if (!G.clocks) { el.className = 'clock'; el.textContent = '∞'; continue; }
    const k = G.clocks[c], inByo = k.main <= 0 && G.cfg.byoSec > 0;
    const left = inByo ? k.byo : k.main;
    el.className = 'clock' + (G.active && turn === c && left <= 10 && (inByo || G.cfg.byoSec === 0) ? ' warn' : '');
    el.innerHTML = fmtClock(Math.max(0, left)) + '<small>' + (inByo ? '秒読み' : G.cfg.byoSec ? '＋' + G.cfg.byoSec + '秒' : '切れ負け') + '</small>';
  }
}
function renderPlayers() {
  for (const c of [1, -1]) {
    const bar = (c === (G.flipped ? 1 : -1)) ? $('barTop') : $('barBot'), p = G.players[c];
    const who = G.names ? G.names[c > 0 ? 0 : 1] : p.type === 'human' ? (isPvp() ? 'プレイヤー' : 'あなた') : 'CPU Lv' + p.level;
    const b = document.createElement('b');
    b.textContent = (c > 0 ? '☗' : '☖') + sideName(c);
    let label = who;
    if (faceLayout()) {
      const pos = G.game.pos;
      label = G.result ? (!G.result.winner ? '引き分け' : G.result.winner === c ? '勝ち' : '負け')
        : pos.turn !== c ? '相手の番' : engine.inCheck(pos, c) ? '王手！' : 'あなたの番';
    }
    bar.children[0].replaceChildren(b, document.createTextNode(label));
  }
}
const cpText = (cp, mate) => {
  if (mate) return (mate > 0 ? '▲' : '△') + '詰み(' + Math.abs(mate) + '手)';
  if (Math.abs(cp) > engine.MATE_BOUND) return (cp > 0 ? '▲' : '△') + '詰み';
  return (cp > 0 ? '+' : '') + Math.round(cp);
};
function renderEval() {
  const hidden = hideAids();
  $('evalWrap').style.visibility = hidden ? 'hidden' : '';
  $('secGraph').style.visibility = hidden ? 'hidden' : '';
  const ply = viewedPly();
  let cp = G.evals[ply] || 0, mate = G.mates[ply] || 0;
  if (G.branch) { cp = G.branch.eval || 0; mate = G.branch.mate || 0; }
  const win = mate ? (mate > 0 ? 1 : 0) : 1 / (1 + Math.exp(-cp / 600));
  const fill = $('evalFill'), pct = (win * 100).toFixed(1) + '%';
  if (wide.matches) { fill.style.height = pct; fill.style.width = ''; } else { fill.style.width = pct; fill.style.height = ''; }
  $('evalBar').classList.toggle('flip', G.flipped);
  $('evalText').textContent = Math.round(win * 100) + '%';
  $('evalText').title = '先手の勝率 ' + pct;
  if (hidden) { $('graph').innerHTML = ''; $('graphNote').textContent = ''; return; }
  const n = G.game.moves.length, W = 600, H = 180;
  const x = i => n ? (i / n) * (W - 8) + 4 : 4;
  const y = v => H / 2 - Math.max(-3000, Math.min(3000, v)) / 3000 * (H / 2 - 6);
  const pts = [];
  for (let i = 0; i <= n; i++) pts.push(x(i).toFixed(1) + ',' + y(G.evals[i] || 0).toFixed(1));
  const area = 'M4,' + H / 2 + ' L' + pts.join(' L') + ' L' + x(n).toFixed(1) + ',' + H / 2 + ' Z';
  $('graph').innerHTML =
    '<path d="' + area + '" fill="#c9a35b" opacity=".22"/>' +
    '<line x1="0" x2="600" y1="90" y2="90" stroke="#667" stroke-width="1" vector-effect="non-scaling-stroke"/>' +
    '<polyline points="' + pts.join(' ') + '" fill="none" stroke="#e3bd74" stroke-width="2" vector-effect="non-scaling-stroke"/>' +
    '<line x1="' + x(ply) + '" x2="' + x(ply) + '" y1="0" y2="180" stroke="#e0503f" stroke-width="2" vector-effect="non-scaling-stroke"/>' +
    '<text x="6" y="16" fill="#9ba6bd" font-size="13">▲有利</text><text x="6" y="174" fill="#9ba6bd" font-size="13">△有利</text>';
  $('graphNote').textContent = ply + '手目： ' + cpText(G.evals[ply] || 0, G.mates[ply]);
}
const REASON = { resign: '投了', mate: '詰み', sennichite: '千日手', perpetual: '連続王手の千日手（王手側の反則負け）', maxmoves: '最大手数到達（持将棋）', timeout: '時間切れ', declare: '入玉宣言' };
const resultText = r => (r.winner ? sideName(r.winner) + 'の勝ち' : '引き分け') + '：' + REASON[r.reason];
function renderKifu() {
  const list = $('kifuList'), cur = viewedPly();
  let html = '<div class="kr' + (cur === 0 ? ' cur' : '') + '" data-p="0"><span>0</span><span>開始局面</span><span></span></div>';
  G.game.texts.forEach((t, i) => {
    html += '<div class="kr' + (cur === i + 1 ? ' cur' : '') + '" data-p="' + (i + 1) + '"><span>' + (i + 1) + '</span><span>' + t + '</span><span>' +
      Math.round(G.times[i] || 0) + '秒</span></div>';
  });
  if (G.result) html += '<div class="kr"><span></span><span>' + resultText(G.result) + '</span></div>';
  list.innerHTML = html;
  const el = list.querySelector('.cur');
  if (el) {
    const top = el.offsetTop - list.offsetTop;
    if (top < list.scrollTop || top > list.scrollTop + list.clientHeight - 22) list.scrollTop = top - list.clientHeight / 2;
  }
}
function renderControls() {
  const pos = view().pos, live = G.viewPly === null && !G.branch;
  const myTurn = G.active && live && G.players[G.game.pos.turn].type === 'human';
  const watch = isWatch(), n = G.game.moves.length;
  const left = G.active && !watch ? undoRemaining() : Infinity;
  $('btnUndo').disabled = !(G.active && !watch && left > 0 && n >= undoPlies());
  $('btnUndo').textContent = '待った' + (left === Infinity ? '' : '（' + left + '）');
  $('btnRedo').disabled = !(G.active && !watch && G.redo.length);
  $('btnHint').disabled = hideAids() || watch && G.active || (G.active && live && !myTurn);
  $('btnResign').disabled = !(G.active && !watch);
  const decl = myTurn && engine.declarationInfo(pos).ok;
  $('btnDeclare').disabled = !decl;
  $('btnDeclare').classList.toggle('lit', !!decl);
  $('watchCtl').hidden = !(watch && G.active);
  $('btnPause').textContent = G.paused ? '再開' : '一時停止';
  $('btnStep').disabled = !G.paused || G.thinking;
  $('btnForce').hidden = !(G.thinking && G.thinkPurpose === 'move');
  $('navFirst').disabled = $('navPrev').disabled = viewedPly() === 0 && !G.branch;
  $('navNext').disabled = G.viewPly === null || !!G.branch;
  $('navLast').disabled = G.viewPly === null && !G.branch;
  $('btnText').textContent = settings.text === 'two' ? '二字' : '一字';
  $('btnMute').innerHTML = '<svg class="icon" viewBox="0 0 24 24"><path d="M4 9h4l5-4v14l-5-4H4z" fill="currentColor"/>' +
    (settings.mute || !settings.volume ? '<path d="M16 9l6 6M22 9l-6 6"/>' : '<path d="M16 9q2 3 0 6M19 6.5q4 5.5 0 11"/>') + '</svg>';
  for (const id of ['volume', 'delay']) { const r = $(id); r.style.setProperty('--v', (r.value - r.min) * 100 / (r.max - r.min) + '%'); }

  const banner = $('viewBanner');
  banner.hidden = live;
  if (!live) {
    $('viewMsg').textContent = G.branch ? '検討中（本譜' + G.branch.base + '手目から' + G.branch.moves.length + '手）' : '過去局面を閲覧中（第' + G.viewPly + '手）';
    const restart = $('btnRestart');
    restart.disabled = G.active && !watch && undoRemaining() <= 0;
    restart.textContent = G.active && !watch && undoRemaining() !== Infinity ? 'この局面から対局再開（待った1回分）' : 'この局面から対局再開（以降を上書き）';
    $('btnLatest').textContent = G.branch ? '本譜に戻る' : '最新手へ戻る';
  }
  let status;
  if (G.result) status = resultText(G.result);
  else if (!G.active) status = '対局開始前';
  else status = G.game.moves.length + '手 ・ ' + sideName(G.game.pos.turn) + '番' + (G.paused && watch ? '（停止中）' : '');
  $('statusText').textContent = status;
}
function renderThink() {
  const t = G.think, hidden = hideAids();
  const head = G.thinking ? (G.thinkPurpose === 'move' ? sideName(G.game.pos.turn) + 'CPUが思考中…' : G.thinkPurpose === 'hint' ? 'ヒントを探索中…' : 'AI解析中…')
    : t ? (t.purpose === 'move' ? '直前のCPU思考' : t.purpose === 'hint' ? 'ヒント' : 'AI解析結果') : '思考情報';
  $('thinkHead').textContent = head;
  if (!t) { $('thinkMove').textContent = ''; $('thinkSub').textContent = ''; return; }
  $('thinkMove').textContent = hidden ? '' : (t.text || '') + (t.book ? '（定跡）' : '');
  $('thinkSub').textContent = '深さ ' + t.depth + (hidden ? '' : ' ／ 評価値 ' + cpText(t.score, t.mate)) +
    ' ／ ' + t.nodes.toLocaleString() + '局面（' + Math.round(t.nps / 1000) + 'k/秒）' + (Runner.mode === 'main' ? ' ／ 単一スレッド' : '');
}
function render() {
  syncLayout();
  renderBoard(); renderHands(); renderPlayers(); renderClocks(); renderControls(); renderFace(); renderKifu(); renderEval(); renderThink();
  if (G.animate) { animateMove(G.animate.move, G.animate.mover); G.animate = null; }
}

/* 向かい合いモード: 各自の手元の操作ボタン */
const faceHost = c => c > 0 ? $('faceBot') : $('faceTop');
function renderFace() {
  if (!faceLayout()) return;
  const pos = G.game.pos, live = G.active && G.viewPly === null && !G.branch;
  for (const c of [1, -1]) {
    const [u, r, d] = faceHost(c).children, left = G.undoBy[c];
    u.textContent = '待った' + (left === Infinity ? '' : '（' + left + '）');
    u.disabled = !(live && pos.turn === -c && left > 0 && G.game.moves.length > 0);
    r.disabled = !G.active;
    d.disabled = !(live && pos.turn === c && engine.declarationInfo(pos).ok);
    d.classList.toggle('lit', !d.disabled);
  }
}
function bindFace() {
  for (const c of [1, -1]) {
    const [u, r, d] = faceHost(c).children;
    u.addEventListener('click', undo);
    r.addEventListener('click', () => {
      if (!G.active) return;
      ask('投了の確認', sideName(c) + 'が投了しますか？', () => finish({ winner: -c, reason: 'resign' }), { ok: '投了する', rotate: c < 0 });
    });
    d.addEventListener('click', () => { if (!d.disabled) finish({ winner: c, reason: 'declare' }); });
  }
}

/* ================= 思考の起動 ================= */
function stopThinking() {
  clearTimeout(G.timer); G.timer = null;
  Runner.cancel();
  G.thinking = false; G.thinkPurpose = null;
}
function runSearch(purpose, g, opts, done) {
  G.thinking = true; G.thinkPurpose = purpose;
  const pos = g.pos, lastTo = g.lastTo;
  const show = d => {
    G.think = Object.assign({ purpose, text: d.move === null ? '' : engine.moveText(pos, d.move, lastTo) }, d);
    renderThink();
  };
  Runner.start({
    startSfen: g.startSfen, moves: g.moves.slice(), opts, onProgress: show,
    onDone: d => { G.thinking = false; G.thinkPurpose = null; show(d); done(d); }
  });
  renderControls(); renderThink();
}
function budget(side, level) {
  let ms = engine.LEVELS[level].time;
  if (G.clocks) {
    const k = G.clocks[side], byo = G.cfg.byoSec * 1000;
    const avail = k.main > 0 ? k.main * 1000 / 35 + byo * 0.7 : byo ? k.byo * 1000 * 0.75 : 100;
    ms = Math.min(ms, Math.max(100, avail));
  }
  return Math.round(ms);
}
function schedule() {
  clearTimeout(G.timer); G.timer = null;
  if (suspended()) return;
  if (!G.active) { analyzeSoon(); return; }
  if (G.viewPly !== null || G.branch) return;
  const side = G.game.pos.turn, p = G.players[side];
  if (p.type !== 'cpu' || G.thinking) return;
  const watch = isWatch();
  if (watch && G.paused && !G.stepOnce) return;
  G.timer = setTimeout(() => {
    G.timer = null;
    if (!G.active || suspended()) return;
    if (engine.declarationInfo(G.game.pos).ok) { finish({ winner: side, reason: 'declare' }); return; }
    runSearch('move', G.game, { level: p.level, timeMs: budget(side, p.level) }, d => {
      if (!G.active || d.move === null || G.game.pos.turn !== side) return;
      G.stepOnce = false;
      if (d.depth > 0 && !d.book) { G.evals[G.game.moves.length] = d.score; G.mates[G.game.moves.length] = d.mate; }
      const mateAfter = d.mate && Math.abs(d.mate) > 1 ? d.mate - Math.sign(d.mate) : 0;
      commitMove(d.move, mateAfter);
    });
  }, watch ? settings.delay * 1000 : 260);
}
function analyzeSoon() {
  if (G.active || !(G.names || G.result || G.game.moves.length || G.branch)) return;
  G.timer = setTimeout(() => {
    G.timer = null;
    const g = view(), ply = viewedPly(), branch = G.branch;
    if (engine.status(g, 0)) return;
    runSearch('analysis', g, { level: 7, timeMs: 1200, analysis: true }, d => {
      if (branch) { branch.eval = d.score; branch.mate = d.mate; }
      else { G.evals[ply] = d.score; G.mates[ply] = d.mate; }
      renderEval();
    });
  }, 300);
}

/* ================= 対局進行 ================= */
function playMoveSound(pos, m, captured) {
  if (engine.inCheck(pos, pos.turn)) Sound.play('check');
  else if (engine.mvPromo(m)) Sound.play('promote');
  else Sound.play(captured ? 'capture' : 'move');
}
function commitMove(m, mate, fromRedo) {
  const mover = G.game.pos.turn, captured = G.game.pos.board[engine.mvTo(m)] !== 0;
  engine.pushMove(G.game, m);
  const n = G.game.moves.length;
  G.times[n - 1] = G.turnSpent; G.turnSpent = 0;
  if (G.clocks) G.clocks[mover].byo = G.cfg.byoSec;
  const q = engine.quickEval(G.game);
  G.evals[n] = mate ? Math.sign(mate) * (engine.MATE - Math.abs(mate)) : q;
  G.mates[n] = mate || 0;
  G.evals.length = G.mates.length = n + 1;
  if (!fromRedo && G.players[mover].type === 'human') G.redo = [];
  G.sel = null; G.hint = null;
  clearTimeout(G.flipTimer); G.flipTimer = null;
  playMoveSound(G.game.pos, m, captured);
  G.animate = { move: m, mover };
  const st = engine.status(G.game, G.cfg.maxMoves);
  if (st) { finish(st); return; }
  autosave();
  render();
  schedule();
  /* 指した手を見せてから盤を回す */
  if (isPvp() && !isFace()) G.flipTimer = setTimeout(() => { orient(); render(); }, 700);
}
function recordStats(result) {
  const human = humanSide();
  if (!G.countStats || !human || isWatch() || isPvp()) return;
  G.countStats = false;
  const level = G.players[-human].level, stats = Store.get(K_STATS, {});
  const s = stats[level] || { w: 0, l: 0, d: 0, streak: 0, max: 0 };
  if (result.winner === human) { s.w++; s.streak++; s.max = Math.max(s.max, s.streak); }
  else if (result.winner === 0) { s.d++; s.streak = 0; }
  else { s.l++; s.streak = 0; }
  stats[level] = s;
  Store.set(K_STATS, stats);
}
function finish(result) {
  stopThinking();
  G.result = result; G.active = false; G.sel = null; G.hint = null;
  const n = G.game.moves.length;
  if (result.winner && result.reason === 'mate') { G.evals[n] = result.winner * engine.MATE; G.mates[n] = 0; }
  recordStats(result);
  Store.remove(K_SAVE);
  closePromo();
  const h = humanSide();
  $('resTitle').textContent = !result.winner ? '引き分け' : isWatch() || isPvp() ? sideName(result.winner) + 'の勝ち' : result.winner === h ? '勝利！' : '敗北';
  $('resBody').textContent = resultText(result) + '（' + n + '手）';
  $('resMirror').hidden = !isFace();
  $('resMirrorText').textContent = $('resTitle').textContent + '（' + n + '手）' + resultText(result);
  $('mResult').hidden = false;
  render();
}
function autosave() {
  if (!G.active) return;
  Store.set(K_SAVE, {
    cfg: G.cfg, startSfen: G.game.startSfen, moves: G.game.moves.map(engine.toUsi), times: G.times, evals: G.evals, mates: G.mates,
    players: G.players, clocks: G.clocks, undoLeft: G.undoLeft === Infinity ? -1 : G.undoLeft, undoBy: [1, -1].map(c => G.undoBy[c] === Infinity ? -1 : G.undoBy[c]), countStats: G.countStats,
    flipped: G.flipped, names: G.names, turnSpent: G.turnSpent
  });
}
function timeConfig(cfg) {
  const p = cfg.time === 'custom' ? [Math.max(0, cfg.main) * 60, Math.max(0, cfg.byo)] : TIME_PRESET[cfg.time];
  if (!p || (!p[0] && !p[1])) return null;
  return p;
}
const freshClocks = t => t ? { '1': { main: t[0], byo: t[1] }, '-1': { main: t[0], byo: t[1] } } : null;
function resetState() {
  stopThinking(); closePromo();
  clearTimeout(G.flipTimer); G.flipTimer = null;
  Object.assign(G, { viewPly: null, branch: null, sel: null, hint: null, think: null, paused: false, stepOnce: false, redo: [],
    result: null, turnSpent: 0, names: null, animate: null, viewCache: null, lastTick: performance.now() });
  $('resumeBanner').hidden = true;
}
/* record: 読み込んだ棋譜（なければ平手の新規対局） */
function startGame(cfg, players, record) {
  resetState();
  G.cfg = Object.assign({}, cfg);
  G.game = record ? engine.replay(record.startSfen, record.moves) : engine.newGame();
  G.times = record ? record.times.slice() : [];
  G.evals = [engine.quickEval(engine.newGame(G.game.startSfen))];
  G.mates = [0];
  if (G.game.moves.length) {
    const g = engine.newGame(G.game.startSfen);
    for (const m of G.game.moves) { engine.pushMove(g, m); G.evals.push(Math.round(engine.evaluate(g.pos) * g.pos.turn)); G.mates.push(0); }
  }
  G.players = players;
  const t = timeConfig(G.cfg);
  G.cfg.byoSec = t ? t[1] : 0;
  G.clocks = freshClocks(t);
  G.undoLeft = G.cfg.undo === 'unlimited' ? Infinity : Number(G.cfg.undo);
  G.undoBy = { '1': G.undoLeft, '-1': G.undoLeft };
  G.flipped = isPvp() ? !isFace() && G.game.pos.turn === -1 : humanSide() === -1;
  G.countStats = !record && !isWatch() && !isPvp();
  G.active = true;
  closeModals();
  placeHands();
  const st = engine.status(G.game, G.cfg.maxMoves);
  if (st) { G.countStats = false; finish(st); return; }
  autosave(); render(); schedule();
}
function playersFromConfig(cfg, human) {
  if (cfg.mode === 'pvp') return { '1': { type: 'human' }, '-1': { type: 'human' } };
  if (cfg.mode === 'watch') return { '1': { type: 'cpu', level: cfg.slv }, '-1': { type: 'cpu', level: cfg.glv } };
  const p = {};
  p[human] = { type: 'human' };
  p[-human] = { type: 'cpu', level: cfg.level };
  return p;
}
function furigoma(done) {
  const tosses = Array.from({ length: 5 }, () => Math.random() < 0.5);
  const fu = tosses.filter(Boolean).length, human = fu >= 3 ? 1 : -1;
  const coins = tosses.map(f => '<span class="' + (f ? '' : 'to') + '">' + (f ? '歩' : 'と') + '</span>').join('');
  ask('振り駒の結果', '<div class="coins">' + coins + '</div>歩が' + fu + '枚、と金が' + (5 - fu) + '枚。<br>あなたは<b>' + sideName(human) + '</b>です。', () => done(human), { ok: '対局開始', noCancel: true });
}
function restoreSaved(s) {
  const g = engine.newGame(s.startSfen);
  for (const u of s.moves) {
    const m = engine.parseUsi(u);
    if (m === null || !engine.legalMoves(engine.clonePos(g.pos)).includes(m)) throw new Error('保存データの指し手が不正です: ' + u);
    engine.pushMove(g, m);
  }
  if (!s.cfg || !s.players || ![s.players['1'], s.players['-1']].every(p => p && (p.type === 'human' || (p.type === 'cpu' && isLevel(p.level))))) throw new Error('保存データが不完全です');
  resetState();
  Object.assign(G, { cfg: s.cfg, game: g, times: s.times || [], evals: s.evals || [0], mates: s.mates || [0], players: s.players,
    clocks: s.clocks, undoLeft: s.undoLeft < 0 ? Infinity : s.undoLeft, countStats: !!s.countStats, flipped: !!s.flipped,
    names: s.names || null, turnSpent: s.turnSpent || 0, active: true });
  const each = i => { const v = s.undoBy ? s.undoBy[i] : -1; return v < 0 ? Infinity : v; };
  G.undoBy = { '1': each(0), '-1': each(1) };
  closeModals(); orient(); placeHands();
  const st = engine.status(G.game, G.cfg.maxMoves);
  if (st) { finish(st); return; }
  render(); schedule();
}

/* ================= 操作 ================= */
function canTouch() {
  if (modalOpen()) return false;
  if (G.active) return !G.flipTimer && G.viewPly === null && !G.branch && G.players[G.game.pos.turn].type === 'human';
  return true; /* 終局後・読込局面は自由に検討できる */
}
function select(sel) {
  const g = view();
  const all = engine.legalMoves(engine.clonePos(g.pos));
  const moves = sel.drop ? all.filter(m => engine.mvFrom(m) === 81 + sel.drop) : all.filter(m => engine.mvFrom(m) === sel.from);
  G.sel = Object.assign({ moves }, sel);
  renderBoard(); renderHands();
}
function deselect() { if (G.sel) { G.sel = null; renderBoard(); renderHands(); } }
function onCell(sq) {
  Sound.unlock();
  if (!canTouch()) return;
  const pos = view().pos;
  if (G.sel) {
    const list = G.sel.moves.filter(m => engine.mvTo(m) === sq);
    if (list.length === 1) { userMove(list[0]); return; }
    if (list.length === 2) { openPromo(sq, list); return; }
    if (G.sel.from === sq) { deselect(); return; }
  }
  if (pos.board[sq] * pos.turn > 0) select({ from: sq });
  else deselect();
}
function onHand(color, t) {
  Sound.unlock();
  if (!canTouch() || view().pos.turn !== color) return;
  if (G.sel && G.sel.drop === t) deselect(); else select({ drop: t });
}
function userMove(m) {
  closePromo();
  G.sel = null;
  if (G.active) {
    stopThinking();
    commitMove(m);
    return;
  }
  /* 感想戦の検討手 */
  stopThinking();
  const g = view(), mover = g.pos.turn, captured = g.pos.board[engine.mvTo(m)] !== 0;
  if (!G.branch) G.branch = { base: viewedPly(), moves: [] };
  G.branch.moves.push(m);
  G.viewPly = G.branch.base;
  G.hint = null;
  const after = view();
  G.branch.eval = engine.quickEval(after); G.branch.mate = 0;
  playMoveSound(after.pos, m, captured);
  G.animate = { move: m, mover };
  render(); schedule();
}
function openPromo(sq, list) {
  const pos = view().pos, m0 = list.find(m => engine.mvPromo(m)), m1 = list.find(m => !engine.mvPromo(m));
  const piece = pos.board[engine.mvFrom(m0)], box = $('promo');
  box.innerHTML = '';
  [[m0, piece + 8 * Math.sign(piece), '成'], [m1, piece, '不成']].forEach(([m, p, label]) => {
    const b = document.createElement('button');
    b.innerHTML = '<span class="pv">' + pieceHTML(p) + '</span>' + label;
    b.addEventListener('click', () => userMove(m));
    box.appendChild(b);
  });
  box.classList.toggle('rotated', faceLayout() && pos.turn < 0);
  box.hidden = false; $('promoShade').hidden = false;
  const r = cellOf(sq).getBoundingClientRect(), w = box.offsetWidth, h = box.offsetHeight;
  let left = Math.max(4, Math.min(window.innerWidth - w - 4, r.left + r.width / 2 - w / 2));
  let top = r.bottom + 4;
  if (top + h > window.innerHeight - 4) top = r.top - h - 4;
  box.style.left = left + 'px'; box.style.top = Math.max(4, top) + 'px';
}
function closePromo() { $('promo').hidden = true; $('promoShade').hidden = true; }

function goto(ply) {
  const n = G.game.moves.length;
  ply = Math.max(0, Math.min(n, ply));
  stopThinking(); closePromo();
  G.branch = null; G.sel = null; G.hint = null; G.think = null;
  G.viewPly = ply === n ? null : ply;
  orient(); render(); schedule();
}
function stepBack() {
  if (G.branch) {
    stopThinking();
    G.branch.moves.pop(); G.sel = null;
    if (!G.branch.moves.length) { const b = G.branch.base; G.branch = null; goto(b); return; }
    G.branch.eval = engine.quickEval(view()); G.branch.mate = 0;
    render(); schedule();
  } else goto(viewedPly() - 1);
}
function stepForward() { if (!G.branch) goto(viewedPly() + 1); }

function resetByoyomi() { if (G.clocks) for (const c of [1, -1]) G.clocks[c].byo = G.cfg.byoSec; }
function rebuild(moves) {
  G.game = engine.replay(G.game.startSfen, moves);
  G.times.length = moves.length;
  G.evals.length = G.mates.length = moves.length + 1;
}
function undo() {
  if ($('btnUndo').disabled) return;
  const n = G.game.moves.length, k = undoPlies();
  if (G.viewPly !== null || n < k) { if (G.viewPly !== null) goto(n); return; }
  stopThinking(); closePromo();
  useUndo(); /* 手を戻す前の手番で、誰の回数かが決まる */
  G.redo.push({ moves: G.game.moves.slice(n - k), times: G.times.slice(n - k), evals: G.evals.slice(n - k + 1), mates: G.mates.slice(n - k + 1) });
  rebuild(G.game.moves.slice(0, n - k));
  G.sel = null; G.hint = null; G.think = null; G.turnSpent = 0;
  resetByoyomi();
  orient(); autosave(); render(); schedule();
}
function redo() {
  if ($('btnRedo').disabled || G.viewPly !== null) return;
  stopThinking();
  const e = G.redo.pop();
  for (const m of e.moves) engine.pushMove(G.game, m);
  G.times.push(...e.times); G.evals.push(...e.evals); G.mates.push(...e.mates);
  G.sel = null; G.hint = null; G.turnSpent = 0;
  resetByoyomi();
  Sound.play('move');
  orient(); autosave(); render(); schedule();
}
function restartHere() {
  const moves = view().moves.slice();
  const ongoing = G.active;
  if (ongoing && !isWatch()) {
    if (undoRemaining() <= 0) return;
    useUndo();
  }
  stopThinking();
  const keep = G.branch ? G.branch.base : viewedPly();
  const times = G.times.slice(0, keep);
  const g = engine.newGame(G.game.startSfen), evals = [engine.quickEval(g)];
  for (const m of moves) { engine.pushMove(g, m); evals.push(Math.round(engine.evaluate(g.pos) * g.pos.turn)); }
  G.game = g; G.times = moves.map((_, i) => times[i] || 0); G.evals = evals; G.mates = evals.map(() => 0);
  if (!ongoing) {
    G.countStats = false;
    G.names = null;
    G.undoLeft = G.cfg.undo === 'unlimited' ? Infinity : Number(G.cfg.undo);
    G.undoBy = { '1': G.undoLeft, '-1': G.undoLeft };
    const t = timeConfig(G.cfg);
    G.clocks = freshClocks(t); G.cfg.byoSec = t ? t[1] : 0;
  }
  Object.assign(G, { viewPly: null, branch: null, result: null, active: true, sel: null, hint: null, think: null, redo: [], turnSpent: 0 });
  const st = engine.status(G.game, G.cfg.maxMoves);
  if (st) { finish(st); return; }
  $('resumeBanner').hidden = true;
  orient(); autosave(); render(); schedule();
}
function hint() {
  if ($('btnHint').disabled || modalOpen()) return;
  stopThinking();
  const g = view();
  if (engine.status(g, 0)) return;
  runSearch('hint', g, { level: 7, timeMs: 1500, analysis: true }, d => {
    if (d.move === null) return;
    G.hint = { move: d.move, ply: g.moves.length };
    render();
    toast('ヒント: ' + engine.moveText(g.pos, d.move, g.lastTo) + '（' + cpText(d.score, d.mate) + '）' +
      (engine.isDrop(d.move) ? ' 持ち駒の' + engine.NAME[engine.mvFrom(d.move) - 81] + 'を打つ' : ''));
  });
}
function takeOver(side) {
  if (!isWatch() || !G.active) return;
  stopThinking();
  G.players = Object.assign({}, G.players, { [side]: { type: 'human' } });
  G.countStats = false; G.paused = false; G.stepOnce = false; G.names = null;
  G.flipped = side === -1; G.viewPly = null; G.branch = null; G.turnSpent = 0;
  placeHands(); autosave(); render(); schedule();
  toast(sideName(side) + 'を引き継ぎました');
}

/* ================= 時計 ================= */
function tick() {
  const t = performance.now(), dt = (t - G.lastTick) / 1000;
  G.lastTick = t;
  if (!G.active || suspended()) return;
  const side = G.game.pos.turn, p = G.players[side];
  const running = p.type === 'human' || (G.thinking && G.thinkPurpose === 'move');
  if (!running) return;
  G.turnSpent += dt;
  if (!G.clocks) return;
  const k = G.clocks[side];
  const before = Math.ceil(k.main > 0 ? k.main : k.byo);
  let rest = dt;
  if (k.main > 0) { const use = Math.min(k.main, rest); k.main -= use; rest -= use; }
  if (k.main <= 0) {
    k.main = 0;
    if (G.cfg.byoSec > 0) k.byo -= rest;
    if (G.cfg.byoSec === 0 || k.byo <= 0) { k.byo = 0; finish({ winner: -side, reason: 'timeout' }); return; }
  }
  const after = Math.ceil(k.main > 0 ? k.main : k.byo);
  const counting = (k.main <= 0 && G.cfg.byoSec > 0) || G.cfg.byoSec === 0;
  if (p.type === 'human' && counting && after < before && after <= 10) Sound.play('tick');
  renderClocks();
}

/* ================= モーダル ================= */
let confirmCallback = null;
function openModal(id) {
  stopThinking(); closePromo();
  for (const m of ['mLobby', 'mIO', 'mStats', 'mResult']) $(m).hidden = m !== id;
  renderControls();
}
function closeModals() { for (const m of ['mLobby', 'mIO', 'mStats', 'mResult', 'mConfirm']) $(m).hidden = true; confirmCallback = null; }
function dismiss() { closeModals(); G.lastTick = performance.now(); render(); schedule(); }
function ask(title, html, onOk, opt) {
  stopThinking(); closePromo();
  $('cfTitle').textContent = title;
  $('cfBody').innerHTML = html;
  $('cfOk').textContent = (opt && opt.ok) || 'OK';
  $('cfCancel').hidden = !!(opt && opt.noCancel);
  confirmCallback = onOk;
  $('mConfirm').firstElementChild.classList.toggle('rotated', !!(opt && opt.rotate));
  $('mConfirm').hidden = false;
}
let toastTimer = null;
function toast(msg) {
  const el = $('toast');
  el.textContent = msg; el.hidden = false;
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => { el.hidden = true; }, 3500);
}

/* ---- ロビー ---- */
const radio = name => document.querySelector('input[name="' + name + '"]:checked').value;
function syncLobby() {
  const watch = radio('mode') === 'watch';
  document.querySelectorAll('.pvpOnly').forEach(e => { e.hidden = radio('mode') !== 'pvp'; });
  document.querySelectorAll('.cpuOnly').forEach(e => { e.hidden = radio('mode') !== 'cpu'; });
  document.querySelectorAll('.watchOnly').forEach(e => { e.hidden = !watch; });
  $('customTime').hidden = $('cfgTime').value !== 'custom';
}
function openLobby() {
  for (const name of ['mode', 'turn', 'seat']) {
    const el = document.querySelector('input[name="' + name + '"][value="' + settings[name] + '"]');
    if (el) el.checked = true;
  }
  $('cfgLevel').value = settings.level; $('cfgSente').value = settings.slv; $('cfgGote').value = settings.glv;
  $('cfgTime').value = settings.time; $('cfgMain').value = settings.main; $('cfgByo').value = settings.byo;
  $('cfgUndo').value = settings.undo; $('cfgSerious').checked = settings.serious;
  $('cfgMax').value = settings.maxMoves; $('cfgText').value = settings.text;
  syncLobby();
  openModal('mLobby');
}
function readLobby() {
  const num = (id, d, max) => { const v = Number($(id).value); return $(id).value !== '' && v >= 0 ? Math.min(max, Math.floor(v)) : d; };
  Object.assign(settings, {
    mode: radio('mode'), turn: radio('turn'), seat: radio('seat'), level: Number($('cfgLevel').value), slv: Number($('cfgSente').value), glv: Number($('cfgGote').value),
    time: $('cfgTime').value, main: num('cfgMain', 10, 600), byo: num('cfgByo', 30, 600), undo: $('cfgUndo').value,
    serious: $('cfgSerious').checked, maxMoves: Number($('cfgMax').value), text: $('cfgText').value
  });
  saveSettings();
}
function startFromLobby() {
  Sound.unlock();
  readLobby();
  const cfg = Object.assign({}, settings);
  const go = human => startGame(cfg, playersFromConfig(cfg, human));
  if (cfg.mode === 'cpu' && cfg.turn === 'random') { closeModals(); furigoma(go); }
  else go(cfg.turn === 'gote' ? -1 : 1);
}

/* ---- 入出力 ---- */
let ioFormat = 'kif';
function currentRecord() {
  const human = humanSide();
  const names = G.names || [1, -1].map(c => G.players[c].type === 'human' ? (isPvp() ? sideName(c) : 'あなた') : 'CPU Lv' + G.players[c].level);
  return { startSfen: G.game.startSfen, moves: G.game.moves, times: G.times, result: G.result, names, human };
}
function refreshIO() {
  const rec = currentRecord();
  $('ioOut').value = ioFormat === 'kif' ? engine.exportKIF(rec) : ioFormat === 'csa' ? engine.exportCSA(rec) : engine.exportSFEN(rec);
  $('sfenNow').textContent = ioFormat === 'sfen' ? '表示中の局面: sfen ' + engine.toSfen(view().pos) : '';
  $('sfenNow').style.cssText = 'font-size:11px;word-break:break-all;user-select:all;margin:4px 0';
  document.querySelectorAll('.itabs button').forEach(b => b.classList.toggle('on', b.dataset.f === ioFormat));
  $('ioError').textContent = '';
}
function copyText(el) {
  const fallback = () => {
    el.focus(); el.select();
    let ok = false;
    try { ok = document.execCommand('copy'); } catch (e) { ok = false; }
    toast(ok ? 'コピーしました' : 'コピーできません。選択して手動でコピーしてください');
  };
  if (navigator.clipboard && window.isSecureContext) navigator.clipboard.writeText(el.value).then(() => toast('コピーしました'), fallback);
  else fallback();
}
function download(name, content) {
  const url = URL.createObjectURL(new Blob([content], { type: 'text/plain;charset=utf-8' }));
  const a = document.createElement('a');
  a.href = url; a.download = name;
  document.body.appendChild(a); a.click(); a.remove();
  setTimeout(() => URL.revokeObjectURL(url), 4000);
}
const stamp = () => { const d = new Date(), p = n => String(n).padStart(2, '0'); return d.getFullYear() + p(d.getMonth() + 1) + p(d.getDate()) + '-' + p(d.getHours()) + p(d.getMinutes()); };
function readTextFile(file, done, errorEl) {
  const reader = new FileReader();
  reader.onload = () => {
    let text;
    try { text = new TextDecoder('utf-8', { fatal: true }).decode(reader.result); }
    catch (e) {
      try { text = new TextDecoder('shift_jis').decode(reader.result); }
      catch (e2) { text = new TextDecoder().decode(reader.result); }
    }
    done(text);
  };
  reader.onerror = () => { errorEl('ファイルを読み込めませんでした'); };
  reader.readAsArrayBuffer(file);
}
function doImport(play, mode) {
  const text = $('ioIn').value;
  let record;
  try {
    if (!text.trim()) throw new Error('読み込む内容を入力してください');
    record = engine.importText(text, ioFormat);
  } catch (e) { $('ioError').textContent = '読み込めません（現在の対局はそのままです）\n' + e.message; return; }
  const g = engine.replay(record.startSfen, record.moves);
  const boardResult = engine.status(g, 0);
  if (play && boardResult) { $('ioError').textContent = 'この局面は終局しています。「読み込んで感想戦」を使ってください'; return; }
  const cfg = Object.assign({}, settings, { mode: mode || 'cpu' });
  if (play) {
    startGame(cfg, playersFromConfig(cfg, g.pos.turn), record);
  } else {
    autosave();
    resetState();
    G.cfg = Object.assign({}, cfg, { byoSec: 0 });
    G.game = g; G.times = record.times.slice(); G.names = record.names;
    const r = engine.newGame(record.startSfen);
    G.evals = [engine.quickEval(r)];
    for (const m of record.moves) { engine.pushMove(r, m); G.evals.push(Math.round(engine.evaluate(r.pos) * r.pos.turn)); }
    G.mates = G.evals.map(() => 0);
    G.players = { '1': { type: 'human' }, '-1': { type: 'cpu', level: cfg.level } };
    G.clocks = null; G.undoLeft = 0; G.countStats = false; G.active = false; G.flipped = false;
    G.result = record.result || boardResult;
    $('resumeBanner').hidden = !Store.get(K_SAVE, null);
    closeModals(); placeHands(); render();
    schedule();
  }
  toast('読み込みました（' + record.moves.length + '手）');
}

/* ---- 戦績 ---- */
function renderStats() {
  const stats = Store.get(K_STATS, {});
  let html = '<tr><th>難易度</th><th>対局</th><th>勝</th><th>敗</th><th>分</th><th>勝率</th><th>連勝</th><th>最大</th></tr>';
  for (let l = 1; l <= 8; l++) {
    const s = stats[l] || { w: 0, l: 0, d: 0, streak: 0, max: 0 };
    const rate = s.w + s.l ? Math.round(s.w * 100 / (s.w + s.l)) + '%' : '—';
    const row = [s.w + s.l + s.d, s.w, s.l, s.d, rate, s.streak, s.max];
    html += '<tr><td>Lv' + l + '</td>' + row.map(v => '<td>' + v + '</td>').join('') + '</tr>';
  }
  $('statsTable').innerHTML = html;
}
function backup() {
  download('shogi-backup-' + stamp() + '.json', JSON.stringify({ app: 'shogi-offline', version: 1, settings, stats: Store.get(K_STATS, {}), saved: Store.get(K_SAVE, null) }, null, 1));
}
function restore(text) {
  let data;
  try {
    data = JSON.parse(text);
    if (!data || data.app !== 'shogi-offline' || !data.settings || typeof data.settings !== 'object' || !data.stats || typeof data.stats !== 'object') throw new Error('このアプリのバックアップではありません');
    for (const key of Object.keys(data.stats)) {
      const s = data.stats[key];
      if (!(Number(key) >= 1 && Number(key) <= 8) || !['w', 'l', 'd', 'streak', 'max'].every(f => Number.isInteger(s[f]) && s[f] >= 0)) throw new Error('戦績データが不正です');
    }
    if (data.saved) {
      const g = engine.newGame(data.saved.startSfen);
      if (!data.saved.cfg || !data.saved.players || ![data.saved.players['1'], data.saved.players['-1']].every(p => p && (p.type === 'human' || (p.type === 'cpu' && isLevel(p.level))))) throw new Error('進行中対局のデータが不完全です');
      for (const u of data.saved.moves) {
        const m = engine.parseUsi(u);
        if (m === null || !engine.legalMoves(engine.clonePos(g.pos)).includes(m)) throw new Error('進行中対局の指し手が不正です: ' + u);
        engine.pushMove(g, m);
      }
    }
  } catch (e) { toast('復元できません: ' + e.message); return; }
  ask('復元の確認', '現在の設定・戦績・進行中の対局を、バックアップの内容で置き換えます。', () => {
    mergeSettings(settings, data.settings);
    saveSettings();
    Store.set(K_STATS, data.stats);
    if (data.saved) { Store.set(K_SAVE, data.saved); try { restoreSaved(data.saved); } catch (e) { toast(e.message); } }
    else {
      Store.remove(K_SAVE);
      /* バックアップに途中対局がなければ、進行中の対局も終わらせる */
      if (G.active) {
        resetState();
        Object.assign(G, { game: engine.newGame(), times: [], evals: [0], mates: [0], active: false });
        placeHands();
      }
    }
    applySound();
    render();
    toast('復元しました');
  });
}

/* ================= 初期化 ================= */
function applySound() {
  Sound.set(settings.volume, settings.mute);
  $('volume').value = Math.round(settings.volume * 100);
  $('delay').value = Math.round(settings.delay * 10);
  $('delayText').textContent = settings.delay.toFixed(1) + '秒';
}
function toggleText() { settings.text = settings.text === 'two' ? 'one' : 'two'; saveSettings(); render(); }
function flip() { if (faceLayout()) return; G.flipped = !G.flipped; closePromo(); placeHands(); render(); }
function togglePause() {
  if (!isWatch() || !G.active) return;
  G.paused = !G.paused; G.stepOnce = false;
  if (G.paused) stopThinking();
  render(); schedule();
}
function bind() {
  const on = (id, f) => $(id).addEventListener('click', f);
  on('btnUndo', undo); on('btnRedo', redo); on('btnHint', hint); on('btnFlip', flip); on('btnNew', openLobby);
  on('btnResign', () => {
    if (!G.active) return;
    const side = isPvp() ? G.game.pos.turn : humanSide();
    ask('投了の確認', (isPvp() ? sideName(side) + 'が' : '') + '投了しますか？', () => finish({ winner: -side, reason: 'resign' }), { ok: '投了する' });
  });
  on('btnDeclare', () => { if (!$('btnDeclare').disabled) finish({ winner: G.game.pos.turn, reason: 'declare' }); });
  on('btnForce', () => Runner.force());
  on('btnPause', togglePause);
  on('btnStep', () => { G.stepOnce = true; goto(G.game.moves.length); });
  on('btnTakeS', () => takeOver(1)); on('btnTakeG', () => takeOver(-1));
  on('btnText', toggleText); on('btnText2', toggleText);
  on('btnMute', () => { settings.mute = !settings.mute; saveSettings(); applySound(); renderControls(); });
  $('volume').addEventListener('input', e => { settings.volume = e.target.value / 100; settings.mute = false; saveSettings(); Sound.set(settings.volume, false); renderControls(); });
  $('volume').addEventListener('change', () => Sound.play('move'));
  $('delay').addEventListener('input', e => { settings.delay = e.target.value / 10; saveSettings(); renderControls(); $('delayText').textContent = settings.delay.toFixed(1) + '秒'; });
  on('navFirst', () => goto(0)); on('navPrev', stepBack); on('navNext', stepForward); on('navLast', () => goto(G.game.moves.length));
  $('kifuList').addEventListener('click', e => { const r = e.target.closest('.kr[data-p]'); if (r) goto(Number(r.dataset.p)); });
  $('graph').addEventListener('click', e => {
    const r = $('graph').getBoundingClientRect(), n = G.game.moves.length;
    const x = (e.clientX - r.left) / r.width * 600;
    goto(Math.round((x - 4) / 592 * n));
  });
  on('btnLatest', () => goto(G.branch ? G.branch.base : G.game.moves.length));
  on('btnRestart', () => {
    if (!G.active && Store.get(K_SAVE, null)) ask('上書きの確認', '保存されている途中の対局は上書きされます。', restartHere, { ok: 'この局面から再開' });
    else restartHere();
  });
  on('promoShade', () => { closePromo(); deselect(); });
  on('btnStart', startFromLobby);
  document.querySelectorAll('input[name="mode"]').forEach(e => e.addEventListener('change', syncLobby));
  $('cfgTime').addEventListener('change', syncLobby);
  $('cfgText').addEventListener('change', e => { settings.text = e.target.value; saveSettings(); render(); });
  document.querySelectorAll('.openLobby').forEach(b => b.addEventListener('click', openLobby));
  document.querySelectorAll('.openIO').forEach(b => b.addEventListener('click', () => { openModal('mIO'); refreshIO(); }));
  document.querySelectorAll('.openStats').forEach(b => b.addEventListener('click', () => { openModal('mStats'); renderStats(); }));
  document.querySelectorAll('[data-close]').forEach(b => b.addEventListener('click', dismiss));
  on('btnReview', () => { closeModals(); goto(G.game.moves.length); });
  on('cfCancel', () => { $('mConfirm').hidden = true; confirmCallback = null; G.lastTick = performance.now(); schedule(); });
  on('cfOk', () => {
    const f = confirmCallback;
    $('mConfirm').hidden = true; confirmCallback = null; G.lastTick = performance.now();
    if (f) f();
    if (!G.thinking && !G.timer) schedule();
  });
  document.querySelectorAll('.itabs button').forEach(b => b.addEventListener('click', () => { ioFormat = b.dataset.f; refreshIO(); }));
  on('btnCopy', () => copyText($('ioOut')));
  on('btnDownload', () => download('shogi-' + stamp() + '.' + ioFormat, (ioFormat === 'kif' ? '\uFEFF' : '') + $('ioOut').value));
  $('ioFile').addEventListener('change', e => {
    const f = e.target.files[0];
    if (!f) return;
    const ext = f.name.split('.').pop().toLowerCase();
    if (['kif', 'kifu', 'csa', 'sfen'].includes(ext)) { ioFormat = ext === 'kifu' ? 'kif' : ext; refreshIO(); }
    readTextFile(f, t => { $('ioIn').value = t; }, m => { $('ioError').textContent = m; });
    e.target.value = '';
  });
  on('btnImportReview', () => doImport(false)); on('btnImportPlay', () => doImport(true)); on('btnImportPvp', () => doImport(true, 'pvp'));
  on('btnStatsReset', () => ask('戦績リセット', 'すべての戦績を削除します。元に戻せません。', () => { Store.remove(K_STATS); renderStats(); }, { ok: 'リセット' }));
  on('btnBackup', backup);
  on('btnRestore', () => $('restoreFile').click());
  $('restoreFile').addEventListener('change', e => { const f = e.target.files[0]; if (f) readTextFile(f, restore, toast); e.target.value = ''; });
  on('btnResume', () => {
    const s = Store.get(K_SAVE, null);
    try { restoreSaved(s); }
    catch (e) { Store.remove(K_SAVE); $('resumeBanner').hidden = true; toast('再開できませんでした: ' + e.message); openLobby(); }
  });
  on('btnDiscard', () => { Store.remove(K_SAVE); $('resumeBanner').hidden = true; openLobby(); });
  document.querySelectorAll('#tabs button').forEach(b => b.addEventListener('click', () => {
    document.querySelectorAll('#tabs button').forEach(x => x.classList.toggle('on', x === b));
    document.querySelectorAll('.sec').forEach(s => s.classList.toggle('on', s.id === b.dataset.tab));
    $(b.dataset.tab).scrollIntoView({ behavior: 'smooth', block: 'nearest' });
  }));
  document.addEventListener('keydown', e => {
    if (e.ctrlKey || e.metaKey || e.altKey) return;
    const tag = (e.target.tagName || '').toLowerCase();
    if (tag === 'input' || tag === 'textarea' || tag === 'select') return;
    if (e.key === 'Escape') { if (!$('promo').hidden) { closePromo(); deselect(); } else if (modalOpen() && $('mConfirm').hidden) dismiss(); return; }
    if (modalOpen()) return;
    const key = e.key.toLowerCase();
    if (key === 'z') undo();
    else if (key === 'y') redo();
    else if (key === 'f') flip();
    else if (key === 'h') hint();
    else if (e.key === 'ArrowLeft') { e.preventDefault(); stepBack(); }
    else if (e.key === 'ArrowRight') { e.preventDefault(); stepForward(); }
    else if (e.key === ' ') { e.preventDefault(); if (tag === 'button') e.target.blur(); togglePause(); }
  });
  document.addEventListener('pointerdown', () => Sound.unlock());
  window.addEventListener('resize', () => { resize(); renderEval(); });
  wide.addEventListener ? wide.addEventListener('change', () => { resize(); placeHands(); render(); }) : wide.addListener(() => { resize(); placeHands(); render(); });
  window.addEventListener('pagehide', autosave);
}
function init() {
  document.querySelectorAll('select.lv').forEach(s => {
    for (let l = 1; l <= 8; l++) s.add(new Option(LEVEL_LABEL[l], l));
  });
  buildBoard();
  applySound();
  bind();
  bindFace();
  resize();
  placeHands();
  render();
  setInterval(tick, 100);
  const saved = Store.get(K_SAVE, null);
  if (saved && saved.moves) $('resumeBanner').hidden = false;
  else openLobby();
}
init();
</script>
</body>
</html>