
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0, viewport-fit=cover">
    <meta name="theme-color" content="#1e40af">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="buildMONEY4ABEL">
    <title>buildMONEY4ABEL - Hệ Thống Tính Lương & Phụ Cấp</title>
    <link rel="manifest" id="pwaManifest">
    <style>
        :root {
            --primary: #1d4ed8;
            --primary-dark: #1e3a8a;
            --primary-light: #eff6ff;
            --emerald: #059669;
            --emerald-light: #ecfdf5;
            --amber: #d97706;
            --amber-light: #fffbeb;
            --rose: #e11d48;
            --rose-light: #fff1f2;
            --indigo: #4338ca;
            --indigo-light: #eef2ff;
            --bg: #f1f5f9;
            --surface: #ffffff;
            --border: #e2e8f0;
            --text: #0f172a;
            --text-muted: #64748b;
            --radius: 16px;
            --radius-sm: 12px;
            --shadow: 0 1px 3px rgba(15, 23, 42, 0.08), 0 1px 2px rgba(15, 23, 42, 0.04);
            --shadow-lg: 0 10px 25px -5px rgba(15, 23, 42, 0.15);
        }

        * {
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            margin: 0;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            background: var(--bg);
            color: var(--text);
            line-height: 1.45;
            padding-bottom: calc(82px + env(safe-area-inset-bottom));
        }

        @media (min-width: 900px) {
            body {
                padding-bottom: 32px;
            }
        }

        /* Scrollbar */
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: #f1f5f9; }
        ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 3px; }

        /* Header */
        .app-header {
            background: linear-gradient(135deg, #1e3a8a 0%, #1d4ed8 55%, #3730a3 100%);
            color: #fff;
            position: sticky;
            top: 0;
            z-index: 40;
            box-shadow: 0 4px 12px rgba(30, 58, 138, 0.2);
            padding-top: env(safe-area-inset-top);
        }

        .container {
            max-width: 1280px;
            margin: 0 auto;
            padding: 0 14px;
        }

        .header-inner {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
            padding: 12px 0;
        }

        .brand-box {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .brand-logo {
            width: 42px;
            height: 42px;
            border-radius: 12px;
            background: rgba(255, 255, 255, 0.16);
            border: 1px solid rgba(255, 255, 255, 0.25);
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }

        .brand-title {
            margin: 0;
            font-size: 1.18rem;
            font-weight: 800;
            letter-spacing: -0.02em;
            display: flex;
            align-items: center;
            gap: 8px;
            flex-wrap: wrap;
        }

        .brand-badge {
            background: #fbbf24;
            color: #1e3a8a;
            font-size: 0.65rem;
            font-weight: 800;
            padding: 2px 8px;
            border-radius: 999px;
            text-transform: uppercase;
        }

        .brand-sub {
            margin: 2px 0 0;
            font-size: 0.75rem;
            color: #dbeafe;
        }

        .header-controls {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 8px;
            width: 100%;
        }

        @media (min-width: 900px) {
            .header-controls {
                width: auto;
                justify-content: flex-end;
            }
        }

        .month-picker-wrap {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            background: rgba(15, 23, 42, 0.35);
            border: 1px solid rgba(255, 255, 255, 0.25);
            padding: 6px 10px;
            border-radius: 12px;
            min-height: 40px;
        }

        .month-picker-wrap label {
            font-size: 0.75rem;
            color: #bfdbfe;
            font-weight: 600;
        }

        .month-picker-wrap input[type="month"] {
            background: transparent;
            border: none;
            color: #fff;
            font-weight: 700;
            font-size: 0.85rem;
            font-family: inherit;
            outline: none;
            cursor: pointer;
        }

        .month-picker-wrap input[type="month"]::-webkit-calendar-picker-indicator {
            filter: invert(1);
            cursor: pointer;
        }

        /* Auto-save indicator */
        .autosave-badge {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            background: rgba(16, 185, 129, 0.2);
            border: 1px solid rgba(110, 231, 183, 0.45);
            color: #ecfdf5;
            font-size: 0.72rem;
            font-weight: 600;
            padding: 6px 10px;
            border-radius: 999px;
            min-height: 36px;
            transition: all 0.25s ease;
        }

        .autosave-badge.saving {
            background: rgba(251, 191, 36, 0.35);
            border-color: #fde68a;
            transform: scale(1.03);
        }

        .autosave-dot {
            width: 8px;
            height: 8px;
            border-radius: 50%;
            background: #34d399;
            box-shadow: 0 0 0 3px rgba(52, 211, 153, 0.25);
        }

        /* Buttons */
        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 6px;
            min-height: 44px;
            padding: 8px 14px;
            border-radius: 12px;
            font-size: 0.82rem;
            font-weight: 700;
            border: 1px solid transparent;
            cursor: pointer;
            transition: transform 0.1s ease, background-color 0.15s ease, box-shadow 0.15s ease;
            text-decoration: none;
            font-family: inherit;
            white-space: nowrap;
        }

        .btn:active {
            transform: scale(0.98);
        }

        .btn-sm {
            min-height: 38px;
            padding: 6px 11px;
            font-size: 0.78rem;
            border-radius: 10px;
        }

        .btn-primary { background: var(--primary); color: #fff; box-shadow: 0 2px 6px rgba(29, 78, 216, 0.25); }
        .btn-primary:hover { background: #1e40af; }

        .btn-emerald { background: var(--emerald); color: #fff; box-shadow: 0 2px 6px rgba(5, 150, 105, 0.25); }
        .btn-emerald:hover { background: #047857; }

        .btn-amber { background: #fef3c7; color: #92400e; border-color: #fcd34d; }
        .btn-amber:hover { background: #fde68a; }

        .btn-rose { background: var(--rose-light); color: var(--rose); border-color: #fecdd3; }
        .btn-rose:hover { background: #ffe4e6; }

        .btn-rose-solid { background: var(--rose); color: #fff; }
        .btn-rose-solid:hover { background: #be123c; }

        .btn-ghost-light {
            background: rgba(255, 255, 255, 0.14);
            color: #fff;
            border-color: rgba(255, 255, 255, 0.25);
        }
        .btn-ghost-light:hover { background: rgba(255, 255, 255, 0.24); }

        .btn-outline {
            background: #fff;
            color: var(--text);
            border-color: #cbd5e1;
        }
        .btn-outline:hover { background: #f8fafc; }

        /* Main & KPIs */
        .main-content {
            padding-top: 16px;
        }

        .kpi-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 16px;
        }

        @media (min-width: 900px) {
            .kpi-grid {
                grid-template-columns: repeat(4, 1fr);
                gap: 14px;
            }
        }

        .kpi-card {
            background: var(--surface);
            border: 1px solid var(--border);
            border-radius: var(--radius);
            padding: 14px;
            box-shadow: var(--shadow);
            display: flex;
            align-items: flex-start;
            justify-content: space-between;
            gap: 8px;
        }

        .kpi-label {
            font-size: 0.68rem;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 0.03em;
            color: var(--text-muted);
            margin: 0;
        }

        .kpi-val {
            font-size: 1.15rem;
            font-weight: 800;
            margin: 5px 0 3px;
            letter-spacing: -0.02em;
        }

        @media (min-width: 640px) {
            .kpi-val { font-size: 1.4rem; }
        }

        .kpi-sub {
            font-size: 0.7rem;
            color: #94a3b8;
            margin: 0;
        }

        .kpi-icon {
            width: 38px;
            height: 38px;
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }

        /* Desktop Tabs */
        .desktop-tabs {
            display: none;
            background: var(--surface);
            border: 1px solid var(--border);
            border-radius: var(--radius);
            padding: 6px;
            gap: 6px;
            margin-bottom: 16px;
            box-shadow: var(--shadow);
        }

        @media (min-width: 900px) {
            .desktop-tabs {
                display: flex;
            }
        }

        .d-tab-btn {
            flex: 1;
            min-height: 44px;
            border: none;
            background: transparent;
            color: #475569;
            font-weight: 700;
            font-size: 0.85rem;
            border-radius: 12px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            transition: all 0.15s ease;
            font-family: inherit;
        }

        .d-tab-btn:hover { background: #f1f5f9; }
        .d-tab-btn.active {
            background: var(--primary);
            color: #fff;
            box-shadow: 0 2px 8px rgba(29, 78, 216, 0.25);
        }

        /* Mobile Bottom Navigation */
        .mobile-bottom-nav {
            position: fixed;
            bottom: 0;
            left: 0;
            right: 0;
            z-index: 45;
            background: rgba(255, 255, 255, 0.96);
            backdrop-filter: blur(10px);
            border-top: 1px solid var(--border);
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            padding: 6px 4px calc(6px + env(safe-area-inset-bottom));
            box-shadow: 0 -4px 16px rgba(15, 23, 42, 0.06);
        }

        @media (min-width: 900px) {
            .mobile-bottom-nav {
                display: none;
            }
        }

        .m-nav-btn {
            border: none;
            background: transparent;
            color: var(--text-muted);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            gap: 3px;
            min-height: 52px;
            border-radius: 12px;
            font-size: 0.68rem;
            font-weight: 700;
            cursor: pointer;
            position: relative;
            font-family: inherit;
            padding: 4px 2px;
        }

        .m-nav-btn.active {
            color: var(--primary);
            background: var(--primary-light);
        }

        .nav-pill {
            font-size: 0.65rem;
            font-weight: 800;
            padding: 1px 6px;
            border-radius: 999px;
            background: #e2e8f0;
            color: #334155;
        }

        .active .nav-pill {
            background: rgba(255, 255, 255, 0.25);
            color: #fff;
        }

        .m-nav-btn.active .nav-pill {
            background: var(--primary);
            color: #fff;
        }

        /* Panels & Cards */
        .panel {
            background: var(--surface);
            border: 1px solid var(--border);
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            overflow: hidden;
        }

        .panel-header {
            padding: 14px 16px;
            border-bottom: 1px solid var(--border);
            background: #f8fafc;
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
        }

        .panel-title {
            margin: 0;
            font-size: 1rem;
            font-weight: 800;
            color: var(--text);
        }

        .panel-sub {
            margin: 3px 0 0;
            font-size: 0.75rem;
            color: var(--text-muted);
        }

        /* Form Elements */
        .form-group {
            margin-bottom: 12px;
        }

        .form-label {
            display: block;
            font-size: 0.76rem;
            font-weight: 700;
            color: #334155;
            margin-bottom: 5px;
        }

        .input, .select, .textarea {
            width: 100%;
            min-height: 44px;
            padding: 9px 12px;
            border: 1px solid #cbd5e1;
            border-radius: 12px;
            font-size: 0.9rem;
            font-family: inherit;
            color: var(--text);
            background: #fff;
            outline: none;
            transition: border-color 0.15s ease, box-shadow 0.15s ease;
        }

        .input:focus, .select:focus, .textarea:focus {
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(29, 78, 216, 0.14);
        }

        .input-inline {
            min-height: 38px;
            padding: 5px 8px;
            border: 1px solid #cbd5e1;
            border-radius: 10px;
            font-size: 0.85rem;
            font-weight: 700;
            font-family: inherit;
            background: #fff;
            outline: none;
        }

        .input-inline:focus {
            border-color: var(--primary);
            box-shadow: 0 0 0 2px rgba(29, 78, 216, 0.15);
        }

        .grid-2 {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
        }

        .grid-3 {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 8px;
        }

        /* Desktop Table vs Mobile Card View */
        .desktop-table-wrap {
            display: none;
            overflow-x: auto;
        }

        .mobile-cards-wrap {
            display: flex;
            flex-direction: column;
            gap: 12px;
            padding: 12px;
        }

        @media (min-width: 900px) {
            .desktop-table-wrap { display: block; }
            .mobile-cards-wrap { display: none; }
        }

        table.data-table {
            width: 100%;
            border-collapse: collapse;
            text-align: left;
            font-size: 0.84rem;
        }

        table.data-table th {
            background: #f1f5f9;
            color: #475569;
            font-size: 0.72rem;
            font-weight: 800;
            text-transform: uppercase;
            letter-spacing: 0.03em;
            padding: 11px 10px;
            border-bottom: 1px solid var(--border);
            white-space: nowrap;
        }

        table.data-table td {
            padding: 10px;
            border-bottom: 1px solid var(--border);
            vertical-align: middle;
        }

        table.data-table tbody tr:hover {
            background: #f8fafc;
        }

        table.data-table tfoot td {
            background: #f1f5f9;
            font-weight: 800;
            padding: 12px 10px;
            border-top: 2px solid #cbd5e1;
        }

        /* Mobile Salary Card */
        .m-card {
            background: #fff;
            border: 1px solid var(--border);
            border-radius: 16px;
            padding: 14px;
            box-shadow: var(--shadow);
        }

        .m-card-head {
            display: flex;
            align-items: flex-start;
            justify-content: space-between;
            gap: 8px;
            padding-bottom: 10px;
            border-bottom: 1px dashed var(--border);
            margin-bottom: 10px;
        }

        .m-net-box {
            background: var(--primary-light);
            border: 1px solid #bfdbfe;
            border-radius: 12px;
            padding: 10px 12px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            margin-top: 10px;
        }

        /* Layout Two Columns for Delivery & Employees */
        .split-layout {
            display: grid;
            grid-template-columns: 1fr;
            gap: 16px;
        }

        @media (min-width: 960px) {
            .split-layout-delivery {
                grid-template-columns: 5fr 7fr;
                align-items: start;
            }
            .split-layout-emp {
                grid-template-columns: 4fr 8fr;
                align-items: start;
            }
            .sticky-box {
                position: sticky;
                top: 84px;
            }
        }

        /* Multi-employee picker pills */
        .emp-checklist {
            display: flex;
            flex-wrap: wrap;
            gap: 6px;
            max-height: 140px;
            overflow-y: auto;
            padding: 8px;
            border: 1px solid #cbd5e1;
            border-radius: 12px;
            background: #f8fafc;
        }

        .emp-check-pill {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            padding: 6px 10px;
            min-height: 36px;
            border-radius: 10px;
            background: #fff;
            border: 1px solid #cbd5e1;
            font-size: 0.78rem;
            font-weight: 700;
            cursor: pointer;
            user-select: none;
            transition: all 0.12s ease;
        }

        .emp-check-pill input {
            accent-color: var(--primary);
            width: 16px;
            height: 16px;
            margin: 0;
        }

        .emp-check-pill.checked {
            background: var(--primary-light);
            border-color: var(--primary);
            color: var(--primary-dark);
        }

        /* Route & Hard road cards */
        .route-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 8px;
        }

        .choice-card {
            display: flex;
            align-items: center;
            gap: 8px;
            padding: 10px;
            min-height: 48px;
            border: 1.5px solid #cbd5e1;
            border-radius: 12px;
            background: #f8fafc;
            cursor: pointer;
            user-select: none;
        }

        .choice-card.selected {
            border-color: var(--primary);
            background: var(--primary-light);
        }

        .hard-road-card {
            display: flex;
            align-items: center;
            gap: 8px;
            padding: 10px;
            min-height: 48px;
            border: 1.5px solid #fcd34d;
            border-radius: 12px;
            background: var(--amber-light);
            cursor: pointer;
            user-select: none;
        }

        /* Badges */
        .tag {
            display: inline-flex;
            align-items: center;
            padding: 2px 8px;
            border-radius: 6px;
            font-size: 0.7rem;
            font-weight: 800;
        }

        .tag-blue { background: #dbeafe; color: #1e40af; }
        .tag-indigo { background: #e0e7ff; color: #3730a3; }
        .tag-emerald { background: #d1fae5; color: #065f46; }
        .tag-amber { background: #fef3c7; color: #92400e; }
        .tag-slate { background: #e2e8f0; color: #334155; }

        /* Modals */
        .modal-backdrop {
            position: fixed;
            inset: 0;
            background: rgba(15, 23, 42, 0.55);
            backdrop-filter: blur(3px);
            z-index: 60;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 14px;
            overflow-y: auto;
        }

        .modal-backdrop.hidden, .hidden {
            display: none !important;
        }

        .modal-box {
            background: #fff;
            border-radius: 18px;
            width: 100%;
            max-width: 520px;
            box-shadow: var(--shadow-lg);
            border: 1px solid var(--border);
            overflow: hidden;
            margin: auto;
        }

        .modal-box.modal-lg {
            max-width: 720px;
        }

        .modal-head {
            padding: 14px 16px;
            background: #f8fafc;
            border-bottom: 1px solid var(--border);
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 8px;
        }

        .modal-body {
            padding: 16px;
            max-height: 82vh;
            overflow-y: auto;
        }

        /* Toast */
        .toast-wrap {
            position: fixed;
            top: 74px;
            right: 14px;
            z-index: 80;
            display: flex;
            flex-direction: column;
            gap: 8px;
            max-width: calc(100vw - 28px);
        }

        .toast-item {
            background: #0f172a;
            color: #fff;
            border-left: 4px solid #10b981;
            padding: 10px 14px;
            border-radius: 12px;
            font-size: 0.82rem;
            font-weight: 600;
            box-shadow: var(--shadow-lg);
            animation: slideIn 0.2s ease;
        }

        .toast-item.error {
            background: #be123c;
            border-left-color: #fecdd3;
        }

        @keyframes slideIn {
            from { opacity: 0; transform: translateY(-8px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Print Payslip */
        @media print {
            body * { visibility: hidden; }
            #payslipPrintArea, #payslipPrintArea * { visibility: visible; }
            #payslipPrintArea {
                position: absolute;
                left: 0;
                top: 0;
                width: 100%;
                padding: 0;
                margin: 0;
                background: #fff;
            }
            .no-print { display: none !important; }
        }
    </style>
</head>
<body>

    <!-- Toast Notification -->
    <div id="toastContainer" class="toast-wrap"></div>

    <!-- Header -->
    <header class="app-header">
        <div class="container">
            <div class="header-inner">
                <div class="brand-box">
                    <div class="brand-logo" aria-hidden="true">
                        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#fde047" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                            <rect x="4" y="2" width="16" height="20" rx="2"></rect>
                            <line x1="8" y1="6" x2="16" y2="6"></line>
                            <line x1="16" y1="14" x2="16" y2="18"></line>
                            <path d="M16 10h.01"></path><path d="M12 10h.01"></path><path d="M8 10h.01"></path>
                            <path d="M12 14h.01"></path><path d="M8 14h.01"></path>
                            <path d="M12 18h.01"></path><path d="M8 18h.01"></path>
                        </svg>
                    </div>
                    <div>
                        <h1 class="brand-title">
                            <span>buildMONEY4ABEL</span>
                            <span class="brand-badge">Công Chuẩn 30 Ngày</span>
                        </h1>
                        <p class="brand-sub">Tính Lương Tháng & Chấm Công Phụ Cấp Giao Hàng / Lắp Đặt</p>
                    </div>
                </div>

                <div class="header-controls">
                    <div id="autoSaveBadge" class="autosave-badge" title="Mọi thay đổi đều tự động lưu ngay vào thiết bị">
                        <span class="autosave-dot"></span>
                        <span id="autoSaveText">Đã tự động lưu</span>
                    </div>

                    <div class="month-picker-wrap">
                        <label for="payrollMonth">Kỳ lương:</label>
                        <input type="month" id="payrollMonth">
                    </div>

                    <button type="button" onclick="openSyncModal()" class="btn btn-sm btn-amber" title="Copy hoặc dán mã đồng bộ giữa điện thoại và máy tính">
                        <span>Đồng bộ Zalo / Mã</span>
                    </button>

                    <button type="button" onclick="exportToCSV()" class="btn btn-sm btn-emerald">
                        <span>Xuất Excel (CSV)</span>
                    </button>

                    <button type="button" onclick="openResetConfirmModal()" class="btn btn-sm btn-ghost-light">
                        <span>Dữ liệu mẫu</span>
                    </button>
                </div>
            </div>
        </div>
    </header>

    <!-- Main Content -->
    <main class="container main-content">

        <!-- KPI Summary Cards -->
        <section class="kpi-grid">
            <div class="kpi-card">
                <div>
                    <p class="kpi-label">Tổng Thực Lĩnh Kỳ Này</p>
                    <h3 id="kpiTotalNet" class="kpi-val" style="color: var(--primary);">0 ₫</h3>
                    <p class="kpi-sub">Công chuẩn 30 ngày</p>
                </div>
                <div class="kpi-icon" style="background: var(--primary-light); color: var(--primary);">
                    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><rect x="2" y="5" width="20" height="14" rx="2"/><line x1="2" y1="10" x2="22" y2="10"/></svg>
                </div>
            </div>

            <div class="kpi-card">
                <div>
                    <p class="kpi-label">Lương Theo Công Thực Tế</p>
                    <h3 id="kpiTotalBase" class="kpi-val">0 ₫</h3>
                    <p class="kpi-sub">Lương cứng ÷ 30 × Công</p>
                </div>
                <div class="kpi-icon" style="background: var(--indigo-light); color: var(--indigo);">
                    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><rect x="3" y="4" width="18" height="18" rx="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg>
                </div>
            </div>

            <div class="kpi-card">
                <div>
                    <p class="kpi-label">Tổng Phụ Cấp Giao / Lắp</p>
                    <h3 id="kpiTotalAllowance" class="kpi-val" style="color: var(--emerald);">0 ₫</h3>
                    <p id="kpiTotalTrips" class="kpi-sub">0 chuyến trong kỳ</p>
                </div>
                <div class="kpi-icon" style="background: var(--emerald-light); color: var(--emerald);">
                    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M14 18V6a2 2 0 0 0-2-2H4a2 2 0 0 0-2 2v11a1 1 0 0 0 1 1h2"/><path d="M15 18H9"/><path d="M19 18h2a1 1 0 0 0 1-1v-3.65a1 1 0 0 0-.22-.624l-3.48-4.35A1 1 0 0 0 17.52 8H14"/><circle cx="17" cy="18" r="2"/><circle cx="7" cy="18" r="2"/></svg>
                </div>
            </div>

            <div class="kpi-card">
                <div>
                    <p class="kpi-label">Tạm Ứng / Khấu Trừ</p>
                    <h3 id="kpiTotalDeduction" class="kpi-val" style="color: var(--rose);">0 ₫</h3>
                    <p id="kpiEmpCount" class="kpi-sub">0 nhân viên</p>
                </div>
                <div class="kpi-icon" style="background: var(--rose-light); color: var(--rose);">
                    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><circle cx="12" cy="12" r="10"/><line x1="8" y1="12" x2="16" y2="12"/></svg>
                </div>
            </div>
        </section>

        <!-- Desktop Horizontal Tabs -->
        <nav class="desktop-tabs" aria-label="Điều hướng chính">
            <button type="button" onclick="switchTab('payroll')" id="dTab-payroll" class="d-tab-btn active">
                <span>1. Bảng Lương Tháng</span>
            </button>
            <button type="button" onclick="switchTab('delivery')" id="dTab-delivery" class="d-tab-btn">
                <span>2. Chấm Chuyến Giao Hàng</span>
                <span id="dBadgeLog" class="nav-pill">0</span>
            </button>
            <button type="button" onclick="switchTab('employees')" id="dTab-employees" class="d-tab-btn">
                <span>3. Danh Sách Nhân Viên</span>
                <span id="dBadgeEmp" class="nav-pill">0</span>
            </button>
            <button type="button" onclick="switchTab('rates')" id="dTab-rates" class="d-tab-btn">
                <span>4. Bảng Giá 31 Nhóm</span>
            </button>
        </nav>

        <!-- =================================================================== -->
        <!-- TAB 1: BẢNG TÍNH LƯƠNG THÁNG                                        -->
        <!-- =================================================================== -->
        <section id="tab-payroll" class="tab-section">
            <div class="panel">
                <div class="panel-header">
                    <div>
                        <h2 class="panel-title">Bảng Lương Tháng <span id="payrollMonthTitle" style="color: var(--primary);"></span></h2>
                        <p class="panel-sub">Thực lĩnh = (Lương cứng ÷ Công chuẩn × Công thực tế) + Phụ cấp giao/lắp + Thưởng/OT - Tạm ứng (Tự động lưu khi sửa)</p>
                    </div>
                    <div style="display: flex; flex-wrap: wrap; gap: 8px;">
                        <button type="button" onclick="resetAllStandardDaysTo30()" class="btn btn-sm btn-amber">
                            <span>Đặt 30 ngày cho tất cả</span>
                        </button>
                        <button type="button" onclick="openInstallAppModal()" class="btn btn-sm btn-outline">
                            <span>Cài App Điện Thoại</span>
                        </button>
                        <button type="button" onclick="openEmployeeModal()" class="btn btn-sm btn-primary">
                            <span>+ Thêm Nhân Viên</span>
                        </button>
                    </div>
                </div>

                <!-- Desktop Table -->
                <div class="desktop-table-wrap">
                    <table class="data-table">
                        <thead>
                            <tr>
                                <th>Mã & Nhân Viên</th>
                                <th style="text-align: right;">Lương Cứng</th>
                                <th style="text-align: center;">Công Chuẩn</th>
                                <th style="text-align: center;">Công Thực Tế</th>
                                <th style="text-align: right;">Lương Theo Công</th>
                                <th style="text-align: right; color: var(--emerald);">Phụ Cấp Chuyến</th>
                                <th style="text-align: right;">Thưởng / OT (+)</th>
                                <th style="text-align: right; color: var(--rose);">Tạm Ứng (-)</th>
                                <th style="text-align: right; background: var(--primary-light); color: var(--primary-dark);">Thực Lĩnh</th>
                                <th style="text-align: center;">Phiếu Lương</th>
                </tr>
            </thead>
            <tbody id="payrollDesktopBody"></tbody>
            <tfoot id="payrollDesktopFoot"></tfoot>
        </table>
    </div>

    <!-- Mobile Card List -->
    <div id="payrollMobileCards" class="mobile-cards-wrap"></div>
    </div>
    </section>

    <!-- =================================================================== -->
    <!-- TAB 2: CHẤM CÔNG CHUYẾN ĐI HÀNG NGÀY                                -->
    <!-- =================================================================== -->
    <section id="tab-delivery" class="tab-section hidden">
        <div class="grid-3" style="margin-bottom: 14px;">
            <div class="kpi-card" style="padding: 12px;">
                <div>
                    <p class="kpi-label">Số Chuyến Lọc</p>
                    <h4 id="dailyStatTrips" class="kpi-val" style="font-size: 1.05rem; color: var(--primary);">0 chuyến</h4>
                </div>
            </div>
            <div class="kpi-card" style="padding: 12px;">
                <div>
                    <p class="kpi-label">Tổng Sản Phẩm</p>
                    <h4 id="dailyStatQty" class="kpi-val" style="font-size: 1.05rem; color: var(--indigo);">0 SP</h4>
                </div>
            </div>
            <div class="kpi-card" style="padding: 12px;">
                <div>
                    <p class="kpi-label">Tổng Phụ Cấp</p>
                    <h4 id="dailyStatAmount" class="kpi-val" style="font-size: 1.05rem; color: var(--emerald);">0 ₫</h4>
                </div>
            </div>
        </div>

        <div class="split-layout split-layout-delivery">
            <!-- Form chấm chuyến -->
            <div class="panel sticky-box">
                <div class="panel-header">
                    <div>
                        <h2 id="deliveryFormTitle" class="panel-title">Chấm Công Chuyến Giao / Lắp</h2>
                        <p class="panel-sub">Chọn 1 hoặc nhiều nhân viên cùng đi 1 chuyến</p>
                    </div>
                    <button type="button" id="cancelEditLogBtn" onclick="resetDeliveryForm()" class="btn btn-sm btn-rose hidden">Hủy sửa</button>
                </div>

                <form id="deliveryForm" onsubmit="handleSaveDeliveryLog(event)" style="padding: 14px 16px;">
                    <input type="hidden" id="editingLogId">

                    <div class="form-group">
                        <label class="form-label" for="logDate">Ngày giao / lắp đặt *</label>
                        <input type="date" id="logDate" onchange="syncLogDateToMonth()" required class="input">
                    </div>

                    <div class="form-group">
                        <div style="display: flex; align-items: center; justify-content: space-between; margin-bottom: 5px;">
                            <label class="form-label" style="margin: 0;">Nhân viên thực hiện (chọn 1 hoặc nhiều) *</label>
                            <button type="button" onclick="toggleSelectAllDeliveryEmps()" style="background: none; border: none; color: var(--primary); font-size: 0.74rem; font-weight: 700; cursor: pointer;">Chọn / Bỏ tất cả</button>
                        </div>
                        <div id="logEmpChecklist" class="emp-checklist"></div>
                    </div>

                    <div class="form-group">
                        <label class="form-label" for="rateQuickSearch">Tìm nhanh sản phẩm (31 nhóm phụ cấp)</label>
                        <input type="search" id="rateQuickSearch" oninput="filterRateDropdown()" placeholder="Gõ: tủ lạnh, máy giặt, tivi, salon, két sắt, bồn..." class="input">
                    </div>

                    <div class="form-group">
                        <label class="form-label" for="logRateId">Danh mục & Nội dung phụ cấp *</label>
                        <select id="logRateId" onchange="updateFormPreview()" required class="select"></select>
                    </div>

                    <div class="form-group">
                        <label class="form-label">Loại tuyến giao hàng *</label>
                        <div class="route-grid">
                            <label id="cardRouteNear" class="choice-card selected" onclick="selectRouteType('NEAR')">
                                <input type="radio" name="logRouteType" id="routeNear" value="NEAR" checked onchange="updateFormPreview()" style="accent-color: var(--primary);">
                                <div>
                                    <div style="font-size: 0.82rem; font-weight: 800;">Giao gần</div>
                                    <div id="nearPriceHint" style="font-size: 0.72rem; color: var(--text-muted);">0 ₫</div>
                                </div>
                            </label>
                            <label id="cardRouteFar" class="choice-card" onclick="selectRouteType('FAR')">
                                <input type="radio" name="logRouteType" id="routeFar" value="FAR" onchange="updateFormPreview()" style="accent-color: var(--primary);">
                                <div>
                                    <div style="font-size: 0.82rem; font-weight: 800;">Giao xa</div>
                                    <div id="farPriceHint" style="font-size: 0.72rem; color: var(--indigo); font-weight: 700;">0 ₫</div>
                                </div>
                            </label>
                        </div>
                    </div>

                    <div class="grid-2 form-group">
                        <div>
                            <label class="form-label" for="logQty">Số lượng (SP / Ca) *</label>
                            <input type="number" inputmode="numeric" id="logQty" value="1" min="1" max="100" oninput="updateFormPreview()" onchange="updateFormPreview()" required class="input" style="text-align: center; font-weight: 800;">
                        </div>
                        <div>
                            <label class="form-label">Phụ phí đường khó</label>
                            <label class="hard-road-card">
                                <input type="checkbox" id="logHardRoad" onchange="updateFormPreview()" style="width: 18px; height: 18px; accent-color: var(--amber);">
                                <div>
                                    <div style="font-size: 0.8rem; font-weight: 800; color: #92400e;">Đường khó x2</div>
                                    <div style="font-size: 0.68rem; color: #b45309;">Có ảnh báo về</div>
                                </div>
                            </label>
                        </div>
                    </div>

                    <div class="form-group">
                        <label class="form-label" for="logNote">Ghi chú khách hàng / Địa chỉ / Mã đơn</label>
                        <input type="text" id="logNote" placeholder="VD: Anh Ba - Ấp 2, giao tủ lạnh + ảnh đường đan" class="input">
                    </div>

                    <div style="background: #f8fafc; border: 1px solid var(--border); border-radius: 12px; padding: 12px; margin-bottom: 12px; display: flex; align-items: center; justify-content: space-between; gap: 8px;">
                        <div>
                            <div style="font-size: 0.75rem; color: var(--text-muted);">Đơn giá / người: <strong id="previewUnitPrice" style="color: var(--text);">0 ₫</strong></div>
                            <div id="previewMultiplierInfo" style="font-size: 0.72rem; color: var(--primary); font-weight: 700; margin-top: 2px;">1 nhân viên được chọn</div>
                        </div>
                        <div style="text-align: right;">
                            <div style="font-size: 0.72rem; color: var(--text-muted);">Tổng cộng chuyến</div>
                            <div id="previewTotalPrice" style="font-size: 1.15rem; font-weight: 800; color: var(--emerald);">0 ₫</div>
                        </div>
                    </div>

                    <button type="submit" id="submitLogBtn" class="btn btn-emerald" style="width: 100%; font-size: 0.92rem;">
                        <span>Lưu Chuyến Đi & Tự Động Cập Nhật Lương</span>
                    </button>
                </form>
            </div>

            <!-- Nhật ký chuyến đi -->
            <div class="panel">
                <div class="panel-header">
                    <div>
                        <h3 class="panel-title">Nhật Ký Chuyến Đi Trong Kỳ</h3>
                        <p class="panel-sub">Lọc nhanh theo ngày, nhân viên, loại tuyến hoặc từ khóa</p>
                    </div>
                    <button type="button" onclick="resetDeliveryFilters()" class="btn btn-sm btn-outline">Xóa bộ lọc</button>
                </div>

                <div style="padding: 12px 14px; border-bottom: 1px solid var(--border); background: #fff;">
                    <div class="grid-2" style="margin-bottom: 8px;">
                        <div>
                            <label class="form-label" for="filterLogDate">Lọc theo ngày</label>
                            <input type="date" id="filterLogDate" onchange="renderDeliveryLogs()" class="input" style="min-height: 40px;">
                        </div>
                        <div>
                            <label class="form-label" for="filterLogEmp">Lọc nhân viên</label>
                            <select id="filterLogEmp" onchange="renderDeliveryLogs()" class="select" style="min-height: 40px;">
                                <option value="ALL">Tất cả nhân viên</option>
                            </select>
                        </div>
                    </div>
                    <div class="grid-2">
                        <div>
                            <label class="form-label" for="filterLogRoute">Loại tuyến / Đường khó</label>
                            <select id="filterLogRoute" onchange="renderDeliveryLogs()" class="select" style="min-height: 40px;">
                                <option value="ALL">Tất cả tuyến</option>
                                <option value="NEAR">Giao gần</option>
                                <option value="FAR">Giao xa</option>
                                <option value="HARD">Đường khó x2</option>
                            </select>
                        </div>
                        <div>
                            <label class="form-label" for="filterLogKeyword">Tìm kiếm từ khóa</label>
                            <input type="search" id="filterLogKeyword" oninput="renderDeliveryLogs()" placeholder="Tên khách, sản phẩm..." class="input" style="min-height: 40px;">
                        </div>
                    </div>
                </div>

                <!-- Desktop Table -->
                <div class="desktop-table-wrap">
                    <table class="data-table">
                        <thead>
                            <tr>
                                <th>Ngày</th>
                                <th>Nhân Viên</th>
                                <th>Sản Phẩm / Tuyến / Ghi Chú</th>
                                <th style="text-align: center;">SL</th>
                                <th style="text-align: right;">Phụ Cấp</th>
                                <th style="text-align: center;">Thao Tác</th>
                            </tr>
                        </thead>
                        <tbody id="deliveryDesktopBody"></tbody>
                    </table>
                </div>

                <!-- Mobile Cards -->
                <div id="deliveryMobileCards" class="mobile-cards-wrap"></div>
            </div>
        </div>
    </section>

    <!-- =================================================================== -->
    <!-- TAB 3: DANH SÁCH NHÂN VIÊN                                          -->
    <!-- =================================================================== -->
    <section id="tab-employees" class="tab-section hidden">
        <div class="split-layout split-layout-emp">
            <div class="panel sticky-box">
                <div class="panel-header">
                    <div>
                        <h2 class="panel-title">Thêm Nhân Viên Nhanh</h2>
                        <p class="panel-sub">Tự động lưu và xuất hiện ngay trên bảng lương</p>
                    </div>
                </div>
                <form id="quickEmployeeForm" onsubmit="handleQuickAddEmployee(event)" style="padding: 14px 16px;">
                    <div class="grid-2 form-group">
                        <div>
                            <label class="form-label" for="qEmpCode">Mã NV *</label>
                            <input type="text" id="qEmpCode" required class="input">
                        </div>
                        <div>
                            <label class="form-label" for="qEmpPhone">Số điện thoại</label>
                            <input type="tel" id="qEmpPhone" placeholder="09xx..." class="input">
                        </div>
                    </div>
                    <div class="form-group">
                        <label class="form-label" for="qEmpName">Họ và tên nhân viên *</label>
                        <input type="text" id="qEmpName" required placeholder="VD: Phạm Văn An" class="input">
                    </div>
                    <div class="form-group">
                        <label class="form-label" for="qEmpRole">Chức vụ / Tổ đội</label>
                        <input type="text" id="qEmpRole" placeholder="VD: Nhân viên giao hàng & lắp đặt" class="input">
                    </div>
                    <div class="grid-2 form-group">
                        <div>
                            <label class="form-label" for="qEmpBaseSalary">Lương cứng / tháng *</label>
                            <input type="number" inputmode="numeric" id="qEmpBaseSalary" value="7000000" min="0" step="50000" required class="input">
                        </div>
                        <div>
                            <label class="form-label" for="qEmpStdDays">Công chuẩn *</label>
                            <input type="number" inputmode="decimal" id="qEmpStdDays" value="30" min="1" max="31" step="0.5" required class="input" style="text-align: center;">
                        </div>
                    </div>
                    <button type="submit" class="btn btn-primary" style="width: 100%;">
                        <span>+ Thêm Vào Danh Sách</span>
                    </button>
                </form>
            </div>

            <div class="panel">
                <div class="panel-header">
                    <div>
                        <h3 class="panel-title">Danh Sách Nhân Viên (<span id="empListTotalLabel">0</span>)</h3>
                        <p class="panel-sub">Chỉnh sửa thông tin hoặc xóa nhân viên an toàn</p>
                    </div>
                    <div style="min-width: 210px;">
                        <input type="search" id="empSearchInput" oninput="renderEmployeeManagement()" placeholder="Tìm mã, tên, SĐT..." class="input" style="min-height: 38px;">
                    </div>
                </div>

                <div class="desktop-table-wrap">
                    <table class="data-table">
                        <thead>
                            <tr>
                                <th>Mã NV</th>
                                <th>Họ Tên & Liên Hệ</th>
                                <th>Chức Vụ</th>
                                <th style="text-align: right;">Lương Cứng</th>
                                <th style="text-align: center;">Công Chuẩn</th>
                                <th style="text-align: center;">Thao Tác</th>
                            </tr>
                        </thead>
                        <tbody id="empDesktopBody"></tbody>
                    </table>
                </div>
                <div id="empMobileCards" class="mobile-cards-wrap"></div>
            </div>
        </div>
    </section>

    <!-- =================================================================== -->
    <!-- TAB 4: BẢNG GIÁ 31 NHÓM                                             -->
    <!-- =================================================================== -->
    <section id="tab-rates" class="tab-section hidden">
        <div class="panel">
            <div class="panel-header">
                <div>
                    <h2 class="panel-title">Bảng Đơn Giá Phụ Cấp (31 Nhóm Chuẩn)</h2>
                    <p class="panel-sub">Áp dụng cho tuyến Giao gần / Giao xa • Tích "Đường khó x2" nhân đôi đơn giá</p>
                </div>
                <div style="display: flex; flex-wrap: wrap; gap: 8px; align-items: center;">
                    <input type="search" id="tableRateSearch" oninput="renderRateCatalog()" placeholder="Tìm sản phẩm, nhóm..." class="input" style="min-height: 38px; width: 200px;">
                    <button type="button" onclick="openRateModal()" class="btn btn-sm btn-primary">+ Thêm Mục</button>
                    <button type="button" onclick="confirmRestoreDefaultRates()" class="btn btn-sm btn-outline">Khôi Phục 31 Nhóm</button>
                </div>
            </div>

            <div class="desktop-table-wrap">
                <table class="data-table">
                    <thead>
                        <tr>
                            <th style="text-align: center;">Nhóm</th>
                            <th>Danh Mục</th>
                            <th>Nội Dung / Quy Cách</th>
                            <th style="text-align: right; color: var(--emerald);">Giao Gần</th>
                            <th style="text-align: right; color: var(--indigo);">Giao Xa</th>
                            <th style="text-align: right; color: var(--amber);">Đường Khó (x2)</th>
                            <th>Ghi Chú</th>
                            <th style="text-align: center;">Thao Tác</th>
                        </tr>
                    </thead>
                    <tbody id="rateDesktopBody"></tbody>
                </table>
            </div>
            <div id="rateMobileCards" class="mobile-cards-wrap"></div>
        </div>
    </section>
    </main>

    <!-- Mobile Bottom Navigation -->
    <nav class="mobile-bottom-nav" aria-label="Điều hướng điện thoại">
        <button type="button" onclick="switchTab('payroll')" id="mNav-payroll" class="m-nav-btn active">
            <span>Bảng Lương</span>
        </button>
        <button type="button" onclick="switchTab('delivery')" id="mNav-delivery" class="m-nav-btn">
            <span>Chấm Chuyến</span>
            <span id="mBadgeLog" class="nav-pill">0</span>
        </button>
        <button type="button" onclick="switchTab('employees')" id="mNav-employees" class="m-nav-btn">
            <span>Nhân Viên</span>
            <span id="mBadgeEmp" class="nav-pill">0</span>
        </button>
        <button type="button" onclick="switchTab('rates')" id="mNav-rates" class="m-nav-btn">
            <span>Giá 31 Nhóm</span>
        </button>
    </nav>

    <!-- =================================================================== -->
    <!-- MODAL 1: THÊM / SỬA NHÂN VIÊN                                      -->
    <!-- =================================================================== -->
    <div id="employeeModal" class="modal-backdrop hidden">
        <div class="modal-box">
            <div class="modal-head">
                <h3 id="empModalTitle" class="panel-title">Thêm Nhân Viên Mới</h3>
                <button type="button" onclick="closeModal('employeeModal')" class="btn btn-sm btn-outline">Đóng</button>
            </div>
            <form id="employeeForm" onsubmit="handleSaveEmployee(event)" class="modal-body">
                <input type="hidden" id="empId">
                <div class="grid-2 form-group">
                    <div>
                        <label class="form-label" for="empCode">Mã nhân viên *</label>
                        <input type="text" id="empCode" required class="input">
                    </div>
                    <div>
                        <label class="form-label" for="empPhone">Số điện thoại</label>
                        <input type="tel" id="empPhone" class="input">
                    </div>
                </div>
                <div class="form-group">
                    <label class="form-label" for="empName">Họ và tên *</label>
                    <input type="text" id="empName" required class="input">
                </div>
                <div class="form-group">
                    <label class="form-label" for="empRole">Chức vụ / Tổ đội</label>
                    <input type="text" id="empRole" class="input">
                </div>
                <div class="grid-3 form-group">
                    <div>
                        <label class="form-label" for="empBaseSalary">Lương cứng *</label>
                        <input type="number" inputmode="numeric" id="empBaseSalary" min="0" step="50000" required class="input">
                    </div>
                    <div>
                        <label class="form-label" for="empStdDays">Công chuẩn *</label>
                        <input type="number" inputmode="decimal" id="empStdDays" min="1" max="31" step="0.5" required class="input" style="text-align: center;">
                    </div>
                    <div>
                        <label class="form-label" for="empActualDays">Công thực tế *</label>
                        <input type="number" inputmode="decimal" id="empActualDays" min="0" max="31" step="0.5" required class="input" style="text-align: center;">
                    </div>
                </div>
                <div style="display: flex; justify-content: flex-end; gap: 8px; margin-top: 14px;">
                    <button type="button" onclick="closeModal('employeeModal')" class="btn btn-outline">Hủy</button>
                    <button type="submit" class="btn btn-primary">Lưu Nhân Viên</button>
                </div>
            </form>
        </div>
    </div>

    <!-- =================================================================== -->
    <!-- MODAL 2: THÊM / SỬA ĐƠN GIÁ                                         -->
    <!-- =================================================================== -->
    <div id="rateModal" class="modal-backdrop hidden">
        <div class="modal-box">
            <div class="modal-head">
                <h3 id="rateModalTitle" class="panel-title">Thêm Mục Đơn Giá Mới</h3>
                <button type="button" onclick="closeModal('rateModal')" class="btn btn-sm btn-outline">Đóng</button>
            </div>
            <form id="rateForm" onsubmit="handleSaveRate(event)" class="modal-body">
                <input type="hidden" id="rateId">
                <div class="grid-2 form-group">
                    <div>
                        <label class="form-label" for="rateGroupNo">Số nhóm *</label>
                        <input type="number" inputmode="numeric" id="rateGroupNo" min="1" max="200" required class="input">
                    </div>
                    <div>
                        <label class="form-label" for="rateCategory">Tên danh mục *</label>
                        <input type="text" id="rateCategory" required placeholder="VD: TỦ LẠNH, MÁY GIẶT..." class="input">
                    </div>
                </div>
                <div class="form-group">
                    <label class="form-label" for="rateVariant">Nội dung / Quy cách *</label>
                    <input type="text" id="rateVariant" required placeholder="VD: ĐẾN 250 LÍT, GIAO + LẮP..." class="input">
                </div>
                <div class="grid-2 form-group">
                    <div>
                        <label class="form-label" for="rateNearPrice">Phí giao gần (VNĐ) *</label>
                        <input type="number" inputmode="numeric" id="rateNearPrice" min="0" step="5000" required class="input">
                    </div>
                    <div>
                        <label class="form-label" for="rateFarPrice">Phí giao xa (VNĐ) *</label>
                        <input type="number" inputmode="numeric" id="rateFarPrice" min="0" step="5000" required class="input">
                    </div>
                </div>
                <div class="form-group">
                    <label class="form-label" for="rateNote">Ghi chú</label>
                    <input type="text" id="rateNote" placeholder="VD: Đường khó x2 (có ảnh báo về)" class="input">
                </div>
                <div style="display: flex; justify-content: flex-end; gap: 8px; margin-top: 14px;">
                    <button type="button" onclick="closeModal('rateModal')" class="btn btn-outline">Hủy</button>
                    <button type="submit" class="btn btn-primary">Lưu Đơn Giá</button>
                </div>
            </form>
        </div>
    </div>

    <!-- =================================================================== -->
    <!-- MODAL 3: PHIẾU LƯƠNG CHI TIẾT                                      -->
    <!-- =================================================================== -->
    <div id="payslipModal" class="modal-backdrop hidden">
        <div class="modal-box modal-lg">
            <div class="modal-head no-print">
                <span class="panel-title">Phiếu Lương Chi Tiết</span>
                <div style="display: flex; flex-wrap: wrap; gap: 6px;">
                    <button type="button" onclick="exportSingleEmployeeCSV()" class="btn btn-sm btn-outline">Xuất CSV NV</button>
                    <button type="button" onclick="copyPayslipZaloText()" class="btn btn-sm btn-emerald">Copy gửi Zalo</button>
                    <button type="button" onclick="window.print()" class="btn btn-sm btn-primary">In / Lưu PDF</button>
                    <button type="button" onclick="closeModal('payslipModal')" class="btn btn-sm btn-outline">Đóng</button>
                </div>
            </div>
            <div id="payslipPrintArea" class="modal-body">
                <div style="display: flex; justify-content: space-between; align-items: flex-start; border-bottom: 2px solid var(--text); padding-bottom: 10px; margin-bottom: 12px;">
                    <div>
                        <h2 style="margin: 0; font-size: 1.15rem; font-weight: 800; text-transform: uppercase;">Phiếu Lương Nhân Viên</h2>
                        <div style="font-size: 0.78rem; color: var(--text-muted); margin-top: 2px;">Hệ thống <strong>buildMONEY4ABEL</strong> • Công chuẩn mặc định 30 ngày</div>
                    </div>
                    <div style="text-align: right; font-size: 0.8rem;">
                        <div>Kỳ lương: <strong id="psMonth"></strong></div>
                        <div style="color: var(--text-muted);">Ngày lập: <span id="psCreatedDate"></span></div>
                    </div>
                </div>

                <div style="display: flex; justify-content: space-between; flex-wrap: wrap; gap: 8px; background: #f8fafc; border: 1px solid var(--border); border-radius: 12px; padding: 10px 12px; margin-bottom: 12px; font-size: 0.84rem;">
                    <div>
                        <div>Nhân viên: <strong id="psEmpName" style="font-size: 0.96rem;"></strong></div>
                        <div id="psEmpRole" style="font-size: 0.76rem; color: var(--text-muted);"></div>
                    </div>
                    <div style="text-align: right;">
                        <div style="font-size: 0.74rem; color: var(--text-muted);">Chấm công</div>
                        <strong id="psDays"></strong>
                    </div>
                </div>

                <div style="border: 1px solid var(--border); border-radius: 12px; overflow: hidden; margin-bottom: 14px; font-size: 0.84rem;">
                    <div style="display: flex; justify-content: space-between; padding: 9px 12px; border-bottom: 1px solid var(--border);">
                        <div><strong>1. Lương theo công thực tế</strong> <span id="psBaseFormula" style="font-size: 0.74rem; color: var(--text-muted); margin-left: 4px;"></span></div>
                        <strong id="psBaseAmount">0 ₫</strong>
                    </div>
                    <div style="display: flex; justify-content: space-between; padding: 9px 12px; border-bottom: 1px solid var(--border); background: var(--emerald-light);">
                        <div><strong>2. Phụ cấp giao hàng / lắp đặt</strong> <span id="psAllowanceCount" style="font-size: 0.74rem; color: #065f46; margin-left: 4px;"></span></div>
                        <strong id="psAllowanceAmount" style="color: var(--emerald);">+ 0 ₫</strong>
                    </div>
                    <div style="display: flex; justify-content: space-between; padding: 9px 12px; border-bottom: 1px solid var(--border);">
                        <strong>3. Thưởng / Tăng ca (OT)</strong>
                        <strong id="psBonusAmount">+ 0 ₫</strong>
                    </div>
                    <div style="display: flex; justify-content: space-between; padding: 9px 12px; border-bottom: 1px solid var(--border); background: var(--rose-light);">
                        <strong style="color: var(--rose);">4. Tạm ứng / Khấu trừ</strong>
                        <strong id="psDeductionAmount" style="color: var(--rose);">- 0 ₫</strong>
                    </div>
                    <div style="display: flex; justify-content: space-between; padding: 12px; background: var(--primary-light); font-size: 1rem;">
                        <strong style="color: var(--primary-dark);">THỰC LĨNH CUỐI KỲ</strong>
                        <strong id="psNetTotal" style="color: var(--primary); font-size: 1.15rem;">0 ₫</strong>
                    </div>
                </div>

                <div style="font-size: 0.76rem; font-weight: 800; text-transform: uppercase; color: #475569; margin-bottom: 6px;">Chi tiết các chuyến giao hàng / lắp đặt trong kỳ</div>
                <div id="psDeliveryDetails"></div>
            </div>
        </div>
    </div>

    <!-- =================================================================== -->
    <!-- MODAL 4: ĐỒNG BỘ ZALO / MÃ & SAO LƯU JSON                          -->
    <!-- =================================================================== -->
    <div id="syncModal" class="modal-backdrop hidden">
        <div class="modal-box modal-lg">
            <div class="modal-head">
                <h3 class="panel-title">Đồng Bộ Dữ Liệu & Sao Lưu (buildMONEY4ABEL)</h3>
                <button type="button" onclick="closeModal('syncModal')" class="btn btn-sm btn-outline">Đóng</button>
            </div>
            <div class="modal-body" style="font-size: 0.84rem;">
                <p style="margin: 0 0 12px; color: #475569;">
                    Dữ liệu của bạn được <strong>tự động lưu ngay trên trình duyệt</strong>. Để chuyển dữ liệu giữa điện thoại và máy tính qua Zalo/tin nhắn, dùng mã đồng bộ hoặc tải file JSON:
                </p>

                <div style="display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 14px;">
                    <button type="button" onclick="copySyncCode()" class="btn btn-sm btn-primary">Copy Mã Đồng Bộ Gửi Zalo</button>
                    <button type="button" onclick="exportBackupJSON()" class="btn btn-sm btn-emerald">Tải File Sao Lưu (.json)</button>
                    <label class="btn btn-sm btn-outline" style="cursor: pointer;">
                        <span>Khôi Phục Từ File (.json)</span>
                        <input type="file" accept=".json" onchange="handleRestoreJSON(event)" style="display: none;">
                    </label>
                </div>

                <div class="form-group">
                    <label class="form-label" for="syncCodeInput">Dán mã đồng bộ nhận được từ thiết bị khác vào đây:</label>
                    <textarea id="syncCodeInput" rows="4" placeholder="Dán chuỗi bắt đầu bằng M4A1:... vào đây rồi bấm Áp dụng mã..." class="textarea"></textarea>
                </div>

                <div style="display: flex; justify-content: flex-end; gap: 8px;">
                    <button type="button" onclick="closeModal('syncModal')" class="btn btn-outline">Đóng</button>
                    <button type="button" onclick="applySyncCode()" class="btn btn-emerald">Áp Dụng Mã Đồng Bộ</button>
                </div>
            </div>
        </div>
    </div>

    <!-- =================================================================== -->
    <!-- JAVASCRIPT LOGIC                                                    -->
    <!-- =================================================================== -->
    <script>
        const DEFAULT_STD_DAYS = 30;
        const STORAGE_KEY = 'buildmoney4abel_payroll_v4';
        let currentPayslipEmpId = null;
        let autoSaveTimer = null;

        // Dynamic PWA Manifest so mobile users can "Add to Home Screen" as an App
        (function initDynamicManifest() {
            try {
                const iconSvg = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 192 192"><rect width="192" height="192" rx="40" fill="#1d4ed8"/><text x="96" y="114" font-family="Arial,sans-serif" font-weight="900" font-size="72" fill="#fde047" text-anchor="middle">M4A</text></svg>`;
                const iconUrl = 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(iconSvg);
                const manifest = {
                    name: 'buildMONEY4ABEL - Tính Lương & Phụ Cấp',
                    short_name: 'buildMONEY4ABEL',
                    start_url: '.',
                    display: 'standalone',
                    background_color: '#f1f5f9',
                    theme_color: '#1e40af',
                    icons: [{ src: iconUrl, sizes: '192x192', type: 'image/svg+xml' }]
                };
                const blob = new Blob([JSON.stringify(manifest)], { type: 'application/manifest+json' });
                document.getElementById('pwaManifest').setAttribute('href', URL.createObjectURL(blob));
            } catch (e) {}
        })();

        // 1. BẢNG ĐƠN GIÁ PHỤ CẤP ĐẦY ĐỦ 31 NHÓM CHUẨN
        const DEFAULT_RATES = [
            { id: 'r1_1', groupNo: 1, category: 'TỦ LẠNH', variant: 'ĐẾN 250 LÍT', nearPrice: 25000, farPrice: 50000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r1_2', groupNo: 1, category: 'TỦ LẠNH', variant: 'ĐẾN 300 LÍT', nearPrice: 30000, farPrice: 60000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r1_3', groupNo: 1, category: 'TỦ LẠNH', variant: 'SIZE BY SIZE HƠN 300 LÍT TRỞ LÊN', nearPrice: 50000, farPrice: 100000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r1_4', groupNo: 1, category: 'TỦ LẠNH', variant: 'ĐƯỜNG KHÓ X2 (CÓ ẢNH BÁO VỀ)', nearPrice: 0, farPrice: 0, note: 'Tích chọn Đường khó x2 để nhân đôi' },
            { id: 'r2_1', groupNo: 2, category: 'MÁY GIẶT', variant: 'GIAO + LẮP', nearPrice: 50000, farPrice: 80000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r2_2', groupNo: 2, category: 'MÁY GIẶT', variant: 'GIAO KHÔNG LẮP', nearPrice: 20000, farPrice: 40000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r3_1', groupNo: 3, category: 'TIVI', variant: '32 -> 55 CÓ PASS', nearPrice: 50000, farPrice: 80000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r3_2', groupNo: 3, category: 'TIVI', variant: '65 -> 100 CÓ PASS', nearPrice: 100000, farPrice: 150000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r3_3', groupNo: 3, category: 'TIVI', variant: 'CÀI ĐẶT TIVI + BOX + REMOTE', nearPrice: 20000, farPrice: 35000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r3_4', groupNo: 3, category: 'TIVI', variant: 'GIAO CÀI KHÔNG LẮP PASS / 1 CA', nearPrice: 20000, farPrice: 40000, note: 'Tính theo 1 ca • Đường khó x2' },
            { id: 'r4_1', groupNo: 4, category: 'MÁY LỌC', variant: 'MÁY LỌC NƯỚC - GIAO & LẮP', nearPrice: 50000, farPrice: 50000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r5_1', groupNo: 5, category: 'MÁY TẮM', variant: 'MÁY TẮM NÓNG LẠNH - GIAO & LẮP', nearPrice: 50000, farPrice: 50000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r6_1', groupNo: 6, category: 'MÁY BƠM', variant: 'MÁY BƠM NƯỚC - GIAO & LẮP', nearPrice: 50000, farPrice: 50000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r7_1', groupNo: 7, category: 'PASS TIVI', variant: 'LẮP ĐẶT PASS TIVI', nearPrice: 50000, farPrice: 50000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r8_1', groupNo: 8, category: 'PASS LOA ÂM THANH', variant: 'LẮP ĐẶT PASS LOA ÂM THANH', nearPrice: 50000, farPrice: 50000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r9_1', groupNo: 9, category: 'TRANH CỬU HUYỀN', variant: 'GIAO & LẮP TRANH CỬU HUYỀN', nearPrice: 50000, farPrice: 50000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r10_1', groupNo: 10, category: 'ĐI ĐIỆN QUẠT GIÓ', variant: 'THI CÔNG ĐI ĐIỆN QUẠT GIÓ', nearPrice: 50000, farPrice: 50000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r11_1', groupNo: 11, category: 'CAMERA', variant: 'LẮP ĐẶT & CÀI ĐẶT CAMERA', nearPrice: 50000, farPrice: 50000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r12_1', groupNo: 12, category: 'MÁY CHẠY BỘ', variant: 'GIAO & LẮP MÁY CHẠY BỘ', nearPrice: 50000, farPrice: 50000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r13_1', groupNo: 13, category: 'GHẾ MASSAGE', variant: 'GIAO & LẮP GHẾ MASSAGE', nearPrice: 50000, farPrice: 50000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r14_1', groupNo: 14, category: 'XE ĐẠP ĐIỆN', variant: 'LẮP VÀ GIAO XE ĐẠP ĐIỆN', nearPrice: 50000, farPrice: 50000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r15_1', groupNo: 15, category: 'DÂY ĐIỆN 500M', variant: 'TỶ LỆ MÉT', nearPrice: 50000, farPrice: 50000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r16_1', groupNo: 16, category: 'LOA', variant: 'KÉO ĐÔI', nearPrice: 50000, farPrice: 50000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r16_2', groupNo: 16, category: 'LOA', variant: 'KÉO ĐƠN', nearPrice: 10000, farPrice: 25000, note: 'Gần 10.000đ / Xa 25.000đ' },
            { id: 'r17_1', groupNo: 17, category: 'TOA ĐỒ ĐIỆN', variant: 'TÙY THEO GIÁ TRỊ ĐƠN XA GẦN', nearPrice: 10000, farPrice: 50000, note: 'Gần 10.000đ / Xa 50.000đ' },
            { id: 'r18_1', groupNo: 18, category: 'TỦ THẦN TÀI', variant: 'GIAO TỦ THẦN TÀI', nearPrice: 10000, farPrice: 10000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r19_1', groupNo: 19, category: 'BÀN TRANG ĐIỂM', variant: 'GIAO & LẮP BÀN TRANG ĐIỂM', nearPrice: 20000, farPrice: 20000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r20_1', groupNo: 20, category: 'BÀN HỌC SINH', variant: 'GIAO & LẮP BÀN HỌC SINH', nearPrice: 20000, farPrice: 20000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r21_1', groupNo: 21, category: 'BÀN LÀM VIỆC', variant: 'GIAO & LẮP BÀN LÀM VIỆC', nearPrice: 20000, farPrice: 20000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r22_1', groupNo: 22, category: 'SALON', variant: 'ĐƠN GIẢN', nearPrice: 50000, farPrice: 100000, note: 'Gần 50.000đ / Xa 100.000đ' },
            { id: 'r22_2', groupNo: 22, category: 'SALON', variant: 'VIP', nearPrice: 200000, farPrice: 200000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r23_1', groupNo: 23, category: 'TỦ ÁO', variant: 'ĐƠN GIẢN', nearPrice: 50000, farPrice: 100000, note: 'Gần 50.000đ / Xa 100.000đ' },
            { id: 'r23_2', groupNo: 23, category: 'TỦ ÁO', variant: 'VIP', nearPrice: 200000, farPrice: 200000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r24_1', groupNo: 24, category: 'KỆ TIVI', variant: 'ĐƠN GIẢN', nearPrice: 50000, farPrice: 100000, note: 'Gần 50.000đ / Xa 100.000đ' },
            { id: 'r24_2', groupNo: 24, category: 'KỆ TIVI', variant: 'VIP', nearPrice: 200000, farPrice: 200000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r25_1', groupNo: 25, category: 'GIƯỜNG GỖ', variant: 'ĐƠN GIẢN', nearPrice: 50000, farPrice: 50000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r25_2', groupNo: 25, category: 'GIƯỜNG GỖ', variant: 'VIP', nearPrice: 100000, farPrice: 100000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r26_1', groupNo: 26, category: 'GIƯỜNG SẮT', variant: 'GIAO & LẮP GIƯỜNG SẮT', nearPrice: 20000, farPrice: 20000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r27_1', groupNo: 27, category: 'TỦ NHỰA KÉO', variant: '60-70CM', nearPrice: 20000, farPrice: 20000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r27_2', groupNo: 27, category: 'TỦ NHỰA KÉO', variant: '90CM TRỞ LÊN', nearPrice: 30000, farPrice: 30000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r28_1', groupNo: 28, category: 'KHUNG VÕNG', variant: 'ĐƠN GIẢN', nearPrice: 20000, farPrice: 20000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r28_2', groupNo: 28, category: 'KHUNG VÕNG', variant: 'VIP', nearPrice: 50000, farPrice: 50000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r29_1', groupNo: 29, category: 'KÉT SẮT (- HƯỚNG DẪN SỬ DỤNG & HỖ TRỢ KHÁCH HÀNG)', variant: 'KÉT MINI -10CM', nearPrice: 10000, farPrice: 10000, note: 'HDSD & hỗ trợ KH' },
            { id: 'r29_2', groupNo: 29, category: 'KÉT SẮT (- HƯỚNG DẪN SỬ DỤNG & HỖ TRỢ KHÁCH HÀNG)', variant: 'KÉT 40CM - 60CM', nearPrice: 50000, farPrice: 50000, note: 'HDSD & hỗ trợ KH' },
            { id: 'r29_3', groupNo: 29, category: 'KÉT SẮT (- HƯỚNG DẪN SỬ DỤNG & HỖ TRỢ KHÁCH HÀNG)', variant: 'KÉT 70CM - 80CM', nearPrice: 100000, farPrice: 100000, note: 'HDSD & hỗ trợ KH' },
            { id: 'r29_4', groupNo: 29, category: 'KÉT SẮT (- HƯỚNG DẪN SỬ DỤNG & HỖ TRỢ KHÁCH HÀNG)', variant: 'KÉT 100CM - 120CM', nearPrice: 200000, farPrice: 200000, note: 'HDSD & hỗ trợ KH' },
            { id: 'r30_1', groupNo: 30, category: 'BỒN NƯỚC', variant: '300 - 700 LÍT', nearPrice: 20000, farPrice: 20000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r30_2', groupNo: 30, category: 'BỒN NƯỚC', variant: '1000 LÍT', nearPrice: 30000, farPrice: 30000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r30_3', groupNo: 30, category: 'BỒN NƯỚC', variant: '2000 - 3000 LÍT', nearPrice: 50000, farPrice: 50000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r30_4', groupNo: 30, category: 'BỒN NƯỚC', variant: '4000 LÍT', nearPrice: 100000, farPrice: 100000, note: 'Đường khó x2 (có ảnh báo về)' },
            { id: 'r31_1', groupNo: 31, category: 'CÁC CA HỖ TRỢ BẢO HÀNH CHO KHÁCH', variant: 'TÙY SẢN PHẨM QUÃNG ĐƯỜNG', nearPrice: 20000, farPrice: 50000, note: 'Gần 20.000đ / Xa 50.000đ' },
            { id: 'r31_2', groupNo: 31, category: 'CÁC CA HỖ TRỢ BẢO HÀNH CHO KHÁCH', variant: 'SẢN PHẨM CÓ GIÁ TRỊ CAO TỪ 20 TRIỆU TRỞ LÊN *CUỐC HOÀN THÀNH*', nearPrice: 100000, farPrice: 100000, note: '*CUỐC HOÀN THÀNH*' }
        ];

        // 2. DỮ LIỆU NHÂN VIÊN MẪU
        const DEFAULT_EMPLOYEES = [
            { id: 'emp_1', code: 'NV01', name: 'Trần Minh Tâm', role: 'Tổ trưởng Giao nhận & Lắp đặt', phone: '0918 234 567', baseSalary: 7500000, stdDays: 30 },
            { id: 'emp_2', code: 'NV02', name: 'Lê Hoàng Nam', role: 'Kỹ thuật lắp đặt & Giao hàng', phone: '0939 876 543', baseSalary: 7000000, stdDays: 30 },
            { id: 'emp_3', code: 'NV03', name: 'Nguyễn Văn Hùng', role: 'Nhân viên giao hàng Nội thất', phone: '0907 112 233', baseSalary: 6500000, stdDays: 30 }
        ];

        // 3. STATE MANAGEMENT (HỖ TRỢ TỪNG KỲ LƯƠNG YYYY-MM)
        let appState = {
            month: new Date().toISOString().slice(0, 7),
            employees: [],
            monthlyRecords: {}, // { "2026-12": { "emp_1": { baseSalary, stdDays, actualDays, bonus, deduction } } }
            rates: [],
            deliveryLogs: []
        };

        function getEmpMonthlyRecord(emp, month = appState.month) {
            if (!appState.monthlyRecords[month]) {
                appState.monthlyRecords[month] = {};
            }
            if (!appState.monthlyRecords[month][emp.id]) {
                appState.monthlyRecords[month][emp.id] = {
                    baseSalary: parseFloat(emp.baseSalary) || 0,
                    stdDays: parseFloat(emp.stdDays) > 0 ? parseFloat(emp.stdDays) : DEFAULT_STD_DAYS,
                    actualDays: parseFloat(emp.stdDays) > 0 ? parseFloat(emp.stdDays) : DEFAULT_STD_DAYS,
                    bonus: 0,
                    deduction: 0
                };
            }
            return appState.monthlyRecords[month][emp.id];
        }

        function loadState() {
            const raw = localStorage.getItem(STORAGE_KEY) || localStorage.getItem('buildmoney4abel_payroll_v3');
            if (raw) {
                try {
                    const parsed = JSON.parse(raw);
                    appState = {
                        month: parsed.month || new Date().toISOString().slice(0, 7),
                        employees: Array.isArray(parsed.employees) ? parsed.employees : JSON.parse(JSON.stringify(DEFAULT_EMPLOYEES)),
                        monthlyRecords: parsed.monthlyRecords && typeof parsed.monthlyRecords === 'object' ? parsed.monthlyRecords : {},
                        rates: Array.isArray(parsed.rates) && parsed.rates.length ? parsed.rates : JSON.parse(JSON.stringify(DEFAULT_RATES)),
                        deliveryLogs: Array.isArray(parsed.deliveryLogs) ? parsed.deliveryLogs : []
                    };
                    // Migrate old v3 flat fields if monthlyRecords was empty
                    appState.employees.forEach(emp => {
                        const rec = getEmpMonthlyRecord(emp, appState.month);
                        if (emp.actualDays !== undefined && parsed.monthlyRecords === undefined) {
                            rec.baseSalary = parseFloat(emp.baseSalary) || 0;
                            rec.stdDays = parseFloat(emp.stdDays) || 30;
                            rec.actualDays = parseFloat(emp.actualDays) ?? 30;
                            rec.bonus = parseFloat(emp.bonus) || 0;
                            rec.deduction = parseFloat(emp.deduction) || 0;
                        }
                    });
                    return;
                } catch (e) {}
            }
            initDefaultState(false);
        }

        function initDefaultState(shouldRender = true) {
            const currentMonth = new Date().toISOString().slice(0, 7);
            const todayStr = new Date().toISOString().slice(0, 10);
            appState = {
                month: currentMonth,
                employees: JSON.parse(JSON.stringify(DEFAULT_EMPLOYEES)),
                monthlyRecords: {
                    [currentMonth]: {
                        emp_1: { baseSalary: 7500000, stdDays: 30, actualDays: 30, bonus: 200000, deduction: 1000000 },
                        emp_2: { baseSalary: 7000000, stdDays: 30, actualDays: 29, bonus: 0, deduction: 500000 },
                        emp_3: { baseSalary: 6500000, stdDays: 30, actualDays: 30, bonus: 150000, deduction: 0 }
                    }
                },
                rates: JSON.parse(JSON.stringify(DEFAULT_RATES)),
                deliveryLogs: [
                    {
                        id: 'log_init_1',
                        month: currentMonth,
                        empId: 'emp_1',
                        empNameSnapshot: 'Trần Minh Tâm',
                        date: todayStr,
                        rateId: 'r1_3',
                        routeType: 'NEAR',
                        qty: 1,
                        isHardRoad: true,
                        unitPrice: 50000,
                        total: 100000,
                        note: 'Giao tủ lạnh Side by side - có ảnh đường khó'
                    },
                    {
                        id: 'log_init_2',
                        month: currentMonth,
                        empId: 'emp_2',
                        empNameSnapshot: 'Lê Hoàng Nam',
                        date: todayStr,
                        rateId: 'r3_2',
                        routeType: 'NEAR',
                        qty: 1,
                        isHardRoad: false,
                        unitPrice: 100000,
                        total: 100000,
                        note: 'Lắp Tivi 65 -> 100 có Pass'
                    },
                    {
                        id: 'log_init_3',
                        month: currentMonth,
                        empId: 'emp_3',
                        empNameSnapshot: 'Nguyễn Văn Hùng',
                        date: todayStr,
                        rateId: 'r22_1',
                        routeType: 'FAR',
                        qty: 1,
                        isHardRoad: false,
                        unitPrice: 100000,
                        total: 100000,
                        note: 'Giao Salon đơn giản tuyến xa'
                    }
                ]
            };
            saveState(shouldRender);
            suggestNextEmpCode();
        }

        function saveState(shouldRender = true, silent = false) {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
                updateAutoSaveIndicator();
            } catch (e) {
                showToast('Bộ nhớ trình duyệt đầy, vui lòng sao lưu dữ liệu!', 'error');
            }
            if (shouldRender) {
                renderAll();
            }
        }

        function updateAutoSaveIndicator() {
            const badge = document.getElementById('autoSaveBadge');
            const text = document.getElementById('autoSaveText');
            if (!badge || !text) return;
            const now = new Date();
            const hh = String(now.getHours()).padStart(2, '0');
            const mm = String(now.getMinutes()).padStart(2, '0');
            const ss = String(now.getSeconds()).padStart(2, '0');
            text.textContent = `Đã tự động lưu ${hh}:${mm}:${ss}`;
            badge.classList.add('saving');
            clearTimeout(autoSaveTimer);
            autoSaveTimer = setTimeout(() => badge.classList.remove('saving'), 500);
        }

        // Save immediately before page hide / close
        window.addEventListener('beforeunload', () => saveState(false, true));
        document.addEventListener('visibilitychange', () => {
            if (document.visibilityState === 'hidden') saveState(false, true);
        });

        // 4. HELPERS
        function formatVND(val) {
            return new Intl.NumberFormat('vi-VN').format(Math.round(val || 0)) + ' ₫';
        }

        function formatNum(val) {
            return new Intl.NumberFormat('vi-VN').format(Math.round(val || 0));
        }

        function escapeHtml(str) {
            return String(str || '')
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;');
        }

        function showToast(msg, type = 'success') {
            const box = document.getElementById('toastContainer');
            const el = document.createElement('div');
            el.className = 'toast-item' + (type === 'error' ? ' error' : '');
            el.textContent = msg;
            box.appendChild(el);
            setTimeout(() => {
                el.style.opacity = '0';
                el.style.transition = 'opacity 0.25s';
                setTimeout(() => el.remove(), 260);
            }, 2600);
        }

        function openModal(id) { document.getElementById(id).classList.remove('hidden'); }
        function closeModal(id) { document.getElementById(id).classList.add('hidden'); }

        // 5. TAB NAVIGATION (SYNC DESKTOP & MOBILE BOTTOM NAV)
        function switchTab(tabName) {
            document.querySelectorAll('.tab-section').forEach(s => s.classList.add('hidden'));
            document.getElementById('tab-' + tabName).classList.remove('hidden');

            document.querySelectorAll('.d-tab-btn').forEach(b => b.classList.remove('active'));
            const dBtn = document.getElementById('dTab-' + tabName);
            if (dBtn) dBtn.classList.add('active');

            document.querySelectorAll('.m-nav-btn').forEach(b => b.classList.remove('active'));
            const mBtn = document.getElementById('mNav-' + tabName);
            if (mBtn) mBtn.classList.add('active');
        }

        // 6. CALCULATIONS
        function getMonthLogs(month = appState.month) {
            return appState.deliveryLogs.filter(l => l.month === month);
        }

        function calculateEmployeeSalary(emp, month = appState.month) {
            const rec = getEmpMonthlyRecord(emp, month);
            const stdDays = parseFloat(rec.stdDays) > 0 ? parseFloat(rec.stdDays) : DEFAULT_STD_DAYS;
            const actualDays = parseFloat(rec.actualDays) || 0;
            const baseSalary = parseFloat(rec.baseSalary) || 0;
            const bonus = parseFloat(rec.bonus) || 0;
            const deduction = parseFloat(rec.deduction) || 0;

            const actualBaseSalary = Math.round((baseSalary / stdDays) * actualDays);
            const empLogs = getMonthLogs(month).filter(l => l.empId === emp.id);
            const totalAllowance = empLogs.reduce((s, l) => s + (parseFloat(l.total) || 0), 0);
            const tripCount = empLogs.length;
            const productQty = empLogs.reduce((s, l) => s + (parseInt(l.qty, 10) || 0), 0);
            const netSalary = actualBaseSalary + totalAllowance + bonus - deduction;

            return {
                rec,
                stdDays,
                actualDays,
                baseSalary,
                bonus,
                deduction,
                actualBaseSalary,
                totalAllowance,
                tripCount,
                productQty,
                netSalary,
                logs: empLogs
            };
        }

        // 7. RENDER ALL
        function renderAll() {
            document.getElementById('payrollMonth').value = appState.month;
            document.getElementById('payrollMonthTitle').textContent = `(${appState.month})`;
            renderKPIs();
            renderPayroll();
            renderDeliveryEmpChecklist();
            populateFilterEmpSelect();
            filterRateDropdown();
            renderDeliveryLogs();
            renderEmployeeManagement();
            renderRateCatalog();
        }

        function renderKPIs() {
            let sumNet = 0, sumBase = 0, sumAllowance = 0, sumDeduction = 0, sumTrips = 0;
            appState.employees.forEach(emp => {
                const c = calculateEmployeeSalary(emp);
                sumNet += c.netSalary;
                sumBase += c.actualBaseSalary;
                sumAllowance += c.totalAllowance;
                sumDeduction += c.deduction;
                sumTrips += c.tripCount;
            });

            const monthLogsCount = getMonthLogs().length;
            document.getElementById('kpiTotalNet').textContent = formatVND(sumNet);
            document.getElementById('kpiTotalBase').textContent = formatVND(sumBase);
            document.getElementById('kpiTotalAllowance').textContent = formatVND(sumAllowance);
            document.getElementById('kpiTotalDeduction').textContent = formatVND(sumDeduction);
            document.getElementById('kpiTotalTrips').textContent = `${sumTrips} cuốc trong kỳ`;
            document.getElementById('kpiEmpCount').textContent = `${appState.employees.length} nhân viên`;

            document.getElementById('dBadgeLog').textContent = monthLogsCount;
            document.getElementById('mBadgeLog').textContent = monthLogsCount;
            document.getElementById('dBadgeEmp').textContent = appState.employees.length;
            document.getElementById('mBadgeEmp').textContent = appState.employees.length;
        }

        // Inline update in payroll (instant auto-save without losing input focus)
        function handlePayrollInlineInput(empId, field, rawVal, triggerFullRender = false) {
            const emp = appState.employees.find(e => e.id === empId);
            if (!emp) return;
            const rec = getEmpMonthlyRecord(emp);
            const num = parseFloat(rawVal);

            if (field === 'stdDays') {
                rec.stdDays = num > 0 ? num : DEFAULT_STD_DAYS;
                emp.stdDays = rec.stdDays;
            } else {
                rec[field] = isNaN(num) ? 0 : num;
                if (field === 'baseSalary') emp.baseSalary = rec.baseSalary;
            }

            saveState(triggerFullRender);

            if (!triggerFullRender) {
                const calc = calculateEmployeeSalary(emp);
                const dBaseEl = document.getElementById(`d-base-${emp.id}`);
                const dNetEl = document.getElementById(`d-net-${emp.id}`);
                const mBaseEl = document.getElementById(`m-base-${emp.id}`);
                const mNetEl = document.getElementById(`m-net-${emp.id}`);
                if (dBaseEl) dBaseEl.textContent = formatNum(calc.actualBaseSalary);
                if (dNetEl) dNetEl.textContent = formatVND(calc.netSalary);
                if (mBaseEl) mBaseEl.textContent = formatVND(calc.actualBaseSalary);
                if (mNetEl) mNetEl.textContent = formatVND(calc.netSalary);
                renderKPIs();
                updatePayrollDesktopFooter();
            }
        }

        function updatePayrollDesktopFooter() {
            const tfoot = document.getElementById('payrollDesktopFoot');
            if (!tfoot || appState.employees.length === 0) return;
            let totBase = 0, totActualBase = 0, totAllow = 0, totBonus = 0, totDed = 0, totNet = 0;
            appState.employees.forEach(emp => {
                const c = calculateEmployeeSalary(emp);
                totBase += c.baseSalary;
                totActualBase += c.actualBaseSalary;
                totAllow += c.totalAllowance;
                totBonus += c.bonus;
                totDed += c.deduction;
                totNet += c.netSalary;
            });
            tfoot.innerHTML = `
                <tr>
                    <td>TỔNG CỘNG (${appState.employees.length} NV)</td>
                    <td style="text-align: right; color: var(--text-muted);">${formatNum(totBase)}</td>
                    <td colspan="2" style="text-align: center; color: #94a3b8;">—</td>
                    <td style="text-align: right;">${formatNum(totActualBase)}</td>
                    <td style="text-align: right; color: var(--emerald);">${formatNum(totAllow)}</td>
                    <td style="text-align: right;">${formatNum(totBonus)}</td>
                    <td style="text-align: right; color: var(--rose);">${formatNum(totDed)}</td>
                    <td style="text-align: right; background: #dbeafe; color: var(--primary-dark); font-size: 0.95rem;">${formatVND(totNet)}</td>
                    <td></td>
                </tr>
            `;
        }

        function renderPayroll() {
            const tbody = document.getElementById('payrollDesktopBody');
            const mWrap = document.getElementById('payrollMobileCards');
            tbody.innerHTML = '';
            mWrap.innerHTML = '';

            if (appState.employees.length === 0) {
                const emptyHtml = `<div style="padding: 28px; text-align: center; color: var(--text-muted);">Chưa có nhân viên nào. Bấm <strong>+ Thêm Nhân Viên</strong> để bắt đầu.</div>`;
                tbody.innerHTML = `<tr><td colspan="10">${emptyHtml}</td></tr>`;
                document.getElementById('payrollDesktopFoot').innerHTML = '';
                mWrap.innerHTML = emptyHtml;
                return;
            }

            appState.employees.forEach(emp => {
                const c = calculateEmployeeSalary(emp);

                // Desktop Row
                const tr = document.createElement('tr');
                tr.innerHTML = `
                    <td>
                        <div><span class="tag tag-slate">${escapeHtml(emp.code)}</span> <strong>${escapeHtml(emp.name)}</strong></div>
                        <div style="font-size: 0.72rem; color: var(--text-muted); margin-top: 2px;">${escapeHtml(emp.role || 'Nhân viên')}</div>
                    </td>
                    <td style="text-align: right;">
                        <input type="number" inputmode="numeric" step="50000" min="0" value="${c.baseSalary}"
                            oninput="handlePayrollInlineInput('${emp.id}', 'baseSalary', this.value, false)"
                            onchange="handlePayrollInlineInput('${emp.id}', 'baseSalary', this.value, true)"
                            class="input-inline" style="width: 112px; text-align: right;">
                    </td>
                    <td style="text-align: center;">
                        <input type="number" inputmode="decimal" step="0.5" min="1" max="31" value="${c.stdDays}"
                            oninput="handlePayrollInlineInput('${emp.id}', 'stdDays', this.value, false)"
                            onchange="handlePayrollInlineInput('${emp.id}', 'stdDays', this.value, true)"
                            class="input-inline" style="width: 58px; text-align: center;">
                    </td>
                    <td style="text-align: center;">
                        <input type="number" inputmode="decimal" step="0.5" min="0" max="31" value="${c.actualDays}"
                            oninput="handlePayrollInlineInput('${emp.id}', 'actualDays', this.value, false)"
                            onchange="handlePayrollInlineInput('${emp.id}', 'actualDays', this.value, true)"
                            class="input-inline" style="width: 62px; text-align: center; border-color: #93c5fd; background: var(--primary-light); color: var(--primary-dark);">
                    </td>
                    <td id="d-base-${emp.id}" style="text-align: right; font-weight: 700;">${formatNum(c.actualBaseSalary)}</td>
                    <td style="text-align: right;">
                        <button type="button" onclick="viewEmployeeLogs('${emp.id}')" style="background: none; border: none; cursor: pointer; text-align: right; padding: 0;">
                            <div style="font-weight: 800; color: var(--emerald);">${formatNum(c.totalAllowance)}</div>
                            <div style="font-size: 0.7rem; color: var(--text-muted);">${c.tripCount} chuyến (${c.productQty} SP)</div>
                        </button>
                    </td>
                    <td style="text-align: right;">
                        <input type="number" inputmode="numeric" step="10000" min="0" value="${c.bonus}"
                            oninput="handlePayrollInlineInput('${emp.id}', 'bonus', this.value, false)"
                            onchange="handlePayrollInlineInput('${emp.id}', 'bonus', this.value, true)"
                            class="input-inline" style="width: 96px; text-align: right;">
                    </td>
                    <td style="text-align: right;">
                        <input type="number" inputmode="numeric" step="10000" min="0" value="${c.deduction}"
                            oninput="handlePayrollInlineInput('${emp.id}', 'deduction', this.value, false)"
                            onchange="handlePayrollInlineInput('${emp.id}', 'deduction', this.value, true)"
                            class="input-inline" style="width: 96px; text-align: right; border-color: #fecdd3; background: var(--rose-light); color: var(--rose);">
                    </td>
                    <td id="d-net-${emp.id}" style="text-align: right; background: var(--primary-light); font-weight: 800; color: var(--primary); font-size: 0.95rem;">
                        ${formatVND(c.netSalary)}
                    </td>
                    <td style="text-align: center; white-space: nowrap;">
                        <button type="button" onclick="openPayslipModal('${emp.id}')" class="btn btn-sm btn-primary">Phiếu lương</button>
                    </td>
                `;
                tbody.appendChild(tr);

                // Mobile Card
                const card = document.createElement('div');
                card.className = 'm-card';
                card.innerHTML = `
                    <div class="m-card-head">
                        <div>
                            <div style="display: flex; align-items: center; gap: 6px;">
                                <span class="tag tag-blue">${escapeHtml(emp.code)}</span>
                                <strong style="font-size: 0.96rem;">${escapeHtml(emp.name)}</strong>
                            </div>
                            <div style="font-size: 0.75rem; color: var(--text-muted); margin-top: 2px;">${escapeHtml(emp.role || 'Nhân viên')}</div>
                        </div>
                        <button type="button" onclick="openPayslipModal('${emp.id}')" class="btn btn-sm btn-primary">Phiếu lương</button>
                    </div>

                    <div class="grid-3" style="margin-bottom: 10px;">
                        <div>
                            <label class="form-label" style="font-size: 0.68rem;">Lương cứng</label>
                            <input type="number" inputmode="numeric" step="50000" min="0" value="${c.baseSalary}"
                                oninput="handlePayrollInlineInput('${emp.id}', 'baseSalary', this.value, false)"
                                onchange="handlePayrollInlineInput('${emp.id}', 'baseSalary', this.value, true)"
                                class="input-inline" style="width: 100%; text-align: right;">
                        </div>
                        <div>
                            <label class="form-label" style="font-size: 0.68rem;">Công chuẩn</label>
                            <input type="number" inputmode="decimal" step="0.5" min="1" max="31" value="${c.stdDays}"
                                oninput="handlePayrollInlineInput('${emp.id}', 'stdDays', this.value, false)"
                                onchange="handlePayrollInlineInput('${emp.id}', 'stdDays', this.value, true)"
                                class="input-inline" style="width: 100%; text-align: center;">
                        </div>
                        <div>
                            <label class="form-label" style="font-size: 0.68rem; color: var(--primary);">Công thực tế</label>
                            <input type="number" inputmode="decimal" step="0.5" min="0" max="31" value="${c.actualDays}"
                                oninput="handlePayrollInlineInput('${emp.id}', 'actualDays', this.value, false)"
                                onchange="handlePayrollInlineInput('${emp.id}', 'actualDays', this.value, true)"
                                class="input-inline" style="width: 100%; text-align: center; border-color: #93c5fd; background: var(--primary-light); color: var(--primary-dark);">
                        </div>
                    </div>

                    <div class="grid-2" style="margin-bottom: 10px;">
                        <div>
                            <label class="form-label" style="font-size: 0.68rem;">Thưởng / OT (+)</label>
                            <input type="number" inputmode="numeric" step="10000" min="0" value="${c.bonus}"
                                oninput="handlePayrollInlineInput('${emp.id}', 'bonus', this.value, false)"
                                onchange="handlePayrollInlineInput('${emp.id}', 'bonus', this.value, true)"
                                class="input-inline" style="width: 100%; text-align: right;">
                        </div>
                        <div>
                            <label class="form-label" style="font-size: 0.68rem; color: var(--rose);">Tạm ứng / Trừ (-)</label>
                            <input type="number" inputmode="numeric" step="10000" min="0" value="${c.deduction}"
                                oninput="handlePayrollInlineInput('${emp.id}', 'deduction', this.value, false)"
                                onchange="handlePayrollInlineInput('${emp.id}', 'deduction', this.value, true)"
                                class="input-inline" style="width: 100%; text-align: right; border-color: #fecdd3; background: var(--rose-light); color: var(--rose);">
                        </div>
                    </div>

                    <div style="display: flex; justify-content: space-between; font-size: 0.78rem; color: var(--text-muted); padding-top: 6px; border-top: 1px solid #f1f5f9;">
                        <span>Lương công: <strong id="m-base-${emp.id}" style="color: var(--text);">${formatVND(c.actualBaseSalary)}</strong></span>
                        <button type="button" onclick="viewEmployeeLogs('${emp.id}')" style="background: none; border: none; padding: 0; color: var(--emerald); font-weight: 800; font-size: 0.78rem; cursor: pointer;">
                            Phụ cấp: +${formatVND(c.totalAllowance)} (${c.tripCount} chuyến)
                        </button>
                    </div>

                    <div class="m-net-box">
                        <span style="font-size: 0.76rem; font-weight: 800; color: var(--primary-dark); text-transform: uppercase;">Thực lĩnh</span>
                        <span id="m-net-${emp.id}" style="font-size: 1.1rem; font-weight: 800; color: var(--primary);">${formatVND(c.netSalary)}</span>
                    </div>
                `;
                mWrap.appendChild(card);
            });

            updatePayrollDesktopFooter();
        }

        function resetAllStandardDaysTo30() {
            if (!appState.employees.length) return;
            appState.employees.forEach(emp => {
                emp.stdDays = DEFAULT_STD_DAYS;
                const rec = getEmpMonthlyRecord(emp);
                rec.stdDays = DEFAULT_STD_DAYS;
            });
            saveState();
            showToast('Đã đặt công chuẩn 30 ngày cho tất cả nhân viên');
        }

        // 8. EMPLOYEE MANAGEMENT
        function suggestNextEmpCode() {
            const inp = document.getElementById('qEmpCode');
            if (!inp) return;
            const nums = appState.employees.map(e => parseInt((e.code || '').replace(/\D/g, ''), 10)).filter(n => !isNaN(n));
            const next = (nums.length ? Math.max(...nums) : appState.employees.length) + 1;
            inp.value = 'NV' + String(next).padStart(2, '0');
        }

        function handleQuickAddEmployee(e) {
            e.preventDefault();
            const code = (document.getElementById('qEmpCode').value.trim() || '').toUpperCase();
            const name = document.getElementById('qEmpName').value.trim();
            const role = document.getElementById('qEmpRole').value.trim() || 'Nhân viên giao hàng';
            const baseSalary = parseFloat(document.getElementById('qEmpBaseSalary').value) || 0;
            const stdDays = parseFloat(document.getElementById('qEmpStdDays').value) || DEFAULT_STD_DAYS;
            const phone = document.getElementById('qEmpPhone').value.trim();

            if (!name) return;
            const newEmp = {
                id: 'emp_' + Date.now(),
                code: code || ('NV' + String(appState.employees.length + 1).padStart(2, '0')),
                name,
                role,
                phone,
                baseSalary,
                stdDays
            };
            appState.employees.push(newEmp);
            getEmpMonthlyRecord(newEmp);

            document.getElementById('quickEmployeeForm').reset();
            document.getElementById('qEmpStdDays').value = DEFAULT_STD_DAYS;
            document.getElementById('qEmpBaseSalary').value = 7000000;
            suggestNextEmpCode();
            saveState();
            showToast(`Đã thêm nhân viên ${name}`);
        }

        function renderEmployeeManagement() {
            const tbody = document.getElementById('empDesktopBody');
            const mWrap = document.getElementById('empMobileCards');
            const kw = (document.getElementById('empSearchInput')?.value || '').toLowerCase().trim();
            document.getElementById('empListTotalLabel').textContent = appState.employees.length;

            const filtered = appState.employees.filter(emp =>
                (emp.code || '').toLowerCase().includes(kw) ||
                (emp.name || '').toLowerCase().includes(kw) ||
                (emp.role || '').toLowerCase().includes(kw) ||
                (emp.phone || '').toLowerCase().includes(kw)
            );

            tbody.innerHTML = '';
            mWrap.innerHTML = '';

            if (filtered.length === 0) {
                const empty = `<div style="padding: 24px; text-align: center; color: var(--text-muted);">Không tìm thấy nhân viên phù hợp.</div>`;
                tbody.innerHTML = `<tr><td colspan="6">${empty}</td></tr>`;
                mWrap.innerHTML = empty;
                return;
            }

            filtered.forEach(emp => {
                const rec = getEmpMonthlyRecord(emp);
                const tripCount = appState.deliveryLogs.filter(l => l.empId === emp.id).length;

                const tr = document.createElement('tr');
                tr.innerHTML = `
                    <td><span class="tag tag-blue">${escapeHtml(emp.code)}</span></td>
                    <td>
                        <strong>${escapeHtml(emp.name)}</strong>
                        <div style="font-size: 0.72rem; color: var(--text-muted);">${escapeHtml(emp.phone || 'Chưa có SĐT')} • ${tripCount} chuyến đã chấm</div>
                    </td>
                    <td>${escapeHtml(emp.role || 'Nhân viên')}</td>
                    <td style="text-align: right; font-weight: 800; color: var(--primary);">${formatVND(rec.baseSalary)}</td>
                    <td style="text-align: center; font-weight: 700;">${rec.stdDays} ngày</td>
                    <td style="text-align: center; white-space: nowrap;">
                        <button type="button" onclick="openEmployeeModal('${emp.id}')" class="btn btn-sm btn-outline">Sửa</button>
                        <button type="button" onclick="confirmDeleteEmployee('${emp.id}')" class="btn btn-sm btn-rose">Xóa</button>
                    </td>
                `;
                tbody.appendChild(tr);

                const card = document.createElement('div');
                card.className = 'm-card';
                card.innerHTML = `
                    <div class="m-card-head">
                        <div>
                            <span class="tag tag-blue">${escapeHtml(emp.code)}</span>
                            <strong style="margin-left: 4px;">${escapeHtml(emp.name)}</strong>
                            <div style="font-size: 0.75rem; color: var(--text-muted); margin-top: 2px;">${escapeHtml(emp.role || 'Nhân viên')} ${emp.phone ? '• ' + escapeHtml(emp.phone) : ''}</div>
                        </div>
                        <div style="display: flex; gap: 6px;">
                            <button type="button" onclick="openEmployeeModal('${emp.id}')" class="btn btn-sm btn-outline">Sửa</button>
                            <button type="button" onclick="confirmDeleteEmployee('${emp.id}')" class="btn btn-sm btn-rose">Xóa</button>
                        </div>
                    </div>
                    <div style="display: flex; justify-content: space-between; font-size: 0.8rem;">
                        <span>Lương cứng: <strong style="color: var(--primary);">${formatVND(rec.baseSalary)}</strong></span>
                        <span>Công chuẩn: <strong>${rec.stdDays} ngày</strong></span>
                    </div>
                `;
                mWrap.appendChild(card);
            });
        }

        function openEmployeeModal(empId = null) {
            document.getElementById('employeeForm').reset();
            if (empId) {
                const emp = appState.employees.find(e => e.id === empId);
                if (!emp) return;
                const rec = getEmpMonthlyRecord(emp);
                document.getElementById('empModalTitle').textContent = 'Cập Nhật Nhân Viên';
                document.getElementById('empId').value = emp.id;
                document.getElementById('empCode').value = emp.code || '';
                document.getElementById('empName').value = emp.name;
                document.getElementById('empRole').value = emp.role || '';
                document.getElementById('empPhone').value = emp.phone || '';
                document.getElementById('empBaseSalary').value = rec.baseSalary;
                document.getElementById('empStdDays').value = rec.stdDays;
                document.getElementById('empActualDays').value = rec.actualDays;
            } else {
                const nums = appState.employees.map(e => parseInt((e.code || '').replace(/\D/g, ''), 10)).filter(n => !isNaN(n));
                const next = (nums.length ? Math.max(...nums) : appState.employees.length) + 1;
                document.getElementById('empModalTitle').textContent = 'Thêm Nhân Viên Mới';
                document.getElementById('empId').value = '';
                document.getElementById('empCode').value = 'NV' + String(next).padStart(2, '0');
                document.getElementById('empBaseSalary').value = 7000000;
                document.getElementById('empStdDays').value = DEFAULT_STD_DAYS;
                document.getElementById('empActualDays').value = DEFAULT_STD_DAYS;
            }
            openModal('employeeModal');
        }

        function handleSaveEmployee(e) {
            e.preventDefault();
            const id = document.getElementById('empId').value;
            const code = (document.getElementById('empCode').value.trim() || 'NV').toUpperCase();
            const name = document.getElementById('empName').value.trim();
            const role = document.getElementById('empRole').value.trim();
            const phone = document.getElementById('empPhone').value.trim();
            const baseSalary = parseFloat(document.getElementById('empBaseSalary').value) || 0;
            const stdDays = parseFloat(document.getElementById('empStdDays').value) || DEFAULT_STD_DAYS;
            const actualDays = parseFloat(document.getElementById('empActualDays').value) ?? DEFAULT_STD_DAYS;

            if (id) {
                const emp = appState.employees.find(item => item.id === id);
                if (emp) {
                    emp.code = code;
                    emp.name = name;
                    emp.role = role;
                    emp.phone = phone;
                    emp.baseSalary = baseSalary;
                    emp.stdDays = stdDays;
                    const rec = getEmpMonthlyRecord(emp);
                    rec.baseSalary = baseSalary;
                    rec.stdDays = stdDays;
                    rec.actualDays = actualDays;
                    showToast(`Đã cập nhật nhân viên ${name}`);
                }
            } else {
                const newEmp = { id: 'emp_' + Date.now(), code, name, role, phone, baseSalary, stdDays };
                appState.employees.push(newEmp);
                const rec = getEmpMonthlyRecord(newEmp);
                rec.baseSalary = baseSalary;
                rec.stdDays = stdDays;
                rec.actualDays = actualDays;
                showToast(`Đã thêm nhân viên ${name}`);
            }

            closeModal('employeeModal');
            saveState();
            suggestNextEmpCode();
        }

        function confirmDeleteEmployee(empId) {
            const emp = appState.employees.find(e => e.id === empId);
            if (!emp) return;
            const linked = appState.deliveryLogs.filter(l => l.empId === empId);
            const extraBox = document.getElementById('confirmExtraBox');
            const cascade = document.getElementById('confirmCascadeLogs');
            cascade.checked = false;

            document.getElementById('confirmTitle').textContent = 'Xác Nhận Xóa Nhân Viên';
            if (linked.length > 0) {
                extraBox.classList.remove('hidden');
                document.getElementById('confirmMessage').innerHTML =
                    `Nhân viên <strong>${escapeHtml(emp.name)} (${escapeHtml(emp.code)})</strong> đang có <strong>${linked.length} chuyến giao hàng</strong>. Chọn tùy chọn bên dưới trước khi xóa:`;
            } else {
                extraBox.classList.add('hidden');
                document.getElementById('confirmMessage').innerHTML =
                    `Bạn có chắc chắn muốn xóa nhân viên <strong>${escapeHtml(emp.name)} (${escapeHtml(emp.code)})</strong> không?`;
            }

            document.getElementById('confirmActionBtn').onclick = () => {
                if (cascade.checked) {
                    appState.deliveryLogs = appState.deliveryLogs.filter(l => l.empId !== empId);
                } else {
                    appState.deliveryLogs.forEach(l => {
                        if (l.empId === empId && !l.empNameSnapshot) l.empNameSnapshot = emp.name;
                    });
                }
                appState.employees = appState.employees.filter(e => e.id !== empId);
                Object.keys(appState.monthlyRecords).forEach(m => {
                    if (appState.monthlyRecords[m]) delete appState.monthlyRecords[m][empId];
                });
                closeModal('confirmModal');
                saveState();
                suggestNextEmpCode();
                showToast(`Đã xóa nhân viên ${emp.name}`);
            };
            openModal('confirmModal');
        }

        // 9. DELIVERY LOGS (MULTI-EMPLOYEE SUPPORT)
        function renderDeliveryEmpChecklist(selectedIds = null) {
            const container = document.getElementById('logEmpChecklist');
            if (!container) return;

            const prevChecked = selectedIds || Array.from(container.querySelectorAll('input[type="checkbox"]:checked')).map(cb => cb.value);
            container.innerHTML = '';

            if (appState.employees.length === 0) {
                container.innerHTML = `<span style="font-size: 0.78rem; color: var(--text-muted);">Chưa có nhân viên. Vui lòng thêm nhân viên trước.</span>`;
                return;
            }

            appState.employees.forEach((emp, idx) => {
                const isChecked = prevChecked.length > 0 ? prevChecked.includes(emp.id) : idx === 0;
                const label = document.createElement('label');
                label.className = 'emp-check-pill' + (isChecked ? ' checked' : '');
                label.innerHTML = `
                    <input type="checkbox" value="${emp.id}" ${isChecked ? 'checked' : ''} onchange="onEmpChecklistChange(this)">
                    <span>${escapeHtml(emp.code)} - ${escapeHtml(emp.name)}</span>
                `;
                container.appendChild(label);
            });
            updateFormPreview();
        }

        function onEmpChecklistChange(cb) {
            const pill = cb.closest('.emp-check-pill');
            if (pill) pill.classList.toggle('checked', cb.checked);
            updateFormPreview();
        }

        function toggleSelectAllDeliveryEmps() {
            const cbs = Array.from(document.querySelectorAll('#logEmpChecklist input[type="checkbox"]'));
            if (!cbs.length) return;
            const allChecked = cbs.every(cb => cb.checked);
            cbs.forEach(cb => {
                cb.checked = !allChecked;
                const pill = cb.closest('.emp-check-pill');
                if (pill) pill.classList.toggle('checked', cb.checked);
            });
            updateFormPreview();
        }

        function getSelectedDeliveryEmpIds() {
            return Array.from(document.querySelectorAll('#logEmpChecklist input[type="checkbox"]:checked')).map(cb => cb.value);
        }

        function populateFilterEmpSelect() {
            const sel = document.getElementById('filterLogEmp');
            if (!sel) return;
            const cur = sel.value;
            sel.innerHTML = '<option value="ALL">Tất cả nhân viên</option>';
            appState.employees.forEach(emp => {
                const opt = document.createElement('option');
                opt.value = emp.id;
                opt.textContent = `${emp.code} - ${emp.name}`;
                sel.appendChild(opt);
            });
            if ([...sel.options].some(o => o.value === cur)) sel.value = cur;
        }

        function filterRateDropdown() {
            const kw = (document.getElementById('rateQuickSearch')?.value || '').toLowerCase().trim();
            const sel = document.getElementById('logRateId');
            const prev = sel.value;
            sel.innerHTML = '';

            const filtered = appState.rates
                .filter(r =>
                    r.category.toLowerCase().includes(kw) ||
                    r.variant.toLowerCase().includes(kw) ||
                    (r.note && r.note.toLowerCase().includes(kw)) ||
                    String(r.groupNo).includes(kw)
                )
                .sort((a, b) => a.groupNo - b.groupNo);

            if (!filtered.length) {
                const opt = document.createElement('option');
                opt.value = '';
                opt.textContent = '-- Không tìm thấy hạng mục --';
                sel.appendChild(opt);
            } else {
                filtered.forEach(r => {
                    const opt = document.createElement('option');
                    opt.value = r.id;
                    const priceText = r.nearPrice === r.farPrice
                        ? `${formatNum(r.nearPrice)}đ`
                        : `Gần: ${formatNum(r.nearPrice)}đ | Xa: ${formatNum(r.farPrice)}đ`;
                    opt.textContent = `[Nhóm ${r.groupNo}] ${r.category} — ${r.variant} (${priceText})`;
                    sel.appendChild(opt);
                });
                if (prev && filtered.some(r => r.id === prev)) sel.value = prev;
            }
            updateFormPreview();
        }

        function selectRouteType(type) {
            document.getElementById('routeNear').checked = type === 'NEAR';
            document.getElementById('routeFar').checked = type === 'FAR';
            document.getElementById('cardRouteNear').classList.toggle('selected', type === 'NEAR');
            document.getElementById('cardRouteFar').classList.toggle('selected', type === 'FAR');
            updateFormPreview();
        }

        function getSelectedRouteType() {
            return document.getElementById('routeFar')?.checked ? 'FAR' : 'NEAR';
        }

        function updateFormPreview() {
            const rateSelect = document.getElementById('logRateId');
            const qtyInput = document.getElementById('logQty');
            const hardRoadInput = document.getElementById('logHardRoad');
            const nearHint = document.getElementById('nearPriceHint');
            const farHint = document.getElementById('farPriceHint');
            const unitEl = document.getElementById('previewUnitPrice');
            const totalEl = document.getElementById('previewTotalPrice');
            const infoEl = document.getElementById('previewMultiplierInfo');

            if (!rateSelect || !qtyInput || !hardRoadInput || !nearHint || !farHint || !unitEl || !totalEl || !infoEl) {
                return;
            }

            const rateId = rateSelect.value;
            const qty = Math.max(1, parseInt(qtyInput.value, 10) || 1);
            const isHard = !!hardRoadInput.checked;
            const routeType = getSelectedRouteType();
            const selectedEmpIds = typeof getSelectedDeliveryEmpIds === 'function' ? getSelectedDeliveryEmpIds() : [];
            const empCount = selectedEmpIds.length;

            const rate = appState.rates.find(r => r.id === rateId);
            if (!rate) {
                nearHint.textContent = '0 ₫';
                farHint.textContent = '0 ₫';
                unitEl.textContent = '0 ₫';
                totalEl.textContent = '0 ₫';
                infoEl.textContent = `${empCount} nhân viên được chọn`;
                return;
            }

            const nearPrice = parseFloat(rate.nearPrice) || 0;
            const farPrice = parseFloat(rate.farPrice) || 0;
            nearHint.textContent = formatVND(nearPrice);
            farHint.textContent = formatVND(farPrice);

            const baseUnit = routeType === 'FAR' ? farPrice : nearPrice;
            const unitPerPerson = baseUnit * (isHard ? 2 : 1) * qty;
            const grandTotal = unitPerPerson * empCount;

            unitEl.textContent = formatVND(unitPerPerson);
            totalEl.textContent = formatVND(grandTotal);
            infoEl.textContent = `${empCount} NV × ${qty} SP${isHard ? ' × Đường khó x2' : ''}`;
        }

        function syncLogDateToMonth() {
            const d = document.getElementById('logDate').value;
            if (d && d.length >= 7 && d.slice(0, 7) !== appState.month) {
                appState.month = d.slice(0, 7);
                saveState();
            }
        }

        function resetDeliveryForm() {
            document.getElementById('editingLogId').value = '';
            document.getElementById('deliveryFormTitle').textContent = 'Chấm Công Chuyến Giao / Lắp';
            document.getElementById('submitLogBtn').innerHTML = '<span>Lưu Chuyến Đi & Tự Động Cập Nhật Lương</span>';
            document.getElementById('cancelEditLogBtn').classList.add('hidden');
            document.getElementById('logDate').value = new Date().toISOString().slice(0, 10);
            selectRouteType('NEAR');
            document.getElementById('logQty').value = 1;
            document.getElementById('logHardRoad').checked = false;
            document.getElementById('logNote').value = '';
            updateFormPreview();
        }

        function editDeliveryLog(logId) {
            const log = appState.deliveryLogs.find(l => l.id === logId);
            if (!log) return;
            switchTab('delivery');
            document.getElementById('editingLogId').value = log.id;
            document.getElementById('deliveryFormTitle').textContent = 'Chỉnh Sửa Chuyến Đi';
            document.getElementById('submitLogBtn').innerHTML = '<span>Cập Nhật Chuyến Đi</span>';
            document.getElementById('cancelEditLogBtn').classList.remove('hidden');

            document.getElementById('logDate').value = log.date;
            renderDeliveryEmpChecklist([log.empId]);
            document.getElementById('rateQuickSearch').value = '';
            filterRateDropdown();
            document.getElementById('logRateId').value = log.rateId;
            selectRouteType(log.routeType === 'FAR' ? 'FAR' : 'NEAR');
            document.getElementById('logQty').value = log.qty || 1;
            document.getElementById('logHardRoad').checked = !!log.isHardRoad;
            document.getElementById('logNote').value = log.note || '';
            updateFormPreview();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function handleSaveDeliveryLog(e) {
            e.preventDefault();
            const editingId = document.getElementById('editingLogId').value;
            const selectedEmpIds = getSelectedDeliveryEmpIds();
            const date = document.getElementById('logDate').value;
            const rateId = document.getElementById('logRateId').value;
            const routeType = getSelectedRouteType();
            const qty = Math.max(1, parseInt(document.getElementById('logQty').value, 10) || 1);
            const isHardRoad = document.getElementById('logHardRoad').checked;
            const note = document.getElementById('logNote').value.trim();

            if (!selectedEmpIds.length || !rateId || !date) {
                showToast('Vui lòng chọn ít nhất 1 nhân viên, ngày và hạng mục', 'error');
                return;
            }

            const rate = appState.rates.find(r => r.id === rateId);
            const baseUnit = rate ? (routeType === 'FAR' ? rate.farPrice : rate.nearPrice) : 0;
            const totalPerPerson = baseUnit * (isHardRoad ? 2 : 1) * qty;
            const logMonth = date.slice(0, 7);

            if (editingId) {
                const idx = appState.deliveryLogs.findIndex(l => l.id === editingId);
                if (idx !== -1) {
                    const primaryEmpId = selectedEmpIds[0];
                    const primaryEmp = appState.employees.find(item => item.id === primaryEmpId);
                    appState.deliveryLogs[idx] = {
                        ...appState.deliveryLogs[idx],
                        month: logMonth,
                        empId: primaryEmpId,
                        empNameSnapshot: primaryEmp ? primaryEmp.name : appState.deliveryLogs[idx].empNameSnapshot,
                        date,
                        rateId,
                        routeType,
                        qty,
                        isHardRoad,
                        unitPrice: baseUnit,
                        total: totalPerPerson,
                        note
                    };
                    // If extra employees were selected during edit, add records for them
                    selectedEmpIds.slice(1).forEach((extraId, i) => {
                        const extraEmp = appState.employees.find(item => item.id === extraId);
                        appState.deliveryLogs.unshift({
                            id: 'log_' + Date.now() + '_' + i,
                            month: logMonth,
                            empId: extraId,
                            empNameSnapshot: extraEmp ? extraEmp.name : 'Nhân viên',
                            date,
                            rateId,
                            routeType,
                            qty,
                            isHardRoad,
                            unitPrice: baseUnit,
                            total: totalPerPerson,
                            note
                        });
                    });
                    showToast(`Đã cập nhật chuyến đi (+${formatVND(totalPerPerson * selectedEmpIds.length)})`);
                }
                resetDeliveryForm();
            } else {
                selectedEmpIds.forEach((empId, i) => {
                    const emp = appState.employees.find(item => item.id === empId);
                    appState.deliveryLogs.unshift({
                        id: 'log_' + Date.now() + '_' + i,
                        month: logMonth,
                        empId,
                        empNameSnapshot: emp ? emp.name : 'Nhân viên',
                        date,
                        rateId,
                        routeType,
                        qty,
                        isHardRoad,
                        unitPrice: baseUnit,
                        total: totalPerPerson,
                        note
                    });
                });
                document.getElementById('logQty').value = 1;
                document.getElementById('logHardRoad').checked = false;
                document.getElementById('logNote').value = '';
                updateFormPreview();
                showToast(`Đã chấm công ${selectedEmpIds.length} NV (+${formatVND(totalPerPerson * selectedEmpIds.length)})`);
            }

            appState.month = logMonth;
            saveState();
        }

        function resetDeliveryFilters() {
            document.getElementById('filterLogDate').value = '';
            document.getElementById('filterLogEmp').value = 'ALL';
            document.getElementById('filterLogRoute').value = 'ALL';
            document.getElementById('filterLogKeyword').value = '';
            renderDeliveryLogs();
        }

        function renderDeliveryLogs() {
            const tbody = document.getElementById('deliveryDesktopBody');
            const mWrap = document.getElementById('deliveryMobileCards');
            const fDate = document.getElementById('filterLogDate')?.value || '';
            const fEmp = document.getElementById('filterLogEmp')?.value || 'ALL';
            const fRoute = document.getElementById('filterLogRoute')?.value || 'ALL';
            const kw = (document.getElementById('filterLogKeyword')?.value || '').toLowerCase().trim();

            let logs = getMonthLogs();
            if (fDate) logs = logs.filter(l => l.date === fDate);
            if (fEmp !== 'ALL') logs = logs.filter(l => l.empId === fEmp);
            if (fRoute === 'NEAR') logs = logs.filter(l => (l.routeType || 'NEAR') === 'NEAR');
            if (fRoute === 'FAR') logs = logs.filter(l => l.routeType === 'FAR');
            if (fRoute === 'HARD') logs = logs.filter(l => !!l.isHardRoad);
            if (kw) {
                logs = logs.filter(l => {
                    const emp = appState.employees.find(e => e.id === l.empId);
                    const rate = appState.rates.find(r => r.id === l.rateId);
                    const eName = (emp ? emp.name : (l.empNameSnapshot || '')).toLowerCase();
                    const rTitle = (rate ? `${rate.category} ${rate.variant}` : '').toLowerCase();
                    const note = (l.note || '').toLowerCase();
                    return eName.includes(kw) || rTitle.includes(kw) || note.includes(kw);
                });
            }

            document.getElementById('dailyStatTrips').textContent = `${logs.length} chuyến`;
            document.getElementById('dailyStatQty').textContent = `${logs.reduce((s, l) => s + (parseInt(l.qty, 10) || 0), 0)} SP`;
            document.getElementById('dailyStatAmount').textContent = formatVND(logs.reduce((s, l) => s + (parseFloat(l.total) || 0), 0));

            tbody.innerHTML = '';
            mWrap.innerHTML = '';

            if (!logs.length) {
                const empty = `<div style="padding: 24px; text-align: center; color: var(--text-muted);">Không có chuyến giao hàng nào khớp bộ lọc.</div>`;
                tbody.innerHTML = `<tr><td colspan="6">${empty}</td></tr>`;
                mWrap.innerHTML = empty;
                return;
            }

            logs.forEach(log => {
                const emp = appState.employees.find(e => e.id === log.empId);
                const rate = appState.rates.find(r => r.id === log.rateId);
                const empName = emp ? emp.name : (log.empNameSnapshot || 'Nhân viên cũ');
                const title = rate ? `[Nhóm ${rate.groupNo}] ${rate.category} - ${rate.variant}` : 'Phụ cấp chuyến đi';
                const routeTag = log.routeType === 'FAR'
                    ? `<span class="tag tag-indigo">Giao xa</span>`
                    : `<span class="tag tag-blue">Giao gần</span>`;
                const hardTag = log.isHardRoad ? `<span class="tag tag-amber">Đường khó x2</span>` : '';

                const tr = document.createElement('tr');
                tr.innerHTML = `
                    <td style="white-space: nowrap; font-size: 0.78rem; color: var(--text-muted);">${log.date}</td>
                    <td style="white-space: nowrap; font-weight: 700;">${escapeHtml(empName)}</td>
                    <td>
                        <div style="font-weight: 600;">${escapeHtml(title)}</div>
                        <div style="display: flex; flex-wrap: wrap; gap: 4px; margin-top: 3px; align-items: center;">
                            ${routeTag} ${hardTag}
                            ${log.note ? `<span style="font-size: 0.74rem; color: var(--text-muted); font-style: italic;">${escapeHtml(log.note)}</span>` : ''}
                        </div>
                    </td>
                    <td style="text-align: center; font-weight: 800;">${log.qty}</td>
                    <td style="text-align: right; font-weight: 800; color: var(--emerald); white-space: nowrap;">+${formatNum(log.total)}</td>
                    <td style="text-align: center; white-space: nowrap;">
                        <button type="button" onclick="editDeliveryLog('${log.id}')" class="btn btn-sm btn-outline">Sửa</button>
                        <button type="button" onclick="deleteDeliveryLog('${log.id}')" class="btn btn-sm btn-rose">Xóa</button>
                    </td>
                `;
                tbody.appendChild(tr);

                const card = document.createElement('div');
                card.className = 'm-card';
                card.innerHTML = `
                    <div style="display: flex; justify-content: space-between; align-items: flex-start; gap: 8px; margin-bottom: 6px;">
                        <div>
                            <strong style="font-size: 0.9rem;">${escapeHtml(empName)}</strong>
                            <span style="font-size: 0.72rem; color: var(--text-muted); margin-left: 6px;">${log.date}</span>
                        </div>
                        <strong style="color: var(--emerald); font-size: 0.96rem;">+${formatVND(log.total)}</strong>
                    </div>
                    <div style="font-size: 0.82rem; font-weight: 600; margin-bottom: 6px;">${escapeHtml(title)} (SL: ${log.qty})</div>
                    <div style="display: flex; flex-wrap: wrap; gap: 4px; margin-bottom: 8px; align-items: center;">
                        ${routeTag} ${hardTag}
                        ${log.note ? `<span style="font-size: 0.74rem; color: var(--text-muted);">${escapeHtml(log.note)}</span>` : ''}
                    </div>
                    <div style="display: flex; justify-content: flex-end; gap: 6px; border-top: 1px solid #f1f5f9; padding-top: 8px;">
                        <button type="button" onclick="editDeliveryLog('${log.id}')" class="btn btn-sm btn-outline">Sửa</button>
                        <button type="button" onclick="deleteDeliveryLog('${log.id}')" class="btn btn-sm btn-rose">Xóa</button>
                    </div>
                `;
                mWrap.appendChild(card);
            });
        }

        function deleteDeliveryLog(logId) {
            appState.deliveryLogs = appState.deliveryLogs.filter(l => l.id !== logId);
            if (document.getElementById('editingLogId').value === logId) resetDeliveryForm();
            saveState();
            showToast('Đã xóa chuyến đi');
        }

        function viewEmployeeLogs(empId) {
            switchTab('delivery');
            document.getElementById('filterLogEmp').value = empId;
            renderDeliveryLogs();
        }

        // 10. RATE CATALOG (31 GROUPS)
        function renderRateCatalog() {
            const tbody = document.getElementById('rateDesktopBody');
            const mWrap = document.getElementById('rateMobileCards');
            const kw = (document.getElementById('tableRateSearch')?.value || '').toLowerCase().trim();

            const filtered = appState.rates
                .filter(r =>
                    r.category.toLowerCase().includes(kw) ||
                    r.variant.toLowerCase().includes(kw) ||
                    (r.note && r.note.toLowerCase().includes(kw)) ||
                    String(r.groupNo).includes(kw)
                )
                .sort((a, b) => a.groupNo - b.groupNo);

            tbody.innerHTML = '';
            mWrap.innerHTML = '';

            filtered.forEach(r => {
                const tr = document.createElement('tr');
                tr.innerHTML = `
                    <td style="text-align: center; font-weight: 800; color: var(--text-muted);">${r.groupNo}</td>
                    <td style="font-weight: 800;">${escapeHtml(r.category)}</td>
                    <td>${escapeHtml(r.variant)}</td>
                    <td style="text-align: right; font-weight: 800; color: var(--emerald);">${formatVND(r.nearPrice)}</td>
                    <td style="text-align: right; font-weight: 800; color: var(--indigo);">${formatVND(r.farPrice)}</td>
                    <td style="text-align: right; font-weight: 700; color: var(--amber);">${formatNum(r.nearPrice * 2)} / ${formatNum(r.farPrice * 2)} ₫</td>
                    <td style="font-size: 0.74rem; color: var(--text-muted);">${escapeHtml(r.note || '—')}</td>
                    <td style="text-align: center; white-space: nowrap;">
                        <button type="button" onclick="openRateModal('${r.id}')" class="btn btn-sm btn-outline">Sửa</button>
                        <button type="button" onclick="deleteRate('${r.id}')" class="btn btn-sm btn-rose">Xóa</button>
                    </td>
                `;
                tbody.appendChild(tr);

                const card = document.createElement('div');
                card.className = 'm-card';
                card.innerHTML = `
                    <div style="display: flex; justify-content: space-between; align-items: flex-start; gap: 8px; margin-bottom: 6px;">
                        <div>
                            <span class="tag tag-slate">Nhóm ${r.groupNo}</span>
                            <strong style="margin-left: 4px; font-size: 0.88rem;">${escapeHtml(r.category)}</strong>
                            <div style="font-size: 0.8rem; color: #334155; margin-top: 2px;">${escapeHtml(r.variant)}</div>
                        </div>
                        <div style="display: flex; gap: 4px;">
                            <button type="button" onclick="openRateModal('${r.id}')" class="btn btn-sm btn-outline">Sửa</button>
                            <button type="button" onclick="deleteRate('${r.id}')" class="btn btn-sm btn-rose">Xóa</button>
                        </div>
                    </div>
                    <div style="display: flex; justify-content: space-between; font-size: 0.78rem; padding-top: 6px; border-top: 1px solid #f1f5f9;">
                        <span>Gần: <strong style="color: var(--emerald);">${formatVND(r.nearPrice)}</strong></span>
                        <span>Xa: <strong style="color: var(--indigo);">${formatVND(r.farPrice)}</strong></span>
                    </div>
                `;
                mWrap.appendChild(card);
            });
        }

        function openRateModal(rateId = null) {
            document.getElementById('rateForm').reset();
            if (rateId) {
                const r = appState.rates.find(item => item.id === rateId);
                if (!r) return;
                document.getElementById('rateModalTitle').textContent = 'Chỉnh Sửa Đơn Giá';
                document.getElementById('rateId').value = r.id;
                document.getElementById('rateGroupNo').value = r.groupNo;
                document.getElementById('rateCategory').value = r.category;
                document.getElementById('rateVariant').value = r.variant;
                document.getElementById('rateNearPrice').value = r.nearPrice;
                document.getElementById('rateFarPrice').value = r.farPrice;
                document.getElementById('rateNote').value = r.note || '';
            } else {
                document.getElementById('rateModalTitle').textContent = 'Thêm Mục Đơn Giá Mới';
                document.getElementById('rateId').value = '';
                document.getElementById('rateGroupNo').value = 32;
            }
            openModal('rateModal');
        }

        function handleSaveRate(e) {
            e.preventDefault();
            const id = document.getElementById('rateId').value;
            const groupNo = parseInt(document.getElementById('rateGroupNo').value, 10) || 1;
            const category = document.getElementById('rateCategory').value.trim();
            const variant = document.getElementById('rateVariant').value.trim();
            const nearPrice = parseFloat(document.getElementById('rateNearPrice').value) || 0;
            const farPrice = parseFloat(document.getElementById('rateFarPrice').value) || 0;
            const note = document.getElementById('rateNote').value.trim();

            if (id) {
                const r = appState.rates.find(item => item.id === id);
                if (r) {
                    r.groupNo = groupNo; r.category = category; r.variant = variant;
                    r.nearPrice = nearPrice; r.farPrice = farPrice; r.note = note;
                    showToast('Đã cập nhật đơn giá');
                }
            } else {
                appState.rates.push({ id: 'r_custom_' + Date.now(), groupNo, category, variant, nearPrice, farPrice, note });
                showToast('Đã thêm hạng mục phụ cấp mới');
            }
            closeModal('rateModal');
            saveState();
        }

        function deleteRate(rateId) {
            appState.rates = appState.rates.filter(r => r.id !== rateId);
            saveState();
            showToast('Đã xóa hạng mục đơn giá');
        }

        function confirmRestoreDefaultRates() {
            document.getElementById('confirmExtraBox').classList.add('hidden');
            document.getElementById('confirmTitle').textContent = 'Khôi Phục Bảng Giá Gốc 31 Nhóm';
            document.getElementById('confirmMessage').textContent = 'Khôi phục toàn bộ 31 nhóm phụ cấp chuẩn ban đầu? Danh sách nhân viên và lịch sử chuyến đi vẫn giữ nguyên.';
            document.getElementById('confirmActionBtn').onclick = () => {
                appState.rates = JSON.parse(JSON.stringify(DEFAULT_RATES));
                closeModal('confirmModal');
                saveState();
                showToast('Đã khôi phục 31 nhóm phụ cấp chuẩn');
            };
            openModal('confirmModal');
        }

        // 11. PAYSLIP MODAL & ZALO SUMMARY COPY
        function openPayslipModal(empId) {
            const emp = appState.employees.find(e => e.id === empId);
            if (!emp) return;
            currentPayslipEmpId = empId;

            const c = calculateEmployeeSalary(emp);
            document.getElementById('psMonth').textContent = appState.month;
            document.getElementById('psCreatedDate').textContent = new Date().toLocaleDateString('vi-VN');
            document.getElementById('psEmpName').textContent = `${emp.code} - ${emp.name}`;
            document.getElementById('psEmpRole').textContent = `${emp.role || 'Nhân viên'}${emp.phone ? ' • ' + emp.phone : ''}`;
            document.getElementById('psDays').textContent = `${c.actualDays} / ${c.stdDays} ngày công`;

            document.getElementById('psBaseFormula').textContent = `${formatNum(c.baseSalary)} ÷ ${c.stdDays} × ${c.actualDays} công`;
            document.getElementById('psBaseAmount').textContent = formatVND(c.actualBaseSalary);
            document.getElementById('psAllowanceCount').textContent = `${c.tripCount} chuyến (${c.productQty} SP)`;
            document.getElementById('psAllowanceAmount').textContent = `+ ${formatVND(c.totalAllowance)}`;
            document.getElementById('psBonusAmount').textContent = `+ ${formatVND(c.bonus)}`;
            document.getElementById('psDeductionAmount').textContent = `- ${formatVND(c.deduction)}`;
            document.getElementById('psNetTotal').textContent = formatVND(c.netSalary);

            const box = document.getElementById('psDeliveryDetails');
            if (!c.logs.length) {
                box.innerHTML = `<p style="color: var(--text-muted); font-style: italic; font-size: 0.8rem;">Không phát sinh chuyến giao hàng trong kỳ này.</p>`;
            } else {
                let html = `<table class="data-table" style="font-size: 0.76rem; border: 1px solid var(--border);"><thead><tr><th>Ngày</th><th>Sản phẩm / Tuyến</th><th style="text-align:center;">SL</th><th style="text-align:right;">Tiền</th></tr></thead><tbody>`;
                c.logs.forEach(l => {
                    const rate = appState.rates.find(r => r.id === l.rateId);
                    const name = rate ? `[Nhóm ${rate.groupNo}] ${rate.category} (${rate.variant})` : 'Phụ cấp chuyến';
                    const rLabel = l.routeType === 'FAR' ? 'Xa' : 'Gần';
                    html += `<tr>
                        <td style="white-space:nowrap;">${l.date}</td>
                        <td>${escapeHtml(name)} [${rLabel}]${l.isHardRoad ? ' <strong>[Đường khó x2]</strong>' : ''}${l.note ? ' - ' + escapeHtml(l.note) : ''}</td>
                        <td style="text-align:center;">${l.qty}</td>
                        <td style="text-align:right; font-weight:700;">${formatNum(l.total)}</td>
                    </tr>`;
                });
                html += `</tbody></table>`;
                box.innerHTML = html;
            }
            openModal('payslipModal');
        }

        function copyTextFallback(text) {
            const ta = document.createElement('textarea');
            ta.value = text;
            ta.style.position = 'fixed';
            ta.style.left = '-9999px';
            document.body.appendChild(ta);
            ta.select();
            document.execCommand('copy');
            document.body.removeChild(ta);
        }

        function copyPayslipZaloText() {
            const emp = appState.employees.find(e => e.id === currentPayslipEmpId);
            if (!emp) return;
            const c = calculateEmployeeSalary(emp);
            const lines = [
                `PHIẾU LƯƠNG KỲ ${appState.month} - buildMONEY4ABEL`,
                `Nhân viên: ${emp.code} - ${emp.name}`,
                `Ngày công: ${c.actualDays}/${c.stdDays} ngày`,
                `1. Lương theo công: ${formatVND(c.actualBaseSalary)}`,
                `2. Phụ cấp giao/lắp (${c.tripCount} chuyến): +${formatVND(c.totalAllowance)}`,
                `3. Thưởng / OT: +${formatVND(c.bonus)}`,
                `4. Tạm ứng / Trừ: -${formatVND(c.deduction)}`,
                `=> THỰC LĨNH: ${formatVND(c.netSalary)}`
            ];
            copyTextFallback(lines.join('\n'));
            showToast(`Đã copy phiếu lương của ${emp.name} để gửi Zalo!`);
        }

        // 12. SYNC CODE (ZALO / SMS) & CSV / JSON EXPORT
        function openSyncModal() {
            document.getElementById('syncCodeInput').value = '';
            openModal('syncModal');
        }

        function openInstallAppModal() {
            openModal('installAppModal');
        }

        function exportSingleEmployeeCSV() {
            const emp = appState.employees.find(e => e.id === currentPayslipEmpId);
            if (!emp) return;
            const c = calculateEmployeeSalary(emp);
            const headers = [
                'Kỳ Lương', 'Mã NV', 'Họ và Tên', 'Chức Vụ', 'Lương Cứng (VNĐ)',
                'Công Chuẩn', 'Công Thực Tế', 'Lương Theo Công (VNĐ)',
                'Số Chuyến', 'Phụ Cấp Giao Hàng (VNĐ)', 'Thưởng/OT (VNĐ)',
                'Tạm Ứng/Trừ (VNĐ)', 'Thực Lĩnh (VNĐ)'
            ];
            const row = [
                `"${appState.month}"`, `"${emp.code}"`, `"${emp.name}"`, `"${emp.role || ''}"`,
                c.baseSalary, c.stdDays, c.actualDays, c.actualBaseSalary,
                c.tripCount, c.totalAllowance, c.bonus, c.deduction, c.netSalary
            ].join(',');

            let logSection = '';
            if (c.logs.length > 0) {
                logSection = '\n\nNgày,Hạng Mục Phụ Cấp,Tuyến,Đường Khó x2,Số Lượng,Thành Tiền (VNĐ),Ghi Chú\n' +
                    c.logs.map(l => {
                        const rate = appState.rates.find(r => r.id === l.rateId);
                        const rName = rate ? `[Nhóm ${rate.groupNo}] ${rate.category} - ${rate.variant}` : 'Phụ cấp chuyến';
                        return [
                            `"${l.date}"`, `"${rName}"`,
                            l.routeType === 'FAR' ? 'Giao xa' : 'Giao gần',
                            l.isHardRoad ? 'Có (x2)' : 'Không',
                            l.qty, l.total, `"${(l.note || '').replace(/"/g, '""')}"`
                        ].join(',');
                    }).join('\n');
            }

            const csv = '\uFEFF' + [headers.join(','), row].join('\n') + logSection;
            const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `buildMONEY4ABEL_Phieu_Luong_${emp.code}_${appState.month}.csv`;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
            showToast(`Đã xuất file CSV phiếu lương của ${emp.name}`);
        }

        function copySyncCode() {
            try {
                const encoded = btoa(unescape(encodeURIComponent(JSON.stringify(appState))));
                copyTextFallback('M4A1:' + encoded);
                showToast('Đã copy mã đồng bộ! Gửi qua Zalo/tin nhắn sang thiết bị khác.');
            } catch (e) {
                showToast('Không thể tạo mã đồng bộ, hãy dùng file JSON', 'error');
            }
        }

        function applySyncCode() {
            const raw = (document.getElementById('syncCodeInput').value || '').trim();
            if (!raw) {
                showToast('Vui lòng dán mã đồng bộ vào ô trống', 'error');
                return;
            }
            try {
                const base64Part = raw.startsWith('M4A1:') ? raw.slice(5) : raw;
                const decodedStr = decodeURIComponent(escape(atob(base64Part)));
                const parsed = JSON.parse(decodedStr);
                if (!Array.isArray(parsed.employees) || !Array.isArray(parsed.rates)) {
                    throw new Error('Invalid structure');
                }
                appState = {
                    month: parsed.month || new Date().toISOString().slice(0, 7),
                    employees: parsed.employees,
                    monthlyRecords: parsed.monthlyRecords || {},
                    rates: parsed.rates,
                    deliveryLogs: Array.isArray(parsed.deliveryLogs) ? parsed.deliveryLogs : []
                };
                saveState();
                suggestNextEmpCode();
                closeModal('syncModal');
                showToast('Đồng bộ dữ liệu thành công!');
            } catch (e) {
                showToast('Mã đồng bộ không hợp lệ hoặc bị thiếu ký tự', 'error');
            }
        }

        function exportToCSV() {
            if (!appState.employees.length) {
                showToast('Chưa có dữ liệu nhân viên để xuất Excel', 'error');
                return;
            }
            const headers = [
                'STT', 'Mã NV', 'Họ và Tên', 'Chức Vụ', 'Lương Cứng (VNĐ)',
                'Công Chuẩn', 'Công Thực Tế', 'Lương Theo Công (VNĐ)',
                'Số Chuyến', 'Phụ Cấp Giao Hàng (VNĐ)', 'Thưởng/OT (VNĐ)',
                'Tạm Ứng/Trừ (VNĐ)', 'Thực Lĩnh (VNĐ)'
            ];
            const rows = appState.employees.map((emp, i) => {
                const c = calculateEmployeeSalary(emp);
                return [
                    i + 1, `"${emp.code}"`, `"${emp.name}"`, `"${emp.role || ''}"`,
                    c.baseSalary, c.stdDays, c.actualDays, c.actualBaseSalary,
                    c.tripCount, c.totalAllowance, c.bonus, c.deduction, c.netSalary
                ].join(',');
            });
            const csv = '\uFEFF' + [headers.join(','), ...rows].join('\n');
            const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `buildMONEY4ABEL_Bang_Luong_${appState.month}.csv`;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
            showToast('Đã xuất file Excel (CSV) thành công!');
        }

        function exportBackupJSON() {
            const blob = new Blob([JSON.stringify(appState, null, 2)], { type: 'application/json;charset=utf-8;' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `buildMONEY4ABEL_Backup_${new Date().toISOString().slice(0, 10)}.json`;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
            showToast('Đã tải file sao lưu JSON');
        }

        function handleRestoreJSON(ev) {
            const file = ev.target.files?.[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = (e) => {
                try {
                    const parsed = JSON.parse(e.target.result);
                    const data = parsed.data || parsed;
                    if (!Array.isArray(data.employees) || !Array.isArray(data.rates)) throw new Error();
                    appState = {
                        month: data.month || new Date().toISOString().slice(0, 7),
                        employees: data.employees,
                        monthlyRecords: data.monthlyRecords || {},
                        rates: data.rates,
                        deliveryLogs: Array.isArray(data.deliveryLogs) ? data.deliveryLogs : []
                    };
                    saveState();
                    suggestNextEmpCode();
                    closeModal('syncModal');
                    showToast('Đã khôi phục dữ liệu từ file JSON');
                } catch (err) {
                    showToast('File JSON không hợp lệ', 'error');
                } finally {
                    ev.target.value = '';
                }
            };
            reader.readAsText(file);
        }

        // 13. RESET DEMO DATA
        function openResetConfirmModal() {
            document.getElementById('confirmExtraBox').classList.add('hidden');
            document.getElementById('confirmTitle').textContent = 'Khôi Phục Dữ Liệu Mẫu';
            document.getElementById('confirmMessage').textContent = 'Đặt lại danh sách nhân viên, lịch sử chuyến đi mẫu và 31 nhóm phụ cấp về ban đầu?';
            document.getElementById('confirmActionBtn').onclick = () => {
                initDefaultState();
                closeModal('confirmModal');
                showToast('Đã khôi phục dữ liệu mẫu');
            };
            openModal('confirmModal');
        }

        // 14. INIT
        window.addEventListener('DOMContentLoaded', () => {
            loadState();
            document.getElementById('logDate').value = new Date().toISOString().slice(0, 10);
            suggestNextEmpCode();

            document.getElementById('payrollMonth').addEventListener('change', (e) => {
                if (e.target.value) {
                    appState.month = e.target.value;
                    saveState();
                    showToast(`Đã chuyển sang kỳ lương ${appState.month}`);
                }
            });

            renderAll();
            updateAutoSaveIndicator();
        });
    </script>
</body>
</html>
