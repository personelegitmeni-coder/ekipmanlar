<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="theme-color" content="#1e293b" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="İtfaiye Malzeme" />
  <meta name="mobile-web-app-capable" content="yes" />
  <title>İtfaiye Araç Malzeme ve Değişim Takip</title>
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

    /* Uygulama Üst Bar */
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

    /* Hızlı Tanım / Personel Ekleme */
    .def-box {
      margin-top: 16px;
      padding-top: 14px;
      border-top: 1px dashed #cbd5e1;
    }
    .def-title {
      font-size: 0.84rem;
      font-weight: 700;
      color: var(--secondary);
      margin-bottom: 10px;
    }
    .def-grid {
      display: grid;
      grid-template-columns: 180px 1fr auto;
      gap: 10px;
      align-items: center;
    }
    .def-grid select, .def-grid input {
      width: 100%;
      min-width: 0;
      padding: 9px 11px;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      font-size: 0.9rem;
      background: #fff;
      min-height: 40px;
    }

    /* Filtre Alanı */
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

    /* Masaüstü Tablo Görünümü */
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

    /* Mobil Uygulama Kart Görünümü */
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

    /* Alt Uygulama Barı (Mobil) */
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

    /* Şifre Modalı */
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
      .def-grid {
        grid-template-columns: minmax(0, 1fr);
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
    <h1>🚒 İtfaiye Araç Malzeme ve Değişim</h1>
    <div id="syncStatus" class="sync-status">Bağlanıyor...</div>
  </header>

  <!-- FORM ALANI -->
  <div class="card form-card" id="formSection">
    <div class="card-header">
      <div class="card-title" id="formTitle">Yeni Malzeme / Değişim Kaydı</div>
    </div>
    <input type="hidden" id="editRowIndex" value="" />

    <div class="form-grid">
      <div class="form-group">
        <label>TARİH</label>
        <input type="date" id="tarih" />
      </div>

      <div class="form-group">
        <label>ARAÇ PLAKASI</label>
        <select id="aracPlakasi"></select>
      </div>

      <div class="form-group">
        <label>DOLAP</label>
        <select id="dolap"></select>
      </div>

      <div class="form-group">
        <label>MALZEME ADI</label>
        <input type="text" id="malzemeAdi" placeholder="Örn: Tahliye Hortumu 75mm" autocomplete="off" />
      </div>

      <div class="form-group">
        <label>ADET</label>
        <div class="qty-control">
          <button type="button" onclick="changeQty(-1)">−</button>
          <input type="number" id="adet" value="1" min="0" />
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
        <select id="degisimPlakasi"></select>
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
        <input type="text" id="aciklama" placeholder="Varsa açıklama veya seri no giriniz..." autocomplete="off" />
      </div>
    </div>

    <div class="btn-bar">
      <button type="button" class="btn btn-add" id="btnAdd" onclick="saveRecord('add')">+ Ekle / Kaydet</button>
      <button type="button" class="btn btn-update" id="btnUpdate" onclick="saveRecord('update')">✔ Değişiklikleri Kaydet</button>
      <button type="button" class="btn btn-cancel" id="btnCancel" onclick="resetForm()">İptal</button>
      <button type="button" class="btn btn-refresh" onclick="loadData()">↻ Yenile</button>
    </div>

    <!-- YENİ PERSONEL / TANIM EKLEME -->
    <div class="def-box">
      <div class="def-title">Yeni Personel / Tanım Ekle ("Tanimlar" Sayfasına Kaydeder)</div>
      <div class="def-grid">
        <select id="newDefCategory">
          <option value="PERSONEL">PERSONEL</option>
          <option value="ARAÇ PLAKASI">ARAÇ PLAKASI</option>
          <option value="DOLAP">DOLAP</option>
          <option value="DURUM">DURUM</option>
        </select>
        <input type="text" id="newDefValue" placeholder="Örn: Ahmet YILMAZ" autocomplete="off" onkeydown="if(event.key==='Enter') addDefinitionItem()" />
        <button type="button" class="btn btn-add" onclick="addDefinitionItem()">+ Tanım Kaydet</button>
      </div>
    </div>
  </div>

  <!-- FİLTRE VE LİSTE ALANI -->
  <div class="card" id="listSection">
    <div class="card-header">
      <div class="card-title">Kayıtlı Malzeme ve Değişim Listesi (<span id="recordCount">0</span>)</div>
      <div class="export-btns">
        <button type="button" class="btn btn-pdf" onclick="printPDF()">🖨 PDF Yazdır</button>
        <button type="button" class="btn btn-excel" onclick="exportExcel()">📊 Excel İndir</button>
      </div>
    </div>

    <div class="filter-bar">
      <input type="search" id="searchInput" name="malzeme_filtre_kutu" placeholder="🔍 Malzeme, açıklama, dolap ara..." autocomplete="off" autocorrect="off" autocapitalize="off" spellcheck="false" oninput="renderTable()" />
      <select id="filterPlaka" onchange="renderTable()"><option value="">Tüm Plakalar</option></select>
      <select id="filterDolap" onchange="renderTable()"><option value="">Tüm Dolaplar</option></select>
      <select id="filterDurum" onchange="renderTable()"><option value="">Tüm Durumlar</option></select>
      <select id="filterPersonel" onchange="renderTable()"><option value="">Tüm Personeller</option></select>
    </div>

    <!-- MASAÜSTÜ TABLO -->
    <div class="table-wrap">
      <table id="dataTable">
        <thead>
          <tr>
            <th class="no-print">İşlem</th>
            <th>Tarih</th>
            <th>Araç Plakası</th>
            <th>Dolap</th>
            <th>Malzeme Adı</th>
            <th>Adet</th>
            <th>Durum</th>
            <th>Ekleyen Personel</th>
            <th>Değişim Plakası</th>
            <th>Değişim Tarihi</th>
            <th>Değişen Personel</th>
            <th>Açıklama</th>
          </tr>
        </thead>
        <tbody id="tableBody">
          <tr><td colspan="12" style="text-align:center;">Veriler yükleniyor...</td></tr>
        </tbody>
      </table>
    </div>

    <!-- MOBİL UYGULAMA KART LİSTESİ -->
    <div class="mobile-list" id="mobileList">
      <div style="text-align:center; padding:16px; color:#64748b;">Veriler yükleniyor...</div>
    </div>
  </div>
</div>

<!-- MOBİL ALT HIZLI BAR -->
<nav class="bottom-nav" aria-label="Hızlı Erişim">
  <button type="button" class="primary-nav" onclick="scrollToEl('formSection')">+ Yeni Kayıt</button>
  <button type="button" onclick="scrollToEl('listSection')">📋 Kayıtlar</button>
  <button type="button" onclick="loadData()">↻ Yenile</button>
</nav>

<!-- ŞİFRE DOĞRULAMA MODALI -->
<div class="modal-backdrop" id="pinModal">
  <div class="modal-box">
    <h3 id="pinModalTitle">İşlem Şifresi</h3>
    <p>Düzenleme veya silme işlemi için 6 haneli şifreyi giriniz.</p>
    <input type="password" id="pinInput" inputmode="numeric" maxlength="10" placeholder="••••••" autocomplete="off" onkeydown="if(event.key==='Enter') verifyPin()" />
    <div class="modal-actions">
      <button type="button" class="btn btn-cancel" style="display:inline-block;" onclick="closePinModal()">İptal</button>
      <button type="button" class="btn btn-update" style="display:inline-block;" onclick="verifyPin()">Onayla</button>
    </div>
  </div>
</div>

<script>
  const SCRIPT_URL = "https://script.google.com/macros/s/AKfycbz9acecCaOXHKTdtnxBnX2tS70BH6sDwbxjuCzaioQ8DW5rI1BXtFcAfnZmDOc55Dt9/exec";
  const ACTION_PIN = "394393";

  let allRecords = [];
  let filteredRecords = [];
  let pendingAction = null;
  let pendingRowIndex = null;

  let definitions = {
    plakalar: ["01BIC466","01YS955","01YS956","01AHB740","01DAA59","01AHU548","01AHY816","01AIS669","01DAA51"],
    dolaplar: ["KUPA İÇİ","SOL ÖN","SOL ORTA","SOL ALT","SOL ARKA","POMPA","SAĞ ARKA","SAĞ ALT","SAĞ ORTA","SAĞ ÖN","ARAÇ ÜSTÜ"],
    durumlar: ["VAR","YOK","YENİ EKİPMAN","DEĞİŞİM","DEFORME"],
    personeller: ["Murat ORTAÇ","Oğuzhan Karapınar","Muhammet GÜL","Mehmet AŞICI","Berkay KESKİN","Can BUZDAĞ","Ferhat DOĞAN","Veysi GÜLSÜN","Ramazan BAYTEKİN","Fatih BAYRAM (AMİR)"]
  };

  function clearSearchBox() {
    const searchEl = document.getElementById("searchInput");
    if (searchEl) searchEl.value = "";
  }

  function attachManifest() {
    try {
      const manifest = {
        name: "İtfaiye Araç Malzeme Takip",
        short_name: "İtfaiye Malzeme",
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
  }

  function populateDropdowns() {
    fillSelect("aracPlakasi", definitions.plakalar, "Seçiniz...");
    fillSelect("degisimPlakasi", definitions.plakalar, "Yok / Seçiniz...");
    fillSelect("dolap", definitions.dolaplar, "Seçiniz...");
    fillSelect("durum", definitions.durumlar, "Seçiniz...");
    fillSelect("ekleyenPersonel", definitions.personeller, "Seçiniz...");
    fillSelect("degisenPersonel", definitions.personeller, "Yok / Seçiniz...");

    fillSelect("filterPlaka", definitions.plakalar, "Tüm Plakalar");
    fillSelect("filterDolap", definitions.dolaplar, "Tüm Dolaplar");
    fillSelect("filterDurum", definitions.durumlar, "Tüm Durumlar");
    fillSelect("filterPersonel", definitions.personeller, "Tüm Personeller");
  }

  function fillSelect(id, items, defaultText) {
    const sel = document.getElementById(id);
    const currentVal = sel.value;
    sel.innerHTML = `<option value="">${defaultText}</option>`;
    items.forEach(item => {
      const opt = document.createElement("option");
      opt.value = item;
      opt.textContent = item;
      sel.appendChild(opt);
    });
    if (currentVal && items.includes(currentVal)) sel.value = currentVal;
  }

  function setStatus(text, isError = false) {
    const el = document.getElementById("syncStatus");
    el.textContent = text;
    el.style.background = isError ? "#b91c1c" : "rgba(255, 255, 255, 0.16)";
  }

  async function loadData() {
    setStatus("Senkronize ediliyor...");
    try {
      const res = await fetch(`${SCRIPT_URL}?action=getAll`);
      const json = await res.json();
      if (json.status === "success") {
        allRecords = json.records || [];
        if (json.definitions && json.definitions.plakalar.length > 0) {
          definitions = json.definitions;
          populateDropdowns();
        }
        renderTable();
        setStatus("Senkronize Edildi ✔");
      } else {
        setStatus("Hata: " + json.message, true);
      }
    } catch (err) {
      setStatus("Bağlantı Hatası", true);
      console.error(err);
    }
  }

  async function addDefinitionItem() {
    const category = document.getElementById("newDefCategory").value;
    const input = document.getElementById("newDefValue");
    const value = input.value.trim();

    if (!value) {
      alert("Lütfen eklenecek ismi veya değeri yazınız.");
      input.focus();
      return;
    }

    setStatus("Tanım kaydediliyor...");
    try {
      const res = await fetch(SCRIPT_URL, {
        method: "POST",
        body: JSON.stringify({
          action: "addDefinition",
          data: { category, value }
        })
      });
      const json = await res.json();
      if (json.status === "success") {
        if (json.definitions) {
          definitions = json.definitions;
        } else if (category === "PERSONEL" && !definitions.personeller.includes(value)) {
          definitions.personeller.push(value);
        }
        populateDropdowns();
        if (category === "PERSONEL") {
          document.getElementById("ekleyenPersonel").value = value;
        }
        input.value = "";
        setStatus("Yeni tanım eklendi ✔");
      } else {
        alert("Tanım eklenemedi: " + json.message);
        setStatus("Tanım Hatası", true);
      }
    } catch (err) {
      alert("Bağlantı hatası oluştu.");
      setStatus("Bağlantı Hatası", true);
    }
  }

  async function saveRecord(action) {
    const malzeme = document.getElementById("malzemeAdi").value.trim();
    const plaka = document.getElementById("aracPlakasi").value;

    if (!plaka || !malzeme) {
      alert("Lütfen en az Araç Plakası ve Malzeme Adı alanlarını doldurunuz.");
      return;
    }

    const payload = {
      rowIndex: document.getElementById("editRowIndex").value,
      tarih: toTRDate(document.getElementById("tarih").value),
      aracPlakasi: plaka,
      dolap: document.getElementById("dolap").value,
      malzemeAdi: malzeme,
      adet: document.getElementById("adet").value,
      durum: document.getElementById("durum").value,
      ekleyenPersonel: document.getElementById("ekleyenPersonel").value,
      degisimPlakasi: document.getElementById("degisimPlakasi").value,
      degisimTarihi: toTRDate(document.getElementById("degisimTarihi").value),
      aciklama: document.getElementById("aciklama").value.trim(),
      degisenPersonel: document.getElementById("degisenPersonel").value
    };

    setStatus("Kaydediliyor...");
    try {
      const res = await fetch(SCRIPT_URL, {
        method: "POST",
        body: JSON.stringify({ action: action, data: payload })
      });
      const json = await res.json();
      if (json.status === "success") {
        allRecords = json.records || [];
        resetForm();
        renderTable();
        setStatus(json.message + " ✔");
      } else {
        alert("Hata: " + json.message);
        setStatus("Kayıt Hatası", true);
      }
    } catch (err) {
      alert("Sunucu hatası oluştu.");
      setStatus("Bağlantı Hatası", true);
    }
  }

  function requestPin(actionType, rowIndex) {
    pendingAction = actionType;
    pendingRowIndex = rowIndex;
    document.getElementById("pinModalTitle").textContent = actionType === "edit" ? "Düzenleme Şifresi" : "Silme Şifresi";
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
      alert("Hatalı şifre!");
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

    document.getElementById("editRowIndex").value = rec.rowIndex;
    document.getElementById("tarih").value = toISODate(rec.tarih);
    document.getElementById("aracPlakasi").value = rec.aracPlakasi;
    document.getElementById("dolap").value = rec.dolap;
    document.getElementById("malzemeAdi").value = rec.malzemeAdi;
    document.getElementById("adet").value = rec.adet || 1;
    document.getElementById("durum").value = rec.durum;
    document.getElementById("ekleyenPersonel").value = rec.ekleyenPersonel;
    document.getElementById("degisimPlakasi").value = rec.degisimPlakasi;
    document.getElementById("degisimTarihi").value = toISODate(rec.degisimTarihi);
    document.getElementById("aciklama").value = rec.aciklama;
    document.getElementById("degisenPersonel").value = rec.degisenPersonel;

    document.getElementById("formTitle").textContent = `Kayıt Düzenleniyor (Satır #${rec.rowIndex})`;
    document.getElementById("btnAdd").style.display = "none";
    document.getElementById("btnUpdate").style.display = "inline-flex";
    document.getElementById("btnCancel").style.display = "inline-flex";
    window.scrollTo({ top: 0, behavior: "smooth" });
  }

  async function deleteRecord(rowIndex) {
    if (!confirm("Bu kaydı Google Sheet'ten kalıcı olarak silmek istediğinize emin misiniz?")) return;

    setStatus("Siliniyor...");
    try {
      const res = await fetch(SCRIPT_URL, {
        method: "POST",
        body: JSON.stringify({ action: "delete", data: { rowIndex: rowIndex } })
      });
      const json = await res.json();
      if (json.status === "success") {
        allRecords = json.records || [];
        renderTable();
        setStatus("Kayıt Silindi ✔");
      } else {
        alert("Silme hatası: " + json.message);
      }
    } catch (err) {
      alert("Bağlantı hatası.");
    }
  }

  function resetForm() {
    document.getElementById("editRowIndex").value = "";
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

    document.getElementById("formTitle").textContent = "Yeni Malzeme / Değişim Kaydı";
    document.getElementById("btnAdd").style.display = "inline-flex";
    document.getElementById("btnUpdate").style.display = "none";
    document.getElementById("btnCancel").style.display = "none";
  }

  function getBadgeClass(durum) {
    const d = (durum || "").toUpperCase();
    if (d === "VAR") return "badge-var";
    if (d === "YOK") return "badge-yok";
    if (d === "DEFORME") return "badge-deforme";
    if (d === "DEĞİŞİM") return "badge-degisim";
    return "badge-yeni";
  }

  function renderTable() {
    const q = document.getElementById("searchInput").value.toLowerCase();
    const fPlaka = document.getElementById("filterPlaka").value;
    const fDolap = document.getElementById("filterDolap").value;
    const fDurum = document.getElementById("filterDurum").value;
    const fPers = document.getElementById("filterPersonel").value;

    filteredRecords = allRecords.filter(r => {
      const matchSearch = !q ||
        (r.malzemeAdi || "").toLowerCase().includes(q) ||
        (r.aciklama || "").toLowerCase().includes(q) ||
        (r.dolap || "").toLowerCase().includes(q) ||
        (r.aracPlakasi || "").toLowerCase().includes(q);
      const matchPlaka = !fPlaka || r.aracPlakasi === fPlaka || r.degisimPlakasi === fPlaka;
      const matchDolap = !fDolap || r.dolap === fDolap;
      const matchDurum = !fDurum || r.durum === fDurum;
      const matchPers = !fPers || r.ekleyenPersonel === fPers || r.degisenPersonel === fPers;
      return matchSearch && matchPlaka && matchDolap && matchDurum && matchPers;
    });

    document.getElementById("recordCount").textContent = filteredRecords.length;
    const tbody = document.getElementById("tableBody");
    const mobileList = document.getElementById("mobileList");

    if (filteredRecords.length === 0) {
      tbody.innerHTML = `<tr><td colspan="12" style="text-align:center; padding:16px;">Kayıt bulunamadı.</td></tr>`;
      mobileList.innerHTML = `<div style="text-align:center; padding:16px; color:#64748b;">Kayıt bulunamadı.</div>`;
      return;
    }

    tbody.innerHTML = filteredRecords.map(r => `
      <tr>
        <td class="no-print">
          <div class="action-btns">
            <button class="btn-sm btn-edit" onclick="requestPin('edit', ${r.rowIndex})">Düzenle</button>
            <button class="btn-sm btn-del" onclick="requestPin('delete', ${r.rowIndex})">Sil</button>
          </div>
        </td>
        <td>${r.tarih}</td>
        <td><strong>${r.aracPlakasi}</strong></td>
        <td>${r.dolap}</td>
        <td>${r.malzemeAdi}</td>
        <td><strong>${r.adet}</strong></td>
        <td><span class="badge ${getBadgeClass(r.durum)}">${r.durum}</span></td>
        <td>${r.ekleyenPersonel}</td>
        <td>${r.degisimPlakasi}</td>
        <td>${r.degisimTarihi}</td>
        <td>${r.degisenPersonel}</td>
        <td>${r.aciklama}</td>
      </tr>
    `).join("");

    mobileList.innerHTML = filteredRecords.map(r => `
      <div class="m-card">
        <div class="m-card-top">
          <div>
            <div class="m-plate">${escapeHtml(r.aracPlakasi || "-")} · ${escapeHtml(r.dolap || "-")}</div>
            <div class="m-sub">${escapeHtml(r.tarih || "-")} · Adet: <b>${escapeHtml(r.adet || "1")}</b></div>
          </div>
          <span class="badge ${getBadgeClass(r.durum)}">${escapeHtml(r.durum || "-")}</span>
        </div>
        <div class="m-item">${escapeHtml(r.malzemeAdi || "-")}</div>
        <div class="m-meta">
          <span><b>Ekleyen:</b> ${escapeHtml(r.ekleyenPersonel || "-")}</span>
          <span><b>Değişen:</b> ${escapeHtml(r.degisenPersonel || "-")}</span>
          <span><b>Değ. Plaka:</b> ${escapeHtml(r.degisimPlakasi || "-")}</span>
          <span><b>Değ. Tarih:</b> ${escapeHtml(r.degisimTarihi || "-")}</span>
        </div>
        ${r.aciklama ? `<div class="m-note"><b>Açıklama:</b> ${escapeHtml(r.aciklama)}</div>` : ""}
        <div class="m-actions">
          <button class="btn-sm btn-edit" onclick="requestPin('edit', ${r.rowIndex})">Düzenle</button>
          <button class="btn-sm btn-del" onclick="requestPin('delete', ${r.rowIndex})">Sil</button>
        </div>
      </div>
    `).join("");
  }

  function printPDF() {
    window.print();
  }

  function exportExcel() {
    if (!filteredRecords || filteredRecords.length === 0) {
      alert("İndirilecek kayıt bulunamadı.");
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
        r.tarih, r.aracPlakasi, r.dolap, r.malzemeAdi, r.adet,
        r.durum, r.ekleyenPersonel, r.degisimPlakasi, r.degisimTarihi,
        r.degisenPersonel, r.aciklama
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
    link.download = `Itfaiye_Malzeme_Takip_${getTodayISO()}.xls`;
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
