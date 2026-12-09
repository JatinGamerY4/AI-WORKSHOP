
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#0b0d15">
<meta name="description" content="Studio AI — AI background remover and audio source separation studio.">
<title>Studio AI — Creative AI Workspace</title>
<style>
:root{color-scheme:dark;--bg:#0b0d15;--panel:#151824;--panel2:#191d2d;--ink:#f4f3fb;--muted:#a3a5bb;--soft:#777b95;--line:#2c3045;--purple:#a294ff;--purple2:#7563ef;--green:#4ee18b;--shadow:0 28px 90px rgba(0,0,0,.34)}
*{box-sizing:border-box}
html{scroll-behavior:smooth;background:var(--bg)}
body{margin:0;min-height:100vh;font-family:Inter,ui-sans-serif,system-ui,-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;color:var(--ink);background:radial-gradient(ellipse at 12% -8%,rgba(112,91,255,.22),transparent 38rem),radial-gradient(ellipse at 94% 12%,rgba(33,180,151,.10),transparent 32rem),linear-gradient(180deg,#0b0d15 0%,#10121c 54%,#0b0d15 100%);background-attachment:fixed}
button,input{font:inherit}button{cursor:pointer}button:disabled{cursor:not-allowed;opacity:.55}[hidden]{display:none!important}
.topbar{width:min(1460px,calc(100% - 52px));height:82px;margin:auto;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid rgba(151,145,199,.14)}
.brand{display:flex;align-items:center;gap:13px;font-weight:900;letter-spacing:-.8px}
.brand-mark{width:42px;height:42px;border-radius:14px;display:grid;place-items:center;color:#fff;background:linear-gradient(145deg,#a595ff,#6653ec 68%,#3c9cba);box-shadow:0 10px 30px rgba(112,91,245,.28)}
.brand-mark svg{width:22px;height:22px}
.brand-name{font-size:19px}
.brand-name span{color:var(--purple)}
.privacy-pill{display:inline-flex;align-items:center;gap:8px;padding:9px 14px;border:1px solid rgba(155,150,198,.19);border-radius:999px;color:#c4c4d5;background:rgba(24,26,39,.78);backdrop-filter:blur(12px);font-size:10px;font-weight:800;letter-spacing:.45px}
.privacy-dot{width:7px;height:7px;border-radius:50%;background:#28b77a;box-shadow:0 0 0 4px rgba(40,183,122,.12),0 0 12px rgba(40,183,122,.45)}
main{width:min(1160px,calc(100% - 44px));margin:auto;padding:58px 0 62px}
.tool-page{animation:pageIn .28s ease both}
@keyframes pageIn{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}
.hero{text-align:center;margin-bottom:38px}
.eyebrow{display:inline-flex;align-items:center;gap:7px;color:#b7adff;background:rgba(116,96,244,.12);border:1px solid rgba(157,143,255,.25);border-radius:999px;padding:8px 14px;font-size:10px;font-weight:900;letter-spacing:1.45px;text-transform:uppercase}
.hero h1{color:#faf9ff;font-size:clamp(42px,6.5vw,68px);line-height:1.01;letter-spacing:-3.2px;font-weight:900;margin:21px 0 15px}
.hero h1 span{color:transparent;background:linear-gradient(100deg,#b2a5ff 5%,#8c7aff 50%,#73d7c4 100%);-webkit-background-clip:text;background-clip:text}
.hero p{margin:0 auto;max-width:670px;color:#a5a6bb;font-size:14px;line-height:1.8}
.tool-choices{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:20px;margin:35px auto 10px;max-width:960px}
.tool-choice{min-height:270px;text-align:left;padding:31px;border:1px solid #30334a;border-radius:25px;background:linear-gradient(145deg,rgba(27,30,48,.98),rgba(18,21,34,.98));box-shadow:0 22px 65px rgba(0,0,0,.22);color:#f4f3fc;display:flex;flex-direction:column;align-items:flex-start;position:relative;overflow:hidden;transition:.22s}
.tool-choice:before{content:"";position:absolute;right:-55px;top:-70px;width:190px;height:190px;border-radius:50%;background:rgba(126,105,255,.10);filter:blur(5px);pointer-events:none}
.tool-choice.audio-choice:before{background:rgba(44,190,157,.11)}
.tool-choice:hover{transform:translateY(-5px);border-color:#6659a5;box-shadow:0 27px 75px rgba(0,0,0,.32)}
.choice-icon{width:58px;height:58px;display:grid;place-items:center;border-radius:18px;background:rgba(145,125,255,.15);color:#b8abff;font-size:27px;margin-bottom:24px}
.audio-choice .choice-icon{background:rgba(39,190,155,.13);color:#71e0c0}
.choice-title{font-size:22px;font-weight:900;letter-spacing:-.5px;color:#f7f6ff}
.choice-desc{font-size:13px;color:#a1a4bb;line-height:1.7;margin-top:9px;max-width:320px}
.choice-cta{margin-top:auto;padding-top:22px;color:#b2a5ff;font-size:12px;font-weight:900;letter-spacing:.2px}
.choice-cta b{font-size:16px;margin-left:6px}
.back-home{border:1px solid #35384f;background:#202337;color:#d1d0e1;padding:10px 15px;border-radius:11px;font-weight:800;font-size:11px;letter-spacing:.15px;margin:0 0 18px}
.back-home:hover{background:#292d43}
.workspace{color:var(--ink);background:linear-gradient(145deg,rgba(24,27,42,.97),rgba(18,20,32,.98));border:1px solid rgba(156,151,198,.17);border-radius:26px;padding:27px;box-shadow:var(--shadow);position:relative;overflow:hidden}
.workspace:before{content:"";position:absolute;inset:0 0 auto;height:1px;background:linear-gradient(90deg,transparent,rgba(179,164,255,.55),transparent);pointer-events:none}
.workspace-head{display:flex;align-items:center;justify-content:space-between;gap:16px;margin-bottom:19px}
.section-title{margin:0;color:#f2f1fc;font-size:15px;font-weight:900;letter-spacing:-.2px}
.step-label{color:#777b95;font-size:10px;font-weight:800;letter-spacing:1px;text-transform:uppercase}
.dropzone{min-height:280px;border:1.5px dashed #484762;border-radius:21px;background:radial-gradient(ellipse at 50% 5%,rgba(124,106,255,.11),transparent 70%),#141725;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:30px 18px;transition:.2s;outline:none}
.dropzone:not(.visible){display:none}
.dropzone.dragover{border-color:#a294ff;background:#1c1b32;transform:scale(.997)}
.upload-icon{width:62px;height:62px;display:grid;place-items:center;border-radius:19px;color:#b4a9ff;background:rgba(143,123,255,.14);margin-bottom:17px;font-size:27px}
.dropzone h2{font-size:18px;color:#f6f5ff;margin:0 0 7px;letter-spacing:-.4px}
.dropzone p{margin:0 0 17px;color:#a1a3ba;font-size:12px;line-height:1.5}
.primary-btn,.secondary-btn,.download-btn{border:0;border-radius:12px;min-height:46px;padding:0 19px;display:inline-flex;align-items:center;justify-content:center;gap:9px;font-weight:900;font-size:12px;transition:transform .18s,box-shadow .18s,background .18s}
.primary-btn,.download-btn{color:#fff;border:1px solid rgba(204,197,255,.22);background:linear-gradient(135deg,#8877ff,#6553ea 70%,#5848d7);box-shadow:0 10px 28px rgba(102,83,234,.24)}
.primary-btn:hover,.download-btn:hover{transform:translateY(-1px);box-shadow:0 14px 34px rgba(102,83,234,.34)}
.secondary-btn{color:#d1d0e1;background:#202337;border:1px solid #35384f}
.secondary-btn:hover{background:#292d43}
.file-note{margin-top:13px;color:#767b95;font-size:10px;letter-spacing:.15px}
#fileInput{display:none}
.selected-file{display:none;align-items:center;gap:14px;padding:14px;border:1px solid #34384d;border-radius:17px;background:#171b2a}
.selected-file.visible{display:flex}
.thumb-wrap{width:82px;height:76px;flex:0 0 auto;border-radius:12px;overflow:hidden;background:#202337;display:grid;place-items:center}
.thumb-wrap img{width:100%;height:100%;object-fit:contain}
.file-meta{min-width:0;flex:1}
.file-name{overflow:hidden;text-overflow:ellipsis;white-space:nowrap;font-weight:900;font-size:13px;margin-bottom:6px;color:#f0eff9}
.file-details{color:#9699b2;font-size:11px;line-height:1.6}
.remove-file{width:35px;height:35px;display:grid;place-items:center;flex:0 0 auto;border:1px solid #3a3d54;border-radius:10px;background:#22263a;color:#b7b8ca;font-size:18px}
.remove-file:hover{background:#35212e;color:#ff8b9b}
.process-row{display:none;justify-content:center;padding-top:18px}
.process-row.visible{display:flex}
.process-btn{min-width:220px;min-height:50px}
.progress-panel,.audio-progress{display:none;margin-top:20px;padding:17px;border:1px solid #393655;border-radius:15px;background:#17182a;color:#e9e7fa}
.progress-panel.visible{display:block}
.audio-progress:not([hidden]){display:block}
.progress-top{display:flex;justify-content:space-between;gap:12px;color:#d0cdec;font-size:11px;font-weight:850;margin-bottom:10px}
.progress-track{height:7px;background:#303148;border-radius:99px;overflow:hidden}
.progress-fill{height:100%;width:4%;border-radius:inherit;background:linear-gradient(90deg,#a493ff,#7561f1,#6bd4c1);transition:width .3s}
.progress-hint{margin-top:9px;color:#9396b1;font-size:11px}
.error-box{display:none;margin-top:16px;padding:13px 15px;border-radius:12px;border:1px solid #633344;background:#2b1922;color:#ffadb8;font-size:12px;line-height:1.6}
.error-box.visible{display:block}
.result-section{display:none;margin-top:27px;padding-top:25px;border-top:1px solid #303247}
.result-section.visible{display:block}
.result-heading{display:flex;align-items:center;justify-content:space-between;gap:15px;margin-bottom:17px}
.result-heading h2{margin:0;color:#f2f1fb;font-size:19px;letter-spacing:-.4px}
.success-tag{display:inline-flex;align-items:center;gap:6px;color:#7de2b2;background:rgba(30,164,111,.13);border:1px solid rgba(69,203,147,.24);border-radius:999px;padding:7px 10px;font-size:9px;font-weight:900;text-transform:uppercase;letter-spacing:.6px}
.result-grid{display:grid;grid-template-columns:1fr 1fr;gap:15px}
.image-card{min-width:0;border:1px solid #34384d;border-radius:16px;overflow:hidden;background:#161a28}
.image-card-head{padding:12px 14px;display:flex;justify-content:space-between;align-items:center;gap:8px;border-bottom:1px solid #34384d;background:#1b1f30;color:#e4e2f2;font-size:12px;font-weight:900}
.image-card-head span:last-child{color:#8e91aa;font-size:10px;font-weight:700}
.image-stage{height:310px;display:grid;place-items:center;padding:12px;overflow:hidden;background-color:#10131e}
.image-stage img{max-width:100%;max-height:100%;width:auto;height:auto;object-fit:contain;display:block}
.checkerboard{background-color:#e9e9ef;background-image:linear-gradient(45deg,#d4d4dc 25%,transparent 25%),linear-gradient(-45deg,#d4d4dc 25%,transparent 25%),linear-gradient(45deg,transparent 75%,#d4d4dc 75%),linear-gradient(-45deg,transparent 75%,#d4d4dc 75%);background-size:20px 20px;background-position:0 0,0 10px,10px -10px,-10px 0}
.result-actions{display:flex;align-items:center;justify-content:center;gap:11px;flex-wrap:wrap;margin-top:18px}
.download-btn{min-width:205px}
.download-note{margin:11px 0 0;color:#8f93ac;font-size:11px;text-align:center;line-height:1.65}
.features{display:grid;grid-template-columns:repeat(3,1fr);gap:14px;margin-top:20px}
.feature{padding:17px;border:1px solid #303449;border-radius:17px;background:rgba(22,25,39,.84);display:flex;gap:10px;align-items:flex-start}
.feature-icon{width:31px;height:31px;flex:0 0 auto;display:grid;place-items:center;border-radius:10px;color:#b4a7ff;background:rgba(143,123,255,.13)}
.feature strong{display:block;color:#e9e8f5;font-size:11px;margin:1px 0 4px}
.feature span{display:block;color:#8f93ac;font-size:10px;line-height:1.45}
.mode-wrap{margin-top:25px}
.mode-card{display:flex;align-items:center;gap:13px;padding:17px;border:1px solid #34384d;border-radius:16px;margin-top:10px;cursor:pointer;background:#171b2a;color:#e9e8f5}
.mode-card:has(input:checked){border-color:#8373f4;background:#211f37;box-shadow:0 0 0 2px rgba(139,122,255,.12)}
.mode-card input{accent-color:#9d8cff;width:17px;height:17px}
.mode-card span:nth-child(2){flex:1}
.mode-card b,.mode-card small{display:block}
.mode-card b{font-size:13px;color:#f1efff}
.mode-card small{font-size:11px;color:#9c9fb7;margin-top:5px;line-height:1.5}
.mode-tag{font-size:10px;font-weight:900;color:#bcb2ff;background:rgba(143,123,255,.14);border-radius:99px;padding:6px 9px;white-space:nowrap}
.mode-unavailable{opacity:.68}
.mode-note{font-size:11px;line-height:1.6;color:#e4c990;background:#282318;border:1px solid #5a4825;padding:11px 13px;border-radius:11px;margin:13px 0 0}
.audio-thumb{font-size:28px;color:var(--purple)}
#audioPage{width:min(1500px,calc(100% - 48px));padding-top:47px}
#audioPage .hero{margin-bottom:29px}
#audioPage .hero h1{font-size:clamp(40px,5.7vw,61px)}
#audioPage .workspace{padding:26px}
#audioPage .dropzone{min-height:235px}
#audioPage .audio-results{margin-top:28px;padding-top:25px;border-top:1px solid #303247}
.mixer-panel{overflow:hidden;border:1px solid #323044;border-radius:17px;background:#12121b;box-shadow:0 24px 70px rgba(0,0,0,.32)}
.track-list{display:grid;gap:0;background:#12121b}
.track-card{display:grid;grid-template-columns:232px minmax(0,1fr);gap:0;align-items:stretch;min-width:0;min-height:124px;padding:0 20px 0 0;border:0;border-bottom:1px solid #302e3c;border-radius:0;background:#12121b}
.track-side{grid-column:1;grid-row:1;display:grid;grid-template-columns:minmax(0,1fr) 48px;align-items:center;gap:8px;min-width:0;padding:13px 12px 13px 21px;background:#191923}
.track-main{grid-column:2;grid-row:1;min-width:0;display:flex;flex-direction:column;justify-content:center;padding:10px 0}
.track-top{display:flex;flex-direction:column;align-items:flex-start;justify-content:center;gap:11px;min-width:0;margin:0;padding:0;background:transparent}
.track-title{font-size:14px;font-weight:800;letter-spacing:.15px;color:#f3f1fa;line-height:1.2}
.track-download{justify-self:start;font-size:10px;font-weight:900;color:#b4addb;text-decoration:none;white-space:nowrap}
.track-download:hover{color:#fff;text-decoration:underline}
.track-volume{display:flex;flex-direction:column;align-items:center;justify-content:center;gap:3px;padding:0;min-width:0}
.volume-fader{width:28px;height:66px;flex:0 0 66px;position:relative;display:flex;align-items:center;justify-content:center;outline:none;touch-action:none;cursor:ns-resize;pointer-events:auto}
.volume-fader:focus-visible{border-radius:5px;box-shadow:0 0 0 2px #a69dff}
.fader-rail{position:relative;width:5px;height:56px;border-radius:99px;background:#777486}
.fader-fill{position:absolute;left:0;right:0;bottom:0;width:100%;height:66.6667%;border-radius:99px;background:#e3e0f0}
.fader-knob{position:absolute;left:50%;bottom:66.6667%;top:auto;width:21px;height:9px;border:1px solid #d5d1e2;border-radius:2px;background:#fbfaff;box-shadow:0 1px 4px rgba(0,0,0,.35);transform:translate(-50%,50%)}
.volume-readout{width:39px;flex:0 0 auto;color:#c1bfd0;font-size:9px;text-align:center;font-variant-numeric:tabular-nums;pointer-events:none}
.wave-wrap{grid-column:2;grid-row:1;align-self:center;height:88px;min-height:88px;width:100%;position:relative;overflow:hidden;border:0;border-radius:3px;background:#26232f;cursor:crosshair;touch-action:pan-y;user-select:none;margin:8px 0;outline:1px solid rgba(255,255,255,.035);outline-offset:-1px}
.track-card.music-track .wave-wrap{background:#267d4f}
.track-card.vocal-track .wave-wrap{background:#3a306f}
.wave{width:100%;height:88px;display:block;margin:0;background:transparent;border-radius:0;pointer-events:none}
.wave-cursor{position:absolute;top:0;bottom:0;left:0;width:1.5px;background:#fff;box-shadow:0 0 0 1px rgba(0,0,0,.25);opacity:0;pointer-events:none;z-index:4}
.wave-hover-time{position:absolute;top:5px;left:8px;padding:4px 7px;border-radius:6px;background:rgba(14,13,20,.88);border:1px solid rgba(255,255,255,.1);color:#fff;font-size:10px;font-weight:900;opacity:0;pointer-events:none;z-index:5;font-variant-numeric:tabular-nums;white-space:nowrap}
.wave-wrap.is-hovering .wave-cursor,.wave-wrap.is-hovering .wave-hover-time{opacity:1}
.track-meta{display:none}
.master-transport{display:flex;align-items:center;gap:19px;min-height:82px;padding:15px 21px;background:#14131d;border-top:1px solid #2b2937}
.master-play{width:105px;min-width:105px;height:47px;min-height:47px;border:1px solid #484259;border-radius:14px;padding:0 15px;color:#f8f7ff;background:#292638;box-shadow:0 5px 16px rgba(0,0,0,.18);font-size:12px;font-weight:900;display:inline-flex;align-items:center;justify-content:center;gap:9px}
.master-play:hover{background:#38324e;box-shadow:0 7px 20px rgba(0,0,0,.24)}
.master-play:focus-visible{outline:2px solid #a79cff;outline-offset:3px}
.play-symbol{font-size:16px;line-height:1}
.play-label{font-size:12px}
.master-timeline{flex:1;min-width:90px}
.master-times{display:flex;justify-content:space-between;color:#b8b5c7;font-size:10px;font-weight:850;font-variant-numeric:tabular-nums;margin-bottom:6px}
.master-seek{display:block;width:100%;height:18px;margin:0;accent-color:#a597ff;cursor:pointer}
.sync-chip{flex:0 0 auto;padding:8px 11px;border-radius:999px;background:#1d3a30;border:1px solid #285844;color:#7be3ad;font-size:9px;font-weight:900;letter-spacing:.5px}
#audioPage .result-heading h2{font-size:19px}
#audioPage .download-note{font-size:11px;margin-top:13px;color:#9093aa}
footer{width:min(1160px,calc(100% - 44px));margin:0 auto;padding:0 0 30px;text-align:center;color:#747991;font-size:10px;line-height:1.7}
.spinner{width:15px;height:15px;border-radius:50%;display:inline-block;border:2px solid rgba(255,255,255,.45);border-top-color:#fff;animation:spin .8s linear infinite}
@keyframes spin{to{transform:rotate(360deg)}}
@media(max-width:900px){
 #audioPage{width:calc(100% - 28px)}
 #audioPage .workspace{padding:19px}
 .track-card{grid-template-columns:205px minmax(0,1fr);padding-right:12px;min-height:112px}
 .track-side{grid-template-columns:minmax(0,1fr) 48px;padding-left:14px}
 .wave-wrap,.wave{height:88px!important;min-height:88px!important}
}
@media(max-width:650px){
 .topbar{width:calc(100% - 28px);height:70px}
 .brand-name{font-size:16px}
 .privacy-pill{font-size:9px;padding:8px 10px}
 main{width:calc(100% - 26px);padding:40px 0 42px}
 h1{letter-spacing:-2px}
 .hero{margin-bottom:27px}
 .hero p{font-size:13px}
 .workspace{padding:16px;border-radius:20px}
 .tool-choices{grid-template-columns:1fr;gap:14px}
 .tool-choice{min-height:218px;padding:23px;border-radius:20px}
 .features{grid-template-columns:1fr}
 .feature{padding:13px}
 .result-grid{grid-template-columns:1fr}
 .image-stage{height:250px}
 .selected-file{gap:11px}
 .thumb-wrap{width:72px;height:70px}
 #audioPage{width:calc(100% - 18px);padding-top:32px}
 #audioPage .workspace{padding:11px;border-radius:18px}
 #audioPage .hero{margin-bottom:22px}
 #audioPage .hero h1{font-size:clamp(36px,10vw,49px);letter-spacing:-1.8px}
 .track-card{grid-template-columns:144px minmax(0,1fr);padding-right:7px;min-height:94px}
 .track-side{grid-template-columns:minmax(0,1fr) 42px;gap:3px;padding:9px 4px 9px 8px}
 .track-top{gap:8px}
 .track-title{font-size:11px}
 .track-download{font-size:8px}
 .track-volume{gap:1px}
 .volume-fader{width:26px;height:66px;flex-basis:66px}
 .fader-rail{height:56px}
 .volume-readout{width:34px;font-size:8px}
 .wave-wrap,.wave{height:88px!important;min-height:88px!important}
 .track-main{padding:7px 0}
 .wave-hover-time{font-size:8px}
 .master-transport{min-height:68px;padding:10px 9px;gap:9px}
 .master-play{width:76px;min-width:76px;height:42px;min-height:42px;padding:0 8px;gap:6px}
 .master-play .play-label{font-size:10px}
 .master-times{font-size:9px}
 .sync-chip{display:none}
}
@media(max-width:380px){
 .track-card{grid-template-columns:128px minmax(0,1fr)}
 .track-side{grid-template-columns:minmax(0,1fr) 38px;padding-left:6px}
 .track-title{font-size:10px}
 .volume-fader{width:24px;height:66px;flex-basis:66px}
 .fader-rail{height:56px}
 .volume-readout{width:32px}
 .wave-wrap,.wave{height:88px!important;min-height:88px!important}
}
@media(prefers-reduced-motion:reduce){*,*::before,*::after{scroll-behavior:auto!important;transition-duration:.01ms!important;animation-duration:.01ms!important}}
</style>
</head>
<body>
<header class="topbar">
 <div class="brand" aria-label="Studio AI home">
  <div class="brand-mark" aria-hidden="true">
   <svg viewBox="0 0 24 24" fill="none"><path d="M7 4.5h10A2.5 2.5 0 0 1 19.5 7v10a2.5 2.5 0 0 1-2.5 2.5H7A2.5 2.5 0 0 1 4.5 17V7A2.5 2.5 0 0 1 7 4.5Z" stroke="currentColor" stroke-width="1.8"/><path d="m8 15 3-3 2.2 2.2L16 10l2 2" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/></svg>
  </div>
  <div class="brand-name">STUDIO <span>AI</span></div>
 </div>
 <div class="privacy-pill"><span class="privacy-dot"></span> AI CREATOR TOOLS</div>
</header>

<main id="homePage" class="tool-page">
 <section class="hero">
  <div class="eyebrow">YOUR CREATIVE AI WORKSPACE</div>
  <h1>Make more.<br><span>With Studio AI.</span></h1>
  <p>Choose a tool to get started. Remove image backgrounds or separate a song into clean audio tracks.</p>
 </section>
 <section class="tool-choices">
  <button class="tool-choice" data-go="bgPage" type="button"><span class="choice-icon">✂</span><span class="choice-title">Background Remover</span><span class="choice-desc">Remove image backgrounds and export transparent PNGs.</span><span class="choice-cta">Open tool <b>→</b></span></button>
  <button class="tool-choice audio-choice" data-go="audioPage" type="button"><span class="choice-icon">♫</span><span class="choice-title">MP3 Isolator</span><span class="choice-desc">Separate vocals and instrumental audio with AI.</span><span class="choice-cta">Open tool <b>→</b></span></button>
 </section>
</main>

<main id="bgPage" class="tool-page" hidden>
 <button class="back-home" data-go="homePage" type="button">← Back to tools</button>
 <section class="hero">
  <div class="eyebrow">✦ AI IMAGE BACKGROUND REMOVER</div>
  <h1>Keep the subject.<br><span>Lose the background.</span></h1>
  <p>Upload an image and let AI identify the main subject. Get a clean cutout with a transparent background, ready to download as a PNG.</p>
 </section>
 <section class="workspace" aria-label="Background remover workspace">
  <div class="workspace-head"><h2 class="section-title">Upload your image</h2><span class="step-label">STEP 01 / 02</span></div>
  <div class="dropzone visible" id="dropzone" role="button" tabindex="0" aria-label="Choose or drop an image">
   <div class="upload-icon">↥</div><h2>Drop your image here</h2><p>or choose a file from your device</p>
   <button class="primary-btn" id="chooseBtn" type="button">＋ Choose an image</button>
   <div class="file-note">JPG, PNG or WEBP · Up to 40 MB</div>
  </div>
  <input id="fileInput" type="file" accept="image/jpeg,image/png,image/webp" hidden>
  <div class="selected-file" id="selectedFile">
   <div class="thumb-wrap"><img id="sourceThumb" alt="Selected image preview"></div>
   <div class="file-meta"><div class="file-name" id="fileName"></div><div class="file-details" id="fileDetails"></div></div>
   <button class="remove-file" id="removeBtn" type="button" aria-label="Remove selected image">×</button>
  </div>
  <div class="process-row" id="processRow"><button class="primary-btn process-btn" id="processBtn" type="button">✦ Remove background</button></div>
  <div class="progress-panel" id="progressPanel" role="status" aria-live="polite">
   <div class="progress-top"><span id="progressLabel">Preparing AI engine…</span><span id="progressPercent">4%</span></div>
   <div class="progress-track"><div class="progress-fill" id="progressFill"></div></div>
   <div class="progress-hint" id="progressHint">The first run downloads the AI model. It will be cached for next time.</div>
  </div>
  <div class="error-box" id="errorBox" role="alert"></div>
  <section class="result-section" id="resultSection" aria-live="polite">
   <div class="result-heading"><h2>Your background-free image</h2><span class="success-tag">✓ Ready to download</span></div>
   <div class="result-grid">
    <div class="image-card"><div class="image-card-head"><span>Original image</span><span>BEFORE</span></div><div class="image-stage"><img id="beforeImage" alt="Original image"></div></div>
    <div class="image-card"><div class="image-card-head"><span>Transparent cutout</span><span>AFTER · PNG</span></div><div class="image-stage checkerboard"><img id="afterImage" alt="Background removed image with transparency"></div></div>
   </div>
   <div class="result-actions"><button class="download-btn" id="downloadBtn" type="button">↓ Download transparent PNG</button><button class="secondary-btn" id="anotherBtn" type="button">Process another image</button></div>
   <p class="download-note" id="outputDetails"></p>
  </section>
 </section>
 <section class="features" aria-label="Features">
  <div class="feature"><div class="feature-icon">✓</div><div><strong>Private processing</strong><span>Your image is processed inside your browser, not uploaded to an image server.</span></div></div>
  <div class="feature"><div class="feature-icon">▧</div><div><strong>Original dimensions</strong><span>The result keeps the source image's width and height. PNG export is lossless.</span></div></div>
  <div class="feature"><div class="feature-icon">✦</div><div><strong>AI-powered cutout</strong><span>AI detects a likely foreground subject and creates a transparency mask.</span></div></div>
 </section>
</main>

<main id="audioPage" class="tool-page" hidden>
 <button class="back-home" data-go="homePage" type="button">← Back to tools</button>
 <section class="hero">
  <div class="eyebrow">♫ AI AUDIO SOURCE SEPARATION</div>
  <h1>Split your sound.<br><span>Keep every layer.</span></h1>
  <p>Upload an audio file, choose a separation mode, then preview and download the AI-generated stems.</p>
 </section>
 <section class="workspace">
  <div class="workspace-head"><h2 class="section-title">Upload your audio</h2><span class="step-label">STEP 01 / 03</span></div>
  <div class="dropzone visible" id="audioDrop" role="button" tabindex="0">
   <div class="upload-icon">♫</div><h2>Drop your audio here</h2><p>or choose an audio file from your device</p>
   <button class="primary-btn" id="audioChoose" type="button">Choose audio</button>
   <div class="file-note">MP3, WAV, FLAC, M4A, OGG · Recommended under 15 minutes</div>
  </div>
  <input id="audioInput" type="file" accept="audio/*,.mp3,.wav,.flac,.m4a,.ogg" hidden>
  <div class="selected-file" id="audioSelected">
   <div class="thumb-wrap audio-thumb">♫</div>
   <div class="file-meta"><div class="file-name" id="audioName"></div><div class="file-details" id="audioDetails"></div></div>
   <button class="remove-file" id="audioRemove" type="button" aria-label="Remove audio">×</button>
  </div>
  <div id="audioModeWrap" class="mode-wrap" hidden>
   <div class="workspace-head"><h2 class="section-title">Choose separation mode</h2><span class="step-label">STEP 02 / 03</span></div>
   <label class="mode-card"><input type="radio" name="audioMode" value="two" checked><span><b>Vocals and Music</b><small>Separate the singing/voice from the instrumental backing.</small></span><span class="mode-tag">2 TRACKS</span></label>
   <label class="mode-card mode-unavailable"><input type="radio" name="audioMode" value="four"><span><b>Vocal and All Instrument</b><small>Vocals, bass, drums and other instruments as separate tracks.</small></span><span class="mode-tag">4 TRACKS</span></label>
   <p class="mode-note">Four-stem separation requires a different, larger AI model/runtime and is not enabled in this single-file build. The two-stem mode uses a real AI separation model.</p>
   <div class="process-row visible"><button class="primary-btn process-btn" id="audioIsolate" type="button">✦ Isolate audio</button></div>
  </div>
  <div class="audio-progress" id="audioProgress" hidden>
   <div class="progress-top"><span id="audioProgressLabel">Preparing AI model…</span><span id="audioProgressPct">0%</span></div>
   <div class="progress-track"><div class="progress-fill" id="audioProgressFill"></div></div>
   <p class="progress-hint" id="audioProgressHint">First use downloads the model; later runs may reuse the browser cache.</p>
  </div>
  <div class="error-box" id="audioError"></div>
  <section id="audioResults" class="audio-results" hidden>
   <div class="result-heading"><h2>Your separated tracks</h2><span class="success-tag">✓ AI separation complete</span></div>
   <div class="mixer-panel" aria-label="Synchronized audio mixer">
    <div id="trackList" class="track-list"></div>
    <div class="master-transport" aria-label="Synchronized audio controls">
     <button type="button" class="master-play" id="masterPlay" aria-label="Play both tracks"><span class="play-symbol">▶</span><span class="play-label">Play</span></button>
     <div class="master-timeline">
      <div class="master-times"><span id="masterCurrent">00:00</span><span id="masterDuration">00:00</span></div>
      <input id="masterSeek" class="master-seek" type="range" min="0" max="1000" value="0" aria-label="Seek both audio tracks">
     </div>
     <span class="sync-chip">● SYNCED</span>
    </div>
   </div>
   <p class="download-note">Hover over either waveform to preview the shared playhead. Click or drag to play both tracks from that position. Adjust each track's volume independently. Press Space to play or pause.</p>
  </section>
 </section>
</main>
<footer>Studio AI runs in a modern browser. Image and audio results depend on the source file and available device performance.</footer>

<script type="module">
const $=id=>document.getElementById(id);
const setVisible=(el,show)=>el.classList.toggle('visible',Boolean(show));
const formatBytes=n=>n<1024?`${n} B`:n<1048576?`${(n/1024).toFixed(1)} KB`:`${(n/1048576).toFixed(2)} MB`;
const safeBaseName=name=>(name.replace(/\.[^/.]+$/,'').trim()||'image').replace(/[\\/:*?"<>|]+/g,'-').slice(0,90);

function showPage(id){
 document.querySelectorAll('.tool-page').forEach(p=>p.hidden=true);
 $(id).hidden=false;
 window.scrollTo({top:0,behavior:'smooth'});
 history.replaceState(null,'','#'+(id==='homePage'?'home':id==='bgPage'?'background-remover':'mp3-isolator'));
}
document.querySelectorAll('[data-go]').forEach(b=>b.addEventListener('click',()=>showPage(b.dataset.go)));

// ---------------- IMAGE BACKGROUND REMOVER ----------------
const fileInput=$('fileInput'),dropzone=$('dropzone'),chooseBtn=$('chooseBtn'),selectedFile=$('selectedFile'),sourceThumb=$('sourceThumb'),fileName=$('fileName'),fileDetails=$('fileDetails'),processBtn=$('processBtn'),progressPanel=$('progressPanel'),errorBox=$('errorBox'),resultSection=$('resultSection'),beforeImage=$('beforeImage'),afterImage=$('afterImage'),downloadBtn=$('downloadBtn'),anotherBtn=$('anotherBtn'),outputDetails=$('outputDetails');
let selectedBlob=null,sourceUrl=null,resultUrl=null,resultBlob=null,isProcessing=false,currentWidth=0,currentHeight=0;

function clearObjectUrls(){if(sourceUrl)URL.revokeObjectURL(sourceUrl);if(resultUrl)URL.revokeObjectURL(resultUrl);sourceUrl=resultUrl=null;}
function resetResult(){resultBlob=null;if(resultUrl)URL.revokeObjectURL(resultUrl);resultUrl=null;afterImage.removeAttribute('src');beforeImage.removeAttribute('src');outputDetails.textContent='';setVisible(resultSection,false);}
function showImageError(message){errorBox.textContent=message;setVisible(errorBox,true)}
function clearImageError(){errorBox.textContent='';setVisible(errorBox,false)}
function setImageProgress(percent,label,hint){const n=Math.max(3,Math.min(100,Math.round(percent)));$('progressFill').style.width=n+'%';$('progressPercent').textContent=n+'%';$('progressLabel').textContent=label;if(hint)$('progressHint').textContent=hint;}
function setImageBusy(busy){isProcessing=busy;processBtn.disabled=busy;chooseBtn.disabled=busy;$('removeBtn').disabled=busy;anotherBtn.disabled=busy;processBtn.innerHTML=busy?'<span class="spinner" aria-hidden="true"></span> Processing image…':'✦ Remove background';}

function loadSelectedImage(file){
 clearImageError();
 if(isProcessing||!file)return;
 if(!['image/jpeg','image/png','image/webp'].includes(file.type)){showImageError('Please upload a JPG, PNG or WEBP image.');return;}
 if(file.size>40*1024*1024){showImageError('This image is larger than 40 MB. Please choose a smaller image.');return;}
 resetResult();
 if(sourceUrl)URL.revokeObjectURL(sourceUrl);
 selectedBlob=file;
 sourceUrl=URL.createObjectURL(file);
 sourceThumb.src=sourceUrl;
 sourceThumb.onload=()=>{
  currentWidth=sourceThumb.naturalWidth;
  currentHeight=sourceThumb.naturalHeight;
  fileDetails.textContent=`${currentWidth.toLocaleString()} × ${currentHeight.toLocaleString()} px · ${formatBytes(file.size)}`;
 };
 sourceThumb.onerror=()=>showImageError('The selected image could not be opened.');
 fileName.textContent=file.name;
 fileDetails.textContent=`Loading image details… · ${formatBytes(file.size)}`;
 setVisible(dropzone,false);
 setVisible(selectedFile,true);
 setVisible($('processRow'),true);
 setVisible(progressPanel,false);
 processBtn.disabled=false;
 fileInput.value='';
}

function restoreImageUpload(){
 if(isProcessing)return;
 selectedBlob=null;
 resetResult();
 if(sourceUrl)URL.revokeObjectURL(sourceUrl);
 sourceUrl=null;
 sourceThumb.removeAttribute('src');
 setVisible(selectedFile,false);
 setVisible($('processRow'),false);
 setVisible(progressPanel,false);
 setVisible(dropzone,true);
 clearImageError();
 fileInput.value='';
}

chooseBtn.addEventListener('click',e=>{e.stopPropagation();if(!isProcessing)fileInput.click()});
dropzone.addEventListener('click',()=>{if(!isProcessing)fileInput.click()});
dropzone.addEventListener('keydown',e=>{if((e.key==='Enter'||e.key===' ')&&!isProcessing){e.preventDefault();fileInput.click()}});
fileInput.addEventListener('change',e=>loadSelectedImage(e.target.files?.[0]));
$('removeBtn').addEventListener('click',restoreImageUpload);
anotherBtn.addEventListener('click',restoreImageUpload);
['dragenter','dragover'].forEach(t=>dropzone.addEventListener(t,e=>{e.preventDefault();e.stopPropagation();if(!isProcessing)dropzone.classList.add('dragover')}));
['dragleave','drop'].forEach(t=>dropzone.addEventListener(t,e=>{e.preventDefault();e.stopPropagation();dropzone.classList.remove('dragover')}));
dropzone.addEventListener('drop',e=>{if(!isProcessing&&e.dataTransfer?.files?.[0])loadSelectedImage(e.dataTransfer.files[0])});

processBtn.addEventListener('click',async()=>{
 if(!selectedBlob||isProcessing)return;
 clearImageError();
 resetResult();
 setVisible(progressPanel,true);
 setImageBusy(true);
 setImageProgress(4,'Starting the AI engine…','Your image stays in this browser. The AI model may need to download the first time.');
 try{
  const module=await import('https://cdn.jsdelivr.net/npm/@imgly/background-removal@1.7.0/+esm');
  const removeBackground=module.removeBackground||module.default;
  if(typeof removeBackground!=='function')throw new Error('The background-removal engine could not be initialized.');
  const output=await removeBackground(selectedBlob,{
   model:'isnet',
   device:'cpu',
   output:{format:'image/png',quality:1},
   progress:(key,current,total)=>{
    if(typeof total==='number'&&total>0&&typeof current==='number'){
     const f=Math.max(0,Math.min(1,current/total));
     setImageProgress(6+f*62,'Loading AI model…','The model is being prepared in your browser and is normally cached after its first run.');
    }
    if(typeof key==='string'&&key.startsWith('compute:')){
     const stages={'compute:decode':[72,'Reading your image…'],'compute:inference':[80,'AI is detecting the main subject…'],'compute:mask':[91,'Refining the subject cutout…'],'compute:encode':[97,'Creating your transparent PNG…']};
     if(stages[key])setImageProgress(stages[key][0],stages[key][1],'Keep this tab open while the image is being processed.');
    }
   }
  });
  if(!(output instanceof Blob)||!output.size)throw new Error('The AI did not return a valid image.');
  resultBlob=output;
  resultUrl=URL.createObjectURL(output);
  beforeImage.src=sourceUrl;
  afterImage.src=resultUrl;
  afterImage.onload=()=>{
   const w=afterImage.naturalWidth,h=afterImage.naturalHeight;
   outputDetails.textContent=`${w.toLocaleString()} × ${h.toLocaleString()} px · ${formatBytes(output.size)} · ${w===currentWidth&&h===currentHeight?'Original dimensions preserved':'Output dimensions reported by AI engine'}`;
   setVisible(resultSection,true);
   resultSection.scrollIntoView({behavior:'smooth',block:'nearest'});
  };
  setImageProgress(100,'Background removed successfully!','Your transparent PNG is ready to download.');
  setVisible(resultSection,true);
 }catch(error){
  console.error('Studio AI image error:',error);
  showImageError(`Could not process this image. ${error?.message||String(error)} Check your internet connection and try again in Chrome or Edge.`);
  setVisible(progressPanel,false);
 }finally{
  setImageBusy(false);
 }
});

downloadBtn.addEventListener('click',()=>{
 if(!resultBlob||!resultUrl||!selectedBlob)return;
 const a=document.createElement('a');
 a.href=resultUrl;
 a.download=`${safeBaseName(selectedBlob.name)}-no-background.png`;
 document.body.appendChild(a);
 a.click();
 a.remove();
});

// ---------------- AUDIO SEPARATOR + SYNCHRONIZED MIXER ----------------
const audioInput=$('audioInput'),audioDrop=$('audioDrop'),audioChoose=$('audioChoose');
let audioFile=null,audioUrl=null,stemUrls=[],outputUrls=[],audioContext=null,decodedTracks=[],sourceNodes=[],gainNodes=[],isPlaying=false,playStartAt=0,playStartOffset=0,pausedAt=0,fullDuration=0,rafId=0,hoverFraction=null,animationLastUpdate=0;
const fmt=n=>n<1048576?(n/1024).toFixed(1)+' KB':(n/1048576).toFixed(2)+' MB';
const timeFmt=v=>{const s=Math.max(0,Math.floor(v||0));return String(Math.floor(s/60)).padStart(2,'0')+':'+String(s%60).padStart(2,'0')};

function audioErr(message){$('audioError').textContent=message;$('audioError').classList.add('visible')}
function clearAudioErr(){$('audioError').textContent='';$('audioError').classList.remove('visible')}
function setAudioProgress(percent,title,hint){const n=Math.max(0,Math.min(100,Math.round(percent)));$('audioProgressFill').style.width=n+'%';$('audioProgressPct').textContent=n+'%';$('audioProgressLabel').textContent=title;if(hint)$('audioProgressHint').textContent=hint;}
function currentPosition(){if(!isPlaying||!audioContext)return pausedAt;const now=audioContext.currentTime;if(now<playStartAt)return playStartOffset;return Math.min(fullDuration,playStartOffset+now-playStartAt)}

function updateCursors(fraction,show=true){
 const pct=Math.max(0,Math.min(1,fraction))*100;
 const time=timeFmt(pct/100*fullDuration);
 document.querySelectorAll('.wave-wrap').forEach(w=>{
  const c=w.querySelector('.wave-cursor'),tip=w.querySelector('.wave-hover-time');
  if(c)c.style.left=pct+'%';
  if(tip){tip.textContent=time;tip.style.left=Math.max(1,Math.min(90,pct))+'%';}
  w.classList.toggle('is-hovering',Boolean(show));
 });
}

function updateTransport(){
 const pos=currentPosition();
 $('masterCurrent').textContent=timeFmt(pos);
 $('masterDuration').textContent=timeFmt(fullDuration);
 $('masterSeek').value=String(fullDuration?Math.round(pos/fullDuration*1000):0);
 if(fullDuration&&hoverFraction===null){
  updateCursors(pos/fullDuration,isPlaying);
  document.querySelectorAll('.wave-hover-time').forEach(t=>t.textContent=timeFmt(pos));
 }
}

function stopSources(){
 for(const source of sourceNodes){try{source.stop()}catch(_){}try{source.disconnect()}catch(_){}}
 sourceNodes=[];
}
function stopPlayback(preserve=true){
 if(preserve&&isPlaying)pausedAt=currentPosition();
 isPlaying=false;
 cancelAnimationFrame(rafId);
 stopSources();
 $('masterPlay').innerHTML='<span class="play-symbol">▶</span><span class="play-label">Play</span>';
 $('masterPlay').setAttribute('aria-label','Play both tracks');
 updateTransport();
}
async function startPlayback(offset=pausedAt){
 if(!decodedTracks.length)return;
 if(!audioContext)audioContext=new(window.AudioContext||window.webkitAudioContext)();
 await audioContext.resume();
 let startOffset=Math.max(0,Math.min(fullDuration,offset));
 if(startOffset>=fullDuration-.025)startOffset=0;
 stopSources();
 gainNodes.forEach(n=>{try{n.disconnect()}catch(_){}});
 gainNodes=decodedTracks.map(t=>{
  const g=audioContext.createGain();
  g.gain.value=t.volume;
  g.connect(audioContext.destination);
  return g;
 });
 const startAt=audioContext.currentTime+.045;
 sourceNodes=decodedTracks.map((track,index)=>{
  const source=audioContext.createBufferSource();
  source.buffer=track.buffer;
  source.connect(gainNodes[index]);
  if(startOffset<track.buffer.duration)source.start(startAt,startOffset);
  return source;
 });
 playStartAt=startAt;
 playStartOffset=startOffset;
 pausedAt=startOffset;
 isPlaying=true;
 $('masterPlay').innerHTML='<span class="play-symbol">Ⅱ</span><span class="play-label">Pause</span>';
 $('masterPlay').setAttribute('aria-label','Pause both tracks');
 cancelAnimationFrame(rafId);
 animatePlayback();
}
function animatePlayback(timestamp=0){
 if(!isPlaying)return;
 if(timestamp-animationLastUpdate>25){
  pausedAt=currentPosition();
  updateTransport();
  animationLastUpdate=timestamp;
 }
 if(currentPosition()>=fullDuration-.01){
  stopPlayback(false);
  pausedAt=0;
  updateTransport();
  return;
 }
 rafId=requestAnimationFrame(animatePlayback);
}
async function togglePlayback(){
 if(!decodedTracks.length)return;
 if(isPlaying)stopPlayback(true);
 else await startPlayback(pausedAt);
}
async function seekAndPlay(seconds){
 const target=Math.max(0,Math.min(fullDuration,seconds));
 if(isPlaying)stopPlayback(false);
 pausedAt=target;
 hoverFraction=null;
 updateCursors(fullDuration?target/fullDuration:0,true);
 updateTransport();
 await startPlayback(target);
}

$('masterPlay').addEventListener('click',()=>togglePlayback().catch(e=>{console.error(e);audioErr('Playback could not start. Try refreshing the page and using the latest Chrome or Edge.')}));
let masterSeekWasPlaying=false;
function beginMasterSeek(){masterSeekWasPlaying=isPlaying;if(isPlaying)stopPlayback(true)}
$('masterSeek').addEventListener('pointerdown',beginMasterSeek);
$('masterSeek').addEventListener('keydown',beginMasterSeek);
$('masterSeek').addEventListener('input',()=>{
 const target=Number($('masterSeek').value)/1000*fullDuration;
 pausedAt=target;
 updateCursors(fullDuration?target/fullDuration:0,true);
 $('masterCurrent').textContent=timeFmt(target);
});
$('masterSeek').addEventListener('change',()=>{
 const target=Number($('masterSeek').value)/1000*fullDuration;
 pausedAt=target;
 updateTransport();
 if(masterSeekWasPlaying)startPlayback(target).catch(console.error);
 masterSeekWasPlaying=false;
});

// Vertical independent volume faders.
function setFader(index,fraction){
 const level=Math.max(0,Math.min(1.5,fraction)),track=decodedTracks[index];
 if(!track)return;
 track.volume=level;
 const f=document.querySelector(`[data-fader="${index}"]`);
 if(f){
  const pct=level/1.5*100;
  f.querySelector('.fader-fill').style.height=pct+'%';
  f.querySelector('.fader-knob').style.bottom=pct+'%';
  f.setAttribute('aria-valuenow',String(Math.round(level*100)));
  f.setAttribute('aria-valuetext',Math.round(level*100)+' percent');
  f.parentElement.querySelector('.volume-readout').textContent=Math.round(level*100)+'%';
 }
 if(gainNodes[index]&&audioContext)gainNodes[index].gain.setTargetAtTime(level,audioContext.currentTime,.012);
}
function attachFader(fader,index){
 const fraction=e=>{
  const r=fader.getBoundingClientRect();
  return Math.max(0,Math.min(1,1-(e.clientY-r.top)/r.height));
 };
 const apply=e=>setFader(index,fraction(e)*1.5);
 fader.addEventListener('pointerdown',e=>{e.preventDefault();fader.setPointerCapture?.(e.pointerId);apply(e)});
 fader.addEventListener('pointermove',e=>{if(e.buttons||e.pressure>0)apply(e)});
 fader.addEventListener('keydown',e=>{
  let next=decodedTracks[index]?.volume??1;
  if(e.key==='ArrowUp'||e.key==='ArrowRight')next+=.05;
  else if(e.key==='ArrowDown'||e.key==='ArrowLeft')next-=.05;
  else if(e.key==='Home')next=0;
  else if(e.key==='End')next=1.5;
  else return;
  e.preventDefault();
  setFader(index,next);
 });
}

// Fixed-size, high-resolution waveform drawing.
function drawWave(canvas,buffer){
 const dpr=Math.max(1,window.devicePixelRatio||1);
 const rect=canvas.getBoundingClientRect();
 const width=Math.max(300,Math.floor(rect.width));
 const height=Math.max(64,Math.floor(rect.height));
 canvas.width=Math.floor(width*dpr);
 canvas.height=Math.floor(height*dpr);
 const ctx=canvas.getContext('2d');
 ctx.setTransform(dpr,0,0,dpr,0,0);
 ctx.clearRect(0,0,width,height);
 const channels=Array.from({length:buffer.numberOfChannels},(_,i)=>buffer.getChannelData(i));
 const bars=Math.max(90,Math.floor(width/2.35));
 const samples=Math.max(1,Math.floor(buffer.length/bars));
 const peaks=new Float32Array(bars);
 let peakMax=0;
 for(let x=0;x<bars;x++){
  const start=x*samples,end=Math.min(buffer.length,start+samples);
  let peak=0;
  for(let i=start;i<end;i+=2){
   for(const ch of channels)peak=Math.max(peak,Math.abs(ch[i]||0));
  }
  peaks[x]=peak;
  peakMax=Math.max(peakMax,peak);
 }
 const scale=peakMax>0?.9/peakMax:1,center=height/2,step=width/bars;
 const gradient=ctx.createLinearGradient(0,0,0,height);
 if(canvas.dataset.trackType==='music'){
  gradient.addColorStop(0,'#69ffab');
  gradient.addColorStop(1,'#29d878');
 }else{
  gradient.addColorStop(0,'#b5a8ff');
  gradient.addColorStop(1,'#8872f1');
 }
 ctx.fillStyle=gradient;
 for(let x=0;x<bars;x++){
  const h=Math.max(2.5,peaks[x]*scale*(height*.84));
  ctx.fillRect(x*step,center-h/2,Math.max(1.2,step*.62),h);
 }
}

function makeTrackCard(track,index,baseName){
 const card=document.createElement('article');
 card.className=`track-card ${track.kind}-track`;
 const side=document.createElement('div');
 side.className='track-side';
 const top=document.createElement('div');
 top.className='track-top';
 const title=document.createElement('span');
 title.className='track-title';
 title.textContent=track.name;
 const link=document.createElement('a');
 link.className='track-download';
 link.href=track.downloadUrl;
 link.download=`${baseName}-${track.name.toLowerCase().replace(/[^a-z0-9]+/g,'-')}.wav`;
 link.textContent='↓ Save WAV';
 top.append(title,link);

 const volume=document.createElement('div');
 volume.className='track-volume';
 const fader=document.createElement('div');
 fader.className='volume-fader';
 fader.dataset.fader=String(index);
 fader.setAttribute('role','slider');
 fader.setAttribute('tabindex','0');
 fader.setAttribute('aria-label',`${track.name} volume`);
 fader.setAttribute('aria-valuemin','0');
 fader.setAttribute('aria-valuemax','150');
 fader.setAttribute('aria-valuenow','100');
 fader.innerHTML='<div class="fader-rail"><div class="fader-fill" style="height:66.6667%"></div><div class="fader-knob" style="bottom:66.6667%"></div></div>';
 const readout=document.createElement('span');
 readout.className='volume-readout';
 readout.textContent='100%';
 volume.append(fader,readout);
 side.append(top,volume);

 const main=document.createElement('div');
 main.className='track-main';
 const wrap=document.createElement('div');
 wrap.className='wave-wrap';
 wrap.setAttribute('role','slider');
 wrap.setAttribute('tabindex','0');
 wrap.setAttribute('aria-label',`${track.name} waveform. Hover to preview the shared time; click and drag to play both tracks from that position.`);
 wrap.setAttribute('aria-valuemin','0');
 wrap.setAttribute('aria-valuemax',String(Math.round(fullDuration)));
 wrap.setAttribute('aria-valuenow','0');

 const canvas=document.createElement('canvas');
 canvas.className='wave';
 canvas.dataset.trackType=track.kind;
 const cursor=document.createElement('div');
 cursor.className='wave-cursor';
 const tip=document.createElement('div');
 tip.className='wave-hover-time';
 wrap.append(canvas,cursor,tip);

 const fraction=e=>{
  const r=wrap.getBoundingClientRect();
  return Math.max(0,Math.min(1,(e.clientX-r.left)/r.width));
 };
 const preview=e=>{
  const f=fraction(e);
  hoverFraction=f;
  updateCursors(f,true);
  document.querySelectorAll('.wave-wrap').forEach(w=>w.setAttribute('aria-valuenow',String(Math.round(f*fullDuration))));
 };
 wrap.addEventListener('pointermove',e=>{
  preview(e);
  if(e.buttons&&wrap.dataset.scrubbing==='1'){
   pausedAt=fraction(e)*fullDuration;
   updateTransport();
  }
 });
 wrap.addEventListener('pointerdown',e=>{
  if(e.button!==0)return;
  e.preventDefault();
  wrap.setPointerCapture?.(e.pointerId);
  wrap.dataset.scrubbing='1';
  const f=fraction(e);
  hoverFraction=f;
  pausedAt=f*fullDuration;
  if(isPlaying)stopPlayback(false);
  updateCursors(f,true);
  updateTransport();
 });
 wrap.addEventListener('pointerup',e=>{
  if(wrap.dataset.scrubbing!=='1')return;
  delete wrap.dataset.scrubbing;
  seekAndPlay(fraction(e)*fullDuration).catch(err=>{
   console.error(err);
   audioErr('Could not seek the synchronized tracks. Please try again.');
  });
 });
 wrap.addEventListener('pointercancel',()=>{delete wrap.dataset.scrubbing});
 wrap.addEventListener('pointerleave',()=>{
  if(hoverFraction!==null&&!document.querySelector('.wave-wrap[data-scrubbing="1"]')){
   hoverFraction=null;
   updateCursors(fullDuration?currentPosition()/fullDuration:0,isPlaying);
  }
 });
 wrap.addEventListener('keydown',e=>{
  if(e.key==='ArrowLeft'||e.key==='ArrowRight'){
   e.preventDefault();
   seekAndPlay(pausedAt+(e.key==='ArrowRight'?(e.shiftKey?10:2):-(e.shiftKey?10:2))).catch(console.error);
  }else if(e.key==='Home'){
   e.preventDefault();seekAndPlay(0).catch(console.error);
  }else if(e.key==='End'){
   e.preventDefault();seekAndPlay(fullDuration).catch(console.error);
  }
 });

 const meta=document.createElement('div');
 meta.className='track-meta';
 meta.textContent=`${track.buffer.sampleRate.toLocaleString()} Hz · ${track.buffer.numberOfChannels} channel(s) · ${fmt(track.blob.size)} WAV`;
 main.append(wrap,meta);
 card.append(side,main);
 attachFader(fader,index);
 drawWave(canvas,track.buffer);
 return card;
}

function clearPlaybackResources(){
 stopPlayback(false);
 decodedTracks=[];
 gainNodes=[];
 pausedAt=0;
 fullDuration=0;
 if(audioContext){audioContext.close().catch(()=>{});audioContext=null;}
 $('trackList').innerHTML='';
 $('masterCurrent').textContent='00:00';
 $('masterDuration').textContent='00:00';
 $('masterSeek').value='0';
}
function resetAudio(){
 clearPlaybackResources();
 stemUrls.forEach(u=>URL.revokeObjectURL(u));
 outputUrls.forEach(u=>URL.revokeObjectURL(u));
 stemUrls=[];outputUrls=[];
 if(audioUrl)URL.revokeObjectURL(audioUrl);
 audioUrl=null;audioFile=null;
 $('audioSelected').classList.remove('visible');
 audioDrop.classList.add('visible');
 $('audioModeWrap').hidden=true;
 $('audioResults').hidden=true;
 $('audioProgress').hidden=true;
 clearAudioErr();
 audioInput.value='';
}
function pickAudio(file){
 if(!file)return;
 clearAudioErr();
 if(!file.type.startsWith('audio/')&&!/\.(mp3|wav|flac|m4a|ogg)$/i.test(file.name)){
  audioErr('Please choose an MP3, WAV, FLAC, M4A or OGG audio file.');
  return;
 }
 if(file.size>250*1024*1024){
  audioErr('This file is over 250 MB. Please choose a smaller audio file.');
  return;
 }
 resetAudio();
 audioFile=file;
 audioUrl=URL.createObjectURL(file);
 $('audioName').textContent=file.name;
 $('audioDetails').textContent=fmt(file.size)+' · '+(file.type||'Audio file');
 $('audioSelected').classList.add('visible');
 audioDrop.classList.remove('visible');
 $('audioModeWrap').hidden=false;
}

audioChoose.addEventListener('click',e=>{e.stopPropagation();audioInput.click()});
audioDrop.addEventListener('click',()=>audioInput.click());
audioDrop.addEventListener('keydown',e=>{if(e.key==='Enter'||e.key===' '){e.preventDefault();audioInput.click()}});
audioInput.addEventListener('change',e=>pickAudio(e.target.files?.[0]));
$('audioRemove').addEventListener('click',resetAudio);
['dragenter','dragover'].forEach(t=>audioDrop.addEventListener(t,e=>{e.preventDefault();audioDrop.classList.add('dragover')}));
['dragleave','drop'].forEach(t=>audioDrop.addEventListener(t,e=>{e.preventDefault();audioDrop.classList.remove('dragover')}));
audioDrop.addEventListener('drop',e=>pickAudio(e.dataTransfer.files?.[0]));

$('audioIsolate').addEventListener('click',async()=>{
 if(!audioFile)return;
 clearAudioErr();
 if(document.querySelector('input[name="audioMode"]:checked')?.value==='four'){
  audioErr('Four-stem mode is not enabled in this build. The current browser AI engine provides two-stem vocals/instrumental separation.');
  return;
 }
 const button=$('audioIsolate');
 button.disabled=true;
 $('audioProgress').hidden=false;
 $('audioResults').hidden=true;
 clearPlaybackResources();
 stemUrls.forEach(u=>URL.revokeObjectURL(u));
 outputUrls.forEach(u=>URL.revokeObjectURL(u));
 stemUrls=[];outputUrls=[];
 const started=performance.now();

 try{
  setAudioProgress(5,'Loading audio AI engine…','The first run downloads and caches the separation model. Keep this tab open.');
  const lib=await import('https://esm.sh/web-audio-separation@0.1.0?bundle');
  if(!lib.createSeparator)throw new Error('Audio AI library did not initialize.');
  setAudioProgress(18,'Preparing KARA-2 separation model…','Loading the existing KARA-2 AI model.');
  const separator=lib.createSeparator('UVR_MDXNET_KARA_2',{mdx:{executionProviders:['webgpu','wasm']}});
  await separator.loadModel();
  setAudioProgress(55,'AI is separating vocals and music…','Processing time depends on song length and your device.');
  const urls=await separator.separate(audioUrl);
  if(!urls||urls.length<2)throw new Error('The AI did not return both separated tracks.');
  stemUrls.push(...urls);
  setAudioProgress(83,'Preparing synchronized waveforms…','Decoding the two stems and building their shared playback controls.');

  // KARA-2 primary stem = Instrumental.
  // This library returns SECONDARY first, then PRIMARY.
  // urls[0] = Vocals; urls[1] = Instrumental/Music.
  // Display the reference layout order: Music first, Vocal second.
  const definitions=[
   {name:'Music',kind:'music',url:urls[1]},
   {name:'Vocal',kind:'vocal',url:urls[0]}
  ];

  audioContext=new(window.AudioContext||window.webkitAudioContext)();
  const baseName=(audioFile.name.replace(/\.[^.]+$/,'').replace(/[\\/:*?"<>|]+/g,'-').slice(0,80)||'audio');
  decodedTracks=[];

  for(let i=0;i<definitions.length;i++){
   const d=definitions[i];
   const response=await fetch(d.url);
   if(!response.ok)throw new Error(`Could not read ${d.name} output.`);
   const blob=await response.blob();
   const buffer=await audioContext.decodeAudioData(await blob.arrayBuffer());
   const downloadUrl=URL.createObjectURL(blob);
   outputUrls.push(downloadUrl);
   decodedTracks.push({name:d.name,kind:d.kind,blob,buffer,downloadUrl,volume:1});
  }

  fullDuration=Math.max(...decodedTracks.map(t=>t.buffer.duration));
  pausedAt=0;
  const list=$('trackList');
  list.innerHTML='';
  decodedTracks.forEach((track,index)=>list.appendChild(makeTrackCard(track,index,baseName)));
  $('audioResults').hidden=false;

  await new Promise(resolve=>requestAnimationFrame(()=>requestAnimationFrame(resolve)));

  document.querySelectorAll('.track-card canvas.wave').forEach((canvas,index)=>{
   if(decodedTracks[index])drawWave(canvas,decodedTracks[index].buffer);
  });

  updateTransport();
  setAudioProgress(100,'Separation complete!',`Ready in ${((performance.now()-started)/1000).toFixed(1)} seconds. One shared Play/Pause control runs both stems in sync.`);
  $('audioResults').scrollIntoView({behavior:'smooth',block:'start'});

 }catch(error){
  console.error('Audio separation failed:',error);
  audioErr('Audio separation failed: '+(error?.message||String(error))+' Try Chrome or Edge, check your internet connection, and use a shorter track if your device runs low on memory.');
  $('audioProgress').hidden=true;
  clearPlaybackResources();
 }finally{
  button.disabled=false;
 }
});

// Space toggles the single synchronized player, except while typing or using controls.
document.addEventListener('keydown',e=>{
 if(e.code!=='Space'||e.repeat||$('audioResults').hidden||!decodedTracks.length)return;
 const target=e.target,tag=target?.tagName?.toLowerCase();
 if(tag==='input'||tag==='textarea'||tag==='select'||tag==='button'||tag==='a'||target?.isContentEditable||target?.closest?.('.volume-fader'))return;
 e.preventDefault();
 togglePlayback().catch(err=>{console.error(err);audioErr('Playback could not start.')});
});

window.addEventListener('resize',()=>{
 if($('audioResults').hidden||!decodedTracks.length)return;
 document.querySelectorAll('.track-card canvas.wave').forEach((canvas,index)=>{
  if(decodedTracks[index])drawWave(canvas,decodedTracks[index].buffer);
 });
});
window.addEventListener('dragover',e=>e.preventDefault());
window.addEventListener('drop',e=>e.preventDefault());
window.addEventListener('beforeunload',()=>{
 stopPlayback(false);
 if(sourceUrl)URL.revokeObjectURL(sourceUrl);
 if(resultUrl)URL.revokeObjectURL(resultUrl);
 if(audioUrl)URL.revokeObjectURL(audioUrl);
 stemUrls.forEach(u=>URL.revokeObjectURL(u));
 outputUrls.forEach(u=>URL.revokeObjectURL(u));
});
if(location.hash==='#mp3-isolator')showPage('audioPage');
else if(location.hash==='#background-remover')showPage('bgPage');
else showPage('homePage');
</script>
</body>
</html>
