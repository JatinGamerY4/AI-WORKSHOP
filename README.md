<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#f7f7fb" />
  <meta name="description" content="Remove image backgrounds with AI and download a transparent PNG." />
  <title>Cutout AI — Background Remover</title>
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
      <div class="brand-name">CUTOUT <span>AI</span></div>
    </div>
    <div class="privacy-pill"><span class="privacy-dot"></span> PRIVATE, IN-BROWSER AI</div>
  </header>

  <main>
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
  </main>

  <footer>Cutout AI runs in a modern browser. Results depend on the image and may need manual touch-up for very fine details, transparent objects or complex backgrounds.</footer>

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
