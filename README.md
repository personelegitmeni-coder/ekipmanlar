<html lang="TR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="theme-color" content="#1e293b" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="İTFAİYE MALZEME" />
  <meta name="mobile-web-app-capable" content="yes" />
  <title>İTFAİYE ARAÇ MALZEME VE DEĞİŞİM TAKİP</title>
  <style>
    :root {
      --bg: #eef2f6;
      --card: #ffffff;
      --primary: #c0392b;
      --secondary: #1e293b;
      --border: #dce1e7;
      --text: #1e293b;
      --muted: #64748b;
      --success: #15803d;
      --warning: #b45309;
      --danger: #b91c1c;
      --info: #1d4ed8;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      -webkit-tap-highlight-color: transparent;
      text-transform: uppercase;
    }

    html, body {
      width: 100%;
      max-width: 100vw;
      overflow-x: hidden;
      background: var(--bg);
      color: var(--text);
    }

    body {
      padding: 12px 12px 84px 12px;
    }

    .container {
      width: 100%;
      max-width: 1360px;
      margin: 0 auto;
    }

    header {
      position: sticky;
      top: 0;
      z-index: 100;
      background: var(--secondary);
      color: #fff;
      padding: 13px 16px;
      border-radius: 12px;
      margin-bottom: 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 8px;
      box-shadow: 0 4px 12px rgba(15, 23, 42, 0.14);
    }
    header h1 {
      font-size: 1.08rem;
      font-weight: 700;
      letter-spacing: 0.2px;
      min-width: 0;
    }
    .sync-status {
      font-size: 0.78rem;
      font-weight: 600;
      background: rgba(255, 255, 255, 0.16);
      padding: 5px 11px;
      border-radius: 999px;
      white-space: nowrap;
    }

    .card {
      width: 100%;
      max-width: 100%;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 16px;
      margin-bottom: 14px;
      box-shadow: 0 2px 8px rgba(15, 23, 42, 0.04);
    }
    .card-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 14px;
      border-bottom: 1px solid var(--border);
      padding-bottom: 10px;
    }
    .card-title {
      font-size: 0.98rem;
      font-weight: 700;
      color: var(--secondary);
    }

    .export-btns {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 12px;
      width: 100%;
    }
    .form-group {
      display: flex;
      flex-direction: column;
      min-width: 0;
      width: 100%;
    }
    .form-group.span-2 {
      grid-column: span 2;
    }
    .form-group label {
      font-size: 0.78rem;
      font-weight: 700;
      margin-bottom: 5px;
      color: #334155;
    }
    .form-group input,
    .form-group select,
    input[type="date"] {
      display: block;
      width: 100%;
      min-width: 0;
      max-width: 100%;
      padding: 10px 11px;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      font-size: 0.94rem;
      background: #fff;
      min-height: 42px;
      -webkit-appearance: none;
    }
    input[type="date"]::-webkit-date-and-time-value {
      text-align: left;
    }
    .form-group input:focus, .form-group select:focus {
      outline: none;
      border-color: var(--secondary);
      box-shadow: 0 0 0 2px rgba(30, 41, 59, 0.1);
    }

    .transfer-hint {
      margin-top: 10px;
      font-size: 0.82rem;
      color: #1d4ed8;
      background: #eff6ff;
      border: 1px solid #bfdbfe;
      border-radius: 8px;
      padding: 8px 12px;
      display: none;
    }

    .qty-control {
      display: flex;
      align-items: center;
      width: 100%;
      min-width: 0;
    }
    .qty-control button {
      width: 44px;
      height: 42px;
      border: 1px solid #cbd5e1;
      background: #f1f5f9;
      font-size: 1.2rem;
      font-weight: 700;
      cursor: pointer;
      color: var(--secondary);
      flex-shrink: 0;
    }
    .qty-control button:first-child { border-radius: 8px 0 0 8px; }
    .qty-control button:last-child { border-radius: 0 8px 8px 0; }
    .qty-control button:active { background: #e2e8f0; }
    .qty-control input {
      width: 100%;
      min-width: 0;
      text-align: center;
      border-radius: 0;
      border-left: none;
      border-right: none;
      height: 42px;
      font-weight: 700;
    }

    .btn-bar {
      display: flex;
      gap: 10px;
      margin-top: 16px;
      flex-wrap: wrap;
    }
    .btn {
      padding: 10px 16px;
      border: none;
      border-radius: 8px;
      font-size: 0.88rem;
      font-weight: 700;
      cursor: pointer;
      color: #fff;
      transition: 0.15s;
      min-height: 42px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
    }
    .btn:active { transform: scale(0.98); }
    .btn-add { background: var(--success); }
    .btn-update { background: var(--info); display: none; }
    .btn-cancel { background: var(--muted); display: none; }
    .btn-refresh { background: var(--secondary); margin-left: auto; }
    .btn-pdf { background: #b91c1c; }
    .btn-excel { background: #166534; }

    .filter-bar {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
      gap: 10px;
      margin-bottom: 14px;
    }
    .filter-bar input, .filter-bar select {
      width: 100%;
      min-width: 0;
      padding: 9px 11px;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      font-size: 0.9rem;
      background: #fff;
      min-height: 40px;
    }

    .table-wrap {
      width: 100%;
      overflow-x: auto;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.85rem;
    }
    th, td {
      padding: 10px 8px;
      border-bottom: 1px solid var(--border);
      text-align: left;
    }
    th {
      background: #f8fafc;
      color: var(--secondary);
      font-weight: 700;
      white-space: nowrap;
    }
    tr:hover { background: #f8fafc; }

    .mobile-list {
      display: none;
      width: 100%;
    }
    .m-card {
      width: 100%;
      background: #f8fafc;
      border: 1px solid #e2e8f0;
      border-radius: 12px;
      padding: 13px;
      margin-bottom: 10px;
    }
    .m-card-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      flex-wrap: wrap;
      gap: 6px;
      margin-bottom: 8px;
    }
    .m-card-top > div {
      min-width: 0;
      flex: 1 1 180px;
    }
    .m-plate {
      font-size: 0.94rem;
      font-weight: 800;
      color: var(--secondary);
      word-break: break-word;
    }
    .m-sub {
      font-size: 0.8rem;
      color: var(--muted);
      margin-top: 2px;
      word-break: break-word;
    }
    .m-item {
      font-size: 0.94rem;
      font-weight: 700;
      color: #0f172a;
      margin-bottom: 8px;
      word-break: break-word;
    }
    .m-meta {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 6px 10px;
      font-size: 0.8rem;
      color: #334155;
      background: #fff;
      border: 1px solid #e2e8f0;
      border-radius: 8px;
      padding: 8px 10px;
      margin-bottom: 8px;
    }
    .m-meta span {
      min-width: 0;
      word-break: break-word;
    }
    .m-meta span b {
      color: var(--muted);
      font-weight: 600;
    }
    .m-note {
      font-size: 0.8rem;
      color: #475569;
      margin-bottom: 10px;
      word-break: break-word;
    }
    .m-actions {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
    }

    .badge {
      padding: 4px 9px;
      border-radius: 6px;
      font-size: 0.75rem;
      font-weight: 700;
      color: #fff;
      white-space: nowrap;
      flex-shrink: 0;
    }
    .badge-var { background: var(--success); }
    .badge-yok { background: var(--danger); }
    .badge-deforme { background: var(--warning); }
    .badge-degisim { background: var(--info); }
    .badge-yeni { background: #6b21a8; }

    .action-btns { display: flex; gap: 6px; }
    .btn-sm {
      padding: 7px 11px;
      font-size: 0.8rem;
      font-weight: 700;
      border: none;
      border-radius: 7px;
      cursor: pointer;
      color: #fff;
    }
    .btn-edit { background: var(--info); }
    .btn-del { background: var(--danger); }

    .bottom-nav {
      display: none;
      position: fixed;
      bottom: 0;
      left: 0;
      right: 0;
      background: #ffffff;
      border-top: 1px solid #cbd5e1;
      padding: 8px 12px calc(8px + env(safe-area-inset-bottom));
      z-index: 120;
      gap: 8px;
      box-shadow: 0 -4px 12px rgba(15, 23, 42, 0.08);
    }
    .bottom-nav button {
      flex: 1;
      padding: 9px 6px;
      border: none;
      border-radius: 8px;
      font-size: 0.8rem;
      font-weight: 700;
      cursor: pointer;
      background: #f1f5f9;
      color: var(--secondary);
    }
    .bottom-nav button.primary-nav {
      background: var(--secondary);
      color: #fff;
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.55);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 999;
      padding: 16px;
    }
    .modal-box {
      background: #fff;
      border-radius: 14px;
      padding: 20px;
      width: 100%;
      max-width: 340px;
      box-shadow: 0 12px 28px rgba(0, 0, 0, 0.25);
    }
    .modal-box h3 { font-size: 1rem; color: var(--secondary); margin-bottom: 6px; }
    .modal-box p { font-size: 0.84rem; color: var(--muted); margin-bottom: 12px; }
    .modal-box input {
      width: 100%;
      padding: 11px;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      font-size: 1.05rem;
      text-align: center;
      letter-spacing: 4px;
      margin-bottom: 12px;
    }
    .modal-actions { display: flex; justify-content: flex-end; gap: 8px; }

    @media (max-width: 768px) {
      body {
        padding: 10px 10px 78px 10px;
      }
      header {
        border-radius: 10px;
        padding: 11px 14px;
      }
      header h1 {
        font-size: 0.98rem;
      }
      .card {
        padding: 13px;
        border-radius: 12px;
      }
      .form-grid {
        grid-template-columns: minmax(0, 1fr);
        gap: 10px;
      }
      .form-group.span-2 {
        grid-column: span 1;
      }
      .filter-bar {
        grid-template-columns: minmax(0, 1fr);
      }
      .m-meta {
        grid-template-columns: minmax(0, 1fr);
      }
      .btn-bar .btn {
        flex: 1 1 45%;
      }
      .btn-refresh {
        margin-left: 0;
        flex: 1 1 100% !important;
      }
      .export-btns {
        width: 100%;
      }
      .export-btns .btn {
        flex: 1;
      }
      .table-wrap {
        display: none;
      }
      .mobile-list {
        display: block;
      }
      .bottom-nav {
        display: flex;
      }
    }

    @media print {
      body { background: #fff; padding: 0; }
      header, .form-card, .filter-bar, .export-btns, .bottom-nav, .no-print, .mobile-list { display: none !important; }
      .table-wrap { display: block !important; overflow: visible !important; }
      .card { border: none; box-shadow: none; padding: 0; }
      th, td { font-size: 0.75rem; padding: 6px 5px; }
    }
  </style>
</head>
<body>
<div class="container">
  <header id="topBar">
    <h1>🚒 İTFAİYE ARAÇ MALZEME VE DEĞİŞİM</h1>
    <div id="syncStatus" class="sync-status">BAĞLANIYOR...</div>
  </header>

  <!-- FORM ALANI -->
  <div class="card form-card" id="formSection">
    <div class="card-header">
      <div class="card-title" id="formTitle">YENİ MALZEME / DEĞİŞİM KAYDI</div>
    </div>
    <input type="hidden" id="editRowIndex" value="" />
    <input type="hidden" id="originalQty" value="0" />

    <div class="form-grid">
      <div class="form-group">
        <label>TARİH</label>
        <input type="date" id="tarih" />
      </div>

      <div class="form-group">
        <label>ARAÇ PLAKASI</label>
        <select id="aracPlakasi" onchange="updateTransferHint()"></select>
      </div>

      <div class="form-group">
        <label>DOLAP</label>
        <select id="dolap"></select>
      </div>

      <div class="form-group">
        <label>MALZEME ADI</label>
        <input type="text" id="malzemeAdi" placeholder="ÖRN: TURBO NOZUL" autocomplete="off" oninput="forceUpperInput(this)" />
      </div>

      <div class="form-group">
        <label id="adetLabel">ADET</label>
        <div class="qty-control">
          <button type="button" onclick="changeQty(-1)">−</button>
          <input type="number" id="adet" value="1" min="0" oninput="updateTransferHint()" />
          <button type="button" onclick="changeQty(1)">+</button>
        </div>
      </div>

      <div class="form-group">
        <label>DURUM</label>
        <select id="durum"></select>
      </div>

      <div class="form-group">
        <label>EKLEYEN PERSONEL</label>
        <select id="ekleyenPersonel"></select>
      </div>

      <div class="form-group">
        <label>DEĞİŞİM PLAKASI</label>
        <select id="degisimPlakasi" onchange="updateTransferHint()"></select>
      </div>

      <div class="form-group">
        <label>DEĞİŞİM TARİHİ</label>
        <input type="date" id="degisimTarihi" />
      </div>

      <div class="form-group">
        <label>DEĞİŞEN PERSONEL</label>
        <select id="degisenPersonel"></select>
      </div>

      <div class="form-group span-2">
        <label>AÇIKLAMA</label>
        <input type="text" id="aciklama" placeholder="VARSA AÇIKLAMA VEYA SERİ NO GİRİNİZ..." autocomplete="off" oninput="forceUpperInput(this)" />
      </div>
    </div>

    <div class="transfer-hint" id="transferHint"></div>

    <div class="btn-bar">
      <button type="button" class="btn btn-add" id="btnAdd" onclick="saveRecord('add')">+ EKLE / KAYDET</button>
      <button type="button" class="btn btn-update" id="btnUpdate" onclick="saveRecord('update')">✔ DEĞİŞİKLİKLERİ KAYDET</button>
      <button type="button" class="btn btn-cancel" id="btnCancel" onclick="resetForm()">İPTAL</button>
      <button type="button" class="btn btn-refresh" onclick="loadData()">↻ YENİLE</button>
    </div>
  </div>

  <!-- FİLTRE VE LİSTE ALANI -->
  <div class="card" id="listSection">
    <div class="card-header">
      <div class="card-title">KAYITLI MALZEME VE DEĞİŞİM LİSTESİ (<span id="recordCount">0</span>)</div>
      <div class="export-btns">
        <button type="button" class="btn btn-pdf" onclick="printPDF()">🖨 PDF YAZDIR</button>
        <button type="button" class="btn btn-excel" onclick="exportExcel()">📊 EXCEL İNDİR</button>
      </div>
    </div>

    <div class="filter-bar">
      <input type="search" id="searchInput" name="malzeme_filtre_kutu" placeholder="🔍 MALZEME, AÇIKLAMA, DOLAP ARA..." autocomplete="off" autocorrect="off" autocapitalize="off" spellcheck="false" oninput="forceUpperInput(this); renderTable()" />
      <select id="filterPlaka" onchange="renderTable()"><option value="">TÜM PLAKALAR</option></select>
      <select id="filterDolap" onchange="renderTable()"><option value="">TÜM DOLAPLAR</option></select>
      <select id="filterDurum" onchange="renderTable()"><option value="">TÜM DURUMLAR</option></select>
      <select id="filterPersonel" onchange="renderTable()"><option value="">TÜM PERSONELLER</option></select>
    </div>

    <!-- MASAÜSTÜ TABLO -->
    <div class="table-wrap">
      <table id="dataTable">
        <thead>
          <tr>
            <th class="no-print">İŞLEM</th>
            <th>TARİH</th>
            <th>ARAÇ PLAKASI</th>
            <th>DOLAP</th>
            <th>MALZEME ADI</th>
            <th>ADET</th>
            <th>DURUM</th>
            <th>EKLEYEN PERSONEL</th>
            <th>DEĞİŞİM PLAKASI</th>
            <th>DEĞİŞİM TARİHİ</th>
            <th>DEĞİŞEN PERSONEL</th>
            <th>AÇIKLAMA</th>
          </tr>
        </thead>
        <tbody id="tableBody">
          <tr><td colspan="12" style="text-align:center;">VERİLER YÜKLENİYOR...</td></tr>
        </tbody>
      </table>
    </div>

    <!-- MOBİL UYGULAMA KART LİSTESİ -->
    <div class="mobile-list" id="mobileList">
      <div style="text-align:center; padding:16px; color:#64748b;">VERİLER YÜKLENİYOR...</div>
    </div>
  </div>
</div>

<!-- MOBİL ALT HIZLI BAR -->
<nav class="bottom-nav" aria-label="HIZLI ERİŞİM">
  <button type="button" class="primary-nav" onclick="scrollToEl('formSection')">+ YENİ KAYIT</button>
  <button type="button" onclick="scrollToEl('listSection')">📋 KAYITLAR</button>
  <button type="button" onclick="loadData()">↻ YENİLE</button>
</nav>

<!-- ŞİFRE DOĞRULAMA MODALI -->
<div class="modal-backdrop" id="pinModal">
  <div class="modal-box">
    <h3 id="pinModalTitle">İŞLEM ŞİFRESİ</h3>
    <p>DÜZENLEME VEYA SİLME İŞLEMİ İÇİN 6 HANELİ ŞİFREYİ GİRİNİZ.</p>
    <input type="password" id="pinInput" inputmode="numeric" maxlength="10" placeholder="••••••" autocomplete="off" onkeydown="if(event.key==='Enter') verifyPin()" />
    <div class="modal-actions">
      <button type="button" class="btn btn-cancel" style="display:inline-block;" onclick="closePinModal()">İPTAL</button>
      <button type="button" class="btn btn-update" style="display:inline-block;" onclick="verifyPin()">ONAYLA</button>
    </div>
  </div>
</div>

<script>
  const SCRIPT_URL = "https://script.google.com/macros/s/AKfycbxAyGIRuniU7L1g7xB7ZZtvcD_ewPvL-aQUuTXAzSoZiH5qFh4uQ4ApwP7qJRBeltKO/exec";
  const ACTION_PIN = "394393";

  let allRecords = [];
  let filteredRecords = [];
  let pendingAction = null;
  let pendingRowIndex = null;

  let definitions = {
    plakalar: ["01BIC466","01YS955","01YS956","01AHB740","01DAA59","01AHU548","01AHY816","01AIS669","01DAA51"],
    dolaplar: ["KUPA İÇİ","SOL ÖN","SOL ORTA","SOL ALT","SOL ARKA","POMPA","SAĞ ARKA","SAĞ ALT","SAĞ ORTA","SAĞ ÖN","ARAÇ ÜSTÜ"],
    durumlar: ["VAR","YOK","YENİ EKİPMAN","DEĞİŞİM","DEFORME"],
    personeller: ["MURAT ORTAÇ","OĞUZHAN KARAPINAR","MUHAMMET GÜL","MEHMET AŞICI","BERKAY KESKİN","CAN BUZDAĞ","FERHAT DOĞAN","VEYSİ GÜLSÜN","RAMAZAN BAYTEKİN","FATİH BAYRAM (AMİR)"]
  };

  function toUpperTR(val) {
    return String(val ?? "").toLocaleUpperCase("tr");
  }

  function forceUpperInput(el) {
    const start = el.selectionStart;
    const end = el.selectionEnd;
    const upper = toUpperTR(el.value);
    if (el.value !== upper) {
      el.value = upper;
      if (typeof start === "number" && typeof end === "number") {
        el.setSelectionRange(start, end);
      }
    }
  }

  function clearSearchBox() {
    const searchEl = document.getElementById("searchInput");
    if (searchEl) searchEl.value = "";
  }

  function attachManifest() {
    try {
      const manifest = {
        name: "İTFAİYE ARAÇ MALZEME TAKİP",
        short_name: "İTFAİYE MALZEME",
        start_url: ".",
        display: "standalone",
        background_color: "#eef2f6",
        theme_color: "#1e293b"
      };
      const blob = new Blob([JSON.stringify(manifest)], { type: "application/json" });
      const link = document.createElement("link");
      link.rel = "manifest";
      link.href = URL.createObjectURL(blob);
      document.head.appendChild(link);
    } catch (e) {}
  }

  function scrollToEl(id) {
    const el = document.getElementById(id);
    if (el) el.scrollIntoView({ behavior: "smooth", block: "start" });
  }

  window.addEventListener("DOMContentLoaded", () => {
    clearSearchBox();
    attachManifest();
  });
  window.addEventListener("pageshow", clearSearchBox);

  window.onload = () => {
    clearSearchBox();
    setDefaultDates();
    populateDropdowns();
    loadData();
  };

  function getTodayISO() {
    const now = new Date();
    const offset = now.getTimezoneOffset() * 60000;
    return new Date(now - offset).toISOString().split("T")[0];
  }

  function setDefaultDates() {
    document.getElementById("tarih").value = getTodayISO();
    document.getElementById("degisimTarihi").value = "";
  }

  function toISODate(dateStr) {
    if (!dateStr) return "";
    if (dateStr.includes("-")) return dateStr.split("T")[0];
    const parts = dateStr.split(".");
    if (parts.length === 3) return `${parts[2]}-${parts[1].padStart(2,'0')}-${parts[0].padStart(2,'0')}`;
    return "";
  }

  function toTRDate(isoStr) {
    if (!isoStr) return "";
    const parts = isoStr.split("-");
    if (parts.length === 3) return `${parts[2]}.${parts[1]}.${parts[0]}`;
    return isoStr;
  }

  function changeQty(delta) {
    const input = document.getElementById("adet");
    let val = parseInt(input.value) || 0;
    val = Math.max(0, val + delta);
    input.value = val;
    updateTransferHint();
  }

  function updateTransferHint() {
    const hint = document.getElementById("transferHint");
    const adetLabel = document.getElementById("adetLabel");
    const isEditing = Boolean(document.getElementById("editRowIndex").value);
    const srcPlate = toUpperTR(document.getElementById("aracPlakasi").value);
    const dstPlate = toUpperTR(document.getElementById("degisimPlakasi").value);
    const qty = Number(document.getElementById("adet").value) || 0;
    const origQty = Number(document.getElementById("originalQty").value) || 0;

    if (isEditing && dstPlate && dstPlate !== srcPlate && qty > 0) {
      adetLabel.textContent = "DEĞİŞİM / AKTARILACAK ADET";
      const remaining = Math.max(0, origQty - qty);
      hint.style.display = "block";
      hint.textContent = toUpperTR(`AKTARIM ÖNİZLEME: ${srcPlate} (MEVCUT ${origQty}) → ${qty} ADET ${dstPlate} PLAKASINA AKTARILACAK, ${srcPlate} ÜZERİNDE ${remaining} ADET KALACAK.`);
    } else {
      adetLabel.textContent = "ADET";
      hint.style.display = "none";
      hint.textContent = "";
    }
  }

  function populateDropdowns() {
    fillSelect("aracPlakasi", definitions.plakalar, "SEÇİNİZ...");
    fillSelect("degisimPlakasi", definitions.plakalar, "YOK / SEÇİNİZ...");
    fillSelect("dolap", definitions.dolaplar, "SEÇİNİZ...");
    fillSelect("durum", definitions.durumlar, "SEÇİNİZ...");
    fillSelect("ekleyenPersonel", definitions.personeller, "SEÇİNİZ...");
    fillSelect("degisenPersonel", definitions.personeller, "YOK / SEÇİNİZ...");

    fillSelect("filterPlaka", definitions.plakalar, "TÜM PLAKALAR");
    fillSelect("filterDolap", definitions.dolaplar, "TÜM DOLAPLAR");
    fillSelect("filterDurum", definitions.durumlar, "TÜM DURUMLAR");
    fillSelect("filterPersonel", definitions.personeller, "TÜM PERSONELLER");
  }

  function fillSelect(id, items, defaultText) {
    const sel = document.getElementById(id);
    const currentVal = toUpperTR(sel.value);
    const upperItems = items.map(i => toUpperTR(i));
    sel.innerHTML = `<option value="">${toUpperTR(defaultText)}</option>`;
    upperItems.forEach(item => {
      const opt = document.createElement("option");
      opt.value = item;
      opt.textContent = item;
      sel.appendChild(opt);
    });
    if (currentVal && upperItems.includes(currentVal)) sel.value = currentVal;
  }

  function setStatus(text, isError = false) {
    const el = document.getElementById("syncStatus");
    el.textContent = toUpperTR(text);
    el.style.background = isError ? "#b91c1c" : "rgba(255, 255, 255, 0.16)";
  }

  async function loadData() {
    setStatus("SENKRONİZE EDİLİYOR...");
    try {
      const res = await fetch(`${SCRIPT_URL}?action=getAll`);
      const json = await res.json();
      if (json.status === "success") {
        allRecords = (json.records || []).map(r => ({
          ...r,
          tarih: toUpperTR(r.tarih),
          aracPlakasi: toUpperTR(r.aracPlakasi),
          dolap: toUpperTR(r.dolap),
          malzemeAdi: toUpperTR(r.malzemeAdi),
          adet: toUpperTR(r.adet),
          durum: toUpperTR(r.durum),
          ekleyenPersonel: toUpperTR(r.ekleyenPersonel),
          degisimPlakasi: toUpperTR(r.degisimPlakasi),
          degisimTarihi: toUpperTR(r.degisimTarihi),
          aciklama: toUpperTR(r.aciklama),
          degisenPersonel: toUpperTR(r.degisenPersonel)
        }));
        if (json.definitions && json.definitions.plakalar && json.definitions.plakalar.length > 0) {
          definitions = {
            plakalar: json.definitions.plakalar.map(toUpperTR),
            dolaplar: (json.definitions.dolaplar || []).map(toUpperTR),
            durumlar: (json.definitions.durumlar || []).map(toUpperTR),
            personeller: (json.definitions.personeller || []).map(toUpperTR)
          };
          populateDropdowns();
        }
        renderTable();
        setStatus("SENKRONİZE EDİLDİ ✔");
      } else {
        setStatus("HATA: " + toUpperTR(json.message), true);
      }
    } catch (err) {
      setStatus("BAĞLANTI HATASI", true);
      console.error(err);
    }
  }

  async function saveRecord(action) {
    const malzeme = toUpperTR(document.getElementById("malzemeAdi").value.trim());
    const plaka = toUpperTR(document.getElementById("aracPlakasi").value);
    const degisimPlakasi = toUpperTR(document.getElementById("degisimPlakasi").value);
    const isEditing = action === "update";
    const applyTransferQty = Boolean(isEditing && degisimPlakasi && degisimPlakasi !== plaka);

    if (!plaka || !malzeme) {
      alert("LÜTFEN EN AZ ARAÇ PLAKASI VE MALZEME ADI ALANLARINI DOLDURUNUZ.");
      return;
    }

    const payload = {
      rowIndex: document.getElementById("editRowIndex").value,
      applyTransferQty: applyTransferQty,
      tarih: toUpperTR(toTRDate(document.getElementById("tarih").value)),
      aracPlakasi: plaka,
      dolap: toUpperTR(document.getElementById("dolap").value),
      malzemeAdi: malzeme,
      adet: document.getElementById("adet").value,
      durum: toUpperTR(document.getElementById("durum").value),
      ekleyenPersonel: toUpperTR(document.getElementById("ekleyenPersonel").value),
      degisimPlakasi: degisimPlakasi,
      degisimTarihi: toUpperTR(toTRDate(document.getElementById("degisimTarihi").value)),
      aciklama: toUpperTR(document.getElementById("aciklama").value.trim()),
      degisenPersonel: toUpperTR(document.getElementById("degisenPersonel").value)
    };

    setStatus("KAYDEDİLİYOR...");
    try {
      const res = await fetch(SCRIPT_URL, {
        method: "POST",
        body: JSON.stringify({ action: action, data: payload })
      });
      const json = await res.json();
      if (json.status === "success") {
        allRecords = (json.records || []).map(r => ({
          ...r,
          tarih: toUpperTR(r.tarih),
          aracPlakasi: toUpperTR(r.aracPlakasi),
          dolap: toUpperTR(r.dolap),
          malzemeAdi: toUpperTR(r.malzemeAdi),
          adet: toUpperTR(r.adet),
          durum: toUpperTR(r.durum),
          ekleyenPersonel: toUpperTR(r.ekleyenPersonel),
          degisimPlakasi: toUpperTR(r.degisimPlakasi),
          degisimTarihi: toUpperTR(r.degisimTarihi),
          aciklama: toUpperTR(r.aciklama),
          degisenPersonel: toUpperTR(r.degisenPersonel)
        }));
        resetForm();
        renderTable();
        setStatus(toUpperTR(json.message) + " ✔");
      } else {
        alert("HATA: " + toUpperTR(json.message));
        setStatus("KAYIT HATASI", true);
      }
    } catch (err) {
      alert("SUNUCU HATASI OLUŞTU.");
      setStatus("BAĞLANTI HATASI", true);
    }
  }

  function requestPin(actionType, rowIndex) {
    pendingAction = actionType;
    pendingRowIndex = rowIndex;
    document.getElementById("pinModalTitle").textContent = actionType === "edit" ? "DÜZENLEME ŞİFRESİ" : "SİLME ŞİFRESİ";
    const input = document.getElementById("pinInput");
    input.value = "";
    document.getElementById("pinModal").style.display = "flex";
    setTimeout(() => input.focus(), 50);
  }

  function closePinModal() {
    document.getElementById("pinModal").style.display = "none";
    pendingAction = null;
    pendingRowIndex = null;
  }

  function verifyPin() {
    const val = document.getElementById("pinInput").value.trim();
    if (val !== ACTION_PIN) {
      alert("HATALI ŞİFRE!");
      document.getElementById("pinInput").value = "";
      document.getElementById("pinInput").focus();
      return;
    }
    const act = pendingAction;
    const idx = pendingRowIndex;
    closePinModal();
    if (act === "edit") {
      editRecord(idx);
    } else if (act === "delete") {
      deleteRecord(idx);
    }
  }

  function editRecord(rowIndex) {
    const rec = allRecords.find(r => r.rowIndex === rowIndex);
    if (!rec) return;

    const currentQty = Number(rec.adet) || 1;
    document.getElementById("editRowIndex").value = rec.rowIndex;
    document.getElementById("originalQty").value = currentQty;
    document.getElementById("tarih").value = toISODate(rec.tarih);
    document.getElementById("aracPlakasi").value = toUpperTR(rec.aracPlakasi);
    document.getElementById("dolap").value = toUpperTR(rec.dolap);
    document.getElementById("malzemeAdi").value = toUpperTR(rec.malzemeAdi);
    document.getElementById("adet").value = currentQty;
    document.getElementById("durum").value = toUpperTR(rec.durum);
    document.getElementById("ekleyenPersonel").value = toUpperTR(rec.ekleyenPersonel);
    document.getElementById("degisimPlakasi").value = toUpperTR(rec.degisimPlakasi);
    document.getElementById("degisimTarihi").value = toISODate(rec.degisimTarihi);
    document.getElementById("aciklama").value = toUpperTR(rec.aciklama);
    document.getElementById("degisenPersonel").value = toUpperTR(rec.degisenPersonel);

    document.getElementById("formTitle").textContent = `KAYIT DÜZENLENİYOR (SATIR #${rec.rowIndex})`;
    document.getElementById("btnAdd").style.display = "none";
    document.getElementById("btnUpdate").style.display = "inline-flex";
    document.getElementById("btnCancel").style.display = "inline-flex";
    updateTransferHint();
    window.scrollTo({ top: 0, behavior: "smooth" });
  }

  async function deleteRecord(rowIndex) {
    if (!confirm("BU KAYDI GOOGLE SHEET'TEN KALICI OLARAK SİLMEK İSTEDİĞİNİZE EMİN MİSİNİZ?")) return;

    setStatus("SİLİNİYOR...");
    try {
      const res = await fetch(SCRIPT_URL, {
        method: "POST",
        body: JSON.stringify({ action: "delete", data: { rowIndex: rowIndex } })
      });
      const json = await res.json();
      if (json.status === "success") {
        allRecords = (json.records || []).map(r => ({
          ...r,
          tarih: toUpperTR(r.tarih),
          aracPlakasi: toUpperTR(r.aracPlakasi),
          dolap: toUpperTR(r.dolap),
          malzemeAdi: toUpperTR(r.malzemeAdi),
          adet: toUpperTR(r.adet),
          durum: toUpperTR(r.durum),
          ekleyenPersonel: toUpperTR(r.ekleyenPersonel),
          degisimPlakasi: toUpperTR(r.degisimPlakasi),
          degisimTarihi: toUpperTR(r.degisimTarihi),
          aciklama: toUpperTR(r.aciklama),
          degisenPersonel: toUpperTR(r.degisenPersonel)
        }));
        renderTable();
        setStatus("KAYIT SİLİNDİ ✔");
      } else {
        alert("SİLME HATASI: " + toUpperTR(json.message));
      }
    } catch (err) {
      alert("BAĞLANTI HATASI.");
    }
  }

  function resetForm() {
    document.getElementById("editRowIndex").value = "";
    document.getElementById("originalQty").value = "0";
    setDefaultDates();
    document.getElementById("aracPlakasi").value = "";
    document.getElementById("dolap").value = "";
    document.getElementById("malzemeAdi").value = "";
    document.getElementById("adet").value = "1";
    document.getElementById("durum").value = "";
    document.getElementById("ekleyenPersonel").value = "";
    document.getElementById("degisimPlakasi").value = "";
    document.getElementById("aciklama").value = "";
    document.getElementById("degisenPersonel").value = "";

    document.getElementById("formTitle").textContent = "YENİ MALZEME / DEĞİŞİM KAYDI";
    document.getElementById("btnAdd").style.display = "inline-flex";
    document.getElementById("btnUpdate").style.display = "none";
    document.getElementById("btnCancel").style.display = "none";
    updateTransferHint();
  }

  function getBadgeClass(durum) {
    const d = toUpperTR(durum);
    if (d === "VAR") return "badge-var";
    if (d === "YOK") return "badge-yok";
    if (d === "DEFORME") return "badge-deforme";
    if (d === "DEĞİŞİM") return "badge-degisim";
    return "badge-yeni";
  }

  function renderTable() {
    const q = toUpperTR(document.getElementById("searchInput").value);
    const fPlaka = toUpperTR(document.getElementById("filterPlaka").value);
    const fDolap = toUpperTR(document.getElementById("filterDolap").value);
    const fDurum = toUpperTR(document.getElementById("filterDurum").value);
    const fPers = toUpperTR(document.getElementById("filterPersonel").value);

    filteredRecords = allRecords.filter(r => {
      const matchSearch = !q ||
        toUpperTR(r.malzemeAdi).includes(q) ||
        toUpperTR(r.aciklama).includes(q) ||
        toUpperTR(r.dolap).includes(q) ||
        toUpperTR(r.aracPlakasi).includes(q);
      const matchPlaka = !fPlaka || toUpperTR(r.aracPlakasi) === fPlaka || toUpperTR(r.degisimPlakasi) === fPlaka;
      const matchDolap = !fDolap || toUpperTR(r.dolap) === fDolap;
      const matchDurum = !fDurum || toUpperTR(r.durum) === fDurum;
      const matchPers = !fPers || toUpperTR(r.ekleyenPersonel) === fPers || toUpperTR(r.degisenPersonel) === fPers;
      return matchSearch && matchPlaka && matchDolap && matchDurum && matchPers;
    });

    document.getElementById("recordCount").textContent = filteredRecords.length;
    const tbody = document.getElementById("tableBody");
    const mobileList = document.getElementById("mobileList");

    if (filteredRecords.length === 0) {
      tbody.innerHTML = `<tr><td colspan="12" style="text-align:center; padding:16px;">KAYIT BULUNAMADI.</td></tr>`;
      mobileList.innerHTML = `<div style="text-align:center; padding:16px; color:#64748b;">KAYIT BULUNAMADI.</div>`;
      return;
    }

    tbody.innerHTML = filteredRecords.map(r => `
      <tr>
        <td class="no-print">
          <div class="action-btns">
            <button class="btn-sm btn-edit" onclick="requestPin('edit', ${r.rowIndex})">DÜZENLE</button>
            <button class="btn-sm btn-del" onclick="requestPin('delete', ${r.rowIndex})">SİL</button>
          </div>
        </td>
        <td>${escapeHtml(toUpperTR(r.tarih))}</td>
        <td><strong>${escapeHtml(toUpperTR(r.aracPlakasi))}</strong></td>
        <td>${escapeHtml(toUpperTR(r.dolap))}</td>
        <td>${escapeHtml(toUpperTR(r.malzemeAdi))}</td>
        <td><strong>${escapeHtml(toUpperTR(r.adet))}</strong></td>
        <td><span class="badge ${getBadgeClass(r.durum)}">${escapeHtml(toUpperTR(r.durum))}</span></td>
        <td>${escapeHtml(toUpperTR(r.ekleyenPersonel))}</td>
        <td>${escapeHtml(toUpperTR(r.degisimPlakasi))}</td>
        <td>${escapeHtml(toUpperTR(r.degisimTarihi))}</td>
        <td>${escapeHtml(toUpperTR(r.degisenPersonel))}</td>
        <td>${escapeHtml(toUpperTR(r.aciklama))}</td>
      </tr>
    `).join("");

    mobileList.innerHTML = filteredRecords.map(r => `
      <div class="m-card">
        <div class="m-card-top">
          <div>
            <div class="m-plate">${escapeHtml(toUpperTR(r.aracPlakasi || "-"))} · ${escapeHtml(toUpperTR(r.dolap || "-"))}</div>
            <div class="m-sub">${escapeHtml(toUpperTR(r.tarih || "-"))} · ADET: <b>${escapeHtml(toUpperTR(r.adet || "1"))}</b></div>
          </div>
          <span class="badge ${getBadgeClass(r.durum)}">${escapeHtml(toUpperTR(r.durum || "-"))}</span>
        </div>
        <div class="m-item">${escapeHtml(toUpperTR(r.malzemeAdi || "-"))}</div>
        <div class="m-meta">
          <span><b>EKLEYEN:</b> ${escapeHtml(toUpperTR(r.ekleyenPersonel || "-"))}</span>
          <span><b>DEĞİŞEN:</b> ${escapeHtml(toUpperTR(r.degisenPersonel || "-"))}</span>
          <span><b>DEĞ. PLAKA:</b> ${escapeHtml(toUpperTR(r.degisimPlakasi || "-"))}</span>
          <span><b>DEĞ. TARİH:</b> ${escapeHtml(toUpperTR(r.degisimTarihi || "-"))}</span>
        </div>
        ${r.aciklama ? `<div class="m-note"><b>AÇIKLAMA:</b> ${escapeHtml(toUpperTR(r.aciklama))}</div>` : ""}
        <div class="m-actions">
          <button class="btn-sm btn-edit" onclick="requestPin('edit', ${r.rowIndex})">DÜZENLE</button>
          <button class="btn-sm btn-del" onclick="requestPin('delete', ${r.rowIndex})">SİL</button>
        </div>
      </div>
    `).join("");
  }

  function printPDF() {
    window.print();
  }

  function exportExcel() {
    if (!filteredRecords || filteredRecords.length === 0) {
      alert("İNDİRİLECEK KAYIT BULUNAMADI.");
      return;
    }

    const headers = [
      "TARİH", "ARAÇ PLAKASI", "DOLAP", "MALZEME ADI", "ADET",
      "DURUM", "EKLEYEN PERSONEL", "DEĞİŞİM PLAKASI", "DEĞİŞİM TARİHİ",
      "DEĞİŞEN PERSONEL", "AÇIKLAMA"
    ];

    let rowsHtml = "<tr>" + headers.map(h => `<th style="background:#1e293b;color:#fff;border:1px solid #ccc;">${h}</th>`).join("") + "</tr>";

    filteredRecords.forEach(r => {
      const cells = [
        toUpperTR(r.tarih), toUpperTR(r.aracPlakasi), toUpperTR(r.dolap), toUpperTR(r.malzemeAdi), toUpperTR(r.adet),
        toUpperTR(r.durum), toUpperTR(r.ekleyenPersonel), toUpperTR(r.degisimPlakasi), toUpperTR(r.degisimTarihi),
        toUpperTR(r.degisenPersonel), toUpperTR(r.aciklama)
      ];
      rowsHtml += "<tr>" + cells.map(c => `<td style="border:1px solid #ccc;">${escapeHtml(c || "")}</td>`).join("") + "</tr>";
    });

    const excelContent = `
      <html xmlns:o="urn:schemas-microsoft-com:office:office"
            xmlns:x="urn:schemas-microsoft-com:office:excel"
            xmlns="http://www.w3.org/TR/REC-html40">
      <head><meta charset="UTF-8"></head>
      <body><table>${rowsHtml}</table></body></html>
    `;

    const blob = new Blob(["\ufeff" + excelContent], { type: "application/vnd.ms-excel;charset=utf-8;" });
    const url = URL.createObjectURL(blob);
    const link = document.createElement("a");
    link.href = url;
    link.download = `İTFAİYE_MALZEME_TAKİP_${getTodayISO()}.XLS`;
    document.body.appendChild(link);
    link.click();
    document.body.removeChild(link);
    URL.revokeObjectURL(url);
  }

  function escapeHtml(str) {
    return String(str)
      .replace(/&/g, "&amp;")
      .replace(/</g, "&lt;")
      .replace(/>/g, "&gt;")
      .replace(/"/g, "&quot;");
  }
</script>
</body>
</html>
