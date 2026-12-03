<!DOCTYPE html>
<html lang="kk">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Alash Logistics — Халықаралық жүк тасымалы</title>
  <style>
    :root {
      --primary: #1b4332;
      --primary-light: #2d6a4f;
      --accent: #d97706;
      --bg: #f4f6f3;
      --surface: #ffffff;
      --text: #1f2937;
      --muted: #6b7280;
      --border: #e5e7eb;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    body {
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }

    /* Header & Navigation */
    header {
      background: var(--primary);
      color: #fff;
      padding: 1rem 5%;
      position: sticky;
      top: 0;
      z-index: 1000;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 1rem;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    }

    .logo {
      font-size: 1.4rem;
      font-weight: 800;
      letter-spacing: 0.5px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .logo span {
      color: #fbbf24;
    }

    .lang-switcher {
      display: flex;
      gap: 6px;
      background: rgba(255,255,255,0.12);
      padding: 4px;
      border-radius: 8px;
    }

    .lang-btn {
      background: transparent;
      border: none;
      color: #fff;
      padding: 6px 12px;
      border-radius: 6px;
      cursor: pointer;
      font-weight: 600;
      font-size: 0.85rem;
      transition: 0.2s;
    }

    .lang-btn.active {
      background: #fff;
      color: var(--primary);
    }

    /* Hero Section */
    .hero {
      background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
      color: #fff;
      padding: 3.5rem 5%;
      text-align: center;
    }

    .hero h1 {
      font-size: clamp(1.8rem, 4vw, 2.8rem);
      margin-bottom: 1rem;
      max-width: 800px;
      margin-inline: auto;
    }

    .hero p {
      font-size: 1.05rem;
      max-width: 680px;
      margin: 0 auto 1.5rem;
      opacity: 0.92;
    }

    /* Container */
    .container {
      max-width: 1200px;
      margin: 0 auto;
      padding: 2.5rem 5%;
    }

    .section-title {
      font-size: 1.6rem;
      color: var(--primary);
      margin-bottom: 0.5rem;
      text-align: center;
    }

    .section-subtitle {
      text-align: center;
      color: var(--muted);
      margin-bottom: 2rem;
    }

    /* Main Grid: Calculator + Map */
    .main-grid {
      display: grid;
      grid-template-columns: 1fr 1.1fr;
      gap: 2rem;
      align-items: start;
    }

    @media (max-width: 900px) {
      .main-grid {
        grid-template-columns: 1fr;
      }
    }

    .card {
      background: var(--surface);
      border-radius: 16px;
      padding: 1.8rem;
      box-shadow: 0 4px 20px rgba(0,0,0,0.05);
      border: 1px solid var(--border);
    }

    /* Form Controls */
    .form-group {
      margin-bottom: 1.2rem;
    }

    label {
      display: block;
      font-weight: 600;
      margin-bottom: 0.4rem;
      font-size: 0.95rem;
    }

    select, input {
      width: 100%;
      padding: 0.75rem 1rem;
      border: 1px solid var(--border);
      border-radius: 10px;
      font-size: 1rem;
      background: #fff;
      color: var(--text);
    }

    select:focus, input:focus {
      outline: none;
      border-color: var(--primary);
    }

    .transport-options {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 10px;
    }

    .transport-card {
      border: 2px solid var(--border);
      border-radius: 10px;
      padding: 10px;
      text-align: center;
      cursor: pointer;
      transition: 0.2s;
      font-weight: 600;
      font-size: 0.9rem;
    }

    .transport-card.active {
      border-color: var(--primary);
      background: #ecfdf5;
      color: var(--primary);
    }

    /* Result Box */
    .result-box {
      margin-top: 1.5rem;
      background: #f8fafc;
      border: 1px solid #cbd5e1;
      border-radius: 12px;
      padding: 1.2rem;
    }

    .result-row {
      display: flex;
      justify-content: space-between;
      margin-bottom: 0.6rem;
      font-size: 0.95rem;
    }

    .result-total {
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-top: 1px dashed #cbd5e1;
      padding-top: 0.8rem;
      margin-top: 0.8rem;
      font-size: 1.25rem;
      font-weight: 800;
      color: var(--primary);
    }

    .btn-order {
      display: block;
      width: 100%;
      margin-top: 1rem;
      padding: 0.9rem;
      background: var(--accent);
      color: #fff;
      text-align: center;
      text-decoration: none;
      font-weight: 700;
      border-radius: 10px;
      transition: 0.2s;
    }

    .btn-order:hover {
      background: #b45309;
    }

    /* Map Section */
    .map-wrapper {
      text-align: center;
    }

    .map-wrapper img {
      width: 100%;
      height: auto;
      border-radius: 12px;
      border: 1px solid var(--border);
      display: block;
    }

    .city-pills {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 1rem;
      justify-content: center;
    }

    .city-pill {
      background: #e2e8f0;
      border: none;
      padding: 6px 12px;
      border-radius: 20px;
      font-size: 0.85rem;
      cursor: pointer;
      transition: 0.2s;
      font-weight: 500;
    }

    .city-pill:hover, .city-pill.active {
      background: var(--primary);
      color: #fff;
    }

    /* Routes Table */
    .table-container {
      overflow-x: auto;
      margin-top: 2.5rem;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      background: var(--surface);
      border-radius: 12px;
      overflow: hidden;
      box-shadow: 0 4px 15px rgba(0,0,0,0.04);
    }

    th, td {
      padding: 1rem;
      text-align: left;
      border-bottom: 1px solid var(--border);
      font-size: 0.95rem;
    }

    th {
      background: var(--primary);
      color: #fff;
      font-weight: 600;
    }

    tr:hover {
      background: #f9fafb;
    }

    /* Contacts & Footer */
    .contacts-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 1rem;
      margin-top: 1.5rem;
    }

    .contact-card {
      background: var(--surface);
      padding: 1.2rem;
      border-radius: 12px;
      border: 1px solid var(--border);
      text-decoration: none;
      color: var(--text);
      display: flex;
      flex-direction: column;
      gap: 4px;
      transition: 0.2s;
    }

    .contact-card:hover {
      border-color: var(--primary);
      transform: translateY(-2px);
    }

    .contact-label {
      font-size: 0.8rem;
      color: var(--muted);
      font-weight: 600;
      text-transform: uppercase;
    }

    .contact-value {
      font-weight: 700;
      color: var(--primary);
      font-size: 1rem;
      word-break: break-all;
    }

    footer {
      background: #111827;
      color: #d1d5db;
      text-align: center;
      padding: 2rem 5%;
      margin-top: 3rem;
      font-size: 0.9rem;
    }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <div class="logo">🚚 Alash <span>Logistics</span></div>
    <div class="lang-switcher">
      <button class="lang-btn active" onclick="setLang('kk')">ҚАЗ</button>
      <button class="lang-btn" onclick="setLang('ru')">РУС</button>
      <button class="lang-btn" onclick="setLang('en')">ENG</button>
    </div>
  </header>

  <!-- Hero -->
  <section class="hero">
    <h1 data-i18n="heroTitle">Қазақстаннан Еуразия мен Азияға тиімді жүк тасымалы</h1>
    <p data-i18n="heroSub">Бағытты, көлік түрін және жүк салмағын бір жерде таңдап, жеткізу құны мен мерзімін алдын ала есептеңіз.</p>
  </section>

  <!-- Main Content -->
  <main class="container">
    <div class="main-grid">
      
      <!-- Calculator Card -->
      <div class="card">
        <h2 style="margin-bottom: 1rem; color: var(--primary);" data-i18n="calcTitle">Жеткізу құнын есептеу</h2>

        <div class="form-group">
          <label data-i18n="labelFrom">Жөнелту нүктесі</label>
          <input type="text" value="Қазақстан (Алматы / Астана / Шымкент)" id="originInput" readonly style="background:#f3f4f6;" />
        </div>

        <div class="form-group">
          <label for="destinationSelect" data-i18n="labelTo">Баратын қала</label>
          <select id="destinationSelect" onchange="calculateCost()"></select>
        </div>

        <div class="form-group">
          <label data-i18n="labelTransport">Көлік түрі</label>
          <div class="transport-options" id="transportOptions">
            <div class="transport-card active" data-type="auto" onclick="selectTransport('auto', this)" data-i18n="transAuto">🚛 Автокөлік</div>
            <div class="transport-card" data-type="rail" onclick="selectTransport('rail', this)" data-i18n="transRail">🚆 Теміржол</div>
            <div class="transport-card" data-type="air" onclick="selectTransport('air', this)" data-i18n="transAir">✈️ Әуе көлігі</div>
            <div class="transport-card" data-type="multi" onclick="selectTransport('multi', this)" data-i18n="transMulti">🌐 Мультимодальды</div>
          </div>
        </div>

        <div class="form-group">
          <label for="cargoType" data-i18n="labelCargo">Жүк түрі</label>
          <select id="cargoType" onchange="calculateCost()">
            <option value="1.0" data-i18n="cargoGeneral">Жалпы жүк (ТНП, киім, техника)</option>
            <option value="1.25" data-i18n="cargoFragile">Нәзік / Құнды жүк</option>
            <option value="1.4" data-i18n="cargoCold">Температуралық режим (Рефрижератор)</option>
            <option value="0.9" data-i18n="cargoBulk">Құрылыс / Шикізат жүктері</option>
          </select>
        </div>

        <div class="form-group">
          <label for="weightInput" data-i18n="labelWeight">Жүк салмағы (кг)</label>
          <input type="number" id="weightInput" value="500" min="1" max="100000" oninput="calculateCost()" />
        </div>

        <div class="result-box">
          <div class="result-row">
            <span data-i18n="resRoute">Бағыт:</span>
            <strong id="resRouteText">Қазақстан → Ыстамбұл</strong>
          </div>
          <div class="result-row">
            <span data-i18n="resTime">Болжалды мерзімі:</span>
            <strong id="resTimeText">10–14 күн</strong>
          </div>
          <div class="result-total">
            <span data-i18n="resPrice">Болжалды құны:</span>
            <span id="resPriceText">$750</span>
          </div>
          <a id="whatsappOrderBtn" href="#" target="_blank" class="btn-order" data-i18n="btnOrder">WhatsApp арқылы тапсырыс беру</a>
        </div>
      </div>

      <!-- Map Card -->
      <div class="card map-wrapper">
        <h2 style="margin-bottom: 0.8rem; color: var(--primary);" data-i18n="mapTitle">Бағыттар картасы (3 жүк хабы)</h2>
        <!-- Сіз жіберген map.png суреті -->
        <img src="map.png" alt="Alash Logistics бағыттар картасы" />
        <p style="font-size: 0.85rem; color: var(--muted); margin-top: 0.8rem;" data-i18n="mapHint">
          Жылдам таңдау үшін төмендегі қаланы басыңыз:
        </p>
        <div class="city-pills" id="cityPills"></div>
      </div>

    </div>

    <!-- All Routes Summary Table -->
    <div class="table-container">
      <h2 class="section-title" data-i18n="tableTitle">Барлық бағыттар бойынша анықтамалық кесте</h2>
      <p class="section-subtitle" data-i18n="tableSub">Базалық тарифтер (1 кг үшін бастапқы баға мен жеткізу уақыты)</p>
      <table>
        <thead>
          <tr>
            <th data-i18n="thCity">Қала</th>
            <th data-i18n="thTransport">Қолжетімді көлік</th>
            <th data-i18n="thTime">Мерзімі</th>
            <th data-i18n="thRate">Базалық тариф (кг)</th>
          </tr>
        </thead>
        <tbody id="routesTableBody"></tbody>
      </table>
    </div>

    <!-- Contact Section -->
    <section style="margin-top: 3rem;">
      <h2 class="section-title" data-i18n="contactTitle">Бізбен байланысу</h2>
      <p class="section-subtitle" data-i18n="contactSub">Сұрақтарыңыз болса, тәулік бойы хабарласа аласыз</p>
      <div class="contacts-grid">
        <a href="tel:+77081894847" class="contact-card">
          <span class="contact-label" data-i18n="cPhone">Қоңырау шалу</span>
          <span class="contact-value">+7 708 189 48 47</span>
        </a>
        <a href="https://wa.me/77081894847" target="_blank" class="contact-card">
          <span class="contact-label">WhatsApp</span>
          <span class="contact-value">+7 708 189 48 47</span>
        </a>
        <a href="https://t.me/xn0tb" target="_blank" class="contact-card">
          <span class="contact-label">Telegram</span>
          <span class="contact-value">@xn0tb (+7 708 189 48 47)</span>
        </a>
        <a href="mailto:nurullazhanseiit@gmail.com" class="contact-card">
          <span class="contact-label">Email</span>
          <span class="contact-value">nurullazhanseiit@gmail.com</span>
        </a>
      </div>
    </section>
  </main>

  <!-- Footer with Copyright -->
  <footer>
    <p>&copy; 2026 <strong>Alash Logistics</strong>. <span data-i18n="rights">Барлық авторлық құқықтар қорғалған.</span></p>
  </footer>

  <script>
    let currentLang = 'kk';
    let selectedTransport = 'auto';

    // Картада көрсетілген 11 қала деректері
    const cities = [
      { id: 'istanbul', kk: 'Ыстамбұл', ru: 'Стамбул', en: 'Istanbul', baseRate: 1.5, days: { auto: '10–14', rail: '14–18', air: '2–4', multi: '12–16' }, modes: 'Auto, Air, Multi' },
      { id: 'tashkent', kk: 'Ташкент', ru: 'Ташкент', en: 'Tashkent', baseRate: 0.45, days: { auto: '2–4', rail: '3–5', air: '1–2', multi: '3–5' }, modes: 'Auto, Rail, Air' },
      { id: 'bishkek', kk: 'Бішкек', ru: 'Бишкек', en: 'Bishkek', baseRate: 0.35, days: { auto: '1–2', rail: '2–4', air: '1', multi: '2–3' }, modes: 'Auto, Rail, Air' },
      { id: 'dushanbe', kk: 'Душанбе', ru: 'Душанбе', en: 'Dushanbe', baseRate: 0.65, days: { auto: '3–6', rail: '5–8', air: '1–2', multi: '4–7' }, modes: 'Auto, Rail, Air' },
      { id: 'dubai', kk: 'Дубай', ru: 'Дубай', en: 'Dubai', baseRate: 2.1, days: { auto: '12–16', rail: '18–22', air: '2–3', multi: '14–18' }, modes: 'Air, Multi, Auto' },
      { id: 'delhi', kk: 'Дели', ru: 'Дели', en: 'Delhi', baseRate: 1.9, days: { auto: '14–18', rail: '16–20', air: '2–4', multi: '15–19' }, modes: 'Air, Multi' },
      { id: 'bangkok', kk: 'Бангкок', ru: 'Бангкок', en: 'Bangkok', baseRate: 2.4, days: { auto: '18–24', rail: '20–25', air: '3–5', multi: '18–22' }, modes: 'Air, Multi' },
      { id: 'urumqi', kk: 'Үрімші', ru: 'Урумчи', en: 'Urumqi', baseRate: 0.55, days: { auto: '2–4', rail: '3–5', air: '1–2', multi: '3–5' }, modes: 'Auto, Rail, Air' },
      { id: 'beijing', kk: 'Бейжің', ru: 'Пекин', en: 'Beijing', baseRate: 1.2, days: { auto: '7–10', rail: '9–12', air: '2–3', multi: '8–11' }, modes: 'Auto, Rail, Air' },
      { id: 'shanghai', kk: 'Шанхай', ru: 'Шанхай', en: 'Shanghai', baseRate: 1.35, days: { auto: '8–12', rail: '10–14', air: '2–4', multi: '9–13' }, modes: 'Auto, Rail, Air' },
      { id: 'seoul', kk: 'Сеул', ru: 'Сеул', en: 'Seoul', baseRate: 1.85, days: { auto: '12–15', rail: '14–18', air: '2–3', multi: '11–14' }, modes: 'Air, Multi' }
    ];

    const transportMultipliers = {
      auto: 1.0,
      rail: 0.85,
      air: 2.6,
      multi: 1.15
    };

    const translations = {
      kk: {
        heroTitle: 'Қазақстаннан Еуразия мен Азияға тиімді жүк тасымалы',
        heroSub: 'Бағытты, көлік түрін және жүк салмағын бір жерде таңдап, жеткізу құны мен мерзімін алдын ала есептеңіз.',
        calcTitle: 'Жеткізу құнын есептеу',
        labelFrom: 'Жөнелту нүктесі',
        originVal: 'Қазақстан (Алматы / Астана / Шымкент)',
        labelTo: 'Баратын қала',
        labelTransport: 'Көлік түрі',
        transAuto: '🚛 Автокөлік',
        transRail: '🚆 Теміржол',
        transAir: '✈️ Әуе көлігі',
        transMulti: '🌐 Мультимодальды',
        labelCargo: 'Жүк түрі',
        cargoGeneral: 'Жалпы жүк (ТНП, киім, техника)',
        cargoFragile: 'Нәзік / Құнды жүк',
        cargoCold: 'Температуралық режим (Рефрижератор)',
        cargoBulk: 'Құрылыс / Шикізат жүктері',
        labelWeight: 'Жүк салмағы (кг)',
        resRoute: 'Бағыт:',
        resTime: 'Болжалды мерзімі:',
        resPrice: 'Болжалды құны:',
        btnOrder: 'WhatsApp арқылы тапсырыс беру',
        mapTitle: 'Бағыттар картасы (3 жүк хабы)',
        mapHint: 'Жылдам таңдау үшін төмендегі қаланы басыңыз:',
        tableTitle: 'Барлық бағыттар бойынша анықтамалық кесте',
        tableSub: 'Базалық тарифтер (1 кг үшін бастапқы баға мен жеткізу уақыты)',
        thCity: 'Қала',
        thTransport: 'Қолжетімді көлік',
        thTime: 'Мерзімі (Авто/Мульти)',
        thRate: 'Базалық тариф',
        contactTitle: 'Бізбен байланысу',
        contactSub: 'Сұрақтарыңыз болса, тәулік бойы хабарласа аласыз',
        cPhone: 'Қоңырау шалу',
        rights: 'Барлық авторлық құқықтар қорғалған.',
        daysUnit: 'күн',
        kazakhstan: 'Қазақстан'
      },
      ru: {
        heroTitle: 'Надёжные грузоперевозки из Казахстана по Евразии и Азии',
        heroSub: 'Выберите направление, вид транспорта и вес груза в одном месте, чтобы заранее рассчитать стоимость и сроки доставки.',
        calcTitle: 'Расчёт стоимости доставки',
        labelFrom: 'Пункт отправления',
        originVal: 'Казахстан (Алматы / Астана / Шымкент)',
        labelTo: 'Город назначения',
        labelTransport: 'Вид транспорта',
        transAuto: '🚛 Автотранспорт',
        transRail: '🚆 Железная дорога',
        transAir: '✈️ Авиаперевозка',
        transMulti: '🌐 Мультимодальный',
        labelCargo: 'Тип груза',
        cargoGeneral: 'Генеральный груз (ТНП, одежда, техника)',
        cargoFragile: 'Хрупкий / Ценный груз',
        cargoCold: 'Температурный режим (Рефрижератор)',
        cargoBulk: 'Строительные / Сырьевые грузы',
        labelWeight: 'Вес груза (кг)',
        resRoute: 'Маршрут:',
        resTime: 'Ориентировочный срок:',
        resPrice: 'Предварительная стоимость:',
        btnOrder: 'Оформить заказ в WhatsApp',
        mapTitle: 'Карта маршрутов (3 грузовых хаба)',
        mapHint: 'Нажмите на город ниже для быстрого выбора:',
        tableTitle: 'Справочная таблица по всем направлениям',
        tableSub: 'Базовые тарифы (ориентировочная ставка за 1 кг и сроки)',
        thCity: 'Город',
        thTransport: 'Доступный транспорт',
        thTime: 'Срок (Авто/Мульти)',
        thRate: 'Базовый тариф',
        contactTitle: 'Связаться с нами',
        contactSub: 'Мы на связи 24/7 по всем вопросам логистики',
        cPhone: 'Позвонить',
        rights: 'Все права защищены.',
        daysUnit: 'дней',
        kazakhstan: 'Казахстан'
      },
      en: {
        heroTitle: 'Reliable Freight Forwarding from Kazakhstan Across Eurasia & Asia',
        heroSub: 'Select your destination, transport mode, and cargo details in one place to estimate shipping costs and transit times.',
        calcTitle: 'Shipping Cost Estimator',
        labelFrom: 'Origin',
        originVal: 'Kazakhstan (Almaty / Astana / Shymkent)',
        labelTo: 'Destination City',
        labelTransport: 'Transport Mode',
        transAuto: '🚛 Road Freight',
        transRail: '🚆 Rail Freight',
        transAir: '✈️ Air Freight',
        transMulti: '🌐 Multimodal',
        labelCargo: 'Cargo Type',
        cargoGeneral: 'General Cargo (Consumer goods, electronics)',
        cargoFragile: 'Fragile / High-Value Cargo',
        cargoCold: 'Temperature-Controlled (Reefer)',
        cargoBulk: 'Construction / Raw Materials',
        labelWeight: 'Cargo Weight (kg)',
        resRoute: 'Route:',
        resTime: 'Estimated Transit Time:',
        resPrice: 'Estimated Cost:',
        btnOrder: 'Book via WhatsApp',
        mapTitle: 'Route Map (3 Cargo Hubs)',
        mapHint: 'Click a city below for quick selection:',
        tableTitle: 'All Destinations Reference Table',
        tableSub: 'Base rates (starting price per 1 kg and transit times)',
        thCity: 'City',
        thTransport: 'Available Modes',
        thTime: 'Transit Time',
        thRate: 'Base Rate',
        contactTitle: 'Contact Us',
        contactSub: 'Available 24/7 for quotes and consultations',
        cPhone: 'Call Us',
        rights: 'All rights reserved.',
        daysUnit: 'days',
        kazakhstan: 'Kazakhstan'
      }
    };

    function renderUI() {
      const t = translations[currentLang];
      document.querySelectorAll('[data-i18n]').forEach(el => {
        const key = el.getAttribute('data-i18n');
        if (t[key]) el.textContent = t[key];
      });
      document.getElementById('originInput').value = t.originVal;

      const select = document.getElementById('destinationSelect');
      const currentVal = select.value || 'istanbul';
      select.innerHTML = '';
      cities.forEach(c => {
        const opt = document.createElement('option');
        opt.value = c.id;
        opt.textContent = c[currentLang];
        if (c.id === currentVal) opt.selected = true;
        select.appendChild(opt);
      });

      const pills = document.getElementById('cityPills');
      pills.innerHTML = '';
      cities.forEach(c => {
        const btn = document.createElement('button');
        btn.className = 'city-pill' + (c.id === currentVal ? ' active' : '');
        btn.textContent = c[currentLang];
        btn.onclick = () => {
          select.value = c.id;
          calculateCost();
        };
        pills.appendChild(btn);
      });

      const tbody = document.getElementById('routesTableBody');
      tbody.innerHTML = '';
      cities.forEach(c => {
        const tr = document.createElement('tr');
        tr.innerHTML = `
          <td><strong>${c[currentLang]}</strong></td>
          <td>${c.modes}</td>
          <td>${c.days.auto} ${t.daysUnit}</td>
          <td>$${c.baseRate.toFixed(2)} / kg</td>
        `;
        tbody.appendChild(tr);
      });

      calculateCost();
    }

    function setLang(lang) {
      currentLang = lang;
      document.querySelectorAll('.lang-btn').forEach(btn => btn.classList.remove('active'));
      event.target.classList.add('active');
      renderUI();
    }

    function selectTransport(type, el) {
      selectedTransport = type;
      document.querySelectorAll('.transport-card').forEach(c => c.classList.remove('active'));
      el.classList.add('active');
      calculateCost();
    }

    function calculateCost() {
      const t = translations[currentLang];
      const cityId = document.getElementById('destinationSelect').value;
      const city = cities.find(c => c.id === cityId) || cities[0];
      const cargoMult = parseFloat(document.getElementById('cargoType').value);
      const weight = Math.max(1, parseFloat(document.getElementById('weightInput').value) || 0);

      // Highlight active pill
      document.querySelectorAll('.city-pill').forEach((pill, idx) => {
        pill.classList.toggle('active', cities[idx].id === cityId);
      });

      const total = Math.round(weight * city.baseRate * transportMultipliers[selectedTransport] * cargoMult);
      const transitDays = city.days[selectedTransport];

      document.getElementById('resRouteText').textContent = `${t.kazakhstan} → ${city[currentLang]}`;
      document.getElementById('resTimeText').textContent = `${transitDays} ${t.daysUnit}`;
      document.getElementById('resPriceText').textContent = `$${total.toLocaleString()}`;

      const msg = encodeURIComponent(
        `Сәлеметсіз бе, Alash Logistics! Бағыт: ${t.kazakhstan} - ${city[currentLang]}, Көлік: ${selectedTransport.toUpperCase()}, Салмағы: ${weight} кг, Болжалды құны: $${total}.`
      );
      document.getElementById('whatsappOrderBtn').href = `https://wa.me/77081894847?text=${msg}`;
    }

    renderUI();
  </script>
</body>
</html>
