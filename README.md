
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#0b0d15">
<meta name="description" content="Studio AI — AI background remover, 4K image upscaler and audio source separation studio.">
<title>Studio AI — Creative AI Workspace</title>
<style>
:root{color-scheme:dark;--bg:#0b0d15;--panel:#151824;--panel2:#191d2d;--ink:#f4f3fb;--muted:#a3a5bb;--soft:#777b95;--line:#2c3045;--purple:#a294ff;--purple2:#7563ef;--green:#4ee18b;--shadow:0 28px 90px rgba(0,0,0,.34)}

*{box-sizing:border-box}

html{scroll-behavior:smooth;background:var(--bg)}

body{margin:0;min-height:100vh;font-family:Inter,ui-sans-serif,system-ui,-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;color:var(--ink);background:radial-gradient(ellipse at 12% -8%,rgba(112,91,255,.22),transparent 38rem),radial-gradient(ellipse at 94% 12%,rgba(33,180,151,.10),transparent 32rem),linear-gradient(180deg,#0b0d15 0%,#10121c 54%,#0b0d15 100%);background-attachment:fixed}

button,input{font:inherit}
button{cursor:pointer}
button:disabled{cursor:not-allowed;opacity:.55}
[hidden]{display:none!important}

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
@keyframes pageIn{from{opacity:0;transform:translateY(8px)}
to{opacity:1;transform:none}
}

.hero{text-align:center;margin-bottom:38px}
.eyebrow{display:inline-flex;align-items:center;gap:7px;color:#b7adff;background:rgba(116,96,244,.12);border:1px solid rgba(157,143,255,.25);border-radius:999px;padding:8px 14px;font-size:10px;font-weight:900;letter-spacing:1.45px;text-transform:uppercase}
.hero h1{color:#faf9ff;font-size:clamp(42px,6.5vw,68px);line-height:1.01;letter-spacing:-3.2px;font-weight:900;margin:21px 0 15px}
.hero h1 span{color:transparent;background:linear-gradient(100deg,#b2a5ff 5%,#8c7aff 50%,#73d7c4 100%);-webkit-background-clip:text;background-clip:text}
.hero p{margin:0 auto;max-width:670px;color:#a5a6bb;font-size:14px;line-height:1.8}

.tool-choices{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:16px;margin:35px auto 10px;max-width:1320px}
.tool-choice{min-height:270px;text-align:left;padding:31px;border:1px solid #30334a;border-radius:25px;background:linear-gradient(145deg,rgba(27,30,48,.98),rgba(18,21,34,.98));box-shadow:0 22px 65px rgba(0,0,0,.22);color:#f4f3fc;display:flex;flex-direction:column;align-items:flex-start;position:relative;overflow:hidden;transition:.22s}
.tool-choice:before{content:"";position:absolute;right:-55px;top:-70px;width:190px;height:190px;border-radius:50%;background:rgba(126,105,255,.10);filter:blur(5px);pointer-events:none}
.tool-choice.audio-choice:before{background:rgba(44,190,157,.11)}
.tool-choice.upscale-choice:before{background:rgba(79,165,255,.14)}
.tool-choice.size-choice:before{background:rgba(70,205,160,.13)}
.size-choice .choice-icon{background:rgba(65,205,157,.14);color:#75e1b4}
.upscale-choice .choice-icon{background:rgba(76,151,255,.14);color:#89bdff}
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
.fader-fill{position:absolute;left:0;right:0;bottom:0;width:100%;height:100%;border-radius:99px;background:#e3e0f0}
.fader-knob{position:absolute;left:50%;bottom:100%;top:auto;width:21px;height:9px;border:1px solid #d5d1e2;border-radius:2px;background:#fbfaff;box-shadow:0 1px 4px rgba(0,0,0,.35);transform:translate(-50%,50%)}
.volume-readout{width:39px;flex:0 0 auto;color:#c1bfd0;font-size:9px;text-align:center;font-variant-numeric:tabular-nums;pointer-events:none}

.wave-wrap{grid-column:2;grid-row:1;align-self:center;height:88px;min-height:88px;width:100%;position:relative;overflow:hidden;border:0;border-radius:3px;background:#26232f;cursor:crosshair;touch-action:pan-y;user-select:none;margin:8px 0;outline:1px solid rgba(255,255,255,.035);outline-offset:-1px}
.track-card.music-track .wave-wrap{background:#267d4f}
.track-card.vocal-track .wave-wrap{background:#3a306f}
.wave{width:100%;height:88px;display:block;margin:0;background:transparent;border-radius:0;pointer-events:none}
.wave-cursor{position:absolute;top:0;bottom:0;left:0;width:1.5px;background:#fff;box-shadow:0 0 0 1px rgba(0,0,0,.25);opacity:1;pointer-events:none;z-index:4}
.wave-hover-cursor{position:absolute;top:0;bottom:0;left:0;width:1.5px;background:rgba(255,255,255,.5);box-shadow:0 0 0 1px rgba(0,0,0,.12);opacity:0;pointer-events:none;z-index:5}
.wave-hover-time{position:absolute;top:5px;left:8px;padding:4px 7px;border-radius:6px;background:rgba(14,13,20,.88);border:1px solid rgba(255,255,255,.1);color:#fff;font-size:10px;font-weight:900;opacity:0;pointer-events:none;z-index:6;font-variant-numeric:tabular-nums;white-space:nowrap}
.wave-wrap.is-hovering .wave-hover-cursor,.wave-wrap.is-hovering .wave-hover-time{opacity:1}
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
@keyframes spin{to{transform:rotate(360deg)}
}

@media(max-width:900px){.tool-choices{grid-template-columns:repeat(2,minmax(0,1fr))}
#audioPage{width:calc(100% - 28px)}
#audioPage .workspace{padding:19px}
.track-card{grid-template-columns:205px minmax(0,1fr);padding-right:12px;min-height:112px}
.track-side{grid-template-columns:minmax(0,1fr) 48px;padding-left:14px}
.wave-wrap,.wave{height:88px!important;min-height:88px!important}
}

@media(max-width:650px){.topbar{width:calc(100% - 28px);height:70px}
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

@media(max-width:380px){.track-card{grid-template-columns:128px minmax(0,1fr)}
.track-side{grid-template-columns:minmax(0,1fr) 38px;padding-left:6px}
.track-title{font-size:10px}
.volume-fader{width:24px;height:66px;flex-basis:66px}
.fader-rail{height:56px}
.volume-readout{width:32px}
.wave-wrap,.wave{height:88px!important;min-height:88px!important}
}

@media(prefers-reduced-motion:reduce){*,*::before,*::after{scroll-behavior:auto!important;transition-duration:.01ms!important;animation-duration:.01ms!important}
}


/* IMAGE UPSCALER */
#upscalePage{width:min(1160px,calc(100% - 44px))}

#upscalePage .hero{margin-bottom:29px}

#upscalePage .dropzone{min-height:245px}

.upscale-choice .choice-cta{color:#91bfff}

.upscale-note{margin:13px 0 0;color:#9296b0;font-size:10px;line-height:1.65;text-align:center}

.upscale-result-grid{display:grid;grid-template-columns:1fr 1fr;gap:15px}

.upscale-preview-stage{height:340px;display:grid;place-items:center;overflow:hidden;padding:12px;background:#10131e}

.upscale-preview-stage img{display:block;max-width:100%;max-height:100%;width:auto;height:auto;object-fit:contain}

.upscale-spec{display:flex;flex-wrap:wrap;align-items:center;justify-content:center;gap:8px;margin-top:13px}

.upscale-spec span{padding:7px 10px;border:1px solid #34384d;border-radius:999px;background:#1a1e2d;color:#bfc0d2;font-size:10px;font-weight:800}

.upscale-mode-tag{background:rgba(75,157,255,.14);color:#9ccaff}

.upscale-progress .progress-fill{background:linear-gradient(90deg,#78aaff,#8d7aff,#6bd4c1)}

.upscale-engine-line{margin:9px 0 0;color:#858aa5;font-size:10px;line-height:1.55;text-align:center}

@media(max-width:650px){#upscalePage{width:calc(100% - 26px);padding-top:32px}
#upscalePage .workspace{padding:16px}
.upscale-result-grid{grid-template-columns:1fr}
.upscale-preview-stage{height:260px}
}



/* IMAGE SIZE DECREASER */
#sizePage{width:min(1160px,calc(100% - 44px))}

#sizePage .hero{margin-bottom:29px}

#sizePage .dropzone{min-height:245px}

.size-choice .choice-cta{color:#83e4bb}

.size-controls{display:grid;grid-template-columns:minmax(0,1fr) 150px;gap:12px;align-items:end;margin-top:22px}

.size-field label{display:block;margin:0 0 8px;color:#b9bad0;font-size:11px;font-weight:850;letter-spacing:.3px}

.size-field input,.size-field select{width:100%;height:48px;padding:0 14px;border:1px solid #3c4058;border-radius:12px;outline:none;background:#111522;color:#f4f3fb;font-size:14px;font-weight:800}

.size-field input:focus,.size-field select:focus{border-color:#9d8cff;box-shadow:0 0 0 3px rgba(157,140,255,.12)}

.size-field select{cursor:pointer}

.size-info{margin:13px 0 0;padding:12px 14px;border:1px solid #38405a;border-radius:12px;background:#171d2e;color:#aeb4cc;font-size:11px;line-height:1.6}

.size-info strong{color:#e7e3ff}

.size-result-grid{display:grid;grid-template-columns:1fr 1fr;gap:15px}

.size-preview-stage{height:320px;display:grid;place-items:center;overflow:hidden;padding:12px;background:#10131e}

.size-preview-stage img{display:block;max-width:100%;max-height:100%;width:auto;height:auto;object-fit:contain}

.size-spec{display:flex;flex-wrap:wrap;align-items:center;justify-content:center;gap:8px;margin-top:13px}

.size-spec span{padding:7px 10px;border:1px solid #34384d;border-radius:999px;background:#1a1e2d;color:#bfc0d2;font-size:10px;font-weight:800}

.size-progress .progress-fill{background:linear-gradient(90deg,#66d8ad,#8d7aff,#a294ff)}

.size-progress-note{margin:8px 0 0;color:#858aa5;font-size:10px;line-height:1.55;text-align:center}

@media(max-width:1100px){.tool-choices{grid-template-columns:repeat(2,minmax(0,1fr))}
}

@media(max-width:650px){#sizePage{width:calc(100% - 26px);padding-top:32px}
#sizePage .workspace{padding:16px}
.size-controls{grid-template-columns:minmax(0,1fr) 112px;gap:9px}
.size-result-grid{grid-template-columns:1fr}
.size-preview-stage{height:260px}
}
</style>
</head>
<body>
<header class="topbar">
 <div class="brand" aria-label="Studio AI home">
<div class="brand-mark" aria-hidden="true">
<svg viewBox="0 0 24 24" fill="none">
<path d="M7 4.5h10A2.5 2.5 0 0 1 19.5 7v10a2.5 2.5 0 0 1-2.5 2.5H7A2.5 2.5 0 0 1 4.5 17V7A2.5 2.5 0 0 1 7 4.5Z" stroke="currentColor" stroke-width="1.8"/>
<path d="m8 15 3-3 2.2 2.2L16 10l2 2" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/>
</svg>
</div>
<div class="brand-name">STUDIO <span>AI</span>
</div>
</div>
 <div class="privacy-pill">
<span class="privacy-dot">
</span> AI CREATOR TOOLS</div>
</header>

<main id="homePage" class="tool-page">
 <section class="hero">
<div class="eyebrow">YOUR CREATIVE AI WORKSPACE</div>
<h1>Make more.<br>
<span>With Studio AI.</span>
</h1>
<p>Choose a tool to get started. Remove backgrounds, upscale images, reduce image file sizes, or separate audio tracks.</p>
</section>
 <section class="tool-choices">
  <button class="tool-choice" data-go="bgPage" type="button">
<span class="choice-icon">✂</span>
<span class="choice-title">Background Remover</span>
<span class="choice-desc">Remove image backgrounds and export transparent PNGs.</span>
<span class="choice-cta">Open tool <b>→</b>
</span>
</button>
  <button class="tool-choice audio-choice" data-go="audioPage" type="button">
<span class="choice-icon">♫</span>
<span class="choice-title">MP3 Isolator</span>
<span class="choice-desc">Separate vocals and instrumental audio with AI.</span>
<span class="choice-cta">Open tool <b>→</b>
</span>
</button>
  <button class="tool-choice upscale-choice" data-go="upscalePage" type="button">
<span class="choice-icon">✧</span>
<span class="choice-title">Fast Image Upscaler</span>
<span class="choice-desc">Reconstruct image details with AI and export enhanced 4K PNGs.</span>
<span class="choice-cta">Open tool <b>→</b>
</span>
</button>
  <button class="tool-choice size-choice" data-go="sizePage" type="button">
<span class="choice-icon">⇩</span>
<span class="choice-title">Image Size Decreaser</span>
<span class="choice-desc">Compress images to your target KB or MB size while keeping as much quality as possible.</span>
<span class="choice-cta">Open tool <b>→</b>
</span>
</button>
 </section>
</main>

<main id="bgPage" class="tool-page" hidden>
 <button class="back-home" data-go="homePage" type="button">← Back to tools</button>
 <section class="hero">
<div class="eyebrow">✦ AI IMAGE BACKGROUND REMOVER</div>
<h1>Keep the subject.<br>
<span>Lose the background.</span>
</h1>
<p>Upload an image and let AI identify the main subject. Get a clean cutout with a transparent background, ready to download as a PNG.</p>
</section>
 <section class="workspace" aria-label="Background remover workspace">
  <div class="workspace-head">
<h2 class="section-title">Upload your image</h2>
<span class="step-label">STEP 01 / 02</span>
</div>
  <div class="dropzone visible" id="dropzone" role="button" tabindex="0" aria-label="Choose or drop an image">
<div class="upload-icon">↥</div>
<h2>Drop your image here</h2>
<p>or choose a file from your device</p>
<button class="primary-btn" id="chooseBtn" type="button">＋ Choose an image</button>
<div class="file-note">JPG, PNG or WEBP · Up to 40 MB</div>
</div>
  <input id="fileInput" type="file" accept="image/jpeg,image/png,image/webp" hidden>
  <div class="selected-file" id="selectedFile">
<div class="thumb-wrap">
<img id="sourceThumb" alt="Selected image preview">
</div>
<div class="file-meta">
<div class="file-name" id="fileName">
</div>
<div class="file-details" id="fileDetails">
</div>
</div>
<button class="remove-file" id="removeBtn" type="button" aria-label="Remove selected image">×</button>
</div>
  <div class="process-row" id="processRow">
<button class="primary-btn process-btn" id="processBtn" type="button">✦ Remove background</button>
</div>
  <div class="progress-panel" id="progressPanel" role="status" aria-live="polite">
<div class="progress-top">
<span id="progressLabel">Preparing AI engine…</span>
<span id="progressPercent">4%</span>
</div>
<div class="progress-track">
<div class="progress-fill" id="progressFill">
</div>
</div>
<div class="progress-hint" id="progressHint">The first run downloads the AI model. It will be cached for next time.</div>
</div>
  <div class="error-box" id="errorBox" role="alert">
</div>
  <section class="result-section" id="resultSection" aria-live="polite">
<div class="result-heading">
<h2>Your background-free image</h2>
<span class="success-tag">✓ Ready to download</span>
</div>
   <div class="result-grid">
<div class="image-card">
<div class="image-card-head">
<span>Original image</span>
<span>BEFORE</span>
</div>
<div class="image-stage">
<img id="beforeImage" alt="Original image">
</div>
</div>
<div class="image-card">
<div class="image-card-head">
<span>Transparent cutout</span>
<span>AFTER · PNG</span>
</div>
<div class="image-stage checkerboard">
<img id="afterImage" alt="Background removed image with transparency">
</div>
</div>
</div>
   <div class="result-actions">
<button class="download-btn" id="downloadBtn" type="button">↓ Download transparent PNG</button>
<button class="secondary-btn" id="anotherBtn" type="button">Process another image</button>
</div>
<p class="download-note" id="outputDetails">
</p>
  </section>
 </section>
 <section class="features" aria-label="Features">
<div class="feature">
<div class="feature-icon">✓</div>
<div>
<strong>Private processing</strong>
<span>Your image is processed inside your browser, not uploaded to an image server.</span>
</div>
</div>
<div class="feature">
<div class="feature-icon">▧</div>
<div>
<strong>Original dimensions</strong>
<span>The result keeps the source image's width and height. PNG export is lossless.</span>
</div>
</div>
<div class="feature">
<div class="feature-icon">✦</div>
<div>
<strong>AI-powered cutout</strong>
<span>AI detects a likely foreground subject and creates a transparency mask.</span>
</div>
</div>
</section>
</main>


<main id="upscalePage" class="tool-page" hidden>
 <button class="back-home" data-go="homePage" type="button">← Back to tools</button>
 <section class="hero">
<div class="eyebrow">✧ HIGH-RESOLUTION IMAGE UPSCALER</div>
<h1>Bring your images<br>
<span>closer to 4K.</span>
</h1>
<p>Use Real-ESRGAN AI to reconstruct fine details, reduce blur and create an enhanced 4K image directly in your browser.</p>
</section>
 <section class="workspace" aria-label="Image upscaler workspace">
  <div class="workspace-head">
<h2 class="section-title">Upload your image</h2>
<span class="step-label">STEP 01 / 03</span>
</div>
  <div class="dropzone visible" id="upDrop" role="button" tabindex="0" aria-label="Choose or drop an image to upscale">
<div class="upload-icon">↗</div>
<h2>Drop an image to upscale</h2>
<p>or choose a file from your device</p>
<button class="primary-btn" id="upChoose" type="button">＋ Choose an image</button>
<div class="file-note">JPG, PNG or WEBP · Up to 40 MB · 4K PNG output</div>
</div>
  <input id="upInput" type="file" accept="image/jpeg,image/png,image/webp" hidden>
  <div class="selected-file" id="upSelected">
<div class="thumb-wrap">
<img id="upThumb" alt="Selected image preview">
</div>
<div class="file-meta">
<div class="file-name" id="upName">
</div>
<div class="file-details" id="upDetails">Loading image details…</div>
</div>
<button class="remove-file" id="upRemove" type="button" aria-label="Remove selected image">×</button>
</div>
  <div id="upModeWrap" class="mode-wrap" hidden>
   <div class="workspace-head">
<h2 class="section-title">AI UHD upscaling</h2>
<span class="step-label">STEP 02 / 03</span>
</div>
   <div class="mode-card">
<span class="mode-copy">
<b>AI UHD · Real-ESRGAN</b>
<small>AI super-resolution reconstructs fine details, reduces blur and cleans compression artifacts. WebGPU is preferred, with a CPU fallback.</small>
</span>
<span class="mode-tag upscale-mode-tag">AI ENHANCE</span>
</div>
   <p class="upscale-note">The result is exported as a PNG with the longest side set to 3,840 pixels, preserving the original aspect ratio. AI processing runs locally in your browser; the image is not uploaded to an image-processing server.</p>
   <div class="process-row visible">
<button class="primary-btn process-btn" id="upProcess" type="button">✦ Upscale with AI UHD</button>
</div>
  </div>
  <div class="audio-progress upscale-progress" id="upProgress" hidden>
<div class="progress-top">
<span id="upProgressLabel">Preparing upscaler…</span>
<span id="upProgressPct">0%</span>
</div>
<div class="progress-track">
<div class="progress-fill" id="upProgressFill">
</div>
</div>
<p class="progress-hint" id="upProgressHint">Your image is processed locally in this browser.</p>
</div>
  <div class="error-box" id="upError" role="alert">
</div>
  <section class="result-section" id="upResult" aria-live="polite">
   <div class="result-heading">
<h2>Your 4K image is ready</h2>
<span class="success-tag">✓ Upscaling complete</span>
</div>
   <div class="upscale-result-grid">
    <div class="image-card">
<div class="image-card-head">
<span>Original image</span>
<span>BEFORE</span>
</div>
<div class="upscale-preview-stage">
<img id="upBefore" alt="Original image">
</div>
</div>
    <div class="image-card">
<div class="image-card-head">
<span>Upscaled image</span>
<span id="upAfterLabel">AFTER · 4K PNG</span>
</div>
<div class="upscale-preview-stage">
<img id="upAfter" alt="Upscaled 4K result">
</div>
</div>
   </div>
   <div class="upscale-spec" id="upSpec">
</div>
   <div class="result-actions">
<button class="download-btn" id="upDownload" type="button">↓ Download 4K PNG</button>
<button class="secondary-btn" id="upAgain" type="button">Upscale another image</button>
</div>
   <p class="download-note" id="upOutputDetails">
</p>
  </section>
 </section>
 <section class="features" aria-label="Upscaler features">
<div class="feature">
<div class="feature-icon">⚡</div>
<div>
<strong>AI detail reconstruction</strong>
<span>Real-ESRGAN enhances image detail and reduces blur using AI.</span>
</div>
</div>
<div class="feature">
<div class="feature-icon">▧</div>
<div>
<strong>4K PNG output</strong>
<span>3840 pixels on the longest side, with proportions maintained.</span>
</div>
</div>
<div class="feature">
<div class="feature-icon">⌂</div>
<div>
<strong>On-device processing</strong>
<span>Your image is not uploaded to an image-processing server.</span>
</div>
</div>
</section>
 <p class="upscale-engine-line">AI model: Real-ESRGAN general x4v3 · BSD-3-Clause. The AI model and runtime download the first time you use AI UHD. AI may reconstruct plausible details, so results can vary with the source image.</p>
</main>

<main id="sizePage" class="tool-page" hidden>
 <button class="back-home" data-go="homePage" type="button">← Back to tools</button>
 <section class="hero">
<div class="eyebrow">⇩ SMART IMAGE COMPRESSION</div>
<h1>Smaller files.<br>
<span>Better quality.</span>
</h1>
<p>Choose a target image size in KB or MB. Studio AI will find the best quality it can achieve within your target, reducing dimensions only when needed.</p>
</section>
 <section class="workspace" aria-label="Image size decreaser workspace">
  <div class="workspace-head">
<h2 class="section-title">Upload your image</h2>
<span class="step-label">STEP 01 / 03</span>
</div>
  <div class="dropzone visible" id="sizeDrop" role="button" tabindex="0" aria-label="Choose or drop an image to compress">
<div class="upload-icon">⇩</div>
<h2>Drop an image to decrease its size</h2>
<p>or choose a file from your device</p>
<button class="primary-btn" id="sizeChoose" type="button">＋ Choose an image</button>
<div class="file-note">JPG, PNG or WEBP · Up to 40 MB</div>
</div>
  <input id="sizeInput" type="file" accept="image/jpeg,image/png,image/webp" hidden>
  <div class="selected-file" id="sizeSelected">
<div class="thumb-wrap">
<img id="sizeThumb" alt="Selected image preview">
</div>
<div class="file-meta">
<div class="file-name" id="sizeName">
</div>
<div class="file-details" id="sizeDetails">Loading image details…</div>
</div>
<button class="remove-file" id="sizeRemove" type="button" aria-label="Remove selected image">×</button>
</div>
  <div id="sizeControls" hidden>
   <div class="size-controls">
    <div class="size-field">
<label for="sizeTarget">TARGET FILE SIZE</label>
<input id="sizeTarget" type="number" min="1" max="102400" step="any" value="500" inputmode="decimal" placeholder="Enter target size">
</div>
    <div class="size-field">
<label for="sizeUnit">UNIT</label>
<select id="sizeUnit">
<option value="KB" selected>KB</option>
<option value="MB">MB</option>
</select>
</div>
   </div>
   <p class="size-info">
<strong>Quality-first compression:</strong> the tool keeps the original file format and tries to keep the original dimensions. For JPG and WEBP, it selects the highest quality that fits your target. PNG stays lossless, so its dimensions are reduced only when needed. JPG remains JPG, PNG remains PNG, and WEBP remains WEBP. The target is a maximum size, not a promise of an exact byte count.</p>
   <div class="process-row visible">
<button class="primary-btn process-btn" id="sizeProcess" type="button">✦ Decrease image size</button>
</div>
  </div>
  <div class="audio-progress size-progress" id="sizeProgress" hidden>
<div class="progress-top">
<span id="sizeProgressLabel">Preparing image…</span>
<span id="sizeProgressPct">0%</span>
</div>
<div class="progress-track">
<div class="progress-fill" id="sizeProgressFill">
</div>
</div>
<p class="progress-hint" id="sizeProgressHint">Image processing happens locally in your browser.</p>
</div>
  <div class="error-box" id="sizeError" role="alert">
</div>
  <section class="result-section" id="sizeResult" aria-live="polite">
   <div class="result-heading">
<h2>Your compressed image is ready</h2>
<span class="success-tag">✓ Compression complete</span>
</div>
   <div class="size-result-grid">
    <div class="image-card">
<div class="image-card-head">
<span>Original image</span>
<span>BEFORE</span>
</div>
<div class="size-preview-stage">
<img id="sizeBefore" alt="Original image">
</div>
</div>
    <div class="image-card">
<div class="image-card-head">
<span>Compressed image</span>
<span id="sizeAfterLabel">AFTER</span>
</div>
<div class="size-preview-stage">
<img id="sizeAfter" alt="Compressed image result">
</div>
</div>
   </div>
   <div class="size-spec" id="sizeSpec">
</div>
   <div class="result-actions">
<button class="download-btn" id="sizeDownload" type="button">↓ Download compressed image</button>
<button class="secondary-btn" id="sizeAgain" type="button">Compress another image</button>
</div>
   <p class="download-note" id="sizeOutputDetails">
</p>
  </section>
 </section>
 <section class="features" aria-label="Image compression features">
<div class="feature">
<div class="feature-icon">✦</div>
<div>
<strong>Quality-first compression</strong>
<span>Finds the highest encoding quality that fits your target before reducing dimensions.</span>
</div>
</div>
<div class="feature">
<div class="feature-icon">▧</div>
<div>
<strong>Original format preserved</strong>
<span>JPG stays JPG, PNG stays PNG and WEBP stays WEBP. PNG transparency is preserved.</span>
</div>
</div>
<div class="feature">
<div class="feature-icon">⌂</div>
<div>
<strong>Private local processing</strong>
<span>Your image stays on your device. No upload to an AI or cloud server.</span>
</div>
</div>
</section>
 <p class="size-progress-note">The output always keeps the input format: JPG stays JPG, PNG stays PNG, and WEBP stays WEBP. PNG is lossless, so the tool reduces its dimensions when needed instead of lowering a quality slider. Some very small targets cannot be reached without significant detail loss; the tool reports this instead of pretending the target was met.</p>
</main>

<main id="audioPage" class="tool-page" hidden>
 <button class="back-home" data-go="homePage" type="button">← Back to tools</button>
 <section class="hero">
<div class="eyebrow">♫ AI AUDIO SOURCE SEPARATION</div>
<h1>Split your sound.<br>
<span>Keep every layer.</span>
</h1>
<p>Upload an audio file, choose a separation mode, then preview and download the AI-generated stems.</p>
</section>
 <section class="workspace">
  <div class="workspace-head">
<h2 class="section-title">Upload your audio</h2>
<span class="step-label">STEP 01 / 03</span>
</div>
  <div class="dropzone visible" id="audioDrop" role="button" tabindex="0">
<div class="upload-icon">♫</div>
<h2>Drop your audio here</h2>
<p>or choose a file from your device</p>
<button class="primary-btn" id="audioChoose" type="button">Choose audio</button>
<div class="file-note">MP3, WAV, FLAC, M4A, OGG · Recommended under 15 minutes</div>
</div>
  <input id="audioInput" type="file" accept="audio/*,.mp3,.wav,.flac,.m4a,.ogg" hidden>
  <div class="selected-file" id="audioSelected">
<div class="thumb-wrap audio-thumb">♫</div>
<div class="file-meta">
<div class="file-name" id="audioName">
</div>
<div class="file-details" id="audioDetails">
</div>
</div>
<button class="remove-file" id="audioRemove" type="button" aria-label="Remove audio">×</button>
</div>
  <div id="audioModeWrap" class="mode-wrap" hidden>
<div class="workspace-head">
<h2 class="section-title">Choose separation mode</h2>
<span class="step-label">STEP 02 / 03</span>
</div>
   <label class="mode-card">
<input type="radio" name="audioMode" value="two" checked>
<span>
<b>Vocals and Music</b>
<small>Separate the singing/voice from the instrumental backing.</small>
</span>
<span class="mode-tag">2 TRACKS</span>
</label>
   <label class="mode-card mode-unavailable">
<input type="radio" name="audioMode" value="four">
<span>
<b>Vocal and All Instrument</b>
<small>Vocals, bass, drums and other instruments as separate tracks.</small>
</span>
<span class="mode-tag">4 TRACKS</span>
</label>
   <p class="mode-note">Four-stem separation requires a different, larger AI model/runtime and is not enabled in this single-file build. The two-stem mode uses a real AI separation model.</p>
   <div class="process-row visible">
<button class="primary-btn process-btn" id="audioIsolate" type="button">✦ Isolate audio</button>
</div>
  </div>
  <div class="audio-progress" id="audioProgress" hidden>
<div class="progress-top">
<span id="audioProgressLabel">Preparing AI model…</span>
<span id="audioProgressPct">0%</span>
</div>
<div class="progress-track">
<div class="progress-fill" id="audioProgressFill">
</div>
</div>
<p class="progress-hint" id="audioProgressHint">First use downloads the model; later runs may reuse the browser cache.</p>
</div>
  <div class="error-box" id="audioError">
</div>
  <section id="audioResults" class="audio-results" hidden>
<div class="result-heading">
<h2>Your separated tracks</h2>
<span class="success-tag">✓ AI separation complete</span>
</div>
   <div class="mixer-panel" aria-label="Synchronized audio mixer">
<div id="trackList" class="track-list">
</div>
    <div class="master-transport" aria-label="Synchronized audio controls">
<button type="button" class="master-play" id="masterPlay" aria-label="Play both tracks">
<span class="play-symbol">▶</span>
<span class="play-label">Play</span>
</button>
<div class="master-timeline">
<div class="master-times">
<span id="masterCurrent">00:00</span>
<span id="masterDuration">00:00</span>
</div>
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
  window.scrollTo({
    top:0,behavior:'smooth'
  }
  );
  const routes={
    homePage:'home',bgPage:'background-remover',audioPage:'mp3-isolator',upscalePage:'image-upscaler',sizePage:'image-size-decreaser'
  }
  ;
  history.replaceState(null,'','#'+(routes[id]||'home'));
}
document.querySelectorAll('[data-go]').forEach(b=>b.addEventListener('click',()=>showPage(b.dataset.go)));
// ---------------- IMAGE BACKGROUND REMOVER ----------------
const fileInput=$('fileInput'),dropzone=$('dropzone'),chooseBtn=$('chooseBtn'),selectedFile=$('selectedFile'),sourceThumb=$('sourceThumb'),fileName=$('fileName'),fileDetails=$('fileDetails'),processBtn=$('processBtn'),progressPanel=$('progressPanel'),errorBox=$('errorBox'),resultSection=$('resultSection'),beforeImage=$('beforeImage'),afterImage=$('afterImage'),downloadBtn=$('downloadBtn'),anotherBtn=$('anotherBtn'),outputDetails=$('outputDetails');
let selectedBlob=null,sourceUrl=null,resultUrl=null,resultBlob=null,isProcessing=false,currentWidth=0,currentHeight=0;
function clearObjectUrls(){
  if(sourceUrl)URL.revokeObjectURL(sourceUrl);
  if(resultUrl)URL.revokeObjectURL(resultUrl);
  sourceUrl=resultUrl=null;
}
function resetResult(){
  resultBlob=null;
  if(resultUrl)URL.revokeObjectURL(resultUrl);
  resultUrl=null;
  afterImage.removeAttribute('src');
  beforeImage.removeAttribute('src');
  outputDetails.textContent='';
  setVisible(resultSection,false);
}
function showImageError(message){
  errorBox.textContent=message;
  setVisible(errorBox,true)
}
function clearImageError(){
  errorBox.textContent='';
  setVisible(errorBox,false)
}
function setImageProgress(percent,label,hint){
  const n=Math.max(3,Math.min(100,Math.round(percent)));
  $('progressFill').style.width=n+'%';
  $('progressPercent').textContent=n+'%';
  $('progressLabel').textContent=label;
  if(hint)$('progressHint').textContent=hint;
}
function setImageBusy(busy){
  isProcessing=busy;
  processBtn.disabled=busy;
  chooseBtn.disabled=busy;
  $('removeBtn').disabled=busy;
  anotherBtn.disabled=busy;
  processBtn.innerHTML=busy?'<span class="spinner" aria-hidden="true"></span> Processing image…':'✦ Remove background';
}
function loadSelectedImage(file){
  clearImageError();
  if(isProcessing||!file)return;
  if(!['image/jpeg','image/png','image/webp'].includes(file.type)){
    showImageError('Please upload a JPG, PNG or WEBP image.');
    return;
  }
  if(file.size>40*1024*1024){
    showImageError('This image is larger than 40 MB. Please choose a smaller image.');
    return;
  }
  resetResult();
  if(sourceUrl)URL.revokeObjectURL(sourceUrl);
  selectedBlob=file;
  sourceUrl=URL.createObjectURL(file);
  sourceThumb.src=sourceUrl;
  sourceThumb.onload=()=>{
    currentWidth=sourceThumb.naturalWidth;
    currentHeight=sourceThumb.naturalHeight;
    fileDetails.textContent=`${currentWidth.toLocaleString()} × ${currentHeight.toLocaleString()} px · ${formatBytes(file.size)}`;
  }
  ;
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
chooseBtn.addEventListener('click',e=>{
  e.stopPropagation();if(!isProcessing)fileInput.click()
}
);
dropzone.addEventListener('click',()=>{
  if(!isProcessing)fileInput.click()
}
);
dropzone.addEventListener('keydown',e=>{
  if((e.key==='Enter'||e.key===' ')&&!isProcessing){
    e.preventDefault();fileInput.click()
  }
}
);
fileInput.addEventListener('change',e=>loadSelectedImage(e.target.files?.[0]));
$('removeBtn').addEventListener('click',restoreImageUpload);
anotherBtn.addEventListener('click',restoreImageUpload);
['dragenter','dragover'].forEach(t=>dropzone.addEventListener(t,e=>{
  e.preventDefault();e.stopPropagation();if(!isProcessing)dropzone.classList.add('dragover')
}
));
['dragleave','drop'].forEach(t=>dropzone.addEventListener(t,e=>{
  e.preventDefault();e.stopPropagation();dropzone.classList.remove('dragover')
}
));
dropzone.addEventListener('drop',e=>{
  if(!isProcessing&&e.dataTransfer?.files?.[0])loadSelectedImage(e.dataTransfer.files[0])
}
);
processBtn.addEventListener('click',async()=>{
  if(!selectedBlob||isProcessing)return;clearImageError();resetResult();setVisible(progressPanel,true);setImageBusy(true);setImageProgress(4,'Starting the AI engine…','Your image stays in this browser. The AI model may need to download the first time.');try{
    const module=await import('https://cdn.jsdelivr.net/npm/@imgly/background-removal@1.7.0/+esm');const removeBackground=module.removeBackground||module.default;if(typeof removeBackground!=='function')throw new Error('The background-removal engine could not be initialized.');const output=await removeBackground(selectedBlob,{
      model:'isnet',device:'cpu',output:{
        format:'image/png',quality:1
      }
      ,progress:(key,current,total)=>{
        if(typeof total==='number'&&total>0&&typeof current==='number'){
          const f=Math.max(0,Math.min(1,current/total));setImageProgress(6+f*62,'Loading AI model…','The model is being prepared in your browser and is normally cached after its first run.');
        }
        if(typeof key==='string'&&key.startsWith('compute:')){
          const stages={
            'compute:decode':[72,'Reading your image…'],'compute:inference':[80,'AI is detecting the main subject…'],'compute:mask':[91,'Refining the subject cutout…'],'compute:encode':[97,'Creating your transparent PNG…']
          }
          ;if(stages[key])setImageProgress(stages[key][0],stages[key][1],'Keep this tab open while the image is being processed.');
        }
      }
    }
    );if(!(output instanceof Blob)||!output.size)throw new Error('The AI did not return a valid image.');resultBlob=output;resultUrl=URL.createObjectURL(output);beforeImage.src=sourceUrl;afterImage.src=resultUrl;afterImage.onload=()=>{
      const w=afterImage.naturalWidth,h=afterImage.naturalHeight;outputDetails.textContent=`${w.toLocaleString()} × ${h.toLocaleString()} px · ${formatBytes(output.size)} · ${w===currentWidth&&h===currentHeight?'Original dimensions preserved':'Output dimensions reported by AI engine'}`;setVisible(resultSection,true);resultSection.scrollIntoView({
        behavior:'smooth',block:'nearest'
      }
      );
    }
    ;setImageProgress(100,'Background removed successfully!','Your transparent PNG is ready to download.');setVisible(resultSection,true);
  }
  catch(error){
    console.error('Studio AI image error:',error);showImageError(`Could not process this image. ${error?.message||String(error)} Check your internet connection and try again in Chrome or Edge.`);setVisible(progressPanel,false);
  }
  finally{
    setImageBusy(false);
  }
}
);
downloadBtn.addEventListener('click',()=>{
  if(!resultBlob||!resultUrl||!selectedBlob)return;const a=document.createElement('a');a.href=resultUrl;a.download=`${safeBaseName(selectedBlob.name)}-no-background.png`;document.body.appendChild(a);a.click();a.remove();
}
);
// ---------------- AI IMAGE UPSCALER (REAL-ESRGAN AI UHD) ----------------
const upInput=$('upInput'),upDrop=$('upDrop'),upChoose=$('upChoose'),upSelected=$('upSelected'),upThumb=$('upThumb'),upName=$('upName'),upDetails=$('upDetails'),upModeWrap=$('upModeWrap'),upProcess=$('upProcess');
let upFile=null,upSourceUrl=null,upResultUrl=null,upResultBlob=null,upBusy=false,upOriginalWidth=0,upOriginalHeight=0;
let upOrtPromise=null,upOrt=null,upModelBytes=null,upModelSession=null,upModelProvider='';
const ORT_VERSION='1.31.1';
const ORT_BASE=`https://cdn.jsdelivr.net/npm/onnxruntime-web@${ORT_VERSION}/dist/`;
const UPSCALE_MODEL_URL='https://huggingface.co/Saimon8420/realesr-general-x4v3-web/resolve/main/realesr-general-x4v3-static384.onnx';
const UPSCALE_TILE=384,UPSCALE_STEP=352,UPSCALE_OVERLAP=16,UPSCALE_LONG_EDGE=3840;
function upError(message){
  $('upError').textContent=message;
  setVisible($('upError'),true)
}
function clearUpError(){
   $('upError').textContent='';
  setVisible($('upError'),false)
}
function setUpProgress(percent,label,hint){
  const n=Math.max(0,Math.min(100,Math.round(percent)));
  $('upProgressFill').style.width=n+'%';
  $('upProgressPct').textContent=n+'%';
  $('upProgressLabel').textContent=label;
  if(hint)$('upProgressHint').textContent=hint;
}
function upCanvasBlob(canvas,type='image/png'){
  return new Promise((resolve,reject)=>canvas.toBlob(blob=>blob?resolve(blob):reject(new Error('The browser could not export the 4K image. Try a smaller source image.')),type));
}
function target4KSize(w,h){
  const scale=UPSCALE_LONG_EDGE/Math.max(w,h);
  return {
    width:Math.max(1,Math.round(w*scale)),height:Math.max(1,Math.round(h*scale))
  }
  ;
}
function closeUpBitmap(bitmap){
  try{
    bitmap?.close?.();
  }
  catch(_){
  }
}
function clearUpResult(){
  upResultBlob=null;
  if(upResultUrl)URL.revokeObjectURL(upResultUrl);
  upResultUrl=null;
  $('upBefore').removeAttribute('src');
  $('upAfter').removeAttribute('src');
  $('upSpec').innerHTML='';
  $('upOutputDetails').textContent='';
  setVisible($('upResult'),false);
}
function resetUpscaler(){
  if(upBusy)return;
  upFile=null;
  clearUpResult();
  if(upSourceUrl)URL.revokeObjectURL(upSourceUrl);
  upSourceUrl=null;
  upThumb.removeAttribute('src');
  setVisible(upSelected,false);
  setVisible(upDrop,true);
  upModeWrap.hidden=true;
  $('upProgress').hidden=true;
  clearUpError();
  upInput.value='';
  upOriginalWidth=upOriginalHeight=0;
}
function pickUpscaleImage(file){
  if(upBusy||!file)return;
  clearUpError();
  if(!['image/jpeg','image/png','image/webp'].includes(file.type)){
    upError('Please choose a JPG, PNG or WEBP image.');
    return;
  }
  if(file.size>40*1024*1024){
    upError('This image is larger than 40 MB. Please choose a smaller image.');
    return;
  }
  clearUpResult();
  if(upSourceUrl)URL.revokeObjectURL(upSourceUrl);
  upFile=file;
  upSourceUrl=URL.createObjectURL(file);
  upThumb.src=upSourceUrl;
  upName.textContent=file.name;
  upDetails.textContent=`${formatBytes(file.size)} · reading dimensions…`;
  setVisible(upDrop,false);
  setVisible(upSelected,true);
  upModeWrap.hidden=false;
  $('upProgress').hidden=true;
  upProcess.disabled=false;
  upInput.value='';
  upThumb.onload=()=>{
    upOriginalWidth=upThumb.naturalWidth;
    upOriginalHeight=upThumb.naturalHeight;
    upDetails.textContent=`${upOriginalWidth.toLocaleString()} × ${upOriginalHeight.toLocaleString()} px · ${formatBytes(file.size)}`;
  }
  ;
  upThumb.onerror=()=>upError('The selected image could not be decoded. Please try another image.');
}
function setUpscaleBusy(busy){
  upBusy=busy;
  upProcess.disabled=busy;
  upChoose.disabled=busy;
  $('upRemove').disabled=busy;
  $('upAgain').disabled=busy;
  upProcess.innerHTML=busy?'<span class="spinner" aria-hidden="true"></span> Processing AI UHD…':'✦ Upscale with AI UHD';
}
upChoose.addEventListener('click',e=>{
  e.stopPropagation();if(!upBusy)upInput.click();
}
);
upDrop.addEventListener('click',()=>{
  if(!upBusy)upInput.click();
}
);
upDrop.addEventListener('keydown',e=>{
  if((e.key==='Enter'||e.key===' ')&&!upBusy){
    e.preventDefault();upInput.click();
  }
}
);
upInput.addEventListener('change',e=>pickUpscaleImage(e.target.files?.[0]));
$('upRemove').addEventListener('click',resetUpscaler);
$('upAgain').addEventListener('click',resetUpscaler);
['dragenter','dragover'].forEach(t=>upDrop.addEventListener(t,e=>{
  e.preventDefault();e.stopPropagation();if(!upBusy)upDrop.classList.add('dragover');
}
));
['dragleave','drop'].forEach(t=>upDrop.addEventListener(t,e=>{
  e.preventDefault();e.stopPropagation();upDrop.classList.remove('dragover');
}
));
upDrop.addEventListener('drop',e=>{
  if(!upBusy&&e.dataTransfer?.files?.[0])pickUpscaleImage(e.dataTransfer.files[0]);
}
);
async function loadOrtModule(){
  if(!upOrtPromise){
    upOrtPromise=import(`https://cdn.jsdelivr.net/npm/onnxruntime-web@${ORT_VERSION}/dist/ort.webgpu.min.mjs`).then(mod=>{
      upOrt=mod;upOrt.env.wasm.wasmPaths=ORT_BASE;if(upOrt.env?.wasm){
        upOrt.env.wasm.numThreads=(self.crossOriginIsolated&&typeof SharedArrayBuffer!=='undefined')?Math.max(1,Math.min(4,navigator.hardwareConcurrency||2)):1;
      }
      return mod;
    }
    ).catch(error=>{
      upOrtPromise=null;throw new Error('Could not load the AI runtime. Check your internet connection and refresh the page. '+(error?.message||''));
    }
    );
  }
  return upOrtPromise;
}
async function loadModelBytes(onProgress){
  if(upModelBytes)return upModelBytes;
  const response=await fetch(UPSCALE_MODEL_URL,{
    mode:'cors',cache:'force-cache'
  }
  );
  if(!response.ok)throw new Error(`AI model download failed (HTTP ${response.status}). Please try again.`);
  const total=Number(response.headers.get('content-length'))||0;
  if(response.body?.getReader){
    const reader=response.body.getReader(),chunks=[];
    let received=0;
    while(true){
      const {
        done,value
      }
      =await reader.read();
      if(done)break;
      chunks.push(value);
      received+=value.byteLength;
      if(total)onProgress?.(Math.min(1,received/total));
    }
    const joined=new Uint8Array(received);
    let offset=0;
    for(const chunk of chunks){
      joined.set(chunk,offset);
      offset+=chunk.byteLength;
    }
    upModelBytes=joined;
  }
  else{
    upModelBytes=new Uint8Array(await response.arrayBuffer());
    onProgress?.(1);
  }
  if(!upModelBytes.length)throw new Error('The AI model download returned an empty file.');
  return upModelBytes;
}
async function createUpscaleSession(provider){
  return await upOrt.InferenceSession.create(upModelBytes,{
    executionProviders:[provider],graphOptimizationLevel:'all'
  }
  );
}
async function ensureUpscaleSession(onProgress){
  await loadOrtModule();
  if(upModelSession)return {
    session:upModelSession,provider:upModelProvider
  }
  ;
  setUpProgress(18,'Downloading Real-ESRGAN AI model…','The AI model downloads on first use. Your browser may cache it for future visits.');
  await loadModelBytes(f=>onProgress?.(f));
  const preferGPU=!!(navigator.gpu&&window.isSecureContext);
  if(preferGPU){
    try{
      upModelSession=await createUpscaleSession('webgpu');
      upModelProvider='WebGPU';
    }
    catch(gpuError){
      console.warn('WebGPU model initialization failed; falling back to WASM:',gpuError);
    }
  }
  if(!upModelSession){
    upModelSession=await createUpscaleSession('wasm');
    upModelProvider='CPU / WASM';
  }
  return {
    session:upModelSession,provider:upModelProvider
  }
  ;
}
function reflectPixel(value,length){
  if(length<=1)return 0;
  const period=2*length-2;
  let v=((value%period)+period)%period;
  return v<length?v:period-v;
}
function makeTileTensorData(source,width,height,startX,startY){
  const plane=UPSCALE_TILE*UPSCALE_TILE,data=new Float32Array(plane*3);
  for(let y=0;y<UPSCALE_TILE;y++){
    const sy=reflectPixel(startY+y,height);
    for(let x=0;x<UPSCALE_TILE;x++){
      const sx=reflectPixel(startX+x,width),src=(sy*width+sx)*4,dst=y*UPSCALE_TILE+x,a=source[src+3]/255;
      /* Composite transparent pixels over white for cleaner edges; the original alpha is restored after AI inference. */data[dst]=((source[src]*a+255*(1-a))/255);
      data[plane+dst]=((source[src+1]*a+255*(1-a))/255);
      data[plane*2+dst]=((source[src+2]*a+255*(1-a))/255);
    }
  }
  return data;
}
function tileStarts(length){
  const starts=[0];
  while(starts[starts.length-1]+UPSCALE_TILE<length)starts.push(starts[starts.length-1]+UPSCALE_STEP);
  return starts;
}
async function runAIUHD(bitmap){
  const maxInputEdge=960,sourceLong=Math.max(bitmap.width,bitmap.height),scale=Math.min(1,maxInputEdge/sourceLong),inputW=Math.max(1,Math.round(bitmap.width*scale)),inputH=Math.max(1,Math.round(bitmap.height*scale));
  const inputCanvas=document.createElement('canvas');
  inputCanvas.width=inputW;
  inputCanvas.height=inputH;
  const ictx=inputCanvas.getContext('2d',{
    willReadFrequently:true
  }
  );
  ictx.imageSmoothingEnabled=true;
  ictx.imageSmoothingQuality='high';
  ictx.drawImage(bitmap,0,0,inputW,inputH);
  const pixels=ictx.getImageData(0,0,inputW,inputH).data;
  const outW=inputW*4,outH=inputH*4;
  const modelCanvas=document.createElement('canvas');
  modelCanvas.width=outW;
  modelCanvas.height=outH;
  const outCtx=modelCanvas.getContext('2d');
  if(!outCtx)throw new Error('Could not allocate the AI output canvas.');
  const xStarts=tileStarts(inputW),yStarts=tileStarts(inputH),totalTiles=xStarts.length*yStarts.length;
  let providerLabel='';
  setUpProgress(8,'Preparing AI upscaler…','The image is resized into overlapping tiles to keep memory usage controlled.');
  const ready=await ensureUpscaleSession(f=>setUpProgress(18+f*20,'Downloading Real-ESRGAN AI model…',`Model download ${(f*100).toFixed(0)}% complete.`));
  providerLabel=ready.provider;
  let completed=0;
  for(let yi=0;yi<yStarts.length;yi++){
    for(let xi=0;xi<xStarts.length;xi++){
      const x=xStarts[xi],y=yStarts[yi],trimL=xi>0?UPSCALE_OVERLAP:0,trimT=yi>0?UPSCALE_OVERLAP:0,trimR=xi<xStarts.length-1?UPSCALE_OVERLAP:0,trimB=yi<yStarts.length-1?UPSCALE_OVERLAP:0;
      const validW=Math.min(UPSCALE_TILE,inputW-x)-trimL-trimR,validH=Math.min(UPSCALE_TILE,inputH-y)-trimT-trimB;
      if(validW<=0||validH<=0)continue;
      const inputData=makeTileTensorData(pixels,inputW,inputH,x,y);
      const tensor=new upOrt.Tensor('float32',inputData,[1,3,UPSCALE_TILE,UPSCALE_TILE]);
      let result;
      try{
        result=await upModelSession.run({
          [upModelSession.inputNames[0]]:tensor
        }
        );
      }
      catch(runError){
        if(upModelProvider!=='WebGPU')throw runError;
        console.warn('WebGPU inference failed mid-run; retrying with CPU/WASM:',runError);
        try{
          await upModelSession.release();
        }
        catch(_){
        }
        upModelSession=await createUpscaleSession('wasm');
        upModelProvider='CPU / WASM';
        providerLabel=upModelProvider;
        result=await upModelSession.run({
          [upModelSession.inputNames[0]]:tensor
        }
        );
      }
      finally{
        tensor.dispose?.();
      }
      const output=result[upModelSession.outputNames[0]]?.data;
      if(!output||output.length!==3*1536*1536){
        for(const value of Object.values(result))value.dispose?.();
        throw new Error('The AI model returned an unexpected output size. Please refresh and retry.');
      }
      const outputSide=1536,cropX=trimL*4,cropY=trimT*4,copyW=validW*4,copyH=validH*4,imageData=outCtx.createImageData(copyW,copyH);
      const dst=imageData.data,plane=outputSide*outputSide;
      for(let py=0;py<copyH;py++){
        const sourceRow=(cropY+py)*outputSide;
        for(let px=0;px<copyW;px++){
          const si=sourceRow+cropX+px,di=(py*copyW+px)*4;
          dst[di]=Math.max(0,Math.min(255,Math.round(output[si]*255)));
          dst[di+1]=Math.max(0,Math.min(255,Math.round(output[plane+si]*255)));
          dst[di+2]=Math.max(0,Math.min(255,Math.round(output[plane*2+si]*255)));
          dst[di+3]=255;
        }
      }
      outCtx.putImageData(imageData,(x+trimL)*4,(y+trimT)*4);
      for(const value of Object.values(result))value.dispose?.();
      completed++;
      setUpProgress(40+(completed/totalTiles)*45,`AI UHD processing tile ${completed} of ${totalTiles}…`,`Running Real-ESRGAN on ${providerLabel}. Your image remains on this device.`);
      await new Promise(resolve=>requestAnimationFrame(resolve));
    }
  }
  const finalDims=target4KSize(bitmap.width,bitmap.height);
  let finalCanvas=modelCanvas;
  if(modelCanvas.width!==finalDims.width||modelCanvas.height!==finalDims.height){
    finalCanvas=document.createElement('canvas');
    finalCanvas.width=finalDims.width;
    finalCanvas.height=finalDims.height;
    const fctx=finalCanvas.getContext('2d');
    fctx.imageSmoothingEnabled=true;
    fctx.imageSmoothingQuality='high';
    fctx.drawImage(modelCanvas,0,0,finalDims.width,finalDims.height);
  }
  /* Preserve PNG transparency by scaling the source alpha channel separately. */if(bitmap.width&&bitmap.height){
    const alphaCanvas=document.createElement('canvas');
    alphaCanvas.width=finalDims.width;
    alphaCanvas.height=finalDims.height;
    const actx=alphaCanvas.getContext('2d',{
      willReadFrequently:true
    }
    );
    actx.imageSmoothingEnabled=true;
    actx.imageSmoothingQuality='high';
    actx.drawImage(bitmap,0,0,finalDims.width,finalDims.height);
    const alpha=actx.getImageData(0,0,finalDims.width,finalDims.height).data;
    const fctx=finalCanvas.getContext('2d',{
      willReadFrequently:true
    }
    );
    const frame=fctx.getImageData(0,0,finalDims.width,finalDims.height);
    for(let i=0,j=3;i<alpha.length;i+=4,j+=4)frame.data[j]=alpha[i+3];
    fctx.putImageData(frame,0,0);
  }
  setUpProgress(92,'Encoding the final 4K AI image…','Saving the enhanced image as a lossless PNG.');
  const blob=await upCanvasBlob(finalCanvas);
  return {
    blob,width:finalDims.width,height:finalDims.height,provider:providerLabel
  }
  ;
}
upProcess.addEventListener('click',async()=>{
  if(!upFile||upBusy)return;clearUpError();clearUpResult();setVisible($('upProgress'),true);$('upProgress').hidden=false;setUpscaleBusy(true);let bitmap=null;const started=performance.now();try{
    bitmap=await createImageBitmap(upFile,{
      imageOrientation:'from-image'
    }
    );if(!bitmap.width||!bitmap.height)throw new Error('The selected image has invalid dimensions.');setUpProgress(5,'Starting AI UHD…','Target output: 3,840 pixels on the longest side, with the aspect ratio preserved.');const output=await runAIUHD(bitmap);if(!(output.blob instanceof Blob)||!output.blob.size)throw new Error('The upscaler did not create a valid output image.');upResultBlob=output.blob;upResultUrl=URL.createObjectURL(output.blob);$('upBefore').src=upSourceUrl;$('upAfter').src=upResultUrl;$('upAfterLabel').textContent='AI UHD · 4K PNG';$('upSpec').innerHTML='';const specItems=[`${output.width.toLocaleString()} × ${output.height.toLocaleString()} px`,'PNG · Lossless','Real-ESRGAN AI',output.provider];for(const label of specItems){
      const span=document.createElement('span');span.textContent=label;$('upSpec').appendChild(span);
    }
    $('upOutputDetails').textContent=`Original: ${bitmap.width.toLocaleString()} × ${bitmap.height.toLocaleString()} px · Output: ${output.width.toLocaleString()} × ${output.height.toLocaleString()} px · ${formatBytes(output.blob.size)} · ${(performance.now()-started)/1000<0.1?'':((performance.now()-started)/1000).toFixed(1)+' seconds'}`;setVisible($('upResult'),true);setUpProgress(100,'4K image ready!','Your upscaled PNG is ready to preview and download.');$('upResult').scrollIntoView({
      behavior:'smooth',block:'start'
    }
    );
  }
  catch(error){
    console.error('Studio AI upscaler error:',error);upError(`Could not upscale this image. ${error?.message||String(error)} Try Chrome or Edge, check your internet connection, and make sure your device has enough free memory.`);$('upProgress').hidden=true;
  }
  finally{
    closeUpBitmap(bitmap);setUpscaleBusy(false);
  }
}
);
$('upDownload').addEventListener('click',()=>{
  if(!upResultBlob||!upResultUrl||!upFile)return;const a=document.createElement('a');a.href=upResultUrl;a.download=`${safeBaseName(upFile.name)}-AI-UHD-4K.png`;document.body.appendChild(a);a.click();a.remove();
}
);
// ---------------- IMAGE SIZE DECREASER ----------------
const sizeInput=$('sizeInput'),sizeDrop=$('sizeDrop'),sizeChoose=$('sizeChoose'),sizeSelected=$('sizeSelected'),sizeThumb=$('sizeThumb'),sizeName=$('sizeName'),sizeDetails=$('sizeDetails'),sizeControls=$('sizeControls'),sizeProcess=$('sizeProcess');
let sizeFile=null,sizeSourceUrl=null,sizeResultUrl=null,sizeResultBlob=null,sizeBusy=false,sizeOutputName='';
const SIZE_MAX_INPUT=40*1024*1024,SIZE_MIN_QUALITY=.45,SIZE_MAX_QUALITY=.96,SIZE_QUALITY_STEPS=9,SIZE_SCALE_STEPS=7;
function sizeError(message){
  $('sizeError').textContent=message;
  setVisible($('sizeError'),true)
}
function clearSizeError(){
  $('sizeError').textContent='';
  setVisible($('sizeError'),false)
}
function setSizeProgress(percent,label,hint){
  const n=Math.max(0,Math.min(100,Math.round(percent)));
  $('sizeProgressFill').style.width=n+'%';
  $('sizeProgressPct').textContent=n+'%';
  $('sizeProgressLabel').textContent=label;
  if(hint)$('sizeProgressHint').textContent=hint;
}
function clearSizeResult(){
  sizeResultBlob=null;
  sizeOutputName='';
  if(sizeResultUrl)URL.revokeObjectURL(sizeResultUrl);
  sizeResultUrl=null;
  $('sizeBefore').removeAttribute('src');
  $('sizeAfter').removeAttribute('src');
  $('sizeSpec').innerHTML='';
  $('sizeOutputDetails').textContent='';
  setVisible($('sizeResult'),false);
}
function resetSizeTool(){
  if(sizeBusy)return;
  sizeFile=null;
  clearSizeResult();
  if(sizeSourceUrl)URL.revokeObjectURL(sizeSourceUrl);
  sizeSourceUrl=null;
  sizeThumb.removeAttribute('src');
  setVisible(sizeSelected,false);
  setVisible(sizeDrop,true);
  sizeControls.hidden=true;
  $('sizeProgress').hidden=true;
  clearSizeError();
  sizeInput.value='';
}
function pickSizeImage(file){
  if(sizeBusy||!file)return;
  clearSizeError();
  if(!['image/jpeg','image/png','image/webp'].includes(file.type)){
    sizeError('Please choose a JPG, PNG or WEBP image.');
    return;
  }
  if(file.size>SIZE_MAX_INPUT){
    sizeError('This image is larger than 40 MB. Please choose a smaller image.');
    return;
  }
  clearSizeResult();
  if(sizeSourceUrl)URL.revokeObjectURL(sizeSourceUrl);
  sizeFile=file;
  sizeSourceUrl=URL.createObjectURL(file);
  sizeThumb.src=sizeSourceUrl;
  sizeName.textContent=file.name;
  sizeDetails.textContent=`${formatBytes(file.size)} · reading dimensions…`;
  setVisible(sizeDrop,false);
  setVisible(sizeSelected,true);
  sizeControls.hidden=false;
  $('sizeProgress').hidden=true;
  sizeProcess.disabled=false;
  sizeInput.value='';
  sizeThumb.onload=()=>{
    sizeDetails.textContent=`${sizeThumb.naturalWidth.toLocaleString()} × ${sizeThumb.naturalHeight.toLocaleString()} px · ${formatBytes(file.size)}`;
  }
  ;
  sizeThumb.onerror=()=>sizeError('The selected image could not be opened. Please try another image.');
}
function setSizeBusy(busy){
  sizeBusy=busy;
  sizeProcess.disabled=busy;
  sizeChoose.disabled=busy;
  $('sizeRemove').disabled=busy;
  $('sizeAgain').disabled=busy;
  $('sizeTarget').disabled=busy;
  $('sizeUnit').disabled=busy;
  sizeProcess.innerHTML=busy?'<span class="spinner" aria-hidden="true"></span> Compressing image…':'✦ Decrease image size';
}
function targetBytesFromControls(){
  const raw=Number($('sizeTarget').value);
  if(!Number.isFinite(raw)||raw<=0)throw new Error('Enter a target size greater than zero.');
  const unit=$('sizeUnit').value;
  const bytes=raw*(unit==='MB'?1024*1024:1024);
  if(bytes<1024)throw new Error('Please set a target of at least 1 KB.');
  if(bytes>100*1024*1024)throw new Error('The target size cannot exceed 100 MB.');
  return {
    bytes,raw,unit
  }
  ;
}
function getOriginalImageMime(file){
  const mime=(file.type||'').toLowerCase();
  if(mime==='image/jpeg'||mime==='image/png'||mime==='image/webp')return mime;
  const ext=(file.name.split('.').pop()||'').toLowerCase();
  if(ext==='jpg'||ext==='jpeg')return 'image/jpeg';
  if(ext==='png')return 'image/png';
  if(ext==='webp')return 'image/webp';
  throw new Error('The original image format could not be identified. Please upload a JPG, PNG or WEBP image.');
}
function imageFormatName(mime){
  return mime==='image/jpeg'?'JPG':mime==='image/png'?'PNG':mime==='image/webp'?'WEBP':'IMAGE';
}
function imageFormatExtension(mime){
  return mime==='image/jpeg'?'jpg':mime==='image/png'?'png':mime==='image/webp'?'webp':'img';
}
function canvasToOriginalFormat(canvas,mimeType,quality){
  return new Promise((resolve,reject)=>canvas.toBlob(blob=>{
    if(!blob)return reject(new Error('Your browser could not encode this image. Try the latest Chrome or Edge.'));
    if(blob.type!==mimeType)return reject(new Error(`This browser could not export ${imageFormatName(mimeType)} format. Please use the latest Chrome or Edge.`));
    resolve(blob);
  },mimeType,quality));
}
function getSizeCanvas(bitmap,width,height){
  const canvas=document.createElement('canvas');
  canvas.width=width;
  canvas.height=height;
  const ctx=canvas.getContext('2d');
  if(!ctx)throw new Error('Could not create an image canvas.');
  ctx.imageSmoothingEnabled=true;
  ctx.imageSmoothingQuality='high';
  ctx.drawImage(bitmap,0,0,width,height);
  return canvas;
}
async function encodeAtQuality(canvas,quality,mimeType){
  // PNG is lossless; the quality argument is ignored by the browser for PNG.
  return await canvasToOriginalFormat(canvas,mimeType,quality);
}
async function findBestQuality(canvas,targetBytes,progressStart,progressEnd,mimeType){
  // PNG cannot be made smaller by lowering an encoder quality slider.
  if(mimeType==='image/png'){
    const blob=await encodeAtQuality(canvas,1,mimeType);
    return blob.size<=targetBytes?{blob,quality:null}:null;
  }
  let low=SIZE_MIN_QUALITY,high=SIZE_MAX_QUALITY;
  let best=await encodeAtQuality(canvas,low,mimeType);
  if(best.size>targetBytes)return null;
  let top=await encodeAtQuality(canvas,high,mimeType);
  if(top.size<=targetBytes)return {blob:top,quality:high};
  for(let i=0;i<SIZE_QUALITY_STEPS;i++){
    const mid=(low+high)/2;
    const blob=await encodeAtQuality(canvas,mid,mimeType);
    if(blob.size<=targetBytes){low=mid;best=blob}else high=mid;
    setSizeProgress(
      progressStart+(progressEnd-progressStart)*(i+1)/SIZE_QUALITY_STEPS,
      'Finding the best image quality…',
      `Testing ${imageFormatName(mimeType)} quality ${(mid*100).toFixed(0)}%. The highest setting that fits your target will be selected.`
    );
    await new Promise(resolve=>setTimeout(resolve,0));
  }
  return {blob:best,quality:low};
}
async function compressToTarget(bitmap,targetBytes,mimeType){
  const originalW=bitmap.width,originalH=bitmap.height;
  const isLossless=mimeType==='image/png';
  let canvas=getSizeCanvas(bitmap,originalW,originalH);
  setSizeProgress(12,'Checking original image size…','The tool first tries to meet your target while preserving the original dimensions and file format.');
  const originalHigh=await encodeAtQuality(canvas,isLossless?1:SIZE_MAX_QUALITY,mimeType);
  if(originalHigh.size<=targetBytes){
    return {blob:originalHigh,width:originalW,height:originalH,quality:isLossless?null:SIZE_MAX_QUALITY,resized:false,alreadySmaller:false};
  }
  if(!isLossless){
    const originalLow=await encodeAtQuality(canvas,SIZE_MIN_QUALITY,mimeType);
    if(originalLow.size<=targetBytes){
      const best=await findBestQuality(canvas,targetBytes,20,62,mimeType);
      return {blob:best.blob,width:originalW,height:originalH,quality:best.quality,resized:false,alreadySmaller:false};
    }
  }
  setSizeProgress(24,'Optimizing image dimensions…',isLossless
    ?'PNG is lossless, so the tool will preserve its format and reduce dimensions only as much as needed.'
    :'The target is too small for quality adjustment alone. The tool will now find the largest dimensions that fit.');
  let failScale=1,fitScale=0,fitCanvas=null,fitBlob=null,scale=.9;
  const minimumQuality=isLossless?1:SIZE_MIN_QUALITY;
  for(let attempt=0;attempt<24;attempt++){
    const w=Math.max(1,Math.round(originalW*scale));
    const h=Math.max(1,Math.round(originalH*scale));
    canvas=getSizeCanvas(bitmap,w,h);
    const lowBlob=await encodeAtQuality(canvas,minimumQuality,mimeType);
    setSizeProgress(
      25+Math.min(1,attempt/24)*25,
      'Reducing image dimensions only as needed…',
      `Checking ${w.toLocaleString()} × ${h.toLocaleString()} pixels in ${imageFormatName(mimeType)} format.`
    );
    if(lowBlob.size<=targetBytes){fitScale=scale;fitCanvas=canvas;fitBlob=lowBlob;break;}
    failScale=scale;
    scale*=.78;
    await new Promise(resolve=>setTimeout(resolve,0));
  }
  if(!fitCanvas||!fitBlob){
    throw new Error(`This target is too small to achieve in ${imageFormatName(mimeType)} format while keeping a usable image. Increase the target size and try again.`);
  }
  // Find the largest image dimensions that still fit the requested size.
  let lower=fitScale,upper=failScale;
  for(let i=0;i<SIZE_SCALE_STEPS;i++){
    const mid=(lower+upper)/2;
    const w=Math.max(1,Math.round(originalW*mid));
    const h=Math.max(1,Math.round(originalH*mid));
    const candidate=getSizeCanvas(bitmap,w,h);
    const blob=await encodeAtQuality(candidate,minimumQuality,mimeType);
    if(blob.size<=targetBytes){lower=mid;fitCanvas=candidate;fitBlob=blob}else upper=mid;
    setSizeProgress(
      51+(i+1)/SIZE_SCALE_STEPS*19,
      'Fine-tuning output dimensions…',
      'Keeping the largest possible image dimensions while preserving the original file format.'
    );
    await new Promise(resolve=>setTimeout(resolve,0));
  }
  if(isLossless){
    return {blob:fitBlob,width:fitCanvas.width,height:fitCanvas.height,quality:null,resized:true,alreadySmaller:false};
  }
  const best=await findBestQuality(fitCanvas,targetBytes,72,94,mimeType);
  if(!best)throw new Error('Could not fit this image into the requested size. Try a larger target.');
  return {blob:best.blob,width:fitCanvas.width,height:fitCanvas.height,quality:best.quality,resized:true,alreadySmaller:false};
}
sizeChoose.addEventListener('click',e=>{
  e.stopPropagation();if(!sizeBusy)sizeInput.click();
}
);
sizeDrop.addEventListener('click',()=>{
  if(!sizeBusy)sizeInput.click();
}
);
sizeDrop.addEventListener('keydown',e=>{
  if((e.key==='Enter'||e.key===' ')&&!sizeBusy){
    e.preventDefault();sizeInput.click();
  }
}
);
sizeInput.addEventListener('change',e=>pickSizeImage(e.target.files?.[0]));
$('sizeRemove').addEventListener('click',resetSizeTool);
$('sizeAgain').addEventListener('click',resetSizeTool);
['dragenter','dragover'].forEach(t=>sizeDrop.addEventListener(t,e=>{
  e.preventDefault();e.stopPropagation();if(!sizeBusy)sizeDrop.classList.add('dragover');
}
));
['dragleave','drop'].forEach(t=>sizeDrop.addEventListener(t,e=>{
  e.preventDefault();e.stopPropagation();sizeDrop.classList.remove('dragover');
}
));
sizeDrop.addEventListener('drop',e=>{
  if(!sizeBusy&&e.dataTransfer?.files?.[0])pickSizeImage(e.dataTransfer.files[0]);
}
);
sizeProcess.addEventListener('click',async()=>{
  if(!sizeFile||sizeBusy)return;
  clearSizeError();clearSizeResult();let bitmap=null;
  try{
    const target=targetBytesFromControls();
    const outputMime=getOriginalImageMime(sizeFile);
    setSizeBusy(true);$('sizeProgress').hidden=false;
    setSizeProgress(4,'Preparing your image…',`The image will stay in its original ${imageFormatName(outputMime)} format. Processing happens locally in your browser.`);
    bitmap=await createImageBitmap(sizeFile,{imageOrientation:'from-image'});
    if(!bitmap.width||!bitmap.height)throw new Error('The selected image has invalid dimensions.');
    let output;
    if(sizeFile.size<=target.bytes){
      output={blob:sizeFile,width:bitmap.width,height:bitmap.height,quality:null,resized:false,alreadySmaller:true};
      setSizeProgress(96,'Original image already fits…','The source file is already smaller than your requested maximum. Keeping the original file and quality.');
    }else{
      output=await compressToTarget(bitmap,target.bytes,outputMime);
    }
    sizeResultBlob=output.blob;sizeResultUrl=URL.createObjectURL(output.blob);
    const actualMime=output.blob.type||outputMime;
    const ext=imageFormatExtension(outputMime);
    sizeOutputName=`${safeBaseName(sizeFile.name)}-compressed.${ext}`;
    $('sizeBefore').src=sizeSourceUrl;$('sizeAfter').src=sizeResultUrl;
    $('sizeAfterLabel').textContent=output.alreadySmaller?'ALREADY WITHIN TARGET':`AFTER · ${imageFormatName(outputMime)}`;
    $('sizeSpec').innerHTML='';
    const saved=Math.max(0,(1-output.blob.size/sizeFile.size)*100);
    const qualityText=output.alreadySmaller?'Original quality kept':outputMime==='image/png'?'PNG · Lossless':`Quality ${(output.quality*100).toFixed(0)}%`;
    const spec=[
      `${formatBytes(sizeFile.size)} original`,
      `${formatBytes(output.blob.size)} output`,
      `${output.width.toLocaleString()} × ${output.height.toLocaleString()} px`,
      imageFormatName(outputMime)+' · same format',
      qualityText,
      output.resized?'Dimensions reduced':'Dimensions preserved'
    ];
    for(const label of spec){const span=document.createElement('span');span.textContent=label;$('sizeSpec').appendChild(span);}
    $('sizeOutputDetails').textContent=output.alreadySmaller
      ?`Your original ${imageFormatName(outputMime)} image was already under the ${target.raw} ${target.unit} maximum. The original file and quality were preserved.`
      :`Reduced from ${formatBytes(sizeFile.size)} to ${formatBytes(output.blob.size)} (${saved.toFixed(1)}% smaller). Requested maximum: ${target.raw} ${target.unit}. Original format preserved: ${imageFormatName(outputMime)}. ${output.blob.size<=target.bytes?'Target achieved.':'Target not reached; the closest safe result is shown.'}`;
    setVisible($('sizeResult'),true);
    setSizeProgress(100,output.alreadySmaller?'No compression needed — original preserved':'Image size reduced successfully!',output.alreadySmaller
      ?'Your original image is already within your target.'
      :`Output is ${formatBytes(output.blob.size)} in ${imageFormatName(outputMime)} format. The best available quality was selected within the target.`);
    $('sizeResult').scrollIntoView({behavior:'smooth',block:'start'});
  }catch(error){
    console.error('Image size reduction failed:',error);
    sizeError(`Could not reduce the image size. ${error?.message||String(error)}`);
    $('sizeProgress').hidden=true;
  }finally{
    try{bitmap?.close?.();}catch(_){}
    setSizeBusy(false);
  }
});
$('sizeDownload').addEventListener('click',()=>{
  if(!sizeResultBlob||!sizeResultUrl)return;const a=document.createElement('a');a.href=sizeResultUrl;a.download=sizeOutputName||'compressed-image';document.body.appendChild(a);a.click();a.remove();
}
);
// ---------------- AUDIO SEPARATOR + SYNCHRONIZED MIXER ----------------
const audioInput=$('audioInput'),audioDrop=$('audioDrop'),audioChoose=$('audioChoose');
let audioFile=null,audioUrl=null,stemUrls=[],outputUrls=[],audioContext=null,decodedTracks=[],sourceNodes=[],gainNodes=[],isPlaying=false,playStartAt=0,playStartOffset=0,pausedAt=0,fullDuration=0,rafId=0,hoverFraction=null,animationLastUpdate=0;
const fmt=n=>n<1048576?(n/1024).toFixed(1)+' KB':(n/1048576).toFixed(2)+' MB';
const timeFmt=v=>{
  const s=Math.max(0,Math.floor(v||0));
  return String(Math.floor(s/60)).padStart(2,'0')+':'+String(s%60).padStart(2,'0')
}
;
function audioErr(message){
  $('audioError').textContent=message;
  $('audioError').classList.add('visible')
}
function clearAudioErr(){
  $('audioError').textContent='';
  $('audioError').classList.remove('visible')
}
function setAudioProgress(percent,title,hint){
  const n=Math.max(0,Math.min(100,Math.round(percent)));
  $('audioProgressFill').style.width=n+'%';
  $('audioProgressPct').textContent=n+'%';
  $('audioProgressLabel').textContent=title;
  if(hint)$('audioProgressHint').textContent=hint;
}
function currentPosition(){
  if(!isPlaying||!audioContext)return pausedAt;
  const now=audioContext.currentTime;
  if(now<playStartAt)return playStartOffset;
  return Math.min(fullDuration,playStartOffset+now-playStartAt)
}
function updatePlaybackCursors(){
  const pct=(fullDuration?Math.max(0,Math.min(1,currentPosition()/fullDuration)):0)*100;
  document.querySelectorAll('.wave-wrap').forEach(w=>{
    const c=w.querySelector('.wave-cursor');if(c)c.style.left=pct+'%';
  }
  );
}
function updateHoverCursors(fraction,show=true){
  const pct=Math.max(0,Math.min(1,fraction))*100,time=timeFmt(pct/100*fullDuration);
  document.querySelectorAll('.wave-wrap').forEach(w=>{
    const c=w.querySelector('.wave-hover-cursor'),tip=w.querySelector('.wave-hover-time');if(c)c.style.left=pct+'%';if(tip){
      tip.textContent=time;tip.style.left=Math.max(1,Math.min(90,pct))+'%';
    }
    w.classList.toggle('is-hovering',Boolean(show));
  }
  );
}
function updateTransport(){
  const pos=currentPosition();
  $('masterCurrent').textContent=timeFmt(pos);
  $('masterDuration').textContent=timeFmt(fullDuration);
  $('masterSeek').value=String(fullDuration?Math.round(pos/fullDuration*1000):0);
  updatePlaybackCursors();
  if(hoverFraction===null)updateHoverCursors(fullDuration?pos/fullDuration:0,false);
}
function stopSources(){
  for(const source of sourceNodes){
    try{
      source.stop()
    }
    catch(_){
    }
    try{
      source.disconnect()
    }
    catch(_){
    }
  }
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
  gainNodes.forEach(n=>{
    try{
      n.disconnect()
    }
    catch(_){
    }
  }
  );
  gainNodes=decodedTracks.map(t=>{
    const g=audioContext.createGain();g.gain.value=t.volume;g.connect(audioContext.destination);return g;
  }
  );
  const startAt=audioContext.currentTime+.045;
  sourceNodes=decodedTracks.map((track,index)=>{
    const source=audioContext.createBufferSource();source.buffer=track.buffer;source.connect(gainNodes[index]);if(startOffset<track.buffer.duration)source.start(startAt,startOffset);return source;
  }
  );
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
  else await startPlayback(pausedAt)
}
async function seekAndPlay(seconds){
  const target=Math.max(0,Math.min(fullDuration,seconds));
  if(isPlaying)stopPlayback(false);
  pausedAt=target;
  hoverFraction=null;
  updateHoverCursors(fullDuration?target/fullDuration:0,false);
  updatePlaybackCursors();
  updateTransport();
  await startPlayback(target)
}
$('masterPlay').addEventListener('click',()=>togglePlayback().catch(e=>{
  console.error(e);audioErr('Playback could not start. Try refreshing the page and using the latest Chrome or Edge.')
}
));
let masterSeekWasPlaying=false;
function beginMasterSeek(){
  masterSeekWasPlaying=isPlaying;
  if(isPlaying)stopPlayback(true)
}
$('masterSeek').addEventListener('pointerdown',beginMasterSeek);
$('masterSeek').addEventListener('keydown',beginMasterSeek);
$('masterSeek').addEventListener('input',()=>{
  const target=Number($('masterSeek').value)/1000*fullDuration;pausedAt=target;updatePlaybackCursors();updateHoverCursors(fullDuration?target/fullDuration:0,false);$('masterCurrent').textContent=timeFmt(target)
}
);
$('masterSeek').addEventListener('change',()=>{
  const target=Number($('masterSeek').value)/1000*fullDuration;pausedAt=target;updateTransport();if(masterSeekWasPlaying)startPlayback(target).catch(console.error);masterSeekWasPlaying=false;
}
);
function setFader(index,fraction){
  const level=Math.max(0,Math.min(1,fraction)),track=decodedTracks[index];
  if(!track)return;
  track.volume=level;
  const f=document.querySelector(`[data-fader="${index}"]`);
  if(f){
    const pct=level*100;
    f.querySelector('.fader-fill').style.height=pct+'%';
    f.querySelector('.fader-knob').style.bottom=pct+'%';
    f.setAttribute('aria-valuenow',String(Math.round(pct)));
    f.setAttribute('aria-valuetext',Math.round(pct)+' percent');
    f.parentElement.querySelector('.volume-readout').textContent=Math.round(pct)+'%';
  }
  if(gainNodes[index]&&audioContext)gainNodes[index].gain.setTargetAtTime(level,audioContext.currentTime,.012);
}
function attachFader(fader,index){
  const fraction=e=>{
    const r=fader.getBoundingClientRect();
    return Math.max(0,Math.min(1,1-(e.clientY-r.top)/r.height))
  }
  ;
  const apply=e=>setFader(index,fraction(e));
  fader.addEventListener('pointerdown',e=>{
    e.preventDefault();fader.setPointerCapture?.(e.pointerId);apply(e)
  }
  );
  fader.addEventListener('pointermove',e=>{
    if(e.buttons||e.pressure>0)apply(e)
  }
  );
  fader.addEventListener('keydown',e=>{
    let next=decodedTracks[index]?.volume??1;if(e.key==='ArrowUp'||e.key==='ArrowRight')next+=.05;else if(e.key==='ArrowDown'||e.key==='ArrowLeft')next-=.05;else if(e.key==='Home')next=0;else if(e.key==='End')next=1;else return;e.preventDefault();setFader(index,next)
  }
  );
}
function drawWave(canvas,buffer){
  const dpr=Math.max(1,window.devicePixelRatio||1),rect=canvas.getBoundingClientRect(),width=Math.max(300,Math.floor(rect.width)),height=Math.max(64,Math.floor(rect.height));
  canvas.width=Math.floor(width*dpr);
  canvas.height=Math.floor(height*dpr);
  const ctx=canvas.getContext('2d');
  ctx.setTransform(dpr,0,0,dpr,0,0);
  ctx.clearRect(0,0,width,height);
  const channels=Array.from({
    length:buffer.numberOfChannels
  }
  ,(_,i)=>buffer.getChannelData(i)),bars=Math.max(90,Math.floor(width/2.35)),samples=Math.max(1,Math.floor(buffer.length/bars)),peaks=new Float32Array(bars);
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
  const scale=peakMax>0?.9/peakMax:1,center=height/2,step=width/bars,gradient=ctx.createLinearGradient(0,0,0,height);
  if(canvas.dataset.trackType==='music'){
    gradient.addColorStop(0,'#69ffab');
    gradient.addColorStop(1,'#29d878')
  }
  else{
    gradient.addColorStop(0,'#b5a8ff');
    gradient.addColorStop(1,'#8872f1')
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
  fader.setAttribute('aria-valuemax','100');
  fader.setAttribute('aria-valuenow','100');
  fader.innerHTML='<div class="fader-rail"><div class="fader-fill" style="height:100%"></div><div class="fader-knob" style="bottom:100%"></div></div>';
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
  const hoverCursor=document.createElement('div');
  hoverCursor.className='wave-hover-cursor';
  const tip=document.createElement('div');
  tip.className='wave-hover-time';
  wrap.append(canvas,cursor,hoverCursor,tip);
  const fraction=e=>{
    const r=wrap.getBoundingClientRect();
    return Math.max(0,Math.min(1,(e.clientX-r.left)/r.width))
  }
  ;
  const preview=e=>{
    const f=fraction(e);
    hoverFraction=f;
    updateHoverCursors(f,true);
    document.querySelectorAll('.wave-wrap').forEach(w=>w.setAttribute('aria-valuenow',String(Math.round(f*fullDuration))))
  }
  ;
  wrap.addEventListener('pointermove',e=>{
    preview(e);if(e.buttons&&wrap.dataset.scrubbing==='1'){
      pausedAt=fraction(e)*fullDuration;updateTransport()
    }
  }
  );
  wrap.addEventListener('pointerdown',e=>{
    if(e.button!==0)return;e.preventDefault();wrap.setPointerCapture?.(e.pointerId);wrap.dataset.scrubbing='1';const f=fraction(e);hoverFraction=f;pausedAt=f*fullDuration;if(isPlaying)stopPlayback(false);updateHoverCursors(f,true);updateTransport()
  }
  );
  wrap.addEventListener('pointerup',e=>{
    if(wrap.dataset.scrubbing!=='1')return;delete wrap.dataset.scrubbing;seekAndPlay(fraction(e)*fullDuration).catch(err=>{
      console.error(err);audioErr('Could not seek the synchronized tracks. Please try again.')
    }
    )
  }
  );
  wrap.addEventListener('pointercancel',()=>{
    delete wrap.dataset.scrubbing
  }
  );
  wrap.addEventListener('pointerleave',()=>{
    if(hoverFraction!==null&&!document.querySelector('.wave-wrap[data-scrubbing="1"]')){
      hoverFraction=null;updateHoverCursors(fullDuration?currentPosition()/fullDuration:0,false);updatePlaybackCursors()
    }
  }
  );
  wrap.addEventListener('keydown',e=>{
    if(e.key==='ArrowLeft'||e.key==='ArrowRight'){
      e.preventDefault();seekAndPlay(pausedAt+(e.key==='ArrowRight'?(e.shiftKey?10:2):-(e.shiftKey?10:2))).catch(console.error)
    }
    else if(e.key==='Home'){
      e.preventDefault();seekAndPlay(0).catch(console.error)
    }
    else if(e.key==='End'){
      e.preventDefault();seekAndPlay(fullDuration).catch(console.error)
    }
  }
  );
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
  if(audioContext){
    audioContext.close().catch(()=>{
    }
    );
    audioContext=null;
  }
  $('trackList').innerHTML='';
  $('masterCurrent').textContent='00:00';
  $('masterDuration').textContent='00:00';
  $('masterSeek').value='0';
}
function resetAudio(){
  clearPlaybackResources();
  stemUrls.forEach(u=>URL.revokeObjectURL(u));
  outputUrls.forEach(u=>URL.revokeObjectURL(u));
  stemUrls=[];
  outputUrls=[];
  if(audioUrl)URL.revokeObjectURL(audioUrl);
  audioUrl=null;
  audioFile=null;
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
audioChoose.addEventListener('click',e=>{
  e.stopPropagation();audioInput.click()
}
);
audioDrop.addEventListener('click',()=>audioInput.click());
audioDrop.addEventListener('keydown',e=>{
  if(e.key==='Enter'||e.key===' '){
    e.preventDefault();audioInput.click()
  }
}
);
audioInput.addEventListener('change',e=>pickAudio(e.target.files?.[0]));
$('audioRemove').addEventListener('click',resetAudio);
['dragenter','dragover'].forEach(t=>audioDrop.addEventListener(t,e=>{
  e.preventDefault();audioDrop.classList.add('dragover')
}
));
['dragleave','drop'].forEach(t=>audioDrop.addEventListener(t,e=>{
  e.preventDefault();audioDrop.classList.remove('dragover')
}
));
audioDrop.addEventListener('drop',e=>pickAudio(e.dataTransfer.files?.[0]));
$('audioIsolate').addEventListener('click',async()=>{
  if(!audioFile)return;clearAudioErr();if(document.querySelector('input[name="audioMode"]:checked')?.value==='four'){
    audioErr('Four-stem mode is not enabled in this build. The current browser AI engine provides two-stem vocals/instrumental separation.');return;
  }
  const button=$('audioIsolate');button.disabled=true;$('audioProgress').hidden=false;$('audioResults').hidden=true;clearPlaybackResources();stemUrls.forEach(u=>URL.revokeObjectURL(u));outputUrls.forEach(u=>URL.revokeObjectURL(u));stemUrls=[];outputUrls=[];const started=performance.now();try{
    setAudioProgress(5,'Loading audio AI engine…','The first run downloads and caches the separation model. Keep this tab open.');const lib=await import('https://esm.sh/web-audio-separation@0.1.0?bundle');if(!lib.createSeparator)throw new Error('Audio AI library did not initialize.');setAudioProgress(18,'Preparing Kim Vocal 2 separation model…','Loading the vocal-focused AI model. First download is about 67 MB; it can be cached by the browser afterwards.');const separator=lib.createSeparator('Kim_Vocal_2',{
      mdx:{
        executionProviders:['webgpu','wasm']
      }
    }
    );await separator.loadModel();setAudioProgress(55,'AI is separating vocals and music…','Processing time depends on song length and your device.');const urls=await separator.separate(audioUrl);if(!urls||urls.length<2)throw new Error('The AI did not return both separated tracks.');stemUrls.push(...urls);setAudioProgress(83,'Preparing synchronized waveforms…','Decoding the two stems and building their shared playback controls.');
     // Kim_Vocal_2's primary stem is Vocals. The separator returns SECONDARY first, PRIMARY second.
     // Therefore urls[0] is Instrumental/Music (secondary residual), and urls[1] is Vocals (primary).
     // Keep the reference layout order: Music on top, Vocal below.
     const definitions=[{
      name:'Music',kind:'music',url:urls[0]
    }
    ,{
      name:'Vocal',kind:'vocal',url:urls[1]
    }
    ];
     audioContext=new(window.AudioContext||window.webkitAudioContext)();const baseName=(audioFile.name.replace(/\.[^.]+$/,'').replace(/[\\/:*?"<>|]+/g,'-').slice(0,80)||'audio');decodedTracks=[];for(let i=0;i<definitions.length;i++){
      const d=definitions[i],response=await fetch(d.url);if(!response.ok)throw new Error(`Could not read ${d.name} output.`);const blob=await response.blob(),buffer=await audioContext.decodeAudioData(await blob.arrayBuffer()),downloadUrl=URL.createObjectURL(blob);outputUrls.push(downloadUrl);decodedTracks.push({
        name:d.name,kind:d.kind,blob,buffer,downloadUrl,volume:1
      }
      );
    }
    fullDuration=Math.max(...decodedTracks.map(t=>t.buffer.duration));pausedAt=0;const list=$('trackList');list.innerHTML='';decodedTracks.forEach((track,index)=>list.appendChild(makeTrackCard(track,index,baseName)));$('audioResults').hidden=false;await new Promise(resolve=>requestAnimationFrame(()=>requestAnimationFrame(resolve)));document.querySelectorAll('.track-card canvas.wave').forEach((canvas,index)=>{
      if(decodedTracks[index])drawWave(canvas,decodedTracks[index].buffer)
    }
    );updateTransport();setAudioProgress(100,'Separation complete!',`Ready in ${((performance.now()-started)/1000).toFixed(1)} seconds. One shared Play/Pause control runs both stems in sync.`);$('audioResults').scrollIntoView({
      behavior:'smooth',block:'start'
    }
    );
  }
  catch(error){
    console.error('Audio separation failed:',error);audioErr('Audio separation failed: '+(error?.message||String(error))+' Try Chrome or Edge, check your internet connection, and use a shorter track if your device runs low on memory.');$('audioProgress').hidden=true;clearPlaybackResources();
  }
  finally{
    button.disabled=false;
  }
}
);
// Space toggles the single synchronized player, except while typing or using controls.
document.addEventListener('keydown',e=>{
  if(e.code!=='Space'||e.repeat||$('audioResults').hidden||!decodedTracks.length)return;const target=e.target,tag=target?.tagName?.toLowerCase();if(tag==='input'||tag==='textarea'||tag==='select'||tag==='button'||tag==='a'||target?.isContentEditable||target?.closest?.('.volume-fader'))return;e.preventDefault();togglePlayback().catch(err=>{
    console.error(err);audioErr('Playback could not start.')
  }
  );
}
);
window.addEventListener('resize',()=>{
  if($('audioResults').hidden||!decodedTracks.length)return;document.querySelectorAll('.track-card canvas.wave').forEach((canvas,index)=>{
    if(decodedTracks[index])drawWave(canvas,decodedTracks[index].buffer)
  }
  );
}
);
window.addEventListener('dragover',e=>e.preventDefault());
window.addEventListener('drop',e=>e.preventDefault());
window.addEventListener('beforeunload',()=>{
  stopPlayback(false);if(sourceUrl)URL.revokeObjectURL(sourceUrl);if(resultUrl)URL.revokeObjectURL(resultUrl);if(audioUrl)URL.revokeObjectURL(audioUrl);if(upSourceUrl)URL.revokeObjectURL(upSourceUrl);if(upResultUrl)URL.revokeObjectURL(upResultUrl);if(sizeSourceUrl)URL.revokeObjectURL(sizeSourceUrl);if(sizeResultUrl)URL.revokeObjectURL(sizeResultUrl);stemUrls.forEach(u=>URL.revokeObjectURL(u));outputUrls.forEach(u=>URL.revokeObjectURL(u));
}
);
if(location.hash==='#mp3-isolator')showPage('audioPage');
else if(location.hash==='#background-remover')showPage('bgPage');
else if(location.hash==='#image-upscaler')showPage('upscalePage');
else if(location.hash==='#image-size-decreaser')showPage('sizePage');
else showPage('homePage');
</script>
</body>
</html>
