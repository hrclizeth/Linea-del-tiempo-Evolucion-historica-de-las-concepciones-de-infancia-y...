# L-nea-del-tiempo-Evoluci-n-hist-rica-de-las-concepciones-de-infancia-y...<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Evolución histórica de las concepciones de infancia</title>
  <style>
    :root {
      --bg: #f8fafc;
      --surface: #ffffff;
      --text: #0f172a;
      --muted: #475569;
      --border: #e2e8f0;

      /* Colores por Tramo */
      --t1: #d97706;
      --t1-light: #fef3c7;
      --t1-soft: #fffbeb;
      --t1-dark: #92400e;

      --t2: #7c3aed;
      --t2-light: #ede9fe;
      --t2-soft: #f5f3ff;
      --t2-dark: #5b21b6;

      --t3: #0284c7;
      --t3-light: #e0f2fe;
      --t3-soft: #f0f9ff;
      --t3-dark: #075985;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
      padding-bottom: 48px;
    }

    /* ENCABEZADO */
    header {
      background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
      color: #fff;
      padding: 24px 20px 20px;
      border-bottom: 4px solid var(--t3);
    }

    .header-inner {
      max-width: 1360px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 16px;
    }

    .eyebrow {
      display: inline-block;
      font-size: 0.75rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: #38bdf8;
      margin-bottom: 6px;
    }

    h1 {
      font-size: clamp(1.2rem, 2.2vw, 1.65rem);
      font-weight: 800;
      max-width: 820px;
      line-height: 1.25;
    }

    .author-tag {
      margin-top: 8px;
      font-size: 0.88rem;
      color: #cbd5e1;
    }
    .author-tag strong { color: #fff; }

    /* BARRA DE CONTROLES */
    .controls {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    .btn {
      border: none;
      border-radius: 999px;
      padding: 9px 14px;
      font-size: 0.85rem;
      font-weight: 700;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      transition: transform 0.15s, box-shadow 0.15s, opacity 0.15s;
    }
    .btn:hover { transform: translateY(-1px); box-shadow: 0 4px 12px rgba(0,0,0,0.18); }
    .btn-voice { background: #38bdf8; color: #0f172a; }
    .btn-stop { background: #ef4444; color: #fff; display: none; }
    .btn-stop.active { display: inline-flex; }
    .btn-ghost { background: rgba(255,255,255,0.12); color: #fff; border: 1px solid rgba(255,255,255,0.22); }

    select.speed-select {
      background: rgba(255,255,255,0.12);
      color: #fff;
      border: 1px solid rgba(255,255,255,0.25);
      border-radius: 999px;
      padding: 8px 12px;
      font-size: 0.82rem;
      font-weight: 600;
      cursor: pointer;
    }
    select.speed-select option { color: #0f172a; }

    .progress-pill {
      background: rgba(255,255,255,0.1);
      border: 1px solid rgba(255,255,255,0.2);
      padding: 7px 14px;
      border-radius: 999px;
      font-size: 0.82rem;
      font-weight: 700;
      color: #fde68a;
    }

    /* CONTENEDOR PRINCIPAL DE LA LÍNEA DEL TIEMPO */
    main {
      max-width: 1380px;
      margin: 26px auto 0;
      padding: 0 18px;
    }

    .timeline-hint {
      text-align: center;
      font-size: 0.9rem;
      color: var(--muted);
      margin-bottom: 18px;
    }

    /* GRID HORIZONTAL DE LOS 3 TRAMOS */
    .timeline-board {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 0;
      align-items: start;
      position: relative;
    }

    .tramo-col {
      display: flex;
      flex-direction: column;
      position: relative;
    }

    /* 1. TÍTULO DEL TRAMO ARRIBA DE LA LÍNEA */
    .tramo-banner {
      margin: 0 10px;
      padding: 12px 14px;
      border-radius: 14px;
      color: #fff;
      text-align: center;
      box-shadow: 0 6px 16px rgba(15, 23, 42, 0.1);
      position: relative;
    }
    .tramo-1 .tramo-banner { background: linear-gradient(135deg, var(--t1), #b45309); }
    .tramo-2 .tramo-banner { background: linear-gradient(135deg, var(--t2), #5b21b6); }
    .tramo-3 .tramo-banner { background: linear-gradient(135deg, var(--t3), #0369a1); }

    .tramo-kicker {
      font-size: 0.72rem;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.1em;
      opacity: 0.92;
    }
    .tramo-title {
      font-size: 1rem;
      font-weight: 800;
      margin-top: 2px;
      line-height: 1.2;
    }
    .tramo-years {
      font-size: 0.76rem;
      opacity: 0.9;
      margin-top: 3px;
    }

    /* 2. LLAVE VISUAL QUE SEÑALA LOS 2 HITOS DE CADA TRAMO */
    .tramo-bracket {
      height: 36px;
      position: relative;
      margin: 0 10px;
    }
    /* Tallo central que baja del título del tramo */
    .tramo-bracket::before {
      content: "";
      position: absolute;
      top: 0;
      left: 50%;
      width: 3px;
      height: 16px;
      transform: translateX(-50%);
    }
    /* Barra horizontal que une el centro de Hito A (25%) con Hito B (75%) */
    .tramo-bracket::after {
      content: "";
      position: absolute;
      top: 16px;
      left: 25%;
      width: 50%;
      height: 20px;
      border-top: 3px solid;
      border-left: 3px solid;
      border-right: 3px solid;
      border-radius: 10px 10px 0 0;
    }

    .tramo-1 .tramo-bracket::before { background: var(--t1); }
    .tramo-1 .tramo-bracket::after { border-color: var(--t1); }
    .tramo-2 .tramo-bracket::before { background: var(--t2); }
    .tramo-2 .tramo-bracket::after { border-color: var(--t2); }
    .tramo-3 .tramo-bracket::before { background: var(--t3); }
    .tramo-3 .tramo-bracket::after { border-color: var(--t3); }

    /* 3. EJE HORIZONTAL CONTINUO DE LA LÍNEA DEL TIEMPO */
    .axis-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      position: relative;
      height: 40px;
      align-items: center;
    }

    /* Segmento de la línea horizontal */
    .axis-row::before {
      content: "";
      position: absolute;
      top: 50%;
      left: 0;
      right: 0;
      height: 7px;
      transform: translateY(-50%);
      z-index: 1;
    }
    .tramo-1 .axis-row::before { background: var(--t1); border-radius: 99px 0 0 99px; }
    .tramo-2 .axis-row::before { background: var(--t2); }
    .tramo-3 .axis-row::before { background: var(--t3); right: 12px; }

    /* Flecha al final del Tramo III */
    .tramo-3 .axis-row::after {
      content: "";
      position: absolute;
      top: 50%;
      right: 0;
      transform: translateY(-50%);
      border-top: 10px solid transparent;
      border-bottom: 10px solid transparent;
      border-left: 16px solid var(--t3);
      z-index: 2;
    }

    .axis-node-wrap {
      display: flex;
      flex-direction: column;
      align-items: center;
      position: relative;
      z-index: 3;
    }

    .axis-node {
      width: 30px;
      height: 30px;
      border-radius: 50%;
      background: #fff;
      border: 5px solid;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 0.78rem;
      font-weight: 900;
      box-shadow: 0 3px 8px rgba(0,0,0,0.16);
      cursor: pointer;
      transition: transform 0.2s;
    }
    .axis-node:hover { transform: scale(1.15); }

    .tramo-1 .axis-node { border-color: var(--t1); color: var(--t1-dark); }
    .tramo-2 .axis-node { border-color: var(--t2); color: var(--t2-dark); }
    .tramo-3 .axis-node { border-color: var(--t3); color: var(--t3-dark); }

    /* 4. TARJETAS DE LOS 2 HITOS DEBAJO DE LA LÍNEA */
    .hitos-pair {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      padding: 14px 10px 0;
      position: relative;
    }

    .hito-card {
      background: var(--surface);
      border-radius: 16px;
      border: 2px solid var(--border);
      border-top-width: 5px;
      padding: 12px;
      display: flex;
      flex-direction: column;
      gap: 8px;
      cursor: pointer;
      position: relative;
      transition: transform 0.18s, box-shadow 0.18s, border-color 0.18s;
      box-shadow: 0 4px 12px rgba(15, 23, 42, 0.05);
    }

    /* Tallo vertical que conecta la tarjeta con su nodo en la línea */
    .hito-card::before {
      content: "";
      position: absolute;
      top: -19px;
      left: 50%;
      width: 3px;
      height: 15px;
      transform: translateX(-50%);
    }

    .tramo-1 .hito-card { border-top-color: var(--t1); }
    .tramo-1 .hito-card::before { background: var(--t1); }
    .tramo-1 .hito-card:hover { border-color: var(--t1); transform: translateY(-3px); box-shadow: 0 10px 22px rgba(217,119,6,0.16); }

    .tramo-2 .hito-card { border-top-color: var(--t2); }
    .tramo-2 .hito-card::before { background: var(--t2); }
    .tramo-2 .hito-card:hover { border-color: var(--t2); transform: translateY(-3px); box-shadow: 0 10px 22px rgba(124,58,237,0.16); }

    .tramo-3 .hito-card { border-top-color: var(--t3); }
    .tramo-3 .hito-card::before { background: var(--t3); }
    .tramo-3 .hito-card:hover { border-color: var(--t3); transform: translateY(-3px); box-shadow: 0 10px 22px rgba(2,132,199,0.16); }

    .hito-card.speaking {
      outline: 3px solid #f59e0b;
      transform: translateY(-4px);
      box-shadow: 0 12px 28px rgba(245, 158, 11, 0.28);
    }

    .hito-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 4px;
    }

    .hito-badge {
      font-size: 0.7rem;
      font-weight: 800;
      padding: 3px 8px;
      border-radius: 999px;
      text-transform: uppercase;
    }
    .tramo-1 .hito-badge { background: var(--t1-light); color: var(--t1-dark); }
    .tramo-2 .hito-badge { background: var(--t2-light); color: var(--t2-dark); }
    .tramo-3 .hito-badge { background: var(--t3-light); color: var(--t3-dark); }

    .done-dot {
      font-size: 0.78rem;
      font-weight: 800;
      color: #16a34a;
      display: none;
    }
    .hito-card.completed .done-dot { display: inline; }

    .hito-date {
      font-size: 0.78rem;
      font-weight: 800;
      color: var(--muted);
    }

    .hito-svg {
      width: 100%;
      height: 86px;
      border-radius: 10px;
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .tramo-1 .hito-svg { background: var(--t1-soft); }
    .tramo-2 .hito-svg { background: var(--t2-soft); }
    .tramo-3 .hito-svg { background: var(--t3-soft); }

    .hito-title {
      font-size: 0.94rem;
      font-weight: 800;
      line-height: 1.2;
      color: var(--text);
    }

    .hito-summary {
      font-size: 0.79rem;
      color: var(--muted);
      line-height: 1.35;
      flex-grow: 1;
    }

    .hito-actions {
      display: flex;
      gap: 6px;
      margin-top: 4px;
    }

    .btn-card {
      flex: 1;
      border: none;
      border-radius: 8px;
      padding: 7px 8px;
      font-size: 0.76rem;
      font-weight: 700;
      cursor: pointer;
      color: #fff;
    }
    .tramo-1 .btn-card { background: var(--t1); }
    .tramo-2 .btn-card { background: var(--t2); }
    .tramo-3 .btn-card { background: var(--t3); }

    .btn-audio-mini {
      border: 1px solid var(--border);
      background: #f1f5f9;
      border-radius: 8px;
      padding: 7px 9px;
      cursor: pointer;
      font-size: 0.82rem;
    }
    .btn-audio-mini:hover { background: #e2e8f0; }

    /* CIERRE CRÍTICO */
    .closing-section {
      margin-top: 34px;
      background: #fff;
      border: 2px solid #cbd5e1;
      border-left: 6px solid #0f172a;
      border-radius: 16px;
      padding: 20px 22px;
      box-shadow: 0 6px 18px rgba(15, 23, 42, 0.05);
    }

    .closing-head {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      margin-bottom: 14px;
    }

    .closing-head h2 {
      font-size: 1.15rem;
      font-weight: 800;
    }

    .closing-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 14px;
    }

    .closing-item {
      background: #f8fafc;
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px 14px;
      font-size: 0.86rem;
    }
    .closing-item strong { display: block; margin-bottom: 4px; color: #0f172a; }

    /* MODAL DETALLE DEL HITO */
    .modal-overlay {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.65);
      backdrop-filter: blur(3px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 100;
    }
    .modal-overlay.open { display: flex; }

    .modal-box {
      background: #fff;
      width: 100%;
      max-width: 720px;
      max-height: 90vh;
      overflow-y: auto;
      border-radius: 20px;
      padding: 22px 24px;
      box-shadow: 0 24px 60px rgba(0,0,0,0.3);
      position: relative;
    }

    .modal-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 12px;
      margin-bottom: 14px;
    }

    .modal-close {
      background: #f1f5f9;
      border: none;
      width: 34px;
      height: 34px;
      border-radius: 50%;
      font-size: 1.1rem;
      font-weight: 800;
      cursor: pointer;
    }

    .modal-tramo-pill {
      display: inline-block;
      font-size: 0.74rem;
      font-weight: 800;
      padding: 4px 10px;
      border-radius: 999px;
      color: #fff;
      margin-bottom: 6px;
    }

    .modal-title { font-size: 1.3rem; font-weight: 800; }
    .modal-date { font-size: 0.88rem; color: var(--muted); font-weight: 700; }

    .section-label {
      font-size: 0.76rem;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: var(--muted);
      margin: 14px 0 8px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .facts-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
      gap: 8px;
    }
    .fact-chip {
      background: #f8fafc;
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 9px 11px;
      font-size: 0.84rem;
    }

    .mirada-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }
    .mirada-box {
      background: #f8fafc;
      border-left: 4px solid var(--t2);
      border-radius: 10px;
      padding: 11px 13px;
      font-size: 0.87rem;
    }
    .mirada-box strong { display: block; font-size: 0.8rem; margin-bottom: 4px; color: #0f172a; }

    .quiz-box {
      margin-top: 14px;
      background: #f1f5f9;
      border-radius: 12px;
      padding: 13px 15px;
    }
    .quiz-q { font-size: 0.88rem; font-weight: 700; margin-bottom: 8px; }
    .quiz-opts { display: flex; flex-direction: column; gap: 6px; }
    .quiz-opt {
      text-align: left;
      background: #fff;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      padding: 8px 11px;
      font-size: 0.84rem;
      cursor: pointer;
      font-weight: 600;
    }
    .quiz-opt:hover { border-color: #0284c7; }
    .quiz-opt.correct { background: #dcfce7; border-color: #16a34a; color: #166534; }
    .quiz-opt.wrong { background: #fee2e2; border-color: #dc2626; color: #991b1b; }
    .quiz-feedback { font-size: 0.83rem; font-weight: 700; margin-top: 8px; }

    .modal-footer {
      margin-top: 16px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 8px;
    }

    footer {
      text-align: center;
      margin-top: 28px;
      font-size: 0.82rem;
      color: var(--muted);
    }

    /* RESPONSIVE (CELULAR / TABLET) */
    @media (max-width: 1024px) {
      .timeline-board {
        grid-template-columns: 1fr;
        gap: 28px;
      }
      .tramo-3 .axis-row::after { display: none; }
      .tramo-1 .axis-row::before,
      .tramo-2 .axis-row::before,
      .tramo-3 .axis-row::before { border-radius: 99px; right: 0; }
      .closing-grid { grid-template-columns: 1fr; }
    }

    @media (max-width: 600px) {
      .hitos-pair { grid-template-columns: 1fr; }
      .tramo-bracket { display: none; }
      .axis-row { display: none; }
      .hito-card::before { display: none; }
      .mirada-grid { grid-template-columns: 1fr; }
    }

    @media print {
      .controls, .btn-audio-mini, .timeline-hint { display: none !important; }
      body { background: #fff; }
      .timeline-board { grid-template-columns: 1fr; gap: 18px; }
    }
  </style>
</head>
<body>

  <header>
    <div class="header-inner">
      <div>
        <span class="eyebrow">Tema · Historia de la Infancia</span>
        <h1>Evolución histórica de las concepciones de infancia y transición hacia la Doctrina de la Protección Integral</h1>
        <div class="author-tag">Estudiante: <strong>Karen Lizeth Hortua Cifuentes</strong></div>
      </div>

      <div class="controls">
        <button class="btn btn-voice" id="btnTour">🎙️ Tour Guiado con Voz</button>
        <button class="btn btn-stop" id="btnStop">🔇 Detener voz</button>
        <select class="speed-select" id="speedSelect" title="Velocidad de voz">
          <option value="0.9">Voz 0.9x</option>
          <option value="1" selected>Voz 1.0x</option>
          <option value="1.15">Voz 1.15x</option>
        </select>
        <button class="btn btn-ghost" id="btnReset">↺ Reiniciar</button>
        <button class="btn btn-ghost" onclick="window.print()">🖨️ PDF</button>
        <div class="progress-pill" id="progressPill">🏅 Retos: 0 / 6</div>
      </div>
    </div>
  </header>

  <main>
    <p class="timeline-hint">
      Explora los <strong>3 Tramos</strong> en orden cronológico y haz clic en cualquiera de los <strong>6 Hitos</strong> para ver datos concretos, nuestra mirada pedagógica, escuchar la explicación y resolver el reto.
    </p>

    <!-- LÍNEA DEL TIEMPO HORIZONTAL CON 3 TRAMOS Y 6 HITOS -->
    <section class="timeline-board" id="timelineBoard"></section>

    <!-- CIERRE CRÍTICO COLECTIVO -->
    <section class="closing-section" id="closingSection">
      <div class="closing-head">
        <h2>🧭 Cierre Crítico: De Objeto de Tutela a Sujeto de Derechos</h2>
        <button class="btn btn-voice" id="btnSpeakClosing">🔊 Escuchar cierre</button>
      </div>
      <div class="closing-grid">
        <div class="closing-item">
          <strong>1. La infancia es construcción histórica</strong>
          No es solo una etapa biológica: cada época definió al niño según sus intereses políticos, económicos y familiares.
        </div>
        <div class="closing-item">
          <strong>2. Del control a la corresponsabilidad</strong>
          Pasamos de la autoridad absoluta y el asistencialismo a reconocer a niñas y niños como sujetos plenos de derechos.
        </div>
        <div class="closing-item">
          <strong>3. Compromiso docente hoy</strong>
          La escuela actual debe superar rezagos autoritarios y garantizar participación, equidad y protección integral en el aula.
        </div>
      </div>
    </section>
  </main>

  <footer>
    Historia de la Infancia · Trabajo presentado por <strong>Karen Lizeth Hortua Cifuentes</strong>
  </footer>

  <!-- MODAL DE HITO -->
  <div class="modal-overlay" id="modalOverlay">
    <div class="modal-box" id="modalBox"></div>
  </div>

  <script>
    const TRAMOS = [
      {
        id: 1,
        clase: "tramo-1",
        color: "#d97706",
        etiqueta: "TRAMO I",
        icono: "🏛️",
        titulo: "El Mundo Antiguo",
        periodo: "3000 a. C. – 476 d. C.",
        hitos: [
          {
            id: 1,
            numero: "Hito 1",
            fecha: "3000 – 300 a. C.",
            titulo: "Egipto y Grecia",
            resumen: "Legado familiar, diferenciación de género y paideia ciudadana.",
            svg: `<svg viewBox="0 0 180 90" width="150" height="78">
              <polygon points="20,76 58,20 96,76" fill="#f59e0b"/>
              <polygon points="58,20 96,76 74,76" fill="#d97706"/>
              <rect x="108" y="34" width="52" height="6" fill="#92400e"/>
              <rect x="114" y="40" width="7" height="36" fill="#b45309"/>
              <rect x="131" y="40" width="7" height="36" fill="#b45309"/>
              <rect x="148" y="40" width="7" height="36" fill="#b45309"/>
              <polygon points="104,34 134,16 164,34" fill="#d97706"/>
              <circle cx="32" cy="22" r="9" fill="#fbbf24"/>
            </svg>`,
            datos: [
              "<strong>Egipto:</strong> El niño aseguraba la continuidad del linaje familiar.",
              "<strong>Paideia griega:</strong> Formación integral del futuro ciudadano (Atenas: intelecto; Esparta: guerra).",
              "<strong>Exclusión:</strong> Niñas y esclavos quedaban fuera de la educación pública."
            ],
            poderAdulto: "El poder adulto decidía quién merecía formarse y quién quedaba excluido: solo los varones libres accedían a la paideia, mientras niñas y esclavos permanecían subordinados al ámbito doméstico o servil.",
            huellaEscuela: "Esta época dejó en la escuela actual la idea de educar para la ciudadanía, pero también nos alerta sobre sesgos de género y desigualdad que todavía debemos erradicar desde una pedagogía inclusiva.",
            reto: {
              pregunta: "¿A quiénes estaba dirigida principalmente la paideia en la Grecia clásica?",
              opciones: [
                "A todos los niños y niñas por igual sin distinción social.",
                "A los varones libres para formarlos como futuros ciudadanos.",
                "Exclusivamente a los hijos de esclavos para el trabajo."
              ],
              correcta: 1,
              explicacion: "¡Exacto! La paideia formaba al varón libre, excluyendo a niñas y esclavos."
            }
          },
          {
            id: 2,
            numero: "Hito 2",
            fecha: "753 a. C. – 476 d. C.",
            titulo: "Roma",
            resumen: "Patria potestas absoluta, exposición infantil y educación retórica.",
            svg: `<svg viewBox="0 0 180 90" width="150" height="78">
              <rect x="28" y="26" width="124" height="50" rx="6" fill="#b45309"/>
              <path d="M44,76 L44,48 A14,14 0 0,1 72,48 L72,76 Z" fill="#fef3c7"/>
              <path d="M84,76 L84,48 A14,14 0 0,1 112,48 L112,76 Z" fill="#fef3c7"/>
              <path d="M124,76 L124,48 A14,14 0 0,1 152,48 L152,76 Z" fill="#fef3c7"/>
              <rect x="22" y="20" width="136" height="8" rx="3" fill="#92400e"/>
            </svg>`,
            datos: [
              "<strong>Patria potestas:</strong> Poder absoluto del pater familias sobre la vida del hijo.",
              "<strong>Abandono:</strong> Práctica legal de exposición de recién nacidos no reconocidos.",
              "<strong>Retórica:</strong> Educación de élite enfocada en oratoria, leyes y política."
            ],
            poderAdulto: "Mediante la patria potestas, el padre ejercía autoridad absoluta sobre la vida, el destino e incluso el abandono del niño, reduciéndolo a una propiedad familiar sin voz ni autonomía.",
            huellaEscuela: "Su huella aún persiste en prácticas escolares autoritarias donde el adulto impone disciplina vertical sin escuchar al estudiante; superarla hoy exige transformar el aula en un espacio de diálogo, cuidado y respeto.",
            reto: {
              pregunta: "¿Qué implicaba la 'patria potestas' en la familia romana?",
              opciones: [
                "El derecho del niño a elegir su educación desde pequeño.",
                "La autoridad absoluta del padre sobre la vida y destino del hijo.",
                "La protección estatal obligatoria para los recién nacidos."
              ],
              correcta: 1,
              explicacion: "¡Correcto! El padre tenía poder total, incluso para aceptar o abandonar al recién nacido."
            }
          }
        ]
      },
      {
        id: 2,
        clase: "tramo-2",
        color: "#7c3aed",
        etiqueta: "TRAMO II",
        icono: "🏰",
        titulo: "Edad Media, Modernidad y Paradigma Tutelar",
        periodo: "Siglos V – Inicios del XX",
        hitos: [
          {
            id: 3,
            numero: "Hito 3",
            fecha: "Siglos V – XVIII",
            titulo: "Edad Media y Renacimiento",
            resumen: "De 'adulto en miniatura' (Ariès) al descubrimiento moderno y moralización.",
            svg: `<svg viewBox="0 0 180 90" width="150" height="78">
              <rect x="34" y="34" width="112" height="44" fill="#7c3aed" rx="4"/>
              <rect x="26" y="20" width="24" height="58" fill="#5b21b6"/>
              <rect x="130" y="20" width="24" height="58" fill="#5b21b6"/>
              <rect x="76" y="48" width="28" height="30" rx="12" fill="#ede9fe"/>
              <circle cx="90" cy="24" r="10" fill="#c4b5fd"/>
            </svg>`,
            datos: [
              "<strong>Philippe Ariès:</strong> En la Edad Media el niño era visto como 'adulto en miniatura' con alta mortalidad.",
              "<strong>Modernidad:</strong> Surge el 'sentimiento de infancia' y la familia nuclear afectiva.",
              "<strong>Moralización:</strong> La escuela nace para vigilar, corregir y formar la moral infantil."
            ],
            poderAdulto: "Al pasar de ver al niño como adulto en miniatura a objeto de moralización, el poder adulto pasó de la indiferencia a la vigilancia estricta para moldear su conducta y alma.",
            huellaEscuela: "De aquí hereda la escuela moderna la separación por edades, los horarios rígidos y la disciplina moral; como docentes debemos cuestionar el control excesivo y valorar la singularidad de cada infancia.",
            reto: {
              pregunta: "Según Philippe Ariès, ¿cómo se concebía principalmente al niño en la Edad Media?",
              opciones: [
                "Como un sujeto con derechos políticos propios.",
                "Como un 'adulto en miniatura' integrado rápido a la vida laboral.",
                "Como un estudiante protegido por leyes internacionales."
              ],
              correcta: 1,
              explicacion: "¡Bien! Ariès mostró que no existía aún la idea moderna de infancia diferenciada."
            }
          },
          {
            id: 4,
            numero: "Hito 4",
            fecha: "Siglo XIX – Inicios XX",
            titulo: "Revolución Industrial y Situación Irregular",
            resumen: "Explotación infantil, escolarización masiva y niño como objeto de tutela.",
            svg: `<svg viewBox="0 0 180 90" width="150" height="78">
              <rect x="26" y="42" width="128" height="36" fill="#6d28d9" rx="3"/>
              <rect x="38" y="16" width="16" height="26" fill="#4c1d95"/>
              <rect x="64" y="22" width="16" height="20" fill="#4c1d95"/>
              <circle cx="46" cy="10" r="6" fill="#c4b5fd"/>
              <circle cx="56" cy="8" r="5" fill="#ddd6fe"/>
              <rect x="96" y="52" width="16" height="14" fill="#ede9fe"/>
              <rect x="122" y="52" width="16" height="14" fill="#ede9fe"/>
            </svg>`,
            datos: [
              "<strong>Explotación laboral:</strong> Niños trabajaban extensas jornadas en fábricas y minas.",
              "<strong>Escolarización masiva:</strong> Expansión de la escuela pública para disciplinar y alfabetizar.",
              "<strong>Situación irregular:</strong> El niño pobre ('menor') era objeto de caridad, control o tutela estatal."
            ],
            poderAdulto: "Bajo la Revolución Industrial y la situación irregular, el poder adulto y estatal explotó a la niñez pobre o la intervino como objeto de caridad, control y encierro institucional.",
            huellaEscuela: "La escolarización masiva dejó aulas muy estandarizadas y etiquetas estigmatizantes hacia niños vulnerables; hoy nuestra labor pedagógica debe romper el asistencialismo y garantizar equidad real sin clasificar ni excluir a ningún estudiante.",
            reto: {
              pregunta: "¿Cómo veía al niño la Doctrina de la Situación Irregular?",
              opciones: [
                "Como ciudadano activo con voz en las decisiones.",
                "Como un 'menor' objeto de caridad, control o tutela estatal.",
                "Como titular de derechos exigibles ante la ley."
              ],
              correcta: 1,
              explicacion: "¡Exacto! Lo trataba como objeto de intervención o compasión, no como sujeto de derechos."
            }
          }
        ]
      },
      {
        id: 3,
        clase: "tramo-3",
        color: "#0284c7",
        etiqueta: "TRAMO III",
        icono: "🌍",
        titulo: "El Giro hacia los Derechos Internacionales",
        periodo: "1924 – Actualidad",
        hitos: [
          {
            id: 5,
            numero: "Hito 5",
            fecha: "1924 y 1959",
            titulo: "Declaraciones de Ginebra y ONU",
            resumen: "Primeros deberes asistenciales internacionales, aún sin fuerza vinculante.",
            svg: `<svg viewBox="0 0 180 90" width="150" height="78">
              <rect x="48" y="14" width="84" height="62" rx="8" fill="#0284c7"/>
              <rect x="60" y="26" width="60" height="6" rx="3" fill="#e0f2fe"/>
              <rect x="60" y="38" width="48" height="6" rx="3" fill="#bae6fd"/>
              <rect x="60" y="50" width="54" height="6" rx="3" fill="#bae6fd"/>
              <circle cx="122" cy="64" r="12" fill="#38bdf8"/>
              <text x="122" y="68" text-anchor="middle" font-size="11" fill="#0f172a" font-weight="bold">✓</text>
            </svg>`,
            datos: [
              "<strong>Ginebra (1924):</strong> Primer texto internacional que reconoce deberes de protección tras la guerra.",
              "<strong>ONU (1959):</strong> Amplía a 10 principios enfocados en bienestar, salud y educación.",
              "<strong>Límite clave:</strong> Eran declaraciones éticas, no tratados obligatorios para los Estados."
            ],
            poderAdulto: "Aunque se reconocieron deberes hacia la niñez, el poder adulto siguió siendo paternalista y asistencial: los Estados decidían qué conceder sin obligación legal ni participación real de los propios niños.",
            huellaEscuela: "Estas declaraciones sembraron la conciencia ética del cuidado escolar, pero nos recuerdan que las buenas intenciones no bastan; la escuela necesita garantías concretas para proteger la dignidad infantil cada día.",
            reto: {
              pregunta: "¿Cuál fue la principal limitación de las Declaraciones de 1924 y 1959?",
              opciones: [
                "No mencionaban la educación ni la salud.",
                "No tenían fuerza jurídica vinculante (obligatoria) para los Estados.",
                "Solo aplicaban en el continente americano."
              ],
              correcta: 1,
              explicacion: "¡Correcto! Fueron avances éticos clave, pero sin obligatoriedad legal."
            }
          },
          {
            id: 6,
            numero: "Hito 6",
            fecha: "1989 – Actualidad",
            titulo: "Convención sobre los Derechos del Niño",
            resumen: "Doctrina de la Protección Integral obligatoria y sus 4 principios rectores.",
            svg: `<svg viewBox="0 0 180 90" width="150" height="78">
              <circle cx="90" cy="45" r="32" fill="#0284c7"/>
              <circle cx="90" cy="45" r="22" fill="none" stroke="#bae6fd" stroke-width="2" stroke-dasharray="4 3"/>
              <circle cx="72" cy="42" r="6" fill="#fde047"/>
              <circle cx="90" cy="36" r="6" fill="#ffffff"/>
              <circle cx="108" cy="42" r="6" fill="#86efac"/>
              <path d="M62,60 Q90,72 118,60" fill="none" stroke="#ffffff" stroke-width="3" stroke-linecap="round"/>
            </svg>`,
            datos: [
              "<strong>Tratado vinculante (1989):</strong> Consolida la Doctrina de la Protección Integral.",
              "<strong>Sujeto de derechos:</strong> El niño es ciudadano activo, no objeto de tutela.",
              "<strong>4 Principios rectores:</strong> No discriminación, interés superior del niño, vida/desarrollo y participación."
            ],
            poderAdulto: "La CDN limita el poder adulto arbitrario y lo transforma en corresponsabilidad: familia, escuela y Estado deben decidir siempre bajo el interés superior del niño y escuchar su voz.",
            huellaEscuela: "En la escuela actual, este marco jurídico exige pasar del autoritarismo a aulas participativas, inclusivas y seguras, donde cada niña y niño ejerza plenamente sus derechos como ciudadano activo desde el presente.",
            reto: {
              pregunta: "¿Cuáles son los 4 principios rectores de la CDN (1989)?",
              opciones: [
                "Caridad, obediencia, tutela estatal y disciplina.",
                "No discriminación, interés superior, vida/desarrollo y participación.",
                "Patria potestas, retórica, moralización y escolarización."
              ],
              correcta: 1,
              explicacion: "¡Excelente! Esos 4 principios sostienen la Doctrina de la Protección Integral."
            }
          }
        ]
      }
    ];

    const completedSet = new Set();
    let tourActive = false;

    // RENDER DE LA LÍNEA DEL TIEMPO
    function renderTimeline() {
      const board = document.getElementById("timelineBoard");
      board.innerHTML = TRAMOS.map(tramo => `
        <div class="tramo-col ${tramo.clase}">
          <!-- 1. TÍTULO DEL TRAMO ARRIBA -->
          <div class="tramo-banner">
            <div class="tramo-kicker">${tramo.icono} ${tramo.etiqueta}</div>
            <div class="tramo-title">${tramo.titulo}</div>
            <div class="tramo-years">${tramo.periodo}</div>
          </div>

          <!-- 2. LLAVE VISUAL QUE SEÑALA SUS 2 HITOS -->
          <div class="tramo-bracket" aria-hidden="true"></div>

          <!-- 3. EJE HORIZONTAL DE LA LÍNEA CON 2 NODOS -->
          <div class="axis-row">
            ${tramo.hitos.map(h => `
              <div class="axis-node-wrap">
                <button class="axis-node" onclick="openModal(${tramo.id}, ${h.id})" title="${h.numero}: ${h.titulo}">
                  ${h.id}
                </button>
              </div>
            `).join("")}
          </div>

          <!-- 4. TARJETAS DE LOS 2 HITOS -->
          <div class="hitos-pair">
            ${tramo.hitos.map(h => `
              <article class="hito-card ${completedSet.has(h.id) ? "completed" : ""}" id="card-${h.id}" onclick="openModal(${tramo.id}, ${h.id})">
                <div class="hito-top">
                  <span class="hito-badge">${h.numero}</span>
                  <span class="done-dot">✓ Reto</span>
                </div>
                <div class="hito-date">${h.fecha}</div>
                <div class="hito-svg">${h.svg}</div>
                <h3 class="hito-title">${h.titulo}</h3>
                <p class="hito-summary">${h.resumen}</p>
                <div class="hito-actions">
                  <button class="btn-card" onclick="event.stopPropagation(); openModal(${tramo.id}, ${h.id})">Ver hito</button>
                  <button class="btn-audio-mini" title="Escuchar explicación" onclick="event.stopPropagation(); speakHito(${tramo.id}, ${h.id})">🔊</button>
                </div>
              </article>
            `).join("")}
          </div>
        </div>
      `).join("");
    }

    // MODAL DETALLADO
    function countWords(text) {
      return text.trim().split(/\s+/).filter(Boolean).length;
    }

    function openModal(tramoId, hitoId) {
      const tramo = TRAMOS.find(t => t.id === tramoId);
      const h = tramo.hitos.find(item => item.id === hitoId);
      const totalWords = countWords(h.poderAdulto + " " + h.huellaEscuela);

      const box = document.getElementById("modalBox");
      box.innerHTML = `
        <div class="modal-top">
          <div>
            <span class="modal-tramo-pill" style="background:${tramo.color}">${tramo.icono} ${tramo.etiqueta}: ${tramo.titulo}</span>
            <h2 class="modal-title">${h.numero} · ${h.titulo}</h2>
            <div class="modal-date">📅 ${h.fecha}</div>
          </div>
          <button class="modal-close" onclick="closeModal()">✕</button>
        </div>

        <div class="section-label"><span>📌 Datos concretos</span></div>
        <div class="facts-grid">
          ${h.datos.map(d => `<div class="fact-chip">${d}</div>`).join("")}
        </div>

        <div class="section-label">
          <span>🎓 Bajo nuestra mirada pedagógica</span>
          <span>${totalWords} palabras</span>
        </div>
        <div class="mirada-grid">
          <div class="mirada-box" style="border-left-color:${tramo.color}">
            <strong>¿Cómo se ejercía el poder adulto?</strong>
            ${h.poderAdulto}
          </div>
          <div class="mirada-box" style="border-left-color:${tramo.color}">
            <strong>¿Qué huella dejó en la escuela actual?</strong>
            ${h.huellaEscuela}
          </div>
        </div>

        <div class="quiz-box">
          <div class="quiz-q">⚡ Mini-Reto Crítico: ${h.reto.pregunta}</div>
          <div class="quiz-opts" id="quizOpts">
            ${h.reto.opciones.map((op, idx) => `
              <button class="quiz-opt" onclick="checkQuiz(${h.id}, ${idx}, ${h.reto.correcta}, this, '${h.reto.explicacion.replace(/'/g, "\\'")}')">
                ${op}
              </button>
            `).join("")}
          </div>
          <div class="quiz-feedback" id="quizFeedback"></div>
        </div>

        <div class="modal-footer">
          <button class="btn btn-voice" onclick="speakHito(${tramo.id}, ${h.id})">🔊 Escuchar este hito</button>
          <button class="btn btn-ghost" style="color:#0f172a; border-color:#cbd5e1;" onclick="closeModal()">Cerrar</button>
        </div>
      `;

      document.getElementById("modalOverlay").classList.add("open");
    }

    function closeModal() {
      document.getElementById("modalOverlay").classList.remove("open");
    }

    document.getElementById("modalOverlay").addEventListener("click", (e) => {
      if (e.target.id === "modalOverlay") closeModal();
    });

    // MINI-RETO + PROGRESO
    function checkQuiz(hitoId, chosen, correct, btn, feedbackText) {
      const opts = document.querySelectorAll("#quizOpts .quiz-opt");
      opts.forEach(o => o.disabled = true);
      const fb = document.getElementById("quizFeedback");

      if (chosen === correct) {
        btn.classList.add("correct");
        fb.style.color = "#15803d";
        fb.textContent = "✅ " + feedbackText;
        completedSet.add(hitoId);
        updateProgress();
        renderTimeline();
      } else {
        btn.classList.add("wrong");
        opts[correct].classList.add("correct");
        fb.style.color = "#b91c1c";
        fb.textContent = "❌ Revisa la respuesta correcta: " + feedbackText;
      }
    }

    function updateProgress() {
      document.getElementById("progressPill").textContent = `🏅 Retos: ${completedSet.size} / 6`;
    }

    // VOZ FEMENINA EN ESPAÑOL (WEB SPEECH API)
    function getFemaleSpanishVoice() {
      const voices = window.speechSynthesis.getVoices();
      const esVoices = voices.filter(v => v.lang.toLowerCase().startsWith("es"));
      const preferred = esVoices.find(v => /sabina|helena|paulina|monica|laura|lucia|paloma|elena|google español/i.test(v.name));
      return preferred || esVoices[0] || null;
    }

    function speakText(text, onEnd) {
      if (!("speechSynthesis" in window)) return;
      window.speechSynthesis.cancel();
      const utter = new SpeechSynthesisUtterance(text);
      utter.lang = "es-ES";
      utter.rate = parseFloat(document.getElementById("speedSelect").value) || 1;
      utter.pitch = 1.08;
      const voice = getFemaleSpanishVoice();
      if (voice) utter.voice = voice;

      document.getElementById("btnStop").classList.add("active");
      utter.onend = () => {
        if (!tourActive) document.getElementById("btnStop").classList.remove("active");
        if (onEnd) onEnd();
      };
      window.speechSynthesis.speak(utter);
    }

    function clearSpeakingHighlights() {
      document.querySelectorAll(".hito-card.speaking").forEach(el => el.classList.remove("speaking"));
    }

    function speakHito(tramoId, hitoId, onEnd) {
      const tramo = TRAMOS.find(t => t.id === tramoId);
      const h = tramo.hitos.find(item => item.id === hitoId);
      clearSpeakingHighlights();
      const card = document.getElementById(`card-${h.id}`);
      if (card) {
        card.classList.add("speaking");
        card.scrollIntoView({ behavior: "smooth", block: "center", inline: "center" });
      }
      const script = `${tramo.etiqueta}, ${tramo.titulo}. ${h.numero}: ${h.titulo}, ${h.fecha}. ${h.poderAdulto} ${h.huellaEscuela}`;
      speakText(script, () => {
        if (card) card.classList.remove("speaking");
        if (onEnd) onEnd();
      });
    }

    function stopSpeech() {
      tourActive = false;
      if ("speechSynthesis" in window) window.speechSynthesis.cancel();
      clearSpeakingHighlights();
      document.getElementById("btnStop").classList.remove("active");
    }

    // TOUR GUIADO COMPLETO
    document.getElementById("btnTour").addEventListener("click", () => {
      stopSpeech();
      tourActive = true;
      const queue = [];
      TRAMOS.forEach(t => t.hitos.forEach(h => queue.push({ tramoId: t.id, hitoId: h.id })));

      let index = 0;
      function next() {
        if (!tourActive) return;
        if (index < queue.length) {
          const item = queue[index++];
          speakHito(item.tramoId, item.hitoId, next);
        } else {
          tourActive = false;
          speakClosing();
        }
      }
      speakText("Bienvenida al recorrido sobre la evolución histórica de las concepciones de infancia, presentado por Karen Lizeth Hortua Cifuentes.", next);
    });

    function speakClosing() {
      const text = "Cierre crítico: La infancia es una construcción histórica, no solo biológica. Pasamos de la autoridad absoluta y el asistencialismo a reconocer a niñas y niños como sujetos plenos de derechos. Hoy, la escuela debe superar rezagos autoritarios y garantizar participación, equidad y protección integral.";
      speakText(text);
    }

    document.getElementById("btnSpeakClosing").addEventListener("click", speakClosing);
    document.getElementById("btnStop").addEventListener("click", stopSpeech);
    document.getElementById("btnReset").addEventListener("click", () => {
      stopSpeech();
      completedSet.clear();
      updateProgress();
      renderTimeline();
    });

    if ("speechSynthesis" in window) {
      window.speechSynthesis.onvoiceschanged = getFemaleSpanishVoice;
    }

    renderTimeline();
  </script>
</body>
</html>
