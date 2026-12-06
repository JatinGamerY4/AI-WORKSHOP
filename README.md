
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#f7f7fb">
<title>Studio AI — Background Remover & MP3 Isolator</title>
<style>
:root{color-scheme:light;--ink:#19192b;--muted:#77788d;--line:#e8e8f1;--purple:#685af5;--purple2:#5547e6;--paper:#f7f7fb;--shadow:0 22px 70px rgba(35,34,78,.09)}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;font-family:Inter,ui-sans-serif,system-ui,-apple-system,"Segoe UI",sans-serif;color:var(--ink);background:radial-gradient(ellipse at 10% 0%,rgba(137,123,255,.14),transparent 34rem),radial-gradient(ellipse at 95% 18%,rgba(107,210,255,.12),transparent 28rem),var(--paper)}
button,input{font:inherit}
button{cursor:pointer}
button:disabled{opacity:.55;cursor:not-allowed}
[hidden]{display:none!important}
.topbar{width:min(1120px,calc(100% - 36px));height:78px;margin:auto;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid rgba(224,224,236,.8)}
.brand{display:flex;align-items:center;gap:11px;font-weight:900;letter-spacing:-.7px}
.brand-mark{width:38px;height:38px;display:grid;place-items:center;color:#fff;border-radius:13px;background:linear-gradient(140deg,#8b7dff,#5749e9);box-shadow:0 8px 18px rgba(101,88,245,.25)}
.brand-name{font-size:18px}
.brand-name span{color:var(--purple)}
.pill{display:flex;align-items:center;gap:8px;border:1px solid #e5e5ef;border-radius:999px;padding:9px 13px;background:#ffffffba;color:#56586d;font-size:11px;font-weight:800}
.dot{width:7px;height:7px;border-radius:50%;background:#28b77a}
main{width:min(1000px,calc(100% - 30px));margin:auto;padding:48px 0 54px}
.hero{text-align:center;margin:0 auto 30px}
.eyebrow{display:inline-flex;align-items:center;gap:7px;padding:7px 12px;border:1px solid #e1ddff;border-radius:999px;background:#eeecff;color:var(--purple);font-size:10px;font-weight:900;letter-spacing:1px;text-transform:uppercase}
.hero h1{font-size:clamp(36px,6vw,57px);line-height:1.04;letter-spacing:-2.4px;margin:18px 0 12px;font-weight:900}
.hero h1 span{color:var(--purple)}
.hero p{max-width:650px;margin:auto;color:var(--muted);font-size:14px;line-height:1.75}
.choices{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:18px;max-width:850px;margin:30px auto 0}
.choice{min-height:235px;padding:27px;text-align:left;display:flex;flex-direction:column;align-items:flex-start;background:#fffffff0;border:1px solid #e6e5f1;border-radius:23px;box-shadow:var(--shadow);transition:.2s}
.choice:hover{transform:translateY(-4px);border-color:#b9b2ff;box-shadow:0 24px 60px rgba(65,55,150,.14)}
.choice-icon{width:53px;height:53px;border-radius:17px;background:#eeecff;color:var(--purple);display:grid;place-items:center;font-size:26px;margin-bottom:19px}
.choice.audio .choice-icon{background:#e7f8f5;color:#159b82}
.choice-title{font-size:20px;font-weight:900;letter-spacing:-.5px}
.choice-desc{margin-top:8px;max-width:290px;color:var(--muted);font-size:12px;line-height:1.65}
.choice-cta{margin-top:auto;padding-top:20px;color:var(--purple);font-size:12px;font-weight:900}
.back{margin:0 0 18px;border:1px solid #e6e5f1;background:#fff;color:#62637a;padding:10px 14px;border-radius:11px;font-weight:800;font-size:12px}
.workspace{padding:24px;background:#fff;border:1px solid rgba(229,229,239,.95);border-radius:24px;box-shadow:var(--shadow)}
.workspace-head{display:flex;align-items:center;justify-content:space-between;gap:12px;margin-bottom:17px}
.section-title{margin:0;font-size:15px;font-weight:900}
.step{color:#9293a5;font-size:11px;font-weight:800}
.drop{min-height:245px;border:1.7px dashed #cbc9e8;border-radius:19px;background:linear-gradient(145deg,#fbfaff,#f8fbff);display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:28px 16px;transition:.2s}
.drop.dragover{border-color:var(--purple);background:#f1efff}
.upload-icon{width:56px;height:56px;display:grid;place-items:center;border-radius:17px;background:#eeecff;color:var(--purple);font-size:25px;margin-bottom:14px}
.drop h2{font-size:16px;margin:0 0 7px}
.drop p{font-size:12px;color:var(--muted);margin:0 0 16px}
.primary,.secondary,.download{min-height:45px;padding:0 18px;border:0;border-radius:12px;display:inline-flex;align-items:center;justify-content:center;gap:8px;font-size:12px;font-weight:900}
.primary,.download{color:#fff;background:linear-gradient(135deg,#7568ff,#5748e8);box-shadow:0 8px 18px rgba(101,88,245,.2)}
.primary:hover,.download:hover{transform:translateY(-1px)}
.secondary{background:#f3f3f8;border:1px solid #e9e9f0;color:#55566c}
.file-note{margin-top:12px;color:#a0a1b0;font-size:10px}
.selected{display:none;align-items:center;gap:14px;padding:13px;border:1px solid var(--line);border-radius:15px;background:#fcfcfe}
.selected.show{display:flex}
.thumb{width:76px;height:70px;display:grid;place-items:center;flex:0 0 auto;border-radius:11px;overflow:hidden;background:#f0f0f5;color:var(--purple);font-size:24px}
.thumb img{width:100%;height:100%;object-fit:contain}
.file-meta{flex:1;min-width:0}
.file-name{font-size:12px;font-weight:900;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.file-details{margin-top:5px;font-size:10px;color:var(--muted);line-height:1.5}
.remove{width:33px;height:33px;border-radius:10px;border:1px solid #ececf2;background:#fff;color:#77798d;font-size:18px}
.process-row{display:flex;justify-content:center;padding-top:17px}
.process{min-width:210px;min-height:49px}
.progress{margin-top:18px;padding:15px;border:1px solid #e9e7ff;border-radius:14px;background:#faf9ff}
.progress-top{display:flex;justify-content:space-between;gap:12px;color:#5c5d73;font-size:11px;font-weight:850;margin-bottom:9px}
.bar{height:7px;border-radius:99px;background:#e9e7f8;overflow:hidden}
.fill{width:3%;height:100%;border-radius:inherit;background:linear-gradient(90deg,#8f82ff,#5949e9);transition:width .25s}
.hint{margin:8px 0 0;color:#9293a4;font-size:10px;line-height:1.5}
.error{display:none;margin-top:14px;padding:12px 14px;border:1px solid #ffd9dd;border-radius:11px;background:#fff7f8;color:#a53648;font-size:11px;line-height:1.6}
.error.show{display:block}
.result{display:none;margin-top:25px;padding-top:22px;border-top:1px solid var(--line)}
.result.show{display:block}
.result-head{display:flex;align-items:center;justify-content:space-between;gap:12px;margin-bottom:15px}
.result-head h2{font-size:16px;margin:0}
.success{padding:6px 9px;border-radius:99px;background:#eaf9f2;border:1px solid #d5f1e4;color:#19885d;font-size:9px;font-weight:900;letter-spacing:.5px;text-transform:uppercase}
.image-grid{display:grid;grid-template-columns:1fr 1fr;gap:13px}
.image-card,.track-card{border:1px solid var(--line);border-radius:15px;overflow:hidden;background:#fff;min-width:0}
.image-card-head{padding:11px 13px;display:flex;justify-content:space-between;gap:8px;border-bottom:1px solid #eeeef4;color:#595b70;font-size:11px;font-weight:850}
.image-card-head span:last-child{color:#9a9bac;font-size:9px}
.image-stage{height:290px;display:grid;place-items:center;padding:12px;overflow:hidden}
.image-stage img{max-width:100%;max-height:100%;width:auto;height:auto;object-fit:contain}
.checker{background-color:#fff;background-image:linear-gradient(45deg,#e7e7ed 25%,transparent 25%),linear-gradient(-45deg,#e7e7ed 25%,transparent 25%),linear-gradient(45deg,transparent 75%,#e7e7ed 75%),linear-gradient(-45deg,transparent 75%,#e7e7ed 75%);background-size:20px 20px;background-position:0 0,0 10px,10px -10px,-10px 0}
.actions{display:flex;justify-content:center;align-items:center;gap:10px;flex-wrap:wrap;margin-top:16px}
.note{margin:10px 0 0;color:#9798a9;font-size:10px;text-align:center;line-height:1.6}
.mode-wrap{margin-top:22px}
.mode-title{margin:0 0 12px;font-size:14px;font-weight:900}
.mode-card{display:flex;align-items:center;gap:12px;padding:14px;border:1px solid var(--line);border-radius:14px;margin-top:9px;cursor:pointer;background:#fff}
.mode-card:has(input:checked){border-color:#9187ff;background:#faf9ff;box-shadow:0 0 0 2px #eeecff}
.mode-card input{accent-color:var(--purple);width:16px;height:16px}
.mode-copy{flex:1}
.mode-copy b,.mode-copy small{display:block}
.mode-copy b{font-size:12px}
.mode-copy small{margin-top:4px;color:var(--muted);font-size:10px;line-height:1.5}
.mode-tag{padding:5px 8px;border-radius:99px;background:#eeecff;color:#7770d9;font-size:9px;font-weight:900;white-space:nowrap}
.mode-disabled{opacity:.55;cursor:not-allowed}
.mode-note{margin:10px 0 0;color:#8a6b36;background:#fff9ed;border:1px solid #f4e6c8;border-radius:10px;padding:10px 12px;font-size:10px;line-height:1.55}
.audio-results{margin-top:24px;padding-top:22px;border-top:1px solid var(--line)}
.transport{display:flex;align-items:center;gap:16px;padding:14px;border:1px solid #e8e6fb;background:#faf9ff;border-radius:15px;margin:15px 0}
.master{min-width:145px;min-height:47px;padding:0 18px;border:0;border-radius:11px;color:#fff;background:linear-gradient(135deg,#7568ff,#5748e8);font-size:12px;font-weight:900;white-space:nowrap}
.timeline{flex:1;min-width:0}
.times{display:flex;justify-content:space-between;margin-bottom:6px;color:#77798d;font-size:10px;font-weight:800;font-variant-numeric:tabular-nums}
.seek{width:100%;accent-color:var(--purple);cursor:pointer}
.track-list{display:grid;gap:12px}
.track-card{padding:14px}
.track-head{display:flex;align-items:center;justify-content:space-between;gap:10px;margin-bottom:11px}
.track-title{font-size:12px;font-weight:900}
.track-download{font-size:10px;font-weight:900;color:var(--purple);text-decoration:none;white-space:nowrap}
.wave-wrap{position:relative;height:76px;border:1px solid #ebe8ff;border-radius:10px;overflow:hidden;background:linear-gradient(180deg,#fcfbff,#f4f2ff);cursor:pointer;touch-action:pan-y}
.wave{display:block;width:100%;height:76px}
.cursor{position:absolute;top:0;bottom:0;left:0;width:2px;background:#29234f;box-shadow:0 0 0 1px #ffffffa8;pointer-events:none}
.track-controls{display:flex;align-items:center;gap:12px;margin-top:12px}
.volume{display:flex;align-items:center;gap:9px;width:min(100%,340px)}
.volume label{font-size:10px;font-weight:800;color:#77798d;white-space:nowrap}
.volume input{width:100%;accent-color:var(--purple)}
.volume-value{min-width:35px;text-align:right;color:#85869a;font-size:10px;font-variant-numeric:tabular-nums}
.track-meta{margin-top:7px;color:#9697a8;font-size:9px}
footer{width:min(1000px,calc(100% - 30px));margin:auto;padding:0 0 28px;color:#a0a1ae;font-size:10px;line-height:1.7;text-align:center}
@media(max-width:650px){
 main{padding:38px 0}
 .choices{grid-template-columns:1fr}
 .choice{min-height:200px;padding:22px}
 .workspace{padding:15px;border-radius:19px}
 .image-grid{grid-template-columns:1fr}
 .image-stage{height:250px}
 .selected{gap:10px}
 .thumb{width:64px;height:62px}
 .transport{align-items:stretch;flex-direction:column;gap:10px}
 .master{width:100%}
 .track-head{align-items:flex-start}
 .track-controls{align-items:flex-start}
 .volume{width:100%}
 .mode-card{align-items:flex-start}
}
@media(prefers-reduced-motion:reduce){
 *,*::before,*::after{scroll-behavior:auto!important;transition-duration:.01ms!important;animation-duration:.01ms!important}
}
</style>
</head>

<body>

<header class="topbar">
 <div class="brand">
  <div class="brand-mark">✦</div>
  <div class="brand-name">STUDIO <span>AI</span></div>
 </div>
 <div class="pill"><span class="dot"></span> AI CREATOR TOOLS</div>
</header>

<!-- HOME -->
<main id="homePage" class="page">
 <section class="hero">
  <div class="eyebrow">YOUR CREATIVE AI WORKSPACE</div>
  <h1>Make more.<br><span>With Studio AI.</span></h1>
  <p>Choose a tool to get started. Remove image backgrounds or separate a song into clean audio tracks.</p>
 </section>

 <section class="choices">
  <button class="choice" data-go="bgPage" type="button">
   <span class="choice-icon">✂</span>
   <span class="choice-title">Background Remover</span>
   <span class="choice-desc">Remove image backgrounds and export transparent PNGs.</span>
   <span class="choice-cta">Open tool →</span>
  </button>

  <button class="choice audio" data-go="audioPage" type="button">
   <span class="choice-icon">♫</span>
   <span class="choice-title">MP3 Isolator</span>
   <span class="choice-desc">Separate vocals and instrumental audio with AI.</span>
   <span class="choice-cta">Open tool →</span>
  </button>
 </section>
</main>

<!-- BACKGROUND REMOVER -->
<main id="bgPage" class="page" hidden>
 <button class="back" data-go="homePage" type="button">← Back to tools</button>

 <section class="hero">
  <div class="eyebrow">AI IMAGE BACKGROUND REMOVER</div>
  <h1>Keep the subject.<br><span>Lose the background.</span></h1>
  <p>Upload an image and let AI identify the main subject. Get a clean cutout with a transparent background, ready to download as a PNG.</p>
 </section>

 <section class="workspace">
  <div class="workspace-head">
   <h2 class="section-title">Upload your image</h2>
   <span class="step">STEP 01 / 02</span>
  </div>

  <div class="drop" id="imageDrop" role="button" tabindex="0">
   <div class="upload-icon">↑</div>
   <h2>Drop your image here</h2>
   <p>or choose a file from your device</p>
   <button class="primary" id="imageChoose" type="button">Choose an image</button>
   <div class="file-note">JPG, PNG or WEBP · Up to 40 MB</div>
  </div>

  <input id="imageInput" type="file" accept="image/jpeg,image/png,image/webp" hidden>

  <div class="selected" id="imageSelected">
   <div class="thumb"><img id="imageThumb" alt="Selected image"></div>
   <div class="file-meta">
    <div class="file-name" id="imageName"></div>
    <div class="file-details" id="imageDetails"></div>
   </div>
   <button class="remove" id="imageRemove" type="button" aria-label="Remove image">×</button>
  </div>

  <div class="process-row" id="imageProcessRow" hidden>
   <button class="primary process" id="imageProcess" type="button">✦ Remove background</button>
  </div>

  <div class="progress" id="imageProgress" hidden>
   <div class="progress-top">
    <span id="imageProgressLabel">Starting AI…</span>
    <span id="imageProgressPct">3%</span>
   </div>
   <div class="bar"><div class="fill" id="imageProgressFill"></div></div>
   <p class="hint" id="imageProgressHint">First use downloads the AI model. It will normally be cached for later.</p>
  </div>

  <div class="error" id="imageError"></div>

  <section class="result" id="imageResult">
   <div class="result-head">
    <h2>Your background-free image</h2>
    <span class="success">Ready to download</span>
   </div>

   <div class="image-grid">
    <div class="image-card">
     <div class="image-card-head"><span>Original image</span><span>BEFORE</span></div>
     <div class="image-stage"><img id="beforeImage" alt="Original"></div>
    </div>

    <div class="image-card">
     <div class="image-card-head"><span>Transparent cutout</span><span>AFTER · PNG</span></div>
     <div class="image-stage checker"><img id="afterImage" alt="Transparent result"></div>
    </div>
   </div>

   <div class="actions">
    <button class="download" id="imageDownload" type="button">↓ Download transparent PNG</button>
    <button class="secondary" id="imageAgain" type="button">Process another image</button>
   </div>

   <p class="note" id="imageOutputDetails"></p>
  </section>
 </section>
</main>

<!-- MP3 ISOLATOR -->
<main id="audioPage" class="page" hidden>
 <button class="back" data-go="homePage" type="button">← Back to tools</button>

 <section class="hero">
  <div class="eyebrow">AI AUDIO SOURCE SEPARATION</div>
  <h1>Split your sound.<br><span>Keep every layer.</span></h1>
  <p>Upload an audio file, isolate the vocals and backing music, then preview and download the separated tracks.</p>
 </section>

 <section class="workspace">
  <div class="workspace-head">
   <h2 class="section-title">Upload your audio</h2>
   <span class="step">STEP 01 / 03</span>
  </div>

  <div class="drop" id="audioDrop" role="button" tabindex="0">
   <div class="upload-icon">♫</div>
   <h2>Drop your audio here</h2>
   <p>or choose an audio file from your device</p>
   <button class="primary" id="audioChoose" type="button">Choose audio</button>
   <div class="file-note">MP3, WAV, FLAC, M4A or OGG · Recommended under 15 minutes</div>
  </div>

  <input id="audioInput" type="file" accept="audio/*,.mp3,.wav,.flac,.m4a,.ogg" hidden>

  <div class="selected" id="audioSelected">
   <div class="thumb">♫</div>
   <div class="file-meta">
    <div class="file-name" id="audioName"></div>
    <div class="file-details" id="audioDetails"></div>
   </div>
   <button class="remove" id="audioRemove" type="button" aria-label="Remove audio">×</button>
  </div>

  <div class="mode-wrap" id="audioModeWrap" hidden>
   <h2 class="mode-title">Choose separation mode</h2>

   <label class="mode-card">
    <input type="radio" name="audioMode" value="two" checked>
    <span class="mode-copy">
     <b>Vocals and Music</b>
     <small>Separate singing/voice from instrumental backing.</small>
    </span>
    <span class="mode-tag">2 TRACKS</span>
   </label>

   <label class="mode-card mode-disabled">
    <input type="radio" name="audioMode" value="four" disabled>
    <span class="mode-copy">
     <b>Vocal and All Instrument</b>
     <small>Vocals, bass, drums and other instruments as separate tracks.</small>
    </span>
    <span class="mode-tag">COMING LATER</span>
   </label>

   <p class="mode-note">
    Four-stem processing (vocals, bass, drums and other) needs a separate Demucs model and is not included in this browser-only two-stem engine.
   </p>

   <div class="process-row">
    <button class="primary process" id="audioIsolate" type="button">✦ Isolate audio</button>
   </div>
  </div>

  <div class="progress" id="audioProgress" hidden>
   <div class="progress-top">
    <span id="audioProgressLabel">Preparing AI model…</span>
    <span id="audioProgressPct">0%</span>
   </div>
   <div class="bar"><div class="fill" id="audioProgressFill"></div></div>
   <p class="hint" id="audioProgressHint">The first run downloads the model; later runs may reuse the browser cache.</p>
  </div>

  <div class="error" id="audioError"></div>

  <!-- SYNCHRONIZED RESULTS -->
  <section class="audio-results" id="audioResults" hidden>
   <div class="result-head">
    <h2>Your separated tracks</h2>
    <span class="success">AI separation complete</span>
   </div>

   <!-- Only ONE master play button -->
   <div class="transport">
    <button type="button" class="master" id="masterPlay">▶ Play all</button>
    <div class="timeline">
     <div class="times">
      <span id="playCurrent">00:00</span>
      <span id="playDuration">00:00</span>
     </div>
     <input class="seek" id="masterSeek" type="range" min="0" max="1000" value="0" aria-label="Seek all tracks">
    </div>
   </div>

   <div class="track-list" id="trackList"></div>

   <p class="note">
    One Play All button controls every track in sync. Click any waveform or move the timeline to seek all tracks together. Each track has its own volume slider and WAV download.
   </p>
  </section>
 </section>
</main>

<footer>Studio AI runs in your browser. AI results depend on the uploaded image or recording and available device performance.</footer>

<script type="module">
const $ = id => document.getElementById(id);

const setProgress = (prefix, value, label, hint) => {
 $(prefix + 'ProgressFill').style.width = Math.max(0,Math.min(100,value)) + '%';
 $(prefix + 'ProgressPct').textContent = Math.round(value) + '%';
 $(prefix + 'ProgressLabel').textContent = label;
 if(hint) $(prefix + 'ProgressHint').textContent = hint;
};

const bytes = n => n < 1048576
 ? (n/1024).toFixed(1)+' KB'
 : (n/1048576).toFixed(2)+' MB';

function showPage(id){
 document.querySelectorAll('.page').forEach(page=>page.hidden=true);
 $(id).hidden=false;
 window.scrollTo({top:0,behavior:'smooth'});
 history.replaceState(null,'','#'+(
  id==='homePage'?'home':
  id==='bgPage'?'background-remover':'mp3-isolator'
 ));
}

document.querySelectorAll('[data-go]').forEach(button=>{
 button.addEventListener('click',()=>showPage(button.dataset.go));
});

// ======================================
// IMAGE BACKGROUND REMOVER
// ======================================

let selectedImage=null;
let imageSourceUrl=null;
let imageResultUrl=null;
let imageResultBlob=null;
let imageBusy=false;

function imageError(message){
 $('imageError').textContent=message;
 $('imageError').classList.add('show');
}

function clearImageError(){
 $('imageError').textContent='';
 $('imageError').classList.remove('show');
}

function clearImageResult(){
 imageResultBlob=null;

 if(imageResultUrl) URL.revokeObjectURL(imageResultUrl);

 imageResultUrl=null;
 $('imageResult').classList.remove('show');
 $('beforeImage').removeAttribute('src');
 $('afterImage').removeAttribute('src');
 $('imageOutputDetails').textContent='';
}

function resetImage(){
 if(imageBusy)return;

 selectedImage=null;
 clearImageResult();

 if(imageSourceUrl) URL.revokeObjectURL(imageSourceUrl);

 imageSourceUrl=null;
 $('imageThumb').removeAttribute('src');
 $('imageSelected').classList.remove('show');
 $('imageDrop').hidden=false;
 $('imageProcessRow').hidden=true;
 $('imageProgress').hidden=true;
 $('imageInput').value='';

 clearImageError();
}

function pickImage(file){
 clearImageError();
 if(!file)return;

 if(!['image/jpeg','image/png','image/webp'].includes(file.type)){
  return imageError('Please choose a JPG, PNG or WEBP image.');
 }

 if(file.size>40*1024*1024){
  return imageError('Image is larger than 40 MB. Please choose a smaller image.');
 }

 clearImageResult();

 if(imageSourceUrl) URL.revokeObjectURL(imageSourceUrl);

 selectedImage=file;
 imageSourceUrl=URL.createObjectURL(file);

 $('imageThumb').src=imageSourceUrl;
 $('imageName').textContent=file.name;
 $('imageDetails').textContent=bytes(file.size);

 $('imageDrop').hidden=true;
 $('imageSelected').classList.add('show');
 $('imageProcessRow').hidden=false;
 $('imageProgress').hidden=true;
 $('imageInput').value='';

 $('imageThumb').onload=()=>{
  $('imageDetails').textContent=
   `${$('imageThumb').naturalWidth} × ${$('imageThumb').naturalHeight} px · ${bytes(file.size)}`;
 };
}

$('imageChoose').addEventListener('click',e=>{
 e.stopPropagation();
 $('imageInput').click();
});

$('imageDrop').addEventListener('click',()=>$('imageInput').click());

$('imageDrop').addEventListener('keydown',e=>{
 if(e.key==='Enter'||e.key===' '){
  e.preventDefault();
  $('imageInput').click();
 }
});

$('imageInput').addEventListener('change',e=>pickImage(e.target.files?.[0]));
$('imageRemove').addEventListener('click',resetImage);
$('imageAgain').addEventListener('click',resetImage);

['dragenter','dragover'].forEach(type=>{
 $('imageDrop').addEventListener(type,e=>{
  e.preventDefault();
  $('imageDrop').classList.add('dragover');
 });
});

['dragleave','drop'].forEach(type=>{
 $('imageDrop').addEventListener(type,e=>{
  e.preventDefault();
  $('imageDrop').classList.remove('dragover');
 });
});

$('imageDrop').addEventListener('drop',e=>pickImage(e.dataTransfer.files?.[0]));

$('imageProcess').addEventListener('click',async()=>{
 if(!selectedImage||imageBusy)return;

 clearImageError();
 clearImageResult();
 imageBusy=true;
 $('imageProcess').disabled=true;
 $('imageProgress').hidden=false;

 setProgress('image',3,'Starting the AI engine…','Your image stays in this browser. The model may need to download on first use.');

 try{
  const module=await import('https://cdn.jsdelivr.net/npm/@imgly/background-removal@1.7.0/+esm');

  const removeBackground=module.removeBackground||module.default;

  if(typeof removeBackground!=='function'){
   throw new Error('Background-removal engine did not initialize.');
  }

  const output=await removeBackground(selectedImage,{
   model:'isnet',
   device:'cpu',
   output:{format:'image/png',quality:1},

   progress:(key,current,total)=>{
    if(typeof current==='number'&&typeof total==='number'&&total>0){
     setProgress('image',5+current/total*63,'Loading AI model…','The model is being prepared and is normally cached after first use.');
    }

    const stages={
     'compute:decode':[72,'Reading your image…'],
     'compute:inference':[82,'AI is detecting the main subject…'],
     'compute:mask':[92,'Refining subject edges…'],
     'compute:encode':[98,'Creating transparent PNG…']
    };

    if(stages[key]){
     setProgress('image',stages[key][0],stages[key][1],'Keep this tab open while the image is processed.');
    }
   }
  });

  if(!(output instanceof Blob)||!output.size){
   throw new Error('The AI did not return a valid image.');
  }

  imageResultBlob=output;
  imageResultUrl=URL.createObjectURL(output);

  $('beforeImage').src=imageSourceUrl;
  $('afterImage').src=imageResultUrl;

  await new Promise(resolve=>{
   $('afterImage').onload=resolve;
  });

  $('imageOutputDetails').textContent=
   `${$('afterImage').naturalWidth} × ${$('afterImage').naturalHeight} px · ${bytes(output.size)} · PNG output`;

  $('imageResult').classList.add('show');

  setProgress('image',100,'Background removed successfully!','Your transparent PNG is ready to download.');

  $('imageResult').scrollIntoView({behavior:'smooth',block:'nearest'});

 }catch(error){
  console.error(error);

  imageError('Could not process image: '+(error?.message||error)+'. Check your internet and try again in Chrome or Edge.');

  $('imageProgress').hidden=true;

 }finally{
  imageBusy=false;
  $('imageProcess').disabled=false;
 }
});

$('imageDownload').addEventListener('click',()=>{
 if(!imageResultBlob||!imageResultUrl||!selectedImage)return;

 const base=selectedImage.name
  .replace(/\.[^.]+$/,'')
  .replace(/[\\/:*?"<>|]+/g,'-');

 const a=document.createElement('a');
 a.href=imageResultUrl;
 a.download=`${base}-no-background.png`;
 a.click();
});

// ======================================
// MP3 ISOLATOR
// ======================================

let audioFile=null;
let audioUrl=null;
let stemObjectUrls=[];
let outputObjectUrls=[];

let audioContext=null;
let tracks=[];
let gainNodes=[];
let sourceNodes=[];

let isPlaying=false;
let playhead=0;
let startedAt=0;
let startedOffset=0;
let totalDuration=0;
let frameId=0;

const timeText=value=>{
 const seconds=Math.max(0,Math.floor(value||0));

 return `${String(Math.floor(seconds/60)).padStart(2,'0')}:${String(seconds%60).padStart(2,'0')}`;
};

function audioError(message){
 $('audioError').textContent=message;
 $('audioError').classList.add('show');
}

function clearAudioError(){
 $('audioError').textContent='';
 $('audioError').classList.remove('show');
}

function stopSources(){
 sourceNodes.forEach(source=>{
  try{source.stop();}catch(_){}
  try{source.disconnect();}catch(_){}
 });

 sourceNodes=[];
}

function currentPosition(){
 return isPlaying&&audioContext
  ?Math.min(totalDuration,startedOffset+audioContext.currentTime-startedAt)
  :playhead;
}

function updatePlayer(){
 const current=currentPosition();

 $('playCurrent').textContent=timeText(current);
 $('playDuration').textContent=timeText(totalDuration);

 $('masterSeek').value=String(
  totalDuration?Math.round(current/totalDuration*1000):0
 );

 document.querySelectorAll('.cursor').forEach(cursor=>{
  cursor.style.left=`${totalDuration?current/totalDuration*100:0}%`;
 });
}

function stopAll(remember=true){
 if(remember&&isPlaying&&audioContext){
  playhead=currentPosition();
 }

 isPlaying=false;

 cancelAnimationFrame(frameId);
 stopSources();

 $('masterPlay').textContent='▶ Play all';

 updatePlayer();
}

function animatePlayer(){
 if(!isPlaying)return;

 playhead=currentPosition();

 updatePlayer();

 if(playhead>=totalDuration){
  stopAll(false);
  playhead=0;
  updatePlayer();
  return;
 }

 frameId=requestAnimationFrame(animatePlayer);
}

async function playAll(){
 if(!tracks.length||!totalDuration)return;

 if(!audioContext){
  audioContext=new(window.AudioContext||window.webkitAudioContext)();
 }

 await audioContext.resume();

 if(playhead>=totalDuration-.03){
  playhead=0;
 }

 stopSources();

 gainNodes.forEach(node=>{
  try{node.disconnect();}catch(_){}
 });

 gainNodes=tracks.map(track=>{
  const gain=audioContext.createGain();
  gain.gain.value=track.volume;
  gain.connect(audioContext.destination);
  return gain;
 });

 // All audio tracks start on the same Web Audio clock.
 const startTime=audioContext.currentTime+.04;

 sourceNodes=tracks.map((track,index)=>{
  const source=audioContext.createBufferSource();

  source.buffer=track.buffer;
  source.connect(gainNodes[index]);
  source.start(startTime,playhead);

  return source;
 });

 isPlaying=true;
 startedOffset=playhead;
 startedAt=startTime;

 $('masterPlay').textContent='Ⅱ Pause all';

 cancelAnimationFrame(frameId);
 frameId=requestAnimationFrame(animatePlayer);
}

async function seekAll(seconds,resume=isPlaying){
 if(isPlaying){
  stopAll(false);
 }

 playhead=Math.max(0,Math.min(totalDuration,seconds));

 updatePlayer();

 if(resume){
  await playAll();
 }
}

$('masterPlay').addEventListener('click',async()=>{
 try{
  if(isPlaying){
   stopAll(true);
  }else{
   await playAll();
  }
 }catch(error){
  console.error(error);
  audioError('Could not start synchronized playback. Try refreshing the page or using Chrome/Edge.');
 }
});

let resumeAfterSeek=false;

$('masterSeek').addEventListener('pointerdown',()=>{
 resumeAfterSeek=isPlaying;

 if(isPlaying){
  stopAll(true);
 }
});

$('masterSeek').addEventListener('input',()=>{
 const target=Number($('masterSeek').value)/1000*totalDuration;

 $('playCurrent').textContent=timeText(target);

 document.querySelectorAll('.cursor').forEach(cursor=>{
  cursor.style.left=`${totalDuration?target/totalDuration*100:0}%`;
 });
});

$('masterSeek').addEventListener('change',()=>{
 const target=Number($('masterSeek').value)/1000*totalDuration;

 const resume=resumeAfterSeek||isPlaying;

 seekAll(target,resume).catch(console.error);

 resumeAfterSeek=false;
});

function resetPlayer(){
 stopAll(false);

 tracks=[];
 gainNodes=[];
 playhead=0;
 totalDuration=0;

 if(audioContext){
  audioContext.close().catch(()=>{});
  audioContext=null;
 }

 updatePlayer();
 $('trackList').innerHTML='';
}

function resetAudio(){
 resetPlayer();

 stemObjectUrls.forEach(url=>URL.revokeObjectURL(url));
 outputObjectUrls.forEach(url=>URL.revokeObjectURL(url));

 stemObjectUrls=[];
 outputObjectUrls=[];

 if(audioUrl)URL.revokeObjectURL(audioUrl);

 audioUrl=null;
 audioFile=null;

 $('audioSelected').classList.remove('show');
 $('audioDrop').hidden=false;
 $('audioModeWrap').hidden=true;
 $('audioProgress').hidden=true;
 $('audioResults').hidden=true;
 $('audioInput').value='';

 clearAudioError();
}

function pickAudio(file){
 clearAudioError();

 if(!file)return;

 if(!file.type.startsWith('audio/')&&!/\.(mp3|wav|flac|m4a|ogg|aac)$/i.test(file.name)){
  return audioError('Please choose an MP3, WAV, FLAC, M4A, AAC or OGG file.');
 }

 if(file.size>250*1024*1024){
  return audioError('This audio file is over 250 MB. Choose a smaller file.');
 }

 resetAudio();

 audioFile=file;
 audioUrl=URL.createObjectURL(file);

 $('audioName').textContent=file.name;
 $('audioDetails').textContent=`${bytes(file.size)} · ${file.type||'Audio file'}`;

 $('audioSelected').classList.add('show');
 $('audioDrop').hidden=true;
 $('audioModeWrap').hidden=false;
 $('audioInput').value='';
}

$('audioChoose').addEventListener('click',e=>{
 e.stopPropagation();
 $('audioInput').click();
});

$('audioDrop').addEventListener('click',()=>$('audioInput').click());

$('audioDrop').addEventListener('keydown',e=>{
 if(e.key==='Enter'||e.key===' '){
  e.preventDefault();
  $('audioInput').click();
 }
});

$('audioInput').addEventListener('change',e=>pickAudio(e.target.files?.[0]));
$('audioRemove').addEventListener('click',resetAudio);

['dragenter','dragover'].forEach(type=>{
 $('audioDrop').addEventListener(type,e=>{
  e.preventDefault();
  $('audioDrop').classList.add('dragover');
 });
});

['dragleave','drop'].forEach(type=>{
 $('audioDrop').addEventListener(type,e=>{
  e.preventDefault();
  $('audioDrop').classList.remove('dragover');
 });
});

$('audioDrop').addEventListener('drop',e=>pickAudio(e.dataTransfer.files?.[0]));

// ======================================
// REAL AUDIO WAVEFORM DRAWING
// ======================================

function drawWave(canvas,buffer){
 const dpr=Math.max(1,window.devicePixelRatio||1);

 const width=Math.max(300,Math.floor(canvas.getBoundingClientRect().width));
 const height=76;

 canvas.width=Math.floor(width*dpr);
 canvas.height=Math.floor(height*dpr);

 canvas.style.width='100%';
 canvas.style.height=height+'px';

 const ctx=canvas.getContext('2d');

 ctx.setTransform(dpr,0,0,dpr,0,0);
 ctx.clearRect(0,0,width,height);

 const left=buffer.getChannelData(0);
 const right=buffer.numberOfChannels>1
  ?buffer.getChannelData(1)
  :left;

 const bars=Math.max(60,Math.floor(width/3));
 const samples=Math.max(1,Math.floor(buffer.length/bars));

 const peaks=new Float32Array(bars);
 let max=0;

 for(let x=0;x<bars;x++){
  let peak=0;

  const start=x*samples;
  const end=Math.min(left.length,start+samples);

  for(let i=start;i<end;i+=2){
   peak=Math.max(
    peak,
    Math.abs(left[i]||0),
    Math.abs(right[i]||0)
   );
  }

  peaks[x]=peak;
  max=Math.max(max,peak);
 }

 const scale=max>0?.9/max:1;
 const center=height/2;

 ctx.fillStyle='#8176f7';

 for(let x=0;x<bars;x++){
  const h=Math.max(3,peaks[x]*scale*62);

  ctx.fillRect(
   x*(width/bars),
   center-h/2,
   Math.max(1.3,width/bars*.62),
   h
  );
 }
}

// ======================================
// AUDIO TRACK CARDS
// ======================================

function makeTrackCard(track,index,baseName){
 const card=document.createElement('article');
 card.className='track-card';

 const head=document.createElement('div');
 head.className='track-head';

 const title=document.createElement('span');
 title.className='track-title';
 title.textContent=track.name;

 const download=document.createElement('a');
 download.className='track-download';
 download.href=track.downloadUrl;

 download.download=
  `${baseName}-${track.name.toLowerCase().replace(/[^a-z0-9]+/g,'-')}.wav`;

 download.textContent='↓ Download WAV';

 head.append(title,download);

 const wrap=document.createElement('div');
 wrap.className='wave-wrap';
 wrap.tabIndex=0;
 wrap.setAttribute('role','slider');
 wrap.setAttribute('aria-label',`Seek ${track.name}; moves all tracks together`);
 wrap.setAttribute('aria-valuemin','0');
 wrap.setAttribute('aria-valuemax',String(Math.round(totalDuration)));
 wrap.setAttribute('aria-valuenow','0');

 const canvas=document.createElement('canvas');
 canvas.className='wave';
 canvas.setAttribute('aria-hidden','true');

 const cursor=document.createElement('div');
 cursor.className='cursor';

 wrap.append(canvas,cursor);

 const seekAt=e=>{
  const rect=wrap.getBoundingClientRect();

  const fraction=Math.max(
   0,
   Math.min(1,(e.clientX-rect.left)/rect.width)
  );

  seekAll(fraction*totalDuration,isPlaying).catch(console.error);
 };

 wrap.addEventListener('click',seekAt);

 wrap.addEventListener('keydown',e=>{
  if(e.key==='ArrowLeft'||e.key==='ArrowRight'){
   e.preventDefault();

   seekAll(
    playhead+(e.key==='ArrowRight'?5:-5),
    isPlaying
   ).catch(console.error);

  }else if(e.key==='Home'){
   seekAll(0,isPlaying).catch(console.error);

  }else if(e.key==='End'){
   seekAll(totalDuration,isPlaying).catch(console.error);
  }
 });

 const controls=document.createElement('div');
 controls.className='track-controls';

 const volume=document.createElement('div');
 volume.className='volume';

 const label=document.createElement('label');
 label.textContent='Volume';

 const slider=document.createElement('input');
 slider.type='range';
 slider.min='0';
 slider.max='150';
 slider.value='100';
 slider.setAttribute('aria-label',`${track.name} volume`);

 const value=document.createElement('span');
 value.className='volume-value';
 value.textContent='100%';

 slider.addEventListener('input',()=>{
  track.volume=Number(slider.value)/100;

  value.textContent=slider.value+'%';

  if(gainNodes[index]&&audioContext){
   gainNodes[index].gain.setTargetAtTime(
    track.volume,
    audioContext.currentTime,
    .015
   );
  }
 });

 volume.append(label,slider,value);
 controls.append(volume);

 const meta=document.createElement('div');
 meta.className='track-meta';

 meta.textContent=
  `AI separated · ${bytes(track.blob.size)} · ${track.buffer.sampleRate.toLocaleString()} Hz`;

 card.append(head,wrap,controls,meta);

 return card;
}

// ======================================
// SEPARATION PROCESS
// ======================================

$('audioIsolate').addEventListener('click',async()=>{
 if(!audioFile)return;

 clearAudioError();

 if(document.querySelector('input[name="audioMode"]:checked')?.value==='four'){
  audioError('Four-stem mode is not enabled in this single-file build.');
  return;
 }

 const button=$('audioIsolate');

 button.disabled=true;
 $('audioProgress').hidden=false;
 $('audioResults').hidden=true;

 resetPlayer();

 stemObjectUrls.forEach(url=>URL.revokeObjectURL(url));
 outputObjectUrls.forEach(url=>URL.revokeObjectURL(url));

 stemObjectUrls=[];
 outputObjectUrls=[];

 const start=performance.now();

 const progress=(n,label,hint)=>{
  $('audioProgressFill').style.width=Math.max(0,Math.min(100,n))+'%';
  $('audioProgressPct').textContent=Math.round(n)+'%';
  $('audioProgressLabel').textContent=label;
  $('audioProgressHint').textContent=hint||'';
 };

 try{
  progress(3,'Starting audio AI…','Loading the browser AI runtime.');

  const lib=await import('https://esm.sh/web-audio-separation@0.3.1?bundle');

  if(!lib.createSeparator){
   throw new Error('Audio AI library did not initialize.');
  }

  let hasWebGPU=false;
  let adapterInfo={};

  try{
   if(navigator.gpu){
    const adapter=await navigator.gpu.requestAdapter();

    hasWebGPU=!!adapter;

    adapterInfo=
     adapter?.info||
     (adapter?.requestAdapterInfo?await adapter.requestAdapterInfo():{});
   }
  }catch(error){
   console.warn('WebGPU check failed',error);
  }

  const gpuVendor=String(adapterInfo.vendor||'').toLowerCase();

  const apple=
   /apple/.test(gpuVendor)||
   /Mac|iPhone|iPad/.test(navigator.platform||'');

  const batchSize=hasWebGPU&&!apple?2:1;

  const compute=hasWebGPU
   ?'WebGPU acceleration available.'
   :'WebGPU unavailable; using the browser CPU/WASM fallback.';

  progress(
   8,
   'Preparing Kim Vocal AI model…',
   `${compute} First use downloads the model; later uses may use the cache.`
  );

  const separator=lib.createSeparator('Kim_Vocal_2',{
   common:{
    logLevel:'error',

    onProgress:state=>{
     if(!state)return;

     if(state.stage==='loading-model'){
      progress(
       8+(state.fraction||0)*18,
       'Loading vocal model…',
       compute
      );

     }else if(state.stage==='demixing'){
      const part=state.totalChunks
       ?`Processing audio chunk ${state.chunk||0} of ${state.totalChunks}.`
       :'AI is separating vocals and music.';

      progress(
       28+(state.fraction||0)*63,
       'AI separation in progress…',
       part+' Keep this tab open.'
      );

     }else if(state.stage==='writing-output'){
      progress(
       92+(state.fraction||0)*6,
       'Finishing audio tracks…',
       'Preparing WAV output and waveform previews.'
      );
     }
    }
   },

   mdx:{
    segmentSize:256,
    overlap:.12,
    batchSize,
    hopLength:1024,
    executionProviders:['webgpu','wasm']
   }
  });

  await separator.loadModel();

  progress(28,'Model ready. Separating audio…',compute);

  const urls=await separator.separate(audioUrl);

  if(!urls||urls.length<2){
   throw new Error('The AI did not return both separated tracks.');
  }

  stemObjectUrls.push(...urls);

  progress(
   93,
   'Preparing synchronized previews…',
   'Decoding vocals and instrumental and drawing their waveforms.'
  );

  // CORRECT OUTPUT MAPPING:
  // Kim_Vocal_2 is a VOCAL-PRIMARY model.
  // URL 0 = VOCALS
  // URL 1 = RESIDUAL INSTRUMENTAL / MUSIC

  const outputNames=[
   'Vocals',
   'Instrumental / Music'
  ];

  audioContext=new(
   window.AudioContext||window.webkitAudioContext
  )();

  tracks=[];

  const baseName=audioFile.name
   .replace(/\.[^.]+$/,'')
   .replace(/[\\/:*?"<>|]+/g,'-')
   .slice(0,80)||'audio';

  for(let index=0;index<2;index++){

   const response=await fetch(urls[index]);

   if(!response.ok){
    throw new Error('Could not read one of the separated audio files.');
   }

   const blob=await response.blob();

   const buffer=await audioContext.decodeAudioData(
    await blob.arrayBuffer()
   );

   const downloadUrl=URL.createObjectURL(blob);

   outputObjectUrls.push(downloadUrl);

   tracks.push({
    name:outputNames[index],
    blob,
    buffer,
    downloadUrl,
    volume:1
   });
  }

  totalDuration=Math.max(
   ...tracks.map(track=>track.buffer.duration)
  );

  playhead=0;

  // Reveal results BEFORE drawing waveforms.
  // Hidden canvases do not have measurable layout dimensions.

  $('audioResults').hidden=false;

  const list=$('trackList');

  list.innerHTML='';

  tracks.forEach((track,index)=>{
   list.append(
    makeTrackCard(track,index,baseName)
   );
  });

  // Wait for browser layout to become visible.
  await new Promise(resolve=>
   requestAnimationFrame(()=>
    requestAnimationFrame(resolve)
   )
  );

  // Draw actual audio waveform for each separated stem.
  tracks.forEach((track,index)=>{
   const canvas=
    list.children[index]?.querySelector('canvas.wave');

   if(canvas){
    drawWave(canvas,track.buffer);
   }
  });

  updatePlayer();

  progress(
   100,
   'Separation complete!',
   `Finished in ${((performance.now()-start)/1000).toFixed(1)} seconds. Press the single Play all button to hear both tracks in sync.`
  );

  $('audioResults').scrollIntoView({
   behavior:'smooth',
   block:'start'
  });

 }catch(error){

  console.error('Audio separation failed:',error);

  audioError(
   'Audio separation failed: '+
   (error?.message||String(error))+
   ' Check your connection and try again in Chrome or Edge.'
  );

  $('audioProgress').hidden=true;

 }finally{

  button.disabled=false;
 }
});

// Redraw waveforms when the browser width changes.
window.addEventListener('resize',()=>{
 document.querySelectorAll('.track-card canvas.wave').forEach((canvas,index)=>{
  if(tracks[index]){
   drawWave(canvas,tracks[index].buffer);
  }
 });
});

window.addEventListener('dragover',e=>e.preventDefault());
window.addEventListener('drop',e=>e.preventDefault());

window.addEventListener('beforeunload',()=>{
 stopAll(false);

 if(imageSourceUrl)URL.revokeObjectURL(imageSourceUrl);
 if(imageResultUrl)URL.revokeObjectURL(imageResultUrl);
 if(audioUrl)URL.revokeObjectURL(audioUrl);

 stemObjectUrls.forEach(url=>URL.revokeObjectURL(url));
 outputObjectUrls.forEach(url=>URL.revokeObjectURL(url));
});

// Initial page / direct URL navigation.
if(location.hash==='#mp3-isolator'){
 showPage('audioPage');
}else if(location.hash==='#background-remover'){
 showPage('bgPage');
}else{
 showPage('homePage');
}
</script>
</body>
</html>
