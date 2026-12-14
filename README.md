<html lang="ru" data-bs-theme="light">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="default">
    <meta name="apple-mobile-web-app-title" content="Считаю смету">
    <meta name="application-name" content="Считаю смету">
    <title>Считаю смету</title>

    <link rel="dns-prefetch" href="//flyiflyjtjbgxcmyunfo.supabase.co">
    <link rel="preconnect" href="https://flyiflyjtjbgxcmyunfo.supabase.co" crossorigin>

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700&display=swap" rel="stylesheet">

    <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js"></script>

    <style>
    :root {
        --font-sans: "Montserrat", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
        --brand: #3F4A5A;
        --brand-dark: #2C3542;
        --accent: #C0503C;
        --accent-dark: #9E3D2C;
        --accent-light: #F8E5E0;
        --bg-main: #F5F7FA;
    }
    body { font-family: var(--font-sans); background: var(--bg-main); margin: 0; }

    @keyframes fadeInUp { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
    @keyframes ripple { to { transform: scale(4); opacity: 0; } }
    @keyframes pop { 0% { transform: scale(0.95); opacity: 0; } 50% { transform: scale(1.02); } 100% { transform: scale(1); opacity: 1; } }
    @keyframes shake { 0%, 100% { transform: translateX(0); } 25% { transform: translateX(-4px); } 75% { transform: translateX(4px); } }
    @keyframes pulse { 0%, 100% { transform: scale(1); } 50% { transform: scale(1.05); } }

    .btn { position: relative; overflow: hidden; transition: all 0.2s ease; -webkit-tap-highlight-color: transparent; }
    .btn::before { content: ''; position: absolute; top: 50%; left: 50%; width: 5px; height: 5px; background: rgba(255,255,255,0.5); border-radius: 50%; transform: translate(-50%, -50%) scale(0); opacity: 0; pointer-events: none; }
    .btn:active::before { animation: ripple 0.5s ease-out; }
    .btn:active { transform: scale(0.97); }
    .btn-brand:active, .btn-accent:active, .btn-danger:active { filter: brightness(0.9); }

    .modal.fade .modal-dialog { transition: transform 0.25s ease, opacity 0.25s ease; }
    .modal.show .modal-dialog { animation: pop 0.3s ease-out; }

    .card-soft { background: #fff; border: 1px solid #e3e6ed; border-radius: 10px; margin-bottom: 18px; transition: box-shadow 0.2s ease, transform 0.15s ease; }
    .card-soft:hover { box-shadow: 0 2px 12px rgba(0,0,0,0.04); }
    .client-row { transition: background 0.15s, transform 0.15s; }
    .client-row:active { transform: scale(0.99); }
    .actions-wrapper .btn:active { transform: scale(0.9); }
    .app-toast { animation: fadeInUp 0.3s ease-out; }
    .shaking { animation: shake 0.3s ease; }
    .pulse-highlight { animation: pulse 0.5s ease; }

    #github-banner, .github-banner, .github-fork-ribbon,
    .project-title, .repository-name, .site-title, .repo-name,
    .repo-header, .repository-header,
    a[href*="github.io"],
    a[href*="505kotenko.github.io"],
	a[href*="считаюсмету.рф"],
    a[href*="xn--80akhrwcfej6azf.xn--p1ai"],
    a[href*="trubachevivansergeevich-rgb.github.io"] {
        display: none !important; visibility: hidden !important;
        height: 0 !important; overflow: hidden !important;
    }

    #splashScreen {
        position: fixed; top: 0; left: 0; width: 100%; height: 100%;
        background: #fff; z-index: 10000; display: flex; flex-direction: column;
        align-items: center; justify-content: center; transition: opacity 0.3s ease;
    }
    #splashScreen img { max-width: 200px; margin-bottom: 20px; border-radius: 12px; }
    #splashScreen.fade-out { opacity: 0; pointer-events: none; }

    .desktop-topbar { display: flex; gap: 8px; width: 100%; padding: 10px 15px; margin-bottom: 12px; max-width: 1100px; margin-left: auto; margin-right: auto; box-sizing: border-box; flex-wrap: wrap; align-items: center; }
    .mobile-topbar { display: none; justify-content: space-between; align-items: center; padding: 10px 15px; background: #fff; border-bottom: 1px solid #e3e6ed; position: relative; gap: 15px; }
    .mobile-topbar .right-actions { display: flex; gap: 6px; flex-wrap: wrap; justify-content: flex-end; }

    .btn-brand { background: var(--brand); border-color: var(--brand); color: #fff; }
    .btn-brand:hover { background: var(--brand-dark); border-color: var(--brand-dark); color: #fff; }
    .btn-accent { background: var(--accent); border-color: var(--accent); color: #fff; }
    .btn-accent:hover { background: var(--accent-dark); border-color: var(--accent-dark); color: #fff; }
    .btn-outline-green { background-color: transparent; border-color: #198754; color: #198754; }
    .btn-outline-green:hover { background-color: #198754; color: #fff; }
    .btn-outline-danger { border-color: var(--accent); color: var(--accent); }
    .btn-outline-danger:hover { background-color: var(--accent); border-color: var(--accent); color: #fff; }
    .btn-link { color: var(--accent); text-decoration: none; }
    .btn-link:hover { color: var(--accent-dark); text-decoration: underline; }
    .text-primary { color: var(--brand) !important; }
    .btn-settings { background-color: var(--brand); border-color: var(--brand); color: #fff; }
    .btn-settings:hover { background-color: var(--brand-dark); border-color: var(--brand-dark); color: #fff; }

    .btn-yellow { background: #f5b007; border-color: #f5b007; color: #1a1d29; font-weight: 600; }
    .btn-yellow:hover { background: #e0a100; border-color: #e0a100; color: #1a1d29; }

    .export-btn { min-width: 90px; }

    .section-title { font-size: 16px; font-weight: 600; color: #1a1d29; margin: 20px auto 12px; padding-bottom: 6px; border-bottom: 2px solid #eef0f4; max-width: 1100px; padding-left: 15px; padding-right: 15px; box-sizing: border-box; }

    .sub-badge { font-size: 12px; padding: 4px 10px; border-radius: 6px; font-weight: 600; text-align: center; cursor: pointer; transition: filter 0.15s; }
    .sub-badge:hover { filter: brightness(0.95); }
    .sub-badge.trial { background: #fff3cd; color: #856404; border: 1px solid #ffe69c; }
    .sub-badge.active { background: var(--accent-light); color: var(--accent-dark); border: 1px solid #e8c4bc; }
    .sub-badge.expired { background: #f8d7da; color: #842029; border: 1px solid #f5c2c7; }

    .estimate-wrap { padding: 0 15px 20px; max-width: 1100px; margin: 0 auto; }
    .card-soft .card-head { display: flex; align-items: center; gap: 10px; padding: 14px 18px; border-bottom: 1px solid #eef0f4; font-weight: 600; color: #1a1d29; }
    .card-soft .card-body-soft { padding: 18px; }

    .estimate-header-card { position: relative; overflow: hidden; }
    .estimate-header-card::before { content: ""; position: absolute; right: 0; top: 0; width: 260px; height: 100%; background: linear-gradient(120deg, rgba(192,80,60,.08), rgba(192,80,60,.02)); pointer-events: none; }
    .estimate-meta { display: flex; align-items: center; gap: 8px; font-size: 14px; color: #4a4f5c; flex-wrap: wrap; }
    .estimate-meta input[type="date"] { border: 1px solid var(--accent); border-radius: 6px; padding: 4px 8px; font-size: 14px; color: var(--accent); font-weight: 600; }
    .estimate-meta input:focus { outline: none; border-color: var(--accent); box-shadow: 0 0 0 3px rgba(192,80,60,.15); }
    .estimate-title-input { width: 100%; border: none; font-size: 24px; font-weight: 700; color: #1a1d29; padding: 6px 0; background: transparent; }
    .estimate-title-input:focus { outline: none; }

    .estimate-table { width: 100%; border-collapse: collapse; font-size: 14px; }
    .estimate-table th { background: #f5f7fa; color: #4a4f5c; font-weight: 600; font-size: 12px; text-transform: uppercase; letter-spacing: .03em; padding: 10px 12px; text-align: left; border-bottom: 1px solid #e3e6ed; }
    .estimate-table td { padding: 10px 12px; border-bottom: 1px solid #eef0f4; vertical-align: middle; }
    .estimate-table .num { text-align: right; white-space: nowrap; }
    .estimate-table .actions { text-align: right; width: 130px; }

    .catalog-table th:nth-child(1) { width: 40%; }
    .catalog-table th:nth-child(2) { width: 20%; }
    .catalog-table th:nth-child(3) { width: 15%; text-align: center; }
    .catalog-table th:nth-child(4) { width: 10%; text-align: right; }
    .catalog-table th:nth-child(5) { width: 15%; text-align: center; }
    .catalog-table td:nth-child(3) { text-align: center; }
    .catalog-table td:nth-child(4) { text-align: right; }
    .catalog-table td:nth-child(5) { text-align: center; }

    .block-header-container { background-color: #f8fbff; border: 1px solid #e3e6ed; border-left: 4px solid var(--accent); border-radius: 8px; padding: 12px 16px; }
    .block-title { display: flex; align-items: center; gap: 8px; font-weight: 700; color: #1a1d29; font-size: 15px; flex-wrap: wrap; }
    .block-title i { color: var(--accent); }
    .block-title .badge-sum { background-color: #f5f7fa; color: #4a4f5c; border: 1px solid #e3e6ed; }
    .block-actions { display: flex; gap: 8px; }

    .item-in-block td:first-child { padding-left: 38px; position: relative; }
    .item-in-block td:first-child::before { content: "\2514"; position: absolute; left: 18px; color: #b8c0cf; font-size: 16px; }
    .item-index { display: inline-block; min-width: 28px; color: #9aa0ac; font-size: 12px; font-weight: 600; margin-right: 6px; }

    .toolbar { display: flex; flex-wrap: wrap; gap: 8px; padding: 12px 18px; background: #fff; border: 1px solid #e3e6ed; border-radius: 10px; margin-bottom: 18px; }

    .totals-row { display: flex; justify-content: space-between; align-items: center; padding: 8px 0; font-size: 14px; gap: 8px; flex-wrap: wrap; }
    .totals-row.total-final { border-top: 2px solid #1a1d29; margin-top: 8px; padding-top: 12px; font-size: 18px; font-weight: 700; }

    .discount-input { width: 100px; }
    .discount-type { width: 70px; }

    .modal-header { border-bottom: 1px solid #eef0f4; }
    .modal-footer { border-top: 1px solid #eef0f4; }
    .form-divider { display: flex; align-items: center; gap: 12px; color: #9aa0ac; font-size: 12px; text-transform: uppercase; letter-spacing: .05em; margin: 16px 0 12px; }
    .form-divider::before, .form-divider::after { content: ""; flex: 1; height: 1px; background: #eef0f4; }

    .app-toast { position: fixed; bottom: 20px; right: 20px; z-index: 2000; background: #1a1d29; color: #fff; padding: 12px 18px; border-radius: 8px; font-size: 14px; opacity: 0; transform: translateY(12px); transition: all .25s; pointer-events: none; max-width: calc(100% - 40px); }
    .app-toast.show { opacity: 1; transform: translateY(0); }

    .saved-table { width: 100%; border-collapse: collapse; font-size: 14px; }
    .saved-table th { background: #f5f7fa; color: #4a4f5c; font-weight: 600; font-size: 12px; text-transform: uppercase; letter-spacing: .03em; padding: 10px 12px; text-align: left; border-bottom: 1px solid #e3e6ed; }
    .saved-table td { padding: 10px 12px; border-bottom: 1px solid #eef0f4; }
    .saved-table tr:hover td { background: #fafbfd; }
    .saved-table .actions { text-align: right; white-space: nowrap; }
    .saved-empty { text-align: center; color: #9aa0ac; padding: 30px; font-style: italic; }

    .actions-vertical { display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 4px; }
    .actions-vertical .btn { width: 30px; height: 30px; padding: 0; display: flex; align-items: center; justify-content: center; margin: 0; font-size: 11px; border-radius: 6px; }

    .client-row { display: flex; justify-content: space-between; align-items: center; padding: 12px 14px; border-bottom: 1px solid #eef0f4; gap: 10px; cursor: pointer; }
    .client-row:last-child { border-bottom: none; }
    .client-row:hover { background: var(--accent-light); transform: translateX(2px); }
    .client-row-info { flex: 1; min-width: 0; }
    .client-row-name { font-weight: 600; color: #1a1d29; margin-bottom: 2px; }
    .client-row-sub { font-size: 12px; color: #9aa0ac; }
    .client-row-actions { display: flex; gap: 4px; flex-shrink: 0; align-items: center; }
    .client-row-chevron { color: var(--accent); font-size: 14px; margin-left: 4px; opacity: 0.7; }

    .clients-hint { background: #f8f9fa; border: 1px dashed #d5dae3; border-radius: 8px; padding: 8px 12px; font-size: 12px; color: #6c757d; margin-bottom: 12px; }
    .clients-hint i { color: var(--accent); }

    .client-estimate-row { display: flex; justify-content: space-between; align-items: center; padding: 8px 12px; border-bottom: 1px solid #eef0f4; gap: 8px; }
    .client-estimate-row:last-child { border-bottom: none; }
    .client-estimate-row:hover { background: #fafbfd; }

    .client-block { display: flex; justify-content: space-between; align-items: center; gap: 10px; flex-wrap: wrap; }
    .client-block-info { flex: 1; min-width: 0; }
    .client-block-name { font-weight: 600; color: #1a1d29; }
    .client-block-sub { font-size: 12px; color: #9aa0ac; }
    .client-block-actions { display: flex; gap: 6px; align-items: center; flex-shrink: 0; }

    .existing-client-row { display: flex; justify-content: space-between; align-items: center; padding: 10px 14px; border-bottom: 1px solid #eef0f4; cursor: pointer; transition: background 0.15s; }
    .existing-client-row:hover { background: var(--accent-light); }
    .existing-client-row:last-child { border-bottom: none; }

    #pdfPreviewContainer { background: #525659; padding: 10px; border-radius: 8px; overflow: auto; height: calc(100vh - 200px); -webkit-overflow-scrolling: touch; text-align: center; }
    #pdfPreviewContainer canvas { display: block; margin: 0 auto 10px auto; box-shadow: 0 2px 10px rgba(0,0,0,0.4); background: #fff; }
    #pdfPreviewContainer .pdf-loading { color: #fff; padding: 40px 20px; text-align: center; }

    #profileModal { z-index: 1080 !important; }
    #confirmModal { z-index: 2000 !important; }
    #confirmModal + .modal-backdrop { z-index: 1990 !important; }
    #profLogoPreviewWrap .btn { min-height: 38px; }

    .btn-outline-brand { background: transparent; border: 1px solid var(--brand); color: var(--brand); }
    .btn-outline-brand:hover { background: var(--brand); color: #fff; border-color: var(--brand); }
    .client-footer { display: flex; justify-content: space-between; align-items: center; gap: 12px; flex-wrap: wrap; padding: 14px 18px; border-top: 1px solid #eef0f4; background: #fbfcfd; }
    .client-footer-left, .client-footer-right { display: flex; gap: 8px; align-items: center; flex-wrap: wrap; }
    .client-footer-right { margin-left: auto; }

    .pricing-card { transition: transform 0.15s, box-shadow 0.15s; cursor: pointer; }
    .pricing-card:hover { transform: translateY(-2px); box-shadow: 0 4px 20px rgba(0,0,0,0.08); }

    @media (min-width: 992px) {
        .desktop-topbar, .section-title, .estimate-wrap, .sticky-group { max-width: 100% !important; padding-left: 24px; padding-right: 24px; }
        .estimate-table th, .estimate-table td { padding: 12px 16px; }
        #itemModal .modal-dialog, #clientModal .modal-dialog, #clientCardModal .modal-dialog, #settingsModal .modal-dialog, #clientsModal .modal-dialog { max-width: 900px; }
        main.estimate-wrap > section.card-soft { width: 100% !important; max-width: none !important; }
        main.estimate-wrap > section.card-soft > .card-body-soft, main.estimate-wrap > section.card-soft > #itemsContainer { width: 100% !important; max-width: none !important; box-sizing: border-box; }
        #itemsContainer, #itemsContainer > div, #itemsContainer .table-responsive { width: 100% !important; max-width: none !important; display: block !important; box-sizing: border-box; }
        #itemsContainer .estimate-table { width: 100% !important; min-width: 100% !important; table-layout: auto !important; }
        #itemsContainer .estimate-table th.col-name, #itemsContainer .estimate-table td.col-name { width: auto !important; min-width: 320px; }
        #itemsContainer .estimate-table th.col-unit, #itemsContainer .estimate-table td.col-unit { width: 80px; }
        #itemsContainer .estimate-table th.col-qty, #itemsContainer .estimate-table td.col-qty  { width: 90px; }
        #itemsContainer .estimate-table th.col-price, #itemsContainer .estimate-table td.col-price { width: 140px; }
        #itemsContainer .estimate-table th.col-sum, #itemsContainer .estimate-table td.col-sum   { width: 150px; }
        #itemsContainer .estimate-table th.actions, #itemsContainer .estimate-table td.actions   { width: 170px; text-align: center; }
    }

    @media (max-width: 767.98px) {
        .desktop-topbar { display: none !important; }
        .mobile-topbar { display: flex; }
        .section-title { font-size: 14px; margin: 15px auto 8px; }
        .estimate-wrap { padding: 0 10px 15px; }
        .card-soft .card-head { padding: 12px 14px; font-size: 14px; }
        .card-soft .card-body-soft { padding: 14px; }
        .estimate-title-input { font-size: 20px; }
        .estimate-meta input[type="date"] { font-size: 13px; }
        .toolbar { padding: 10px 14px; gap: 6px; }
        .toolbar .btn { font-size: 13px; flex: 1 1 45%; }
        .estimate-table { table-layout: fixed; width: 100%; font-size: 11px; }
        .estimate-table th, .estimate-table td { padding: 6px 2px; word-break: break-word; vertical-align: middle; }
        .estimate-table th.col-name, .estimate-table td.col-name { width: 40%; }
        .estimate-table th.col-qty, .estimate-table td.col-qty { width: 10%; text-align: center; font-size: 10px; }
        .estimate-table th.col-price-sum, .estimate-table td.col-price-sum { width: 25%; text-align: right; padding-right: 4px; }
        .estimate-table th.actions, .estimate-table td.actions { width: 25%; padding: 4px 0; text-align: center; }
        .estimate-table th.col-price-sum { font-size: 9px; line-height: 1.1; text-align: center; }
        .estimate-table th.col-price-sum .divider { display: block; border-top: 1px solid #ccc; margin: 2px auto; width: 80%; }
        .actions-wrapper { display: flex; flex-direction: row; flex-wrap: wrap; align-items: center; justify-content: center; gap: 3px; }
        .actions-wrapper .btn { width: 22px; height: 22px; padding: 0; display: flex; align-items: center; justify-content: center; margin: 0 !important; font-size: 9px; }
        .actions-wrapper .btn i { margin: 0 !important; }
        .estimate-table td.col-price-sum div { text-align: right; }
        .estimate-table td.col-price-sum .sum-val { border-top: 1px solid #eee; margin-top: 2px; padding-top: 2px; }
        .estimate-table .item-in-block td.col-name { padding-left: 20px; }
        .estimate-table .item-in-block td.col-name::before { left: 4px; }
        .block-header-container { padding: 10px; margin-top: 15px !important; }
        .block-title { font-size: 14px; }
        .block-actions { width: 100%; justify-content: space-between; margin-top: 8px; gap: 4px; }
        .block-actions .btn { flex: 1; font-size: 9px; padding: 3px 4px; min-height: 24px; }
        .block-actions .btn i { font-size: 10px; margin-right: 2px !important; }
        .saved-table th, .saved-table td { padding: 6px 4px; font-size: 11px; }
        .saved-table .btn { font-size: 10px; padding: 2px 6px; }
        .saved-table .actions { display: flex; flex-direction: column; gap: 4px; align-items: flex-end; }
        #pdfPreviewContainer { height: calc(100vh - 240px); }
        .offcanvas { max-width: 80vw; }
        .offcanvas-header { border-bottom: 1px solid #eef0f4; }
        .offcanvas-body { padding: 15px; }
        .offcanvas-body .btn { width: 100%; justify-content: flex-start; padding: 10px 15px; font-size: 14px; }
        .client-row { padding: 10px 12px; }
        .client-row-name { font-size: 13px; }
        .client-row-sub { font-size: 11px; }
        .client-row-actions .btn { padding: 2px 6px; font-size: 11px; }
        .client-row-chevron { font-size: 16px; }
        .client-block { flex-direction: column; align-items: stretch; }
        .client-block-actions { justify-content: flex-end; }
        .catalog-table th:nth-child(1) { width: 35%; }
        .catalog-table th:nth-child(2) { width: 20%; }
        .catalog-table th:nth-child(3) { width: 15%; }
        .catalog-table th:nth-child(4) { width: 15%; }
        .catalog-table th:nth-child(5) { width: 15%; }
        .client-footer { flex-direction: column-reverse; align-items: stretch; padding: 12px; }
        .client-footer-left, .client-footer-right { flex-direction: column; align-items: stretch; width: 100%; }
        .client-footer .btn { width: 100%; padding: 10px 14px; font-size: 14px; }
        .client-footer-left { order: 2; }
        .client-footer-right { order: 1; }
        .discount-input { width: 70px; }
        .discount-type { width: 60px; }
        .export-btn { min-width: 0; }
    }
</style>
	</head>
<body>

<div id="splashScreen">
    <img src="https://flyiflyjtjbgxcmyunfo.supabase.co/storage/v1/object/public/logo/icon.png" alt="Сметчик">
    <div class="spinner-border text-primary" role="status" style="width: 3rem; height: 3rem;">
        <span class="visually-hidden">Загрузка...</span>
    </div>
    <div class="mt-3 text-muted fw-semibold">Загружаем Считаю смету...</div>
</div>

<div class="mobile-topbar">
    <button class="btn btn-sm btn-brand" type="button" data-bs-toggle="offcanvas" data-bs-target="#mobileSidebar" aria-controls="mobileSidebar">
        <i class="fas fa-bars"></i>
    </button>
    <div class="right-actions">
        <button type="button" class="btn btn-sm btn-brand" id="btnSaveAsNewMobile" style="font-size: 11px;">
            <i class="fas fa-file-circle-plus"></i> Как новую
        </button>
        <button type="button" class="btn btn-sm btn-accent" id="btnExportPdfMobile">
            <i class="fas fa-file-pdf"></i> PDF
        </button>
        <button type="button" class="btn btn-sm btn-outline-green" id="btnExportExcelMobile">
            <i class="fas fa-file-excel"></i> Excel
        </button>
    </div>
</div>

<div class="offcanvas offcanvas-start" tabindex="-1" id="mobileSidebar" aria-labelledby="mobileSidebarLabel">
    <div class="offcanvas-header">
        <h5 class="offcanvas-title fw-bold" id="mobileSidebarLabel">Меню</h5>
        <button type="button" class="btn-close" data-bs-dismiss="offcanvas" aria-label="Закрыть"></button>
    </div>
    <div class="offcanvas-body">
        <div class="mb-4">
            <div class="text-muted small mb-1">Статус подписки:</div>
            <span class="sub-badge d-none" id="subBadgeMobile"></span>
        </div>
        <div class="d-flex flex-column gap-2">
            <button type="button" class="btn btn-accent" id="btnPricingMobile">
                <i class="fas fa-crown me-2"></i> Тарифы
            </button>
            <button type="button" class="btn btn-brand" id="btnClientsMobile">
                <i class="fas fa-users me-2"></i> Клиенты
            </button>
            <button type="button" class="btn btn-settings" data-bs-toggle="modal" data-bs-target="#settingsModal">
                <i class="fas fa-cog me-2"></i> Настройки
            </button>
            <button type="button" class="btn btn-brand d-none" id="btnProfileMobile" data-bs-toggle="modal" data-bs-target="#profileModal">
                <i class="fas fa-user-cog me-2"></i> Профиль
            </button>
            <button type="button" class="btn btn-brand" id="btnOpenSavedMobile">
                <i class="fas fa-folder-open me-2"></i> Сохранённые сметы
            </button>
        </div>
    </div>
</div>

<div class="desktop-topbar">
    <span class="sub-badge d-none" id="subBadge"></span>
    <button type="button" class="btn btn-sm btn-accent" id="btnPricing">
        <i class="fas fa-crown"></i> Тарифы
    </button>
    <button type="button" class="btn btn-sm btn-brand d-none" id="btnProfile" data-bs-toggle="modal" data-bs-target="#profileModal">
        <i class="fas fa-user-cog"></i> Профиль
    </button>
    <button type="button" class="btn btn-sm btn-brand" id="btnClients">
        <i class="fas fa-users"></i> Клиенты
    </button>
    <button type="button" class="btn btn-sm btn-settings" data-bs-toggle="modal" data-bs-target="#settingsModal">
        <i class="fas fa-cog"></i> Настройки
    </button>
    <button type="button" class="btn btn-sm btn-brand" id="btnOpenSaved">
        <i class="fas fa-folder-open"></i> Сохранённые сметы
    </button>
    <button type="button" class="btn btn-sm btn-brand ms-auto" id="btnSaveAsNew">
        <i class="fas fa-file-circle-plus"></i> Сохранить как новую
    </button>
    <button type="button" class="btn btn-sm btn-accent export-btn" id="btnExportPdf">
        <i class="fas fa-file-pdf"></i> PDF
    </button>
    <button type="button" class="btn btn-sm btn-outline-green export-btn" id="btnExportExcel">
        <i class="fas fa-file-excel"></i> Excel
    </button>
</div>

<div class="sticky-group d-flex gap-2 w-100 px-3 py-2" style="position: sticky; top: 0; z-index: 1030; background: var(--bg-main); border-bottom: 1px solid #e3e6ed; max-width: 1100px; margin: 0 auto;">
    <button type="button" class="btn btn-sm btn-brand flex-fill" id="btnPreview">
        <i class="far fa-eye"></i> Предпросмотр
    </button>
    <button type="button" class="btn btn-sm btn-outline-green flex-fill" id="btnSave">
        <i class="far fa-save"></i> Сохранить
    </button>
    <button type="button" class="btn btn-sm btn-outline-danger flex-fill" id="btnClearAll">
        <i class="far fa-trash-alt"></i> Очистить
    </button>
</div>

<main class="estimate-wrap mt-3">

    <section class="card-soft d-none" id="clientCard">
        <div class="card-head"><i class="fas fa-user-tie text-primary"></i> Клиент</div>
        <div class="card-body-soft">
            <div class="client-block">
                <div class="client-block-info">
                    <div class="client-block-name" id="clientBlockName">—</div>
                    <div class="client-block-sub" id="clientBlockSub"></div>
                </div>
                <div class="client-block-actions">
                    <button type="button" class="btn btn-sm btn-outline-secondary" id="btnEditClientInEstimate"><i class="fas fa-pen"></i> Изменить</button>
                    <button type="button" class="btn btn-sm btn-outline-danger" id="btnRemoveClientFromEstimate"><i class="far fa-trash-alt"></i> Убрать</button>
                </div>
            </div>
        </div>
    </section>

    <div class="section-title">Редактирование шапки сметы</div>

    <section class="card-soft estimate-header-card">
        <div class="card-body-soft position-relative">
            <div class="d-flex justify-content-between align-items-start flex-wrap gap-3">
                <div class="estimate-meta">
                    <span>№</span>
                    <input type="text" id="estimateNumber" style="width:70px" placeholder="Номер">
                    <button type="button" class="btn btn-link btn-sm p-0 text-decoration-none" id="btnAutoNumber" title="Автонумерация">
                        <i class="fas fa-magic"></i>
                    </button>
                    <span>от</span>
                    <input type="date" id="estimateDate" style="width:150px">
                </div>
            </div>
            <div class="d-flex align-items-center">
                <input type="text" class="estimate-title-input mt-3" id="estimateTitle" value="" placeholder="Название расчёта">
                <span id="dirtyBadge" class="badge bg-warning text-dark ms-2 d-none" title="Есть несохранённые изменения">●</span>
            </div>
            <div class="text-muted mt-1" style="font-size:13px">
                Клиент: <span id="clientName">— не выбран —</span>
                <button type="button" class="btn btn-link btn-sm p-0 ms-2" data-bs-toggle="modal" data-bs-target="#clientModal">Добавить / изменить</button>
            </div>
        </div>
    </section>

    <div class="section-title">Редактирование сметы</div>

    <div class="toolbar">
        <button type="button" class="btn btn-sm btn-accent" id="btnAddItem"><i class="fas fa-plus me-1"></i>Добавить позицию</button>
        <button type="button" class="btn btn-sm btn-brand" id="btnAddBlock"><i class="fas fa-folder-plus me-1"></i>Добавить блок</button>
        <button type="button" class="btn btn-sm btn-yellow" data-bs-toggle="modal" data-bs-target="#itemSelectModal"><i class="fas fa-list me-1"></i>Из номенклатуры</button>
    </div>

    <section class="card-soft">
        <div class="card-head flex-column align-items-start gap-2">
            <div class="d-flex w-100 align-items-center">
                <i class="fas fa-layer-group text-primary me-2"></i> Позиции сметы
                <span class="badge bg-light text-dark ms-auto" id="itemsCount">0</span>
            </div>
            <div class="d-flex w-100 align-items-center">
                <i class="fas fa-folder text-primary me-2"></i> Блоки
                <span class="badge bg-light text-dark ms-auto" id="blocksCount">0</span>
            </div>
        </div>
        <div id="itemsContainer" class="card-body-soft pt-3 pb-3"></div>
    </section>

    <section class="card-soft">
        <div class="card-head"><i class="fas fa-sigma text-primary"></i> Итого</div>
        <div class="card-body-soft">
            <div class="totals-row"><span>Сумма по позициям</span><span id="sumItems">0 ₽</span></div>
            <div class="totals-row">
                <span class="d-flex align-items-center gap-2">
                    <i class="fas fa-percent text-muted"></i>
                    Скидка
                </span>
                <span class="d-flex align-items-center gap-1 flex-wrap">
                    <input type="number" class="form-control form-control-sm text-end discount-input" id="discountValue" value="0" min="0" step="0.01" placeholder="0">
                    <select class="form-select form-select-sm discount-type" id="discountType">
                        <option value="percent">%</option>
                        <option value="rub">₽</option>
                    </select>
                    <span class="small text-muted ms-2" id="sumDiscount" style="min-width:80px; text-align:right;">0 ₽</span>
                </span>
            </div>
            <div class="totals-row" id="taxRow"><span id="taxLabel">Налог</span><span id="sumTax">0 ₽</span></div>
            <div class="totals-row total-final"><span>Итого к оплате</span><span id="sumTotal">0 ₽</span></div>
        </div>
    </section>

    <section class="card-soft">
        <div class="card-head"><i class="fas fa-file-invoice-dollar text-primary"></i> Условия оплаты и сроки</div>
        <div class="card-body-soft">
            <label class="form-label small text-muted">Условия оплаты</label>
            <textarea class="form-control mb-3" id="paymentTerms" rows="2" placeholder="Например: 50% предоплата, 50% по завершении работ"></textarea>
            <label class="form-label small text-muted">Сроки выполнения</label>
            <textarea class="form-control" id="deadlineTerms" rows="2" placeholder="Например: 30 рабочих дней с момента подписания"></textarea>
        </div>
    </section>

</main>

<div class="modal fade" id="pricingModal" tabindex="-1" aria-hidden="true">
    <div class="modal-dialog modal-lg modal-dialog-centered modal-fullscreen-sm-down">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title"><i class="fas fa-crown me-2 text-warning"></i>Тарифы</h5>
                <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
            </div>
            <div class="modal-body">
                <div id="pricingInfo" class="alert alert-warning d-none py-2"></div>
                <div class="row g-3">
                    <div class="col-md-6">
                        <div class="card h-100 pricing-card border-primary">
                            <div class="card-body d-flex flex-column">
                                <h5 class="card-title">Месяц</h5>
                                <p class="text-muted small mb-2">Доступ ко всем функциям на 30 дней</p>
                                <div class="display-6 fw-bold mb-1">399 ₽</div>
                                <div class="text-muted small mb-3">в месяц</div>
                                <button type="button" class="btn btn-brand mt-auto" data-plan="month">Выбрать</button>
                            </div>
                        </div>
                    </div>
                    <div class="col-md-6">
                        <div class="card h-100 pricing-card border-success">
                            <div class="card-body d-flex flex-column">
                                <h5 class="card-title">Год <span class="badge bg-success">−40%</span></h5>
                                <p class="text-muted small mb-2">Доступ ко всем функциям на 12 месяцев</p>
                                <div class="display-6 fw-bold mb-1">2 990 ₽</div>
                                <div class="text-muted small mb-3">в год</div>
                                <button type="button" class="btn btn-accent mt-auto" data-plan="year">Выбрать</button>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="text-muted small mt-3">
                    После оплаты подписка активируется автоматически. Чек приходит на e-mail.
                </div>
            </div>
        </div>
    </div>
</div>

<div class="modal fade" id="savedModal" tabindex="-1" aria-hidden="true">
    <div class="modal-dialog modal-lg modal-dialog-scrollable modal-fullscreen-sm-down">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title">Сохранённые сметы</h5>
                <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
            </div>
            <div class="modal-body">
                <div id="savedLoading" class="text-center text-muted py-4 d-none"><span class="spinner-border spinner-border-sm me-2"></span>Загружаем сметы…</div>
                <div class="table-responsive" id="savedTableWrap">
                    <table class="saved-table">
                        <thead><tr><th>Название</th><th>№</th><th>Дата</th><th class="actions">Действия</th></tr></thead>
                        <tbody id="savedBody"></tbody>
                    </table>
                </div>
            </div>
            <div class="modal-footer"><button type="button" class="btn btn-brand" data-bs-dismiss="modal">Закрыть</button></div>
        </div>
    </div>
</div>

<div class="modal fade" id="previewModal" tabindex="-1" aria-hidden="true">
    <div class="modal-dialog modal-xl modal-dialog-scrollable modal-fullscreen-sm-down">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title">Предпросмотр сметы</h5>
                <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
            </div>
            <div class="modal-body p-2">
                <div id="pdfPreviewContainer"><div class="pdf-loading"><span class="spinner-border spinner-border-sm me-2"></span>Загружаем предпросмотр…</div></div>
            </div>
            <div class="modal-footer justify-content-between flex-wrap gap-2">
                <div class="d-flex gap-2">
                    <button type="button" class="btn btn-sm btn-outline-secondary" id="previewZoomOut" title="Уменьшить"><i class="fas fa-search-minus"></i></button>
                    <button type="button" class="btn btn-sm btn-outline-secondary" id="previewZoomFit" title="По ширине"><i class="fas fa-arrows-alt-h"></i> По ширине</button>
                    <button type="button" class="btn btn-sm btn-outline-secondary" id="previewZoomIn" title="Увеличить"><i class="fas fa-search-plus"></i></button>
                </div>
                <div class="d-flex gap-2">
                    <button type="button" class="btn btn-link text-secondary" data-bs-dismiss="modal">Закрыть</button>
                    <button type="button" class="btn btn-brand" id="previewDownload"><i class="fas fa-download me-1"></i>Скачать PDF</button>
                </div>
            </div>
        </div>
    </div>
</div>

<div class="modal fade" id="blockModal" tabindex="-1" aria-hidden="true">
    <div class="modal-dialog modal-fullscreen-sm-down">
        <div class="modal-content">
            <div class="modal-header"><h5 class="modal-title" id="blockModalTitle">Новый блок</h5><button type="button" class="btn-close" data-bs-dismiss="modal"></button></div>
            <div class="modal-body">
                <label class="form-label small">Название блока *</label>
                <input class="form-control" id="blockName" placeholder="Например: Черновые работы">
                <div class="invalid-feedback">Введите название блока</div>
            </div>
            <div class="modal-footer">
                <button type="button" class="btn btn-link text-secondary" data-bs-dismiss="modal">Отменить</button>
                <button type="button" class="btn btn-brand" id="blockCreate">Сохранить</button>
            </div>
        </div>
    </div>
</div>

<div class="modal fade" id="itemModal" tabindex="-1" aria-hidden="true">
    <div class="modal-dialog modal-lg modal-dialog-scrollable modal-fullscreen-sm-down">
        <div class="modal-content">
            <div class="modal-header"><h5 class="modal-title" id="itemModalTitle">Позиция сметы</h5><button type="button" class="btn-close" data-bs-dismiss="modal"></button></div>
            <div class="modal-body">
                <div id="itemBlockInfo" class="alert alert-info d-none py-2 mb-3"></div>
                <div class="mb-3"><label class="form-label small">Наименование *</label><input class="form-control" id="itemName" placeholder="Товар, услуга или работа"><div class="invalid-feedback">Введите наименование</div></div>
                <div class="mb-3"><label class="form-label small">Описание</label><textarea class="form-control" id="itemDesc" rows="2"></textarea></div>
                <div class="mb-3"><label class="form-label small">Артикул</label><input class="form-control" id="itemSku" placeholder="Укажите артикул"></div>
                <div class="row g-2 mb-3">
                    <div class="col-6"><label class="form-label small">Ед. изм.</label>
                        <select class="form-select" id="itemUnit">
                            <option>шт</option><option>м²</option><option>м³</option><option>пог.м</option><option>кг</option><option>усл</option><option>час</option><option>рулон</option><option>комплект</option>
                        </select>
                    </div>
                    <div class="col-6"><label class="form-label small">Количество</label><input class="form-control" id="itemQty" type="number" value="1" min="0" step="0.01"></div>
                </div>
                <div class="form-divider"><span>Финансовая информация</span></div>
                <div class="row g-2">
                    <div class="col-6"><label class="form-label small">Цена</label><input class="form-control" id="itemPrice" type="number" value="0" min="0" step="0.01"></div>
                    <div class="col-6"><label class="form-label small">Себестоимость</label><input class="form-control" id="itemCost" type="number" value="0" min="0" step="0.01"></div>
                </div>
            </div>
            <div class="modal-footer flex-wrap">
                <button type="button" class="btn btn-yellow me-auto" id="itemFromCatalog"><i class="fas fa-list me-1"></i>Из номенклатуры</button>
                <button type="button" class="btn btn-link text-secondary" data-bs-dismiss="modal">Отменить</button>
                <button type="button" class="btn btn-brand" id="itemCreate">Создать строку</button>
            </div>
        </div>
    </div>
</div>

<div class="modal fade" id="clientModal" tabindex="-1" aria-hidden="true">
    <div class="modal-dialog modal-dialog-scrollable modal-fullscreen-sm-down">
        <div class="modal-content">
            <div class="modal-header"><h5 class="modal-title" id="clientModalTitle">Клиент сметы</h5><button type="button" class="btn-close" data-bs-dismiss="modal"></button></div>
            <div class="modal-body">
                <input type="hidden" id="editingClientDbId">
                <input type="hidden" id="clientModalMode" value="estimate">
                <div class="form-divider"><span>Контактное лицо</span></div>
                <div class="row g-2 mb-3">
                    <div class="col-4"><label class="form-label small">Фамилия</label><input class="form-control" id="cLastName"></div>
                    <div class="col-4"><label class="form-label small">Имя</label><input class="form-control" id="cFirstName"></div>
                    <div class="col-4"><label class="form-label small">Отчество</label><input class="form-control" id="cMiddleName"></div>
                </div>
                <div class="row g-2 mb-3">
                    <div class="col-6"><label class="form-label small">Телефон</label><input class="form-control" id="cPhone" type="tel"></div>
                    <div class="col-6"><label class="form-label small">E-mail</label><input class="form-control" id="cEmail" type="email"></div>
                </div>
                <div class="form-divider"><span>Организация</span></div>
                <div class="mb-3"><label class="form-label small">Название</label><input class="form-control" id="orgName"></div>
                <div class="mb-3"><label class="form-label small">Адрес</label><input class="form-control" id="orgAddress"></div>
                <div class="row g-2 mb-3">
                    <div class="col-6"><label class="form-label small">Телефон</label><input class="form-control" id="orgPhone"></div>
                    <div class="col-6"><label class="form-label small">E-mail</label><input class="form-control" id="orgEmail"></div>
                </div>
                <div class="row g-2 mb-3">
                    <div class="col-4"><label class="form-label small">ИНН</label><input class="form-control" id="orgInn" maxlength="12"></div>
                    <div class="col-4"><label class="form-label small">КПП</label><input class="form-control" id="orgKpp" maxlength="9"></div>
                    <div class="col-4"><label class="form-label small">ОГРН</label><input class="form-control" id="orgOgrn" maxlength="15"></div>
                </div>
                <div class="form-divider"><span>Банк</span></div>
                <div class="row g-2 mb-3">
                    <div class="col-6"><label class="form-label small">Счет</label><input class="form-control" id="bankAccount" maxlength="20"></div>
                    <div class="col-6"><label class="form-label small">Банк</label><input class="form-control" id="bankName"></div>
                </div>
                <div class="row g-2">
                    <div class="col-6"><label class="form-label small">Корр. счет</label><input class="form-control" id="bankCorr" maxlength="20"></div>
                    <div class="col-6"><label class="form-label small">БИК</label><input class="form-control" id="bankBik" maxlength="9"></div>
                </div>
            </div>
            <div class="modal-footer client-footer">
                <div class="client-footer-left">
                    <button type="button" class="btn btn-outline-brand btn-sm" id="btnPickExistingClient"><i class="fas fa-address-book me-1"></i>Из существующих</button>
                    <button type="button" class="btn btn-outline-green btn-sm d-none" id="btnSaveClientAsNew"><i class="fas fa-copy me-1"></i>Как нового</button>
                </div>
                <div class="client-footer-right">
                    <button type="button" class="btn btn-outline-secondary" data-bs-dismiss="modal">Отменить</button>
                    <button type="button" class="btn btn-accent" id="clientSave">Применить к смете</button>
                </div>
            </div>
        </div>
    </div>
</div>

<div class="modal fade" id="clientsModal" tabindex="-1" aria-hidden="true">
    <div class="modal-dialog modal-lg modal-dialog-scrollable modal-fullscreen-sm-down">
        <div class="modal-content">
            <div class="modal-header"><h5 class="modal-title">Клиенты</h5><button type="button" class="btn-close" data-bs-dismiss="modal"></button></div>
            <div class="modal-body">
                <div class="clients-hint"><i class="fas fa-info-circle me-1"></i>Нажмите на клиента, чтобы открыть его карточку</div>
                <div class="d-flex gap-2 mb-3 flex-wrap align-items-center">
                    <button type="button" class="btn btn-sm btn-accent" id="btnAddClient"><i class="fas fa-plus me-1"></i>Добавить клиента</button>
                    <div class="flex-grow-1" style="min-width:200px"><input type="search" class="form-control form-control-sm" id="clientsSearch" placeholder="Поиск по имени или организации…"></div>
                    <span class="text-muted small" id="clientsCount"></span>
                </div>
                <div id="clientsListWrap">
                    <div class="text-center text-muted py-4" id="clientsLoading"><span class="spinner-border spinner-border-sm me-2"></span>Загружаем клиентов…</div>
                    <div id="clientsList"></div>
                </div>
            </div>
            <div class="modal-footer"><button type="button" class="btn btn-brand" data-bs-dismiss="modal">Закрыть</button></div>
        </div>
    </div>
</div>

<div class="modal fade" id="clientCardModal" tabindex="-1" aria-hidden="true">
    <div class="modal-dialog modal-lg modal-dialog-scrollable modal-fullscreen-sm-down">
        <div class="modal-content">
            <div class="modal-header"><h5 class="modal-title" id="clientCardModalTitle">Карточка клиента</h5><button type="button" class="btn-close" data-bs-dismiss="modal"></button></div>
            <div class="modal-body">
                <div id="clientCardError" class="alert alert-danger d-none py-2"></div>
                <div id="clientCardSuccess" class="alert alert-success d-none py-2"></div>
                <input type="hidden" id="clientCardId">
                <div class="form-divider"><span>Контактное лицо</span></div>
                <div class="row g-2 mb-3">
                    <div class="col-4"><label class="form-label small">Фамилия</label><input class="form-control" id="ccLastName"></div>
                    <div class="col-4"><label class="form-label small">Имя</label><input class="form-control" id="ccFirstName"></div>
                    <div class="col-4"><label class="form-label small">Отчество</label><input class="form-control" id="ccMiddleName"></div>
                </div>
                <div class="row g-2 mb-3">
                    <div class="col-6"><label class="form-label small">Телефон</label><input class="form-control" id="ccPhone" type="tel"></div>
                    <div class="col-6"><label class="form-label small">E-mail</label><input class="form-control" id="ccEmail" type="email"></div>
                </div>
                <div class="form-divider"><span>Организация</span></div>
                <div class="mb-3"><label class="form-label small">Название</label><input class="form-control" id="ccOrgName"></div>
                <div class="mb-3"><label class="form-label small">Адрес</label><input class="form-control" id="ccOrgAddress"></div>
                <div class="row g-2 mb-3">
                    <div class="col-6"><label class="form-label small">Телефон орг.</label><input class="form-control" id="ccOrgPhone"></div>
                    <div class="col-6"><label class="form-label small">E-mail орг.</label><input class="form-control" id="ccOrgEmail"></div>
                </div>
                <div class="row g-2 mb-3">
                    <div class="col-4"><label class="form-label small">ИНН</label><input class="form-control" id="ccOrgInn" maxlength="12"></div>
                    <div class="col-4"><label class="form-label small">КПП</label><input class="form-control" id="ccOrgKpp" maxlength="9"></div>
                    <div class="col-4"><label class="form-label small">ОГРН</label><input class="form-control" id="ccOrgOgrn" maxlength="15"></div>
                </div>
                <div class="form-divider"><span>Банк</span></div>
                <div class="row g-2 mb-3">
                    <div class="col-6"><label class="form-label small">Счет</label><input class="form-control" id="ccBankAccount" maxlength="20"></div>
                    <div class="col-6"><label class="form-label small">Банк</label><input class="form-control" id="ccBankName"></div>
                </div>
                <div class="row g-2 mb-3">
                    <div class="col-6"><label class="form-label small">Корр. счет</label><input class="form-control" id="ccBankCorr" maxlength="20"></div>
                    <div class="col-6"><label class="form-label small">БИК</label><input class="form-control" id="ccBankBik" maxlength="9"></div>
                </div>
                <div class="form-divider"><span>Сметы с этим клиентом</span></div>
                <div id="clientEstimatesList"><div class="text-center text-muted py-3"><span class="spinner-border spinner-border-sm me-2"></span>Загружаем сметы…</div></div>
            </div>
            <div class="modal-footer client-footer">
                <div class="client-footer-left"></div>
                <div class="client-footer-right">
                    <button type="button" class="btn btn-outline-secondary" data-bs-dismiss="modal">Закрыть</button>
                    <button type="button" class="btn btn-accent" id="clientCardSaveBtn">Сохранить</button>
                </div>
            </div>
        </div>
    </div>
</div>

<div class="modal fade" id="pickExistingClientModal" tabindex="-1" aria-hidden="true">
    <div class="modal-dialog modal-lg modal-dialog-scrollable modal-fullscreen-sm-down">
        <div class="modal-content">
            <div class="modal-header"><h5 class="modal-title">Выбрать клиента из базы</h5><button type="button" class="btn-close" data-bs-dismiss="modal"></button></div>
            <div class="modal-body">
                <div class="mb-3"><input type="search" class="form-control form-control-sm" id="pickExistingSearch" placeholder="Поиск по имени или организации…"></div>
                <div id="pickExistingList"></div>
            </div>
            <div class="modal-footer"><button type="button" class="btn btn-link text-secondary" data-bs-dismiss="modal">Закрыть</button></div>
        </div>
    </div>
</div>

<div class="modal fade" id="settingsModal" tabindex="-1" aria-hidden="true">
    <div class="modal-dialog modal-lg modal-dialog-scrollable modal-fullscreen-sm-down">
        <div class="modal-content">
            <div class="modal-header"><h5 class="modal-title">Настройки</h5><button type="button" class="btn-close" data-bs-dismiss="modal"></button></div>
            <div class="modal-body">
                <div class="form-divider"><span>Налоги</span></div>
                <div class="setting-row d-flex justify-content-between align-items-center">
                    <label class="form-label" for="taxToggleSwitch">Учитывать налог</label>
                    <div class="form-check form-switch"><input class="form-check-input" type="checkbox" role="switch" id="taxToggleSwitch" checked></div>
                </div>
                <div class="row g-2 align-items-end mt-2" id="taxFields">
                    <div class="col-7"><label class="form-label small">Название налога</label><input class="form-control" id="taxName" placeholder="УСН (6%)" value="УСН (6%)"></div>
                    <div class="col-3"><label class="form-label small">Ставка, %</label><input class="form-control" id="taxRate" type="number" value="6"></div>
                    <div class="col-2"><button type="button" class="btn btn-outline-success w-100" id="addTaxBtn"><i class="fas fa-check"></i></button></div>
                </div>
                <div class="form-divider mt-4"><span>Оформление PDF</span></div>
                <div class="setting-row d-flex justify-content-between align-items-center">
                    <label class="form-label" for="pdfBgColor">Цвет фона страницы</label>
                    <input type="color" class="form-control form-control-color" id="pdfBgColor" value="#FFFFFF" style="width: 60px; padding: 2px;">
                </div>
                <div class="setting-row d-flex flex-column align-items-start gap-2 mt-2">
                    <label class="form-label" for="pdfLogoSize">Размер логотипа, мм</label>
                    <input type="range" class="form-range" id="pdfLogoSize" min="30" max="120" step="5" value="60" style="width: 100%;">
                    <small class="text-muted" id="pdfLogoSizeLabel">60 мм</small>
                </div>
                <div class="setting-row d-flex flex-column align-items-start gap-2 mt-2">
                    <label class="form-label" for="pdfFontSelect">Шрифт в PDF</label>
                    <select class="form-select" id="pdfFontSelect">
                        <option value="montserrat">Montserrat</option>
                        <option value="helvetica">Arial (Helvetica)</option>
                        <option value="times">Times New Roman (Times)</option>
                    </select>
                    <small class="text-muted" id="pdfFontHint">Montserrat — фирменный. Arial и Times встроены в PDF.</small>
                </div>
                <div class="form-divider mt-4"><span>Формирование PDF</span></div>
                <div class="setting-row d-flex justify-content-between align-items-center"><label class="form-label" for="pdfShowLogo">Выводить логотип</label><div class="form-check form-switch"><input class="form-check-input" type="checkbox" role="switch" id="pdfShowLogo" checked></div></div>
                <div class="setting-row d-flex justify-content-between align-items-center"><label class="form-label" for="pdfShowDirector">Выводить ФИО руководителя</label><div class="form-check form-switch"><input class="form-check-input" type="checkbox" role="switch" id="pdfShowDirector" checked></div></div>
                <div class="setting-row d-flex justify-content-between align-items-center"><label class="form-label" for="pdfShowEmail">Выводить почту компании</label><div class="form-check form-switch"><input class="form-check-input" type="checkbox" role="switch" id="pdfShowEmail" checked></div></div>
                <div class="setting-row d-flex justify-content-between align-items-center"><label class="form-label" for="pdfShowPhone">Выводить телефон компании</label><div class="form-check form-switch"><input class="form-check-input" type="checkbox" role="switch" id="pdfShowPhone" checked></div></div>
                <div class="setting-row d-flex justify-content-between align-items-center"><label class="form-label" for="pdfShowBlocks">Выводить сумму по блокам</label><div class="form-check form-switch"><input class="form-check-input" type="checkbox" role="switch" id="pdfShowBlocks" checked></div></div>
                <div class="setting-row d-flex justify-content-between align-items-center"><label class="form-label" for="pdfShowItemPrice">Выводить стоимость в позициях</label><div class="form-check form-switch"><input class="form-check-input" type="checkbox" role="switch" id="pdfShowItemPrice" checked></div></div>
                <div class="setting-row d-flex justify-content-between align-items-center"><label class="form-label" for="pdfShowItemSum">Выводить сумму в позициях</label><div class="form-check form-switch"><input class="form-check-input" type="checkbox" role="switch" id="pdfShowItemSum" checked></div></div>
            </div>
            <div class="modal-footer"><button type="button" class="btn btn-brand" data-bs-dismiss="modal">Готово</button></div>
        </div>
    </div>
</div>

<div class="modal fade" id="itemSelectModal" tabindex="-1" aria-hidden="true">
    <div class="modal-dialog modal-xl modal-dialog-scrollable modal-fullscreen-sm-down">
        <div class="modal-content">
            <div class="modal-header"><h5 class="modal-title">Номенклатура</h5><button type="button" class="btn-close" data-bs-dismiss="modal"></button></div>
            <div class="modal-body">
                <div class="d-flex gap-2 mb-3 flex-wrap align-items-center">
                    <button type="button" class="btn btn-sm btn-yellow" id="btnCatalogAdd"><i class="fas fa-plus me-1"></i>Добавить в номенклатуру</button>
                    <div class="flex-grow-1" style="min-width:200px"><input type="search" class="form-control form-control-sm" id="catalogSearch" placeholder="Поиск по наименованию…"></div>
                    <span class="text-muted small" id="catalogCount"></span>
                </div>
                <div class="table-responsive">
                    <table class="estimate-table catalog-table">
                        <thead><tr><th>НАИМ.</th><th>АРТ.</th><th>Ед.</th><th class="num">Цена</th><th class="actions"></th></tr></thead>
                        <tbody id="catalogBody"></tbody>
                    </table>
                </div>
            </div>
            <div class="modal-footer"><button type="button" class="btn btn-brand" data-bs-dismiss="modal">Закрыть</button></div>
        </div>
    </div>
</div>

<div class="modal fade" id="catalogItemModal" tabindex="-1" aria-hidden="true">
    <div class="modal-dialog modal-dialog-scrollable modal-fullscreen-sm-down">
        <div class="modal-content">
            <div class="modal-header"><h5 class="modal-title" id="catalogItemModalTitle">Новая позиция номенклатуры</h5><button type="button" class="btn-close" data-bs-dismiss="modal"></button></div>
            <div class="modal-body">
                <div class="mb-3"><label class="form-label small">Наименование *</label><input class="form-control" id="catName" placeholder="Наименование"><div class="invalid-feedback">Введите наименование</div></div>
                <div class="mb-3"><label class="form-label small">Артикул</label><input class="form-control" id="catSku" placeholder="Артикул"></div>
                <div class="row g-2 mb-3">
                    <div class="col-6"><label class="form-label small">Ед. изм.</label>
                        <select class="form-select" id="catUnit">
                            <option>шт</option><option>м²</option><option>м³</option><option>пог.м</option><option>кг</option><option>усл</option><option>час</option><option>рулон</option><option>комплект</option>
                        </select>
                    </div>
                    <div class="col-6"><label class="form-label small">Цена</label><input class="form-control" id="catPrice" type="number" value="0" min="0" step="0.01"></div>
                </div>
            </div>
            <div class="modal-footer">
                <button type="button" class="btn btn-link text-secondary" data-bs-dismiss="modal">Отменить</button>
                <button type="button" class="btn btn-brand" id="catalogItemSave">Сохранить</button>
            </div>
        </div>
    </div>
</div>

<div class="modal fade" id="confirmModal" tabindex="-1" aria-hidden="true">
    <div class="modal-dialog modal-dialog-centered modal-sm">
        <div class="modal-content">
            <div class="modal-header bg-danger text-white"><h5 class="modal-title" id="confirmModalTitle">Подтверждение</h5><button type="button" class="btn-close btn-close-white" data-bs-dismiss="modal"></button></div>
            <div class="modal-body text-center py-4"><i class="fas fa-exclamation-triangle text-danger fa-3x mb-3"></i><div id="confirmModalMessage">Вы уверены?</div></div>
            <div class="modal-footer justify-content-center">
                <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Отмена</button>
                <button type="button" class="btn btn-danger" id="confirmModalBtn">Да, удалить</button>
            </div>
        </div>
    </div>
</div>

<div class="modal fade" id="clearConfirmModal" tabindex="-1" aria-hidden="true">
    <div class="modal-dialog modal-dialog-centered modal-sm">
        <div class="modal-content">
            <div class="modal-header bg-danger text-white"><h5 class="modal-title">Очистка</h5><button type="button" class="btn-close btn-close-white" data-bs-dismiss="modal"></button></div>
            <div class="modal-body text-center py-4"><i class="fas fa-exclamation-triangle text-danger fa-3x mb-3"></i><h6>Вы уверены, что хотите очистить все поля?</h6><p class="text-muted small mb-0">Сохранённые сметы в облаке останутся, но текущие изменения будут удалены.</p></div>
            <div class="modal-footer justify-content-center">
                <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Отмена</button>
                <button type="button" class="btn btn-danger" id="confirmClearBtn">Да, очистить</button>
            </div>
        </div>
    </div>
</div>

<div class="modal fade" id="authModal" tabindex="-1" data-bs-backdrop="static" data-bs-keyboard="false" aria-hidden="true">
    <div class="modal-dialog modal-dialog-centered modal-fullscreen-sm-down">
        <div class="modal-content">
            <div class="modal-header justify-content-center border-0 pb-0">
                <img src="https://flyiflyjtjbgxcmyunfo.supabase.co/storage/v1/object/public/logo/icon.png" alt="Logo" style="max-height: 80px; border-radius: 8px;">
            </div>
            <div class="modal-body pt-2">
                <h5 class="modal-title text-center mb-4" id="authTitle">Вход</h5>
                <div id="authError" class="alert alert-danger d-none py-2"></div>
                <div id="authInfo" class="alert alert-info d-none py-2"></div>
                <div class="mb-3"><label class="form-label small">E-mail</label><input type="email" class="form-control" id="authEmail" autocomplete="email" placeholder="you@example.com"></div>
                <div class="mb-3"><label class="form-label small">Пароль</label><input type="password" class="form-control" id="authPassword" autocomplete="current-password" placeholder="Минимум 8 символов"></div>
                <div class="d-flex justify-content-between align-items-center small">
                    <button type="button" class="btn btn-link p-0 text-decoration-none" id="authSwitchMode">Регистрация</button>
                    <button type="button" class="btn btn-link p-0 text-secondary text-decoration-none" id="authForgot">Забыли пароль?</button>
                </div>
            </div>
            <div class="modal-footer border-0"><button type="button" class="btn btn-brand w-100 py-2" id="authSubmit">Войти</button></div>
        </div>
    </div>
</div>

<div class="modal fade" id="profileModal" tabindex="-1" aria-hidden="true">
    <div class="modal-dialog modal-lg modal-dialog-scrollable modal-fullscreen-sm-down">
        <div class="modal-content">
            <div class="modal-header"><h5 class="modal-title">Настройки профиля</h5><button type="button" class="btn-close" data-bs-dismiss="modal"></button></div>
            <div class="modal-body">
                <div id="profileError" class="alert alert-danger d-none py-2"></div>
                <div id="profileSuccess" class="alert alert-success d-none py-2"></div>
                <div class="d-flex justify-content-between align-items-center mb-4 p-3 bg-light rounded border">
                    <div class="d-flex align-items-center gap-2 overflow-hidden">
                        <i class="fas fa-user-circle fa-2x text-secondary flex-shrink-0"></i>
                        <div class="text-truncate"><div class="small text-muted">Вы вошли как:</div><strong id="profileEmailDisplay" class="text-truncate d-block" style="max-width: 150px;">—</strong></div>
                    </div>
                    <button type="button" class="btn btn-sm btn-outline-danger flex-shrink-0" id="btnLogoutProfile"><i class="fas fa-sign-out-alt me-1"></i>Выйти</button>
                </div>
                <div class="form-divider"><span>Руководитель</span></div>
                <div class="mb-3"><label class="form-label small">ФИО руководителя (как в PDF)</label><input class="form-control" id="profDirector" placeholder="Иванов Иван Иванович"></div>
                <div class="row g-2 mb-3">
                    <div class="col-md-6"><label class="form-label small">Телефон</label><input class="form-control" id="profPhone" type="tel" placeholder="+7 (999) 999-99-99" maxlength="18" inputmode="tel"></div>
                    <div class="col-md-6"><label class="form-label small">E-mail</label><input class="form-control" id="profEmail" type="email" placeholder="info@company.ru" autocomplete="email"></div>
                </div>
                <div class="form-divider"><span>Логотип</span></div>
                <div class="mb-3">
                    <label class="form-label small">Загрузить логотип (PNG/JPG, до 2 МБ)</label>
                    <input type="file" class="form-control" id="profLogoFile" accept="image/png, image/jpeg">
                    <div class="form-text">Логотип будет отображаться в шапке PDF-сметы.</div>
                </div>
                <div class="mb-3 d-none" id="profLogoPreviewWrap">
                    <label class="form-label small">Текущий логотип:</label><br>
                    <div class="d-flex align-items-center gap-2 mt-2">
                        <img id="profLogoPreview" src="" alt="Логотип" style="max-height:80px; border:1px solid #e3e6ed; border-radius:8px; padding:4px; background:#fff;">
                        <button type="button" class="btn btn-sm btn-outline-danger" id="btnRemoveLogo"><i class="far fa-trash-alt me-1"></i>Удалить</button>
                    </div>
                </div>
            </div>
            <div class="modal-footer">
                <button type="button" class="btn btn-link text-secondary" data-bs-dismiss="modal">Отмена</button>
                <button type="button" class="btn btn-brand" id="profSaveBtn">Сохранить</button>
            </div>
        </div>
    </div>
</div>

<div class="app-toast" id="appToast"></div>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/jspdf@2.5.1/dist/jspdf.umd.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/jspdf-autotable@3.8.2/dist/jspdf.plugin.autotable.min.js"></script>

<script>
const SUPABASE_URL = 'https://flyiflyjtjbgxcmyunfo.supabase.co';
const SUPABASE_PUBLISHABLE_KEY = 'sb_publishable_G9APCCvpCGD7gUD-5lwuPQ_9vBzNdJA';
const LOGO_URL = 'https://flyiflyjtjbgxcmyunfo.supabase.co/storage/v1/object/public/logo/icon.png';

const LS_KEY = 'estimates_v1';
const LS_DRAFT = 'estimates_draft_v1';
const LS_CATALOG = 'estimates_catalog_v1';
const LS_SETTINGS = 'estimates_settings_v1';
const LS_SUBSCRIPTION = 'estimates_subscription_v1';

function loadGlobalSettings() { try { const raw = localStorage.getItem(LS_SETTINGS); return raw ? JSON.parse(raw) : null; } catch (e) { return null; } }
function saveGlobalSettings() {
    try {
        localStorage.setItem(LS_SETTINGS, JSON.stringify({
            taxEnabled: state.taxEnabled, taxRate: state.taxRate, taxName: state.taxName,
            pdfShowDirector: state.pdfShowDirector, pdfShowEmail: state.pdfShowEmail,
            pdfShowPhone: state.pdfShowPhone, pdfShowBlocks: state.pdfShowBlocks,
            pdfShowLogo: state.pdfShowLogo, pdfShowItemPrice: state.pdfShowItemPrice, pdfShowItemSum: state.pdfShowItemSum,
            pdfBgColor: state.pdfBgColor, pdfLogoSize: state.pdfLogoSize, pdfFont: state.pdfFont
        }));
    } catch (e) {}
}

const CATALOG_SEED = [
    { name: 'Панорамное окно трапеция', sku: 'WIN-01', unit: 'шт', price: 73000 },
    { name: 'Наружная отделка',         sku: 'EXT-02', unit: 'м²', price: 1200 },
    { name: 'Пиломатериалы',            sku: 'LM-03',  unit: 'м²', price: 20000 },
    { name: 'Монтажные работы',         sku: 'SRV-04', unit: 'усл', price: 210000 }
];

const state = {
    structure: [], taxRate: 6, taxName: 'УСН (6%)', taxEnabled: true, currency: '₽',
    blockSeq: 0, editing: { mode: 'create', blockId: null, itemIndex: null },
    client: null, currentEstimateId: null,
    pdfShowDirector: true, pdfShowEmail: true, pdfShowPhone: true, pdfShowBlocks: true,
    pdfShowLogo: true, pdfShowItemPrice: true, pdfShowItemSum: true,
    pdfBgColor: '#FFFFFF', pdfLogoSize: 60, pdfFont: 'montserrat',
    discountType: 'percent', discountValue: 0
};

const sb = window.supabase.createClient(SUPABASE_URL, SUPABASE_PUBLISHABLE_KEY, {
    auth: { persistSession: true, autoRefreshToken: true, detectSessionInUrl: false }
});

let currentUser = null;
let currentSubscription = null;
let userProfile = null;
let savedClients = [];

let isDirty = false;
function markDirty() {
    if (isDirty) return;
    isDirty = true;
    const b = document.getElementById('dirtyBadge');
    if (b) b.classList.remove('d-none');
}
function markClean() {
    isDirty = false;
    const b = document.getElementById('dirtyBadge');
    if (b) b.classList.add('d-none');
}

function cacheSubscription(sub) { try { localStorage.setItem(LS_SUBSCRIPTION, JSON.stringify(sub)); } catch (e) {} }
function loadCachedSubscription() { try { const raw = localStorage.getItem(LS_SUBSCRIPTION); return raw ? JSON.parse(raw) : null; } catch (e) { return null; } }

function hasActiveAccess() {
    if (!currentUser) return false;
    const now = new Date();
    if (currentSubscription) {
        const s = currentSubscription;
        const expires = s.expires_at ? new Date(s.expires_at) : null;
        const activeStatus = s.status === 'active' || s.status === 'trial';
        return activeStatus && (!expires || expires > now);
    }
    const created = currentUser.created_at ? new Date(currentUser.created_at) : null;
    if (created) {
        const trialEnd = new Date(created.getTime() + 7 * 24 * 60 * 60 * 1000);
        if (now < trialEnd) return true;
    }
    return false;
}

function requireSubscription(actionLabel) {
    if (!currentUser) { showToast('Войдите в аккаунт'); showModal(authModalEl); return false; }
    if (!hasActiveAccess()) {
        showToast((actionLabel ? actionLabel + ': ' : '') + 'требуется активная подписка');
        openPricingModal();
        return false;
    }
    return true;
}

async function sbFetch(path, opts = {}) {
    let session = null;
    try { const res = await sb.auth.getSession(); session = res.data?.session || null; }
    catch (e) { session = null; }
    if (!session?.access_token) throw new Error('Войдите в аккаунт');
    const url = SUPABASE_URL + '/rest/v1/' + path;
    const headers = {
        'apikey': SUPABASE_PUBLISHABLE_KEY,
        'Authorization': 'Bearer ' + session.access_token,
        'Content-Type': 'application/json',
        'Prefer': 'return=representation',
        ...(opts.headers || {})
    };
    const r = await fetch(url, { ...opts, headers });
    if (!r.ok) {
        const txt = await r.text();
        if (r.status === 401 || txt.includes('row-level security')) throw new Error('Нет доступа. Войдите в аккаунт.');
        throw new Error('Supabase ' + r.status + ': ' + txt);
    }
    const text = await r.text();
    return text ? JSON.parse(text) : null;
}

async function cloudListAll() { try { return await sbFetch('estimates?select=*&order=updated_at.desc'); } catch (e) { return loadAllSaved(); } }
async function cloudGetById(id) {
    try { const rows = await sbFetch('estimates?id=eq.' + encodeURIComponent(id) + '&select=*'); return rows && rows[0] ? rows[0] : null; }
    catch (e) { return getSavedById(id); }
}
async function cloudInsert(item) {
    if (!currentUser) throw new Error('Не авторизован');
    return await sbFetch('estimates', { method: 'POST', body: JSON.stringify({ title: item.title, number: item.number, payload: item.payload, user_id: currentUser.id }) });
}
async function cloudUpdate(id, item) {
    if (!currentUser) throw new Error('Не авторизован');
    return await sbFetch('estimates?id=eq.' + encodeURIComponent(id), { method: 'PATCH', body: JSON.stringify({ title: item.title, number: item.number, payload: item.payload, updated_at: new Date().toISOString() }) });
}
async function cloudDelete(id) {
    if (!currentUser) throw new Error('Не авторизован');
    return await sbFetch('estimates?id=eq.' + encodeURIComponent(id), { method: 'DELETE' });
}

async function cloudListClients() { if (!currentUser) return []; try { return await sbFetch('clients?select=*&order=updated_at.desc'); } catch (e) { return []; } }
async function cloudGetClient(id) { if (!currentUser) return null; try { const rows = await sbFetch('clients?id=eq.' + encodeURIComponent(id) + '&select=*'); return rows && rows[0] ? rows[0] : null; } catch (e) { return null; } }
async function cloudInsertClient(client) {
    if (!currentUser) throw new Error('Не авторизован');
    return await sbFetch('clients', { method: 'POST', body: JSON.stringify({ ...client, user_id: currentUser.id }) });
}
async function cloudUpdateClient(id, client) {
    if (!currentUser) throw new Error('Не авторизован');
    return await sbFetch('clients?id=eq.' + encodeURIComponent(id), { method: 'PATCH', body: JSON.stringify({ ...client, updated_at: new Date().toISOString() }) });
}
async function cloudDeleteClient(id) { if (!currentUser) throw new Error('Не авторизован'); return await sbFetch('clients?id=eq.' + encodeURIComponent(id), { method: 'DELETE' }); }

async function cloudEstimatesByClient(client) {
    if (!currentUser || !client) return [];
    try {
        const all = await sbFetch('estimates?select=*&order=updated_at.desc');
        if (!Array.isArray(all)) return [];
        const clientId = client.id;
        const clientFullName = (client.full_name || '').toLowerCase().trim();
        const clientOrg = (client.org_name || '').toLowerCase().trim();
        return all.filter(e => {
            const c = e.payload && e.payload.client;
            if (!c) return false;
            if (clientId && (c._dbId === clientId || c.clientId === clientId)) return true;
            const fio = (c.fullName || [c.lastName, c.firstName, c.middleName].filter(Boolean).join(' ')).toLowerCase().trim();
            const org = (c.orgName || '').toLowerCase().trim();
            if (clientFullName && fio === clientFullName) return true;
            if (clientOrg && org === clientOrg) return true;
            return false;
        });
    } catch (e) { console.warn(e); return []; }
}

async function getNextEstimateNumber() {
    try {
        const rows = await sbFetch('estimates?select=number');
        if (Array.isArray(rows)) {
            const nums = rows.map(r => parseInt(String(r.number || '0').replace(/\D/g, ''), 10) || 0);
            return String((nums.length ? Math.max(...nums) : 0) + 1);
        }
    } catch (e) {}
    const list = loadAllSaved();
    const nums = list.map(x => parseInt(String(x.number || '0').replace(/\D/g, ''), 10) || 0);
    return String((nums.length ? Math.max(...nums) : 0) + 1);
}

function loadAllSaved() { try { const raw = localStorage.getItem(LS_KEY); return raw ? JSON.parse(raw) : []; } catch (e) { return []; } }
function saveAllSaved(list) { try { localStorage.setItem(LS_KEY, JSON.stringify(list)); } catch (e) {} }
function getSavedById(id) { return loadAllSaved().find(x => x.id === id) || null; }

function getDraftKey() {
    if (!currentUser) return null;
    return LS_DRAFT + '_' + currentUser.id;
}

function saveDraft() {
    const key = getDraftKey();
    if (key) {
        try { localStorage.setItem(key, JSON.stringify(collectStateForStorage())); } catch (e) {}
    }
    saveGlobalSettings();
}
function loadDraft() {
    const key = getDraftKey();
    if (!key) return null;
    try {
        const raw = localStorage.getItem(key);
        return raw ? JSON.parse(raw) : null;
    } catch (e) { return null; }
}
function clearDraft() {
    const key = getDraftKey();
    if (key) { try { localStorage.removeItem(key); } catch (e) {} }
}

function clearUserCachesOnSwitch() {
    try {
        localStorage.removeItem(LS_KEY);
        localStorage.removeItem(LS_SUBSCRIPTION);
    } catch (e) {}
}

function loadCatalog() {
    try {
        const raw = localStorage.getItem(LS_CATALOG);
        if (!raw) { saveCatalog(CATALOG_SEED); return [...CATALOG_SEED]; }
        const arr = JSON.parse(raw); return Array.isArray(arr) ? arr : [];
    } catch (e) { return []; }
}
function saveCatalog(list) { try { localStorage.setItem(LS_CATALOG, JSON.stringify(list)); } catch (e) {} }

let catalogFilter = '';

function renderCatalog() {
    const body = document.getElementById('catalogBody');
    const list = loadCatalog();
    const q = catalogFilter.trim().toLowerCase();
    const filtered = q ? list.map((it, idx) => ({ it, idx })).filter(({ it }) => String(it.name || '').toLowerCase().includes(q)) : list.map((it, idx) => ({ it, idx }));
    document.getElementById('catalogCount').textContent = filtered.length + ' из ' + list.length;
    if (!filtered.length) { body.innerHTML = '<tr><td colspan="5" class="saved-empty">Ничего не найдено.</td></tr>'; return; }
    body.innerHTML = filtered.map(({ it, idx }) => `
        <tr>
            <td>${escapeHtml(it.name)}</td>
            <td>${escapeHtml(it.sku || '')}</td>
            <td>${escapeHtml(it.unit)}</td>
            <td class="num">${fmt(it.price)}</td>
            <td class="actions">
                <div class="actions-vertical">
                    <button type="button" class="btn btn-sm btn-accent" data-cat-add="${idx}" title="Добавить в смету"><i class="fas fa-plus"></i></button>
                    <button type="button" class="btn btn-sm btn-outline-secondary" data-cat-edit="${idx}" title="Редактировать"><i class="fas fa-pen"></i></button>
                    <button type="button" class="btn btn-sm btn-outline-danger" data-cat-del="${idx}" title="Удалить навсегда"><i class="far fa-trash"></i></button>
                </div>
            </td>
        </tr>`).join('');
}

let catalogEditingIndex = null;

function openCatalogItemModal(idx = null) {
    catalogEditingIndex = idx;
    const el = document.getElementById('catalogItemModal');
    const title = document.getElementById('catalogItemModalTitle');
    const nameEl = document.getElementById('catName');
    const skuEl  = document.getElementById('catSku');
    const unitEl = document.getElementById('catUnit');
    const priceEl = document.getElementById('catPrice');
    if (idx != null) {
        const it = loadCatalog()[idx];
        title.textContent = 'Редактировать позицию номенклатуры';
        nameEl.value = it.name; skuEl.value = it.sku || ''; unitEl.value = it.unit; priceEl.value = it.price;
    } else {
        title.textContent = 'Новая позиция номенклатуры';
        nameEl.value = ''; skuEl.value = ''; unitEl.value = 'шт'; priceEl.value = 0;
    }
    nameEl.classList.remove('is-invalid');
    showModal(el);
}

function saveCatalogItem() {
    const nameEl = document.getElementById('catName');
    const name = nameEl.value.trim();
    if (!name) { nameEl.classList.add('is-invalid'); nameEl.focus(); return; }
    nameEl.classList.remove('is-invalid');
    const item = { name, sku: document.getElementById('catSku').value.trim(), unit: document.getElementById('catUnit').value, price: parseFloat(document.getElementById('catPrice').value) || 0 };
    const list = loadCatalog();
    if (catalogEditingIndex != null && list[catalogEditingIndex]) { list[catalogEditingIndex] = item; showToast('Позиция номенклатуры обновлена'); }
    else { list.push(item); showToast('Позиция добавлена в номенклатуру'); }
    saveCatalog(list);
    hideModal(document.getElementById('catalogItemModal'));
    renderCatalog();
}

function addFromCatalogByIndex(idx, targetBlockId = null) {
    const list = loadCatalog();
    const it = list[idx];
    if (!it) { showToast('Позиция не найдена'); return; }
    const newItem = { name: it.name, desc: '', sku: it.sku || '', unit: it.unit, qty: 1, price: it.price, cost: 0 };
    if (targetBlockId != null) {
        const block = state.structure.find(n => n.type === 'block' && n.id === targetBlockId);
        if (block) { block.items.push(newItem); showToast(`«${it.name}» добавлено в блок «${block.name}»`); }
        else { state.structure.push({ type: 'item', data: newItem }); showToast(`«${it.name}» добавлено в смету`); }
    } else { state.structure.push({ type: 'item', data: newItem }); showToast(`«${it.name}» добавлено в смету`); }
    renderItems(); saveDraft(); markDirty();
}

async function deleteCatalogItem(idx) {
    const list = loadCatalog();
    if (!list[idx]) return;
    const name = list[idx].name;

    await closeModalAndWait('itemSelectModal');
    forceCloseAllModals();

    const ok = await askConfirm(`Удалить «${name}» из номенклатуры навсегда?`, 'Удаление позиции', 'Да, удалить');

    if (!ok) {
        renderCatalog();
        showModal(document.getElementById('itemSelectModal'));
        return;
    }

    list.splice(idx, 1);
    saveCatalog(list);
    renderCatalog();
    showModal(document.getElementById('itemSelectModal'));
    showToast('Позиция удалена из номенклатуры');
}

function saveItemToCatalog(item) {
    if (!item || !item.name) { showToast('Нет данных для сохранения'); return; }
    const list = loadCatalog();
    const exists = list.some(x => x.name.trim().toLowerCase() === item.name.trim().toLowerCase());
    if (exists) { showToast('Такая позиция уже есть в номенклатуре'); return; }
    list.push({ name: item.name, sku: item.sku || '', unit: item.unit || 'шт', price: Number(item.price) || 0 });
    saveCatalog(list); showToast(`«${item.name}» сохранено в номенклатуру`);
}

function showToast(msg) {
    const t = document.getElementById('appToast');
    t.textContent = msg; t.classList.add('show');
    clearTimeout(t._tm);
    t._tm = setTimeout(() => t.classList.remove('show'), 3500);
}

function askConfirm(message, title = 'Подтверждение', okText = 'Да, удалить') {
    return new Promise((resolve) => {
        document.getElementById('confirmModalTitle').textContent = title;
        document.getElementById('confirmModalMessage').textContent = message;
        const okBtn = document.getElementById('confirmModalBtn');
        okBtn.textContent = okText;
        const modalEl = document.getElementById('confirmModal');
        const modal = bootstrap.Modal.getOrCreateInstance(modalEl);
        let resolved = false;
        const finish = (result) => {
            if (resolved) return;
            resolved = true;
            okBtn.removeEventListener('click', onOk);
            modalEl.removeEventListener('hidden.bs.modal', onHide);
            modalEl.addEventListener('hidden.bs.modal', () => {
                setTimeout(() => {
                    const anyOpen = document.querySelector('.modal.show');
                    if (!anyOpen) {
                        document.querySelectorAll('.modal-backdrop').forEach(b => b.remove());
                        document.body.classList.remove('modal-open');
                        document.body.style.overflow = '';
                        document.body.style.paddingRight = '';
                    }
                }, 120);
                resolve(result);
            }, { once: true });
            modal.hide();
        };
        const onOk = () => finish(true);
        const onHide = () => finish(false);
        okBtn.addEventListener('click', onOk);
        modalEl.addEventListener('hidden.bs.modal', onHide);
        modalEl.style.zIndex = 2000;
        const bds = document.querySelectorAll('.modal-backdrop');
        if (bds.length) bds[bds.length - 1].style.zIndex = 1990;
        modal.show();
    });
}

const fmtNum = n => new Intl.NumberFormat('ru-RU', { minimumFractionDigits: 2, maximumFractionDigits: 2 }).format(n);
const fmt = n => fmtNum(n) + ' ' + state.currency;

function escapeHtml(s) { return String(s).replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c])); }

function hexToRgb(hex) {
    const m = /^#?([a-f\d]{2})([a-f\d]{2})([a-f\d]{2})$/i.exec(hex || '#FFFFFF');
    return m ? { r: parseInt(m[1], 16), g: parseInt(m[2], 16), b: parseInt(m[3], 16) } : { r: 255, g: 255, b: 255 };
}

function allItems() {
    const out = [];
    state.structure.forEach(n => { if (n.type === 'item') out.push(n.data); else out.push(...n.items); });
    return out;
}

const itemModalEl  = document.getElementById('itemModal');
const blockModalEl = document.getElementById('blockModal');
function showModal(el) { bootstrap.Modal.getOrCreateInstance(el).show(); }
function hideModal(el) { const i = bootstrap.Modal.getInstance(el); if (i) i.hide(); }

function forceCloseAllModals() {
    document.querySelectorAll('.modal.show').forEach(el => {
        const inst = bootstrap.Modal.getInstance(el);
        if (inst) inst.hide();
    });
    setTimeout(() => {
        const anyOpen = document.querySelector('.modal.show');
        if (!anyOpen) {
            document.querySelectorAll('.modal-backdrop').forEach(b => b.remove());
            document.body.classList.remove('modal-open');
            document.body.style.overflow = '';
            document.body.style.paddingRight = '';
        }
    }, 300);
}

function closeModalAndWait(modalId) {
    return new Promise(resolve => {
        const modalEl = document.getElementById(modalId);
        if (!modalEl) { resolve(); return; }
        const inst = bootstrap.Modal.getInstance(modalEl);
        if (!inst) { resolve(); return; }
        const onHidden = () => { modalEl.removeEventListener('hidden.bs.modal', onHidden); resolve(); };
        modalEl.addEventListener('hidden.bs.modal', onHidden);
        inst.hide();
        setTimeout(() => { modalEl.removeEventListener('hidden.bs.modal', onHidden); resolve(); }, 800);
    });
}

function renderItems() {
    const container = document.getElementById('itemsContainer');
    document.getElementById('itemsCount').textContent = allItems().length;
    document.getElementById('blocksCount').textContent = state.structure.filter(n => n.type === 'block').length;

    if (!state.structure.length) {
        container.innerHTML = '<div class="text-center text-muted py-5">Нет позиций. Нажмите «Добавить позицию» или «Добавить блок».</div>';
        updateTotals(); return;
    }

    let html = '';
    let topLevelNodes = [];
    let blockNum = 0;
    let topCounter = 0;

    const generateTableHTML = (nodes, isBlock, blockId = null, bNum = 0) => {
        if (!nodes.length && !isBlock) return '';
        let tableHtml = `
            <div class="table-responsive">
                <table class="estimate-table">
                    <thead><tr>
                        <th class="col-name">Наименование</th>
                        <th class="col-unit d-none d-md-table-cell">Ед.</th>
                        <th class="col-qty num">Кол-во</th>
                        <th class="col-price num d-none d-md-table-cell">Цена</th>
                        <th class="col-sum num d-none d-md-table-cell">Сумма</th>
                        <th class="col-price-sum num d-md-none">ЦЕНА<span class="divider"></span>СУММА</th>
                        <th class="actions"></th>
                    </tr></thead><tbody>`;
        if (!nodes.length && isBlock) {
            tableHtml += `<tr><td colspan="7" class="text-center text-muted small py-3 fst-italic">— в блоке пока нет позиций —</td></tr>`;
        } else {
            nodes.forEach((it, idx) => {
                if (isBlock) tableHtml += renderItemRow(it, `${bNum}.${idx + 1}`, true, blockId, idx, null);
                else tableHtml += renderItemRow(it.data, String(++topCounter), false, null, null, it.nodeIdx);
            });
        }
        tableHtml += `</tbody></table></div>`;
        return tableHtml;
    };

    state.structure.forEach((node, nodeIdx) => {
        if (node.type === 'item') { topLevelNodes.push({ data: node.data, nodeIdx }); }
        else if (node.type === 'block') {
            if (topLevelNodes.length > 0) { html += `<div class="mb-4">${generateTableHTML(topLevelNodes, false)}</div>`; topLevelNodes = []; }
            blockNum++;
            const blockSum = node.items.reduce((a, it) => a + it.qty * it.price, 0);
            html += `
                <div class="block-header-container mx-2 mx-md-0 mt-4 mb-2">
                    <div class="d-flex justify-content-between align-items-center flex-wrap gap-2">
                        <div class="block-title">
                            <i class="fas fa-folder text-primary fs-5"></i>
                            <span class="fs-5 fw-bold">${blockNum}. ${escapeHtml(node.name)}</span>
                            <span class="badge bg-light text-dark border">${node.items.length} поз.</span>
                            <span class="badge bg-light text-dark border badge-sum">${fmt(blockSum)}</span>
                        </div>
                        <div class="block-actions">
                            <button type="button" class="btn btn-sm btn-accent" data-action="add-to-block" data-block-id="${node.id}"><i class="fas fa-plus me-1"></i>Добавить позицию</button>
                            <button type="button" class="btn btn-sm btn-outline-secondary" data-action="rename-block" data-block-id="${node.id}"><i class="fas fa-pen"></i></button>
                            <button type="button" class="btn btn-sm btn-outline-danger" data-action="remove-block" data-block-id="${node.id}"><i class="far fa-trash"></i></button>
                        </div>
                    </div>
                </div>`;
            html += `<div class="mb-4 mx-2 mx-md-0">${generateTableHTML(node.items, true, node.id, blockNum)}</div>`;
        }
    });

    if (topLevelNodes.length > 0) html += `<div class="mb-4 mx-2 mx-md-0">${generateTableHTML(topLevelNodes, false)}</div>`;
    container.innerHTML = html;
    updateTotals();
}

function renderItemRow(it, displayIndex, isBlock, blockId, itemIndex, nodeIdx) {
    const editBtn = isBlock
        ? `<button type="button" class="btn btn-sm btn-outline-secondary" data-action="edit-item" data-block-id="${blockId}" data-item-index="${itemIndex}" title="Редактировать"><i class="fas fa-pen"></i></button>`
        : `<button type="button" class="btn btn-sm btn-outline-secondary" data-action="edit-item" data-node="${nodeIdx}" title="Редактировать"><i class="fas fa-pen"></i></button>`;
    const copyBtn = isBlock
        ? `<button type="button" class="btn btn-sm btn-outline-secondary" data-action="copy-item" data-block-id="${blockId}" data-item-index="${itemIndex}" title="Копировать"><i class="fas fa-copy"></i></button>`
        : `<button type="button" class="btn btn-sm btn-outline-secondary" data-action="copy-item" data-node="${nodeIdx}" title="Копировать"><i class="fas fa-copy"></i></button>`;
    const plusBtn = isBlock
        ? `<button type="button" class="btn btn-sm btn-yellow" data-action="save-to-catalog" data-block-id="${blockId}" data-item-index="${itemIndex}" title="Добавить в номенклатуру"><i class="fas fa-list"></i></button>`
        : `<button type="button" class="btn btn-sm btn-yellow" data-action="save-to-catalog" data-node="${nodeIdx}" title="Добавить в номенклатуру"><i class="fas fa-list"></i></button>`;
    const delBtn = isBlock
        ? `<button type="button" class="btn btn-sm btn-outline-danger" data-action="del-item" data-block-id="${blockId}" data-item-index="${itemIndex}" title="Удалить"><i class="far fa-trash"></i></button>`
        : `<button type="button" class="btn btn-sm btn-outline-danger" data-action="del-item" data-node="${nodeIdx}" title="Удалить"><i class="far fa-trash"></i></button>`;
    return `
        <tr class="${isBlock ? 'item-in-block' : ''}">
            <td class="col-name"><span class="item-index">${displayIndex}</span><span class="fw-semibold">${escapeHtml(it.name)}</span>
                ${it.desc ? `<small class="text-muted d-block">${escapeHtml(it.desc)}</small>` : ''}
                ${it.sku ? `<small class="text-muted d-block">Арт: ${escapeHtml(it.sku)}</small>` : ''}
            </td>
            <td class="col-unit d-none d-md-table-cell">${escapeHtml(it.unit)}</td>
            <td class="col-qty num">${it.qty}</td>
            <td class="col-price num d-none d-md-table-cell">${fmt(it.price)}</td>
            <td class="col-sum num fw-semibold d-none d-md-table-cell">${fmt(it.qty * it.price)}</td>
            <td class="col-price-sum num d-md-none"><div class="price-val">${fmt(it.price)}</div><div class="sum-val fw-semibold">${fmt(it.qty * it.price)}</div></td>
            <td class="actions"><div class="actions-wrapper">${editBtn}${copyBtn}${plusBtn}${delBtn}</div></td>
        </tr>`;
}

function updateTotals() {
    const sum = allItems().reduce((a, it) => a + it.qty * it.price, 0);
    let discountAmount = 0;
    if (state.discountValue > 0) {
        if (state.discountType === 'percent') discountAmount = sum * state.discountValue / 100;
        else discountAmount = Math.min(state.discountValue, sum);
    }
    const taxBase = sum - discountAmount;
    const tax = state.taxEnabled ? taxBase * state.taxRate / 100 : 0;
    document.getElementById('sumItems').textContent = fmt(sum);
    const sd = document.getElementById('sumDiscount');
    if (sd) sd.textContent = discountAmount > 0 ? '−' + fmt(discountAmount) : fmt(0);
    document.getElementById('sumTax').textContent = fmt(tax);
    document.getElementById('sumTotal').textContent = fmt(taxBase + tax);
    document.getElementById('taxLabel').textContent = state.taxName || 'Налог';
    document.getElementById('taxRow').style.display = state.taxEnabled ? '' : 'none';
}

function syncDiscountUI() {
    const val = document.getElementById('discountValue');
    const typ = document.getElementById('discountType');
    if (!val || !typ) return;
    val.value = state.discountValue || 0;
    typ.value = state.discountType || 'percent';
    val.disabled = false;
    typ.disabled = false;
}

function openPricingModal() {
    const info = document.getElementById('pricingInfo');
    if (!currentUser) {
        info.textContent = 'Войдите в аккаунт, чтобы оформить подписку.';
        info.classList.remove('d-none');
    } else if (currentSubscription && hasActiveAccess()) {
        const exp = currentSubscription.expires_at ? new Date(currentSubscription.expires_at).toLocaleDateString('ru-RU') : '—';
        const planName = currentSubscription.plan === 'trial' ? 'Пробный' : (currentSubscription.plan === 'year' ? 'Год' : 'Месяц');
        info.textContent = `Текущий тариф: ${planName}. Действует до ${exp}.`;
        info.classList.remove('d-none');
    } else {
        info.classList.add('d-none');
    }
    showModal(document.getElementById('pricingModal'));
}

async function startPayment(plan) {
    if (!currentUser) { showToast('Войдите в аккаунт'); showModal(authModalEl); return; }
    console.log('[payment] requested plan=' + plan + ' userId=' + currentUser.id);
    showToast('Оплата будет доступна в ближайшем обновлении. Напишите нам для подключения.');
}

document.querySelectorAll('[data-plan]').forEach(btn => {
    btn.addEventListener('click', () => startPayment(btn.dataset.plan));
});

document.getElementById('btnPricing').addEventListener('click', openPricingModal);
document.getElementById('btnPricingMobile').addEventListener('click', () => {
    const oc = bootstrap.Offcanvas.getInstance(document.getElementById('mobileSidebar'));
    if (oc) oc.hide();
    setTimeout(openPricingModal, 250);
});

function renderClientCard() {
    const wrap = document.getElementById('clientCard');
    const blockName = document.getElementById('clientBlockName');
    const blockSub = document.getElementById('clientBlockSub');
    const mainName = document.getElementById('clientName');
    if (!state.client) {
        wrap.classList.add('d-none');
        if (mainName) mainName.textContent = '— не выбран —';
        return;
    }
    const c = state.client;
    const fio = c.fullName || [c.lastName, c.firstName, c.middleName].filter(Boolean).join(' ');
    const subParts = [];
    if (c.orgName) subParts.push(c.orgName);
    if (c.phone) subParts.push(c.phone);
    if (c.email) subParts.push(c.email);
    blockName.textContent = fio || c.orgName || '—';
    blockSub.textContent = subParts.join(' · ') || '';
    wrap.classList.remove('d-none');
    if (mainName) mainName.textContent = fio || c.orgName || '— не выбран —';
}

function openClientModal(client = null, mode = 'estimate') {
    const c = client || state.client || {};
    document.getElementById('editingClientDbId').value = c._dbId || '';
    document.getElementById('clientModalMode').value = mode;

    const isClientsMode = mode === 'clients';
    document.getElementById('clientModalTitle').textContent = isClientsMode
        ? (document.getElementById('editingClientDbId').value ? 'Редактировать клиента' : 'Новый клиент')
        : 'Клиент сметы';

    const saveBtn = document.getElementById('clientSave');
    saveBtn.textContent = isClientsMode ? 'Сохранить' : 'Применить к смете';

    document.getElementById('cLastName').value   = c.lastName || '';
    document.getElementById('cFirstName').value  = c.firstName || '';
    document.getElementById('cMiddleName').value = c.middleName || '';
    document.getElementById('cPhone').value      = c.phone || '';
    document.getElementById('cEmail').value      = c.email || '';
    document.getElementById('orgName').value     = c.orgName || c.org_name || '';
    document.getElementById('orgAddress').value  = c.orgAddress || c.org_address || '';
    document.getElementById('orgPhone').value    = c.orgPhone || c.org_phone || '';
    document.getElementById('orgEmail').value    = c.orgEmail || c.org_email || '';
    document.getElementById('orgInn').value      = c.orgInn || c.org_inn || '';
    document.getElementById('orgKpp').value      = c.orgKpp || c.org_kpp || '';
    document.getElementById('orgOgrn').value     = c.orgOgrn || c.org_ogrn || '';
    document.getElementById('bankAccount').value = c.bankAccount || c.bank_account || '';
    document.getElementById('bankName').value    = c.bankName || c.bank_name || '';
    document.getElementById('bankCorr').value    = c.bankCorr || c.bank_corr || '';
    document.getElementById('bankBik').value     = c.bankBik || c.bank_bik || '';
    const btnAsNew = document.getElementById('btnSaveClientAsNew');
    if (document.getElementById('editingClientDbId').value) btnAsNew.classList.remove('d-none');
    else btnAsNew.classList.add('d-none');
    showModal(document.getElementById('clientModal'));
}

function readClientForm() {
    return {
        lastName: document.getElementById('cLastName').value.trim(),
        firstName: document.getElementById('cFirstName').value.trim(),
        middleName: document.getElementById('cMiddleName').value.trim(),
        phone: document.getElementById('cPhone').value.trim(),
        email: document.getElementById('cEmail').value.trim(),
        orgName: document.getElementById('orgName').value.trim(),
        orgAddress: document.getElementById('orgAddress').value.trim(),
        orgPhone: document.getElementById('orgPhone').value.trim(),
        orgEmail: document.getElementById('orgEmail').value.trim(),
        orgInn: document.getElementById('orgInn').value.trim(),
        orgKpp: document.getElementById('orgKpp').value.trim(),
        orgOgrn: document.getElementById('orgOgrn').value.trim(),
        bankAccount: document.getElementById('bankAccount').value.trim(),
        bankName: document.getElementById('bankName').value.trim(),
        bankCorr: document.getElementById('bankCorr').value.trim(),
        bankBik: document.getElementById('bankBik').value.trim()
    };
}

document.getElementById('clientSave').addEventListener('click', async () => {
    const c = readClientForm();
    const fullName = [c.lastName, c.firstName, c.middleName].filter(Boolean).join(' ');
    if (!fullName && !c.orgName) { showToast('Укажите хотя бы имя или организацию'); return; }
    const dbId = document.getElementById('editingClientDbId').value;
    const mode = document.getElementById('clientModalMode').value || 'estimate';
    const isClientsMode = mode === 'clients';

    if (isClientsMode) {
        if (!currentUser) { showToast('Войдите в аккаунт'); return; }
        if (!requireSubscription('Сохранение клиента')) return;
        try {
            const payload = {
                full_name: fullName || c.orgName,
                phone: c.phone, email: c.email,
                org_name: c.orgName, org_address: c.orgAddress, org_phone: c.orgPhone, org_email: c.orgEmail,
                org_inn: c.orgInn, org_kpp: c.orgKpp, org_ogrn: c.orgOgrn,
                bank_account: c.bankAccount, bank_name: c.bankName, bank_corr: c.bankCorr, bank_bik: c.bankBik
            };
            if (dbId) { await cloudUpdateClient(dbId, payload); showToast('Клиент обновлён'); }
            else { await cloudInsertClient(payload); showToast('Клиент сохранён в базу'); }
            await loadClients();
            renderClientsList();
            hideModal(document.getElementById('clientModal'));
        } catch (e) { showToast('Ошибка: ' + e.message); }
        return;
    }

    c.fullName = fullName || c.orgName;
    if (dbId) c._dbId = dbId;
    state.client = c;
    renderClientCard();
    hideModal(document.getElementById('clientModal'));
    saveDraft(); markDirty();
    if (currentUser) {
        try {
            const payload = {
                full_name: fullName || c.orgName,
                phone: c.phone, email: c.email,
                org_name: c.orgName, org_address: c.orgAddress, org_phone: c.orgPhone, org_email: c.orgEmail,
                org_inn: c.orgInn, org_kpp: c.orgKpp, org_ogrn: c.orgOgrn,
                bank_account: c.bankAccount, bank_name: c.bankName, bank_corr: c.bankCorr, bank_bik: c.bankBik
            };
            if (dbId) {
                await cloudUpdateClient(dbId, payload);
                showToast('Клиент применён, изменения сохранены в базе');
            } else {
                const exists = savedClients.find(sc =>
                    (sc.full_name || '').toLowerCase().trim() === (fullName || c.orgName).toLowerCase().trim() &&
                    (sc.phone || '').trim() === c.phone.trim()
                );
                if (!exists) {
                    const inserted = await cloudInsertClient(payload);
                    if (inserted && inserted[0] && inserted[0].id) { state.client._dbId = inserted[0].id; saveDraft(); }
                } else if (exists.id) {
                    state.client._dbId = exists.id;
                    saveDraft();
                }
                showToast('Клиент применён и сохранён в базу');
            }
            await loadClients();
        } catch (e) { showToast('Клиент применён (в базу не сохранён: ' + e.message + ')'); }
    } else { showToast('Клиент применён к смете'); }
});

document.getElementById('btnSaveClientAsNew').addEventListener('click', async () => {
    const c = readClientForm();
    const fullName = [c.lastName, c.firstName, c.middleName].filter(Boolean).join(' ');
    if (!fullName && !c.orgName) { showToast('Укажите хотя бы имя или организацию'); return; }
    c.fullName = fullName || c.orgName;
    state.client = c;
    renderClientCard();
    hideModal(document.getElementById('clientModal'));
    saveDraft(); markDirty();
    if (!currentUser) { showToast('Клиент применён к смете (без сохранения в базу)'); return; }
    if (!requireSubscription('Сохранение клиента')) return;
    try {
        const inserted = await cloudInsertClient({
            full_name: fullName || c.orgName,
            phone: c.phone, email: c.email,
            org_name: c.orgName, org_address: c.orgAddress, org_phone: c.orgPhone, org_email: c.orgEmail,
            org_inn: c.orgInn, org_kpp: c.orgKpp, org_ogrn: c.orgOgrn,
            bank_account: c.bankAccount, bank_name: c.bankName, bank_corr: c.bankCorr, bank_bik: c.bankBik
        });
        if (inserted && inserted[0] && inserted[0].id) { state.client._dbId = inserted[0].id; saveDraft(); }
        await loadClients();
        showToast('Создан новый клиент в базе');
    } catch (e) { showToast('Не удалось сохранить: ' + e.message); }
});

document.querySelector('[data-bs-target="#clientModal"]').addEventListener('click', (e) => {
    e.preventDefault();
    openClientModal(null, 'estimate');
});
document.getElementById('btnEditClientInEstimate').addEventListener('click', (e) => {
    e.preventDefault();
    openClientModal(state.client || null, 'estimate');
});

document.getElementById('btnRemoveClientFromEstimate').addEventListener('click', async (e) => {
    e.stopPropagation(); e.preventDefault();
    if (!state.client) return;
    const ok = await askConfirm('Убрать клиента из сметы?', 'Убрать клиента', 'Да, убрать');
    if (!ok) return;
    state.client = null;
    renderClientCard();
    document.getElementById('editingClientDbId').value = '';
    ['cLastName','cFirstName','cMiddleName','cPhone','cEmail','orgName','orgAddress','orgPhone','orgEmail','orgInn','orgKpp','orgOgrn','bankAccount','bankName','bankCorr','bankBik'].forEach(id => {
        const el = document.getElementById(id);
        if (el) el.value = '';
    });
    saveDraft(); markDirty();
    showToast('Клиент убран из сметы');
});

document.getElementById('btnPickExistingClient').addEventListener('click', async () => {
    hideModal(document.getElementById('clientModal'));
    if (!currentUser) { showToast('Войдите в аккаунт, чтобы выбирать клиентов из базы'); return; }
    await loadClients();
    renderPickExistingList('');
    document.getElementById('pickExistingSearch').value = '';
    setTimeout(() => showModal(document.getElementById('pickExistingClientModal')), 200);
});

function renderPickExistingList(query) {
    const listEl = document.getElementById('pickExistingList');
    const q = (query || '').toLowerCase().trim();
    const filtered = !q ? savedClients : savedClients.filter(c =>
        (c.full_name || '').toLowerCase().includes(q) ||
        (c.org_name || '').toLowerCase().includes(q) ||
        (c.phone || '').toLowerCase().includes(q)
    );
    if (!filtered.length) { listEl.innerHTML = '<div class="saved-empty">Клиентов не найдено.</div>'; return; }
    listEl.innerHTML = filtered.map(c => `
        <div class="existing-client-row" data-pick-client="${c.id}">
            <div>
                <div class="fw-semibold">${escapeHtml(c.full_name || c.org_name || 'Без имени')}</div>
                <div class="text-muted small">
                    ${c.org_name && c.org_name !== c.full_name ? escapeHtml(c.org_name) + ' · ' : ''}
                    ${c.phone ? escapeHtml(c.phone) : ''}
                </div>
            </div>
            <i class="fas fa-check-circle" style="color: var(--accent);"></i>
        </div>
    `).join('');
}

document.getElementById('pickExistingSearch').addEventListener('input', (e) => {
    renderPickExistingList(e.target.value);
});

document.getElementById('pickExistingList').addEventListener('click', (e) => {
    const row = e.target.closest('[data-pick-client]');
    if (!row) return;
    const id = row.dataset.pickClient;
    const client = savedClients.find(c => c.id === id);
    if (!client) return;
    const parts = (client.full_name || '').trim().split(/\s+/);
    document.getElementById('editingClientDbId').value = client.id;
    document.getElementById('cLastName').value = parts[0] || '';
    document.getElementById('cFirstName').value = parts[1] || '';
    document.getElementById('cMiddleName').value = parts.slice(2).join(' ');
    document.getElementById('cPhone').value = client.phone || '';
    document.getElementById('cEmail').value = client.email || '';
    document.getElementById('orgName').value = client.org_name || '';
    document.getElementById('orgAddress').value = client.org_address || '';
    document.getElementById('orgPhone').value = client.org_phone || '';
    document.getElementById('orgEmail').value = client.org_email || '';
    document.getElementById('orgInn').value = client.org_inn || '';
    document.getElementById('orgKpp').value = client.org_kpp || '';
    document.getElementById('orgOgrn').value = client.org_ogrn || '';
    document.getElementById('bankAccount').value = client.bank_account || '';
    document.getElementById('bankName').value = client.bank_name || '';
    document.getElementById('bankCorr').value = client.bank_corr || '';
    document.getElementById('bankBik').value = client.bank_bik || '';
    document.getElementById('btnSaveClientAsNew').classList.remove('d-none');
    hideModal(document.getElementById('pickExistingClientModal'));
    setTimeout(() => showModal(document.getElementById('clientModal')), 200);
    showToast('Клиент подставлен в форму');
});

async function loadClients() {
    if (!currentUser) { savedClients = []; return; }
    savedClients = await cloudListClients();
}

function renderClientsList() {
    const listEl = document.getElementById('clientsList');
    const loadingEl = document.getElementById('clientsLoading');
    const countEl = document.getElementById('clientsCount');
    const searchVal = (document.getElementById('clientsSearch').value || '').trim().toLowerCase();
    loadingEl.classList.add('d-none');
    const filtered = !searchVal ? savedClients : savedClients.filter(c =>
        (c.full_name || '').toLowerCase().includes(searchVal) ||
        (c.org_name || '').toLowerCase().includes(searchVal) ||
        (c.phone || '').toLowerCase().includes(searchVal)
    );
    countEl.textContent = filtered.length + ' из ' + savedClients.length;
    if (!filtered.length) {
        listEl.innerHTML = '<div class="saved-empty">Нет клиентов. Нажмите «Добавить клиента».</div>';
        return;
    }
    listEl.innerHTML = filtered.map(c => `
        <div class="client-row" data-client-open="${c.id}">
            <div class="client-row-info">
                <div class="client-row-name">${escapeHtml(c.full_name || c.org_name || 'Без имени')}</div>
                <div class="client-row-sub">
                    ${c.org_name && c.org_name !== c.full_name ? escapeHtml(c.org_name) + ' · ' : ''}
                    ${c.phone ? escapeHtml(c.phone) : ''}
                    ${c.email ? ' · ' + escapeHtml(c.email) : ''}
                </div>
            </div>
            <div class="client-row-actions">
                <button type="button" class="btn btn-sm btn-accent" data-client-apply="${c.id}" title="Применить к смете"><i class="fas fa-check"></i></button>
                <button type="button" class="btn btn-sm btn-outline-danger" data-client-delete="${c.id}" title="Удалить"><i class="far fa-trash"></i></button>
                <i class="fas fa-chevron-right client-row-chevron"></i>
            </div>
        </div>
    `).join('');
}

document.getElementById('clientsList').addEventListener('click', async (e) => {
    const applyBtn = e.target.closest('[data-client-apply]');
    if (applyBtn) {
        e.stopPropagation();
        const id = applyBtn.dataset.clientApply;
        const client = savedClients.find(c => c.id === id);
        if (!client) return;
        applyClientDataToEstimate(client);
        return;
    }
    const delBtn = e.target.closest('[data-client-delete]');
    if (delBtn) {
        e.stopPropagation();
        const id = delBtn.dataset.clientDelete;

        await closeModalAndWait('clientsModal');
        forceCloseAllModals();

        const ok = await askConfirm('Удалить клиента из базы? Если он выбран в текущей смете — он будет убран из сметы.', 'Удаление клиента', 'Да, удалить');

        if (!ok) {
            await loadClients();
            renderClientsList();
            showModal(document.getElementById('clientsModal'));
            return;
        }

        try {
            await cloudDeleteClient(id);
            if (state.client && state.client._dbId === id) {
                state.client = null;
                renderClientCard();
                saveDraft(); markDirty();
            }
            await loadClients();
            renderClientsList();
            showModal(document.getElementById('clientsModal'));
            showToast('Клиент удалён');
        } catch (err) {
            showToast('Ошибка: ' + err.message);
            await loadClients();
            renderClientsList();
            showModal(document.getElementById('clientsModal'));
        }
        return;
    }
    const row = e.target.closest('[data-client-open]');
    if (row) { await openClientCardModal(row.dataset.clientOpen); }
});

function applyClientDataToEstimate(client) {
    const parts = (client.full_name || '').trim().split(/\s+/);
    state.client = {
        _dbId: client.id,
        lastName: parts[0] || '', firstName: parts[1] || '', middleName: parts.slice(2).join(' '),
        fullName: client.full_name || '',
        phone: client.phone || '', email: client.email || '',
        orgName: client.org_name || '', orgAddress: client.org_address || '',
        orgPhone: client.org_phone || '', orgEmail: client.org_email || '',
        orgInn: client.org_inn || '', orgKpp: client.org_kpp || '', orgOgrn: client.org_ogrn || '',
        bankAccount: client.bank_account || '', bankName: client.bank_name || '',
        bankCorr: client.bank_corr || '', bankBik: client.bank_bik || ''
    };
    renderClientCard();
    saveDraft(); markDirty();
    hideModal(document.getElementById('clientsModal'));
    showToast('Клиент применён к смете');
}

async function openClientCardModal(clientId) {
    const client = savedClients.find(c => c.id === clientId) || await cloudGetClient(clientId);
    if (!client) { showToast('Клиент не найден'); return; }
    document.getElementById('clientCardError').classList.add('d-none');
    document.getElementById('clientCardSuccess').classList.add('d-none');
    document.getElementById('clientCardId').value = client.id;
    document.getElementById('clientCardModalTitle').textContent = client.full_name || client.org_name || 'Карточка клиента';
    const nameParts = (client.full_name || '').trim().split(/\s+/);
    document.getElementById('ccLastName').value = nameParts[0] || '';
    document.getElementById('ccFirstName').value = nameParts[1] || '';
    document.getElementById('ccMiddleName').value = nameParts.slice(2).join(' ');
    document.getElementById('ccPhone').value = client.phone || '';
    document.getElementById('ccEmail').value = client.email || '';
    document.getElementById('ccOrgName').value = client.org_name || '';
    document.getElementById('ccOrgAddress').value = client.org_address || '';
    document.getElementById('ccOrgPhone').value = client.org_phone || '';
    document.getElementById('ccOrgEmail').value = client.org_email || '';
    document.getElementById('ccOrgInn').value = client.org_inn || '';
    document.getElementById('ccOrgKpp').value = client.org_kpp || '';
    document.getElementById('ccOrgOgrn').value = client.org_ogrn || '';
    document.getElementById('ccBankAccount').value = client.bank_account || '';
    document.getElementById('ccBankName').value = client.bank_name || '';
    document.getElementById('ccBankCorr').value = client.bank_corr || '';
    document.getElementById('ccBankBik').value = client.bank_bik || '';
    hideModal(document.getElementById('clientsModal'));
    showModal(document.getElementById('clientCardModal'));
    const listEl = document.getElementById('clientEstimatesList');
    listEl.innerHTML = '<div class="text-center text-muted py-3"><span class="spinner-border spinner-border-sm me-2"></span>Загружаем сметы…</div>';
    const estimates = await cloudEstimatesByClient(client);
    if (!estimates.length) {
        listEl.innerHTML = '<div class="text-center text-muted py-3 fst-italic">Пока нет смет с этим клиентом.</div>';
    } else {
        listEl.innerHTML = estimates.map(e => {
            const dt = e.updated_at ? new Date(e.updated_at).toLocaleDateString('ru-RU') : '—';
            return `<div class="client-estimate-row">
                <div>
                    <div class="fw-semibold">${escapeHtml(e.title || 'Без названия')}</div>
                    <div class="text-muted small">№${escapeHtml(e.number || '—')} · ${dt}</div>
                </div>
                <button type="button" class="btn btn-sm btn-brand" data-open-estimate="${e.id}">Открыть</button>
            </div>`;
        }).join('');
    }
}

document.getElementById('clientEstimatesList').addEventListener('click', async (e) => {
    const btn = e.target.closest('[data-open-estimate]');
    if (!btn) return;
    const id = btn.dataset.openEstimate;
    const item = await cloudGetById(id);
    if (!item) { showToast('Смета не найдена'); return; }
    applyStateFromStorage(item.payload);
    state.currentEstimateId = item.id;
    if (item.payload) item.payload.currentEstimateId = item.id;
    saveDraft();
    hideModal(document.getElementById('clientCardModal'));
    showToast('Загружена смета: «' + item.title + '»');
});

document.getElementById('clientCardSaveBtn').addEventListener('click', async () => {
    const id = document.getElementById('clientCardId').value;
    if (!id) return;
    const btn = document.getElementById('clientCardSaveBtn');
    const errEl = document.getElementById('clientCardError');
    const succEl = document.getElementById('clientCardSuccess');
    errEl.classList.add('d-none'); succEl.classList.add('d-none');
    btn.disabled = true; btn.textContent = 'Сохраняем...';
    try {
        const ccLast = document.getElementById('ccLastName').value.trim();
        const ccFirst = document.getElementById('ccFirstName').value.trim();
        const ccMid = document.getElementById('ccMiddleName').value.trim();
        const ccFull = [ccLast, ccFirst, ccMid].filter(Boolean).join(' ');
        const update = {
            full_name: ccFull,
            phone: document.getElementById('ccPhone').value.trim(),
            email: document.getElementById('ccEmail').value.trim(),
            org_name: document.getElementById('ccOrgName').value.trim(),
            org_address: document.getElementById('ccOrgAddress').value.trim(),
            org_phone: document.getElementById('ccOrgPhone').value.trim(),
            org_email: document.getElementById('ccOrgEmail').value.trim(),
            org_inn: document.getElementById('ccOrgInn').value.trim(),
            org_kpp: document.getElementById('ccOrgKpp').value.trim(),
            org_ogrn: document.getElementById('ccOrgOgrn').value.trim(),
            bank_account: document.getElementById('ccBankAccount').value.trim(),
            bank_name: document.getElementById('ccBankName').value.trim(),
            bank_corr: document.getElementById('ccBankCorr').value.trim(),
            bank_bik: document.getElementById('ccBankBik').value.trim()
        };
        await cloudUpdateClient(id, update);
        await loadClients();
        succEl.textContent = 'Сохранено'; succEl.classList.remove('d-none');
        showToast('Клиент обновлён');
    } catch (err) {
        errEl.textContent = err.message || 'Ошибка сохранения'; errEl.classList.remove('d-none');
    } finally { btn.disabled = false; btn.textContent = 'Сохранить'; }
});

document.getElementById('btnAddClient').addEventListener('click', () => {
    if (!requireSubscription('Создание клиента')) return;
    hideModal(document.getElementById('clientsModal'));
    setTimeout(() => {
        document.getElementById('editingClientDbId').value = '';
        document.getElementById('clientModalMode').value = 'clients';
        document.getElementById('clientModalTitle').textContent = 'Новый клиент';
        document.getElementById('clientSave').textContent = 'Сохранить';
        ['cLastName','cFirstName','cMiddleName','cPhone','cEmail','orgName','orgAddress','orgPhone','orgEmail','orgInn','orgKpp','orgOgrn','bankAccount','bankName','bankCorr','bankBik'].forEach(id => {
            const el = document.getElementById(id);
            if (el) el.value = '';
        });
        document.getElementById('btnSaveClientAsNew').classList.add('d-none');
        showModal(document.getElementById('clientModal'));
    }, 300);
});

document.getElementById('clientsSearch').addEventListener('input', renderClientsList);

document.getElementById('btnClients').addEventListener('click', async () => {
    if (!currentUser) { showToast('Войдите в аккаунт'); showModal(authModalEl); return; }
    await loadClients(); renderClientsList(); showModal(document.getElementById('clientsModal'));
});

document.getElementById('btnClientsMobile').addEventListener('click', async () => {
    if (!currentUser) { showToast('Войдите в аккаунт'); showModal(authModalEl); return; }
    const offcanvasEl = document.getElementById('mobileSidebar');
    const offcanvas = bootstrap.Offcanvas.getInstance(offcanvasEl);
    if (offcanvas) offcanvas.hide();
    await loadClients(); renderClientsList();
    setTimeout(() => showModal(document.getElementById('clientsModal')), 300);
});

document.getElementById('taxToggleSwitch').addEventListener('change', (e) => { state.taxEnabled = e.target.checked; updateTotals(); saveDraft(); markDirty(); });
document.getElementById('addTaxBtn').addEventListener('click', () => {
    state.taxRate = parseFloat(document.getElementById('taxRate').value) || 0;
    state.taxName = document.getElementById('taxName').value.trim() || 'Налог';
    updateTotals(); saveDraft(); markDirty();
    showToast(`Налог «${state.taxName}» ${state.taxRate}% применён`);
});
document.getElementById('pdfShowLogo').addEventListener('change', (e) => { state.pdfShowLogo = e.target.checked; saveDraft(); });
document.getElementById('pdfShowDirector').addEventListener('change', (e) => { state.pdfShowDirector = e.target.checked; saveDraft(); });
document.getElementById('pdfShowEmail').addEventListener('change', (e) => { state.pdfShowEmail = e.target.checked; saveDraft(); });
document.getElementById('pdfShowPhone').addEventListener('change', (e) => { state.pdfShowPhone = e.target.checked; saveDraft(); });
document.getElementById('pdfShowBlocks').addEventListener('change', (e) => { state.pdfShowBlocks = e.target.checked; saveDraft(); });
document.getElementById('pdfShowItemPrice').addEventListener('change', (e) => { state.pdfShowItemPrice = e.target.checked; saveDraft(); });
document.getElementById('pdfShowItemSum').addEventListener('change', (e) => { state.pdfShowItemSum = e.target.checked; saveDraft(); });

document.getElementById('pdfBgColor').addEventListener('input', (e) => { state.pdfBgColor = e.target.value; saveDraft(); });
document.getElementById('pdfLogoSize').addEventListener('input', (e) => {
    state.pdfLogoSize = parseInt(e.target.value);
    document.getElementById('pdfLogoSizeLabel').textContent = state.pdfLogoSize + ' мм';
    saveDraft();
});

document.getElementById('discountValue').addEventListener('input', (e) => {
    state.discountValue = parseFloat(e.target.value) || 0;
    updateTotals(); saveDraft(); markDirty();
});
document.getElementById('discountType').addEventListener('change', (e) => {
    state.discountType = e.target.value;
    updateTotals(); saveDraft(); markDirty();
});

document.getElementById('pdfFontSelect').addEventListener('change', async (e) => {
    state.pdfFont = e.target.value;
    saveDraft();
    const sel = e.target;
    const hint = document.getElementById('pdfFontHint');
    sel.classList.remove('is-invalid');
    const cfg = FONT_MAP[state.pdfFont];
    if (!cfg) return;
    if (cfg.builtin) { hint.textContent = 'Встроенный шрифт PDF — ' + cfg.name; hint.style.color = '#198754'; return; }
    try {
        const r = await fetch(cfg.regular, { method: 'HEAD' });
        if (!r.ok) { sel.classList.add('is-invalid'); hint.textContent = 'Файл не найден в Supabase. Будет использован Arial.'; hint.style.color = 'var(--accent)'; }
        else { hint.textContent = 'Шрифт доступен. Используется: Montserrat'; hint.style.color = '#198754'; }
    } catch (err) {
        sel.classList.add('is-invalid');
        hint.textContent = 'Не удалось проверить шрифт. Проверьте интернет.';
        hint.style.color = 'var(--accent)';
    }
});

document.getElementById('settingsModal').addEventListener('show.bs.modal', async () => {
    document.getElementById('taxToggleSwitch').checked = state.taxEnabled;
    document.getElementById('taxRate').value = state.taxRate;
    document.getElementById('taxName').value = state.taxName;
    document.getElementById('pdfShowLogo').checked = state.pdfShowLogo !== false;
    document.getElementById('pdfShowDirector').checked = state.pdfShowDirector !== false;
    document.getElementById('pdfShowEmail').checked = state.pdfShowEmail !== false;
    document.getElementById('pdfShowPhone').checked = state.pdfShowPhone !== false;
    document.getElementById('pdfShowBlocks').checked = state.pdfShowBlocks !== false;
    document.getElementById('pdfShowItemPrice').checked = state.pdfShowItemPrice !== false;
    document.getElementById('pdfShowItemSum').checked = state.pdfShowItemSum !== false;
    document.getElementById('pdfBgColor').value = state.pdfBgColor || '#FFFFFF';
    document.getElementById('pdfLogoSize').value = state.pdfLogoSize || 60;
    document.getElementById('pdfLogoSizeLabel').textContent = (state.pdfLogoSize || 60) + ' мм';
    document.getElementById('pdfFontSelect').value = state.pdfFont || 'montserrat';

    const sel = document.getElementById('pdfFontSelect');
    const hint = document.getElementById('pdfFontHint');
    sel.classList.remove('is-invalid');
    const cfg = FONT_MAP[state.pdfFont || 'montserrat'];
    if (!cfg) return;
    if (cfg.builtin) { hint.textContent = 'Встроенный шрифт PDF — ' + cfg.name; hint.style.color = '#198754'; return; }
    try {
        const r = await fetch(cfg.regular, { method: 'HEAD' });
        if (!r.ok) { sel.classList.add('is-invalid'); hint.textContent = 'Файл не найден в Supabase. Будет использован Arial.'; hint.style.color = 'var(--accent)'; }
        else { hint.textContent = 'Шрифт доступен. Используется: Montserrat'; hint.style.color = '#198754'; }
    } catch (e) {}
});

function openItemModal(opts = {}) {
    const { mode = 'create', blockId = null, itemIndex = null } = opts;
    state.editing = { mode, blockId, itemIndex };
    const info = document.getElementById('itemBlockInfo');
    const title = document.getElementById('itemModalTitle');
    const btn = document.getElementById('itemCreate');
    let data = { name: '', desc: '', sku: '', unit: 'шт', qty: 1, price: 0, cost: 0 };
    if (mode === 'edit') {
        if (blockId != null) {
            const block = state.structure.find(n => n.type === 'block' && n.id === blockId);
            data = { ...block.items[itemIndex] };
            info.classList.remove('d-none');
            info.innerHTML = `<i class="fas fa-folder me-1"></i>Блок: <strong>${escapeHtml(block.name)}</strong> — редактирование`;
        } else { data = { ...state.structure[itemIndex].data }; info.classList.add('d-none'); }
        title.textContent = 'Редактировать позицию'; btn.textContent = 'Сохранить';
    } else {
        if (blockId != null) {
            const block = state.structure.find(n => n.type === 'block' && n.id === blockId);
            info.classList.remove('d-none');
            info.innerHTML = `<i class="fas fa-folder me-1"></i>Добавление в блок: <strong>${escapeHtml(block.name)}</strong>`;
            title.textContent = 'Позиция в блоке';
        } else { info.classList.add('d-none'); title.textContent = 'Позиция сметы'; }
        btn.textContent = 'Создать строку';
    }
    document.getElementById('itemName').value = data.name;
    document.getElementById('itemDesc').value = data.desc;
    document.getElementById('itemSku').value = data.sku;
    document.getElementById('itemUnit').value = data.unit;
    document.getElementById('itemQty').value = data.qty;
    document.getElementById('itemPrice').value = data.price;
    document.getElementById('itemCost').value = data.cost;
    document.getElementById('itemName').classList.remove('is-invalid');
    showModal(itemModalEl);
}

function saveItem() {
    const nameEl = document.getElementById('itemName');
    const name = nameEl.value.trim();
    if (!name) { nameEl.classList.add('is-invalid'); nameEl.focus(); showToast('Введите наименование'); return; }
    nameEl.classList.remove('is-invalid');
    const item = {
        name, desc: document.getElementById('itemDesc').value.trim(),
        sku: document.getElementById('itemSku').value.trim(),
        unit: document.getElementById('itemUnit').value,
        qty: parseFloat(document.getElementById('itemQty').value) || 0,
        price: parseFloat(document.getElementById('itemPrice').value) || 0,
        cost: parseFloat(document.getElementById('itemCost').value) || 0
    };
    const { mode, blockId, itemIndex } = state.editing;
    if (mode === 'edit') {
        if (blockId != null) state.structure.find(n => n.type === 'block' && n.id === blockId).items[itemIndex] = item;
        else state.structure[itemIndex].data = item;
        showToast('Позиция обновлена');
    } else {
        if (blockId != null) state.structure.find(n => n.type === 'block' && n.id === blockId).items.push(item);
        else state.structure.push({ type: 'item', data: item });
        showToast('Позиция добавлена');
    }
    hideModal(itemModalEl); renderItems(); saveDraft(); markDirty();
}

function saveBlock() {
    const nameEl = document.getElementById('blockName');
    const name = nameEl.value.trim();
    if (!name) { nameEl.classList.add('is-invalid'); nameEl.focus(); showToast('Введите название'); return; }
    nameEl.classList.remove('is-invalid');
    if (state.editing.mode === 'editBlock') {
        const block = state.structure.find(n => n.type === 'block' && n.id === state.editing.blockId);
        if (block) block.name = name;
        showToast('Блок переименован');
    } else {
        state.blockSeq++;
        state.structure.push({ type: 'block', id: state.blockSeq, name, items: [] });
        showToast('Блок создан');
    }
    hideModal(blockModalEl); renderItems(); saveDraft(); markDirty();
}

document.getElementById('itemsContainer').addEventListener('click', (e) => {
    const btn = e.target.closest('[data-action]');
    if (!btn) return;
    const action = btn.dataset.action;
    if (action === 'add-to-block') openItemModal({ mode: 'create', blockId: parseInt(btn.dataset.blockId, 10) });
    else if (action === 'remove-block') {
        const id = parseInt(btn.dataset.blockId, 10);
        state.structure = state.structure.filter(n => !(n.type === 'block' && n.id === id));
        renderItems(); saveDraft(); markDirty(); showToast('Блок удалён');
    } else if (action === 'rename-block') {
        const id = parseInt(btn.dataset.blockId, 10);
        const block = state.structure.find(n => n.type === 'block' && n.id === id);
        if (!block) return;
        state.editing = { mode: 'editBlock', blockId: id, itemIndex: null };
        document.getElementById('blockModalTitle').textContent = 'Переименовать блок';
        document.getElementById('blockCreate').textContent = 'Сохранить';
        document.getElementById('blockName').value = block.name;
        document.getElementById('blockName').classList.remove('is-invalid');
        showModal(blockModalEl);
    } else if (action === 'edit-item') {
        const blockId = btn.dataset.blockId !== undefined ? parseInt(btn.dataset.blockId, 10) : null;
        const itemIndex = btn.dataset.itemIndex !== undefined ? parseInt(btn.dataset.itemIndex, 10) : parseInt(btn.dataset.node, 10);
        openItemModal({ mode: 'edit', blockId, itemIndex });
    } else if (action === 'copy-item') {
        const blockId = btn.dataset.blockId !== undefined ? parseInt(btn.dataset.blockId, 10) : null;
        if (blockId != null) {
            const block = state.structure.find(n => n.type === 'block' && n.id === blockId);
            if (block) {
                const idx = parseInt(btn.dataset.itemIndex, 10);
                const orig = block.items[idx];
                if (orig) {
                    block.items.splice(idx + 1, 0, JSON.parse(JSON.stringify(orig)));
                    showToast('Позиция скопирована');
                }
            }
        } else {
            const nodeIdx = parseInt(btn.dataset.node, 10);
            const node = state.structure[nodeIdx];
            if (node && node.type === 'item') {
                state.structure.splice(nodeIdx + 1, 0, { type: 'item', data: JSON.parse(JSON.stringify(node.data)) });
                showToast('Позиция скопирована');
            }
        }
        renderItems(); saveDraft(); markDirty();
    } else if (action === 'save-to-catalog') {
        let item;
        if (btn.dataset.blockId !== undefined) {
            const block = state.structure.find(n => n.type === 'block' && n.id === parseInt(btn.dataset.blockId, 10));
            item = block ? block.items[parseInt(btn.dataset.itemIndex, 10)] : null;
        } else { item = state.structure[parseInt(btn.dataset.node, 10)]?.data; }
        if (item) saveItemToCatalog(item);
    } else if (action === 'del-item') {
        const blockId = btn.dataset.blockId !== undefined ? parseInt(btn.dataset.blockId, 10) : null;
        if (blockId != null) {
            const block = state.structure.find(n => n.type === 'block' && n.id === blockId);
            if (block) block.items.splice(parseInt(btn.dataset.itemIndex, 10), 1);
        } else { state.structure.splice(parseInt(btn.dataset.node, 10), 1); }
        renderItems(); saveDraft(); markDirty(); showToast('Позиция удалена');
    }
});

document.getElementById('btnAddItem').addEventListener('click', () => openItemModal({ mode: 'create', blockId: null }));
document.getElementById('btnAddBlock').addEventListener('click', () => {
    state.editing = { mode: 'createBlock', blockId: null, itemIndex: null };
    document.getElementById('blockModalTitle').textContent = 'Новый блок';
    document.getElementById('blockCreate').textContent = 'Создать блок';
    document.getElementById('blockName').value = '';
    document.getElementById('blockName').classList.remove('is-invalid');
    showModal(blockModalEl);
});
document.getElementById('itemCreate').addEventListener('click', saveItem);
document.getElementById('blockCreate').addEventListener('click', saveBlock);
document.getElementById('itemName').addEventListener('keydown', e => { if (e.key === 'Enter') { e.preventDefault(); saveItem(); } });
document.getElementById('blockName').addEventListener('keydown', e => { if (e.key === 'Enter') { e.preventDefault(); saveBlock(); } });

document.getElementById('itemFromCatalog').addEventListener('click', () => {
    hideModal(itemModalEl);
    const blockId = state.editing.blockId;
    renderCatalog();
    document.getElementById('itemSelectModal').dataset.targetBlockId = blockId != null ? String(blockId) : '';
    showModal(document.getElementById('itemSelectModal'));
});

document.getElementById('btnCatalogAdd').addEventListener('click', () => openCatalogItemModal(null));
document.getElementById('catalogItemSave').addEventListener('click', saveCatalogItem);
document.getElementById('catName').addEventListener('keydown', e => { if (e.key === 'Enter') { e.preventDefault(); saveCatalogItem(); } });
document.getElementById('catalogSearch').addEventListener('input', (e) => { catalogFilter = e.target.value; renderCatalog(); });

document.getElementById('catalogBody').addEventListener('click', (e) => {
    const addBtn = e.target.closest('[data-cat-add]');
    if (addBtn) {
        const targetBlockAttr = document.getElementById('itemSelectModal').dataset.targetBlockId;
        const targetBlockId = targetBlockAttr ? parseInt(targetBlockAttr, 10) : null;
        addFromCatalogByIndex(parseInt(addBtn.dataset.catAdd, 10), targetBlockId);
        return;
    }
    const editBtn = e.target.closest('[data-cat-edit]');
    if (editBtn) { openCatalogItemModal(parseInt(editBtn.dataset.catEdit, 10)); return; }
    const delBtn = e.target.closest('[data-cat-del]');
    if (delBtn) { deleteCatalogItem(parseInt(delBtn.dataset.catDel, 10)); return; }
});

document.querySelector('[data-bs-target="#itemSelectModal"]').addEventListener('click', () => {
    renderCatalog();
    document.getElementById('itemSelectModal').dataset.targetBlockId = '';
});

['estimateNumber','estimateDate','estimateTitle','paymentTerms','deadlineTerms'].forEach(id => {
    const el = document.getElementById(id);
    if (el) {
        el.addEventListener('input', saveDraft);
        el.addEventListener('input', markDirty);
    }
});

document.getElementById('btnAutoNumber').addEventListener('click', async () => {
    document.getElementById('estimateNumber').value = await getNextEstimateNumber();
    saveDraft(); markDirty();
    showToast('Номер обновлён');
});

function collectStateForStorage() {
    return {
        estimateNumber: document.getElementById('estimateNumber').value,
        estimateDate: document.getElementById('estimateDate').value,
        estimateTitle: document.getElementById('estimateTitle').value,
        clientName: document.getElementById('clientName').textContent,
        paymentTerms: document.getElementById('paymentTerms').value,
        deadlineTerms: document.getElementById('deadlineTerms').value,
        structure: JSON.parse(JSON.stringify(state.structure)),
        blockSeq: state.blockSeq,
        client: state.client ? { ...state.client } : null,
        currentEstimateId: state.currentEstimateId,
        discountType: state.discountType,
        discountValue: state.discountValue,
    };
}

function applyStateFromStorage(payload) {
    payload = payload || {};
    document.getElementById('estimateNumber').value = payload.estimateNumber || '';
    document.getElementById('estimateDate').value = payload.estimateDate || '';
    document.getElementById('estimateTitle').value = payload.estimateTitle || '';
    document.getElementById('paymentTerms').value = payload.paymentTerms || '';
    document.getElementById('deadlineTerms').value = payload.deadlineTerms || '';
    state.structure = payload.structure || [];
    state.blockSeq = payload.blockSeq || 0;
    state.client = payload.client || null;
    state.currentEstimateId = payload.currentEstimateId || null;
    state.discountType = payload.discountType || 'percent';
    state.discountValue = Number(payload.discountValue) || 0;
    syncDiscountUI();
    renderItems(); renderClientCard();
    markClean();
}

function clearFormForUser() {
    document.getElementById('estimateNumber').value = '';
    document.getElementById('estimateDate').value = new Date().toISOString().slice(0, 10);
    document.getElementById('estimateTitle').value = '';
    document.getElementById('paymentTerms').value = '';
    document.getElementById('deadlineTerms').value = '';
    state.structure = [];
    state.blockSeq = 0;
    state.client = null;
    state.currentEstimateId = null;
    state.discountType = 'percent';
    state.discountValue = 0;
    syncDiscountUI();
    renderItems();
    renderClientCard();
    markClean();
}

let _saveInProgress = false;
async function saveCurrentEstimate() {
    if (_saveInProgress) return;
    if (!currentUser) { showToast('Войдите в аккаунт'); showModal(authModalEl); return; }
    _saveInProgress = true;
    try {
        const title = document.getElementById('estimateTitle').value.trim() || 'Без названия';
        const number = document.getElementById('estimateNumber').value.trim() || '—';
        const payload = collectStateForStorage();
        const isUpdate = !!state.currentEstimateId;
        const isLocalId = isUpdate && state.currentEstimateId.startsWith('local_');
        const localItem = {
            id: isUpdate ? state.currentEstimateId : ('local_' + Date.now()),
            title, number, createdAt: new Date().toISOString(), updatedAt: new Date().toISOString(), payload
        };
        const list = loadAllSaved();
        if (isUpdate) {
            const idx = list.findIndex(x => x.id === localItem.id);
            if (idx !== -1) { localItem.createdAt = list[idx].createdAt || localItem.createdAt; list[idx] = { ...list[idx], ...localItem }; }
            else list.unshift(localItem);
        } else { list.unshift(localItem); state.currentEstimateId = localItem.id; }
        saveAllSaved(list);

        if (!hasActiveAccess()) {
            saveGlobalSettings();
            showToast('Сохранено локально. Для облака и PDF оформите подписку.');
            openPricingModal();
            return;
        }

        try {
            if (isUpdate && !isLocalId) {
                await cloudUpdate(state.currentEstimateId, localItem);
                showToast('Смета обновлена в облаке');
            } else {
                const saved = await cloudInsert(localItem);
                if (saved && saved[0] && saved[0].id) {
                    state.currentEstimateId = saved[0].id;
                    const lst = loadAllSaved();
                    const i = lst.findIndex(x => x.id === localItem.id);
                    if (i !== -1) { lst[i].id = saved[0].id; lst[i].payload = { ...lst[i].payload, currentEstimateId: saved[0].id }; saveAllSaved(lst); }
                }
                showToast('Смета сохранена в облако');
            }
            markClean();
        } catch (e) { showToast('Сохранено локально (нет связи с облаком)'); }
        finally { saveGlobalSettings(); }
    } finally {
        _saveInProgress = false;
    }
}

async function saveAsNewEstimate() {
    if (!currentUser) { showToast('Войдите в аккаунт'); showModal(authModalEl); return; }
    if (!requireSubscription('Создание новой сметы')) return;
    if (_saveInProgress) return;
    state.currentEstimateId = null;
    document.getElementById('estimateNumber').value = await getNextEstimateNumber();
    await saveCurrentEstimate();
    showToast('Создана новая смета (копия текущей)');
}

function clearAllFields() {
    document.getElementById('estimateNumber').value = '';
    document.getElementById('estimateDate').value = '';
    document.getElementById('estimateTitle').value = '';
    document.getElementById('paymentTerms').value = '';
    document.getElementById('deadlineTerms').value = '';
    state.structure = []; state.blockSeq = 0; state.client = null; state.currentEstimateId = null;
    state.discountType = 'percent'; state.discountValue = 0;
    syncDiscountUI();
    renderItems(); renderClientCard(); clearDraft(); markClean();
    showToast('Все поля очищены');
}

async function renderSavedList() {
    const body = document.getElementById('savedBody');
    const loading = document.getElementById('savedLoading');
    const wrap = document.getElementById('savedTableWrap');
    loading.classList.remove('d-none'); wrap.classList.add('d-none'); body.innerHTML = '';
    let list = [];
    try { list = await cloudListAll(); saveAllSaved(list); } catch (e) { list = loadAllSaved(); }
    loading.classList.add('d-none'); wrap.classList.remove('d-none');
    if (!list.length) { body.innerHTML = '<tr><td colspan="4" class="saved-empty">Пока нет сохранённых смет.</td></tr>'; return; }
    body.innerHTML = list.map(item => {
        const dt = item.updated_at ? new Date(item.updated_at).toLocaleString('ru-RU') : item.updatedAt ? new Date(item.updatedAt).toLocaleString('ru-RU') : '—';
        return `<tr>
            <td>${escapeHtml(item.title)}</td><td>${escapeHtml(item.number || '')}</td><td>${dt}</td>
            <td class="actions">
                <div class="actions-vertical">
                    <button type="button" class="btn btn-sm btn-outline-primary" data-saved-open="${item.id}" title="Открыть"><i class="fas fa-folder-open"></i></button>
                    <button type="button" class="btn btn-sm btn-outline-secondary" data-dup-estimate="${item.id}" title="Дублировать"><i class="fas fa-copy"></i></button>
                    <button type="button" class="btn btn-sm btn-outline-danger" data-saved-delete="${item.id}" title="Удалить"><i class="far fa-trash"></i></button>
                </div>
            </td>
        </tr>`;
    }).join('');
}

document.getElementById('savedBody').addEventListener('click', async (e) => {
    const openBtn = e.target.closest('[data-saved-open]');
    if (openBtn) {
        const id = openBtn.dataset.savedOpen;
        const item = await cloudGetById(id);
        if (!item) { showToast('Смета не найдена'); return; }
        applyStateFromStorage(item.payload);
        state.currentEstimateId = item.id;
        if (item.payload) item.payload.currentEstimateId = item.id;
        saveDraft();
        hideModal(document.getElementById('savedModal'));
        showToast('Загружена смета: «' + item.title + '»');
        return;
    }
    const dupBtn = e.target.closest('[data-dup-estimate]');
    if (dupBtn) {
        if (!requireSubscription('Дублирование сметы')) return;
        const id = dupBtn.dataset.dupEstimate;
        const orig = await cloudGetById(id);
        if (!orig) { showToast('Смета не найдена'); return; }
        try {
            await cloudInsert({
                title: (orig.title || 'Смета') + ' (копия)',
                number: orig.number,
                payload: { ...orig.payload, currentEstimateId: null }
            });
            showToast('Смета скопирована');
            await renderSavedList();
        } catch (err) { showToast('Ошибка: ' + err.message); }
        return;
    }
    const delBtn = e.target.closest('[data-saved-delete]');
    if (delBtn) {
        const id = delBtn.dataset.savedDelete;

        await closeModalAndWait('savedModal');
        forceCloseAllModals();

        const ok = await askConfirm('Удалить сохранённую смету?', 'Удаление сметы', 'Да, удалить');

        if (!ok) {
            renderSavedList();
            showModal(document.getElementById('savedModal'));
            return;
        }

        const list = loadAllSaved().filter(x => x.id !== id);
        saveAllSaved(list);
        if (!id.startsWith('local_')) {
            try { await cloudDelete(id); } catch (e) { console.warn(e); }
        }

        if (state.currentEstimateId === id) {
            state.currentEstimateId = null;
            document.getElementById('estimateNumber').value = '';
            document.getElementById('estimateDate').value = '';
            document.getElementById('estimateTitle').value = '';
            document.getElementById('paymentTerms').value = '';
            document.getElementById('deadlineTerms').value = '';
            state.structure = [];
            state.blockSeq = 0;
            state.client = null;
            state.discountType = 'percent';
            state.discountValue = 0;
            syncDiscountUI();
            renderItems();
            renderClientCard();
            clearDraft();
            markClean();
        }

        renderSavedList();
        showModal(document.getElementById('savedModal'));
        showToast('Смета удалена');
    }
});

document.getElementById('btnSave').addEventListener('click', saveCurrentEstimate);
document.getElementById('btnSaveAsNew').addEventListener('click', () => { saveAsNewEstimate(); });
document.getElementById('btnSaveAsNewMobile').addEventListener('click', () => { saveAsNewEstimate(); });
document.getElementById('btnOpenSaved').addEventListener('click', () => {
    if (!currentUser) { showToast('Войдите в аккаунт'); showModal(authModalEl); return; }
    renderSavedList(); showModal(document.getElementById('savedModal'));
});
document.getElementById('btnOpenSavedMobile').addEventListener('click', () => {
    if (!currentUser) { showToast('Войдите в аккаунт'); showModal(authModalEl); return; }
    renderSavedList(); showModal(document.getElementById('savedModal'));
    const offcanvasEl = document.getElementById('mobileSidebar');
    const offcanvas = bootstrap.Offcanvas.getInstance(offcanvasEl);
    if (offcanvas) offcanvas.hide();
});

document.getElementById('btnClearAll').addEventListener('click', () => { showModal(document.getElementById('clearConfirmModal')); });
document.getElementById('confirmClearBtn').addEventListener('click', () => { clearAllFields(); hideModal(document.getElementById('clearConfirmModal')); });

function collectEstimateData() {
    const number = document.getElementById('estimateNumber').value.trim() || '—';
    const dateVal = document.getElementById('estimateDate').value;
    const dateStr = dateVal ? new Date(dateVal).toLocaleDateString('ru-RU') : new Date().toLocaleDateString('ru-RU');
    const title = document.getElementById('estimateTitle').value.trim() || 'Смета';
    const payment = document.getElementById('paymentTerms').value.trim();
    const deadline = document.getElementById('deadlineTerms').value.trim();
    const subtotal = allItems().reduce((a, it) => a + it.qty * it.price, 0);
    let discountAmount = 0;
    if (state.discountValue > 0) {
        if (state.discountType === 'percent') discountAmount = subtotal * state.discountValue / 100;
        else discountAmount = Math.min(state.discountValue, subtotal);
    }
    const taxBase = subtotal - discountAmount;
    const tax = state.taxEnabled ? taxBase * state.taxRate / 100 : 0;
    const total = taxBase + tax;
    return { number, dateStr, title, payment, deadline, subtotal, discountAmount, taxBase, tax, total,
             discountType: state.discountType, discountValue: state.discountValue,
             taxName: state.taxName, taxEnabled: state.taxEnabled, structure: state.structure,
             client: state.client,
             pdfShowDirector: state.pdfShowDirector, pdfShowEmail: state.pdfShowEmail,
             pdfShowPhone: state.pdfShowPhone, pdfShowBlocks: state.pdfShowBlocks };
}

let logoCache = null;
const fontCacheMap = {};
const warnedFonts = new Set();

const FONT_MAP = {
    montserrat: {
        name: 'Montserrat',
        regular: 'https://flyiflyjtjbgxcmyunfo.supabase.co/storage/v1/object/public/fonts/Montserrat-Regular.ttf',
        bold:    'https://flyiflyjtjbgxcmyunfo.supabase.co/storage/v1/object/public/fonts/Montserrat-Bold.ttf',
        builtin: false
    },
    helvetica: { name: 'helvetica', builtin: true },
    times:     { name: 'times',     builtin: true }
};

async function fetchFont(url) {
    const r = await fetch(url, { mode: 'cors' });
    if (!r.ok) throw new Error('HTTP ' + r.status);
    return await r.arrayBuffer();
}
function bufToB64(buf) {
    const bytes = new Uint8Array(buf);
    let binary = '';
    const chunk = 0x8000;
    for (let i = 0; i < bytes.length; i += chunk) binary += String.fromCharCode.apply(null, bytes.subarray(i, i + chunk));
    return btoa(binary);
}

async function loadFontFor(key) {
    if (fontCacheMap[key]) return fontCacheMap[key];
    const cfg = FONT_MAP[key] || FONT_MAP.montserrat;
    if (cfg.builtin) throw new Error('Встроенный шрифт — не требует загрузки');
    try {
        const [regBuf, boldBuf] = await Promise.all([fetchFont(cfg.regular), fetchFont(cfg.bold)]);
        fontCacheMap[key] = { regular: regBuf, bold: boldBuf, name: cfg.name };
        return fontCacheMap[key];
    } catch (e) {
        console.warn('Шрифт ' + key + ' не загружен:', e.message);
        if (key !== 'montserrat') {
            if (!warnedFonts.has(key)) {
                warnedFonts.add(key);
                showToast('Шрифт "' + key + '" не загружен. Используется Montserrat.');
            }
            return await loadFontFor('montserrat');
        }
        throw new Error('Не удалось загрузить Montserrat. Проверьте папку fonts/ в Supabase.');
    }
}

async function loadLogoAsDataURL(url) {
    if (!url) return null;
    if (logoCache && logoCache.url === url) return logoCache.dataUrl;
    try {
        const res = await fetch(url, { mode: 'cors' });
        if (!res.ok) throw new Error('HTTP ' + res.status);
        const blob = await res.blob();
        const dataUrl = await new Promise((resolve, reject) => {
            const reader = new FileReader();
            reader.onload = () => resolve(reader.result);
            reader.onerror = reject;
            reader.readAsDataURL(blob);
        });
        logoCache = { url, dataUrl };
        return dataUrl;
    } catch (e) { return null; }
}

async function buildPDFDoc() {
    const d = collectEstimateData();
    const { jsPDF } = window.jspdf;

    const fontKey = ['montserrat','helvetica','times'].includes(state.pdfFont) ? state.pdfFont : 'montserrat';
    const cfg = FONT_MAP[fontKey];
    let fontName;
    if (cfg.builtin) { fontName = cfg.name; }
    else { const fontData = await loadFontFor(fontKey); fontName = fontData.name; }

    let logoData = null;
    if (state.pdfShowLogo !== false) {
        if (userProfile?.logo_url) logoData = await loadLogoAsDataURL(userProfile.logo_url);
        if (!logoData) logoData = await loadLogoAsDataURL(LOGO_URL);
    }

    const doc = new jsPDF({ unit: 'mm', format: 'a4', orientation: 'portrait' });

    if (!cfg.builtin) {
        const fontData = await loadFontFor(fontKey);
        doc.addFileToVFS(fontName + '-Regular.ttf', bufToB64(fontData.regular));
        doc.addFont(fontName + '-Regular.ttf', fontName, 'normal');
        doc.addFileToVFS(fontName + '-Bold.ttf', bufToB64(fontData.bold));
        doc.addFont(fontName + '-Bold.ttf', fontName, 'bold');
    }

    const pageW = doc.internal.pageSize.getWidth();
    const pageH = doc.internal.pageSize.getHeight();
    const marginX = 15;
    let y = 15;

    const bgHex = state.pdfBgColor || '#FFFFFF';
    const bgRgb = hexToRgb(bgHex);
    const isWhiteBg = bgHex.toUpperCase() === '#FFFFFF';

    const luminance = (0.299 * bgRgb.r + 0.587 * bgRgb.g + 0.114 * bgRgb.b) / 255;
    const textColor = isWhiteBg ? [0, 0, 0] : (luminance < 0.5 ? [255, 255, 255] : [20, 20, 20]);
    const tableFill = isWhiteBg ? false : [bgRgb.r, bgRgb.g, bgRgb.b];

    const paintedPages = new Set();
    function paintPageBg(pageNum) {
        if (isWhiteBg) return;
        if (paintedPages.has(pageNum)) return;
        paintedPages.add(pageNum);
        doc.setPage(pageNum);
        doc.setFillColor(bgRgb.r, bgRgb.g, bgRgb.b);
        doc.rect(0, 0, pageW, pageH, 'F');
    }
    function addPageWithBg() {
        doc.addPage();
        const pn = doc.internal.getCurrentPageInfo().pageNumber;
        paintPageBg(pn);
    }

    paintPageBg(1);

    const logoMm = state.pdfLogoSize || 60;
    if (logoData) {
        try {
            const imgProps = doc.getImageProperties(logoData);
            const maxW = logoMm;
            const maxH = logoMm * 0.5;
            let w = maxW; let h = (imgProps.height * w) / imgProps.width;
            if (h > maxH) { h = maxH; w = (imgProps.width * h) / imgProps.height; }
            doc.addImage(logoData, 'PNG', marginX, y - 4, w, h);
            y += h + 10;
        } catch (e) {
            doc.setFont(fontName, 'bold'); doc.setFontSize(16); doc.setTextColor(textColor[0], textColor[1], textColor[2]);
            doc.text('СЧИТАЮ СМЕТУ', marginX, y); y += 12;
        }
    } else {
        doc.setFont(fontName, 'bold'); doc.setFontSize(16); doc.setTextColor(textColor[0], textColor[1], textColor[2]);
        doc.text('СЧИТАЮ СМЕТУ', marginX, y); y += 12;
    }

    doc.setTextColor(textColor[0], textColor[1], textColor[2]);
    doc.setFont(fontName, 'bold'); doc.setFontSize(14);
    doc.text(`${d.title} №${d.number}`, marginX, y); y += 6;
    doc.setFont(fontName, 'normal'); doc.setFontSize(10);
    doc.text(`от ${d.dateStr}`, marginX, y); y += 8;

    if (d.client) {
        const c = d.client;
        const rows = [];
        const push = (label, val) => { if (val && String(val).trim()) rows.push([label, val]); };
        const fio = c.fullName || [c.lastName, c.firstName, c.middleName].filter(Boolean).join(' ');
        push('Контактное лицо', fio); push('Телефон', c.phone); push('E-mail', c.email);
        push('Организация', c.orgName); push('Адрес', c.orgAddress);
        push('Телефон орг.', c.orgPhone); push('E-mail орг.', c.orgEmail);
        push('ИНН', c.orgInn); push('КПП', c.orgKpp); push('ОГРН', c.orgOgrn);
        push('Счет', c.bankAccount); push('Банк', c.bankName);
        push('Корр. счет', c.bankCorr); push('БИК', c.bankBik);
        if (rows.length) {
            doc.autoTable({
                startY: y, body: rows, theme: 'grid',
                styles: { font: fontName, fontSize: 9, cellPadding: 2, fillColor: tableFill, textColor: textColor },
                columnStyles: {
                    0: { cellWidth: 45, fontStyle: 'bold', fillColor: isWhiteBg ? [245, 247, 250] : [Math.max(0, bgRgb.r - 15), Math.max(0, bgRgb.g - 15), Math.max(0, bgRgb.b - 15)] },
                    1: { cellWidth: 'auto' }
                },
                margin: { left: marginX, right: marginX },
                willDrawPage: (data) => paintPageBg(data.pageNumber)
            });
            y = doc.lastAutoTable.finalY + 8;
        }
    }

    const showPrice = state.pdfShowItemPrice !== false;
    const showSum = state.pdfShowItemSum !== false;

    const headRow = ['№', 'Наименование', 'Кол-во', 'Ед.'];
    if (showPrice) headRow.push('Стоимость');
    if (showSum) headRow.push('Сумма');

    const colStyles = {
        0: { cellWidth: 12, halign: 'center' },
        1: { cellWidth: 'auto' },
        2: { cellWidth: 18, halign: 'center' },
        3: { cellWidth: 18, halign: 'center' }
    };
    let cIdx = 4;
    if (showPrice) { colStyles[cIdx] = { cellWidth: 30, halign: 'right' }; cIdx++; }
    if (showSum)   { colStyles[cIdx] = { cellWidth: 30, halign: 'right' }; }

    const body = [];
    let blockNum = 0; let topItemNum = 0;
    d.structure.forEach(node => {
        if (node.type === 'item') {
            topItemNum++;
            const row = [String(topItemNum), node.data.name + (node.data.desc ? '\n' + node.data.desc : ''), String(node.data.qty), node.data.unit];
            if (showPrice) row.push(fmtNum(node.data.price) + ' ₽');
            if (showSum) row.push(fmtNum(node.data.qty * node.data.price) + ' ₽');
            body.push(row);
        } else {
            blockNum++;
            const blockSum = node.items.reduce((a, it) => a + it.qty * it.price, 0);
            const blockLabel = 'БЛОК: ' + node.name + (showSum ? '' : ' — ' + fmtNum(blockSum) + ' ₽');
            const blockRow = [
                { content: String(blockNum), styles: { fontStyle: 'bold', fillColor: [238, 244, 253], textColor: 20 } },
                { content: blockLabel, styles: { fontStyle: 'bold', fillColor: [238, 244, 253], textColor: 20 } },
                { content: '', styles: { fillColor: [238, 244, 253] } },
                { content: '', styles: { fillColor: [238, 244, 253] } }
            ];
            if (showPrice) blockRow.push({ content: '', styles: { fillColor: [238, 244, 253] } });
            if (showSum) blockRow.push({ content: fmtNum(blockSum) + ' ₽', styles: { fontStyle: 'bold', fillColor: [238, 244, 253], textColor: 20 } });
            body.push(blockRow);
            node.items.forEach((it, idx) => {
                const row = [`${blockNum}.${idx + 1}`, '    ' + it.name + (it.desc ? '\n' + it.desc : ''), String(it.qty), it.unit];
                if (showPrice) row.push(fmtNum(it.price) + ' ₽');
                if (showSum) row.push(fmtNum(it.qty * it.price) + ' ₽');
                body.push(row);
            });
        }
    });

    doc.autoTable({
        startY: y,
        head: [headRow],
        body, theme: 'grid',
        styles: { font: fontName, fontSize: 9, cellPadding: 2, valign: 'middle', fillColor: tableFill, textColor: textColor },
        headStyles: { font: fontName, fontStyle: 'bold', fillColor: [240, 240, 240], textColor: 20 },
        columnStyles: colStyles,
        margin: { left: marginX, right: marginX },
        willDrawPage: (data) => paintPageBg(data.pageNumber)
    });

    y = doc.lastAutoTable.finalY + 10;

    if (d.pdfShowBlocks !== false) {
        const blockRows = [];
        let bNum = 0;
        d.structure.forEach(node => { if (node.type === 'block') { bNum++; const blockSum = node.items.reduce((a, it) => a + it.qty * it.price, 0); blockRows.push([String(bNum), node.name, fmtNum(blockSum) + ' ₽']); } });
        const topItemsSum = d.structure.filter(n => n.type === 'item').reduce((a, n) => a + n.data.qty * n.data.price, 0);
        if (blockRows.length || topItemsSum > 0) {
            if (y > pageH - 60) { addPageWithBg(); y = 20; }
            doc.setFont(fontName, 'bold'); doc.setFontSize(11); doc.setTextColor(textColor[0], textColor[1], textColor[2]);
            doc.text('Краткая смета по блокам', marginX, y); y += 4;
            const summaryBody = [...blockRows];
            if (topItemsSum > 0) summaryBody.push(['', 'Позиции вне блоков', fmtNum(topItemsSum) + ' ₽']);
            doc.autoTable({
                startY: y, head: [['№', 'Блок', 'Сумма']], body: summaryBody, theme: 'grid',
                styles: { font: fontName, fontSize: 9, cellPadding: 2, fillColor: tableFill, textColor: textColor },
                headStyles: { font: fontName, fontStyle: 'bold', fillColor: [240, 240, 240], textColor: 20 },
                columnStyles: { 0: { cellWidth: 12, halign: 'center' }, 1: { cellWidth: 'auto' }, 2: { cellWidth: 40, halign: 'right' } },
                margin: { left: marginX, right: marginX },
                willDrawPage: (data) => paintPageBg(data.pageNumber)
            });
            y = doc.lastAutoTable.finalY + 8;
        }
    }

    if (y > pageH - 45) { addPageWithBg(); y = 20; }
    const totalsX = pageW - marginX - 80;
    doc.setFont(fontName, 'normal'); doc.setFontSize(10); doc.setTextColor(textColor[0], textColor[1], textColor[2]);
    doc.text('Подытог:', totalsX, y);
    doc.text(fmtNum(d.subtotal) + ' ₽', pageW - marginX, y, { align: 'right' }); y += 5;
    if (d.discountAmount > 0) {
        doc.text('Скидка:', totalsX, y);
        doc.text('−' + fmtNum(d.discountAmount) + ' ₽', pageW - marginX, y, { align: 'right' }); y += 5;
    }
    if (d.taxEnabled) { doc.text(`${d.taxName}:`, totalsX, y); doc.text(fmtNum(d.tax) + ' ₽', pageW - marginX, y, { align: 'right' }); y += 6; }
    doc.setFont(fontName, 'bold'); doc.setFontSize(12);
    doc.text('Итого:', totalsX, y); doc.text(fmtNum(d.total) + ' ₽', pageW - marginX, y, { align: 'right' });
    y += 12;
    if (d.payment) { if (y > pageH - 40) { addPageWithBg(); y = 20; } doc.setFont(fontName, 'normal'); doc.setFontSize(10); doc.text('Условия оплаты: ' + d.payment, marginX, y); y += 5; }
    if (d.deadline) { if (y > pageH - 40) { addPageWithBg(); y = 20; } doc.setFont(fontName, 'normal'); doc.setFontSize(10); doc.text('Сроки выполнения: ' + d.deadline, marginX, y); y += 5; }
    const signBlockHeight = 25;
    if (y > pageH - signBlockHeight) { addPageWithBg(); y = 20; }
    const bottomY = pageH - 25;
    let signLine = bottomY;
    doc.setFont(fontName, 'normal'); doc.setFontSize(10);

    if (d.pdfShowDirector !== false) {
        const directorName = userProfile?.director_name?.trim();
        if (directorName) {
            doc.text('Руководитель', marginX, signLine);
            doc.text(directorName, marginX, signLine + 5); signLine += 10;
        }
    }
    if (d.pdfShowPhone !== false) {
        const contactPhone = userProfile?.contact_phone?.trim();
        if (contactPhone) { doc.text(contactPhone, marginX, signLine); signLine += 5; }
    }
    if (d.pdfShowEmail !== false) {
        const contactEmail = userProfile?.contact_email?.trim();
        if (contactEmail) { doc.text(contactEmail, marginX, signLine); signLine += 5; }
    }
    doc.text(d.dateStr, pageW - marginX, bottomY + 10, { align: 'right' });

    return { doc, fileName: `Смета_${d.number}_${d.dateStr.replace(/\./g, '-')}.pdf`, fontUsed: fontName };
}

let previewPdfDoc = null;
let previewScale = 1.0;
let previewPdfDocObj = null;

async function renderPdfPages() {
    const container = document.getElementById('pdfPreviewContainer');
    if (!previewPdfDoc) return;
    container.innerHTML = '';
    const containerWidth = (container.clientWidth > 100 ? container.clientWidth - 20 : window.innerWidth - 40);
    const dpr = window.devicePixelRatio || 1;

    for (let i = 1; i <= previewPdfDoc.numPages; i++) {
        const page = await previewPdfDoc.getPage(i);
        const baseViewport = page.getViewport({ scale: 1 });
        const fitScale = containerWidth / baseViewport.width;
        const finalScale = fitScale * previewScale;
        const viewport = page.getViewport({ scale: finalScale * dpr });

        const canvas = document.createElement('canvas');
        canvas.width = viewport.width;
        canvas.height = viewport.height;
        canvas.style.width = (viewport.width / dpr) + 'px';
        canvas.style.height = 'auto';
        canvas.style.display = 'block';
        canvas.style.margin = '0 auto 10px auto';
        canvas.style.boxShadow = '0 2px 10px rgba(0,0,0,0.4)';
        canvas.style.background = '#fff';
        container.appendChild(canvas);
        await page.render({ canvasContext: canvas.getContext('2d'), viewport }).promise;
    }

    setTimeout(() => { container.scrollTop = 0; }, 50);
}

async function openPreview() {
    if (!requireSubscription('Предпросмотр PDF')) return;
    showToast('Готовим предпросмотр…');
    try {
        if (typeof pdfjsLib === 'undefined') throw new Error('PDF.js не загружен');
        pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';

        const { doc, fileName, fontUsed } = await buildPDFDoc();
        console.log('PDF сгенерирован, шрифт:', fontUsed);
        previewPdfDocObj = doc;
        const arrayBuffer = doc.output('arraybuffer');
        previewPdfDoc = await pdfjsLib.getDocument({ data: arrayBuffer }).promise;
        previewScale = 1.0;

        const container = document.getElementById('pdfPreviewContainer');
        container.innerHTML = '<div class="pdf-loading"><span class="spinner-border spinner-border-sm me-2"></span>Загружаем…</div>';

        const previewModalEl = document.getElementById('previewModal');
        if (!previewModalEl.classList.contains('show')) {
            await new Promise(resolve => {
                const onShown = () => {
                    previewModalEl.removeEventListener('shown.bs.modal', onShown);
                    setTimeout(resolve, 50);
                };
                previewModalEl.addEventListener('shown.bs.modal', onShown);
                showModal(previewModalEl);
            });
        }

        await renderPdfPages();

        document.getElementById('previewDownload').onclick = () => {
            if (window.FlutterPDFBridge) {
                const dataUri = doc.output('datauristring');
                const base64String = dataUri.split(',')[1];
                window.FlutterPDFBridge.postMessage(JSON.stringify({ base64: base64String, filename: fileName }));
            } else {
                const blobUrl = doc.output('bloburl');
                const a = document.createElement('a');
                a.href = blobUrl; a.download = fileName; a.target = '_blank';
                document.body.appendChild(a); a.click(); a.remove();
            }
        };
    } catch (err) {
        console.error(err);
        showToast('Ошибка предпросмотра: ' + err.message);
    }
}

document.getElementById('previewZoomIn').addEventListener('click', async () => { previewScale = Math.min(previewScale + 0.25, 3); await renderPdfPages(); });
document.getElementById('previewZoomOut').addEventListener('click', async () => { previewScale = Math.max(previewScale - 0.25, 0.5); await renderPdfPages(); });
document.getElementById('previewZoomFit').addEventListener('click', async () => { previewScale = 1.0; await renderPdfPages(); });

async function downloadPDF() {
    if (!requireSubscription('Экспорт PDF')) return;
    showToast('Готовим PDF…');
    try {
        const { doc, fileName, fontUsed } = await buildPDFDoc();
        console.log('PDF сгенерирован, шрифт:', fontUsed);
        if (window.FlutterPDFBridge) {
            const dataUri = doc.output('datauristring');
            const base64String = dataUri.split(',')[1];
            window.FlutterPDFBridge.postMessage(JSON.stringify({ base64: base64String, filename: fileName }));
        } else {
            const blobUrl = doc.output('bloburl');
            const w = window.open(blobUrl, '_blank');
            if (!w) {
                const a = document.createElement('a');
                a.href = blobUrl; a.download = fileName; a.target = '_blank';
                document.body.appendChild(a); a.click(); a.remove();
            }
        }
        showToast('PDF готов');
    } catch (err) { console.error(err); showToast('Ошибка: ' + err.message); }
}

async function exportToExcel() {
    if (!requireSubscription('Экспорт в Excel')) return;
    if (typeof XLSX === 'undefined') { showToast('Модуль Excel не загружен'); return; }
    try {
        const d = collectEstimateData();
        const rows = [];
        rows.push(['Смета', `${d.title} №${d.number}`, '', `от ${d.dateStr}`]);
        if (d.client) {
            const c = d.client;
            const fio = c.fullName || [c.lastName, c.firstName, c.middleName].filter(Boolean).join(' ');
            if (fio) rows.push(['Клиент', fio]);
            if (c.orgName) rows.push(['Организация', c.orgName]);
        }
        rows.push([]);
        rows.push(['№', 'Наименование', 'Описание', 'Артикул', 'Ед.', 'Кол-во', 'Цена', 'Сумма', 'Себестоимость']);

        let blockNum = 0, topNum = 0;
        d.structure.forEach(node => {
            if (node.type === 'item') {
                topNum++;
                const it = node.data;
                rows.push([String(topNum), it.name, it.desc || '', it.sku || '', it.unit, it.qty, it.price, it.qty * it.price, it.cost || 0]);
            } else {
                blockNum++;
                rows.push([String(blockNum), 'БЛОК: ' + node.name, '', '', '', '', '', node.items.reduce((a, x) => a + x.qty * x.price, 0), '']);
                node.items.forEach((it, idx) => {
                    rows.push([`${blockNum}.${idx + 1}`, it.name, it.desc || '', it.sku || '', it.unit, it.qty, it.price, it.qty * it.price, it.cost || 0]);
                });
            }
        });

        rows.push([]);
        rows.push(['', '', '', '', '', '', 'Подытог', d.subtotal]);
        if (d.discountAmount > 0) rows.push(['', '', '', '', '', '', 'Скидка', -d.discountAmount]);
        if (d.taxEnabled) rows.push(['', '', '', '', '', '', d.taxName, d.tax]);
        rows.push(['', '', '', '', '', '', 'Итого', d.total]);

        const ws = XLSX.utils.aoa_to_sheet(rows);
        ws['!cols'] = [{ wch: 8 }, { wch: 40 }, { wch: 25 }, { wch: 12 }, { wch: 8 }, { wch: 10 }, { wch: 12 }, { wch: 14 }, { wch: 14 }];
        const wb = XLSX.utils.book_new();
        XLSX.utils.book_append_sheet(wb, ws, 'Смета');
        const fileName = `Смета_${d.number}_${d.dateStr.replace(/\./g, '-')}.xlsx`;

        if (window.FlutterPDFBridge) {
            const wbout = XLSX.write(wb, { bookType: 'xlsx', type: 'base64' });
            window.FlutterPDFBridge.postMessage(JSON.stringify({ base64: wbout, filename: fileName, type: 'xlsx' }));
        } else {
            XLSX.writeFile(wb, fileName);
        }
        showToast('Excel готов');
    } catch (err) { console.error(err); showToast('Ошибка Excel: ' + err.message); }
}

document.getElementById('btnPreview').addEventListener('click', openPreview);
document.getElementById('btnExportPdf').addEventListener('click', async () => { const btn = document.getElementById('btnExportPdf'); btn.disabled = true; try { await downloadPDF(); } finally { btn.disabled = false; } });
document.getElementById('btnExportExcel').addEventListener('click', async () => { const btn = document.getElementById('btnExportExcel'); btn.disabled = true; try { await exportToExcel(); } finally { btn.disabled = false; } });
document.getElementById('btnExportPdfMobile').addEventListener('click', async () => { const btn = document.getElementById('btnExportPdfMobile'); btn.disabled = true; try { await downloadPDF(); } finally { btn.disabled = false; } });
document.getElementById('btnExportExcelMobile').addEventListener('click', async () => { const btn = document.getElementById('btnExportExcelMobile'); btn.disabled = true; try { await exportToExcel(); } finally { btn.disabled = false; } });

const authModalEl = document.getElementById('authModal');
let authMode = 'login';

function showAuthError(msg) { const el = document.getElementById('authError'); el.textContent = msg; el.classList.remove('d-none'); }
function clearAuthMessages() { document.getElementById('authError').classList.add('d-none'); document.getElementById('authInfo').classList.add('d-none'); }

function translateAuthError(msg) {
    const m = (msg || '').toLowerCase();
    if (m.includes('invalid login') || m.includes('invalid_credentials')) return 'Неверный e-mail или пароль';
    if (m.includes('email not confirmed')) return 'Подтвердите e-mail (проверьте почту)';
    if (m.includes('user not found')) return 'Пользователь с таким e-mail не найден';
    if (m.includes('timeout') || m.includes('failed to fetch') || m.includes('network') || m.includes('load failed')) return 'Нет соединения с сервером. Проверьте интернет.';
    return msg;
}

function setAuthMode(mode) {
    authMode = mode;
    const isLogin = mode === 'login';
    document.getElementById('authTitle').textContent = isLogin ? 'Вход' : 'Регистрация';
    document.getElementById('authSubmit').textContent = isLogin ? 'Войти' : 'Зарегистрироваться';
    document.getElementById('authSwitchMode').textContent = isLogin ? 'Регистрация' : 'У меня уже есть аккаунт';
    clearAuthMessages();
}

document.getElementById('authSwitchMode').addEventListener('click', () => { setAuthMode(authMode === 'login' ? 'signup' : 'login'); });

document.getElementById('authForgot').addEventListener('click', async () => {
    const email = document.getElementById('authEmail').value.trim();
    if (!email) { showAuthError('Введите e-mail'); return; }
    const { error } = await sb.auth.resetPasswordForEmail(email, { redirectTo: window.location.origin + window.location.pathname });
    if (error) { showAuthError(error.message); return; }
    const info = document.getElementById('authInfo');
    info.textContent = 'Письмо для сброса пароля отправлено на ' + email;
    info.classList.remove('d-none');
});

async function loginWithRetry(email, password) {
    const maxAttempts = 3;
    const timeoutPerAttempt = 25000;
    for (let attempt = 1; attempt <= maxAttempts; attempt++) {
        try {
            const result = await Promise.race([
                sb.auth.signInWithPassword({ email, password }),
                new Promise((_, reject) => setTimeout(() => reject(new Error('TIMEOUT')), timeoutPerAttempt))
            ]);
            if (result.error) throw result.error;
            return result;
        } catch (e) {
            const msg = (e.message || '').toLowerCase();
            const isRetryable = msg.includes('timeout') || msg.includes('failed to fetch') || msg.includes('network') || msg.includes('load failed');
            if (!isRetryable) throw e;
            if (attempt < maxAttempts) {
                showAuthError(`Сеть недоступна. Попытка ${attempt} из ${maxAttempts}. Повторяем...`);
                await new Promise(r => setTimeout(r, 2000 * attempt));
                clearAuthMessages();
            }
        }
    }
    throw new Error('Не удалось подключиться к серверу. Проверьте интернет.');
}

document.getElementById('authSubmit').addEventListener('click', async () => {
    clearAuthMessages();
    const email = document.getElementById('authEmail').value.trim();
    const password = document.getElementById('authPassword').value;
    if (!email || !password) { showAuthError('Заполните e-mail и пароль'); return; }
    if (password.length < 8) { showAuthError('Пароль минимум 8 символов'); return; }
    const btn = document.getElementById('authSubmit');
    btn.disabled = true;
    btn.innerHTML = '<span class="spinner-border spinner-border-sm me-2"></span>Подключение...';
    try {
        if (authMode === 'login') {
            await loginWithRetry(email, password);
        } else {
            const { data, error } = await Promise.race([
                sb.auth.signUp({ email, password }),
                new Promise((_, reject) => setTimeout(() => reject(new Error('TIMEOUT')), 25000))
            ]);
            if (error) throw error;

            if (data.session) {
                const info = document.getElementById('authInfo');
                info.textContent = 'Аккаунт создан. Выполняется вход…';
                info.classList.remove('d-none');
            } else if (data.user) {
                const identities = data.user.identities || [];
                setAuthMode('login');
                const info = document.getElementById('authInfo');
                if (identities.length === 0) {
                    info.innerHTML = 'Аккаунт с e-mail <strong>' + escapeHtml(email) + '</strong> уже существует. Войдите или восстановите пароль.';
                } else {
                    info.innerHTML = 'Аккаунт создан. Проверьте почту <strong>' + escapeHtml(email) + '</strong> и подтвердите e-mail, затем войдите.';
                }
                info.classList.remove('d-none');
            } else {
                showAuthError('Не удалось создать аккаунт. Попробуйте ещё раз.');
            }
        }
    } catch (e) {
        const msg = (e.message || '').toLowerCase();
        if (msg.includes('already registered') || msg.includes('user already') || msg.includes('user_already_exists') || msg.includes('email_exists')) {
            showAuthError('Такой e-mail уже зарегистрирован. Войдите или восстановите пароль.');
            setAuthMode('login');
        } else {
            showAuthError(translateAuthError(e.message || 'Ошибка авторизации'));
        }
    } finally {
        btn.disabled = false;
        btn.textContent = authMode === 'login' ? 'Войти' : 'Зарегистрироваться';
    }
});

document.getElementById('authPassword').addEventListener('keydown', e => { if (e.key === 'Enter') { e.preventDefault(); document.getElementById('authSubmit').click(); } });

async function loadSubscription() {
    if (!currentUser) { currentSubscription = null; renderSubBanner(); return; }
    try {
        const { data, error } = await sb.from('subscriptions').select('*').eq('user_id', currentUser.id).limit(1);
        if (error) { currentSubscription = loadCachedSubscription(); }
        else if (data && data.length > 0) { currentSubscription = data[0]; cacheSubscription(data[0]); }
        else { currentSubscription = null; }
    } catch (e) { currentSubscription = loadCachedSubscription(); }
    renderSubBanner();
}

function renderSubBanner() {
    const badgeDesktop = document.getElementById('subBadge');
    const badgeMobile = document.getElementById('subBadgeMobile');
    if (!currentUser) {
        if (badgeDesktop) badgeDesktop.classList.add('d-none');
        if (badgeMobile) badgeMobile.classList.add('d-none');
        return;
    }

    let className = 'sub-badge expired';
    let text = 'Оформить подписку';

    if (currentSubscription) {
        const s = currentSubscription;
        const now = new Date();
        const expires = s.expires_at ? new Date(s.expires_at) : null;
        const activeStatus = s.status === 'active' || s.status === 'trial';
        const active = activeStatus && (!expires || expires > now);
        if (!active) { className = 'sub-badge expired'; text = 'Оформить подписку'; }
        else if (s.plan === 'trial' && expires) {
            const daysLeft = Math.max(0, Math.ceil((expires - now) / (1000 * 60 * 60 * 24)));
            className = 'sub-badge trial'; text = `Триал: ${daysLeft} дн.`;
        } else { className = 'sub-badge active'; text = 'Подписка активна'; }
    } else {
        const created = currentUser.created_at ? new Date(currentUser.created_at) : null;
        if (created) {
            const trialEnd = new Date(created.getTime() + 7 * 24 * 60 * 60 * 1000);
            const now = new Date();
            if (now < trialEnd) {
                const daysLeft = Math.ceil((trialEnd - now) / (24 * 60 * 60 * 1000));
                className = 'sub-badge trial'; text = `Триал: ${daysLeft} дн.`;
            } else {
                className = 'sub-badge expired'; text = 'Оформить подписку';
            }
        }
    }

    [badgeDesktop, badgeMobile].forEach(badge => {
        if (badge) { badge.className = className; badge.textContent = text; badge.classList.remove('d-none'); }
    });
}

document.getElementById('subBadge').addEventListener('click', openPricingModal);
document.getElementById('subBadgeMobile').addEventListener('click', () => {
    const oc = bootstrap.Offcanvas.getInstance(document.getElementById('mobileSidebar'));
    if (oc) oc.hide();
    setTimeout(openPricingModal, 250);
});

async function loadProfile() {
    if (!currentUser) { userProfile = null; return; }
    try {
        const { data, error } = await sb.from('profiles').select('*').eq('id', currentUser.id).single();
        if (error && error.code !== 'PGRST116') { userProfile = null; }
        else { userProfile = data || null; }
    } catch (e) { userProfile = null; }
}

function formatPhone(value) {
    let digits = value.replace(/\D/g, '');
    if (digits.startsWith('8')) digits = '7' + digits.slice(1);
    if (!digits.startsWith('7')) digits = '7' + digits;
    digits = digits.slice(0, 11);
    const p1 = digits.slice(1, 4); const p2 = digits.slice(4, 7);
    const p3 = digits.slice(7, 9); const p4 = digits.slice(9, 11);
    let out = '+7';
    if (p1) out += ' (' + p1;
    if (p1.length === 3) out += ')';
    if (p2) out += ' ' + p2;
    if (p3) out += '-' + p3;
    if (p4) out += '-' + p4;
    return out;
}

function isValidEmail(email) { return /^[^\s@]+@[^\s@]+\.[^\s@]{2,}$/.test(email); }
function checkFileSize(file, maxMb = 2) {
    if (!file) return { ok: true };
    if (file.size > maxMb * 1024 * 1024) return { ok: false, message: `Файл «${file.name}» весит ${(file.size / (1024 * 1024)).toFixed(2)} МБ — максимум ${maxMb} МБ.` };
    return { ok: true };
}

function openProfileModal() {
    document.getElementById('profileError').classList.add('d-none');
    document.getElementById('profileSuccess').classList.add('d-none');
    const p = userProfile || {};
    document.getElementById('profDirector').value = p.director_name || '';
    document.getElementById('profPhone').value = p.contact_phone || '';
    document.getElementById('profEmail').value = p.contact_email || '';
    const previewWrap = document.getElementById('profLogoPreviewWrap');
    const previewImg = document.getElementById('profLogoPreview');
    if (p.logo_url) { previewImg.src = p.logo_url; previewWrap.classList.remove('d-none'); }
    else previewWrap.classList.add('d-none');
    document.getElementById('profLogoFile').value = '';
    showModal(document.getElementById('profileModal'));
}

async function uploadLogoFile(file) {
    if (!currentUser) throw new Error('Нет пользователя');
    const sizeCheck = checkFileSize(file, 2);
    if (!sizeCheck.ok) throw new Error(sizeCheck.message);
    const ext = file.name.split('.').pop().toLowerCase();
    const path = `${currentUser.id}/logo_${Date.now()}.${ext}`;
    const { error: upErr } = await sb.storage.from('logos').upload(path, file, { upsert: true, contentType: file.type });
    if (upErr) throw upErr;
    const { data: urlData } = sb.storage.from('logos').getPublicUrl(path);
    return urlData.publicUrl;
}

document.getElementById('profPhone').addEventListener('input', (e) => {
    const pos = e.target.selectionStart;
    const before = e.target.value;
    e.target.value = formatPhone(e.target.value);
    if (before.length === pos) e.target.setSelectionRange(e.target.value.length, e.target.value.length);
});

document.getElementById('profLogoFile').addEventListener('change', (e) => {
    const file = e.target.files[0];
    const errEl = document.getElementById('profileError');
    if (!file) return;
    const check = checkFileSize(file, 2);
    if (!check.ok) { errEl.textContent = check.message; errEl.classList.remove('d-none'); e.target.value = ''; showToast('Файл слишком большой (макс. 2 МБ)'); }
    else errEl.classList.add('d-none');
});

document.addEventListener('click', async (e) => {
    const btn = e.target.closest('#btnRemoveLogo');
    if (!btn) return;
    e.preventDefault();
    e.stopPropagation();
    if (!currentUser) return;

    await closeModalAndWait('profileModal');
    forceCloseAllModals();

    const ok = await askConfirm('Удалить логотип из профиля?', 'Удаление логотипа', 'Да, удалить');

    if (!ok) {
        openProfileModal();
        return;
    }

    try {
        const { error } = await sb.from('profiles').update({ logo_url: null }).eq('id', currentUser.id);
        if (error) throw error;
        userProfile = { ...(userProfile || {}), logo_url: null };
        openProfileModal();
        showToast('Логотип удалён');
    } catch (err) {
        showToast('Ошибка: ' + err.message);
        openProfileModal();
    }
});

document.getElementById('profSaveBtn').addEventListener('click', async () => {
    if (!currentUser) { showToast('Войдите в аккаунт'); return; }
    const btn = document.getElementById('profSaveBtn');
    const errEl = document.getElementById('profileError');
    const succEl = document.getElementById('profileSuccess');
    errEl.classList.add('d-none'); succEl.classList.add('d-none');
    btn.disabled = true; btn.textContent = 'Сохраняем...';
    try {
        const director = document.getElementById('profDirector').value.trim();
        const phone = document.getElementById('profPhone').value.trim();
        const email = document.getElementById('profEmail').value.trim();
        const fileInput = document.getElementById('profLogoFile');
        if (email && !isValidEmail(email)) throw new Error('Введите корректный e-mail');
        let logoUrl = userProfile?.logo_url || null;
        if (fileInput.files && fileInput.files[0]) logoUrl = await uploadLogoFile(fileInput.files[0]);
        const update = { director_name: director, contact_phone: phone, contact_email: email, logo_url: logoUrl };
        if (userProfile) {
            const { error } = await sb.from('profiles').update(update).eq('id', currentUser.id);
            if (error) throw error;
        } else {
            const { error } = await sb.from('profiles').insert({ id: currentUser.id, ...update });
            if (error) throw error;
        }
        userProfile = { ...(userProfile || {}), ...update };
        succEl.textContent = 'Профиль сохранён!'; succEl.classList.remove('d-none');
        showToast('Профиль сохранён');
        await loadProfile();
        setTimeout(() => hideModal(document.getElementById('profileModal')), 800);
    } catch (e) {
        const msg = e.message || 'Ошибка сохранения профиля';
        errEl.textContent = msg; errEl.classList.remove('d-none'); showToast(msg);
    } finally { btn.disabled = false; btn.textContent = 'Сохранить'; }
});

document.getElementById('btnProfile').addEventListener('click', (e) => { e.preventDefault(); openProfileModal(); });
document.getElementById('btnProfileMobile').addEventListener('click', (e) => {
    e.preventDefault();
    const offcanvasEl = document.getElementById('mobileSidebar');
    const offcanvas = bootstrap.Offcanvas.getInstance(offcanvasEl);
    if (offcanvas) offcanvas.hide();
    openProfileModal();
});

document.getElementById('btnLogoutProfile').addEventListener('click', async () => {
    try {
        hideModal(document.getElementById('profileModal'));
        await new Promise(r => setTimeout(r, 400));
        await sb.auth.signOut({ scope: 'local' });
        showToast('Вы вышли из аккаунта');
    } catch (e) {
        sb.auth.signOut({ scope: 'local' }).catch(console.warn);
        showToast('Вы вышли из аккаунта');
    }
});

function updateAuthUI() {
    const loggedIn = !!currentUser;
    const btnProfile = document.getElementById('btnProfile');
    if (btnProfile) btnProfile.classList.toggle('d-none', !loggedIn);
    const btnProfileMobile = document.getElementById('btnProfileMobile');
    if (btnProfileMobile) btnProfileMobile.classList.toggle('d-none', !loggedIn);
    if (loggedIn) {
        const profileEmailDisplay = document.getElementById('profileEmailDisplay');
        if (profileEmailDisplay) profileEmailDisplay.textContent = currentUser.email || '—';
    }
    if (!loggedIn) {
        const profileModal = document.getElementById('profileModal');
        if (profileModal) hideModal(profileModal);
        setTimeout(() => {
            if (!currentUser && authModalEl) showModal(authModalEl);
        }, 500);
    } else {
        if (authModalEl) hideModal(authModalEl);
    }
}

sb.auth.onAuthStateChange(async (event, session) => {
    const prevUserId = currentUser?.id || null;
    const newUser = session?.user || null;
    const newUserId = newUser?.id || null;

    if (prevUserId !== newUserId) {
        clearUserCachesOnSwitch();
        currentSubscription = null;
    }

    currentUser = newUser;
    updateAuthUI();

    if (currentUser) {
        loadSubscription().catch(console.warn);
        loadProfile().catch(console.warn);

        const draft = loadDraft();
        if (draft) {
            applyStateFromStorage(draft);
        } else {
            clearFormForUser();
        }
    } else {
        currentSubscription = null;
        userProfile = null;
        renderSubBanner();
        clearFormForUser();
    }
});

window.addEventListener('focus', () => { if (currentUser) loadSubscription().catch(console.warn); });

(async function init() {
    try { localStorage.removeItem('estimates_draft_v1'); } catch (e) {}

    setTimeout(() => {
        const splash = document.getElementById('splashScreen');
        if (splash) { splash.classList.add('fade-out'); setTimeout(() => splash.style.display = 'none', 300); }
    }, 500);

    const saved = loadGlobalSettings();
    if (saved) {
        if (saved.pdfShowLogo !== undefined) state.pdfShowLogo = saved.pdfShowLogo;
        if (saved.pdfShowDirector !== undefined) state.pdfShowDirector = saved.pdfShowDirector;
        if (saved.pdfShowEmail !== undefined) state.pdfShowEmail = saved.pdfShowEmail;
        if (saved.pdfShowPhone !== undefined) state.pdfShowPhone = saved.pdfShowPhone;
        if (saved.pdfShowBlocks !== undefined) state.pdfShowBlocks = saved.pdfShowBlocks;
        if (saved.pdfShowItemPrice !== undefined) state.pdfShowItemPrice = saved.pdfShowItemPrice;
        if (saved.pdfShowItemSum !== undefined) state.pdfShowItemSum = saved.pdfShowItemSum;
        if (saved.pdfBgColor) state.pdfBgColor = saved.pdfBgColor;
        if (saved.pdfLogoSize) state.pdfLogoSize = saved.pdfLogoSize;
        if (saved.pdfFont) state.pdfFont = saved.pdfFont;
        if (saved.taxEnabled !== undefined) state.taxEnabled = saved.taxEnabled;
        if (saved.taxRate !== undefined) state.taxRate = saved.taxRate;
        if (saved.taxName) state.taxName = saved.taxName;
    }

    if (!['montserrat','helvetica','times'].includes(state.pdfFont)) state.pdfFont = 'montserrat';

    try {
        const result = await Promise.race([
            sb.auth.getSession(),
            new Promise((_, reject) => setTimeout(() => reject(new Error('session-timeout')), 8000))
        ]);
        currentUser = result.data?.session?.user || null;
    } catch (e) { currentUser = null; }

    if (currentUser) {
        const draft = loadDraft();
        if (draft) {
            applyStateFromStorage(draft);
        } else {
            document.getElementById('estimateDate').value = new Date().toISOString().slice(0, 10);
            renderItems();
            renderClientCard();
        }
    } else {
        document.getElementById('estimateDate').value = new Date().toISOString().slice(0, 10);
        renderItems();
        renderClientCard();
    }
    syncDiscountUI();

    updateAuthUI();
    if (currentUser) {
        loadSubscription().catch(console.warn);
        loadProfile().catch(console.warn);
    }
})();
</script>
</body>
</html>
