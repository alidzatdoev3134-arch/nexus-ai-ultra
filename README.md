```html
<!DOCTYPE html>
<html lang="ru" class="dark" data-device="desktop">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#090D1A" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <title>NEXUS AI ULTRA ✨ — Умная ИИ-студия</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    /* =========================================================================
       1. КРАСОЧНАЯ И КОМФОРТНАЯ ПАЛИТРА (ТЁМНАЯ ИНДИГО + СВЕЖАЯ СВЕТЛАЯ)
       ========================================================================= */
    :root {
      --bg: #090D1A;
      --surface: rgba(19, 26, 46, 0.86);
      --surface-solid: #131A2E;
      --surface-2: rgba(30, 41, 70, 0.72);
      --border: rgba(148, 163, 224, 0.16);
      --border-strong: rgba(148, 163, 224, 0.28);
      --text: #F8FAFC;
      --muted: #94A3B8;

      --emerald: #10B981;
      --blue: #3B82F6;
      --purple: #8B5CF6;
      --gold: #F59E0B;
      --pink: #EC4899;
      --danger: #EF4444;

      --grad-main: linear-gradient(135deg, #10B981 0%, #3B82F6 55%, #8B5CF6 100%);
      --grad-blue: linear-gradient(135deg, #3B82F6 0%, #6366F1 100%);
      --grad-gold: linear-gradient(135deg, #F59E0B 0%, #F97316 55%, #EC4899 100%);
      --grad-pink: linear-gradient(135deg, #EC4899 0%, #8B5CF6 100%);

      --radius: 18px;
      --radius-sm: 12px;
      --font: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
    }

    html.light {
      --bg: #F4F7FF;
      --surface: rgba(255, 255, 255, 0.92);
      --surface-solid: #FFFFFF;
      --surface-2: #EEF2FF;
      --border: rgba(59, 130, 246, 0.14);
      --border-strong: rgba(59, 130, 246, 0.26);
      --text: #0F172A;
      --muted: #64748B;
    }

    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: auto;
      min-height: 100%;
      background: var(--bg);
      color: var(--text);
      font-family: var(--font);
      font-size: 14px;
      line-height: 1.55;
      overflow-x: clip;
      overflow-y: auto;
      touch-action: pan-y;
      -webkit-overflow-scrolling: touch;
      -webkit-font-smoothing: antialiased;
    }

    /* Парящие мягкие фоновые блики (никогда не мешают кликам) */
    .bg-glows {
      position: fixed; inset: 0; overflow: hidden;
      pointer-events: none; z-index: 0;
    }
    .glow-orb {
      position: absolute; border-radius: 50%; filter: blur(90px); opacity: 0.22;
      animation: floatOrb 18s ease-in-out infinite alternate;
    }
    html.light .glow-orb { opacity: 0.14; }
    .glow-1 { width: 420px; height: 420px; background: #3B82F6; top: -120px; left: -80px; }
    .glow-2 { width: 380px; height: 380px; background: #8B5CF6; top: 35%; right: -120px; animation-delay: -5s; }
    .glow-3 { width: 340px; height: 340px; background: #10B981; bottom: -100px; left: 25%; animation-delay: -10s; }
    @keyframes floatOrb {
      0% { transform: translate(0, 0) scale(1); }
      100% { transform: translate(35px, -25px) scale(1.1); }
    }

    /* Конфетти-холст */
    #confettiCanvas {
      position: fixed; inset: 0; width: 100%; height: 100%;
      pointer-events: none; z-index: 9998;
    }

    .hp-trap { position: absolute; left: -9999px; width: 1px; height: 1px; opacity: 0; pointer-events: none; }
    .muted { color: var(--muted); }
    .grad-text {
      background: var(--grad-main); -webkit-background-clip: text; background-clip: text; color: transparent;
    }
    .gold-text {
      background: var(--grad-gold); -webkit-background-clip: text; background-clip: text; color: transparent;
    }

    /* =========================================================================
       2. DYNAMIC ISLAND (ЖИВОЙ ОСТРОВОК СТАТУСА СВЕРХУ)
       ========================================================================= */
    .island {
      position: fixed; top: 12px; left: 50%;
      transform: translateX(-50%) translateY(-20px) scale(0.92);
      z-index: 9999; pointer-events: none; opacity: 0;
      display: inline-flex; align-items: center; gap: 8px;
      padding: 9px 18px; border-radius: 999px;
      background: #0B1020; color: #F8FAFC;
      border: 1px solid rgba(139, 92, 246, 0.45);
      box-shadow: 0 14px 36px rgba(0, 0, 0, 0.5), 0 0 20px rgba(59, 130, 246, 0.25);
      font-size: 13px; font-weight: 600; white-space: nowrap;
      transition: transform 0.28s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.22s ease;
    }
    .island.show { opacity: 1; transform: translateX(-50%) translateY(0) scale(1); }
    .island-dot {
      width: 8px; height: 8px; border-radius: 50%;
      background: var(--emerald); box-shadow: 0 0 10px var(--emerald);
      animation: pulseDot 1.2s infinite;
    }
    @keyframes pulseDot { 0%,100% { transform: scale(1); opacity: 1; } 50% { transform: scale(1.4); opacity: 0.6; } }

    /* =========================================================================
       3. УМНАЯ АДАПТАЦИЯ ПОД ПК И ТЕЛЕФОН (DeviceEngine)
       ========================================================================= */
    .app-shell { position: relative; z-index: 2; display: flex; min-height: 100vh; width: 100%; }

    /* Боковая панель для ПК */
    .sidebar {
      position: fixed; top: 0; left: 0; bottom: 0; width: 256px;
      background: var(--surface); backdrop-filter: blur(18px); -webkit-backdrop-filter: blur(18px);
      border-right: 1px solid var(--border);
      display: flex; flex-direction: column; padding: 18px 14px; z-index: 40;
    }
    .brand {
      display: inline-flex; align-items: center; gap: 10px;
      background: none; border: none; cursor: pointer; padding: 4px 6px;
      color: var(--text); font-family: inherit; font-weight: 800; font-size: 16px; letter-spacing: -0.02em;
    }
    .brand-icon {
      width: 32px; height: 32px; border-radius: 10px;
      background: var(--grad-main); color: #fff;
      display: inline-flex; align-items: center; justify-content: center;
      font-size: 16px; box-shadow: 0 6px 16px rgba(59, 130, 246, 0.35);
    }
    .side-nav { margin-top: 18px; flex: 1; display: flex; flex-direction: column; gap: 6px; }
    .side-item {
      width: 100%; display: flex; align-items: center; gap: 11px;
      padding: 11px 14px; border-radius: 14px;
      border: 1px solid transparent; background: transparent;
      color: var(--muted); font-family: inherit; font-size: 14px; font-weight: 600;
      cursor: pointer; transition: all 0.18s ease;
    }
    .side-item:hover { background: var(--surface-2); color: var(--text); transform: translateX(3px); }
    .side-item.active {
      background: linear-gradient(135deg, rgba(16, 185, 129, 0.18), rgba(59, 130, 246, 0.18));
      color: var(--text); border-color: rgba(59, 130, 246, 0.35);
      box-shadow: 0 4px 16px rgba(59, 130, 246, 0.12);
    }
    .side-footer {
      border-top: 1px solid var(--border); padding-top: 14px;
      display: flex; flex-direction: column; gap: 10px;
    }
    .balance-pill {
      display: flex; align-items: center; justify-content: space-between;
      padding: 10px 14px; border-radius: 14px; cursor: pointer;
      background: linear-gradient(135deg, rgba(245, 158, 11, 0.16), rgba(236, 72, 153, 0.12));
      border: 1px solid rgba(245, 158, 11, 0.35);
    }

    /* Мобильная шапка и нижнее меню */
    .mob-header {
      display: none; position: sticky; top: 0; z-index: 40;
      height: 58px; padding: 0 12px;
      background: var(--surface); backdrop-filter: blur(18px); -webkit-backdrop-filter: blur(18px);
      border-bottom: 1px solid var(--border);
      align-items: center; justify-content: space-between; gap: 8px;
    }
    .mob-nav {
      display: none; position: fixed; bottom: 0; left: 0; right: 0; z-index: 50;
      background: var(--surface); backdrop-filter: blur(20px); -webkit-backdrop-filter: blur(20px);
      border-top: 1px solid var(--border);
      padding: 6px 6px calc(6px + env(safe-area-inset-bottom, 0px));
    }
    .mob-nav-grid { display: grid; grid-template-columns: repeat(5, 1fr); gap: 4px; max-width: 560px; margin: 0 auto; }
    .mob-btn {
      display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 2px;
      padding: 6px 2px; border: none; border-radius: 12px; background: transparent;
      color: var(--muted); font-family: inherit; font-size: 11px; font-weight: 600; cursor: pointer;
      transition: transform 0.15s ease, background 0.15s ease;
    }
    .mob-btn .em { font-size: 18px; line-height: 1.1; }
    .mob-btn.active {
      color: var(--text);
      background: linear-gradient(135deg, rgba(16, 185, 129, 0.2), rgba(59, 130, 246, 0.2));
    }
    .mob-btn:active { transform: scale(0.92); }

    /* Выдвижное меню на телефоне */
    .drawer-bg {
      position: fixed; inset: 0; z-index: 90; background: rgba(5, 8, 18, 0.65); backdrop-filter: blur(5px);
      display: none; pointer-events: none;
    }
    .drawer-bg.open { display: block; pointer-events: auto; }
    .drawer {
      position: fixed; top: 0; left: 0; bottom: 0; width: 280px; max-width: 82vw; z-index: 95;
      background: var(--surface-solid); border-right: 1px solid var(--border-strong);
      padding: 18px 14px; display: flex; flex-direction: column; gap: 12px;
      transform: translateX(-105%); transition: transform 0.24s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .drawer.open { transform: translateX(0); }

    /* Рабочая область */
    .main-area {
      flex: 1; min-width: 0; margin-left: 256px;
      display: flex; flex-direction: column; min-height: 100vh;
    }
    .content-wrap {
      width: 100%; max-width: 1120px; margin: 0 auto;
      padding: 24px 24px 36px; flex: 1; display: flex; flex-direction: column; gap: 20px;
    }

    /* Автоматический + ручной режим ПК / Телефон */
    html[data-device="mobile"] .sidebar { display: none; }
    html[data-device="mobile"] .mob-header { display: flex; }
    html[data-device="mobile"] .mob-nav { display: block; }
    html[data-device="mobile"] .main-area { margin-left: 0; padding-bottom: 78px; }
    html[data-device="mobile"] .content-wrap { padding: 14px 12px 24px; }
    html[data-device="mobile"] .split-2 { grid-template-columns: 1fr; }

    /* =========================================================================
       4. КНОПКИ В СТИЛЕ APPLE, КАРТОЧКИ, ПОЛЯ ВВОДА
       ========================================================================= */
    .btn {
      display: inline-flex; align-items: center; justify-content: center; gap: 7px;
      height: 40px; padding: 0 18px; border-radius: 999px;
      border: 1px solid var(--border-strong);
      background: var(--surface-2); color: var(--text);
      font-family: inherit; font-size: 13.5px; font-weight: 600; cursor: pointer;
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.16), 0 4px 12px rgba(0, 0, 0, 0.14);
      transition: transform 0.18s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.18s ease, filter 0.15s ease;
      user-select: none;
    }
    .btn:hover:not(:disabled) { transform: scale(1.03); filter: brightness(1.08); }
    .btn:active:not(:disabled) { transform: scale(0.95); }
    .btn:disabled { opacity: 0.45; cursor: not-allowed; }

    .btn-primary {
      background: var(--grad-main); color: #fff; border: none;
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.35), 0 8px 22px rgba(16, 185, 129, 0.28);
    }
    .btn-blue {
      background: var(--grad-blue); color: #fff; border: none;
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.3), 0 8px 20px rgba(59, 130, 246, 0.3);
    }
    .btn-gold {
      background: var(--grad-gold); color: #fff; border: none;
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.38), 0 8px 22px rgba(245, 158, 11, 0.3);
    }
    .btn-pink {
      background: var(--grad-pink); color: #fff; border: none;
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.32), 0 8px 20px rgba(236, 72, 153, 0.28);
    }
    .btn-danger { background: rgba(239, 68, 68, 0.15); color: #FCA5A5; border-color: rgba(239, 68, 68, 0.35); }
    html.light .btn-danger { color: #DC2626; }
    .btn-sm { height: 33px; padding: 0 13px; font-size: 12.5px; }
    .btn-icon { width: 40px; padding: 0; }
    .btn-icon.btn-sm { width: 33px; }

    .card {
      background: var(--surface); backdrop-filter: blur(14px); -webkit-backdrop-filter: blur(14px);
      border: 1px solid var(--border); border-radius: var(--radius); padding: 20px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.16);
    }
    .card-soft {
      background: var(--surface-2); border: 1px solid var(--border);
      border-radius: var(--radius-sm); padding: 14px;
    }
    .badge {
      display: inline-flex; align-items: center; gap: 4px;
      padding: 4px 10px; border-radius: 999px; font-size: 11.5px; font-weight: 700;
      background: var(--surface-2); border: 1px solid var(--border); color: var(--text);
    }
    .badge-green { background: rgba(16, 185, 129, 0.18); color: #34D399; border-color: rgba(16, 185, 129, 0.4); }
    html.light .badge-green { color: #059669; }
    .badge-gold { background: rgba(245, 158, 11, 0.2); color: #FBBF24; border-color: rgba(245, 158, 11, 0.45); }
    html.light .badge-gold { color: #B45309; }
    .badge-pink { background: rgba(236, 72, 153, 0.2); color: #F472B6; border-color: rgba(236, 72, 153, 0.45); }
    html.light .badge-pink { color: #BE185D; }

    .field {
      width: 100%; background: rgba(9, 13, 26, 0.55); color: var(--text);
      border: 1px solid var(--border-strong); border-radius: var(--radius-sm);
      padding: 11px 14px; font-family: inherit; font-size: 14px; outline: none;
      transition: border-color 0.18s ease, box-shadow 0.18s ease;
    }
    html.light .field { background: #FFFFFF; }
    .field:focus { border-color: var(--blue); box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.18); }
    textarea.field { resize: vertical; min-height: 86px; }

    .stack { display: flex; flex-direction: column; gap: 14px; }
    .row { display: flex; align-items: center; gap: 10px; flex-wrap: wrap; }
    .row-between { display: flex; align-items: center; justify-content: space-between; gap: 10px; flex-wrap: wrap; }
    .scroll-x { display: flex; gap: 8px; overflow-x: auto; padding-bottom: 4px; touch-action: pan-x pan-y; }
    .scroll-x::-webkit-scrollbar { height: 4px; }
    .scroll-x::-webkit-scrollbar-thumb { background: var(--border-strong); border-radius: 99px; }

    .title-lg { font-size: 26px; font-weight: 800; letter-spacing: -0.025em; margin: 0; }
    .title-md { font-size: 18px; font-weight: 700; letter-spacing: -0.015em; margin: 0; }
    .title-sm { font-size: 14.5px; font-weight: 700; margin: 0; }

    /* =========================================================================
       5. СЕКЦИИ, СЕТКИ, ЧАТ, МЕДИА И ПЕРЕКЛЮЧАТЕЛИ
       ========================================================================= */
    .section { display: none; }
    .section.active { display: flex; flex-direction: column; gap: 18px; animation: popIn 0.22s ease; }
    @keyframes popIn { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: translateY(0); } }

    .split-2 { display: grid; grid-template-columns: minmax(0, 1.05fr) minmax(0, 1fr); gap: 18px; align-items: start; }
    .grid-2 { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; }
    .grid-3 { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 14px; }
    @media (max-width: 720px) { .grid-2, .grid-3 { grid-template-columns: 1fr; } }

    /* Красочные стартовые карточки чата */
    .starter-card {
      text-align: left; cursor: pointer; padding: 16px; border-radius: 16px;
      border: 1px solid var(--border); background: var(--surface); color: var(--text);
      font-family: inherit; display: flex; flex-direction: column; gap: 6px;
      transition: transform 0.18s ease, border-color 0.18s ease, box-shadow 0.18s ease;
    }
    .starter-card:hover { transform: translateY(-3px); border-color: var(--blue); box-shadow: 0 12px 24px rgba(59, 130, 246, 0.18); }
    .starter-1 { border-top: 3px solid var(--emerald); }
    .starter-2 { border-top: 3px solid var(--gold); }
    .starter-3 { border-top: 3px solid var(--blue); }
    .starter-4 { border-top: 3px solid var(--pink); }

    /* Чипсы ролей и идей */
    .chip {
      display: inline-flex; align-items: center; gap: 6px; white-space: nowrap;
      padding: 7px 14px; border-radius: 999px; border: 1px solid var(--border-strong);
      background: var(--surface-2); color: var(--text); font-family: inherit;
      font-size: 12.5px; font-weight: 600; cursor: pointer; transition: all 0.15s ease;
    }
    .chip:hover { border-color: var(--blue); transform: translateY(-1px); }
    .chip.active { background: var(--grad-blue); color: #fff; border-color: transparent; }

    /* Чат */
    .chat-box {
      display: flex; flex-direction: column; gap: 14px;
      min-height: 320px; max-height: 56vh; overflow-y: auto; padding: 4px 2px;
    }
    .msg { max-width: 88%; padding: 13px 16px; border-radius: 18px; font-size: 14px; word-break: break-word; }
    .msg-user {
      align-self: flex-end; background: var(--grad-blue); color: #fff;
      border-bottom-right-radius: 5px; box-shadow: 0 6px 18px rgba(59, 130, 246, 0.25);
    }
    .msg-ai {
      align-self: flex-start; background: var(--surface); border: 1px solid var(--border-strong);
      border-bottom-left-radius: 5px;
    }
    .msg-acts { display: flex; gap: 6px; flex-wrap: wrap; margin-top: 10px; padding-top: 8px; border-top: 1px solid var(--border); }
    .code-block {
      background: #060913; color: #E2E8F0; border: 1px solid var(--border);
      border-radius: 10px; padding: 12px; margin: 8px 0; overflow-x: auto;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace; font-size: 12.5px;
    }
    .composer {
      display: flex; align-items: flex-end; gap: 6px; padding: 8px 10px;
      background: var(--surface); border: 1px solid var(--border-strong); border-radius: 24px;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.18);
    }
    .composer textarea {
      flex: 1; background: transparent; border: none; color: var(--text);
      font-family: inherit; font-size: 14px; resize: none;
      min-height: 36px; max-height: 130px; padding: 7px 6px; outline: none;
    }

    /* Медиа и скелетон */
    .media-box {
      width: 100%; min-height: 250px; border-radius: var(--radius);
      background: rgba(6, 9, 19, 0.5); border: 1.5px dashed var(--border-strong);
      display: flex; align-items: center; justify-content: center; overflow: hidden;
    }
    .media-box img, .media-box video { width: 100%; max-height: 440px; object-fit: contain; display: block; background: #000; }
    .skeleton {
      width: 100%; height: 240px; border-radius: var(--radius-sm);
      background: linear-gradient(90deg, rgba(59,130,246,0.12) 25%, rgba(139,92,246,0.28) 50%, rgba(16,185,129,0.12) 75%);
      background-size: 200% 100%; animation: shimmer 1.2s infinite;
    }
    @keyframes shimmer { 0% { background-position: 200% 0; } 100% { background-position: -200% 0; } }

    /* Переключатель */
    .switch-row {
      display: flex; align-items: center; justify-content: space-between; gap: 12px;
      padding: 12px 14px; border-radius: var(--radius-sm);
      background: var(--surface-2); border: 1px solid var(--border);
    }
    .switch { position: relative; width: 44px; height: 24px; flex-shrink: 0; }
    .switch input { opacity: 0; width: 0; height: 0; }
    .slider { position: absolute; inset: 0; border-radius: 999px; background: var(--border-strong); cursor: pointer; transition: 0.2s; }
    .slider::before {
      content: ''; position: absolute; width: 18px; height: 18px; left: 3px; top: 3px;
      border-radius: 50%; background: #fff; transition: 0.2s;
    }
    .switch input:checked + .slider { background: var(--grad-gold); }
    .switch input:checked + .slider::before { transform: translateX(20px); }

    .step-badge {
      width: 30px; height: 30px; border-radius: 10px;
      background: var(--grad-blue); color: #fff;
      display: inline-flex; align-items: center; justify-content: center; font-weight: 800; flex-shrink: 0;
    }
    .chk-item {
      display: flex; align-items: center; gap: 10px; padding: 10px 14px;
      border-radius: var(--radius-sm); background: var(--surface-2); border: 1px solid var(--border);
      cursor: pointer; font-size: 13.5px;
    }
    .chk-item.done { opacity: 0.6; text-decoration: line-through; }

    /* Модальные окна */
    .modal-bg {
      position: fixed; inset: 0; z-index: 100;
      background: rgba(5, 8, 18, 0.74); backdrop-filter: blur(8px);
      display: none; pointer-events: none;
      align-items: center; justify-content: center; padding: 14px;
    }
    .modal-bg.open { display: flex; pointer-events: auto; }
    .modal-box {
      width: 100%; max-width: 440px; max-height: 88vh; overflow-y: auto;
      background: var(--surface-solid); border: 1px solid var(--border-strong);
      border-radius: 22px; padding: 22px;
      display: flex; flex-direction: column; gap: 14px;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.55);
    }
    .modal-box.wide { max-width: 800px; }

    /* Подвал */
    .footer {
      margin-top: auto; padding: 18px 24px; border-top: 1px solid var(--border);
      display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 10px;
      font-size: 12px; color: var(--muted);
    }
    .link-btn { background: none; border: none; padding: 0; color: var(--muted); font-size: 12px; cursor: pointer; text-decoration: underline; }
    .link-btn:hover { color: var(--text); }
  </style>
</head>
<body>
  <div class="bg-glows" aria-hidden="true">
    <div class="glow-orb glow-1"></div>
    <div class="glow-orb glow-2"></div>
    <div class="glow-orb glow-3"></div>
  </div>
  <canvas id="confettiCanvas"></canvas>
  <input type="text" id="hpTrap" class="hp-trap" autocomplete="off" tabindex="-1" aria-hidden="true" />
  <div id="island" class="island" role="status" aria-live="polite"><span class="island-dot"></span><span id="islandTxt">Готово ✨</span></div>

  <div class="app-shell">
    <!-- БОКОВАЯ ПАНЕЛЬ (КОМПЬЮТЕР) -->
    <aside class="sidebar">
      <button type="button" class="brand" data-act="tab" data-val="chat">
        <span class="brand-icon">✨</span>
        <span>NEXUS <span class="grad-text">ULTRA</span></span>
      </button>

      <nav class="side-nav">
        <button type="button" class="side-item active" data-act="tab" data-val="chat" id="side-chat">💬 Чат с ИИ</button>
        <button type="button" class="side-item" data-act="tab" data-val="images" id="side-images">🎨 Картинки</button>
        <button type="button" class="side-item" data-act="tab" data-val="video" id="side-video">🎬 Видео-студия</button>
        <button type="button" class="side-item" data-act="tab" data-val="gallery" id="side-gallery">🖼️ Мои работы</button>
        <button type="button" class="side-item" data-act="tab" data-val="pricing" id="side-pricing">💎 Тарифы и бонусы</button>
      </nav>

      <div class="side-footer">
        <div class="balance-pill" data-act="tab" data-val="pricing">
          <span style="font-size:13px;font-weight:600;">🎁 Баланс</span>
          <strong style="font-size:14px;">✨ <span id="sideCredits">25</span></strong>
        </div>
        <button type="button" id="sideAuthBtn" class="btn btn-primary btn-sm" style="width:100%;" data-act="open-auth">🚀 Войти</button>
        <div class="row" style="justify-content:space-between;">
          <button type="button" class="btn btn-sm" style="flex:1;" data-act="toggle-theme" id="sideThemeBtn">☀️ Тема</button>
          <button type="button" class="btn btn-sm" style="flex:1;" data-act="toggle-device" id="sideDevBtn">💻 ПК</button>
        </div>
      </div>
    </aside>

    <!-- ВЫДВИЖНОЕ МЕНЮ (ТЕЛЕФОН) -->
    <div id="drawerBg" class="drawer-bg" data-act="close-drawer"></div>
    <div id="drawer" class="drawer">
      <div class="row-between">
        <span class="brand"><span class="brand-icon">✨</span> NEXUS ULTRA</span>
        <button type="button" class="btn btn-icon btn-sm" data-act="close-drawer">✕</button>
      </div>
      <div class="stack" style="gap:8px;flex:1;">
        <button type="button" class="btn" style="justify-content:flex-start;" data-act="tab" data-val="chat">💬 Чат с ИИ</button>
        <button type="button" class="btn" style="justify-content:flex-start;" data-act="tab" data-val="images">🎨 Картинки</button>
        <button type="button" class="btn" style="justify-content:flex-start;" data-act="tab" data-val="video">🎬 Видео-студия</button>
        <button type="button" class="btn" style="justify-content:flex-start;" data-act="tab" data-val="gallery">🖼️ Мои работы</button>
        <button type="button" class="btn" style="justify-content:flex-start;" data-act="tab" data-val="pricing">💎 Тарифы и бонусы</button>
        <button type="button" class="btn" style="justify-content:flex-start;" data-act="open-modal" data-val="searchModal">🔍 Быстрый поиск (⌘K)</button>
      </div>
      <div class="stack" style="gap:8px;border-top:1px solid var(--border);padding-top:12px;">
        <button type="button" class="btn btn-sm" data-act="toggle-theme">☀️ Сменить тему</button>
        <button type="button" class="btn btn-sm" data-act="toggle-device" id="mobDevBtn">📱 Вид: Телефон</button>
      </div>
    </div>

    <!-- ОСНОВНАЯ ОБЛАСТЬ -->
    <div class="main-area">
      <!-- МОБИЛЬНАЯ ШАПКА -->
      <header class="mob-header">
        <div class="row" style="gap:8px;flex-wrap:nowrap;">
          <button type="button" class="btn btn-icon btn-sm" data-act="open-drawer">☰</button>
          <button type="button" class="brand" style="padding:0;" data-act="tab" data-val="chat">
            <span class="brand-icon" style="width:28px;height:28px;font-size:14px;">✨</span>
            <span>NEXUS</span>
          </button>
        </div>
        <div class="row" style="gap:6px;flex-wrap:nowrap;">
          <button type="button" class="btn btn-sm" data-act="tab" data-val="pricing">✨ <span id="mobCredits">25</span></button>
          <button type="button" id="mobAuthBtn" class="btn btn-primary btn-sm" data-act="open-auth">Войти</button>
        </div>
      </header>

      <main class="content-wrap">
        <!-- ===============================================================
             1. 💬 ЧАТ С ИИ
             =============================================================== -->
        <section id="sec-chat" class="section active">
          <div class="row-between">
            <div class="row" style="gap:8px;">
              <select id="chatModel" class="field" style="width:auto;min-width:210px;padding:8px 12px;font-size:13px;"></select>
              <button type="button" class="btn btn-gold btn-sm" data-act="open-modal" data-val="compareModal">⚔️ Сравнить FREE и ULTRA</button>
            </div>
            <div class="row" style="gap:8px;">
              <button type="button" class="btn btn-sm" data-act="open-modal" data-val="historyModal">🗂️ История</button>
              <button type="button" class="btn btn-sm" data-act="new-chat">➕ Новый чат</button>
            </div>
          </div>

          <!-- Полоса помощников-ролей -->
          <div id="rolesBar" class="scroll-x"></div>

          <!-- Приветственный экран -->
          <div id="chatEmpty" class="stack" style="padding:18px 0 8px;">
            <div style="text-align:center;" class="stack">
              <h1 class="title-lg">Привет! Чем помочь сегодня? ✨</h1>
              <p class="muted" style="margin:0;">Выберите готовую идею или просто напишите свой вопрос ниже 👇</p>
            </div>
            <div class="grid-2" style="margin-top:6px;">
              <button type="button" class="starter-card starter-1" data-act="starter" data-val="text">
                <strong>✍️ Напиши текст или пост</strong>
                <span class="muted" style="font-size:12.5px;">Красивый пост для Telegram, письмо или сценарий</span>
              </button>
              <button type="button" class="starter-card starter-2" data-act="starter" data-val="idea">
                <strong>💡 Придумай идею</strong>
                <span class="muted" style="font-size:12.5px;">10 ярких идей для видео, бизнеса или подарка</span>
              </button>
              <button type="button" class="starter-card starter-3" data-act="starter" data-val="code">
                <strong>💻 Помоги с кодом</strong>
                <span class="muted" style="font-size:12.5px;">Написать скрипт, сайт или найти ошибку</span>
              </button>
              <button type="button" class="starter-card starter-4" data-act="pick-file">
                <strong>📷 Разбери фото или файл</strong>
                <span class="muted" style="font-size:12.5px;">Анализ картинки, PDF-документа, таблицы или кода</span>
              </button>
            </div>
          </div>

          <!-- Лента сообщений -->
          <div id="chatMessages" class="chat-box" style="display:none;"></div>

          <!-- Индикатор файла -->
          <div id="attachBar" class="card-soft row-between" style="display:none;padding:8px 12px;">
            <span id="attachName" style="font-size:13px;font-weight:600;">📎 Файл прикреплён</span>
            <button type="button" class="btn btn-sm btn-danger" data-act="clear-attach">Убрать</button>
          </div>

          <!-- Строка ввода -->
          <div class="composer">
            <button type="button" class="btn btn-icon btn-sm" data-act="pick-photo" title="Прикрепить фото (AI Vision)">📷</button>
            <button type="button" class="btn btn-icon btn-sm" data-act="pick-file" title="Прикрепить файл / PDF / TXT">📎</button>
            <button type="button" class="btn btn-icon btn-sm" id="btnVoice" data-act="voice-input" title="Голосовой ввод">🎙️</button>
            <button type="button" class="btn btn-icon btn-sm" data-act="enhance-chat" title="Улучшить запрос">✨</button>
            <textarea id="chatInput" rows="1" placeholder="Напишите сообщение..."></textarea>
            <button type="button" class="btn btn-primary btn-icon" data-act="send-chat" title="Отправить">🚀</button>
          </div>
          <input type="file" id="photoInput" accept="image/*" style="display:none;" />
          <input type="file" id="fileInput" accept="image/*,.txt,.csv,.json,.js,.html,.css,.py,.md,.pdf" style="display:none;" />
        </section>

        <!-- ===============================================================
             2. 🎨 КАРТИНКИ
             =============================================================== -->
        <section id="sec-images" class="section">
          <div class="split-2">
            <div class="card stack">
              <div class="row-between">
                <h1 class="title-md">🎨 Генератор картинок</h1>
                <span id="imgLimitBadge" class="badge badge-green">🆓 FREE: 0 / 1</span>
              </div>

              <!-- Готовые яркие идеи -->
              <div class="scroll-x">
                <button type="button" class="chip" data-act="img-idea" data-val="Футуристичный спорткар в ночном Токио, неоновый свет, отражения на мокром асфальте">🚗 Спорткар в Токио</button>
                <button type="button" class="chip" data-act="img-idea" data-val="Милый пушистый кот-космонавт в скафандре на фоне яркой галактики, 3D мультфильм">🐱 Кот-космонавт</button>
                <button type="button" class="chip" data-act="img-idea" data-val="Сказочный фэнтези замок на парящем острове, золотой закат, водопады">🏰 Фэнтези замок</button>
                <button type="button" class="chip" data-act="img-idea" data-val="Студийное рекламное фото стильных беспроводных наушников на мраморе, мягкий свет">📸 Фото товара</button>
              </div>

              <textarea id="imgPrompt" class="field" maxlength="2000" placeholder="Опишите картинку на русском — мы сами переведём для лучшего качества!">Футуристичный спорткар в ночном Токио, неоновый свет, 8K</textarea>

              <div class="row-between">
                <div class="row" style="gap:8px;">
                  <button type="button" class="btn btn-sm" data-act="enhance-img">✨ Улучшить описание</button>
                  <button type="button" class="btn btn-sm" data-act="pick-ref">📎 Референс (<span id="refCount">0</span>)</button>
                </div>
                <span id="imgCounter" class="muted" style="font-size:12px;">0 / 2000</span>
              </div>
              <input type="file" id="refInput" accept="image/*" style="display:none;" />

              <div class="grid-2">
                <select id="imgModel" class="field">
                  <option value="flux">⚡ Flux Быстрый (FREE)</option>
                  <option value="flux-hd">🎨 Flux HD — Без ограничений (ULTRA)</option>
                  <option value="flux-realism">📸 Flux Реализм — Без ограничений (ULTRA)</option>
                  <option value="flux-anime">✨ Аниме и Арт — Без ограничений (ULTRA)</option>
                </select>
                <select id="imgRatio" class="field">
                  <option value="1:1">🟦 Квадрат 1:1</option>
                  <option value="9:16">📱 Вертикальная 9:16</option>
                  <option value="16:9">🖥️ Широкая 16:9</option>
                </select>
              </div>

              <div class="switch-row">
                <div>
                  <strong style="font-size:13.5px;">🔓 Режим без ограничений</strong>
                  <div class="muted" style="font-size:11.5px;">Максимум свободы и безлимит в 👑 ULTRA</div>
                </div>
                <label class="switch"><input type="checkbox" id="chkUnlimited" /><span class="slider"></span></label>
              </div>

              <button type="button" id="btnGenImg" class="btn btn-primary" style="width:100%;" data-act="gen-img">✨ Создать картинку</button>

              <div id="imgUpgradeBox" class="card-soft stack" style="display:none;border-color:rgba(245,158,11,0.45);">
                <strong>🎁 Бесплатная проба использована (1 / 1)</strong>
                <span class="muted" style="font-size:13px;">Откройте ⚡ PRO (-49%) или 👑 ULTRA (-50%), чтобы создавать картинки без лимита в HD!</span>
                <button type="button" class="btn btn-gold btn-sm" style="align-self:flex-start;" data-act="tab" data-val="pricing">💎 Открыть тарифы</button>
              </div>
            </div>

            <div class="card stack">
              <div class="row-between">
                <h2 class="title-sm">🖼️ Результат</h2>
                <div class="row" style="gap:6px;">
                  <button type="button" class="btn btn-sm" data-act="dl-img">💾 Скачать PNG</button>
                  <button type="button" class="btn btn-pink btn-sm" data-act="open-cover">🖌️ Обложка</button>
                  <button type="button" class="btn btn-sm" data-act="share-img">📤 Поделиться</button>
                </div>
              </div>
              <div id="imgStage" class="media-box">
                <span class="muted" style="font-size:13px;padding:16px;text-align:center;">✨ Готовая картинка без водяных знаков появится здесь</span>
              </div>
            </div>
          </div>
        </section>

        <!-- ===============================================================
             3. 🎬 ВИДЕО-СТУДИЯ (3 ПРОСТЫХ ШАГА)
             =============================================================== -->
        <section id="sec-video" class="section">
          <div class="row-between">
            <h1 class="title-md">🎬 Видео-студия — подготовка к выкладке</h1>
            <span class="badge badge-pink">YouTube · Shorts · Reels · TikTok · VK</span>
          </div>

          <div class="split-2">
            <!-- Шаг 1 -->
            <div class="card stack">
              <div class="row">
                <span class="step-badge">1</span>
                <h2 class="title-sm">📤 Загрузите ролик и сделайте стоп-кадр</h2>
              </div>
              <div class="row">
                <button type="button" class="btn btn-primary btn-sm" data-act="pick-video">📂 Выбрать видео</button>
                <button type="button" id="btnGrabFrame" class="btn btn-gold btn-sm" data-act="grab-frame" disabled>📸 Сделать стоп-кадр</button>
                <span id="vidMetaTxt" class="badge" style="display:none;"></span>
              </div>
              <input type="file" id="videoInput" accept="video/*" style="display:none;" />
              <div id="videoStage" class="media-box" style="min-height:200px;">
                <span class="muted" style="font-size:13px;padding:16px;text-align:center;">🎬 Выберите видеофайл — мы определим формат и поможем сделать яркую обложку</span>
              </div>
              <div id="frameBox" class="card-soft stack" style="display:none;">
                <div class="row-between">
                  <strong style="font-size:13px;">📸 Стоп-кадр готов!</strong>
                  <div class="row" style="gap:6px;">
                    <button type="button" class="btn btn-sm" data-act="dl-frame">💾 PNG</button>
                    <button type="button" class="btn btn-pink btn-sm" data-act="frame-to-cover">🖌️ В редактор обложки</button>
                  </div>
                </div>
                <img id="frameImg" alt="Стоп-кадр" style="width:100%;max-height:190px;object-fit:contain;border-radius:10px;background:#000;" />
              </div>
            </div>

            <!-- Шаг 2 и 3 -->
            <div class="stack">
              <div class="card stack">
                <div class="row">
                  <span class="step-badge" style="background:var(--grad-pink);">2</span>
                  <h2 class="title-sm">✨ Упаковка видео с ИИ</h2>
                </div>
                <div class="grid-2">
                  <select id="vidPlatform" class="field">
                    <option value="YouTube">🔴 YouTube</option>
                    <option value="Shorts">⚡ YouTube Shorts</option>
                    <option value="Reels">📸 Instagram Reels</option>
                    <option value="TikTok">🎵 TikTok</option>
                    <option value="VK Клипы">💙 VK Клипы</option>
                  </select>
                  <input id="vidTopic" type="text" class="field" placeholder="О чём видео? Например: обзор новой игры" />
                </div>
                <button type="button" id="btnGenPack" class="btn btn-primary" data-act="gen-video-pack">🚀 Сгенерировать заголовки, описание и теги</button>

                <div id="vidPackBox" class="stack" style="display:none;">
                  <button type="button" class="btn btn-gold btn-sm" style="align-self:flex-start;" data-act="dl-pack-txt">⬇️ Скачать всё файлом (.txt)</button>
                  <div class="card-soft stack" style="gap:6px;">
                    <div class="row-between"><strong>🔥 5 цепляющих заголовков</strong><button type="button" class="btn btn-sm" data-act="copy-pack" data-val="titles">📋 Копировать</button></div>
                    <div id="vpTitles" style="font-size:13px;white-space:pre-wrap;"></div>
                  </div>
                  <div class="card-soft stack" style="gap:6px;">
                    <div class="row-between"><strong>⚡ Хук на первые 3 секунды</strong><button type="button" class="btn btn-sm" data-act="copy-pack" data-val="hook">📋 Копировать</button></div>
                    <div id="vpHook" style="font-size:13px;white-space:pre-wrap;"></div>
                  </div>
                  <div class="card-soft stack" style="gap:6px;">
                    <div class="row-between"><strong>📝 Описание с таймкодами</strong><button type="button" class="btn btn-sm" data-act="copy-pack" data-val="desc">📋 Копировать</button></div>
                    <div id="vpDesc" style="font-size:13px;white-space:pre-wrap;"></div>
                  </div>
                  <div class="card-soft stack" style="gap:6px;">
                    <div class="row-between"><strong>#️⃣ Хештеги</strong><button type="button" class="btn btn-sm" data-act="copy-pack" data-val="tags">📋 Копировать</button></div>
                    <div id="vpTags" style="font-size:13px;white-space:pre-wrap;"></div>
                  </div>
                </div>
              </div>

              <div class="card stack">
                <div class="row">
                  <span class="step-badge" style="background:var(--grad-main);">3</span>
                  <h2 class="title-sm">✅ Чек-лист и выкладка</h2>
                </div>
                <div id="vidChecklist" class="stack" style="gap:8px;"></div>
                <div class="row">
                  <a href="https://studio.youtube.com" target="_blank" rel="noopener noreferrer" class="btn btn-sm" style="text-decoration:none;">🔴 YouTube Studio</a>
                  <a href="https://www.tiktok.com/upload" target="_blank" rel="noopener noreferrer" class="btn btn-sm" style="text-decoration:none;">🎵 TikTok</a>
                  <a href="https://vk.com/video" target="_blank" rel="noopener noreferrer" class="btn btn-sm" style="text-decoration:none;">💙 VK Видео</a>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- ===============================================================
             4. 🖼️ МОИ РАБОТЫ
             =============================================================== -->
        <section id="sec-gallery" class="section">
          <div class="row-between">
            <h1 class="title-md">🖼️ Мои работы</h1>
            <button type="button" class="btn btn-sm btn-danger" data-act="clear-gallery">🧹 Очистить всё</button>
          </div>
          <div id="galleryGrid" class="grid-3"></div>
        </section>

        <!-- ===============================================================
             5. 💎 ТАРИФЫ И БОНУСЫ
             =============================================================== -->
        <section id="sec-pricing" class="section">
          <div style="text-align:center;" class="stack">
            <h1 class="title-lg">💎 Выберите свой тариф</h1>
            <p class="muted" style="margin:0;">Мгновенная активация и понятные условия без скрытых платежей ✨</p>
          </div>

          <div class="grid-3">
            <!-- FREE -->
            <div class="card stack">
              <div class="row-between"><h2 class="title-md">🆓 FREE</h2><span class="badge">Старт</span></div>
              <div style="font-size:28px;font-weight:800;">0 ₽</div>
              <div class="stack" style="gap:6px;font-size:13px;">
                <div>✅ 25 ✨ кредитов при старте</div>
                <div>✅ 3 базовые модели чата</div>
                <div>✅ 1 бесплатная картинка для пробы</div>
                <div>✅ Видео-студия</div>
                <div class="muted">❌ Безлимит HD-картинок</div>
                <div class="muted">❌ 🔓 Режим без ограничений</div>
              </div>
              <button type="button" class="btn" style="margin-top:auto;" data-act="buy-plan" data-val="FREE">Активен сейчас</button>
            </div>

            <!-- PRO -->
            <div class="card stack" style="border-color:rgba(16,185,129,0.5);">
              <div class="row-between"><h2 class="title-md">⚡ PRO</h2><span class="badge badge-green">🔥 -49%</span></div>
              <div><span class="muted" style="text-decoration:line-through;">990 ₽</span> <strong style="font-size:28px;" id="pricePro">490</strong> ₽/мес</div>
              <div class="stack" style="gap:6px;font-size:13px;">
                <div>✅ Умные модели GPT-4o и Claude</div>
                <div>✅ Безлимит HD-картинок</div>
                <div>✅ Быстрый анализ фото и PDF</div>
                <div>✅ Полная Видео-студия</div>
                <div>✅ Высокая скорость ответов</div>
                <div class="muted">❌ 🔓 Режим без ограничений</div>
              </div>
              <button type="button" class="btn btn-primary" style="margin-top:auto;" data-act="buy-plan" data-val="PRO">⚡ Выбрать PRO</button>
            </div>

            <!-- ULTRA -->
            <div class="card stack" style="border-color:rgba(245,158,11,0.6);box-shadow:0 12px 36px rgba(245,158,11,0.16);">
              <div class="row-between"><h2 class="title-md gold-text">👑 ULTRA</h2><span class="badge badge-gold">👑 -50%</span></div>
              <div><span class="muted" style="text-decoration:line-through;">2 580 ₽</span> <strong style="font-size:28px;" id="priceUltra">1 290</strong> ₽/мес</div>
              <div class="stack" style="gap:6px;font-size:13px;">
                <div>✅ Все флагманы: DeepSeek R1, Gemini 2.5 Pro, GPT-4.1</div>
                <div>✅ Безлимит HD-картинок и обложек</div>
                <div>✅ <strong>🔓 Режим без ограничений</strong></div>
                <div>✅ Максимальная скорость и приоритет</div>
                <div>✅ AI Арена без лимитов</div>
                <div>✅ Все будущие обновления</div>
              </div>
              <button type="button" class="btn btn-gold" style="margin-top:auto;" data-act="buy-plan" data-val="ULTRA">👑 Выбрать ULTRA</button>
            </div>
          </div>

          <!-- Промокоды и 7-дневный бонус -->
          <div class="grid-2">
            <div class="card stack">
              <h2 class="title-sm">🎟️ Есть промокод?</h2>
              <p class="muted" style="margin:0;font-size:12.5px;">Попробуйте коды: <b>NEXUS2026</b> (+30 ✨), <b>START50</b> (+50 ✨), <b>VIP10</b> (-10%)</p>
              <div class="row">
                <input id="promoInput" type="text" class="field" style="flex:1;" placeholder="Введите промокод..." />
                <button type="button" class="btn btn-primary" data-act="apply-promo">Применить</button>
              </div>
            </div>

            <div class="card stack">
              <div class="row-between">
                <h2 class="title-sm">🎁 Ежедневный бонус (день <span id="streakDay">0</span>/7)</h2>
                <button type="button" id="btnBonus" class="btn btn-gold btn-sm" data-act="claim-bonus">✨ Забрать</button>
              </div>
              <div id="streakRow" style="display:grid;grid-template-columns:repeat(7,1fr);gap:6px;"></div>
            </div>
          </div>
        </section>
      </main>

      <!-- ПОДВАЛ С РЕКВИЗИТАМИ -->
      <footer class="footer">
        <div>Джатдоев Али Пилялович · Самозанятый (НПД) · ИНН: 091602408325 · alidzatdoev3134@gmail.com</div>
        <div class="row" style="gap:12px;">
          <button type="button" class="link-btn" data-act="legal" data-val="oferta">Публичная оферта</button>
          <button type="button" class="link-btn" data-act="legal" data-val="privacy">Политика конфиденциальности</button>
          <button type="button" class="link-btn" data-act="legal" data-val="refund">Политика возврата</button>
        </div>
      </footer>
    </div>
  </div>

  <!-- МОБИЛЬНАЯ НИЖНЯЯ ПАНЕЛЬ -->
  <nav class="mob-nav">
    <div class="mob-nav-grid">
      <button type="button" class="mob-btn active" data-act="tab" data-val="chat" id="mob-chat"><span class="em">💬</span><span>Чат</span></button>
      <button type="button" class="mob-btn" data-act="tab" data-val="images" id="mob-images"><span class="em">🎨</span><span>Картинки</span></button>
      <button type="button" class="mob-btn" data-act="tab" data-val="video" id="mob-video"><span class="em">🎬</span><span>Видео</span></button>
      <button type="button" class="mob-btn" data-act="tab" data-val="gallery" id="mob-gallery"><span class="em">🖼️</span><span>Работы</span></button>
      <button type="button" class="mob-btn" data-act="tab" data-val="pricing" id="mob-pricing"><span class="em">💎</span><span>Тарифы</span></button>
    </div>
  </nav>

  <!-- ОКНО ВХОДА / РЕГИСТРАЦИИ (СТИЛЬ VIRTUALSIM + GOOGLE OAUTH 2.0) -->
  <div id="authModal" class="modal-bg" data-act="backdrop" data-val="authModal">
    <div class="modal-box" style="background:#0B1020;color:#F8FAFC;">
      <div class="row-between">
        <h2 id="authTitle" class="title-md">🚀 Создать аккаунт</h2>
        <button type="button" class="btn btn-icon btn-sm" data-act="close-modal" data-val="authModal">✕</button>
      </div>
      <p class="muted" style="margin:0;font-size:12.5px;">За первый вход сразу начислим <b>+50 ✨ кредитов</b>!</p>
      <div class="stack" style="gap:10px;">
        <input id="authEmail" type="email" class="field" placeholder="your@email.com" />
        <div style="position:relative;">
          <input id="authPass" type="password" class="field" placeholder="Пароль" style="padding-right:42px;" />
          <button type="button" class="btn btn-icon btn-sm" style="position:absolute;right:5px;top:5px;border:none;background:transparent;" data-act="toggle-pass">👁️</button>
        </div>
        <input id="authPass2" type="password" class="field" placeholder="Повторите пароль" />
        <button type="button" id="authSubmitBtn" class="btn btn-blue" style="width:100%;" data-act="auth-submit">Зарегистрироваться</button>
      </div>
      <div class="muted" style="text-align:center;font-size:12px;">или продолжить через</div>
      <div class="grid-2">
        <button type="button" class="btn" style="background:#fff;color:#111;border:none;" data-act="auth-google">
          <svg width="16" height="16" viewBox="0 0 24 24"><path fill="#EA4335" d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z"/><path fill="#4285F4" d="M23.49 12.27c0-.79-.07-1.54-.19-2.27H12v4.51h6.47c-.29 1.48-1.14 2.73-2.4 3.58v3h3.86c2.26-2.09 3.56-5.17 3.56-8.82z"/><path fill="#FBBC05" d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l3.66-2.84z"/><path fill="#34A853" d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.86-3c-.98.66-2.23 1.06-3.42 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z"/></svg>
          Google
        </button>
        <button type="button" class="btn" style="background:#229ED9;color:#fff;border:none;" data-act="auth-tg">✈️ Telegram</button>
      </div>
      <div class="row-between" style="font-size:12px;">
        <button type="button" class="link-btn" data-act="toggle-gcfg">⚙️ Настроить Google Client ID</button>
        <button type="button" class="link-btn" data-act="auth-demo">✨ Демо-вход</button>
      </div>
      <div id="gcfgBox" class="card-soft stack" style="display:none;gap:8px;">
        <input id="gClientId" type="text" class="field" placeholder="Вставьте Google Client ID..." />
        <button type="button" class="btn btn-primary btn-sm" data-act="save-gid">Сохранить Client ID</button>
      </div>
      <button type="button" id="authSwitchBtn" class="btn" style="width:100%;" data-act="auth-switch">Уже есть аккаунт? Войти</button>
    </div>
  </div>

  <!-- ПРОФИЛЬ -->
  <div id="profileModal" class="modal-bg" data-act="backdrop" data-val="profileModal">
    <div class="modal-box">
      <div class="row-between">
        <h2 class="title-md">👤 Профиль</h2>
        <button type="button" class="btn btn-icon btn-sm" data-act="close-modal" data-val="profileModal">✕</button>
      </div>
      <div class="card-soft row" style="gap:12px;">
        <div id="profAvatar" style="width:44px;height:44px;border-radius:50%;background:var(--grad-main);color:#fff;display:flex;align-items:center;justify-content:center;font-weight:800;font-size:18px;">N</div>
        <div class="stack" style="gap:2px;">
          <strong id="profName">Пользователь</strong>
          <span id="profMeta" class="muted" style="font-size:12.5px;">FREE · ✨ 25</span>
        </div>
      </div>
      <button type="button" class="btn btn-danger" style="width:100%;" data-act="auth-logout">Выйти из аккаунта</button>
    </div>
  </div>

  <!-- СВОЙ ПОМОЩНИК -->
  <div id="roleModal" class="modal-bg" data-act="backdrop" data-val="roleModal">
    <div class="modal-box">
      <div class="row-between">
        <h2 class="title-md">✨ Создать своего помощника</h2>
        <button type="button" class="btn btn-icon btn-sm" data-act="close-modal" data-val="roleModal">✕</button>
      </div>
      <input id="newRoleName" type="text" class="field" placeholder="Название (например: 🧠 Бизнес-коуч)" />
      <textarea id="newRolePrompt" class="field" placeholder="Как он должен отвечать? Например: Помогай запускать проекты простыми шагами."></textarea>
      <button type="button" class="btn btn-primary" data-act="save-role">Сохранить помощника</button>
    </div>
  </div>

  <!-- ИСТОРИЯ ЧАТОВ -->
  <div id="historyModal" class="modal-bg" data-act="backdrop" data-val="historyModal">
    <div class="modal-box">
      <div class="row-between">
        <h2 class="title-md">🗂️ История чатов</h2>
        <button type="button" class="btn btn-icon btn-sm" data-act="close-modal" data-val="historyModal">✕</button>
      </div>
      <div id="historyList" class="stack" style="gap:8px;"></div>
    </div>
  </div>

  <!-- AI АРЕНА (СРАВНЕНИЕ FREE И ULTRA) -->
  <div id="compareModal" class="modal-bg" data-act="backdrop" data-val="compareModal">
    <div class="modal-box wide">
      <div class="row-between">
        <h2 class="title-md">⚔️ Сравнить FREE и ULTRA</h2>
        <button type="button" class="btn btn-icon btn-sm" data-act="close-modal" data-val="compareModal">✕</button>
      </div>
      <div class="row">
        <input id="cmpInput" type="text" class="field" style="flex:1;" placeholder="Задайте один вопрос — сравните ответы рядом!" />
        <button type="button" class="btn btn-primary" data-act="run-compare">⚔️ Сравнить</button>
      </div>
      <div class="grid-2">
        <div class="card-soft stack">
          <div class="row-between"><strong>🆓 FREE</strong><span class="badge">Базовый</span></div>
          <div id="cmpFreeOut" class="muted" style="font-size:13.5px;min-height:110px;">Краткий ответ базовой модели...</div>
        </div>
        <div class="card-soft stack" style="border-color:rgba(245,158,11,0.5);">
          <div class="row-between"><strong class="gold-text">👑 ULTRA</strong><span class="badge badge-gold">Флагман</span></div>
          <div id="cmpUltraOut" class="muted" style="font-size:13.5px;min-height:110px;">Глубокий экспертный ответ ULTRA...</div>
        </div>
      </div>
    </div>
  </div>

  <!-- РЕДАКТОР ОБЛОЖКИ -->
  <div id="coverModal" class="modal-bg" data-act="backdrop" data-val="coverModal">
    <div class="modal-box">
      <div class="row-between">
        <h2 class="title-md">🖌️ Редактор обложки</h2>
        <button type="button" class="btn btn-icon btn-sm" data-act="close-modal" data-val="coverModal">✕</button>
      </div>
      <canvas id="coverCanvas" style="width:100%;border-radius:12px;background:#000;"></canvas>
      <div class="grid-2">
        <select id="coverRatio" class="field">
          <option value="16:9">🖥️ 16:9 YouTube</option>
          <option value="9:16">📱 9:16 Shorts / Reels</option>
          <option value="1:1">🟦 1:1 Квадрат</option>
        </select>
        <select id="coverFilter" class="field">
          <option value="none">Без фильтра</option>
          <option value="contrast(1.2) saturate(1.3)">🎬 Кино</option>
          <option value="brightness(1.12) saturate(1.4)">✨ Яркий</option>
          <option value="grayscale(1) contrast(1.15)">🖤 Чёрно-белый</option>
        </select>
      </div>
      <input id="coverText" type="text" class="field" value="СМОТРИ ДО КОНЦА 🔥" placeholder="Заголовок на обложке..." />
      <div class="grid-2">
        <button type="button" class="btn" data-act="save-cover">🖼️ В «Мои работы»</button>
        <button type="button" class="btn btn-primary" data-act="dl-cover">💾 Скачать PNG</button>
      </div>
    </div>
  </div>

  <!-- БЫСТРЫЙ ПОИСК (Ctrl+K / ⌘K) -->
  <div id="searchModal" class="modal-bg" data-act="backdrop" data-val="searchModal">
    <div class="modal-box">
      <div class="row-between">
        <h2 class="title-md">🔍 Быстрый переход</h2>
        <button type="button" class="btn btn-icon btn-sm" data-act="close-modal" data-val="searchModal">✕</button>
      </div>
      <div class="stack" style="gap:8px;">
        <button type="button" class="btn" style="justify-content:flex-start;" data-act="jump" data-val="chat">💬 Открыть Чат с ИИ</button>
        <button type="button" class="btn" style="justify-content:flex-start;" data-act="jump" data-val="images">🎨 Создать картинку</button>
        <button type="button" class="btn" style="justify-content:flex-start;" data-act="jump" data-val="video">🎬 Подготовить видео к выкладке</button>
        <button type="button" class="btn" style="justify-content:flex-start;" data-act="jump" data-val="gallery">🖼️ Мои работы</button>
        <button type="button" class="btn" style="justify-content:flex-start;" data-act="jump" data-val="pricing">💎 Тарифы, промокоды и бонусы</button>
      </div>
    </div>
  </div>

  <!-- ОКНО ОПЛАТЫ / ДОКУМЕНТОВ -->
  <div id="infoModal" class="modal-bg" data-act="backdrop" data-val="infoModal">
    <div class="modal-box">
      <div class="row-between">
        <h2 id="infoTitle" class="title-md">Информация</h2>
        <button type="button" class="btn btn-icon btn-sm" data-act="close-modal" data-val="infoModal">✕</button>
      </div>
      <div id="infoBody" class="muted" style="font-size:13.5px;white-space:pre-line;"></div>
    </div>
  </div>

  <script>
    document.addEventListener('DOMContentLoaded', () => {
      /* =========================================================================
         1. КОНФИГУРАЦИЯ (БОЕВОЙ РЕЖИМ) И БЕЗОПАСНОЕ ХРАНИЛИЩЕ
         ========================================================================= */
      const APP_CONFIG = {
        TEST_ULTRA_MODE: false,
        MERCHANT: { name: 'Джатдоев Али Пилялович', status: 'Самозанятый (НПД)', inn: '091602408325', email: 'alidzatdoev3134@gmail.com' },
        GOOGLE_CLIENT_ID: ''
      };

      const mem = new Map();
      const safeStore = {
        get(k) { try { return localStorage.getItem(k); } catch (e) { return mem.has(k) ? mem.get(k) : null; } },
        set(k, v) { try { localStorage.setItem(k, String(v)); } catch (e) { mem.set(k, String(v)); } },
        del(k) { try { localStorage.removeItem(k); } catch (e) { mem.delete(k); } }
      };
      const $ = (id) => document.getElementById(id);
      const jParse = (s, fb) => { try { return s ? JSON.parse(s) : fb; } catch (e) { return fb; } };

      /* Блокировка зума СТРОГО при 2+ пальцах (скролл 1 пальцем работает свободно) */
      document.addEventListener('touchstart', (e) => { if (e.touches && e.touches.length >= 2) e.preventDefault(); }, { passive: false });
      document.addEventListener('touchmove', (e) => { if (e.touches && e.touches.length >= 2) e.preventDefault(); }, { passive: false });
      document.addEventListener('gesturestart', (e) => e.preventDefault(), { passive: false });
      document.addEventListener('wheel', (e) => { if (e.ctrlKey) e.preventDefault(); }, { passive: false });

      /* Dynamic Island + Конфетти-искры */
      let islandTimer = null;
      function showIsland(msg) {
        const el = $('island'), txt = $('islandTxt');
        if (!el || !txt) return;
        if (islandTimer) clearTimeout(islandTimer);
        txt.textContent = msg;
        el.classList.add('show');
        islandTimer = setTimeout(() => el.classList.remove('show'), 2600);
      }

      function burstConfetti() {
        try {
          const c = $('confettiCanvas'); if (!c) return;
          c.width = window.innerWidth; c.height = window.innerHeight;
          const ctx = c.getContext('2d');
          const colors = ['#10B981', '#3B82F6', '#8B5CF6', '#F59E0B', '#EC4899'];
          const parts = Array.from({ length: 48 }, () => ({
            x: c.width / 2, y: c.height * 0.35,
            vx: (Math.random() - 0.5) * 14, vy: (Math.random() - 0.7) * 14,
            s: 4 + Math.random() * 5, col: colors[Math.floor(Math.random() * colors.length)], life: 1
          }));
          let frame = 0;
          function tick() {
            ctx.clearRect(0, 0, c.width, c.height);
            parts.forEach((p) => {
              p.x += p.vx; p.y += p.vy; p.vy += 0.38; p.life -= 0.02;
              if (p.life > 0) { ctx.globalAlpha = p.life; ctx.fillStyle = p.col; ctx.fillRect(p.x, p.y, p.s, p.s); }
            });
            if (++frame < 55) requestAnimationFrame(tick); else ctx.clearRect(0, 0, c.width, c.height);
          }
          tick();
        } catch (e) {}
      }

      /* Умный детектор устройства (ПК / Телефон) */
      let manualDevice = null;
      function applyDevice() {
        const dev = manualDevice || (window.innerWidth >= 960 ? 'desktop' : 'mobile');
        document.documentElement.setAttribute('data-device', dev);
        if ($('sideDevBtn')) $('sideDevBtn').textContent = dev === 'desktop' ? '💻 ПК' : '📱 Телефон';
        if ($('mobDevBtn')) $('mobDevBtn').textContent = dev === 'desktop' ? '💻 Вид: Компьютер' : '📱 Вид: Телефон';
      }
      window.addEventListener('resize', applyDevice);

      /* =========================================================================
         2. СКРЫТАЯ ФОНОВАЯ ЗАЩИТА
         ========================================================================= */
      const hash32 = (s) => {
        let h = 2166136261;
        for (let i = 0; i < s.length; i++) { h ^= s.charCodeAt(i); h = Math.imul(h, 16777619); }
        return (h >>> 0).toString(16);
      };
      const sec = {
        hits: [],
        devId: safeStore.get('nx_dev') || (() => { const id = 'NX-' + Math.random().toString(36).slice(2, 8).toUpperCase(); safeStore.set('nx_dev', id); return id; })(),
        esc(s) { return String(s || '').replace(/[&<>"']/g, (m) => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[m])); },
        rateOk() {
          if ($('hpTrap')?.value) return false;
          const lim = state.plan === 'ULTRA' ? 40 : (state.plan === 'PRO' ? 20 : 8);
          const now = Date.now();
          this.hits = this.hits.filter((t) => now - t < 60000);
          if (this.hits.length >= lim) { showIsland('⏳ Слишком часто! Подождите минуту'); return false; }
          this.hits.push(now); return true;
        },
        sign() {
          const snap = JSON.stringify({ p: state.plan, c: state.credits, f: state.freeImgUsed, s: state.streak });
          safeStore.set('nx_snap', snap);
          safeStore.set('nx_sig', hash32(snap + '|' + this.devId + '|091602408325'));
        },
        verify() {
          const raw = safeStore.get('nx_snap'), sig = safeStore.get('nx_sig');
          if (!raw || !sig) { this.sign(); return; }
          const snap = jParse(raw, null);
          if (sig !== hash32(raw + '|' + this.devId + '|091602408325') || !snap || snap.p !== state.plan || snap.c !== state.credits || snap.f !== state.freeImgUsed) {
            state.plan = 'FREE'; state.credits = 25; state.freeImgUsed = Math.max(0, Number(snap?.f || 0)); state.streak = 0;
            this.sign(); saveState();
          }
        }
      };

      /* =========================================================================
         3. СОСТОЯНИЕ ПРИЛОЖЕНИЯ
         ========================================================================= */
      const MODELS = [
        { id: 'gpt4o-mini', label: '⚡ GPT-4o Mini (FREE)', tier: 'FREE' },
        { id: 'gemini-flash', label: '✨ Gemini Flash (FREE)', tier: 'FREE' },
        { id: 'llama3', label: '🦙 Llama 3 (FREE)', tier: 'FREE' },
        { id: 'gpt4o', label: '🔒 GPT-4o (PRO)', tier: 'PRO' },
        { id: 'claude-sonnet', label: '🔒 Claude Sonnet (PRO)', tier: 'PRO' },
        { id: 'deepseek-r1', label: '👑 DeepSeek R1 (ULTRA)', tier: 'ULTRA' },
        { id: 'gemini-25-pro', label: '👑 Gemini 2.5 Pro (ULTRA)', tier: 'ULTRA' },
        { id: 'gpt41', label: '👑 GPT-4.1 (ULTRA)', tier: 'ULTRA' }
      ];

      const DEFAULT_ROLES = [
        { name: '🤖 Универсал', prompt: 'Ты дружелюбный, яркий и понятный ИИ-помощник NEXUS. Отвечай просто и с лёгкими эмодзи на русском.' },
        { name: '✍️ Копирайтер', prompt: 'Ты сильный копирайтер. Пиши живые, цепляющие тексты и посты на русском.' },
        { name: '💻 Программист', prompt: 'Ты опытный программист. Пиши чистый рабочий код и кратко объясняй на русском.' },
        { name: '🎬 Сценарист', prompt: 'Ты сценарист YouTube, Shorts и Reels. Пиши динамичные сценарии с сильным хуком.' },
        { name: '📚 Репетитор', prompt: 'Ты добрый репетитор. Объясняй сложные темы очень просто и с примерами.' }
      ];

      const CHECKLIST_ITEMS = [
        '⚡ Первые 3 секунды сразу цепляют внимание',
        '🖌️ Обложка яркая и хорошо читается на телефоне',
        '📝 Заголовок, описание и хештеги скопированы',
        '🔊 Звук и качество видео проверены'
      ];

      const state = {
        plan: safeStore.get('nx_plan') || 'FREE',
        credits: Number(safeStore.get('nx_credits') || 25),
        freeImgUsed: Number(safeStore.get('nx_free_img') || 0),
        streak: Number(safeStore.get('nx_streak') || 0),
        lastBonusDate: safeStore.get('nx_bdate') || '',
        usedPromos: jParse(safeStore.get('nx_promos'), []),
        vip10: safeStore.get('nx_vip10') === '1',
        user: jParse(safeStore.get('nx_user'), null),
        loginBonus: safeStore.get('nx_lbonus') === '1',
        model: 'gpt4o-mini',
        roles: jParse(safeStore.get('nx_roles'), DEFAULT_ROLES),
        activeRole: 0,
        chats: jParse(safeStore.get('nx_chats'), [{ id: 'c1', title: 'Новый чат', msgs: [] }]),
        activeChat: 0,
        gallery: jParse(safeStore.get('nx_gallery'), []),
        checks: jParse(safeStore.get('nx_checks'), [false, false, false, false]),
        attach: null,
        refImg: null,
        lastImg: '',
        frameUrl: '',
        vidPack: null,
        authMode: 'signup',
        coverSrc: ''
      };

      const tierRank = (t) => (t === 'ULTRA' ? 3 : (t === 'PRO' ? 2 : 1));
      const hasTier = (req) => tierRank(state.plan) >= tierRank(req);
      const curChat = () => state.chats[state.activeChat] || state.chats[0];

      function saveState() {
        safeStore.set('nx_plan', state.plan);
        safeStore.set('nx_credits', state.credits);
        safeStore.set('nx_free_img', state.freeImgUsed);
        safeStore.set('nx_streak', state.streak);
        safeStore.set('nx_bdate', state.lastBonusDate);
        safeStore.set('nx_promos', JSON.stringify(state.usedPromos));
        safeStore.set('nx_vip10', state.vip10 ? '1' : '0');
        safeStore.set('nx_lbonus', state.loginBonus ? '1' : '0');
        safeStore.set('nx_roles', JSON.stringify(state.roles.slice(0, 12)));
        safeStore.set('nx_chats', JSON.stringify(state.chats.slice(0, 15)));
        safeStore.set('nx_gallery', JSON.stringify(state.gallery.slice(0, 24)));
        safeStore.set('nx_checks', JSON.stringify(state.checks));
        if (state.user) safeStore.set('nx_user', JSON.stringify(state.user));
        else safeStore.del('nx_user');
        sec.sign();
        renderAll();
      }

      /* =========================================================================
         4. GEMINI API + АВТОМАТИЧЕСКИЙ ФОЛЛБЭК
         ========================================================================= */
      async function callAI(systemPrompt, userPrompt, inlineData = null) {
        const url = 'https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=';
        const parts = [{ text: userPrompt }];
        if (inlineData) parts.push({ inlineData });

        for (let i = 0; i < 2; i++) {
          try {
            const res = await fetch(url, {
              method: 'POST',
              headers: { 'Content-Type': 'application/json' },
              body: JSON.stringify({ contents: [{ role: 'user', parts }], systemInstruction: { parts: [{ text: systemPrompt }] } })
            });
            if (res.ok) {
              const data = await res.json();
              const txt = data?.candidates?.[0]?.content?.parts?.[0]?.text;
              if (txt) return txt.trim();
            }
          } catch (e) {}
          await new Promise((r) => setTimeout(r, 700 * (i + 1)));
        }

        const pRes = await fetch('https://text.pollinations.ai/', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ messages: [{ role: 'system', content: systemPrompt }, { role: 'user', content: userPrompt }], model: 'openai' })
        });
        if (pRes.ok) {
          const txt = await pRes.text();
          if (txt && txt.trim()) return txt.trim();
        }
        throw new Error('Сервер временно занят');
      }

      function renderMd(raw) {
        let s = sec.esc(raw);
        s = s.replace(/```(\w*)\n([\s\S]*?)```/g, (_, l, code) => `<div class="code-block"><pre style="margin:0;white-space:pre-wrap;">${code}</pre></div>`);
        s = s.replace(/`([^`]+)`/g, '<code style="background:var(--surface-2);padding:2px 6px;border-radius:6px;font-size:12.5px;">$1</code>');
        s = s.replace(/\*\*([^*]+)\*\*/g, '<strong>$1</strong>');
        s = s.replace(/\n/g, '<br>');
        return s;
      }

      /* =========================================================================
         5. ОТРИСОВКА ИНТЕРФЕЙСА
         ========================================================================= */
      function renderAll() {
        $('sideCredits').textContent = $('mobCredits').textContent = String(state.credits);
        const label = state.user ? '👤 ' + (state.user.name || state.user.email).slice(0, 10) : '🚀 Войти';
        $('sideAuthBtn').textContent = label;
        $('mobAuthBtn').textContent = state.user ? (state.user.name || 'Профиль').slice(0, 9) : 'Войти';

        /* Модели и роли */
        $('chatModel').innerHTML = MODELS.map((m) => `<option value="${m.id}">${m.label}</option>`).join('');
        $('chatModel').value = state.model;
        $('rolesBar').innerHTML = state.roles.map((r, i) =>
          `<button type="button" class="chip ${i === state.activeRole ? 'active' : ''}" data-act="set-role" data-val="${i}">${sec.esc(r.name)}</button>`
        ).join('') + `<button type="button" class="chip" data-act="open-modal" data-val="roleModal">＋ Свой помощник</button>`;

        /* Чат */
        const msgs = curChat().msgs;
        $('chatEmpty').style.display = msgs.length ? 'none' : 'flex';
        $('chatMessages').style.display = msgs.length ? 'flex' : 'none';
        if (msgs.length) {
          $('chatMessages').innerHTML = msgs.map((m, idx) => m.role === 'user'
            ? `<div class="msg msg-user">${sec.esc(m.text)}</div>`
            : `<div class="msg msg-ai">
                <div>${renderMd(m.text)}</div>
                <div class="msg-acts">
                  <button type="button" class="btn btn-sm" data-act="msg-copy" data-val="${idx}">📋 Копировать</button>
                  <button type="button" class="btn btn-sm" data-act="msg-regen" data-val="${idx}">🔄 Повторить</button>
                  <button type="button" class="btn btn-sm" data-act="msg-tts" data-val="${idx}">🔊 Озвучить</button>
                </div>
              </div>`
          ).join('');
          $('chatMessages').scrollTop = $('chatMessages').scrollHeight;
        }

        /* История чатов */
        $('historyList').innerHTML = state.chats.map((c, i) =>
          `<div class="row-between card-soft" style="padding:10px 12px;">
            <button type="button" class="link-btn" style="text-decoration:none;color:var(--text);font-size:13.5px;font-weight:600;" data-act="open-chat" data-val="${i}">💬 ${sec.esc(c.title)} (${c.msgs.length})</button>
            <button type="button" class="btn btn-sm btn-danger" data-act="del-chat" data-val="${i}">✕</button>
          </div>`
        ).join('');

        /* Картинки */
        $('imgCounter').textContent = `${$('imgPrompt').value.length} / 2000`;
        $('refCount').textContent = state.refImg ? '1' : '0';
        if (state.plan === 'FREE') {
          const used = Math.min(1, state.freeImgUsed);
          $('imgLimitBadge').textContent = `🆓 FREE: ${used} / 1`;
          $('imgLimitBadge').className = used >= 1 ? 'badge badge-pink' : 'badge badge-green';
          $('btnGenImg').disabled = used >= 1;
          $('imgUpgradeBox').style.display = used >= 1 ? 'flex' : 'none';
        } else {
          $('imgLimitBadge').textContent = '👑 Безлимит HD';
          $('imgLimitBadge').className = 'badge badge-gold';
          $('btnGenImg').disabled = false;
          $('imgUpgradeBox').style.display = 'none';
        }

        /* Чек-лист видео */
        $('vidChecklist').innerHTML = CHECKLIST_ITEMS.map((t, i) =>
          `<label class="chk-item ${state.checks[i] ? 'done' : ''}"><input type="checkbox" data-chk="${i}" ${state.checks[i] ? 'checked' : ''} /><span>${t}</span></label>`
        ).join('');

        /* Мои работы */
        $('galleryGrid').innerHTML = state.gallery.length
          ? state.gallery.map((it, i) => `<div class="card stack" style="padding:12px;gap:10px;">
              <img src="${it.url}" alt="Работа" style="width:100%;aspect-ratio:1/1;object-fit:cover;border-radius:12px;" />
              <div style="font-size:13px;font-weight:600;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;">${sec.esc(it.title)}</div>
              <div class="row" style="gap:6px;">
                <button type="button" class="btn btn-sm" data-act="gal-dl" data-val="${i}">💾 PNG</button>
                <button type="button" class="btn btn-pink btn-sm" data-act="gal-cover" data-val="${i}">🖌️ Обложка</button>
                <button type="button" class="btn btn-sm btn-danger" style="margin-left:auto;" data-act="gal-del" data-val="${i}">✕</button>
              </div>
            </div>`).join('')
          : `<div class="card stack" style="grid-column:1/-1;align-items:center;text-align:center;padding:40px 20px;">
              <div style="font-size:36px;">🖼️</div>
              <strong>Здесь появятся ваши работы</strong>
              <span class="muted" style="font-size:13px;">Все картинки, обложки и стоп-кадры сохраняются автоматически</span>
              <button type="button" class="btn btn-primary btn-sm" data-act="tab" data-val="images">🎨 Создать первую картинку</button>
            </div>`;

        /* Тарифы и бонусы */
        $('pricePro').textContent = state.vip10 ? '441' : '490';
        $('priceUltra').textContent = state.vip10 ? '1 161' : '1 290';
        $('streakDay').textContent = String(state.streak);
        const today = new Date().toISOString().slice(0, 10);
        const claimed = state.lastBonusDate === today;
        $('btnBonus').disabled = claimed;
        $('btnBonus').textContent = claimed ? '✅ Забрано' : '✨ Забрать';
        $('streakRow').innerHTML = [5, 10, 15, 20, 25, 30, 35].map((r, i) =>
          `<div style="text-align:center;padding:7px 2px;border-radius:10px;font-size:12px;font-weight:700;background:${i < state.streak ? 'var(--grad-main)' : 'var(--surface-2)'};color:${i < state.streak ? '#fff' : 'var(--muted)'};">+${r}</div>`
        ).join('');
      }

      /* Навигация и утилиты */
      function switchTab(tab) {
        document.querySelectorAll('.section').forEach((s) => s.classList.remove('active'));
        document.querySelectorAll('.side-item, .mob-btn').forEach((b) => b.classList.remove('active'));
        $('sec-' + tab)?.classList.add('active');
        $('side-' + tab)?.classList.add('active');
        $('mob-' + tab)?.classList.add('active');
        closeDrawer();
        window.scrollTo({ top: 0, behavior: 'smooth' });
      }
      function openModal(id) { $(id)?.classList.add('open'); }
      function closeModal(id) { $(id)?.classList.remove('open'); }
      function openDrawer() { $('drawerBg')?.classList.add('open'); $('drawer')?.classList.add('open'); }
      function closeDrawer() { $('drawerBg')?.classList.remove('open'); $('drawer')?.classList.remove('open'); }

      function copyText(txt) {
        try {
          const ta = document.createElement('textarea'); ta.value = txt; ta.style.position = 'fixed'; ta.style.opacity = '0';
          document.body.appendChild(ta); ta.select(); document.execCommand('copy'); document.body.removeChild(ta);
          showIsland('📋 Скопировано!');
        } catch (e) {}
      }
      function dlUrl(url, name) { const a = document.createElement('a'); a.href = url; a.download = name; document.body.appendChild(a); a.click(); document.body.removeChild(a); }

      /* =========================================================================
         6. ЧАТ, КАРТИНКИ, ВИДЕО, ОБЛОЖКИ
         ========================================================================= */
      async function sendChat(customText = null) {
        if (!sec.rateOk()) return;
        const text = (customText !== null ? customText : $('chatInput').value).trim();
        if (!text && !state.attach) return;
        const m = MODELS.find((x) => x.id === state.model) || MODELS[0];
        if (!hasTier(m.tier)) { showIsland('🔒 Доступно на тарифе ' + m.tier); switchTab('pricing'); return; }

        const chat = curChat();
        if (!chat.msgs.length && text) chat.title = text.slice(0, 26);
        chat.msgs.push({ role: 'user', text: text + (state.attach ? `\n[📎 ${state.attach.name}]` : '') });
        if (customText === null) $('chatInput').value = '';
        const att = state.attach; state.attach = null; $('attachBar').style.display = 'none';
        renderAll();
        showIsland('✨ ИИ пишет ответ...');

        try {
          let prompt = text || 'Разбери прикреплённый файл подробно.';
          let inlineData = null;
          if (att) {
            if (att.type === 'text') prompt += `\n\nФайл (${att.name}):\n${att.content.slice(0, 12000)}`;
            else inlineData = { mimeType: att.mime, data: att.base64 };
          }
          const role = state.roles[state.activeRole] || DEFAULT_ROLES[0];
          const reply = await callAI(role.prompt, prompt, inlineData);
          chat.msgs.push({ role: 'ai', text: reply });
          saveState(); showIsland('✅ Ответ готов!');
        } catch (e) {
          chat.msgs.push({ role: 'ai', text: 'Не удалось получить ответ. Попробуйте ещё раз ✨' });
          renderAll(); showIsland('⚠️ Повторите запрос');
        }
      }

      async function generateImage() {
        if (!sec.rateOk()) return;
        if (state.plan === 'FREE' && state.freeImgUsed >= 1) { renderAll(); return; }
        const raw = $('imgPrompt').value.trim();
        if (!raw) { showIsland('✍️ Напишите описание картинки'); return; }
        $('imgStage').innerHTML = '<div class="skeleton"></div>';
        showIsland('🎨 Рисуем вашу картинку...');

        try {
          let enPrompt = raw;
          if (/[а-яА-ЯёЁ]/.test(raw)) {
            try { enPrompt = await callAI('Translate to concise vivid English image prompt. Return ONLY English text.', raw); } catch (e) {}
          }
          const ratio = $('imgRatio').value;
          const base = state.plan === 'FREE' ? 512 : 1024;
          const w = ratio === '16:9' ? base : (ratio === '9:16' ? Math.round(base * 0.5625) : base);
          const h = ratio === '9:16' ? base : (ratio === '16:9' ? Math.round(base * 0.5625) : base);
          const seed = Math.floor(Math.random() * 999999);
          const unl = $('chkUnlimited').checked && hasTier('ULTRA');
          const url = `https://image.pollinations.ai/prompt/${encodeURIComponent(enPrompt)}?width=${w}&height=${h}&model=flux&nologo=true&enhance=false${unl ? '&safe=false' : ''}&seed=${seed}`;

          const cleanUrl = await new Promise((resolve, reject) => {
            const img = new Image(); img.crossOrigin = 'anonymous';
            img.onload = () => {
              try {
                const c = document.createElement('canvas'), ch = Math.round(img.naturalHeight * 0.92);
                c.width = img.naturalWidth; c.height = ch;
                c.getContext('2d').drawImage(img, 0, 0, img.naturalWidth, ch, 0, 0, c.width, c.height);
                resolve(c.toDataURL('image/png'));
              } catch (e) { resolve(url); }
            };
            img.onerror = () => {
              const i2 = new Image(); i2.onload = () => resolve(url); i2.onerror = () => reject(new Error('err')); i2.src = url;
            };
            img.src = url;
          });

          state.lastImg = cleanUrl;
          $('imgStage').innerHTML = `<img src="${cleanUrl}" alt="Результат" />`;
          if (state.plan === 'FREE') state.freeImgUsed += 1;
          state.credits = Math.max(0, state.credits - 1);
          state.gallery.unshift({ url: cleanUrl, title: raw.slice(0, 34) });
          saveState(); showIsland('🎨 Картинка готова!');
        } catch (e) {
          $('imgStage').innerHTML = '<span class="muted">Не удалось создать картинку. Попробуйте снова ✨</span>';
          showIsland('⚠️ Ошибка генерации');
        }
      }

      async function generateVideoPack() {
        if (!sec.rateOk()) return;
        const topic = $('vidTopic').value.trim();
        if (!topic && !state.frameUrl) { showIsland('✍️ Напишите, о чём ваш ролик'); return; }
        const plat = $('vidPlatform').value;
        $('btnGenPack').disabled = true; showIsland('🎬 Готовим упаковку видео...');
        try {
          const sys = `Ты эксперт по продвижению на ${plat}. Верни ответ строго с 4 разделителями:
===TITLES===
(5 ярких заголовков с эмодзи)
===HOOK===
(Сильный хук на первые 3 секунды)
===DESC===
(Готовое описание с таймкодами)
===TAGS===
(Подходящие хештеги)`;
          const inline = state.frameUrl ? { mimeType: 'image/png', data: state.frameUrl.split(',')[1] } : null;
          const raw = await callAI(sys, `Площадка: ${plat}. О чём видео: ${topic || 'анализ кадра'}`, inline);
          const grab = (a, b) => {
            const i1 = raw.indexOf(a); if (i1 === -1) return '';
            const st = i1 + a.length, i2 = b ? raw.indexOf(b, st) : -1;
            return (i2 === -1 ? raw.slice(st) : raw.slice(st, i2)).trim();
          };
          state.vidPack = {
            titles: grab('===TITLES===', '===HOOK===') || raw,
            hook: grab('===HOOK===', '===DESC===') || 'Начните сразу с главного результата в первые 3 секунды!',
            desc: grab('===DESC===', '===TAGS===') || topic,
            tags: grab('===TAGS===', null) || '#видео #shorts #reels #youtube'
          };
          $('vpTitles').textContent = state.vidPack.titles;
          $('vpHook').textContent = state.vidPack.hook;
          $('vpDesc').textContent = state.vidPack.desc;
          $('vpTags').textContent = state.vidPack.tags;
          $('vidPackBox').style.display = 'flex';
          showIsland('✅ Упаковка видео готова!');
        } catch (e) { showIsland('⚠️ Попробуйте ещё раз'); }
        finally { $('btnGenPack').disabled = false; }
      }

      function drawCover() {
        const c = $('coverCanvas'); if (!c || !state.coverSrc) return;
        const r = $('coverRatio').value;
        c.width = r === '16:9' ? 960 : (r === '9:16' ? 540 : 720);
        c.height = r === '16:9' ? 540 : (r === '9:16' ? 960 : 720);
        const ctx = c.getContext('2d'), img = new Image(); img.crossOrigin = 'anonymous';
        img.onload = () => {
          ctx.filter = $('coverFilter').value || 'none';
          const sc = Math.max(c.width / img.width, c.height / img.height);
          ctx.drawImage(img, (c.width - img.width * sc) / 2, (c.height - img.height * sc) / 2, img.width * sc, img.height * sc);
          ctx.filter = 'none';
          const txt = $('coverText').value.trim();
          if (txt) {
            ctx.fillStyle = 'rgba(9, 13, 26, 0.58)';
            ctx.fillRect(0, c.height - 115, c.width, 115);
            ctx.fillStyle = '#fff'; ctx.font = '800 44px Inter, sans-serif'; ctx.textAlign = 'center';
            ctx.fillText(txt.slice(0, 30), c.width / 2, c.height - 44);
          }
        };
        img.src = state.coverSrc;
      }

      function completeLogin(userObj) {
        state.user = userObj;
        if (!state.loginBonus) { state.credits += 50; state.loginBonus = true; burstConfetti(); showIsland('🎉 Добро пожаловать! +50 ✨'); }
        else showIsland('👋 С возвращением!');
        saveState(); closeModal('authModal');
      }

      /* =========================================================================
         7. ЕДИНЫЙ ОБРАБОТЧИК КЛИКОВ [data-act]
         ========================================================================= */
      document.addEventListener('click', (e) => {
        const el = e.target.closest('[data-act]');
        if (!el) return;
        const act = el.getAttribute('data-act'), val = el.getAttribute('data-val') || '';
        if (act === 'backdrop' && e.target !== el) return;

        try {
          switch (act) {
            case 'tab': switchTab(val); break;
            case 'jump': closeModal('searchModal'); switchTab(val); break;
            case 'open-modal': openModal(val); break;
            case 'close-modal':
            case 'backdrop': closeModal(val); break;
            case 'open-drawer': openDrawer(); break;
            case 'close-drawer': closeDrawer(); break;
            case 'toggle-theme': {
              const isL = document.documentElement.classList.toggle('light');
              document.documentElement.classList.toggle('dark', !isL);
              safeStore.set('nx_theme', isL ? 'light' : 'dark');
              showIsland(isL ? '☀️ Светлая тема' : '🌙 Тёмная тема');
              break;
            }
            case 'toggle-device': {
              const cur = document.documentElement.getAttribute('data-device');
              manualDevice = cur === 'desktop' ? 'mobile' : 'desktop';
              applyDevice(); closeDrawer();
              showIsland(manualDevice === 'desktop' ? '💻 Режим компьютера' : '📱 Режим телефона');
              break;
            }
            case 'open-auth':
              if (state.user) {
                $('profName').textContent = state.user.name || state.user.email;
                $('profAvatar').textContent = (state.user.name || 'N')[0].toUpperCase();
                $('profMeta').textContent = `${state.plan} · ✨ ${state.credits}`;
                openModal('profileModal');
              } else openModal('authModal');
              break;

            /* Чат */
            case 'set-role': state.activeRole = Number(val); renderAll(); showIsland('Помощник: ' + state.roles[state.activeRole].name); break;
            case 'save-role': {
              const n = $('newRoleName').value.trim(), p = $('newRolePrompt').value.trim();
              if (!n || !p) { showIsland('✍️ Заполните название и описание'); break; }
              state.roles.push({ name: n, prompt: p }); state.activeRole = state.roles.length - 1;
              $('newRoleName').value = ''; $('newRolePrompt').value = '';
              saveState(); closeModal('roleModal'); showIsland('✨ Помощник создан!'); break;
            }
            case 'starter': {
              const map = {
                text: 'Напиши яркий, живой пост для Telegram про то, как нейросети экономят 2 часа каждый день.',
                idea: 'Придумай 10 крутых и необычных идей для коротких видео Shorts / Reels, которые легко снять дома.',
                code: 'Напиши простой и красивый калькулятор на HTML/CSS/JS в одном файле.'
              };
              $('chatInput').value = map[val] || ''; $('chatInput').focus(); break;
            }
            case 'new-chat': state.chats.unshift({ id: 'c' + Date.now(), title: 'Новый чат', msgs: [] }); state.activeChat = 0; saveState(); showIsland('➕ Новый чат'); break;
            case 'open-chat': state.activeChat = Number(val); renderAll(); closeModal('historyModal'); break;
            case 'del-chat': state.chats.splice(Number(val), 1); if (!state.chats.length) state.chats.push({ id: 'c1', title: 'Новый чат', msgs: [] }); state.activeChat = 0; saveState(); break;
            case 'send-chat': sendChat(); break;
            case 'pick-photo': $('photoInput').click(); break;
            case 'pick-file': $('fileInput').click(); break;
            case 'clear-attach': state.attach = null; $('attachBar').style.display = 'none'; break;
            case 'voice-input': {
              const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
              if (!SR) { showIsland('🎙️ Голосовой ввод не поддерживается браузером'); break; }
              const rec = new SR(); rec.lang = 'ru-RU';
              rec.onstart = () => showIsland('🎙️ Слушаю вас...');
              rec.onresult = (ev) => { $('chatInput').value += (ev.results[0][0].transcript + ' '); showIsland('✅ Текст распознан'); };
              rec.start(); break;
            }
            case 'enhance-chat': {
              const t = $('chatInput').value.trim(); if (!t) break;
              showIsland('✨ Улучшаем запрос...');
              callAI('Сделай запрос более чётким и подробным. Верни только улучшенный текст на русском.', t).then((r) => { $('chatInput').value = r; showIsland('✅ Запрос улучшен'); }).catch(() => {});
              break;
            }
            case 'msg-copy': { const m = curChat().msgs[Number(val)]; if (m) copyText(m.text); break; }
            case 'msg-regen': { const u = [...curChat().msgs].reverse().find((m) => m.role === 'user'); if (u) sendChat(u.text); break; }
            case 'msg-tts': {
              const m = curChat().msgs[Number(val)];
              if (m && window.speechSynthesis) { speechSynthesis.cancel(); const u = new SpeechSynthesisUtterance(m.text.replace(/[*#`]/g, '')); u.lang = 'ru-RU'; speechSynthesis.speak(u); showIsland('🔊 Озвучиваем...'); }
              break;
            }
            case 'run-compare': {
              const q = $('cmpInput').value.trim(); if (!q || !sec.rateOk()) break;
              $('cmpFreeOut').innerHTML = '<div class="skeleton" style="height:80px;"></div>';
              $('cmpUltraOut').innerHTML = '<div class="skeleton" style="height:80px;"></div>';
              Promise.all([
                callAI('Ответь кратко в 2-3 предложениях на русском.', q),
                callAI('Дай глубокий, экспертный и структурированный ответ с примерами и эмодзи на русском.', q)
              ]).then(([a, b]) => { $('cmpFreeOut').innerHTML = renderMd(a); $('cmpUltraOut').innerHTML = renderMd(b); }).catch(() => showIsland('⚠️ Ошибка сравнения'));
              break;
            }

            /* Картинки */
            case 'img-idea': $('imgPrompt').value = val; renderAll(); showIsland('✨ Идея подставлена!'); break;
            case 'pick-ref': $('refInput').click(); break;
            case 'gen-img': generateImage(); break;
            case 'enhance-img': {
              const t = $('imgPrompt').value.trim(); if (!t) break;
              showIsland('✨ Улучшаем описание...');
              callAI('Сделай описание картинки более ярким и детальным. Верни только текст на русском.', t).then((r) => { $('imgPrompt').value = r; renderAll(); showIsland('✅ Готово'); }).catch(() => {});
              break;
            }
            case 'dl-img': if (state.lastImg) dlUrl(state.lastImg, 'nexus-image.png'); else showIsland('🎨 Сначала создайте картинку'); break;
            case 'open-cover': if (state.lastImg) { state.coverSrc = state.lastImg; openModal('coverModal'); drawCover(); } else showIsland('🎨 Сначала создайте картинку'); break;
            case 'share-img': copyText(location.href.split('?')[0]); showIsland('📤 Ссылка скопирована!'); break;
            case 'save-cover': {
              const url = $('coverCanvas').toDataURL('image/png');
              state.gallery.unshift({ url, title: '🖌️ Обложка: ' + ($('coverText').value || 'NEXUS') });
              saveState(); closeModal('coverModal'); showIsland('🖼️ Сохранено в «Мои работы»'); break;
            }
            case 'dl-cover': dlUrl($('coverCanvas').toDataURL('image/png'), 'nexus-cover.png'); break;

            /* Видео */
            case 'pick-video': $('videoInput').click(); break;
            case 'grab-frame': {
              const v = $('vidEl'); if (!v || !v.videoWidth) break;
              const c = document.createElement('canvas'); c.width = v.videoWidth; c.height = v.videoHeight;
              c.getContext('2d').drawImage(v, 0, 0, c.width, c.height);
              state.frameUrl = c.toDataURL('image/png');
              $('frameImg').src = state.frameUrl; $('frameBox').style.display = 'flex';
              state.gallery.unshift({ url: state.frameUrl, title: '📸 Стоп-кадр из видео' });
              saveState(); showIsland('📸 Стоп-кадр сохранён!'); break;
            }
            case 'dl-frame': if (state.frameUrl) dlUrl(state.frameUrl, 'nexus-frame.png'); break;
            case 'frame-to-cover': if (state.frameUrl) { state.coverSrc = state.frameUrl; openModal('coverModal'); drawCover(); } break;
            case 'gen-video-pack': generateVideoPack(); break;
            case 'copy-pack': if (state.vidPack?.[val]) copyText(state.vidPack[val]); break;
            case 'dl-pack-txt': if (state.vidPack) dlUrl(URL.createObjectURL(new Blob([`ЗАГОЛОВКИ:\n${state.vidPack.titles}\n\nХУК (3 СЕК):\n${state.vidPack.hook}\n\nОПИСАНИЕ:\n${state.vidPack.desc}\n\nХЕШТЕГИ:\n${state.vidPack.tags}`], { type: 'text/plain;charset=utf-8' })), 'nexus-video.txt'); break;

            /* Галерея */
            case 'gal-dl': { const it = state.gallery[Number(val)]; if (it) dlUrl(it.url, 'nexus-work.png'); break; }
            case 'gal-cover': { const it = state.gallery[Number(val)]; if (it) { state.coverSrc = it.url; openModal('coverModal'); drawCover(); } break; }
            case 'gal-del': state.gallery.splice(Number(val), 1); saveState(); break;
            case 'clear-gallery': state.gallery = []; saveState(); showIsland('🧹 Галерея очищена'); break;

            /* Тарифы и бонусы */
            case 'apply-promo': {
              const code = $('promoInput').value.trim().toUpperCase(); if (!code) break;
              if (state.usedPromos.includes(code)) { showIsland('⚠️ Промокод уже использован'); break; }
              const rws = { NEXUS2026: 30, START50: 50, DEMO: 15 };
              if (code === 'VIP10') { state.vip10 = true; state.usedPromos.push(code); saveState(); burstConfetti(); showIsland('🎉 Скидка -10% активирована!'); }
              else if (rws[code]) { state.credits += rws[code]; state.usedPromos.push(code); saveState(); burstConfetti(); showIsland(`🎉 +${rws[code]} ✨ начислено!`); }
              else { showIsland('❌ Промокод не найден'); break; }
              $('promoInput').value = ''; break;
            }
            case 'claim-bonus': {
              const today = new Date().toISOString().slice(0, 10);
              if (state.lastBonusDate === today) break;
              state.streak = state.streak >= 7 ? 1 : state.streak + 1;
              const rw = [5, 10, 15, 20, 25, 30, 35][state.streak - 1] || 5;
              state.credits += rw; state.lastBonusDate = today; saveState(); burstConfetti(); showIsland(`🎁 +${rw} ✨ за день ${state.streak}!`); break;
            }
            case 'buy-plan': {
              if (val === 'FREE') { showIsland('🆓 У вас уже активен FREE'); break; }
              const pr = val === 'ULTRA' ? (state.vip10 ? '1 161' : '1 290') : (state.vip10 ? '441' : '490');
              $('infoTitle').textContent = `💎 Подписка ${val}`;
              $('infoBody').textContent = `Тариф: ${val} (1 месяц)\nСтоимость: ${pr} ₽\nПолучатель: ${APP_CONFIG.MERCHANT.name} (${APP_CONFIG.MERCHANT.status})\nИНН: ${APP_CONFIG.MERCHANT.inn}\n\nДля оплаты напишите на ${APP_CONFIG.MERCHANT.email} или подключите платёжную ссылку ЮKassa / Robokassa.`;
              openModal('infoModal'); break;
            }

            /* Вход и Google OAuth 2.0 */
            case 'toggle-pass': { const p = $('authPass'); p.type = p.type === 'password' ? 'text' : 'password'; break; }
            case 'auth-switch':
              state.authMode = state.authMode === 'signup' ? 'login' : 'signup';
              $('authTitle').textContent = state.authMode === 'signup' ? '🚀 Создать аккаунт' : '🔑 Вход в аккаунт';
              $('authSubmitBtn').textContent = state.authMode === 'signup' ? 'Зарегистрироваться' : 'Войти';
              $('authPass2').style.display = state.authMode === 'signup' ? 'block' : 'none';
              $('authSwitchBtn').textContent = state.authMode === 'signup' ? 'Уже есть аккаунт? Войти' : 'Нет аккаунта? Создать';
              break;
            case 'auth-submit': {
              const em = $('authEmail').value.trim(), pw = $('authPass').value, pw2 = $('authPass2').value;
              if (!em || pw.length < 4) { showIsland('✍️ Введите Email и пароль (от 4 символов)'); break; }
              if (state.authMode === 'signup' && pw !== pw2) { showIsland('⚠️ Пароли не совпадают'); break; }
              completeLogin({ name: em.split('@')[0], email: em }); break;
            }
            case 'auth-google': {
              const cid = (safeStore.get('nx_gid') || APP_CONFIG.GOOGLE_CLIENT_ID || '').trim();
              const red = location.href.split('?')[0].split('#')[0];
              if (cid) location.href = `https://accounts.google.com/o/oauth2/v2/auth?client_id=${encodeURIComponent(cid)}&redirect_uri=${encodeURIComponent(red)}&response_type=token&scope=openid%20email%20profile&prompt=select_account`;
              else { $('gcfgBox').style.display = 'flex'; showIsland('⚙️ Укажите Google Client ID или нажмите «Демо-вход»'); }
              break;
            }
            case 'toggle-gcfg': $('gcfgBox').style.display = $('gcfgBox').style.display === 'none' ? 'flex' : 'none'; break;
            case 'save-gid': { const c = $('gClientId').value.trim(); if (c) { safeStore.set('nx_gid', c); showIsland('✅ Google Client ID сохранён'); } break; }
            case 'auth-demo': completeLogin({ name: 'Google Пользователь', email: 'user@gmail.com' }); break;
            case 'auth-tg': completeLogin({ name: 'Telegram Пользователь', email: '@nexus' }); break;
            case 'auth-logout': state.user = null; saveState(); closeModal('profileModal'); showIsland('👋 Вы вышли из аккаунта'); break;

            /* Документы */
            case 'legal': {
              const docs = {
                oferta: { t: '📄 Публичная оферта', b: `Исполнитель: ${APP_CONFIG.MERCHANT.name} (${APP_CONFIG.MERCHANT.status}), ИНН ${APP_CONFIG.MERCHANT.inn}.\nДоступ к цифровым инструментам открывается мгновенно после оплаты.\nСвязь: ${APP_CONFIG.MERCHANT.email}` },
                privacy: { t: '🔒 Политика конфиденциальности', b: `Ваши чаты, картинки и настройки хранятся локально в вашем браузере.\nПо вопросам данных: ${APP_CONFIG.MERCHANT.email}` },
                refund: { t: '↩️ Политика возврата', b: `Возврат средств возможен в течение 14 дней по обращению на ${APP_CONFIG.MERCHANT.email}.` }
              };
              const d = docs[val] || docs.oferta; $('infoTitle').textContent = d.t; $('infoBody').textContent = d.b; openModal('infoModal'); break;
            }
          }
        } catch (err) { console.error(err); }
      });

      /* =========================================================================
         8. СОБЫТИЯ ПОЛЕЙ, ФАЙЛОВ И ГОРЯЧИЕ КЛАВИШИ
         ========================================================================= */
      $('chatModel').addEventListener('change', (e) => {
        const m = MODELS.find((x) => x.id === e.target.value);
        if (m && !hasTier(m.tier)) { e.target.value = state.model; showIsland('🔒 Доступно на тарифе ' + m.tier); switchTab('pricing'); return; }
        state.model = e.target.value;
      });
      $('chatInput').addEventListener('keydown', (e) => { if (e.key === 'Enter' && !e.shiftKey) { e.preventDefault(); sendChat(); } });
      $('imgPrompt').addEventListener('input', () => { $('imgCounter').textContent = `${$('imgPrompt').value.length} / 2000`; });
      $('imgModel').addEventListener('change', (e) => {
        if (e.target.value !== 'flux' && !hasTier('ULTRA')) { e.target.value = 'flux'; showIsland('👑 Доступно в тарифе ULTRA'); switchTab('pricing'); }
      });
      $('chkUnlimited').addEventListener('change', (e) => {
        if (!hasTier('ULTRA')) { e.target.checked = false; showIsland('🔓 Режим без ограничений открывается в 👑 ULTRA'); switchTab('pricing'); }
      });
      ['coverRatio', 'coverFilter', 'coverText'].forEach((id) => { $(id).addEventListener('input', drawCover); $(id).addEventListener('change', drawCover); });

      $('vidChecklist').addEventListener('change', (e) => {
        const i = e.target.getAttribute('data-chk'); if (i === null) return;
        state.checks[Number(i)] = e.target.checked; saveState();
      });

      function handleFileAttach(f) {
        if (!f) return;
        if (f.type.startsWith('image/')) {
          const img = new Image(), url = URL.createObjectURL(f);
          img.onload = () => {
            const sc = Math.min(1, 1024 / Math.max(img.width, img.height)), c = document.createElement('canvas');
            c.width = Math.round(img.width * sc); c.height = Math.round(img.height * sc);
            c.getContext('2d').drawImage(img, 0, 0, c.width, c.height);
            state.attach = { type: 'inline', mime: 'image/jpeg', base64: c.toDataURL('image/jpeg', 0.85).split(',')[1], name: f.name };
            $('attachName').textContent = '📷 Фото: ' + f.name; $('attachBar').style.display = 'flex'; URL.revokeObjectURL(url);
          };
          img.src = url;
        } else if (f.type === 'application/pdf') {
          const r = new FileReader();
          r.onload = () => { state.attach = { type: 'inline', mime: 'application/pdf', base64: String(r.result).split(',')[1], name: f.name }; $('attachName').textContent = '📄 PDF: ' + f.name; $('attachBar').style.display = 'flex'; };
          r.readAsDataURL(f);
        } else {
          const r = new FileReader();
          r.onload = () => { state.attach = { type: 'text', content: String(r.result), name: f.name }; $('attachName').textContent = '📎 Файл: ' + f.name; $('attachBar').style.display = 'flex'; };
          r.readAsText(f);
        }
      }
      $('photoInput').addEventListener('change', (e) => { handleFileAttach(e.target.files?.[0]); e.target.value = ''; });
      $('fileInput').addEventListener('change', (e) => { handleFileAttach(e.target.files?.[0]); e.target.value = ''; });
      $('refInput').addEventListener('change', (e) => { const f = e.target.files?.[0]; if (f) { state.refImg = f.name; renderAll(); showIsland('📎 Референс добавлен'); } e.target.value = ''; });

      $('videoInput').addEventListener('change', (e) => {
        const f = e.target.files?.[0]; if (!f) return;
        $('videoStage').innerHTML = `<video id="vidEl" src="${URL.createObjectURL(f)}" controls playsinline></video>`;
        $('btnGrabFrame').disabled = false;
        const v = $('vidEl');
        v.addEventListener('loadedmetadata', () => {
          const r = v.videoWidth / (v.videoHeight || 1);
          const fmt = r < 0.8 ? '📱 9:16' : (r > 1.3 ? '🖥️ 16:9' : '🟦 1:1');
          const s = Math.floor(v.duration || 0);
          $('vidMetaTxt').textContent = `${fmt} · ${Math.floor(s / 60)}:${s % 60 < 10 ? '0' : ''}${s % 60}`;
          $('vidMetaTxt').style.display = 'inline-flex';
        });
        e.target.value = '';
      });

      /* Горячие клавиши на ПК */
      document.addEventListener('keydown', (e) => {
        if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === 'k') { e.preventDefault(); openModal('searchModal'); }
        if (e.key === 'Escape') { document.querySelectorAll('.modal-bg.open').forEach((m) => m.classList.remove('open')); closeDrawer(); }
      });

      /* Старт */
      if (safeStore.get('nx_theme') === 'light') { document.documentElement.classList.add('light'); document.documentElement.classList.remove('dark'); }
      applyDevice();
      sec.verify();
      renderAll();
    });
  </script>
</body>
</html>
```
