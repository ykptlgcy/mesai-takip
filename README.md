<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Mesai Takip</title>
  <meta name="theme-color" content="#1E2A4A" />
  <meta name="mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-title" content="Mesai Takip" />
  <link rel="manifest" href="data:application/manifest+json;charset=utf-8,%7B%22name%22%3A%22Mesai%20Takip%22%2C%22short_name%22%3A%22Mesai%20Takip%22%2C%22start_url%22%3A%22.%2F%22%2C%22display%22%3A%22standalone%22%2C%22orientation%22%3A%22portrait%22%2C%22background_color%22%3A%22%23EEF2F7%22%2C%22theme_color%22%3A%22%231E2A4A%22%2C%22icons%22%3A%5B%7B%22src%22%3A%22data%3Aimage%2Fsvg%2Bxml%2C%253Csvg%20xmlns%3D%27http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%27%20viewBox%3D%270%200%20192%20192%27%3E%253Crect%20width%3D%27192%27%20height%3D%27192%27%20rx%3D%2740%27%20fill%3D%27%231E2A4A%27%2F%3E%253Crect%20x%3D%2736%27%20y%3D%2736%27%20width%3D%27120%27%20height%3D%27120%27%20rx%3D%2726%27%20fill%3D%27%23E8EEF7%27%2F%3E%253Ctext%20x%3D%2796%27%20y%3D%27124%27%20font-family%3D%27Arial%2Csans-serif%27%20font-size%3D%2784%27%20font-weight%3D%27bold%27%20text-anchor%3D%27middle%27%20fill%3D%27%231E2A4A%27%3EM%3C%2Ftext%3E%253C%2Fsvg%2E%22%2C%22sizes%22%3A%22192x192%22%2C%22type%3D%22image%2Fsvg%2Bxml%22%2C%22purpose%3D%22any%20maskable%22%7D%5D%7D" />
  <style>
    :root {
      --navy: #1E2A4A;
      --bg: #EEF2F7;
      --card: #FFFFFF;
      --text: #1A2233;
      --muted: #64748B;
      --border: #E2E8F0;
      --blue-bg: #EBF3FE;
      --blue-txt: #1D4ED8;
      --green-bg: #E7F7EF;
      --green-txt: #0F766E;
      --green-solid: #15803D;
      --purple-bg: #F3EFFE;
      --purple-txt: #6D28D9;
      --orange-bg: #FFF4E5;
      --orange-txt: #C2410C;
      --red-bg: #FEF2F2;
      --red-txt: #B91C1C;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body { background: var(--bg); color: var(--text); padding-bottom: 78px; -webkit-tap-highlight-color: transparent; }

    .topbar {
      background: var(--navy); color: #fff; padding: 14px 16px;
      display: flex; align-items: center; gap: 12px; position: sticky; top: 0; z-index: 20;
      box-shadow: 0 2px 8px rgba(0,0,0,0.12);
    }
    .logo {
      width: 36px; height: 36px; border-radius: 10px; background: #E8EEF7; color: var(--navy);
      display: flex; align-items: center; justify-content: center; font-weight: 800; font-size: 18px;
    }
    .topbar h1 { font-size: 17px; font-weight: 700; line-height: 1.2; }
    .topbar p { font-size: 11px; color: #CBD5E1; }

    .container { max-width: 540px; margin: 0 auto; padding: 14px; }
    .tab-page { display: none; }
    .tab-page.active { display: block; }

    .eyebrow { font-size: 11px; font-weight: 700; color: var(--muted); letter-spacing: 0.6px; margin-bottom: 2px; }
    .page-title { font-size: 22px; font-weight: 800; margin-bottom: 12px; }

    .card {
      background: var(--card); border-radius: 16px; padding: 14px; margin-bottom: 12px;
      border: 1px solid var(--border); box-shadow: 0 2px 6px rgba(15,23,42,0.03);
    }
    .card-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 10px; }
    .card-title { font-size: 15px; font-weight: 700; }

    .sync-bar {
      background: var(--green-bg); color: var(--green-solid); border: 1px solid #BBF7D0;
      border-radius: 12px; padding: 10px 12px; display: flex; align-items: center;
      justify-content: space-between; margin-bottom: 12px; font-size: 12px; font-weight: 700; gap: 8px;
    }
    .btn {
      border: none; border-radius: 10px; padding: 8px 12px; font-size: 12px; font-weight: 700;
      cursor: pointer; background: var(--navy); color: #fff;
    }
    .btn:disabled { opacity: 0.5; cursor: not-allowed; }
    .btn-sm { padding: 6px 10px; font-size: 11px; }
    .btn-outline { background: #fff; color: var(--navy); border: 1px solid var(--border); }
    .btn-green { background: var(--green-solid); color: #fff; }
    .btn-red { background: var(--red-txt); color: #fff; }

    .today-row { display: flex; align-items: center; justify-content: space-between; gap: 10px; }
    .today-date { font-size: 12px; color: var(--muted); font-weight: 600; }
    .today-time { font-size: 16px; font-weight: 800; margin-top: 2px; }

    .kpi-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 12px; }
    .kpi { border-radius: 14px; padding: 12px; border: 1px solid transparent; }
    .kpi-label { font-size: 11px; font-weight: 700; margin-bottom: 6px; }
    .kpi-val { font-size: 20px; font-weight: 800; }
    .kpi-sub { font-size: 10px; margin-top: 2px; opacity: 0.85; font-weight: 600; }
    .kpi.blue { background: var(--blue-bg); color: var(--blue-txt); border-color: #DBEAFE; }
    .kpi.green { background: var(--green-bg); color: var(--green-txt); border-color: #CCFBF1; }
    .kpi.purple { background: var(--purple-bg); color: var(--purple-txt); border-color: #E9D5FF; }
    .kpi.orange { background: var(--orange-bg); color: var(--orange-txt); border-color: #FFEDD5; }

    table { width: 100%; border-collapse: collapse; font-size: 12px; }
    th { text-align: left; color: var(--muted); font-weight: 700; padding: 8px 4px; border-bottom: 1px solid var(--border); font-size: 11px; }
    td { padding: 9px 4px; border-bottom: 1px solid #F1F5F9; vertical-align: middle; }
    tr:last-child td { border-bottom: none; }
    .badge { display: inline-block; padding: 3px 7px; border-radius: 999px; font-size: 10px; font-weight: 700; white-space: nowrap; }
    .badge-ok { background: var(--green-bg); color: var(--green-solid); }
    .badge-warn { background: var(--orange-bg); color: var(--orange-txt); }
    .badge-gray { background: #F1F5F9; color: var(--muted); }

    .sum-row { display: flex; justify-content: space-between; padding: 7px 0; font-size: 13px; border-bottom: 1px solid #F1F5F9; }
    .sum-row:last-child { border-bottom: none; }
    .sum-highlight {
      background: var(--purple-bg); color: var(--purple-txt); border-radius: 10px;
      padding: 10px 12px; display: flex; justify-content: space-between; font-weight: 800; font-size: 14px; margin-top: 8px;
    }
    .mint-box {
      background: var(--green-bg); border: 1px solid #A7F3D0; border-radius: 12px;
      padding: 12px; margin-bottom: 12px;
    }
    .mint-title { font-size: 11px; font-weight: 700; color: var(--green-txt); }
    .mint-val { font-size: 22px; font-weight: 800; color: #064E3B; margin: 2px 0; }
    .mint-sub { font-size: 11px; color: #047857; }

    .month-block { border: 1px solid var(--border); border-radius: 12px; margin-bottom: 8px; overflow: hidden; }
    .month-head {
      padding: 10px 12px; background: #F8FAFC; display: flex; justify-content: space-between;
      align-items: center; cursor: pointer; font-weight: 700; font-size: 13px;
    }
    .month-body { padding: 10px 12px; background: #fff; font-size: 12px; display: none; border-top: 1px solid var(--border); }
    .month-block.open .month-body { display: block; }
    .net-bar {
      padding: 7px 10px; border-radius: 8px; display: flex; justify-content: space-between;
      font-weight: 800; margin-top: 6px; font-size: 13px;
    }
    .net-pos { background: var(--green-bg); color: var(--green-solid); }
    .net-neg { background: var(--red-bg); color: var(--red-txt); }

    .form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 10px; }
    label { display: block; font-size: 11px; font-weight: 700; color: var(--muted); margin-bottom: 4px; }
    input, select {
      width: 100%; padding: 11px; border: 1px solid var(--border); border-radius: 10px;
      font-size: 15px; font-weight: 700; background: #fff; color: var(--text);
    }
    .lock-banner {
      display: none; margin-bottom: 10px; padding: 10px 12px; border-radius: 10px;
      background: var(--red-bg); color: var(--red-txt); font-size: 12px; font-weight: 700;
    }
    .status-note { font-size: 12px; color: var(--green-solid); font-weight: 700; margin-top: 8px; min-height: 16px; }

    .bottom-nav {
      position: fixed; bottom: 0; left: 0; right: 0; background: #fff; border-top: 1px solid var(--border);
      display: grid; grid-template-columns: repeat(4, 1fr); z-index: 30; padding: 6px 0 8px;
    }
    .nav-btn {
      background: none; border: none; color: var(--muted); font-size: 11px; font-weight: 700;
      display: flex; flex-direction: column; align-items: center; gap: 3px; cursor: pointer; padding: 4px 0;
    }
    .nav-btn.active { color: var(--navy); }
    .nav-ico { font-size: 18px; }
    .muted { color: var(--muted); font-size: 11px; }
    details summary { cursor: pointer; font-weight: 700; font-size: 13px; padding: 8px 0; color: var(--navy); }
  </style>
</head>
<body>
  <header class="topbar">
    <div class="logo">M</div>
    <div>
      <h1>Mesai Takip</h1>
      <p>Çalışma ve ücret paneli</p>
    </div>
  </header>

  <main class="container">
    <section id="tab-genel" class="tab-page active">
      <div class="eyebrow">CUMA · MESAİ TAKİBİ</div>
      <h2 class="page-title">Genel Bakış</h2>

      <div class="sync-bar">
        <span id="syncText">Excel ile eşitlendi · Aktif</span>
        <button type="button" class="btn btn-sm btn-green" onclick="syncToExcel()">Excel'e Eşitle</button>
      </div>

      <div class="card">
        <div class="today-row">
          <div>
            <div class="eyebrow" style="color:var(--navy)">Bugün · 25 Aralık</div>
            <div class="today-date">25.12.2026</div>
            <div class="today-time" id="todaySummary">07.15 – 16.17 · Kilitli</div>
          </div>
          <button type="button" class="btn btn-sm" onclick="switchTab('kayitlar')">Görüntüle</button>
        </div>
      </div>

      <div class="kpi-grid">
        <div class="kpi blue">
          <div class="kpi-label">Net çalışma</div>
          <div class="kpi-val" id="kpiNetWork">183.45</div>
          <div class="kpi-sub">Aralık 2026 toplamı</div>
        </div>
        <div class="kpi green">
          <div class="kpi-label">Mahsup sonrası FM</div>
          <div class="kpi-val" id="kpiOt">02:43</div>
          <div class="kpi-sub">6 mahsup günü (45:00)</div>
        </div>
        <div class="kpi purple">
          <div class="kpi-label">Avans hariç tahmini</div>
          <div class="kpi-val">₺46.887,74</div>
          <div class="kpi-sub">Aralık tahmini net</div>
        </div>
        <div class="kpi orange">
          <div class="kpi-label">Yol yardımı</div>
          <div class="kpi-val">₺14.096,70</div>
          <div class="kpi-sub">Aralık 2026</div>
        </div>
      </div>

      <div class="card">
        <div class="card-header">
          <div class="card-title">Bu ayın kayıtları</div>
          <button type="button" class="btn btn-sm btn-outline" onclick="switchTab('kayitlar')">Tüm kayıtlar</button>
        </div>
        <div style="overflow-x:auto">
          <table>
            <thead><tr><th>Tarih</th><th>Tür</th><th>Gerçek saat</th><th>Net</th></tr></thead>
            <tbody id="overviewRecordsBody"></tbody>
          </table>
        </div>
      </div>

      <div class="card">
        <div class="card-header">
          <div class="card-title">Aylık özet</div>
          <span class="muted">Aralık 2026</span>
        </div>
        <div class="sum-row"><span>Çalışılan gün</span><b id="sumWorkDays">19 gün</b></div>
        <div class="sum-row"><span>İşe gidilmeyen gün</span><b id="sumOffDays">6 gün</b></div>
        <div class="sum-row"><span>Günlük standart vardiya</span><b>07:30 (+30 dk mola)</b></div>
        <details style="margin:4px 0">
          <summary>Mahsup günleri (6)</summary>
          <div class="muted" style="padding:4px 0 6px;line-height:1.5">
            02.12.2026 · 11.12.2026 · 12.12.2026 · 13.12.2026 · 15.12.2026 · 19.12.2026
          </div>
        </details>
        <div class="sum-highlight">
          <span>Avans hariç tahmini net</span>
          <span>₺46.887,74</span>
        </div>
      </div>

      <div class="card">
        <div class="card-header">
          <div class="card-title">Ödenen maaşlar</div>
          <span class="muted">2026 · Otomotiv hariç</span>
        </div>
        <div class="mint-box">
          <div class="mint-title">TOPLAM KAYITLI GELİR (7 BORDRO + KİRA)</div>
          <div class="mint-val">₺705.860,10</div>
          <div class="mint-sub">
            Gider (Eminevim + Kart, otomotiv hariç): <b>₺1.091.217,67</b><br/>
            Yıllık Net Kalan: <b style="color:#B91C1C">-₺385.357,57</b>
          </div>
        </div>
        <div id="allMonthsList"></div>
      </div>
    </section>

    <section id="tab-kayitlar" class="tab-page">
      <div class="eyebrow">ARALIK 2026</div>
      <h2 class="page-title">Kayıtlar</h2>

      <div class="card">
        <div class="card-title" style="margin-bottom:10px">Saat Girişi (İlk Saat Giriş · İkinci Saat Çıkış)</div>
        <div id="lockBanner" class="lock-banner">🔒 Bu günün kaydı kilitli (kilit açma kapalı)</div>

        <div style="margin-bottom:10px">
          <label>Tarih</label>
          <input type="date" id="inDate" value="2026-12-25" />
        </div>
        <div style="margin-bottom:10px">
          <label>Gün Türü</label>
          <select id="inType">
            <option value="normal">Normal gün</option>
            <option value="off">İşe gidilmedi (Mahsup 07:30)</option>
          </select>
        </div>
        <div style="margin-bottom:10px">
          <label>Hızlı Çift Saat (ör: 07.15 16.30)</label>
          <input type="text" id="inPair" placeholder="07.15 16.30" inputmode="decimal" />
        </div>
        <div class="form-grid" id="timeInputs">
          <div>
            <label>1. Saat · Giriş</label>
            <input type="text" id="inStart" placeholder="07.15" value="07.15" inputmode="decimal" />
          </div>
          <div>
            <label>2. Saat · Çıkış (Kilitleme)</label>
            <input type="text" id="inEnd" placeholder="16.17" value="16.17" inputmode="decimal" />
          </div>
        </div>
        <button type="button" id="saveBtn" class="btn" style="width:100%;padding:12px" onclick="saveAndLockEntry()">Kaydet ve Kilitle</button>
        <div id="formStatus" class="status-note"></div>
      </div>

      <div class="card">
        <div class="card-title" style="margin-bottom:8px">Tüm Kayıtlar</div>
        <table>
          <thead><tr><th>Tarih</th><th>Tür</th><th>Saat</th><th>Net</th></tr></thead>
          <tbody id="allRecordsBody"></tbody>
        </table>
      </div>
    </section>

    <section id="tab-raporlar" class="tab-page">
      <div class="eyebrow">2026 ARŞİVİ</div>
      <h2 class="page-title">Raporlar & Bordrolar</h2>
      <div class="card">
        <div class="card-title" style="margin-bottom:8px">7 Gerçek Bordro (Mart – Kasım 2026)</div>
        <div id="payrollArchive"></div>
      </div>
    </section>

    <section id="tab-ayarlar" class="tab-page">
      <div class="eyebrow">UYGULAMA</div>
      <h2 class="page-title">Ayarlar</h2>

      <div class="card">
        <div class="card-title" style="margin-bottom:6px">Çalışma Kuralları</div>
        <div class="sum-row"><span>Saat kuralı</span><b>1. Giriş · 2. Çıkış</b></div>
        <div class="sum-row"><span>Kilit açma</span><b>Kapalı</b></div>
        <div class="sum-row"><span>Yemek molası</span><b>30 dakika</b></div>
        <div class="sum-row"><span>Ağustos otomotiv (876.740,59 ₺)</span><b>Hariç</b></div>
      </div>

      <div class="card">
        <div class="card-title" style="margin-bottom:8px">Excel ve Yedekleme</div>
        <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-bottom:8px">
          <button type="button" class="btn btn-green" onclick="syncToExcel()">Excel'e Eşitle (.xls)</button>
          <button type="button" class="btn btn-outline" onclick="exportBackup()">JSON Yedek</button>
        </div>
        <label class="btn btn-outline" style="display:block;text-align:center;cursor:pointer">
          JSON Yedek Yükle
          <input type="file" accept=".json" style="display:none" onchange="importBackup(event)" />
        </label>
      </div>
    </section>
  </main>

  <nav class="bottom-nav">
    <button type="button" class="nav-btn active" data-tab="genel" onclick="switchTab('genel')"><span class="nav-ico">🏠</span>Genel Bakış</button>
    <button type="button" class="nav-btn" data-tab="kayitlar" onclick="switchTab('kayitlar')"><span class="nav-ico">🕒</span>Kayıtlar</button>
    <button type="button" class="nav-btn" data-tab="raporlar" onclick="switchTab('raporlar')"><span class="nav-ico">📄</span>Raporlar</button>
    <button type="button" class="nav-btn" data-tab="ayarlar" onclick="switchTab('ayarlar')"><span class="nav-ico">⚙️</span>Ayarlar</button>
  </nav>

  <script>
    const STORAGE_KEY = 'mesai_takip_2026_active_v1';
    const LOCK_KEY = 'mesai_takip_locked_dates_active_v1';
    const EXCEL_SYNC_KEY = 'mesai_takip_excel_sync_v1';

    const DEFAULT_ENTRIES = [
      { date: '2026-12-01', type: 'normal', start: '08.05', end: '16.30', net: '07:55' },
      { date: '2026-12-02', type: 'off', start: '-', end: '-', net: '-07:30' },
      { date: '2026-12-03', type: 'normal', start: '08.00', end: '17.00', net: '08:30' },
      { date: '2026-12-04', type: 'normal', start: '08.00', end: '17.30', net: '09:00' },
      { date: '2026-12-05', type: 'normal', start: '08.00', end: '16.00', net: '07:30' },
      { date: '2026-12-06', type: 'normal', start: '08.00', end: '16.00', net: '07:30' },
      { date: '2026-12-07', type: 'normal', start: '07.30', end: '18.00', net: '10:00' },
      { date: '2026-12-08', type: 'normal', start: '07.30', end: '17.30', net: '09:30' },
      { date: '2026-12-09', type: 'normal', start: '07.30', end: '18.00', net: '10:00' },
      { date: '2026-12-10', type: 'normal', start: '07.30', end: '17.30', net: '09:30' },
      { date: '2026-12-11', type: 'off', start: '-', end: '-', net: '-07:30' },
      { date: '2026-12-12', type: 'off', start: '-', end: '-', net: '-07:30' },
      { date: '2026-12-13', type: 'off', start: '-', end: '-', net: '-07:30' },
      { date: '2026-12-14', type: 'normal', start: '07.15', end: '18.15', net: '10:30' },
      { date: '2026-12-15', type: 'off', start: '-', end: '-', net: '-07:30' },
      { date: '2026-12-16', type: 'normal', start: '07.15', end: '18.30', net: '10:45' },
      { date: '2026-12-17', type: 'normal', start: '07.15', end: '18.45', net: '11:00' },
      { date: '2026-12-18', type: 'normal', start: '07.15', end: '18.30', net: '10:45' },
      { date: '2026-12-19', type: 'off', start: '-', end: '-', net: '-07:30' },
      { date: '2026-12-20', type: 'normal', start: '07.15', end: '18.00', net: '10:15' },
      { date: '2026-12-21', type: 'normal', start: '07.15', end: '17.45', net: '10:00' },
      { date: '2026-12-22', type: 'normal', start: '07.15', end: '18.00', net: '10:15' },
      { date: '2026-12-23', type: 'normal', start: '07.15', end: '18.15', net: '10:30' },
      { date: '2026-12-24', type: 'normal', start: '07.15', end: '16.17', net: '08:32' },
      { date: '2026-12-25', type: 'normal', start: '07.15', end: '16.17', net: '08:32' }
    ];

    const MONTHS_12 = [
      { m:'Aralık 2026', badge:'Bordro yok', maas:0, avans:0, yol:0, kira:26000, emi:71874.70, kart:0, note:'Kart ekstresi yok' },
      { m:'Kasım 2026', badge:'Gerçek Bordro', maas:54156.97, avans:14036, yol:13920, kira:26000, emi:71874.70, kart:65430.86 },
      { m:'Ekim 2026', badge:'Gerçek Bordro', maas:62238.31, avans:14036, yol:14400, kira:26000, emi:71874.70, kart:0, note:'Kart ekstresi yok' },
      { m:'Eylül 2026', badge:'Gerçek Bordro', maas:47430.40, avans:14036, yol:18540, kira:26000, emi:71874.70, kart:0, note:'Kart ekstresi yok' },
      { m:'Ağustos 2026', badge:'Gerçek Bordro', maas:48607.69, avans:14036, yol:0, kira:26000, emi:71874.70, kart:36740.05, note:'876.740,59 ₺ otomotiv hariç' },
      { m:'Temmuz 2026', badge:'Gerçek Bordro', maas:51751.08, avans:14036, yol:4500, kira:26000, emi:57499.80, kart:36266.73 },
      { m:'Haziran 2026', badge:'Bordro yok', maas:0, avans:0, yol:0, kira:26000, emi:57499.80, kart:23704.61 },
      { m:'Mayıs 2026', badge:'Bordro yok', maas:0, avans:0, yol:0, kira:0, emi:57499.80, kart:61272.54 },
      { m:'Nisan 2026', badge:'Gerçek Bordro', maas:53100.14, avans:14036, yol:2900, kira:0, emi:57496.20, kart:117444.38 },
      { m:'Mart 2026', badge:'Gerçek Bordro', maas:51463.51, avans:14036, yol:2600, kira:0, emi:57496.20, kart:0, note:'Kart ekstresi yok' },
      { m:'Şubat 2026', badge:'Bordro yok', maas:0, avans:0, yol:0, kira:0, emi:57496.20, kart:0, note:'Kart ekstresi yok' },
      { m:'Ocak 2026', badge:'Bordro yok', maas:0, avans:0, yol:0, kira:0, emi:45997.00, kart:0, note:'Kart ekstresi yok' }
    ];

    const PAYROLLS = [
      { m:'Kasım 2026', net:68076.97, avans:14036, toplam:82112.97, yol:13920, kum:'1.008.012,88 ₺', src:'yakup.pdf (11/2026)' },
      { m:'Ekim 2026', brut:'139.187,91 ₺', yasal:'47.647,21 ₺', net:76638.31, avans:14036, toplam:90674.31, yol:14400, kum:'902.263,03 ₺', src:'Vergi ve Bordro (Ekim)' },
      { m:'Eylül 2026', brut:'121.756,18 ₺', yasal:'40.911,34 ₺', net:65970.40, avans:14036, toplam:80006.40, yol:18540, kum:'784.639,81 ₺', src:'Eylül 2026 Bordro (PDF)' },
      { m:'Ağustos 2026', brut:'93.454,23 ₺', yasal:'29.944,15 ₺', net:48607.69, avans:14036, toplam:62643.69, yol:0, kum:'681.811,41 ₺', src:'yakup-1.pdf (08/2026)' },
      { m:'Temmuz 2026', brut:'107.682,64 ₺', yasal:'36.529,17 ₺', net:56251.08, avans:14036, toplam:70287.08, yol:4500, kum:'603.061,81 ₺', src:'Temmuz 2026 Bordro (PDF)' },
      { m:'Nisan 2026', net:56000.14, avans:14036, toplam:70036.14, yol:2900, src:'Sof Agrega - Bordro-1.pdf' },
      { m:'Mart 2026', brut:'95.060,70 ₺', yasal:'26.094,80 ₺', net:54063.51, avans:14036, toplam:68099.51, yol:2600, kum:'264.506,86 ₺', src:'Mart 2026 Bordro (PDF)' }
    ];

    const fmt = (n) => '₺' + Number(n).toLocaleString('tr-TR', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
    const fmtDate = (iso) => {
      const [y, m, d] = iso.split('-');
      return `${d}.${m}.${y}`;
    };

    function loadEntries() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (Array.isArray(parsed) && parsed.length) return parsed;
        }
      } catch (e) {}
      localStorage.setItem(STORAGE_KEY, JSON.stringify(DEFAULT_ENTRIES));
      return [...DEFAULT_ENTRIES];
    }

    function loadLocked() {
      try {
        const raw = JSON.parse(localStorage.getItem(LOCK_KEY) || '[]');
        const set = new Set(Array.isArray(raw) ? raw : []);
        set.add('2026-12-25');
        localStorage.setItem(LOCK_KEY, JSON.stringify([...set]));
        return [...set];
      } catch (e) {
        return ['2026-12-25'];
      }
    }

    let entries = loadEntries();
    let lockedDates = loadLocked();

    function saveAll() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(entries));
      localStorage.setItem(LOCK_KEY, JSON.stringify(lockedDates));
    }

    function normTime(s) {
      const m = String(s || '').trim().match(/^(\d{1,2})[.:](\d{2})$/);
      if (!m) return null;
      const h = Number(m[1]), min = Number(m[2]);
      if (h > 23 || min > 59) return null;
      return `${String(h).padStart(2, '0')}.${String(min).padStart(2, '0')}`;
    }

    function calcNet(start, end) {
      const toMin = (t) => {
        const [h, m] = t.split('.').map(Number);
        return h * 60 + m;
      };
      const s = toMin(start), e = toMin(end);
      if (e <= s) return '00:00';
      const diff = e - s - 30;
      if (diff <= 0) return '00:00';
      return `${String(Math.floor(diff / 60)).padStart(2, '0')}:${String(diff % 60).padStart(2, '0')}`;
    }

    function applyLockUI(date) {
      const locked = lockedDates.includes(date);
      ['inType', 'inPair', 'inStart', 'inEnd'].forEach(id => {
        const el = document.getElementById(id);
        if (el) el.disabled = locked;
      });
      document.getElementById('saveBtn').disabled = locked;
      document.getElementById('lockBanner').style.display = locked ? 'block' : 'none';
    }

    function saveAndLockEntry(silent = false) {
      const date = document.getElementById('inDate').value;
      const type = document.getElementById('inType').value;
      if (!date) return;

      let rec;
      if (type === 'off') {
        rec = { date, type: 'off', start: '-', end: '-', net: '-07:30' };
      } else {
        const start = normTime(document.getElementById('inStart').value);
        const end = normTime(document.getElementById('inEnd').value);
        if (!start || !end) return;
        document.getElementById('inStart').value = start;
        document.getElementById('inEnd').value = end;
        rec = { date, type: 'normal', start, end, net: calcNet(start, end) };
      }

      const idx = entries.findIndex(x => x.date === date);
      if (idx >= 0) entries[idx] = rec; else entries.push(rec);
      entries.sort((a, b) => a.date.localeCompare(b.date));

      if (!lockedDates.includes(date)) lockedDates.push(date);
      saveAll();
      renderAll();
      applyLockUI(date);

      if (!silent) {
        document.getElementById('formStatus').textContent = `${fmtDate(date)} kaydedildi ve kilitlendi.`;
      }
    }

    function syncToExcel() {
      const rows = [...entries]
        .sort((a, b) => a.date.localeCompare(b.date))
        .map(r => `<tr><td>${fmtDate(r.date)}</td><td>${r.type === 'off' ? 'Mahsup' : 'Normal'}</td><td>${r.start}</td><td>${r.end}</td><td>${r.net}</td></tr>`)
        .join('');
      const htmlTable = `\uFEFF<table border="1"><thead><tr><th>Tarih</th><th>Tur</th><th>Giris</th><th>Cikis</th><th>Net</th></tr></thead><tbody>${rows}</tbody></table>`;
      const blob = new Blob([htmlTable], { type: 'application/vnd.ms-excel;charset=utf-8;' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = 'mesai_takip_2026.xls';
      a.click();

      const stamp = new Date().toLocaleTimeString('tr-TR', { hour: '2-digit', minute: '2-digit' });
      localStorage.setItem(EXCEL_SYNC_KEY, stamp);
      document.getElementById('syncText').textContent = `Excel ile eşitlendi · ${stamp}`;
    }

    function exportBackup() {
      const blob = new Blob([JSON.stringify({ entries, lockedDates, exportedAt: new Date().toISOString() }, null, 2)], { type: 'application/json' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = 'mesai_takip_yedek_2026.json';
      a.click();
    }

    function importBackup(ev) {
      const file = ev.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        try {
          const data = JSON.parse(reader.result);
          if (Array.isArray(data.entries)) {
            entries = data.entries;
            if (Array.isArray(data.lockedDates)) lockedDates = data.lockedDates;
            saveAll();
            renderAll();
            syncFormWithDate(document.getElementById('inDate').value);
            alert('Yedek yüklendi.');
          }
        } catch (e) {
          alert('Geçersiz JSON dosyası.');
        }
      };
      reader.readAsText(file);
    }

    function syncFormWithDate(date) {
      const rec = entries.find(x => x.date === date);
      if (rec) {
        document.getElementById('inType').value = rec.type;
        document.getElementById('inStart').value = rec.start === '-' ? '' : rec.start;
        document.getElementById('inEnd').value = rec.end === '-' ? '' : rec.end;
      } else {
        document.getElementById('inType').value = 'normal';
        document.getElementById('inStart').value = '';
        document.getElementById('inEnd').value = '';
      }
      document.getElementById('timeInputs').style.display = document.getElementById('inType').value === 'off' ? 'none' : 'grid';
      applyLockUI(date);
    }

    function renderAll() {
      const rev = [...entries].sort((a, b) => b.date.localeCompare(a.date));
      const today = entries.find(x => x.date === '2026-12-25') || rev[0];
      if (today) {
        document.getElementById('todaySummary').textContent =
          today.type === 'off' ? 'İşe gidilmedi · Kilitli' : `${today.start} – ${today.end} · Kilitli`;
      }

      document.getElementById('sumWorkDays').textContent = `${entries.filter(x => x.type === 'normal').length} gün`;
      document.getElementById('sumOffDays').textContent = `${entries.filter(x => x.type === 'off').length} gün`;

      const lastStamp = localStorage.getItem(EXCEL_SYNC_KEY);
      if (lastStamp) document.getElementById('syncText').textContent = `Excel ile eşitlendi · ${lastStamp}`;

      const rowHtml = (r) => `
        <tr>
          <td><b>${fmtDate(r.date).slice(0,5)}</b></td>
          <td>${r.type === 'normal' ? '<span class="badge badge-ok">Normal gün</span>' : '<span class="badge badge-warn">Mahsup: 07:30</span>'}</td>
          <td>${r.type === 'normal' ? `${r.start}–${r.end}` : '—'}</td>
          <td><b>${r.net}</b></td>
        </tr>`;

      document.getElementById('overviewRecordsBody').innerHTML = rev.slice(0, 10).map(rowHtml).join('');
      document.getElementById('allRecordsBody').innerHTML = rev.map(rowHtml).join('');

      document.getElementById('allMonthsList').innerHTML = MONTHS_12.map((x, i) => {
        const gelir = x.maas + x.avans + x.yol + x.kira;
        const gider = x.emi + x.kart;
        const net = gelir - gider;
        const cls = net >= 0 ? 'net-pos' : 'net-neg';
        const sign = net > 0 ? '+' : '';
        return `
          <div class="month-block ${i === 0 || x.m === 'Ağustos 2026' ? 'open' : ''}">
            <div class="month-head" onclick="this.parentElement.classList.toggle('open')">
              <span>${x.m}</span>
              <span class="badge ${x.badge === 'Gerçek Bordro' ? 'badge-ok' : 'badge-gray'}">${x.badge}</span>
            </div>
            <div class="month-body">
              <div class="sum-row"><span>Net maaş (yol hariç)</span><b>${fmt(x.maas)}</b></div>
              <div class="sum-row"><span>Avans</span><b>${fmt(x.avans)}</b></div>
              <div class="sum-row"><span>Net yol parası</span><b>${fmt(x.yol)}</b></div>
              <div class="sum-row"><span>Kira geliri</span><b>${fmt(x.kira)}</b></div>
              <div class="sum-row"><span>Toplam gelir</span><b>${fmt(gelir)}</b></div>
              <div class="sum-row"><span>Eminevim ödenen</span><b>${fmt(x.emi)}</b></div>
              <div class="sum-row"><span>Kart harcaması</span><b>${fmt(x.kart)}</b></div>
              <div class="sum-row"><span>Toplam gider</span><b>${fmt(gider)}</b></div>
              ${x.note ? `<div class="muted" style="margin-top:4px">* ${x.note}</div>` : ''}
              <div class="net-bar ${cls}"><span>Aylık net kalan</span><span>${sign}${fmt(net)}</span></div>
            </div>
          </div>`;
      }).join('');

      document.getElementById('payrollArchive').innerHTML = PAYROLLS.map((p, i) => `
        <div class="month-block ${i === 0 ? 'open' : ''}">
          <div class="month-head" onclick="this.parentElement.classList.toggle('open')">
            <span>${p.m}</span><span>${fmt(p.net)}</span>
          </div>
          <div class="month-body">
            ${p.brut ? `<div class="sum-row"><span>Toplam brüt</span><b>${p.brut}</b></div>` : ''}
            ${p.yasal ? `<div class="sum-row"><span>Yasal kesintiler</span><b>${p.yasal}</b></div>` : ''}
            <div class="sum-row"><span>Avans hariç net</span><b>${fmt(p.net)}</b></div>
            <div class="sum-row"><span>Avans</span><b>${fmt(p.avans)}</b></div>
            <div class="sum-row"><span>Avans dahil net</span><b>${fmt(p.toplam)}</b></div>
            <div class="sum-row"><span>Net yol parası</span><b>${p.yol ? fmt(p.yol) : 'Bordroda yok'}</b></div>
            ${p.kum ? `<div class="sum-row"><span>Kümülatif GV matrahı</span><b>${p.kum}</b></div>` : ''}
            <div class="muted" style="margin-top:6px">Kaynak: ${p.src}</div>
          </div>
        </div>`).join('');
    }

    function switchTab(id) {
      document.querySelectorAll('.tab-page').forEach(el => el.classList.remove('active'));
      document.querySelectorAll('.nav-btn').forEach(el => el.classList.remove('active'));
      document.getElementById('tab-' + id).classList.add('active');
      document.querySelector(`.nav-btn[data-tab="${id}"]`).classList.add('active');
      window.scrollTo(0, 0);
    }

    document.getElementById('inPair').addEventListener('change', (e) => {
      const parts = e.target.value.trim().split(/[\s\-–]+/).filter(Boolean);
      if (parts.length >= 2) {
        const s = normTime(parts[0]), end = normTime(parts[1]);
        if (s && end) {
          document.getElementById('inStart').value = s;
          document.getElementById('inEnd').value = end;
          saveAndLockEntry(false);
        }
      }
    });

    const onSecondTime = () => {
      const s = normTime(document.getElementById('inStart').value);
      const end = normTime(document.getElementById('inEnd').value);
      if (s && end) saveAndLockEntry(false);
    };
    document.getElementById('inEnd').addEventListener('change', onSecondTime);
    document.getElementById('inEnd').addEventListener('blur', onSecondTime);

    document.getElementById('inType').addEventListener('change', (e) => {
      document.getElementById('timeInputs').style.display = e.target.value === 'off' ? 'none' : 'grid';
    });
    document.getElementById('inDate').addEventListener('change', (e) => syncFormWithDate(e.target.value));

    renderAll();
    syncFormWithDate('2026-12-25');
  </script>
</body>
</html>
