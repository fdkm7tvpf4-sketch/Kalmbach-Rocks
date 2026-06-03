# Kalmbach-Rocks
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <title>Kalmbach Rocks</title>

  <!-- PWA Meta -->
  <meta name="description" content="Rock tumbling collection chronicle" />
  <meta name="theme-color" content="#0E0C08" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="Kalmbach Rocks" />
  <meta name="mobile-web-app-capable" content="yes" />

  <!-- Inline manifest via data URI so it's truly single-file -->
  <link rel="manifest" href="data:application/manifest+json,%7B%22name%22%3A%22Kalmbach+Rocks%22%2C%22short_name%22%3A%22Kalmbach%22%2C%22description%22%3A%22Rock+tumbling+collection+chronicle%22%2C%22start_url%22%3A%22.%2F%22%2C%22display%22%3A%22standalone%22%2C%22background_color%22%3A%22%230E0C08%22%2C%22theme_color%22%3A%22%230E0C08%22%2C%22orientation%22%3A%22portrait%22%2C%22icons%22%3A%5B%7B%22src%22%3A%22data%3Aimage%2Fsvg%2Bxml%2C%253Csvg+xmlns%3D%2527http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%2527+viewBox%3D%270+0+192+192%2527%253E%253Crect+width%3D%2527192%2527+height%3D%2527192%2527+fill%3D%2527%25230E0C08%2527%2F%253E%253Cpath+d%3D%2527M48+32L16+80l80+112L176+80l-32-48H48zm12+16h72L144+72H48L60+48zM32+88h128L96+164+32+88z%2527+fill%3D%2527%2523C4A44A%2527%2F%253E%253C%2Fsvg%253E%22%2C%22sizes%22%3A%22192x192%22%2C%22type%22%3A%22image%2Fsvg%2Bxml%22%7D%5D%7D" />

  <!-- Apple touch icon inline SVG -->
  <link rel="apple-touch-icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 180 180'><rect width='180' height='180' rx='40' fill='%230E0C08'/><path d='M45 30L15 75l75 105L165 75l-30-45H45zm11 15h68L136 68H44L56 45zM30 83h120L90 154 30 83z' fill='%23C4A44A'/></svg>" />

  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700;900&family=Crimson+Text:ital,wght@0,400;0,600;1,400&display=swap" rel="stylesheet" />

  <style>
    :root {
      --bg:        #1A1510;
      --bg2:       #211B12;
      --bg3:       #241E15;
      --border:    #3A2E1E;
      --border2:   #4A3728;
      --text:      #E8DCC8;
      --muted:     #9E8A6E;
      --dim:       #6B5A42;
      --faint:     #4A3728;
      --gold:      #C4A44A;
      --gold2:     #9E7B2A;
      --red:       #8B3A3A;
      --safe-top:  env(safe-area-inset-top, 0px);
      --safe-bot:  env(safe-area-inset-bottom, 0px);
    }
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    html { height: 100%; }
    body {
      background: var(--bg);
      color: var(--text);
      font-family: 'Crimson Text', Georgia, serif;
      min-height: 100%;
      padding-bottom: calc(80px + var(--safe-bot));
      -webkit-tap-highlight-color: transparent;
    }
    ::-webkit-scrollbar { width: 5px; }
    ::-webkit-scrollbar-track { background: var(--bg); }
    ::-webkit-scrollbar-thumb { background: var(--border2); border-radius: 3px; }

    /* ── Typography ── */
    .font-display { font-family: 'Playfair Display', serif; }

    /* ── Header ── */
    #app-header {
      position: sticky; top: 0; z-index: 100;
      background: linear-gradient(180deg, #0E0C08 0%, #1A1510 100%);
      border-bottom: 1px solid var(--border);
      padding: calc(16px + var(--safe-top)) 16px 14px;
    }
    .header-inner { max-width: 760px; margin: 0 auto; display: flex; align-items: center; justify-content: space-between; gap: 10px; }
    .logo-area { display: flex; align-items: center; gap: 10px; }
    .logo-title { font-family: 'Playfair Display', serif; font-size: 20px; font-weight: 900; color: var(--gold); letter-spacing: 2px; line-height: 1; }
    .logo-sub { font-size: 10px; color: var(--faint); letter-spacing: 3px; text-transform: uppercase; margin-top: 2px; }
    .header-actions { display: flex; gap: 8px; align-items: center; }
    #saving-indicator { font-size: 12px; color: var(--dim); font-style: italic; }

    /* ── Buttons ── */
    .btn-gold {
      background: linear-gradient(135deg, var(--gold), var(--gold2));
      color: #1A1510; border: none; padding: 9px 18px;
      font-family: 'Playfair Display', serif; font-weight: 700;
      font-size: 13px; letter-spacing: 1px; cursor: pointer;
      border-radius: 3px; transition: opacity 0.2s; white-space: nowrap;
    }
    .btn-gold:hover { opacity: 0.85; }
    .btn-ghost {
      background: transparent; border: 1px solid var(--border2);
      color: var(--gold); padding: 8px 16px;
      font-family: 'Crimson Text', serif; font-size: 14px;
      cursor: pointer; border-radius: 3px; transition: all 0.2s; white-space: nowrap;
    }
    .btn-ghost:hover { border-color: var(--gold); background: rgba(196,164,74,0.08); }
    .btn-danger { border-color: #5A2828; color: var(--red); }

    /* ── Main content ── */
    #main { max-width: 760px; margin: 0 auto; padding: 0 14px; }

    /* ── Views ── */
    .view { display: none; }
    .view.active { display: block; }

    /* ── Filters / stage counts ── */
    .stage-counts { display: flex; gap: 14px; padding: 16px 0 4px; flex-wrap: wrap; }
    .stage-count-item { display: flex; align-items: center; gap: 5px; }
    .stage-pip { width: 9px; height: 9px; border-radius: 50%; display: inline-block; flex-shrink: 0; }
    .stage-count-label { font-size: 12px; color: var(--dim); }
    .stage-count-label strong { color: var(--muted); }
    .total-count { margin-left: auto; font-size: 12px; color: var(--faint); }

    .filter-row { display: flex; gap: 7px; padding: 10px 0 18px; flex-wrap: wrap; }
    .filter-btn {
      background: transparent; border: 1px solid var(--border);
      color: var(--muted); padding: 5px 12px;
      font-family: 'Crimson Text', serif; font-size: 12px;
      cursor: pointer; border-radius: 20px; transition: all 0.2s;
    }
    .filter-btn.active { border-color: var(--gold); color: var(--gold); background: rgba(196,164,74,0.12); }

    /* ── Rock grid ── */
    .rock-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(160px, 1fr)); gap: 12px; }
    .rock-card {
      background: var(--bg2); border: 1px solid var(--border);
      border-radius: 6px; cursor: pointer; overflow: hidden;
      box-shadow: 0 2px 12px rgba(0,0,0,0.3);
      transition: transform 0.2s, box-shadow 0.2s;
    }
    .rock-card:hover { transform: translateY(-2px); box-shadow: 0 8px 28px rgba(0,0,0,0.5); }
    .rock-card:active { transform: scale(0.98); }
    .card-thumb {
      height: 85px; position: relative; overflow: hidden;
      display: flex; align-items: center; justify-content: center;
    }
    .card-thumb img { width: 100%; height: 100%; object-fit: cover; }
    .card-stage-badge {
      position: absolute; top: 5px; right: 5px;
      font-size: 10px; padding: 2px 7px; border-radius: 10px;
      font-family: 'Crimson Text', serif;
    }
    .card-photo-count {
      position: absolute; bottom: 5px; right: 5px;
      background: rgba(0,0,0,0.7); border-radius: 10px;
      padding: 2px 7px; display: flex; align-items: center; gap: 3px;
      font-size: 10px; color: var(--gold);
    }
    .card-body { padding: 9px 11px; }
    .card-name { font-family: 'Playfair Display', serif; font-weight: 700; font-size: 13px; color: var(--text); margin-bottom: 1px; }
    .card-type { font-style: italic; font-size: 12px; color: var(--muted); margin-bottom: 5px; }
    .card-meta { font-size: 11px; color: var(--dim); line-height: 1.6; }
    .card-tumble { font-size: 11px; color: var(--gold2); margin-top: 3px; }

    /* ── Empty state ── */
    .empty-state { text-align: center; padding: 60px 20px; color: var(--faint); }
    .empty-state .empty-title { font-family: 'Playfair Display', serif; font-size: 18px; margin-top: 14px; }
    .empty-state .empty-sub { font-size: 14px; margin-top: 7px; font-style: italic; }

    /* ── Add form ── */
    .form-section { padding: 24px 0; }
    .form-title { font-family: 'Playfair Display', serif; font-size: 20px; color: var(--gold); margin-bottom: 3px; }
    .form-sub { font-style: italic; color: var(--dim); font-size: 14px; margin-bottom: 22px; }
    .form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
    .form-grid .full { grid-column: 1 / -1; }
    label.field-label { display: block; font-size: 11px; color: var(--dim); letter-spacing: 2px; text-transform: uppercase; margin-bottom: 5px; }
    input[type=text], input[type=date], select, textarea {
      background: var(--bg3); border: 1px solid var(--border2);
      color: var(--text); padding: 9px 11px;
      font-family: 'Crimson Text', serif; font-size: 15px;
      border-radius: 3px; width: 100%; outline: none;
      transition: border-color 0.2s; -webkit-appearance: none;
    }
    input[type=text]:focus, input[type=date]:focus, select:focus, textarea:focus { border-color: var(--gold); }
    select { background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='8' viewBox='0 0 12 8'%3E%3Cpath d='M1 1l5 5 5-5' stroke='%236B5A42' stroke-width='1.5' fill='none'/%3E%3C/svg%3E"); background-repeat: no-repeat; background-position: right 10px center; padding-right: 30px; }
    select option { background: var(--bg3); }
    textarea { resize: vertical; }
    .form-actions { margin-top: 22px; display: flex; gap: 10px; flex-wrap: wrap; }

    /* ── Detail view ── */
    .detail-section { padding-top: 20px; }
    .detail-header { display: flex; gap: 13px; align-items: flex-start; margin-bottom: 18px; }
    .detail-thumb {
      width: 76px; height: 76px; border-radius: 6px; overflow: hidden;
      flex-shrink: 0; border: 1px solid var(--border);
      display: flex; align-items: center; justify-content: center;
    }
    .detail-thumb img { width: 100%; height: 100%; object-fit: cover; }
    .detail-name { font-family: 'Playfair Display', serif; font-weight: 900; font-size: 21px; color: var(--text); line-height: 1.1; }
    .detail-type { font-style: italic; color: var(--muted); font-size: 14px; margin-top: 2px; }
    .detail-badges { margin-top: 6px; display: flex; gap: 8px; align-items: center; flex-wrap: wrap; }
    .stage-badge { font-size: 12px; padding: 2px 10px; border-radius: 10px; font-family: 'Crimson Text', serif; }
    .photo-count-badge { font-size: 12px; color: var(--dim); display: flex; align-items: center; gap: 4px; }

    /* Tabs */
    .tabs { display: flex; border-bottom: 1px solid var(--border); margin-bottom: 18px; }
    .tab-btn {
      background: transparent; border: none; border-bottom: 2px solid transparent;
      color: var(--dim); padding: 8px 16px;
      font-family: 'Crimson Text', serif; font-size: 15px;
      cursor: pointer; transition: all 0.2s; margin-bottom: -1px;
    }
    .tab-btn.active { color: var(--gold); border-bottom-color: var(--gold); }
    .tab-btn:hover:not(.active) { color: var(--muted); }

    /* Info grid */
    .info-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 9px; margin-bottom: 18px; }
    .info-cell { background: var(--bg2); border: 1px solid var(--border); border-radius: 4px; padding: 9px 13px; }
    .info-cell-label { font-size: 10px; color: var(--dim); letter-spacing: 1px; text-transform: uppercase; margin-bottom: 3px; }
    .info-cell-value { font-size: 14px; color: var(--text); }

    /* Timeline */
    .timeline-wrap { margin-bottom: 20px; }
    .timeline-label { font-size: 10px; color: var(--dim); letter-spacing: 2px; text-transform: uppercase; margin-bottom: 9px; }
    .timeline { display: flex; }
    .timeline-stage { flex: 1; text-align: center; }
    .tl-bar { height: 4px; border-radius: 2px; margin-right: 2px; }
    .tl-dot { width: 8px; height: 8px; border-radius: 50%; margin: 4px auto; }
    .tl-name { font-size: 8px; line-height: 1.2; font-family: 'Crimson Text', serif; }
    .tl-days { font-size: 8px; font-family: 'Crimson Text', serif; }
    .tl-photos { font-size: 8px; color: rgba(196,164,74,0.5); }

    /* Notes box */
    .notes-box { background: var(--bg2); border: 1px solid var(--border); border-radius: 4px; padding: 11px 14px; margin-bottom: 18px; }
    .notes-label { font-size: 10px; color: var(--dim); letter-spacing: 2px; text-transform: uppercase; margin-bottom: 5px; }
    .notes-text { font-style: italic; color: var(--muted); font-size: 15px; line-height: 1.6; }

    .detail-actions { display: flex; gap: 9px; flex-wrap: wrap; margin-top: 4px; }

    /* ── Photo journal ── */
    .photo-journal-intro { font-style: italic; color: var(--dim); font-size: 13px; margin-bottom: 18px; line-height: 1.6; }
    .stage-photo-section { margin-bottom: 26px; }
    .stage-photo-header {
      display: flex; align-items: center; gap: 8px; margin-bottom: 10px;
    }
    .stage-photo-bar { width: 3px; height: 18px; border-radius: 2px; flex-shrink: 0; }
    .stage-photo-name { font-family: 'Playfair Display', serif; font-weight: 700; font-size: 13px; letter-spacing: 1px; }
    .stage-photo-divider { flex: 1; height: 1px; }
    .btn-add-photo {
      display: flex; align-items: center; gap: 5px;
      background: transparent; border-width: 1px; border-style: solid;
      padding: 5px 11px; border-radius: 3px;
      font-family: 'Crimson Text', serif; font-size: 12px;
      cursor: pointer; transition: all 0.2s; white-space: nowrap;
    }
    .photo-empty-zone {
      border-width: 1px; border-style: dashed; border-radius: 4px;
      padding: 14px; text-align: center; cursor: pointer;
      color: var(--faint); font-style: italic; font-size: 13px;
      transition: border-color 0.2s;
    }
    .photo-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(110px, 1fr)); gap: 8px; }
    .photo-tile { position: relative; }
    .photo-tile img {
      width: 100%; aspect-ratio: 1; object-fit: cover;
      border-radius: 4px; border: 1px solid var(--border);
      cursor: pointer; display: block;
      transition: transform 0.15s;
    }
    .photo-tile img:hover { transform: scale(1.02); }
    .photo-caption-input {
      margin-top: 4px; padding: 3px 6px; font-size: 11px;
      background: var(--bg); border: 1px solid var(--border);
      color: var(--muted); border-radius: 3px; width: 100%;
      font-family: 'Crimson Text', serif; outline: none;
    }
    .photo-caption-input:focus { border-color: var(--border2); }
    .photo-delete-btn {
      position: absolute; top: 3px; right: 3px;
      background: rgba(0,0,0,0.72); border: none;
      border-radius: 3px; padding: 3px 5px;
      cursor: pointer; font-size: 11px; line-height: 1; color: #CC6666;
    }
    .photo-add-tile {
      aspect-ratio: 1; border-width: 1px; border-style: dashed;
      border-radius: 4px; display: flex; flex-direction: column;
      align-items: center; justify-content: center;
      cursor: pointer; gap: 4px; transition: border-color 0.2s;
      font-size: 10px; font-family: 'Crimson Text', serif;
    }
    .future-stages { margin-top: 10px; }
    .future-label { font-size: 10px; color: #3A2E1E; letter-spacing: 2px; text-transform: uppercase; margin-bottom: 8px; }
    .future-chips { display: flex; gap: 8px; flex-wrap: wrap; }
    .future-chip { border: 1px dashed #2A2218; border-radius: 4px; padding: 5px 12px; font-size: 12px; color: #3A2E1E; }

    /* ── Lightbox ── */
    #lightbox {
      display: none; position: fixed; inset: 0;
      background: rgba(0,0,0,0.93); z-index: 999;
      flex-direction: column; align-items: center; justify-content: center;
      padding: 20px; cursor: pointer;
    }
    #lightbox.open { display: flex; }
    #lightbox img { max-width: 100%; max-height: 78vh; object-fit: contain; border-radius: 4px; box-shadow: 0 0 60px rgba(0,0,0,0.8); }
    #lightbox-caption { margin-top: 12px; font-style: italic; color: var(--muted); font-size: 15px; text-align: center; }
    #lightbox-meta { margin-top: 6px; font-size: 12px; color: var(--faint); }
    #lightbox-close-hint { margin-top: 14px; font-size: 12px; color: var(--faint); }

    /* ── Install banner ── */
    #install-banner {
      display: none; position: fixed; bottom: calc(0px + var(--safe-bot));
      left: 0; right: 0; z-index: 200;
      background: linear-gradient(135deg, #1A1510, #211B12);
      border-top: 1px solid var(--border2);
      padding: 12px 16px; align-items: center; gap: 12px;
      flex-wrap: wrap;
    }
    #install-banner.visible { display: flex; }
    #install-banner p { flex: 1; font-size: 13px; color: var(--muted); min-width: 160px; }
    .install-btns { display: flex; gap: 8px; }

    /* ── Responsive ── */
    @media (max-width: 480px) {
      .form-grid { grid-template-columns: 1fr; }
      .form-grid .full { grid-column: 1; }
      .info-grid { grid-template-columns: 1fr 1fr; }
      .rock-grid { grid-template-columns: repeat(auto-fill, minmax(145px, 1fr)); }
      .logo-title { font-size: 17px; }
    }
  </style>
</head>
<body>

<!-- ── Header ────────────────────────────────────────────────── -->
<header id="app-header">
  <div class="header-inner">
    <div class="logo-area">
      <svg width="26" height="26" viewBox="0 0 24 24" fill="#C4A44A">
        <path d="M6 2L2 8l10 14L22 8l-4-6H6zm1.5 2h9L18 7H6L7.5 4zM4 9h16L12 19.5 4 9z"/>
      </svg>
      <div>
        <div class="logo-title">KALMBACH ROCKS</div>
        <div class="logo-sub">Collection Chronicle</div>
      </div>
    </div>
    <div class="header-actions">
      <span id="saving-indicator"></span>
      <button class="btn-ghost" id="btn-back" style="display:none" onclick="goBack()">← Back</button>
      <button class="btn-gold" id="btn-add-rock" onclick="showView('add')">+ Add Rock</button>
    </div>
  </div>
</header>

<!-- ── Main ──────────────────────────────────────────────────── -->
<div id="main">

  <!-- COLLECTION VIEW -->
  <div id="view-collection" class="view active">
    <div class="stage-counts" id="stage-counts"></div>
    <div class="filter-row" id="filter-row"></div>
    <div class="rock-grid" id="rock-grid"></div>
    <div class="empty-state" id="empty-state" style="display:none">
      <svg width="42" height="42" viewBox="0 0 24 24" fill="#3A2E1E">
        <path d="M6 2L2 8l10 14L22 8l-4-6H6zm1.5 2h9L18 7H6L7.5 4zM4 9h16L12 19.5 4 9z"/>
      </svg>
      <div class="empty-title">No specimens yet</div>
      <div class="empty-sub">Add your first rock to begin the chronicle</div>
    </div>
  </div>

  <!-- ADD VIEW -->
  <div id="view-add" class="view">
    <div class="form-section">
      <div class="form-title">Add New Specimen</div>
      <div class="form-sub">Record the details of your find</div>
      <div class="form-grid">
        <div class="full">
          <label class="field-label">Specimen Name</label>
          <input type="text" id="f-name" placeholder="e.g. Big Red Jasper, Lake Superior Agate…" />
        </div>
        <div>
          <label class="field-label">Rock Type</label>
          <select id="f-type"></select>
        </div>
        <div>
          <label class="field-label">Date Collected</label>
          <input type="date" id="f-date" />
        </div>
        <div class="full">
          <label class="field-label">Location Found</label>
          <input type="text" id="f-location" placeholder="e.g. Lake Superior shoreline, Mich." />
        </div>
        <div class="full">
          <label class="field-label">Field Notes</label>
          <textarea id="f-notes" rows="3" placeholder="Size, condition, how it was found…"></textarea>
        </div>
      </div>
      <div class="form-actions">
        <button class="btn-gold" onclick="submitAddRock()">Add to Collection</button>
        <button class="btn-ghost" onclick="goBack()">Cancel</button>
      </div>
    </div>
  </div>

  <!-- DETAIL VIEW -->
  <div id="view-detail" class="view">
    <div class="detail-section" id="detail-content"></div>
  </div>

</div>

<!-- ── Lightbox ───────────────────────────────────────────────── -->
<div id="lightbox" onclick="closeLightbox()">
  <img id="lightbox-img" src="" alt="" />
  <div id="lightbox-caption"></div>
  <div id="lightbox-meta"></div>
  <div id="lightbox-close-hint">tap anywhere to close</div>
</div>

<!-- ── Install Banner ─────────────────────────────────────────── -->
<div id="install-banner">
  <p>📲 Install Kalmbach Rocks for quick access from your home screen</p>
  <div class="install-btns">
    <button class="btn-gold" id="btn-install" onclick="doInstall()">Install</button>
    <button class="btn-ghost" onclick="dismissInstall()">Later</button>
  </div>
</div>

<script>
// ══════════════════════════════════════════════════════════════
//  DATA
// ══════════════════════════════════════════════════════════════
const STAGES = ["Collected","Coarse Grind","Medium Grind","Fine Grind","Polish","Complete"];
const STAGE_COLORS = ["#8B7355","#7B9E87","#6B8E9F","#9E7B8E","#C4A44A","#4CAF50"];
const ROCK_TYPES = ["Agate","Jasper","Obsidian","Quartz","Amethyst","Petrified Wood","Turquoise","Lapis Lazuli","Malachite","Tiger's Eye","Rhodonite","Aventurine","Moonstone","Labradorite","Sodalite","Fluorite","Calcite","Pyrite","Hematite","Garnet","Other"];
const STONE_COLORS = ["#8B7355","#7B6B5A","#9E8A6E","#6B8E9F","#7B9E87","#9E7B8E","#C4A44A","#8B4513","#556B2F","#4A6B8B"];

let rocks = [];
let currentView = "collection";
let selectedRockId = null;
let currentDetailTab = "info";
let filterStage = "all";
let saveTimer = null;

function load() {
  try {
    const raw = localStorage.getItem("kalmbach-rocks-v2");
    if (raw) rocks = JSON.parse(raw);
  } catch(e) { rocks = []; }
}

function save() {
  clearTimeout(saveTimer);
  const ind = document.getElementById("saving-indicator");
  if (ind) ind.textContent = "saving…";
  saveTimer = setTimeout(() => {
    try { localStorage.setItem("kalmbach-rocks-v2", JSON.stringify(rocks)); } catch(e) {}
    if (ind) ind.textContent = "";
  }, 400);
}

function uid() { return Math.random().toString(36).substr(2,9); }

function fmtDate(d) {
  if (!d) return "";
  return new Date(d + "T12:00:00").toLocaleDateString("en-US", { month:"short", day:"numeric", year:"numeric" });
}

function daysInStage(rock) {
  if (!rock.stageStartDate) return null;
  return Math.floor((Date.now() - new Date(rock.stageStartDate)) / 86400000);
}

function totalTumble(rock) {
  let t = 0;
  if (rock.stageDurations) Object.values(rock.stageDurations).forEach(d => t += d);
  if (rock.stage > 0 && rock.stageStartDate) t += daysInStage(rock) || 0;
  return t;
}

function firstPhoto(rock) {
  for (let i = 0; i <= rock.stage; i++) {
    const arr = rock.stagePhotos?.[i];
    if (arr?.length) return arr[0].dataUrl;
  }
  return null;
}

function totalPhotos(rock) {
  return Object.values(rock.stagePhotos || {}).reduce((s,a) => s + a.length, 0);
}

// ══════════════════════════════════════════════════════════════
//  VIEWS
// ══════════════════════════════════════════════════════════════
function showView(v, id) {
  document.querySelectorAll(".view").forEach(el => el.classList.remove("active"));
  document.getElementById("view-" + v).classList.add("active");
  currentView = v;
  document.getElementById("btn-back").style.display = (v === "collection") ? "none" : "";
  document.getElementById("btn-add-rock").style.display = (v === "collection") ? "" : "none";
  if (v === "collection") { selectedRockId = null; renderCollection(); }
  if (v === "add") { initAddForm(); }
  if (v === "detail" && id) { selectedRockId = id; currentDetailTab = "info"; renderDetail(); }
  window.scrollTo(0, 0);
}

function goBack() {
  showView("collection");
}

// ══════════════════════════════════════════════════════════════
//  COLLECTION
// ══════════════════════════════════════════════════════════════
function renderCollection() {
  // Stage counts
  const countsEl = document.getElementById("stage-counts");
  const total = rocks.length;
  countsEl.innerHTML = STAGES.map((s,i) => {
    const n = rocks.filter(r => r.stage === i).length;
    return `<div class="stage-count-item">
      <span class="stage-pip" style="background:${STAGE_COLORS[i]}"></span>
      <span class="stage-count-label">${s}: <strong>${n}</strong></span>
    </div>`;
  }).join("") + `<div class="total-count">${total} total</div>`;

  // Filters
  const filterEl = document.getElementById("filter-row");
  const allActive = filterStage === "all" ? "active" : "";
  filterEl.innerHTML = `<button class="filter-btn ${allActive}" onclick="setFilter('all')">All</button>` +
    STAGES.map((s,i) => `<button class="filter-btn ${filterStage === String(i) ? "active":""}" onclick="setFilter('${i}')">${s}</button>`).join("");

  // Cards
  const filtered = filterStage === "all" ? rocks : rocks.filter(r => r.stage === parseInt(filterStage));
  const grid = document.getElementById("rock-grid");
  const empty = document.getElementById("empty-state");

  if (filtered.length === 0) {
    grid.innerHTML = "";
    empty.style.display = "";
  } else {
    empty.style.display = "none";
    grid.innerHTML = filtered.map(r => {
      const thumb = firstPhoto(r);
      const nPhotos = totalPhotos(r);
      const color = r.imageColor || "#6B5A42";
      const thumbHTML = thumb
        ? `<img src="${thumb}" alt="" loading="lazy" />`
        : `<div style="height:100%;display:flex;align-items:center;justify-content:center;background:linear-gradient(135deg,${color},${color}88)"><svg width="28" height="28" viewBox="0 0 24 24" fill="rgba(255,255,255,0.2)"><path d="M6 2L2 8l10 14L22 8l-4-6H6zm1.5 2h9L18 7H6L7.5 4zM4 9h16L12 19.5 4 9z"/></svg></div>`;
      const photoCountHTML = nPhotos > 0
        ? `<div class="card-photo-count"><svg width="10" height="10" viewBox="0 0 24 24" fill="none" stroke="#C4A44A" stroke-width="2"><path d="M23 19a2 2 0 0 1-2 2H3a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4l2-3h6l2 3h4a2 2 0 0 1 2 2z"/><circle cx="12" cy="13" r="4"/></svg>${nPhotos}</div>` : "";
      const tumbleHTML = r.stage > 0 ? `<div class="card-tumble">⏱ ${totalTumble(r)}d tumbling</div>` : "";
      return `<div class="rock-card" onclick="showView('detail','${r.id}')">
        <div class="card-thumb" style="${thumb ? "" : ""}">
          ${thumbHTML}
          <div class="card-stage-badge" style="background:${STAGE_COLORS[r.stage]}cc;color:#fff">${STAGES[r.stage]}</div>
          ${photoCountHTML}
        </div>
        <div class="card-body">
          <div class="card-name">${esc(r.name || r.type)}</div>
          <div class="card-type">${esc(r.type)}</div>
          <div class="card-meta">📍 ${esc(r.location || "—")}<br>🗓 ${fmtDate(r.collectedDate)}</div>
          ${tumbleHTML}
        </div>
      </div>`;
    }).join("");
  }
}

function setFilter(v) { filterStage = v; renderCollection(); }

// ══════════════════════════════════════════════════════════════
//  ADD ROCK
// ══════════════════════════════════════════════════════════════
function initAddForm() {
  const sel = document.getElementById("f-type");
  if (!sel.options.length) {
    ROCK_TYPES.forEach(t => { const o = document.createElement("option"); o.value = t; o.textContent = t; sel.appendChild(o); });
  }
  document.getElementById("f-name").value = "";
  document.getElementById("f-type").value = "Agate";
  document.getElementById("f-date").value = new Date().toISOString().split("T")[0];
  document.getElementById("f-location").value = "";
  document.getElementById("f-notes").value = "";
}

function submitAddRock() {
  const name = document.getElementById("f-name").value.trim();
  const type = document.getElementById("f-type").value;
  const date = document.getElementById("f-date").value;
  const loc = document.getElementById("f-location").value.trim();
  const notes = document.getElementById("f-notes").value.trim();
  const color = STONE_COLORS[Math.floor(Math.random() * STONE_COLORS.length)];
  rocks.push({
    id: uid(), name, type, location: loc,
    collectedDate: date, notes,
    stage: 0, stageStartDate: new Date().toISOString().split("T")[0],
    stageDurations: {}, stagePhotos: {},
    imageColor: color, addedAt: new Date().toISOString()
  });
  save();
  showView("collection");
}

// ══════════════════════════════════════════════════════════════
//  DETAIL
// ══════════════════════════════════════════════════════════════
function renderDetail() {
  const rock = rocks.find(r => r.id === selectedRockId);
  if (!rock) { goBack(); return; }
  const days = daysInStage(rock);
  const total = totalTumble(rock);
  const isComplete = rock.stage === STAGES.length - 1;
  const thumb = firstPhoto(rock);
  const nPhotos = totalPhotos(rock);
  const color = rock.imageColor || "#6B5A42";

  const thumbHTML = thumb
    ? `<img src="${thumb}" alt="" />`
    : `<div style="height:100%;width:100%;display:flex;align-items:center;justify-content:center;background:linear-gradient(135deg,${color},${color}88)"><svg width="28" height="28" viewBox="0 0 24 24" fill="rgba(255,255,255,0.25)"><path d="M6 2L2 8l10 14L22 8l-4-6H6zm1.5 2h9L18 7H6L7.5 4zM4 9h16L12 19.5 4 9z"/></svg></div>`;

  const infoTabActive = currentDetailTab === "info";
  const photosTabActive = currentDetailTab === "photos";

  // Timeline
  const timelineHTML = STAGES.map((s,i) => {
    const done = i < rock.stage, cur = i === rock.stage;
    const dur = rock.stageDurations?.[i];
    const nP = (rock.stagePhotos?.[i] || []).length;
    const barBg = done ? STAGE_COLORS[i] : cur ? STAGE_COLORS[i]+"66" : "#2A2218";
    const dotBg = done||cur ? STAGE_COLORS[i] : "#3A2E1E";
    const nameColor = cur ? STAGE_COLORS[i] : done ? "#6B5A42" : "#3A2E1E";
    const daysHTML = done && dur!=null ? `<div class="tl-days" style="color:#4A3728">${dur}d</div>` : cur ? `<div class="tl-days" style="color:${STAGE_COLORS[i]}">${days}d</div>` : "";
    const pHTML = nP > 0 ? `<div class="tl-photos">📷${nP}</div>` : "";
    return `<div class="timeline-stage">
      <div class="tl-bar" style="background:${barBg}"></div>
      <div class="tl-dot" style="background:${dotBg}"></div>
      <div class="tl-name" style="color:${nameColor}">${s}</div>
      ${daysHTML}${pHTML}
    </div>`;
  }).join("");

  // Info tab content
  const infoHTML = `
    <div class="info-grid">
      <div class="info-cell"><div class="info-cell-label">📍 Location</div><div class="info-cell-value">${esc(rock.location||"Not recorded")}</div></div>
      <div class="info-cell"><div class="info-cell-label">🗓 Collected</div><div class="info-cell-value">${fmtDate(rock.collectedDate)}</div></div>
      <div class="info-cell"><div class="info-cell-label">⏱ In current stage</div><div class="info-cell-value">${days!=null ? days+" day"+(days!==1?"s":"") : "—"}</div></div>
      <div class="info-cell"><div class="info-cell-label">🔄 Total tumble time</div><div class="info-cell-value">${total>0 ? total+" day"+(total!==1?"s":"") : "Not started"}</div></div>
    </div>
    <div class="timeline-wrap">
      <div class="timeline-label">Tumbling Progress</div>
      <div class="timeline">${timelineHTML}</div>
    </div>
    ${rock.notes ? `<div class="notes-box"><div class="notes-label">Field Notes</div><div class="notes-text">${esc(rock.notes)}</div></div>` : ""}
    <div class="detail-actions">
      ${!isComplete ? `<button class="btn-gold" onclick="advanceStage()">Advance to ${STAGES[rock.stage+1]} →</button>` : ""}
      <button class="btn-ghost" onclick="switchTab('photos')">📷 Photo Journal</button>
      <button class="btn-ghost btn-danger" onclick="confirmDelete()">Remove Specimen</button>
    </div>`;

  // Photos tab content
  const photosHTML = buildPhotosTab(rock);

  document.getElementById("detail-content").innerHTML = `
    <div class="detail-header">
      <div class="detail-thumb">${thumbHTML}</div>
      <div>
        <div class="detail-name">${esc(rock.name||rock.type)}</div>
        <div class="detail-type">${esc(rock.type)}</div>
        <div class="detail-badges">
          <span class="stage-badge" style="background:${STAGE_COLORS[rock.stage]}22;border:1px solid ${STAGE_COLORS[rock.stage]}55;color:${STAGE_COLORS[rock.stage]}">${STAGES[rock.stage]}</span>
          <span class="photo-count-badge">
            <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="#6B5A42" stroke-width="2"><path d="M23 19a2 2 0 0 1-2 2H3a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4l2-3h6l2 3h4a2 2 0 0 1 2 2z"/><circle cx="12" cy="13" r="4"/></svg>
            ${nPhotos} photo${nPhotos!==1?"s":""}
          </span>
        </div>
      </div>
    </div>
    <div class="tabs">
      <button class="tab-btn ${infoTabActive?"active":""}" onclick="switchTab('info')">Info &amp; Progress</button>
      <button class="tab-btn ${photosTabActive?"active":""}" onclick="switchTab('photos')">Photo Journal${nPhotos>0?" ("+nPhotos+")":""}</button>
    </div>
    <div id="tab-info" style="display:${infoTabActive?"block":"none"}">${infoHTML}</div>
    <div id="tab-photos" style="display:${photosTabActive?"block":"none"}">${photosHTML}</div>
  `;
}

function buildPhotosTab(rock) {
  const stagesUpTo = STAGES.slice(0, rock.stage + 1);
  const isComplete = rock.stage === STAGES.length - 1;
  const advBtn = !isComplete ? `<button class="btn-gold" onclick="advanceStage()" style="margin-top:20px">Advance to ${STAGES[rock.stage+1]} →</button>` : "";

  const sectionsHTML = stagesUpTo.map((stageName, i) => {
    const photos = rock.stagePhotos?.[i] || [];
    const sc = STAGE_COLORS[i];
    const photoGridHTML = photos.length === 0
      ? `<div class="photo-empty-zone" style="border-color:${sc}33" onclick="triggerUpload(${i})" onmouseenter="this.style.borderColor='${sc}66'" onmouseleave="this.style.borderColor='${sc}33'">No photos yet — tap to add</div>`
      : `<div class="photo-grid">
          ${photos.map(p => `
            <div class="photo-tile">
              <img src="${p.dataUrl}" alt="${esc(p.caption||stageName)}" loading="lazy" onclick="openLightbox('${p.id}',${i})" />
              <input class="photo-caption-input" type="text" placeholder="Caption…" value="${esc(p.caption||"")}" onchange="updateCaption(${i},'${p.id}',this.value)" />
              <button class="photo-delete-btn" onclick="deletePhoto(${i},'${p.id}')" title="Remove">✕</button>
            </div>`).join("")}
          <div class="photo-add-tile" style="border-color:${sc}33;color:${sc}66" onclick="triggerUpload(${i})" onmouseenter="this.style.borderColor='${sc}88'" onmouseleave="this.style.borderColor='${sc}33'">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="${sc}88" stroke-width="2"><path d="M23 19a2 2 0 0 1-2 2H3a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4l2-3h6l2 3h4a2 2 0 0 1 2 2z"/><circle cx="12" cy="13" r="4"/></svg>
            Add
          </div>
        </div>`;

    return `<div class="stage-photo-section">
      <div class="stage-photo-header">
        <div class="stage-photo-bar" style="background:${sc}"></div>
        <div class="stage-photo-name" style="color:${sc}">${stageName}</div>
        <div class="stage-photo-divider" style="background:${sc}22"></div>
        <button class="btn-add-photo" style="border-color:${sc}55;color:${sc}" onclick="triggerUpload(${i})"
          onmouseenter="this.style.background='${sc}18'" onmouseleave="this.style.background='transparent'">
          <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="${sc}" stroke-width="2"><path d="M23 19a2 2 0 0 1-2 2H3a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4l2-3h6l2 3h4a2 2 0 0 1 2 2z"/><circle cx="12" cy="13" r="4"/></svg>
          Add Photo
        </button>
        <input type="file" id="file-input-${i}" accept="image/*" multiple style="display:none" onchange="handleFiles(event,${i})" />
      </div>
      ${photoGridHTML}
    </div>`;
  }).join("");

  const futureHTML = rock.stage < STAGES.length - 1
    ? `<div class="future-stages">
        <div class="future-label">Future Stages</div>
        <div class="future-chips">${STAGES.slice(rock.stage+1).map(s=>`<div class="future-chip">🔒 ${s}</div>`).join("")}</div>
       </div>` : "";

  return `<div class="photo-journal-intro">Document each stage of the transformation — from raw field find to polished gem.</div>
    ${sectionsHTML}
    ${futureHTML}
    ${advBtn}`;
}

function switchTab(tab) {
  currentDetailTab = tab;
  const infoEl = document.getElementById("tab-info");
  const photosEl = document.getElementById("tab-photos");
  if (!infoEl || !photosEl) return;
  infoEl.style.display = tab === "info" ? "block" : "none";
  photosEl.style.display = tab === "photos" ? "block" : "none";
  document.querySelectorAll(".tab-btn").forEach((b,i) => {
    b.classList.toggle("active", (i===0 && tab==="info") || (i===1 && tab==="photos"));
  });
}

// ══════════════════════════════════════════════════════════════
//  ROCK ACTIONS
// ══════════════════════════════════════════════════════════════
function advanceStage() {
  const rock = rocks.find(r => r.id === selectedRockId);
  if (!rock || rock.stage >= STAGES.length-1) return;
  const days = daysInStage(rock) || 0;
  rock.stageDurations = { ...rock.stageDurations, [rock.stage]: days };
  rock.stage += 1;
  rock.stageStartDate = new Date().toISOString().split("T")[0];
  save();
  renderDetail();
}

function confirmDelete() {
  if (confirm("Remove this specimen from your collection? This cannot be undone.")) {
    rocks = rocks.filter(r => r.id !== selectedRockId);
    save();
    goBack();
  }
}

// ══════════════════════════════════════════════════════════════
//  PHOTOS
// ══════════════════════════════════════════════════════════════
function triggerUpload(stageIdx) {
  const inp = document.getElementById("file-input-" + stageIdx);
  if (inp) inp.click();
}

function handleFiles(event, stageIdx) {
  const files = Array.from(event.target.files);
  if (!files.length) return;
  let processed = 0;
  files.forEach(file => {
    if (!file.type.startsWith("image/")) { processed++; return; }
    const reader = new FileReader();
    reader.onload = (ev) => {
      const rock = rocks.find(r => r.id === selectedRockId);
      if (!rock) return;
      if (!rock.stagePhotos) rock.stagePhotos = {};
      if (!rock.stagePhotos[stageIdx]) rock.stagePhotos[stageIdx] = [];
      rock.stagePhotos[stageIdx].push({
        id: uid(), dataUrl: ev.target.result,
        caption: "", uploadedAt: new Date().toISOString()
      });
      processed++;
      if (processed === files.length) { save(); renderDetail(); switchTab("photos"); }
    };
    reader.readAsDataURL(file);
  });
  event.target.value = "";
}

function deletePhoto(stageIdx, photoId) {
  const rock = rocks.find(r => r.id === selectedRockId);
  if (!rock?.stagePhotos?.[stageIdx]) return;
  rock.stagePhotos[stageIdx] = rock.stagePhotos[stageIdx].filter(p => p.id !== photoId);
  save();
  renderDetail();
  switchTab("photos");
}

function updateCaption(stageIdx, photoId, caption) {
  const rock = rocks.find(r => r.id === selectedRockId);
  if (!rock?.stagePhotos?.[stageIdx]) return;
  const photo = rock.stagePhotos[stageIdx].find(p => p.id === photoId);
  if (photo) { photo.caption = caption; save(); }
}

// ══════════════════════════════════════════════════════════════
//  LIGHTBOX
// ══════════════════════════════════════════════════════════════
function openLightbox(photoId, stageIdx) {
  const rock = rocks.find(r => r.id === selectedRockId);
  const photo = rock?.stagePhotos?.[stageIdx]?.find(p => p.id === photoId);
  if (!photo) return;
  document.getElementById("lightbox-img").src = photo.dataUrl;
  document.getElementById("lightbox-caption").textContent = photo.caption || "";
  document.getElementById("lightbox-meta").textContent = STAGES[stageIdx] + " · " + new Date(photo.uploadedAt).toLocaleDateString();
  document.getElementById("lightbox").classList.add("open");
}

function closeLightbox() {
  document.getElementById("lightbox").classList.remove("open");
}

// ══════════════════════════════════════════════════════════════
//  UTILS
// ══════════════════════════════════════════════════════════════
function esc(str) {
  return String(str || "").replace(/&/g,"&amp;").replace(/</g,"&lt;").replace(/>/g,"&gt;").replace(/"/g,"&quot;");
}

// ══════════════════════════════════════════════════════════════
//  PWA — Service Worker & Install
// ══════════════════════════════════════════════════════════════
let deferredPrompt = null;

window.addEventListener("beforeinstallprompt", (e) => {
  e.preventDefault();
  deferredPrompt = e;
  const dismissed = localStorage.getItem("install-dismissed");
  if (!dismissed) document.getElementById("install-banner").classList.add("visible");
});

window.addEventListener("appinstalled", () => {
  document.getElementById("install-banner").classList.remove("visible");
  deferredPrompt = null;
});

function doInstall() {
  if (!deferredPrompt) return;
  deferredPrompt.prompt();
  deferredPrompt.userChoice.then(() => {
    deferredPrompt = null;
    document.getElementById("install-banner").classList.remove("visible");
  });
}

function dismissInstall() {
  localStorage.setItem("install-dismissed", "1");
  document.getElementById("install-banner").classList.remove("visible");
}

// Inline service worker for offline support
if ("serviceWorker" in navigator) {
  const swCode = `
    const CACHE = 'kalmbach-v1';
    const ASSETS = ['./', './index.html'];
    self.addEventListener('install', e => {
      e.waitUntil(caches.open(CACHE).then(c => c.addAll(ASSETS)).then(() => self.skipWaiting()));
    });
    self.addEventListener('activate', e => {
      e.waitUntil(caches.keys().then(keys => Promise.all(keys.filter(k => k !== CACHE).map(k => caches.delete(k)))).then(() => self.clients.claim()));
    });
    self.addEventListener('fetch', e => {
      if (e.request.method !== 'GET') return;
      e.respondWith(caches.match(e.request).then(cached => cached || fetch(e.request).then(resp => {
        const clone = resp.clone();
        caches.open(CACHE).then(c => c.put(e.request, clone));
        return resp;
      }).catch(() => caches.match('./index.html'))));
    });
  `;
  const blob = new Blob([swCode], { type: "application/javascript" });
  const swUrl = URL.createObjectURL(blob);
  navigator.serviceWorker.register(swUrl).catch(() => {});
}

// ══════════════════════════════════════════════════════════════
//  INIT
// ══════════════════════════════════════════════════════════════
load();
renderCollection();
</script>
</body>
</html>
