<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#f7f7fb" />
  <meta name="description" content="Remove image backgrounds with AI and download a transparent PNG." />
  <title>Studio AI — Background Remover & Audio Isolator</title>
  <style>
    :root {
      color-scheme: light;
      --ink: #171827;
      --muted: #73758a;
      --line: #e8e8f0;
      --purple: #6558f5;
      --purple-dark: #4e43dc;
      --surface: #ffffff;
      --page: #f7f7fb;
      --shadow: 0 22px 70px rgba(35, 34, 78, .09);
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      color: var(--ink);
      background:
        radial-gradient(ellipse at 10% 0%, rgba(137, 123, 255, .13), transparent 34rem),
        radial-gradient(ellipse at 95% 18%, rgba(107, 210, 255, .12), transparent 28rem),
        var(--page);
    }

    button, input { font: inherit; }
    button { cursor: pointer; }
    button:disabled { cursor: not-allowed; opacity: .55; }

    .topbar {
      width: min(1120px, calc(100% - 40px));
      height: 82px;
      margin: 0 auto;
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 1px solid rgba(224, 224, 236, .75);
    }

    .brand { display: flex; align-items: center; gap: 11px; font-weight: 850; letter-spacing: -.7px; }
    .brand-mark {
      width: 38px; height: 38px; border-radius: 13px;
      display: grid; place-items: center; color: white;
      background: linear-gradient(140deg, #8b7dff, #5749e9);
      box-shadow: 0 8px 18px rgba(101, 88, 245, .26);
    }
    .brand-name { font-size: 18px; }
    .brand-name span { color: var(--purple); }
    .privacy-pill {
      display: inline-flex; align-items: center; gap: 8px;
      padding: 9px 13px; border: 1px solid #e5e5ef; border-radius: 999px;
      color: #56586d; background: rgba(255,255,255,.72); font-size: 12px; font-weight: 700;
    }
    .privacy-dot { width: 7px; height: 7px; border-radius: 50%; background: #28b77a; box-shadow: 0 0 0 3px rgba(40,183,122,.12); }

    main { width: min(1000px, calc(100% - 36px)); margin: 0 auto; padding: 62px 0 54px; }
    .hero { text-align: center; margin-bottom: 34px; }
    .eyebrow {
      display: inline-flex; align-items: center; gap: 7px;
      color: var(--purple); background: #eeecff; border: 1px solid #e1ddff;
      border-radius: 999px; padding: 7px 12px; font-size: 11px; font-weight: 800;
      letter-spacing: 1.1px; text-transform: uppercase;
    }
    h1 { margin: 19px 0 12px; font-size: clamp(37px, 6vw, 58px); line-height: 1.04; letter-spacing: -2.5px; font-weight: 850; }
    h1 span { color: var(--purple); }
    .hero p { margin: 0 auto; max-width: 610px; color: var(--muted); font-size: 15px; line-height: 1.7; }

    .workspace {
      background: var(--surface); border: 1px solid rgba(229, 229, 239, .95);
      border-radius: 26px; padding: 25px; box-shadow: var(--shadow);
    }
    .workspace-head { display: flex; align-items: center; justify-content: space-between; gap: 16px; margin-bottom: 18px; }
    .section-title { margin: 0; font-size: 15px; font-weight: 800; letter-spacing: -.2px; }
    .step-label { color: #9394a6; font-size: 12px; font-weight: 700; }

    .dropzone {
      min-height: 265px; border: 1.7px dashed #cbc9e8; border-radius: 20px;
      background: linear-gradient(145deg, #fbfaff, #f8fbff);
      display: flex; flex-direction: column; align-items: center; justify-content: center;
      text-align: center; padding: 30px 18px; transition: .2s ease;
      outline: none;
    }
    .dropzone:not(.visible) { display: none; }
    .dropzone.dragover { border-color: var(--purple); background: #f1efff; transform: scale(.997); }
    .upload-icon {
      width: 58px; height: 58px; display: grid; place-items: center;
      border-radius: 18px; color: var(--purple); background: #eeecff; margin-bottom: 15px;
    }
    .dropzone h2 { font-size: 17px; margin: 0 0 7px; letter-spacing: -.3px; }
    .dropzone p { margin: 0 0 17px; color: var(--muted); font-size: 13px; line-height: 1.5; }
    .primary-btn, .secondary-btn, .download-btn {
      border: 0; border-radius: 12px; min-height: 46px; padding: 0 19px;
      display: inline-flex; align-items: center; justify-content: center; gap: 9px;
      font-weight: 800; font-size: 13px; transition: transform .18s, box-shadow .18s, background .18s;
    }
    .primary-btn, .download-btn { color: #fff; background: linear-gradient(135deg, #7568ff, #5748e8); box-shadow: 0 9px 18px rgba(101,88,245,.2); }
    .primary-btn:hover, .download-btn:hover { transform: translateY(-1px); box-shadow: 0 12px 22px rgba(101,88,245,.27); }
    .secondary-btn { color: #55566c; background: #f3f3f8; border: 1px solid #e9e9f0; }
    .secondary-btn:hover { background: #ececf5; }
    .file-note { margin-top: 13px; color: #a0a1b0; font-size: 11px; }
    #fileInput { display: none; }

    .selected-file {
      display: none; align-items: center; gap: 16px; padding: 14px;
      border: 1px solid var(--line); border-radius: 17px; background: #fcfcfe;
    }
    .selected-file.visible { display: flex; }
    .thumb-wrap { width: 92px; height: 82px; flex: 0 0 auto; border-radius: 12px; overflow: hidden; background: #f0f0f5; display: grid; place-items: center; }
    .thumb-wrap img { width: 100%; height: 100%; object-fit: contain; }
    .file-meta { min-width: 0; flex: 1; }
    .file-name { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; font-weight: 800; font-size: 13px; margin-bottom: 6px; }
    .file-details { color: var(--muted); font-size: 11px; line-height: 1.6; }
    .remove-file { width: 34px; height: 34px; display: grid; place-items: center; flex: 0 0 auto; border: 1px solid #ececf2; border-radius: 10px; background: white; color: #77798d; }
    .remove-file:hover { color: #d4475b; background: #fff7f8; }

    .process-row { display: none; justify-content: center; padding-top: 18px; }
    .process-row.visible { display: flex; }
    .process-btn { min-width: 220px; min-height: 50px; }

    .progress-panel { display: none; margin-top: 20px; padding: 16px 17px; border: 1px solid #e9e7ff; border-radius: 15px; background: #faf9ff; }
    .progress-panel.visible { display: block; }
    .progress-top { display: flex; justify-content: space-between; gap: 12px; color: #5c5d73; font-size: 12px; font-weight: 750; margin-bottom: 10px; }
    .progress-track { height: 7px; background: #e9e7f8; border-radius: 99px; overflow: hidden; }
    .progress-fill { height: 100%; width: 4%; border-radius: inherit; background: linear-gradient(90deg, #8f82ff, #5949e9); transition: width .3s ease; }
    .progress-hint { margin-top: 9px; color: #9293a4; font-size: 11px; }
    .error-box { display: none; margin-top: 16px; padding: 13px 15px; border-radius: 12px; border: 1px solid #ffd9dd; background: #fff7f8; color: #a53648; font-size: 12px; line-height: 1.6; }
    .error-box.visible { display: block; }

    .result-section { display: none; margin-top: 27px; padding-top: 25px; border-top: 1px solid var(--line); }
    .result-section.visible { display: block; }
    .result-heading { display: flex; align-items: center; justify-content: space-between; gap: 15px; margin-bottom: 16px; }
    .result-heading h2 { margin: 0; font-size: 17px; letter-spacing: -.4px; }
    .success-tag { display: inline-flex; align-items: center; gap: 6px; color: #19885d; background: #eaf9f2; border: 1px solid #d5f1e4; border-radius: 999px; padding: 7px 10px; font-size: 10px; font-weight: 850; text-transform: uppercase; letter-spacing: .6px; }
    .result-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; }
    .image-card { min-width: 0; border: 1px solid var(--line); border-radius: 16px; overflow: hidden; background: #fff; }
    .image-card-head { padding: 12px 14px; display: flex; justify-content: space-between; align-items: center; gap: 8px; border-bottom: 1px solid #eeeeF4; color: #595b70; font-size: 12px; font-weight: 800; }
    .image-card-head span:last-child { color: #9a9bac; font-size: 10px; font-weight: 650; }
    .image-stage { height: 310px; display: grid; place-items: center; padding: 12px; overflow: hidden; }
    .image-stage img { max-width: 100%; max-height: 100%; width: auto; height: auto; object-fit: contain; display: block; }
    .checkerboard {
      background-color: #fff;
      background-image: linear-gradient(45deg, #e7e7ed 25%, transparent 25%), linear-gradient(-45deg, #e7e7ed 25%, transparent 25%), linear-gradient(45deg, transparent 75%, #e7e7ed 75%), linear-gradient(-45deg, transparent 75%, #e7e7ed 75%);
      background-size: 20px 20px;
      background-position: 0 0, 0 10px, 10px -10px, -10px 0px;
    }
    .result-actions { display: flex; align-items: center; justify-content: center; gap: 11px; flex-wrap: wrap; margin-top: 18px; }
    .download-btn { min-width: 205px; }
    .download-note { margin: 11px 0 0; color: #9a9bac; font-size: 11px; text-align: center; }

    .features { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; margin-top: 20px; }
    .feature { padding: 15px 13px; border: 1px solid rgba(229,229,239,.95); border-radius: 15px; background: rgba(255,255,255,.72); display: flex; gap: 10px; align-items: flex-start; }
    .feature-icon { width: 31px; height: 31px; flex: 0 0 auto; display: grid; place-items: center; border-radius: 10px; color: var(--purple); background: #eeecff; }
    .feature strong { display: block; font-size: 11px; margin: 1px 0 4px; }
    .feature span { display: block; color: #8c8da0; font-size: 10px; line-height: 1.45; }
    footer { width: min(1000px, calc(100% - 36px)); margin: 0 auto; padding: 0 0 30px; text-align: center; color: #a0a1ae; font-size: 11px; line-height: 1.7; }

    @media (max-width: 650px) {
      .topbar { height: 70px; width: calc(100% - 28px); }
      .brand-name { font-size: 16px; }
      .privacy-pill { padding: 8px 10px; font-size: 10px; }
      main { width: calc(100% - 24px); padding: 43px 0 38px; }
      .hero { margin-bottom: 25px; }
      h1 { letter-spacing: -1.7px; }
      .hero p { font-size: 13px; }
      .workspace { padding: 15px; border-radius: 20px; }
      .dropzone { min-height: 245px; }
      .result-grid { grid-template-columns: 1fr; }
      .image-stage { height: 260px; }
      .features { grid-template-columns: 1fr; }
      .feature { padding: 12px; }
      .selected-file { gap: 11px; }
      .thumb-wrap { width: 72px; height: 70px; }
      .remove-file { width: 32px; height: 32px; }
    }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { scroll-behavior: auto !important; transition-duration: .01ms !important; animation-duration: .01ms !important; }
    }
  </style>
</head>
<body>
  <header class="topbar">
    <div class="brand" aria-label="Cutout AI home">
      <div class="brand-mark" aria-hidden="true">
        <svg width="22" height="22" viewBox="0 0 24 24" fill="none"><path d="M7 4.5h10A2.5 2.5 0 0 1 19.5 7v10a2.5 2.5 0 0 1-2.5 2.5H7A2.5 2.5 0 0 1 4.5 17V7A2.5 2.5 0 0 1 7 4.5Z" stroke="currentColor" stroke-width="1.8"/><path d="m8 15 3-3 2.2 2.2L16 10l2 2" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/><path d="m4 4 16 16" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"/></svg>
      </div>
      <div class="brand-name">STUDIO <span>AI</span></div>
    </div>
    <div class="privacy-pill"><span class="privacy-dot"></span> AI CREATOR TOOLS</div>
  </header>

  <main id="homePage" class="tool-page">
    <section class="hero home-hero">
      <div class="eyebrow">YOUR CREATIVE AI WORKSPACE</div>
      <h1>Make more.<br><span>With Studio AI.</span></h1>
      <p>Choose a tool to get started. Remove image backgrounds or separate a song into clean audio tracks.</p>
    </section>
    <section class="tool-choices">
      <button class="tool-choice" data-go="bgPage" type="button"><span class="choice-icon">✂</span><span class="choice-title">Background Remover</span><span class="choice-desc">Remove image backgrounds and export transparent PNGs.</span><span class="choice-cta">Open tool <b>→</b></span></button>
      <button class="tool-choice audio-choice" data-go="audioPage" type="button"><span class="choice-icon">♫</span><span class="choice-title">MP3 Isolator</span><span class="choice-desc">Separate vocals and instrumental audio with an AI model.</span><span class="choice-cta">Open tool <b>→</b></span></button>
    </section>
  </main>
  <main id="bgPage" class="tool-page">
    <button class="back-home" data-go="homePage" type="button">← Back to tools</button>
    <section class="hero">
      <div class="eyebrow">
        <svg width="13" height="13" viewBox="0 0 24 24" fill="none"><path d="m12 3 1.8 5.2L19 10l-5.2 1.8L12 17l-1.8-5.2L5 10l5.2-1.8L12 3Z" stroke="currentColor" stroke-width="1.7" stroke-linejoin="round"/><path d="m19 16 .9 2.1L22 19l-2.1.9L19 22l-.9-2.1L16 19l2.1-.9L19 16Z" fill="currentColor"/></svg>
        AI IMAGE BACKGROUND REMOVER
      </div>
      <h1>Keep the subject.<br /><span>Lose the background.</span></h1>
      <p>Upload an image and let AI identify the main subject. Get a clean cutout with a transparent background, ready to download as a PNG.</p>
    </section>

    <section class="workspace" aria-label="Background remover workspace">
      <div class="workspace-head">
        <h2 class="section-title">Upload your image</h2>
        <span class="step-label">STEP 01 / 02</span>
      </div>

      <div class="dropzone visible" id="dropzone" role="button" tabindex="0" aria-label="Choose or drop an image">
        <div class="upload-icon" aria-hidden="true">
          <svg width="27" height="27" viewBox="0 0 24 24" fill="none"><path d="M12 16V4m0 0L7.5 8.5M12 4l4.5 4.5M5 15.5v3A1.5 1.5 0 0 0 6.5 20h11a1.5 1.5 0 0 0 1.5-1.5v-3" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/></svg>
        </div>
        <h2>Drop your image here</h2>
        <p>or choose a file from your device</p>
        <button class="primary-btn" id="chooseBtn" type="button">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none"><path d="M12 5v14M5 12h14" stroke="currentColor" stroke-width="2" stroke-linecap="round"/></svg>
          Choose an image
        </button>
        <div class="file-note">JPG, PNG or WEBP · Up to 40 MB</div>
      </div>
      <input id="fileInput" type="file" accept="image/jpeg,image/png,image/webp" />

      <div class="selected-file" id="selectedFile">
        <div class="thumb-wrap"><img id="sourceThumb" alt="Selected image preview" /></div>
        <div class="file-meta">
          <div class="file-name" id="fileName"></div>
          <div class="file-details" id="fileDetails"></div>
        </div>
        <button class="remove-file" id="removeBtn" type="button" aria-label="Remove selected image" title="Remove image">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none"><path d="m7 7 10 10M17 7 7 17" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"/></svg>
        </button>
      </div>

      <div class="process-row" id="processRow">
        <button class="primary-btn process-btn" id="processBtn" type="button">
          <svg width="17" height="17" viewBox="0 0 24 24" fill="none"><path d="m12 2 1.8 6.2L20 10l-6.2 1.8L12 18l-1.8-6.2L4 10l6.2-1.8L12 2Z" fill="currentColor"/><path d="m19 16 .8 2.2L22 19l-2.2.8L19 22l-.8-2.2L16 19l2.2-.8L19 16Z" fill="currentColor"/></svg>
          Remove background
        </button>
      </div>

      <div class="progress-panel" id="progressPanel" role="status" aria-live="polite">
        <div class="progress-top"><span id="progressLabel">Preparing AI engine…</span><span id="progressPercent">4%</span></div>
        <div class="progress-track"><div class="progress-fill" id="progressFill"></div></div>
        <div class="progress-hint" id="progressHint">The first run downloads the AI model. It will be cached for next time.</div>
      </div>
      <div class="error-box" id="errorBox" role="alert"></div>

      <section class="result-section" id="resultSection" aria-live="polite">
        <div class="result-heading">
          <h2>Your background-free image</h2>
          <span class="success-tag">
            <svg width="12" height="12" viewBox="0 0 24 24" fill="none"><path d="m5 12 4 4L19 6" stroke="currentColor" stroke-width="2.3" stroke-linecap="round" stroke-linejoin="round"/></svg>
            Ready to download
          </span>
        </div>
        <div class="result-grid">
          <div class="image-card">
            <div class="image-card-head"><span>Original image</span><span>BEFORE</span></div>
            <div class="image-stage"><img id="beforeImage" alt="Original image" /></div>
          </div>
          <div class="image-card">
            <div class="image-card-head"><span>Transparent cutout</span><span>AFTER · PNG</span></div>
            <div class="image-stage checkerboard"><img id="afterImage" alt="Background removed image with transparency" /></div>
          </div>
        </div>
        <div class="result-actions">
          <button class="download-btn" id="downloadBtn" type="button">
            <svg width="17" height="17" viewBox="0 0 24 24" fill="none"><path d="M12 3v12m0 0 4.5-4.5M12 15l-4.5-4.5M5 20h14" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"/></svg>
            Download transparent PNG
          </button>
          <button class="secondary-btn" id="anotherBtn" type="button">Process another image</button>
        </div>
        <p class="download-note" id="outputDetails"></p>
      </section>
    </section>

    <section class="features" aria-label="Features">
      <div class="feature">
        <div class="feature-icon"><svg width="17" height="17" viewBox="0 0 24 24" fill="none"><path d="M12 3 5 6v5c0 4.5 3 8.2 7 10 4-1.8 7-5.5 7-10V6l-7-3Z" stroke="currentColor" stroke-width="1.8"/><path d="m9 12 2 2 4-4" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"/></svg></div>
        <div><strong>Private processing</strong><span>Your image is processed inside your browser, not uploaded to an image server.</span></div>
      </div>
      <div class="feature">
        <div class="feature-icon"><svg width="17" height="17" viewBox="0 0 24 24" fill="none"><path d="M4 5h16v14H4z" stroke="currentColor" stroke-width="1.8"/><path d="M8 9h8M8 12h5M8 15h8" stroke="currentColor" stroke-width="1.6" stroke-linecap="round"/></svg></div>
        <div><strong>Original dimensions</strong><span>The result keeps the source image's width and height. PNG export is lossless.</span></div>
      </div>
      <div class="feature">
        <div class="feature-icon"><svg width="17" height="17" viewBox="0 0 24 24" fill="none"><path d="M12 3v3m0 12v3M3 12h3m12 0h3M5.6 5.6l2.1 2.1m8.6 8.6 2.1 2.1m0-12.8-2.1 2.1m-8.6 8.6-2.1 2.1" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"/><circle cx="12" cy="12" r="4" stroke="currentColor" stroke-width="1.8"/></svg></div>
        <div><strong>AI-powered cutout</strong><span>AI detects a likely foreground subject and creates a transparency mask.</span></div>
      </div>
    </section>
  </main>  <main id="audioPage" class="tool-page" hidden>
    <button class="back-home" data-go="homePage" type="button">← Back to tools</button>
    <section class="hero">
      <div class="eyebrow">AI AUDIO SOURCE SEPARATION</div>
      <h1>Split your sound.<br><span>Keep every layer.</span></h1>
      <p>Upload an audio file, choose a separation mode, then preview and download the AI-generated stems.</p>
    </section>
    <section class="workspace">
      <div class="workspace-head"><h2 class="section-title">Upload your audio</h2><span class="step-label">STEP 01 / 03</span></div>
      <div class="dropzone visible" id="audioDrop" role="button" tabindex="0"><div class="upload-icon">♫</div><h2>Drop your audio here</h2><p>or choose an audio file from your device</p><button class="primary-btn" id="audioChoose" type="button">Choose audio</button><div class="file-note">MP3, WAV, FLAC, M4A, OGG · Recommended under 15 minutes</div></div>
      <input id="audioInput" type="file" accept="audio/*,.mp3,.wav,.flac,.m4a,.ogg" hidden>
      <div class="selected-file" id="audioSelected"><div class="thumb-wrap audio-thumb">♫</div><div class="file-meta"><div class="file-name" id="audioName"></div><div class="file-details" id="audioDetails"></div></div><button class="remove-file" id="audioRemove" type="button" aria-label="Remove audio">×</button></div>
      <div id="audioModeWrap" class="mode-wrap" hidden><div class="workspace-head"><h2 class="section-title">Choose separation mode</h2><span class="step-label">STEP 02 / 03</span></div>
        <label class="mode-card"><input type="radio" name="audioMode" value="two" checked><span><b>Vocals and Music</b><small>Separate the singing/voice from the instrumental backing.</small></span><span class="mode-tag">2 TRACKS</span></label>
        <label class="mode-card mode-unavailable"><input type="radio" name="audioMode" value="four"><span><b>Vocal and All Instrument</b><small>Vocals, bass, drums and other instruments as separate tracks.</small></span><span class="mode-tag">4 TRACKS</span></label>
        <p class="mode-note">Four-stem separation requires a different, larger AI model/runtime and is not enabled in this single-file build. The two-stem mode uses a real AI separation model.</p>
        <div class="process-row visible"><button class="primary-btn process-btn" id="audioIsolate">✦ Isolate audio</button></div>
      </div>
      <div class="audio-progress" id="audioProgress" hidden><div class="progress-top"><span id="audioProgressLabel">Preparing AI model…</span><span id="audioProgressPct">0%</span></div><div class="progress-track"><div class="progress-fill" id="audioProgressFill"></div></div><p class="progress-hint" id="audioProgressHint">First use downloads the model (around 30 MB); later runs may reuse the browser cache.</p></div>
      <div class="error-box" id="audioError"></div>
      <section id="audioResults" class="audio-results" hidden>
        <div class="result-heading"><h2>Your separated tracks</h2><span class="success-tag">AI separation complete</span></div>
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
        <p class="download-note">Hover over either waveform to move the shared playhead across both tracks. Click or drag to play both from that exact position. Adjust each track's volume independently. Press Space to play or pause.</p>
      </section>
    </section>
  </main>



  <style>
    [hidden]{display:none!important}.tool-page{animation:pageIn .28s ease both}@keyframes pageIn{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}
    .home-hero{padding-top:34px}.tool-choices{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:18px;margin:30px auto 10px;max-width:850px}
    .tool-choice{min-height:245px;text-align:left;padding:28px;border:1px solid #e6e5f1;border-radius:24px;background:rgba(255,255,255,.9);box-shadow:var(--shadow);display:flex;flex-direction:column;align-items:flex-start;transition:.2s}
    .tool-choice:hover{transform:translateY(-4px);border-color:#b9b2ff;box-shadow:0 24px 60px rgba(65,55,150,.14)}.choice-icon{width:54px;height:54px;display:grid;place-items:center;border-radius:17px;background:#eeecff;color:var(--purple);font-size:28px;margin-bottom:22px}.audio-choice .choice-icon{background:#e7f8f5;color:#159b82}
    .choice-title{font-size:21px;font-weight:850;letter-spacing:-.5px}.choice-desc{font-size:13px;color:var(--muted);line-height:1.6;margin-top:9px;max-width:290px}.choice-cta{margin-top:auto;padding-top:22px;color:var(--purple);font-size:13px;font-weight:850}.choice-cta b{margin-left:6px}
    .back-home{border:1px solid #e6e5f1;background:#fff;color:#62637a;padding:10px 14px;border-radius:11px;font-weight:750;font-size:12px;margin:0 0 18px}.mode-wrap{margin-top:24px}.mode-card{display:flex;align-items:center;gap:13px;padding:16px;border:1px solid var(--line);border-radius:15px;margin-top:10px;cursor:pointer;background:#fff}.mode-card:has(input:checked){border-color:#9187ff;background:#faf9ff;box-shadow:0 0 0 2px #eeecff}.mode-card input{accent-color:var(--purple);width:17px;height:17px}.mode-card span:nth-child(2){flex:1}.mode-card b,.mode-card small{display:block}.mode-card b{font-size:13px}.mode-card small{font-size:11px;color:var(--muted);margin-top:5px;line-height:1.5}.mode-tag{font-size:10px;font-weight:850;color:#7770d9;background:#eeecff;border-radius:99px;padding:6px 9px;white-space:nowrap}.mode-unavailable{opacity:.68}.mode-note{font-size:11px;line-height:1.6;color:#8a6b36;background:#fff9ed;border:1px solid #f4e6c8;padding:11px 13px;border-radius:11px;margin:13px 0 0}.audio-thumb{font-size:28px;color:var(--purple)}.audio-progress{margin-top:20px;padding:17px;border:1px solid #e9e7ff;border-radius:15px;background:#faf9ff}.audio-progress .progress-hint{font-size:11px;color:#9293a4}.audio-results{margin-top:26px;padding-top:22px;border-top:1px solid var(--line)}.track-list{display:grid;gap:13px}.track-card{border:1px solid var(--line);border-radius:16px;padding:15px;background:#fff}.track-top{display:flex;align-items:center;justify-content:space-between;gap:10px;margin-bottom:12px}.track-title{font-size:13px;font-weight:850}.track-download{font-size:11px;font-weight:800;color:var(--purple);text-decoration:none}.track-card audio{width:100%;height:38px}.wave{width:100%;height:48px;display:block;background:#faf9ff;border-radius:8px;margin:10px 0}.track-meta{font-size:10px;color:#9697a8;margin-top:8px}
    @media(max-width:650px){.tool-choices{grid-template-columns:1fr}.tool-choice{min-height:210px;padding:22px}.mode-card{align-items:flex-start}.mode-tag{font-size:9px}}

    /* Dark synchronized stem mixer inspired by the supplied reference video */
    .audio-results{margin-top:26px;padding-top:22px;border-top:1px solid var(--line)}
    .mixer-panel{overflow:hidden;border:1px solid #292633;border-radius:13px;background:#17151d;box-shadow:0 16px 38px rgba(15,13,24,.18)}
    .track-list{display:grid;gap:0;background:#17151d}
    .track-card{display:grid;grid-template-columns:190px minmax(0,1fr);gap:0;align-items:stretch;min-width:0;min-height:88px;padding:0 16px 0 0;border:0;border-bottom:1px solid #292633;border-radius:0;background:#17151d}
    .track-side{grid-column:1;grid-row:1;display:grid;grid-template-columns:minmax(0,1fr) 82px;align-items:center;gap:5px;min-width:0;padding:10px 8px 10px 15px;background:#1c1a24}
    .track-main{grid-column:2;grid-row:1;min-width:0;display:flex;flex-direction:column;justify-content:center}
    .track-top{display:flex;flex-direction:column;align-items:flex-start;justify-content:center;gap:9px;min-width:0;margin:0;padding:0;background:transparent}
    .track-title{font-size:13px;font-weight:750;letter-spacing:.1px;color:#f3f1fa;line-height:1.2}
    .track-download{justify-self:start;font-size:9px;font-weight:800;color:#a9a2d9;text-decoration:none;white-space:nowrap}
    .track-download:hover{color:#fff;text-decoration:underline}
    .track-volume{display:flex;align-items:center;justify-content:flex-start;gap:5px;padding:0;min-width:0}
    .volume-fader{width:54px;height:22px;flex:0 0 54px;position:relative;display:flex;align-items:center;justify-content:center;outline:none;touch-action:none;cursor:ew-resize;pointer-events:auto}
    .volume-fader:focus-visible{border-radius:5px;box-shadow:0 0 0 2px #a69dff}
    .fader-rail{position:relative;width:56px;height:4px;border-radius:99px;background:#777383;box-shadow:none}
    .fader-fill{position:absolute;left:0;top:0;bottom:0;width:66.6667%;height:100%;border-radius:99px;background:#d8d4ed}
    .fader-knob{position:absolute;top:50%;left:66.6667%;bottom:auto;width:10px;height:19px;border:1px solid #c9c6d4;border-radius:2px;background:#f6f5fb;box-shadow:0 1px 4px rgba(0,0,0,.35);transform:translate(-50%,-50%)}
    .volume-readout{width:25px;flex:0 0 25px;color:#aaa6b8;font-size:8px;text-align:right;font-variant-numeric:tabular-nums;pointer-events:none}
    .wave-wrap{grid-column:2;grid-row:1;align-self:center;height:65px;position:relative;overflow:hidden;border:0;border-radius:0;background:#27232f;cursor:crosshair;touch-action:pan-y;user-select:none;margin:10px 0}
    .track-card.music-track .wave-wrap{background:#247b4c}
    .track-card.vocal-track .wave-wrap{background:#342b66}
    .wave{width:100%;height:100%;display:block;margin:0;background:transparent;border-radius:0;pointer-events:none}
    .wave-cursor{position:absolute;top:0;bottom:0;left:0;width:1px;background:rgba(255,255,255,.92);box-shadow:0 0 0 1px rgba(10,9,18,.28);opacity:0;pointer-events:none;z-index:2}
    .wave-hover-time{position:absolute;top:-1px;left:5px;padding:3px 6px;border-radius:6px;background:rgba(18,16,25,.86);color:#fff;font-size:9px;font-weight:800;opacity:0;pointer-events:none;z-index:3;font-variant-numeric:tabular-nums;white-space:nowrap}
    .wave-wrap.is-hovering .wave-cursor,.wave-wrap.is-hovering .wave-hover-time{opacity:1}
    .track-meta{display:none}
    .master-transport{display:flex;align-items:center;gap:16px;min-height:64px;padding:10px 16px;background:#17151d}
    .master-play{width:88px;min-width:88px;height:42px;min-height:42px;border:0;border-radius:22px;padding:0 15px;color:#f9f8ff;background:#302b3b;box-shadow:none;font-size:12px;font-weight:850;display:inline-flex;align-items:center;justify-content:center;gap:9px}
    .master-play:hover{background:#3a3448;transform:none}
    .master-play:focus-visible{outline:2px solid #a79cff;outline-offset:3px}
    .play-symbol{font-size:14px;line-height:1}.play-label{font-size:11px}
    .master-timeline{flex:1;min-width:90px}
    .master-times{display:flex;justify-content:space-between;color:#aaa6b8;font-size:10px;font-weight:750;font-variant-numeric:tabular-nums;margin-bottom:4px}
    .master-seek{display:block;width:100%;height:15px;margin:0;accent-color:#9b91ff;cursor:pointer}
    .sync-chip{flex:0 0 auto;padding:7px 9px;border-radius:999px;background:#223b30;color:#78dba3;font-size:9px;font-weight:900;letter-spacing:.5px}
    .audio-results .download-note{line-height:1.65;color:#9291a2}
    @media(max-width:700px){
      .track-card{grid-template-columns:158px minmax(0,1fr);padding-right:8px;min-height:82px}
      .track-side{grid-template-columns:minmax(0,1fr) 77px;gap:3px;padding:9px 5px 9px 9px}
      .track-top{padding:0;gap:8px}
      .track-volume{padding:0;gap:2px}
      .volume-fader{width:49px;flex-basis:49px}
      .fader-rail{width:45px}
      .wave-wrap{height:60px}
      .master-transport{gap:10px;padding:9px 10px}
      .master-play{width:75px;min-width:75px;padding:0 10px}
      .sync-chip{display:none}
    }
    @media(max-width:420px){
      .track-card{grid-template-columns:140px minmax(0,1fr);padding-right:6px}
      .track-side{grid-template-columns:minmax(0,1fr) 73px;padding:8px 4px 8px 7px;gap:2px}
      .track-top{padding:0}
      .track-title{font-size:11px}
      .track-volume{padding:0;gap:1px}
      .volume-fader{width:45px;flex-basis:45px}
      .fader-rail{width:41px}
      .wave-wrap{height:54px}
      .master-play{width:66px;min-width:66px;font-size:10px;gap:6px}
    }
  </style>

  <footer>Studio AI runs in a modern browser. Image and audio results depend on the source file and available device performance.</footer>

  <script type="module">
    const $ = (id) => document.getElementById(id);
    const MAX_FILE_BYTES = 40 * 1024 * 1024;

    const fileInput = $('fileInput');
    const dropzone = $('dropzone');
    const chooseBtn = $('chooseBtn');
    const selectedFile = $('selectedFile');
    const sourceThumb = $('sourceThumb');
    const fileName = $('fileName');
    const fileDetails = $('fileDetails');
    const processRow = $('processRow');
    const processBtn = $('processBtn');
    const progressPanel = $('progressPanel');
    const progressLabel = $('progressLabel');
    const progressPercent = $('progressPercent');
    const progressFill = $('progressFill');
    const progressHint = $('progressHint');
    const errorBox = $('errorBox');
    const resultSection = $('resultSection');
    const beforeImage = $('beforeImage');
    const afterImage = $('afterImage');
    const downloadBtn = $('downloadBtn');
    const anotherBtn = $('anotherBtn');
    const outputDetails = $('outputDetails');

    let selectedBlob = null;
    let sourceUrl = null;
    let resultUrl = null;
    let resultBlob = null;
    let isProcessing = false;
    let currentWidth = 0;
    let currentHeight = 0;

    function setVisible(element, visible) {
      element.classList.toggle('visible', Boolean(visible));
    }

    function formatBytes(bytes) {
      if (bytes < 1024) return `${bytes} B`;
      if (bytes < 1024 * 1024) return `${(bytes / 1024).toFixed(1)} KB`;
      return `${(bytes / (1024 * 1024)).toFixed(2)} MB`;
    }

    function safeBaseName(name) {
      const base = name.replace(/\.[^/.]+$/, '').trim() || 'image';
      return base.replace(/[\\/:*?"<>|]+/g, '-').slice(0, 90);
    }

    function clearObjectUrls() {
      if (sourceUrl) URL.revokeObjectURL(sourceUrl);
      if (resultUrl) URL.revokeObjectURL(resultUrl);
      sourceUrl = null;
      resultUrl = null;
    }

    function resetResult() {
      resultBlob = null;
      if (resultUrl) URL.revokeObjectURL(resultUrl);
      resultUrl = null;
      afterImage.removeAttribute('src');
      beforeImage.removeAttribute('src');
      outputDetails.textContent = '';
      setVisible(resultSection, false);
    }

    function showError(message) {
      errorBox.textContent = message;
      setVisible(errorBox, true);
    }

    function clearError() {
      errorBox.textContent = '';
      setVisible(errorBox, false);
    }

    function setProgress(percent, label, hint) {
      const safePercent = Math.max(3, Math.min(100, Math.round(percent)));
      progressFill.style.width = `${safePercent}%`;
      progressPercent.textContent = `${safePercent}%`;
      progressLabel.textContent = label;
      if (hint) progressHint.textContent = hint;
    }

    function setBusy(busy) {
      isProcessing = busy;
      processBtn.disabled = busy;
      chooseBtn.disabled = busy;
      $('removeBtn').disabled = busy;
      anotherBtn.disabled = busy;
      processBtn.innerHTML = busy
        ? '<span class="spinner" aria-hidden="true"></span> Processing image…'
        : '<svg width="17" height="17" viewBox="0 0 24 24" fill="none"><path d="m12 2 1.8 6.2L20 10l-6.2 1.8L12 18l-1.8-6.2L4 10l6.2-1.8L12 2Z" fill="currentColor"/><path d="m19 16 .8 2.2L22 19l-2.2.8L19 22l-.8-2.2L16 19l2.2-.8L19 16Z" fill="currentColor"/></svg> Remove background';
    }

    function loadSelectedFile(file) {
      clearError();
      if (isProcessing) return;
      if (!file) return;

      const allowed = ['image/jpeg', 'image/png', 'image/webp'];
      if (!allowed.includes(file.type)) {
        showError('Please upload a JPG, PNG or WEBP image.');
        return;
      }
      if (file.size > MAX_FILE_BYTES) {
        showError('This image is larger than 40 MB. Please choose a smaller image to avoid running out of browser memory.');
        return;
      }

      resetResult();
      if (sourceUrl) URL.revokeObjectURL(sourceUrl);
      selectedBlob = file;
      sourceUrl = URL.createObjectURL(file);
      sourceThumb.src = sourceUrl;
      sourceThumb.onload = () => {
        currentWidth = sourceThumb.naturalWidth;
        currentHeight = sourceThumb.naturalHeight;
        fileDetails.textContent = `${currentWidth.toLocaleString()} × ${currentHeight.toLocaleString()} px · ${formatBytes(file.size)}`;
      };
      sourceThumb.onerror = () => showError('The selected image could not be opened. Please try another image.');
      fileName.textContent = file.name;
      fileDetails.textContent = `Loading image details… · ${formatBytes(file.size)}`;
      setVisible(dropzone, false);
      setVisible(selectedFile, true);
      setVisible(processRow, true);
      setVisible(progressPanel, false);
      processBtn.disabled = false;
      fileInput.value = '';
    }

    function restoreUploadState() {
      if (isProcessing) return;
      selectedBlob = null;
      resetResult();
      if (sourceUrl) URL.revokeObjectURL(sourceUrl);
      sourceUrl = null;
      sourceThumb.removeAttribute('src');
      setVisible(selectedFile, false);
      setVisible(processRow, false);
      setVisible(progressPanel, false);
      setVisible(dropzone, true);
      clearError();
      fileInput.value = '';
    }

    chooseBtn.addEventListener('click', (event) => {
      event.stopPropagation();
      if (!isProcessing) fileInput.click();
    });
    dropzone.addEventListener('click', () => { if (!isProcessing) fileInput.click(); });
    dropzone.addEventListener('keydown', (event) => {
      if ((event.key === 'Enter' || event.key === ' ') && !isProcessing) {
        event.preventDefault();
        fileInput.click();
      }
    });
    fileInput.addEventListener('change', (event) => loadSelectedFile(event.target.files?.[0]));
    $('removeBtn').addEventListener('click', restoreUploadState);
    anotherBtn.addEventListener('click', restoreUploadState);

    ['dragenter', 'dragover'].forEach((eventName) => {
      dropzone.addEventListener(eventName, (event) => {
        event.preventDefault();
        event.stopPropagation();
        if (!isProcessing) dropzone.classList.add('dragover');
      });
    });
    ['dragleave', 'drop'].forEach((eventName) => {
      dropzone.addEventListener(eventName, (event) => {
        event.preventDefault();
        event.stopPropagation();
        dropzone.classList.remove('dragover');
      });
    });
    dropzone.addEventListener('drop', (event) => {
      if (isProcessing) return;
      const file = event.dataTransfer?.files?.[0];
      if (file) loadSelectedFile(file);
    });

    processBtn.addEventListener('click', async () => {
      if (!selectedBlob || isProcessing) return;
      clearError();
      resetResult();
      setVisible(progressPanel, true);
      setBusy(true);
      setProgress(4, 'Starting the AI engine…', 'Your image stays in this browser. The AI model may need to download the first time.');

      try {
        // Load the real client-side AI background-removal engine only when needed.
        const module = await import('https://cdn.jsdelivr.net/npm/@imgly/background-removal@1.7.0/+esm');
        const removeBackground = module.removeBackground || module.default;
        if (typeof removeBackground !== 'function') {
          throw new Error('The background-removal engine could not be initialized.');
        }

        const config = {
          model: 'isnet',
          device: 'cpu',
          output: {
            format: 'image/png',
            quality: 1
          },
          progress: (key, current, total) => {
            if (typeof total === 'number' && total > 0 && typeof current === 'number') {
              const fraction = Math.max(0, Math.min(1, current / total));
              const percent = Math.round(6 + fraction * 62);
              setProgress(percent, 'Loading AI model…', 'The model is being prepared in your browser. It is normally cached after the first run.');
            }
            if (typeof key === 'string' && key.startsWith('compute:')) {
              const stages = {
                'compute:decode': [72, 'Reading your image…'],
                'compute:inference': [80, 'AI is detecting the main subject…'],
                'compute:mask': [91, 'Refining the subject cutout…'],
                'compute:encode': [97, 'Creating your transparent PNG…']
              };
              const stage = stages[key];
              if (stage) setProgress(stage[0], stage[1], 'Keep this tab open while the image is being processed.');
            }
          }
        };

        const output = await removeBackground(selectedBlob, config);
        if (!(output instanceof Blob) || output.size === 0) {
          throw new Error('The AI did not return a valid image. Please try again with another file.');
        }

        resultBlob = output;
        resultUrl = URL.createObjectURL(output);
        beforeImage.src = sourceUrl;
        afterImage.src = resultUrl;
        afterImage.onload = () => {
          const width = afterImage.naturalWidth;
          const height = afterImage.naturalHeight;
          const sameSize = width === currentWidth && height === currentHeight;
          outputDetails.textContent = `${width.toLocaleString()} × ${height.toLocaleString()} px · ${formatBytes(output.size)} · ${sameSize ? 'Original dimensions preserved' : 'Output dimensions reported by AI engine'}`;
          setVisible(resultSection, true);
          resultSection.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
        };
        setProgress(100, 'Background removed successfully!', 'Your PNG is ready. The checkerboard indicates transparent pixels.');
        setVisible(resultSection, true);
      } catch (error) {
        console.error('Cutout AI error:', error);
        const message = error?.message || String(error);
        showError(`Could not process this image. ${message} Check your internet connection, then try again in an up-to-date Chrome or Edge browser. Very large images may also exceed your device's available memory.`);
        setVisible(progressPanel, false);
      } finally {
        setBusy(false);
      }
    });

    downloadBtn.addEventListener('click', () => {
      if (!resultBlob || !resultUrl || !selectedBlob) return;
      const link = document.createElement('a');
      link.href = resultUrl;
      link.download = `${safeBaseName(selectedBlob.name)}-no-background.png`;
      document.body.appendChild(link);
      link.click();
      link.remove();
    });

    // Keep the page from navigating away when a file is dropped outside the dropzone.
    window.addEventListener('dragover', (event) => event.preventDefault());
    window.addEventListener('drop', (event) => event.preventDefault());
    window.addEventListener('beforeunload', clearObjectUrls);
  </script>

<script type="module">
const byId = id => document.getElementById(id);

function showPage(id) {
  document.querySelectorAll('.tool-page').forEach(page => page.hidden = true);
  byId(id).hidden = false;
  window.scrollTo({ top: 0, behavior: 'smooth' });
  history.replaceState(null, '', '#' + (id === 'homePage' ? 'home' : id === 'bgPage' ? 'background-remover' : 'mp3-isolator'));
}
document.querySelectorAll('[data-go]').forEach(button => button.addEventListener('click', () => showPage(button.dataset.go)));

const audioInput = byId('audioInput');
const audioDrop = byId('audioDrop');
const audioChoose = byId('audioChoose');
let audioFile = null;
let audioUrl = null;
let stemUrls = [];
let outputUrls = [];
let audioContext = null;
let decodedTracks = [];
let sourceNodes = [];
let gainNodes = [];
let isPlaying = false;
let playStartAt = 0;
let playStartOffset = 0;
let pausedAt = 0;
let fullDuration = 0;
let rafId = 0;
let dragSeek = null;
let hoverFraction = null;
let animationLastUpdate = 0;

const fmt = n => n < 1048576 ? (n / 1024).toFixed(1) + ' KB' : (n / 1048576).toFixed(2) + ' MB';
const timeFmt = value => {
  const seconds = Math.max(0, Math.floor(value || 0));
  return String(Math.floor(seconds / 60)).padStart(2, '0') + ':' + String(seconds % 60).padStart(2, '0');
};
function audioErr(message) {
  const box = byId('audioError');
  box.textContent = message;
  box.classList.add('visible');
}
function clearAudioErr() {
  const box = byId('audioError');
  box.textContent = '';
  box.classList.remove('visible');
}
function setAudioProgress(percent, title, hint) {
  const safe = Math.max(0, Math.min(100, Math.round(percent)));
  byId('audioProgressFill').style.width = safe + '%';
  byId('audioProgressPct').textContent = safe + '%';
  byId('audioProgressLabel').textContent = title;
  if (hint) byId('audioProgressHint').textContent = hint;
}
function currentPosition() {
  if (!isPlaying || !audioContext) return pausedAt;
  const now = audioContext.currentTime;
  if (now < playStartAt) return playStartOffset;
  return Math.min(fullDuration, playStartOffset + now - playStartAt);
}
function updateCursors(fraction, show = true) {
  const percent = Math.max(0, Math.min(1, fraction)) * 100;
  const time = timeFmt(percent / 100 * fullDuration);
  document.querySelectorAll('.wave-wrap').forEach(wrap => {
    const cursor = wrap.querySelector('.wave-cursor');
    const tip = wrap.querySelector('.wave-hover-time');
    if (cursor) cursor.style.left = percent + '%';
    if (tip) {
      tip.textContent = time;
      tip.style.left = Math.max(1, Math.min(90, percent)) + '%';
    }
    wrap.classList.toggle('is-hovering', Boolean(show));
  });
}
function updateTransport() {
  const position = currentPosition();
  byId('masterCurrent').textContent = timeFmt(position);
  byId('masterDuration').textContent = timeFmt(fullDuration);
  byId('masterSeek').value = String(fullDuration ? Math.round(position / fullDuration * 1000) : 0);
  if (fullDuration && hoverFraction === null) {
    updateCursors(position / fullDuration, isPlaying);
    document.querySelectorAll('.wave-hover-time').forEach(tip => { tip.textContent = timeFmt(position); });
  }
}
function stopSources() {
  for (const source of sourceNodes) {
    try { source.stop(); } catch (_) {}
    try { source.disconnect(); } catch (_) {}
  }
  sourceNodes = [];
}
function stopPlayback(preservePosition = true) {
  if (preservePosition && isPlaying) pausedAt = currentPosition();
  isPlaying = false;
  cancelAnimationFrame(rafId);
  stopSources();
  byId('masterPlay').innerHTML = '<span class="play-symbol">▶</span><span class="play-label">Play</span>';
  byId('masterPlay').setAttribute('aria-label', 'Play both tracks');
  updateTransport();
}
async function startPlayback(offset = pausedAt) {
  if (!decodedTracks.length) return;
  if (!audioContext) audioContext = new (window.AudioContext || window.webkitAudioContext)();
  await audioContext.resume();
  const safeOffset = Math.max(0, Math.min(fullDuration, offset));
  if (safeOffset >= fullDuration - 0.025) offset = 0;
  else offset = safeOffset;
  stopSources();
  gainNodes.forEach(node => { try { node.disconnect(); } catch (_) {} });
  gainNodes = decodedTracks.map(track => {
    const gain = audioContext.createGain();
    gain.gain.value = track.volume;
    gain.connect(audioContext.destination);
    return gain;
  });
  const commonStart = audioContext.currentTime + 0.045;
  sourceNodes = decodedTracks.map((track, index) => {
    const source = audioContext.createBufferSource();
    source.buffer = track.buffer;
    source.connect(gainNodes[index]);
    if (offset < track.buffer.duration) source.start(commonStart, offset);
    return source;
  });
  playStartAt = commonStart;
  playStartOffset = offset;
  pausedAt = offset;
  isPlaying = true;
  byId('masterPlay').innerHTML = '<span class="play-symbol">Ⅱ</span><span class="play-label">Pause</span>';
  byId('masterPlay').setAttribute('aria-label', 'Pause both tracks');
  cancelAnimationFrame(rafId);
  animatePlayback();
}
function animatePlayback(timestamp = 0) {
  if (!isPlaying) return;
  // Keep canvas/UI updates smooth without doing unnecessary work every frame.
  if (timestamp - animationLastUpdate > 25) {
    pausedAt = currentPosition();
    updateTransport();
    animationLastUpdate = timestamp;
  }
  if (currentPosition() >= fullDuration - 0.01) {
    stopPlayback(false);
    pausedAt = 0;
    updateTransport();
    return;
  }
  rafId = requestAnimationFrame(animatePlayback);
}
async function togglePlayback() {
  if (!decodedTracks.length) return;
  if (isPlaying) stopPlayback(true);
  else await startPlayback(pausedAt);
}
async function seekAndPlay(seconds) {
  const position = Math.max(0, Math.min(fullDuration, seconds));
  if (isPlaying) stopPlayback(false);
  pausedAt = position;
  // Clear hover preview so the shared playhead follows playback after seeking.
  hoverFraction = null;
  updateCursors(fullDuration ? position / fullDuration : 0, true);
  updateTransport();
  await startPlayback(position);
}

byId('masterPlay').addEventListener('click', () => {
  togglePlayback().catch(error => {
    console.error(error);
    audioErr('Playback could not start. Try refreshing the page and using the latest Chrome or Edge.');
  });
});
let masterSeekWasPlaying = false;
const beginMasterSeek = () => {
  masterSeekWasPlaying = isPlaying;
  if (isPlaying) stopPlayback(true);
};
byId('masterSeek').addEventListener('pointerdown', beginMasterSeek);
byId('masterSeek').addEventListener('keydown', beginMasterSeek);
byId('masterSeek').addEventListener('input', () => {
  const target = Number(byId('masterSeek').value) / 1000 * fullDuration;
  pausedAt = target;
  updateCursors(fullDuration ? target / fullDuration : 0, true);
  byId('masterCurrent').textContent = timeFmt(target);
});
byId('masterSeek').addEventListener('change', () => {
  const target = Number(byId('masterSeek').value) / 1000 * fullDuration;
  pausedAt = target;
  updateTransport();
  if (masterSeekWasPlaying) startPlayback(target).catch(console.error);
  masterSeekWasPlaying = false;
});

function setFader(trackIndex, fraction) {
  const level = Math.max(0, Math.min(1.5, fraction));
  const track = decodedTracks[trackIndex];
  if (!track) return;
  track.volume = level;
  const fader = document.querySelector(`[data-fader="${trackIndex}"]`);
  if (fader) {
    const normalized = level / 1.5 * 100;
    fader.querySelector('.fader-fill').style.width = normalized + '%';
    fader.querySelector('.fader-knob').style.left = normalized + '%';
    fader.setAttribute('aria-valuenow', String(Math.round(level * 100)));
    fader.setAttribute('aria-valuetext', Math.round(level * 100) + ' percent');
    fader.parentElement.querySelector('.volume-readout').textContent = Math.round(level * 100) + '%';
  }
  if (gainNodes[trackIndex] && audioContext) {
    gainNodes[trackIndex].gain.setTargetAtTime(level, audioContext.currentTime, 0.012);
  }
}
function attachFader(fader, trackIndex) {
  const fractionFromEvent = event => {
    const rect = fader.getBoundingClientRect();
    return Math.max(0, Math.min(1, (event.clientX - rect.left) / rect.width));
  };
  const apply = event => setFader(trackIndex, fractionFromEvent(event) * 1.5);
  fader.addEventListener('pointerdown', event => {
    event.preventDefault();
    fader.setPointerCapture?.(event.pointerId);
    apply(event);
  });
  fader.addEventListener('pointermove', event => {
    if (event.buttons || event.pressure > 0) apply(event);
  });
  fader.addEventListener('keydown', event => {
    let next = decodedTracks[trackIndex]?.volume ?? 1;
    if (event.key === 'ArrowRight' || event.key === 'ArrowUp') next += 0.05;
    else if (event.key === 'ArrowLeft' || event.key === 'ArrowDown') next -= 0.05;
    else if (event.key === 'Home') next = 0;
    else if (event.key === 'End') next = 1.5;
    else return;
    event.preventDefault();
    setFader(trackIndex, next);
  });
}
function drawWave(canvas, buffer) {
  const dpr = Math.max(1, window.devicePixelRatio || 1);
  const width = Math.max(260, Math.floor(canvas.getBoundingClientRect().width));
  const height = Math.max(60, Math.floor(canvas.getBoundingClientRect().height));
  canvas.width = Math.floor(width * dpr);
  canvas.height = Math.floor(height * dpr);
  const ctx = canvas.getContext('2d');
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
  ctx.clearRect(0, 0, width, height);
  const channels = Array.from({ length: buffer.numberOfChannels }, (_, index) => buffer.getChannelData(index));
  const bars = Math.max(80, Math.floor(width / 2.5));
  const samplesPerBar = Math.max(1, Math.floor(buffer.length / bars));
  const peaks = new Float32Array(bars);
  let peakMax = 0;
  for (let x = 0; x < bars; x++) {
    const start = x * samplesPerBar;
    const end = Math.min(buffer.length, start + samplesPerBar);
    let peak = 0;
    for (let i = start; i < end; i += 2) {
      for (const channel of channels) peak = Math.max(peak, Math.abs(channel[i] || 0));
    }
    peaks[x] = peak;
    peakMax = Math.max(peakMax, peak);
  }
  const scale = peakMax > 0 ? 0.9 / peakMax : 1;
  const center = height / 2;
  const step = width / bars;
  const gradient = ctx.createLinearGradient(0, 0, 0, height);
  if (canvas.dataset.trackType === 'music') {
    gradient.addColorStop(0, '#52f19a');
    gradient.addColorStop(1, '#20c96f');
  } else {
    gradient.addColorStop(0, '#a394ff');
    gradient.addColorStop(1, '#7764e8');
  }
  ctx.fillStyle = gradient;
  for (let x = 0; x < bars; x++) {
    const amplitude = peaks[x] * scale;
    const barHeight = Math.max(2.5, amplitude * (height * 0.82));
    ctx.fillRect(x * step, center - barHeight / 2, Math.max(1.1, step * 0.58), barHeight);
  }
}
function makeTrackCard(track, index, baseName) {
  const card = document.createElement('article');
  card.className = `track-card ${track.kind}-track`;

  const side = document.createElement('div');
  side.className = 'track-side';

  const top = document.createElement('div');
  top.className = 'track-top';
  const title = document.createElement('span');
  title.className = 'track-title';
  title.textContent = track.name;
  const download = document.createElement('a');
  download.className = 'track-download';
  download.href = track.downloadUrl;
  download.download = `${baseName}-${track.name.toLowerCase().replace(/[^a-z0-9]+/g, '-')}.wav`;
  download.textContent = '↓ Save WAV';
  top.append(title, download);

  const volume = document.createElement('div');
  volume.className = 'track-volume';
  const fader = document.createElement('div');
  fader.className = 'volume-fader';
  fader.dataset.fader = String(index);
  fader.setAttribute('role', 'slider');
  fader.setAttribute('tabindex', '0');
  fader.setAttribute('aria-label', `${track.name} volume`);
  fader.setAttribute('aria-valuemin', '0');
  fader.setAttribute('aria-valuemax', '150');
  fader.setAttribute('aria-valuenow', '100');
  fader.innerHTML = '<div class="fader-rail"><div class="fader-fill" style="width:66.6667%"></div><div class="fader-knob" style="left:66.6667%"></div></div>';
  const readout = document.createElement('span');
  readout.className = 'volume-readout';
  readout.textContent = '100%';
  volume.append(fader, readout);
  side.append(top, volume);

  const main = document.createElement('div');
  main.className = 'track-main';
  const waveWrap = document.createElement('div');
  waveWrap.className = 'wave-wrap';
  waveWrap.setAttribute('role', 'slider');
  waveWrap.setAttribute('tabindex', '0');
  waveWrap.setAttribute('aria-label', `${track.name} waveform. Hover to move the shared playhead; click to play both tracks from that position.`);
  waveWrap.setAttribute('aria-valuemin', '0');
  waveWrap.setAttribute('aria-valuemax', String(Math.round(fullDuration)));
  waveWrap.setAttribute('aria-valuenow', '0');

  const canvas = document.createElement('canvas');
  canvas.className = 'wave';
  canvas.dataset.trackType = track.kind;
  const cursor = document.createElement('div');
  cursor.className = 'wave-cursor';
  const timeTip = document.createElement('div');
  timeTip.className = 'wave-hover-time';
  waveWrap.append(canvas, cursor, timeTip);

  const seekFraction = event => {
    const rect = waveWrap.getBoundingClientRect();
    return Math.max(0, Math.min(1, (event.clientX - rect.left) / rect.width));
  };
  const showPosition = event => {
    const fraction = seekFraction(event);
    hoverFraction = fraction;
    updateCursors(fraction, true);
    document.querySelectorAll('.wave-wrap').forEach(wrap => {
      wrap.setAttribute('aria-valuenow', String(Math.round(fraction * fullDuration)));
    });
  };
  waveWrap.addEventListener('pointermove', event => {
    showPosition(event);
    if (event.buttons === 1 && waveWrap.dataset.scrubbing === '1') {
      pausedAt = seekFraction(event) * fullDuration;
      updateTransport();
    }
  });
  waveWrap.addEventListener('pointerdown', event => {
    if (event.button !== 0) return;
    event.preventDefault();
    waveWrap.setPointerCapture?.(event.pointerId);
    waveWrap.dataset.scrubbing = '1';
    const fraction = seekFraction(event);
    hoverFraction = fraction;
    pausedAt = fraction * fullDuration;
    if (isPlaying) stopPlayback(false);
    updateCursors(fraction, true);
    updateTransport();
  });
  waveWrap.addEventListener('pointerup', event => {
    if (waveWrap.dataset.scrubbing !== '1') return;
    delete waveWrap.dataset.scrubbing;
    const target = seekFraction(event) * fullDuration;
    seekAndPlay(target).catch(error => {
      console.error(error);
      audioErr('Could not seek the synchronized tracks. Please try again.');
    });
  });
  waveWrap.addEventListener('pointercancel', () => { delete waveWrap.dataset.scrubbing; });
  waveWrap.addEventListener('pointerleave', () => {
    if (hoverFraction !== null && !document.querySelector('.wave-wrap[data-scrubbing="1"]')) {
      hoverFraction = null;
      updateCursors(fullDuration ? currentPosition() / fullDuration : 0, isPlaying);
    }
  });
  waveWrap.addEventListener('keydown', event => {
    if (event.key === 'ArrowLeft' || event.key === 'ArrowRight') {
      event.preventDefault();
      const step = event.shiftKey ? 10 : 2;
      seekAndPlay(pausedAt + (event.key === 'ArrowRight' ? step : -step)).catch(console.error);
    } else if (event.key === 'Home') {
      event.preventDefault(); seekAndPlay(0).catch(console.error);
    } else if (event.key === 'End') {
      event.preventDefault(); seekAndPlay(fullDuration).catch(console.error);
    }
  });

  const meta = document.createElement('div');
  meta.className = 'track-meta';
  meta.textContent = `${track.buffer.sampleRate.toLocaleString()} Hz · ${track.buffer.numberOfChannels} channel(s) · ${fmt(track.blob.size)} WAV`;
  main.append(waveWrap, meta);
  card.append(side, main);
  attachFader(fader, index);
  drawWave(canvas, track.buffer);
  return card;
}
function clearPlaybackResources() {
  stopPlayback(false);
  decodedTracks = [];
  gainNodes = [];
  pausedAt = 0;
  fullDuration = 0;
  if (audioContext) {
    audioContext.close().catch(() => {});
    audioContext = null;
  }
  byId('trackList').innerHTML = '';
  byId('masterCurrent').textContent = '00:00';
  byId('masterDuration').textContent = '00:00';
  byId('masterSeek').value = '0';
}
function resetAudio() {
  clearPlaybackResources();
  stemUrls.forEach(url => URL.revokeObjectURL(url));
  outputUrls.forEach(url => URL.revokeObjectURL(url));
  stemUrls = [];
  outputUrls = [];
  if (audioUrl) URL.revokeObjectURL(audioUrl);
  audioUrl = null;
  audioFile = null;
  byId('audioSelected').classList.remove('visible');
  audioDrop.classList.add('visible');
  byId('audioModeWrap').hidden = true;
  byId('audioResults').hidden = true;
  byId('audioProgress').hidden = true;
  clearAudioErr();
  audioInput.value = '';
}
function pickAudio(file) {
  if (!file) return;
  clearAudioErr();
  if (!file.type.startsWith('audio/') && !/\.(mp3|wav|flac|m4a|ogg)$/i.test(file.name)) {
    audioErr('Please choose an MP3, WAV, FLAC, M4A or OGG audio file.'); return;
  }
  if (file.size > 250 * 1024 * 1024) {
    audioErr('This file is over 250 MB. Please choose a smaller audio file.'); return;
  }
  resetAudio();
  audioFile = file;
  audioUrl = URL.createObjectURL(file);
  byId('audioName').textContent = file.name;
  byId('audioDetails').textContent = fmt(file.size) + ' · ' + (file.type || 'Audio file');
  byId('audioSelected').classList.add('visible');
  audioDrop.classList.remove('visible');
  byId('audioModeWrap').hidden = false;
}
audioChoose.addEventListener('click', event => { event.stopPropagation(); audioInput.click(); });
audioDrop.addEventListener('click', () => audioInput.click());
audioDrop.addEventListener('keydown', event => {
  if (event.key === 'Enter' || event.key === ' ') { event.preventDefault(); audioInput.click(); }
});
audioInput.addEventListener('change', event => pickAudio(event.target.files?.[0]));
byId('audioRemove').addEventListener('click', resetAudio);
['dragenter', 'dragover'].forEach(type => audioDrop.addEventListener(type, event => { event.preventDefault(); audioDrop.classList.add('dragover'); }));
['dragleave', 'drop'].forEach(type => audioDrop.addEventListener(type, event => { event.preventDefault(); audioDrop.classList.remove('dragover'); }));
audioDrop.addEventListener('drop', event => pickAudio(event.dataTransfer.files?.[0]));

byId('audioIsolate').addEventListener('click', async () => {
  if (!audioFile) return;
  clearAudioErr();
  if (document.querySelector('input[name="audioMode"]:checked')?.value === 'four') {
    audioErr('Four-stem mode is not enabled in this build. The current browser AI engine provides two-stem vocals/instrumental separation.');
    return;
  }
  const button = byId('audioIsolate');
  button.disabled = true;
  byId('audioProgress').hidden = false;
  byId('audioResults').hidden = true;
  clearPlaybackResources();
  stemUrls.forEach(url => URL.revokeObjectURL(url));
  outputUrls.forEach(url => URL.revokeObjectURL(url));
  stemUrls = [];
  outputUrls = [];
  const started = performance.now();
  try {
    setAudioProgress(5, 'Loading audio AI engine…', 'The first run downloads and caches the separation model. Keep this tab open.');
    const lib = await import('https://esm.sh/web-audio-separation@0.1.0?bundle');
    if (!lib.createSeparator) throw new Error('Audio AI library did not initialize.');
    setAudioProgress(18, 'Preparing vocal separation model…', 'Loading the existing KARA-2 AI model.');
    const separator = lib.createSeparator('UVR_MDXNET_KARA_2', { mdx: { executionProviders: ['webgpu', 'wasm'] } });
    await separator.loadModel();
    setAudioProgress(55, 'AI is separating vocals and music…', 'Processing time depends on song length and your device.');
    const urls = await separator.separate(audioUrl);
    if (!urls || urls.length < 2) throw new Error('The AI did not return both separated tracks.');
    stemUrls.push(...urls);
    setAudioProgress(83, 'Preparing synchronized waveforms…', 'Decoding both stems and creating their shared playback controls.');

    // UVR_MDXNET_KARA_2 declares Instrumental as its primary stem.
    // This separator returns the model's primary stem first, then the residual.
    // Therefore URL 0 is MUSIC/INSTRUMENTAL and URL 1 is VOCAL.
    const outputNames = urls.length === 2
      ? ['Music', 'Vocal']
      : urls.map((_, index) => `Separated track ${index + 1}`);

    audioContext = new (window.AudioContext || window.webkitAudioContext)();
    const baseName = (audioFile.name.replace(/\.[^.]+$/, '').replace(/[\\/:*?"<>|]+/g, '-').slice(0, 80) || 'audio');
    decodedTracks = [];
    for (let index = 0; index < urls.length; index++) {
      const response = await fetch(urls[index]);
      if (!response.ok) throw new Error(`Could not read separated output ${index + 1}.`);
      const blob = await response.blob();
      const buffer = await audioContext.decodeAudioData(await blob.arrayBuffer());
      const downloadUrl = URL.createObjectURL(blob);
      outputUrls.push(downloadUrl);
      const kind = index === 0 ? 'music' : 'vocal';
      decodedTracks.push({ name: outputNames[index], kind, blob, buffer, downloadUrl, volume: 1 });
    }
    fullDuration = Math.max(...decodedTracks.map(track => track.buffer.duration));
    pausedAt = 0;
    const list = byId('trackList');
    list.innerHTML = '';
    decodedTracks.forEach((track, index) => list.appendChild(makeTrackCard(track, index, baseName)));

    byId('audioResults').hidden = false;
    await new Promise(resolve => requestAnimationFrame(() => requestAnimationFrame(resolve)));
    // Repaint after the results container has a real, visible width.
    document.querySelectorAll('.track-card canvas.wave').forEach((canvas, index) => {
      if (decodedTracks[index]) drawWave(canvas, decodedTracks[index].buffer);
    });
    updateTransport();
    setAudioProgress(100, 'Separation complete!', `Ready in ${((performance.now() - started) / 1000).toFixed(1)} seconds. One shared Play/Pause control runs both stems in sync.`);
    byId('audioResults').scrollIntoView({ behavior: 'smooth', block: 'start' });
  } catch (error) {
    console.error('Audio separation failed:', error);
    audioErr('Audio separation failed: ' + (error?.message || String(error)) + ' Try Chrome or Edge, check your internet connection, and use a shorter track if your device runs low on memory.');
    byId('audioProgress').hidden = true;
    clearPlaybackResources();
  } finally {
    button.disabled = false;
  }
});

// Space toggles the single synchronized player, except while typing or using controls.
document.addEventListener('keydown', event => {
  if (event.code !== 'Space' || event.repeat || byId('audioResults').hidden || !decodedTracks.length) return;
  const target = event.target;
  const tag = target?.tagName?.toLowerCase();
  if (tag === 'input' || tag === 'textarea' || tag === 'select' || tag === 'button' || tag === 'a' || target?.isContentEditable || target?.closest?.('.volume-fader')) return;
  event.preventDefault();
  togglePlayback().catch(error => { console.error(error); audioErr('Playback could not start.'); });
});
window.addEventListener('resize', () => {
  if (byId('audioResults').hidden || !decodedTracks.length) return;
  document.querySelectorAll('.track-card canvas.wave').forEach((canvas, index) => {
    if (decodedTracks[index]) drawWave(canvas, decodedTracks[index].buffer);
  });
});
window.addEventListener('beforeunload', () => {
  stopPlayback(false);
  if (audioUrl) URL.revokeObjectURL(audioUrl);
  stemUrls.forEach(url => URL.revokeObjectURL(url));
  outputUrls.forEach(url => URL.revokeObjectURL(url));
});

if (location.hash === '#mp3-isolator') showPage('audioPage');
else if (location.hash === '#background-remover') showPage('bgPage');
else showPage('homePage');
</script>

  <style>
    .spinner {
      width: 15px; height: 15px; border-radius: 50%; display: inline-block;
      border: 2px solid rgba(255,255,255,.45); border-top-color: #fff;
      animation: spin .8s linear infinite;
    }
    @keyframes spin { to { transform: rotate(360deg); } }
  </style>
</body>
</html>
