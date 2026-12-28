<!DOCTYPE html>
<html lang="ms">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Sistem eRPH Automatik 2027 — SMK Bandar Saujana Putra</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: { sans: ['Inter', 'sans-serif'] },
                    colors: {
                        smk: {
                            navy: '#0f172a',
                            slate: '#1e293b',
                            gold: '#f59e0b',
                            goldLight: '#fef3c7',
                            goldDark: '#b45309'
                        }
                    }
                }
            }
        }
    </script>
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f1f5f9;
            color: #0f172a;
            -webkit-tap-highlight-color: transparent;
        }

        /* Editable RPH Fields - 16px on mobile to prevent iOS auto-zoom */
        .rph-edit {
            width: 100%;
            background: transparent;
            border: 1px dashed #cbd5e1;
            border-radius: 6px;
            padding: 8px 10px;
            font-size: 16px;
            line-height: 1.45;
            transition: all 0.15s ease;
            resize: none;
            overflow: hidden;
            box-sizing: border-box;
        }
        @media (min-width: 768px) {
            .rph-edit {
                border-color: transparent;
                border-radius: 4px;
                padding: 4px 6px;
                font-size: 12px;
                line-height: 1.38;
            }
        }
        .rph-edit:hover {
            border-color: #94a3b8;
            background-color: #f8fafc;
        }
        .rph-edit:focus {
            outline: none;
            border-color: #f59e0b;
            background-color: #fffbeb;
            box-shadow: 0 0 0 2px rgba(245, 158, 11, 0.2);
        }

        /* Mirror element used exclusively for full-text printing (zero clipping) */
        .print-text {
            display: none;
            white-space: pre-wrap;
            word-wrap: break-word;
            overflow-wrap: break-word;
            overflow: visible;
            height: auto;
            min-height: 0;
            line-height: 1.38;
            color: #000000;
        }

        /* Formal RPH Table Borders */
        .rph-table {
            width: 100%;
            border-collapse: collapse;
            border: 2px solid #0f172a;
            font-size: 11.5px;
            background-color: #ffffff;
        }
        .rph-table th, .rph-table td {
            border: 1px solid #334155;
            padding: 6px 8px;
            vertical-align: top;
            overflow: visible;
            height: auto;
        }
        .rph-label {
            background-color: #e2e8f0;
            font-weight: 700;
            color: #0f172a;
        }
        .rph-header-band {
            background-color: #1e293b;
            color: #ffffff;
            border: 2px solid #0f172a;
            border-bottom: none;
            padding: 6px 10px;
        }
        .rph-subband {
            background-color: #e2e8f0;
            color: #0f172a;
            font-weight: 800;
        }
        .rph-checklist-cell {
            background-color: #f1f5f9;
            color: #1e293b;
            font-weight: normal;
            font-size: 10px;
            line-height: 1.35;
        }
        .rph-table th, .rph-table td {
            border: 1px solid #334155;
            padding: 6px 8px;
            vertical-align: top;
            overflow: visible;
            height: auto;
        }
        .rph-label {
            background-color: #f1f5f9;
            font-weight: 700;
            color: #0f172a;
        }

        /* Mobile-Friendly Stacked RPH Table on < 768px */
        @media screen and (max-width: 767px) {
            .rph-table, .rph-table tbody, .rph-table tr, .rph-table td, .rph-table th {
                display: block;
                width: 100% !important;
                box-sizing: border-box;
            }
            .rph-table {
                border: none;
            }
            .rph-table tr {
                margin-bottom: 10px;
                border: 1px solid #cbd5e1;
                border-radius: 10px;
                overflow: hidden;
                background: #ffffff;
            }
            .rph-table td, .rph-table th {
                border: none;
                border-bottom: 1px solid #e2e8f0;
                padding: 8px 12px;
            }
            .rph-table td:last-child, .rph-table th:last-child {
                border-bottom: none;
            }
            .rph-label {
                background-color: #f8fafc;
                font-size: 11px;
                text-transform: uppercase;
                letter-spacing: 0.03em;
                color: #475569;
                padding-top: 8px !important;
                padding-bottom: 4px !important;
            }
        }

        /* Classic aSc Timetable Grid with Sticky Day Column */
        .asc-table {
            width: 100%;
            border-collapse: separate;
            border-spacing: 0;
            border: 2px solid #0f172a;
        }
        .asc-table th, .asc-table td {
            border-right: 1px solid #94a3b8;
            border-bottom: 1px solid #94a3b8;
            text-align: center;
            vertical-align: middle;
        }
        .asc-sticky-col {
            position: sticky;
            left: 0;
            z-index: 15;
            box-shadow: 2px 0 4px rgba(15, 23, 42, 0.08);
        }
        .asc-slot {
            height: 76px;
            cursor: pointer;
            transition: background-color 0.15s ease;
            padding: 4px;
        }
        .asc-slot:hover {
            outline: 2px solid #f59e0b;
            outline-offset: -2px;
            z-index: 5;
        }
        .slot-tnd { background-color: #eff6ff !important; }
        .slot-ask { background-color: #fef3c7 !important; }
        .slot-other { background-color: #f1f5f9 !important; }

        /* Bottom padding on mobile so fixed bottom nav does not cover content */
        .main-content-pad {
            padding-bottom: 84px;
        }
        @media (min-width: 768px) {
            .main-content-pad {
                padding-bottom: 24px;
            }
        }

        /* Print Media Styles for Exact A4 RPH PDF (Zero Hidden/Clipped Text, Restores Formal Table Even From Phone) */
        @media print {
            @page {
                size: A4 portrait;
                margin: 10mm;
            }
            html, body {
                background: #ffffff !important;
                margin: 0 !important;
                padding: 0 !important;
                height: auto !important;
                overflow: visible !important;
                -webkit-print-color-adjust: exact !important;
                print-color-adjust: exact !important;
            }
            .no-print {
                display: none !important;
            }
            main, section, #rphCardsContainer {
                max-width: 100% !important;
                width: 100% !important;
                margin: 0 !important;
                padding: 0 !important;
                overflow: visible !important;
                display: block !important;
            }
            .rph-card {
                box-shadow: none !important;
                border: none !important;
                margin: 0 !important;
                padding: 0 !important;
                overflow: visible !important;
                height: auto !important;
                page-break-inside: auto !important;
                break-inside: auto !important;
                page-break-after: always !important;
                break-after: page !important;
            }
            .rph-card:last-child {
                page-break-after: auto !important;
                break-after: auto !important;
            }
            /* Force formal multi-column table layout on print regardless of phone screen width */
            .rph-table {
                display: table !important;
                width: 100% !important;
                border-collapse: collapse !important;
                border: 2px solid #0f172a !important;
                font-size: 11px !important;
                background-color: #ffffff !important;
                page-break-inside: auto !important;
                break-inside: auto !important;
            }
            .rph-label, .rph-subband {
                background-color: #e2e8f0 !important;
                color: #0f172a !important;
                -webkit-print-color-adjust: exact !important;
                print-color-adjust: exact !important;
            }
            .rph-header-band {
                background-color: #1e293b !important;
                color: #ffffff !important;
                -webkit-print-color-adjust: exact !important;
                print-color-adjust: exact !important;
            }
            .rph-checklist-cell {
                background-color: #f1f5f9 !important;
                color: #1e293b !important;
                -webkit-print-color-adjust: exact !important;
                print-color-adjust: exact !important;
            }
            .rph-table tbody {
                display: table-row-group !important;
            }
            .rph-table tr {
                display: table-row !important;
                margin: 0 !important;
                border: none !important;
                border-radius: 0 !important;
                page-break-inside: avoid !important;
                break-inside: avoid !important;
            }
            .rph-table td, .rph-table th {
                display: table-cell !important;
                border: 1px solid #334155 !important;
                padding: 5px 7px !important;
                vertical-align: top !important;
                overflow: visible !important;
                height: auto !important;
                white-space: normal !important;
            }
            .rph-edit {
                display: none !important;
            }
            .print-text {
                display: block !important;
                white-space: pre-wrap !important;
                word-wrap: break-word !important;
                overflow-wrap: break-word !important;
                overflow: visible !important;
                height: auto !important;
                font-size: 11px !important;
            }
        }
    </style>
</head>
<body class="min-h-screen flex flex-col">

    <!-- Toast Notification Container (No alert()) -->
    <div id="toastBox" class="no-print fixed bottom-20 md:bottom-5 right-4 left-4 md:left-auto z-50 hidden">
        <div class="bg-smk-navy text-white px-4 py-3 rounded-xl shadow-lg border border-smk-gold/40 flex items-center gap-2.5 text-sm font-medium">
            <span class="w-2.5 h-2.5 rounded-full bg-smk-gold shrink-0"></span>
            <span id="toastText">Berjaya disimpan.</span>
        </div>
    </div>

    <!-- Main Top Header (Hidden when Printing) -->
    <header class="no-print bg-smk-navy text-white shadow-md sticky top-0 z-40">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
            <div class="py-3 flex items-center justify-between gap-3 md:border-b md:border-slate-700/70">
                <div class="flex items-center gap-3">
                    <!-- School Crest SVG -->
                    <div class="w-10 h-11 shrink-0 flex items-center justify-center">
                        <svg viewBox="0 0 100 115" class="w-10 h-11 drop-shadow">
                            <path d="M50 4 L92 19 L86 72 C82 92 66 105 50 110 C34 105 18 92 14 72 L8 19 Z" fill="#f59e0b" stroke="#ffffff" stroke-width="3"/>
                            <path d="M50 11 L85 24 L79 70 C76 86 63 97 50 102 C37 97 24 86 21 70 L15 24 Z" fill="#0f172a"/>
                            <path d="M50 17 L78 28 L50 94 L22 28 Z" fill="#b91c1c"/>
                            <circle cx="50" cy="48" r="14" fill="#fbbf24" stroke="#0f172a" stroke-width="2"/>
                            <text x="50" y="52.5" text-anchor="middle" font-size="10.5" font-weight="800" fill="#0f172a">SMK</text>
                        </svg>
                    </div>
                    <div class="min-w-0">
                        <h1 class="text-sm sm:text-lg font-extrabold tracking-tight text-white leading-tight truncate">
                            eRPH 2027 — <span class="text-smk-gold">SMK Bandar Saujana Putra</span>
                        </h1>
                        <p class="text-[11px] sm:text-xs text-slate-300 truncate">
                            Pn. Jasniazira binti Saidin &bull; TnD T1 &amp; ASK T2 (Sesi 2027)
                        </p>
                    </div>
                </div>
                <div class="flex items-center gap-2 shrink-0">
                    <span class="hidden sm:inline-flex px-2.5 py-1 rounded-full bg-slate-800 border border-slate-600 text-slate-200 text-xs font-medium">
                        Auto-Simpan: <strong class="text-smk-gold ml-1">Aktif</strong>
                    </span>
                    <button onclick="resetAllData()" class="px-2.5 py-1.5 rounded-lg bg-slate-800 hover:bg-red-900/60 border border-slate-600 text-slate-200 text-xs font-semibold transition cursor-pointer">
                        Reset
                    </button>
                </div>
            </div>

            <!-- Desktop Navigation Tabs (Hidden on Mobile) -->
            <nav class="hidden md:flex gap-1 pt-2 -mb-px">
                <button onclick="switchTab('tab-settings')" id="btn-tab-settings" class="tab-btn px-4 py-2.5 text-sm font-semibold rounded-t-lg border-b-2 whitespace-nowrap transition cursor-pointer">
                    ⚙️ Tetapan &amp; Projek TnD
                </button>
                <button onclick="switchTab('tab-schedule')" id="btn-tab-schedule" class="tab-btn px-4 py-2.5 text-sm font-semibold rounded-t-lg border-b-2 whitespace-nowrap transition cursor-pointer">
                    📅 Jadual Waktu (32 Waktu)
                </button>
                <button onclick="switchTab('tab-rph')" id="btn-tab-rph" class="tab-btn px-4 py-2.5 text-sm font-semibold rounded-t-lg border-b-2 whitespace-nowrap transition cursor-pointer">
                    📝 eRPH Mingguan
                </button>
            </nav>
        </div>
    </header>

    <!-- Mobile Fixed Bottom Navigation Bar (Visible only on < 768px) -->
    <nav class="no-print md:hidden fixed bottom-0 left-0 right-0 z-40 bg-smk-navy border-t border-slate-700/80 shadow-[0_-4px_12px_rgba(0,0,0,0.15)] grid grid-cols-3">
        <button onclick="switchTab('tab-settings')" id="mbtn-tab-settings" class="mtab-btn py-2.5 px-1 flex flex-col items-center justify-center gap-0.5 text-[11px] font-semibold transition cursor-pointer">
            <span class="text-lg leading-none">⚙️</span>
            <span>Projek TnD</span>
        </button>
        <button onclick="switchTab('tab-schedule')" id="mbtn-tab-schedule" class="mtab-btn py-2.5 px-1 flex flex-col items-center justify-center gap-0.5 text-[11px] font-semibold transition cursor-pointer">
            <span class="text-lg leading-none">📅</span>
            <span>Jadual Waktu</span>
        </button>
        <button onclick="switchTab('tab-rph')" id="mbtn-tab-rph" class="mtab-btn py-2.5 px-1 flex flex-col items-center justify-center gap-0.5 text-[11px] font-semibold transition cursor-pointer">
            <span class="text-lg leading-none">📝</span>
            <span>eRPH</span>
        </button>
    </nav>

    <!-- Main Workspace -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-3 sm:px-6 py-4 sm:py-6 main-content-pad">

        <!-- ========================================================== -->
        <!-- TAB 1: TETAPAN & GILIRAN PROJEK TnD                        -->
        <!-- ========================================================== -->
        <section id="tab-settings" class="tab-panel hidden space-y-5">
            <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-4 sm:p-6">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 border-b border-slate-100 pb-4 mb-5">
                    <div>
                        <h2 class="text-base sm:text-lg font-extrabold text-smk-navy">⚙️ Tetapan Giliran Projek TnD Tingkatan 1</h2>
                        <p class="text-xs sm:text-sm text-slate-600 mt-1">
                            Pilih urutan projek bagi setiap kelas. Selepas tamat 1 projek, sistem akan menyambung projek seterusnya mengikut minggu RPT:
                            <strong>Fasa 1 (M2–M14)</strong> &rarr; <strong>Fasa 2 (M16–M25)</strong> &rarr; <strong>Fasa 3 (M26–M34)</strong>.
                        </p>
                    </div>
                    <button onclick="applyPresetAll(1)" class="shrink-0 px-3.5 py-2.5 text-xs font-bold rounded-xl bg-smk-goldLight text-smk-goldDark border border-amber-300 hover:bg-amber-200 transition cursor-pointer">
                        Tetapkan Semua: Kump 1 (1→2→3)
                    </button>
                </div>

                <!-- Project Reference Cards -->
                <div class="grid grid-cols-1 md:grid-cols-3 gap-3 mb-5">
                    <div class="rounded-xl border border-blue-200 bg-blue-50/70 p-3.5">
                        <div class="flex items-center justify-between mb-1">
                            <span class="px-2 py-0.5 text-[11px] font-bold rounded bg-blue-700 text-white">PROJEK 1.0</span>
                            <span class="text-[11px] font-semibold text-blue-800">Kelestarian</span>
                        </div>
                        <h3 class="font-bold text-slate-900 text-sm">Penyiasat Muda</h3>
                        <p class="text-xs text-slate-600 mt-1">SP 1.1–1.5: Borang digital, keselamatan, amali baik pulih, inovasi AI &amp; laporan.</p>
                    </div>
                    <div class="rounded-xl border border-emerald-200 bg-emerald-50/70 p-3.5">
                        <div class="flex items-center justify-between mb-1">
                            <span class="px-2 py-0.5 text-[11px] font-bold rounded bg-emerald-700 text-white">PROJEK 2.0</span>
                            <span class="text-[11px] font-semibold text-emerald-800">Makanan</span>
                        </div>
                        <h3 class="font-bold text-slate-900 text-sm">Promo Saji</h3>
                        <p class="text-xs text-slate-600 mt-1">SP 2.1–2.5: Makanan sihat, sanitasi, resipi &amp; kos, amali memasak &amp; promosi digital.</p>
                    </div>
                    <div class="rounded-xl border border-amber-200 bg-amber-50/70 p-3.5">
                        <div class="flex items-center justify-between mb-1">
                            <span class="px-2 py-0.5 text-[11px] font-bold rounded bg-amber-600 text-white">PROJEK 3.0</span>
                            <span class="text-[11px] font-semibold text-amber-800">Pengaturcaraan</span>
                        </div>
                        <h3 class="font-bold text-slate-900 text-sm">Adiwira Digital</h3>
                        <p class="text-xs text-slate-600 mt-1">SP 3.1–3.5: Konsep permainan, algoritma, UI/UX, kod arahan, ralat &amp; pelancaran.</p>
                    </div>
                </div>

                <!-- Class Rotation Config (Responsive Cards on Mobile, Table on Desktop) -->
                <div class="overflow-x-auto border border-slate-200 rounded-xl">
                    <table class="w-full text-left text-sm min-w-[640px]">
                        <thead class="bg-slate-800 text-white text-xs uppercase tracking-wider">
                            <tr>
                                <th class="px-4 py-3">Kelas TnD</th>
                                <th class="px-4 py-3">Kumpulan Giliran</th>
                                <th class="px-4 py-3">Fasa 1 (M2–M14)</th>
                                <th class="px-4 py-3">Fasa 2 (M16–M25)</th>
                                <th class="px-4 py-3">Fasa 3 (M26–M34)</th>
                            </tr>
                        </thead>
                        <tbody id="rotationTableBody" class="divide-y divide-slate-200 bg-white">
                            <!-- Populated via JS -->
                        </tbody>
                    </table>
                </div>

                <div class="mt-5 p-3.5 rounded-xl bg-slate-50 border border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div class="text-xs text-slate-600">
                        💡 Perubahan giliran projek akan terus mempengaruhi kandungan SP &amp; aktiviti di Tab <strong>eRPH Mingguan</strong>.
                    </div>
                    <button onclick="switchTab('tab-rph')" class="shrink-0 px-4 py-2.5 text-xs font-bold rounded-xl bg-smk-navy text-white hover:bg-slate-800 transition cursor-pointer">
                        Teruskan ke eRPH →
                    </button>
                </div>
            </div>
        </section>

        <!-- ========================================================== -->
        <!-- TAB 2: JADUAL WAKTU (32 WAKTU)                             -->
        <!-- ========================================================== -->
        <section id="tab-schedule" class="tab-panel hidden space-y-4">
            <!-- AI Image Upload & Scan Dropzone -->
            <div class="bg-white rounded-2xl shadow-sm border-2 border-dashed border-amber-400/80 bg-gradient-to-br from-amber-50/60 via-white to-blue-50/40 p-4 sm:p-5">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div class="flex items-start gap-3">
                        <div class="w-10 h-10 rounded-xl bg-smk-navy text-smk-gold flex items-center justify-center shrink-0 text-lg">
                            📸
                        </div>
                        <div>
                            <h3 class="text-sm sm:text-base font-extrabold text-smk-navy">Muat Naik Gambar Jadual (AI Scan)</h3>
                            <p class="text-xs text-slate-600 mt-0.5">
                                Pilih gambar jadual waktu (JPG, PNG, WebP). <strong>Gemini AI Vision</strong> akan membaca hari, masa, subjek &amp; kelas secara automatik.
                            </p>
                        </div>
                    </div>

                    <div class="shrink-0">
                        <input type="file" id="scheduleImageInput" accept="image/jpeg,image/png,image/webp" class="hidden" onchange="handleScheduleImageUpload(event)">
                        <button onclick="document.getElementById('scheduleImageInput').click()" class="w-full sm:w-auto px-4 py-2.5 text-xs sm:text-sm font-bold rounded-xl bg-smk-navy text-white hover:bg-slate-800 shadow-sm transition flex items-center justify-center gap-2 cursor-pointer">
                            <span>📤</span> Muat Naik Gambar Jadual
                        </button>
                    </div>
                </div>

                <!-- Dropzone Area -->
                <div id="scheduleDropzone" ondragover="handleDragOver(event)" ondragleave="handleDragLeave(event)" ondrop="handleDrop(event)" onclick="document.getElementById('scheduleImageInput').click()" class="mt-3 rounded-xl border-2 border-dashed border-slate-300 bg-white/80 hover:border-smk-gold hover:bg-amber-50/40 transition p-3.5 text-center cursor-pointer">
                    <p class="text-xs font-semibold text-slate-600">
                        Seret &amp; lepas gambar di sini atau ketik untuk memilih fail (<span class="text-smk-navy font-bold">.jpg, .png, .webp</span>)
                    </p>
                </div>

                <!-- Preview & AI Scan Controls -->
                <div id="scanPreviewArea" class="hidden mt-4 pt-4 border-t border-slate-200">
                    <div class="flex flex-col md:flex-row gap-4 items-start">
                        <div class="rounded-xl overflow-hidden border border-slate-300 bg-white w-full md:max-w-xs shrink-0">
                            <img id="scanPreviewImg" src="" alt="Pratonton Jadual Waktu" class="w-full h-44 object-contain">
                        </div>
                        <div class="flex-1 space-y-3 w-full">
                            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                                <div>
                                    <div id="scanFileName" class="text-xs font-extrabold text-smk-navy">jadual.jpg</div>
                                    <div id="scanStatusText" class="text-xs text-slate-600 mt-0.5">Sedia untuk diimbas oleh AI.</div>
                                </div>
                                <div class="flex flex-wrap gap-2">
                                    <button id="btnRunAiScan" onclick="runScheduleAiScan()" class="px-3.5 py-2 text-xs font-bold rounded-lg bg-amber-500 text-smk-navy hover:bg-amber-400 transition cursor-pointer">
                                        ✨ Imbas Semula AI
                                    </button>
                                    <button onclick="clearUploadedScheduleImage()" class="px-3 py-2 text-xs font-bold rounded-lg border border-slate-300 bg-white text-slate-700 hover:bg-red-50 hover:text-red-700 transition cursor-pointer">
                                        🗑️ Padam
                                    </button>
                                </div>
                            </div>

                            <div id="scanLoadingBox" class="hidden rounded-lg bg-blue-50 border border-blue-200 px-3.5 py-2.5 flex items-center gap-2.5 text-xs font-semibold text-blue-900">
                                <svg class="animate-spin h-4 w-4 text-blue-700 shrink-0" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                                    <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                                    <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v8z"></path>
                                </svg>
                                <span>Sedang menganalisis gambar jadual menggunakan Gemini AI...</span>
                            </div>

                            <div id="scanResultBox" class="hidden rounded-lg px-3.5 py-2.5 text-xs font-medium"></div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Summary Stats -->
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 sm:gap-3">
                <div class="bg-white rounded-xl border border-slate-200 p-3 shadow-xs">
                    <div class="text-[11px] font-bold uppercase text-slate-500">TnD Ting. 1</div>
                    <div id="statTnD" class="text-lg sm:text-xl font-extrabold text-blue-700 mt-0.5">24 waktu</div>
                    <div class="text-[10px] text-slate-500">1 ALFA, BETA, GAMMA, DELTA</div>
                </div>
                <div class="bg-white rounded-xl border border-slate-200 p-3 shadow-xs">
                    <div class="text-[11px] font-bold uppercase text-slate-500">ASK Ting. 2</div>
                    <div id="statASK" class="text-lg sm:text-xl font-extrabold text-amber-700 mt-0.5">8 waktu</div>
                    <div class="text-[10px] text-slate-500">2 ALFA (4) &bull; 2 KAA (4)</div>
                </div>
                <div class="bg-white rounded-xl border border-slate-200 p-3 shadow-xs">
                    <div class="text-[11px] font-bold uppercase text-slate-500">Lain-lain</div>
                    <div id="statOther" class="text-lg sm:text-xl font-extrabold text-slate-700 mt-0.5">0 waktu</div>
                    <div class="text-[10px] text-slate-500">Slot tambahan/relief</div>
                </div>
                <div class="bg-smk-navy text-white rounded-xl p-3 shadow-xs">
                    <div class="text-[11px] font-bold uppercase text-slate-300">Jumlah</div>
                    <div id="statTotal" class="text-lg sm:text-xl font-extrabold text-smk-gold mt-0.5">32 waktu</div>
                    <div class="text-[10px] text-slate-300">Sesi Petang 2027</div>
                </div>
            </div>

            <!-- Timetable Card with Horizontal Scroll & Sticky Day Column -->
            <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-3.5 sm:p-5">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
                    <div>
                        <h2 class="text-sm sm:text-lg font-extrabold text-smk-navy">📅 Jadual Waktu Sesi Petang (12:30 – 6:30)</h2>
                        <p class="text-xs text-slate-500">Ketik mana-mana kotak untuk sunting. Tatal (scroll) ke kanan di telefon.</p>
                    </div>
                    <button onclick="resetScheduleOnly()" class="self-start sm:self-auto px-3 py-1.5 text-xs font-semibold rounded-lg border border-slate-300 text-slate-700 hover:bg-slate-50 cursor-pointer">
                        Set Semula Jadual Asal
                    </button>
                </div>

                <div class="overflow-x-auto -mx-1 px-1 pb-2">
                    <div class="min-w-[880px]">
                        <table class="asc-table" id="scheduleTable">
                            <colgroup>
                                <col style="width: 92px;">
                                <col style="width: 7.5%;"><col style="width: 7.5%;"><col style="width: 7.5%;"><col style="width: 7.5%;">
                                <col style="width: 7.5%;"><col style="width: 7.5%;"><col style="width: 7.5%;"><col style="width: 7.5%;">
                                <col style="width: 7.5%;"><col style="width: 7.5%;"><col style="width: 7.5%;"><col style="width: 7.5%;">
                            </colgroup>
                            <thead>
                                <tr class="bg-slate-800 text-white">
                                    <th class="asc-sticky-col bg-slate-900 py-2 text-xs font-bold">HARI</th>
                                    <th class="py-1.5"><div class="text-xs font-extrabold">1</div><div class="text-[10px] text-slate-300">12:30<br>1:10</div></th>
                                    <th class="py-1.5"><div class="text-xs font-extrabold">2</div><div class="text-[10px] text-slate-300">1:10<br>1:40</div></th>
                                    <th class="py-1.5"><div class="text-xs font-extrabold">3</div><div class="text-[10px] text-slate-300">1:40<br>2:10</div></th>
                                    <th class="py-1.5"><div class="text-xs font-extrabold">4</div><div class="text-[10px] text-slate-300">2:10<br>2:40</div></th>
                                    <th class="py-1.5"><div class="text-xs font-extrabold">5</div><div class="text-[10px] text-slate-300">2:40<br>3:10</div></th>
                                    <th class="py-1.5"><div class="text-xs font-extrabold">6</div><div class="text-[10px] text-slate-300">3:10<br>3:50</div></th>
                                    <th class="py-1.5"><div class="text-xs font-extrabold">7</div><div class="text-[10px] text-slate-300">3:50<br>4:20</div></th>
                                    <th class="py-1.5"><div class="text-xs font-extrabold">8</div><div class="text-[10px] text-slate-300">4:20<br>4:50</div></th>
                                    <th class="py-1.5"><div class="text-xs font-extrabold">9</div><div class="text-[10px] text-slate-300">4:50<br>5:20</div></th>
                                    <th class="py-1.5"><div class="text-xs font-extrabold">10</div><div class="text-[10px] text-slate-300">5:20<br>5:50</div></th>
                                    <th class="py-1.5"><div class="text-xs font-extrabold">11</div><div class="text-[10px] text-slate-300">5:50<br>6:20</div></th>
                                    <th class="py-1.5"><div class="text-xs font-extrabold">12</div><div class="text-[10px] text-slate-300">6:20<br>6:30</div></th>
                                </tr>
                            </thead>
                            <tbody id="scheduleBody"></tbody>
                        </table>
                    </div>
                </div>
            </div>
        </section>

        <!-- ========================================================== -->
        <!-- TAB 3: eRPH MINGGUAN                                       -->
        <!-- ========================================================== -->
        <section id="tab-rph" class="tab-panel hidden space-y-4">
            <!-- Week Control Bar (Hidden on Print) -->
            <div class="no-print bg-white rounded-2xl shadow-sm border border-slate-200 p-3.5 sm:p-5 flex flex-col lg:flex-row lg:items-center justify-between gap-3">
                <div class="flex flex-col sm:flex-row sm:items-end gap-2.5">
                    <div class="flex-1">
                        <label for="weekSelect" class="block text-[11px] font-bold uppercase text-slate-500 mb-1">Pilih Minggu (RPT 2027)</label>
                        <select id="weekSelect" onchange="onWeekChange()" class="w-full sm:min-w-[270px] px-3 py-2.5 rounded-xl border border-slate-300 bg-white text-sm font-bold text-smk-navy focus:ring-2 focus:ring-smk-gold outline-none">
                            <!-- M1 - M44 populated via JS -->
                        </select>
                    </div>
                    <div class="grid grid-cols-2 sm:flex gap-2">
                        <button onclick="stepWeek(-1)" class="px-3.5 py-2.5 text-xs font-bold rounded-xl border border-slate-300 bg-white hover:bg-slate-50 cursor-pointer">◀ Prev</button>
                        <button onclick="stepWeek(1)" class="px-3.5 py-2.5 text-xs font-bold rounded-xl border border-slate-300 bg-white hover:bg-slate-50 cursor-pointer">Next ▶</button>
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 lg:flex gap-2">
                    <button onclick="regenerateCurrentWeek()" class="px-3.5 py-2.5 text-xs font-bold rounded-xl bg-amber-100 text-amber-900 border border-amber-300 hover:bg-amber-200 transition cursor-pointer">
                        🔄 Jana Semula (Auto)
                    </button>
                    <button onclick="window.print()" class="px-4 py-2.5 text-xs sm:text-sm font-bold rounded-xl bg-smk-navy text-white hover:bg-slate-800 shadow-sm transition flex items-center justify-center gap-2 cursor-pointer">
                        🖨️ Muat Turun / Cetak PDF Mingguan
                    </button>
                </div>
            </div>

            <!-- Week Info Banner (Hidden on Print) -->
            <div id="weekBanner" class="no-print rounded-xl border border-slate-200 bg-white p-3.5 sm:p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                <!-- Populated via JS -->
            </div>

            <!-- RPH Cards Container -->
            <div id="rphCardsContainer" class="space-y-5">
                <!-- Rendered dynamically -->
            </div>
        </section>

    </main>

    <!-- Edit Timetable Slot Modal (Mobile-Friendly) -->
    <div id="slotModal" class="no-print fixed inset-0 bg-black/50 backdrop-blur-xs hidden items-end sm:items-center justify-center z-50 p-0 sm:p-4">
        <div class="bg-white rounded-t-2xl sm:rounded-2xl shadow-xl border border-slate-200 w-full max-w-sm overflow-hidden">
            <div class="px-5 py-4 bg-smk-navy text-white flex items-center justify-between">
                <div>
                    <h3 class="font-bold text-sm">Sunting Slot Jadual Waktu</h3>
                    <p id="modalSlotSubtitle" class="text-xs text-slate-300 mt-0.5">ISNIN • Waktu 2–3</p>
                </div>
                <button onclick="closeSlotModal()" class="text-slate-300 hover:text-white text-lg px-2 cursor-pointer">✕</button>
            </div>
            <div class="p-5 space-y-4">
                <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">Subjek</label>
                    <input type="text" id="mSubject" placeholder="TnD atau ASK" class="w-full px-3 py-2.5 border border-slate-300 rounded-xl text-base outline-none focus:ring-2 focus:ring-smk-gold">
                </div>
                <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">Nama Kelas</label>
                    <input type="text" id="mClass" placeholder="Cth: 1 ALFA, 2 ALFA, 2 KAA" class="w-full px-3 py-2.5 border border-slate-300 rounded-xl text-base outline-none focus:ring-2 focus:ring-smk-gold">
                </div>
                <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">Nota Masa Khas (Pilihan)</label>
                    <input type="text" id="mNote" placeholder="Cth: 3:20 - 4:20" class="w-full px-3 py-2.5 border border-slate-300 rounded-xl text-base outline-none focus:ring-2 focus:ring-smk-gold">
                </div>
            </div>
            <div class="px-5 py-4 bg-slate-50 border-t border-slate-100 flex items-center justify-between">
                <button onclick="clearSlotData()" class="text-xs font-bold text-red-600 hover:underline py-2 cursor-pointer">Kosongkan Slot</button>
                <div class="flex items-center gap-2">
                    <button onclick="closeSlotModal()" class="px-4 py-2.5 text-xs font-semibold border border-slate-300 rounded-xl bg-white cursor-pointer">Batal</button>
                    <button onclick="saveSlotData()" class="px-5 py-2.5 text-xs font-bold rounded-xl bg-smk-navy text-white cursor-pointer">Simpan</button>
                </div>
            </div>
        </div>
    </div>

    <script>
        /* =========================================================
         * 1. KONFIGURASI & DATA RPT 2027 (M1 – M44)
         * ========================================================= */
        const STORAGE_KEY = 'smkbsp_erph_2027_v2';
        const DAYS = ['ISNIN', 'SELASA', 'RABU', 'KHAMIS', 'JUMAAT'];
        const DAY_OFFSET = { 'ISNIN': 0, 'SELASA': 1, 'RABU': 2, 'KHAMIS': 3, 'JUMAAT': 4 };
        const PERIOD_TIMES = {
            1: ['12:30 tgh', '1:10 ptg'],
            2: ['1:10 ptg', '1:40 ptg'],
            3: ['1:40 ptg', '2:10 ptg'],
            4: ['2:10 ptg', '2:40 ptg'],
            5: ['2:40 ptg', '3:10 ptg'],
            6: ['3:10 ptg', '3:50 ptg'],
            7: ['3:50 ptg', '4:20 ptg'],
            8: ['4:20 ptg', '4:50 ptg'],
            9: ['4:50 ptg', '5:20 ptg'],
            10: ['5:20 ptg', '5:50 ptg'],
            11: ['5:50 ptg', '6:20 ptg'],
            12: ['6:20 ptg', '6:30 ptg']
        };

        const WEEK_META = [
            { m: 1, start: '2027-01-04', range: '04.01.2027 - 08.01.2027', note: 'Program Minggu Pertama Persekolahan', special: 'ORIENTASI' },
            { m: 2, start: '2027-01-11', range: '11.01.2027 - 15.01.2027', note: '' },
            { m: 3, start: '2027-01-18', range: '18.01.2027 - 22.01.2027', note: 'Cuti Hari Thaipusam (22.01.2027 - Jumaat)' },
            { m: 4, start: '2027-01-25', range: '25.01.2027 - 29.01.2027', note: '' },
            { m: 5, start: '2027-02-01', range: '01.02.2027 - 05.02.2027', note: 'Cuti Perayaan Tambahan TBC (05.02.2027 - Jumaat)' },
            { m: 6, start: '2027-02-08', range: '08.02.2027 - 12.02.2027', note: 'CUTI TAHUN BAHARU CINA & CUTI TAMBAHAN KPM (TIADA AKTIVITI)', special: 'CUTI' },
            { m: 7, start: '2027-02-15', range: '15.02.2027 - 19.02.2027', note: '' },
            { m: 8, start: '2027-02-22', range: '22.02.2027 - 26.02.2027', note: 'Cuti Nuzul Quran (24.02.2027 - Rabu)' },
            { m: 9, start: '2027-03-01', range: '01.03.2027 - 05.03.2027', note: 'Sebelum Cuti Penggal 1 (06.03 - 14.03.2027 & Aidilfitri)' },
            { m: 10, start: '2027-03-15', range: '15.03.2027 - 19.03.2027', note: '' },
            { m: 11, start: '2027-03-22', range: '22.03.2027 - 26.03.2027', note: '' },
            { m: 12, start: '2027-03-29', range: '29.03.2027 - 02.04.2027', note: '' },
            { m: 13, start: '2027-04-05', range: '05.04.2027 - 09.04.2027', note: '' },
            { m: 14, start: '2027-04-12', range: '12.04.2027 - 16.04.2027', note: 'Peperiksaan Bertulis PPT T4 & T5' },
            { m: 15, start: '2027-04-19', range: '19.04.2027 - 23.04.2027', note: 'UPT Tingkatan 1, 2 & 3', special: 'UPT_TND' },
            { m: 16, start: '2027-04-26', range: '26.04.2027 - 30.04.2027', note: 'Cuti Hari Pekerja (01.05.2027 - Sabtu)' },
            { m: 17, start: '2027-05-03', range: '03.05.2027 - 07.05.2027', note: 'UPSA Tingkatan 1, 2 & 3 (ASK)' },
            { m: 18, start: '2027-05-10', range: '10.05.2027 - 14.05.2027', note: 'UPSA Tingkatan 1, 2 & 3 (ASK)' },
            { m: 19, start: '2027-05-17', range: '17.05.2027 - 21.05.2027', note: 'CUTI HARI RAYA KORBAN (AIDILADHA) & HARI WESAK (TIADA AKTIVITI)', special: 'CUTI' },
            { m: 20, start: '2027-06-07', range: '07.06.2027 - 11.06.2027', note: 'Cuti Hari Keputeraan YDP Agong (07.06.2027 - Isnin)' },
            { m: 21, start: '2027-06-14', range: '14.06.2027 - 18.06.2027', note: 'Awal Muharram 1449H (16.06.2027 - Rabu)' },
            { m: 22, start: '2027-06-21', range: '21.06.2027 - 25.06.2027', note: '' },
            { m: 23, start: '2027-06-28', range: '28.06.2027 - 02.07.2027', note: '' },
            { m: 24, start: '2027-07-05', range: '05.07.2027 - 09.07.2027', note: '' },
            { m: 25, start: '2027-07-12', range: '12.07.2027 - 16.07.2027', note: '' },
            { m: 26, start: '2027-07-19', range: '19.07.2027 - 23.07.2027', note: '' },
            { m: 27, start: '2027-07-26', range: '26.07.2027 - 30.07.2027', note: '' },
            { m: 28, start: '2027-08-02', range: '02.08.2027 - 06.08.2027', note: '' },
            { m: 29, start: '2027-08-09', range: '09.08.2027 - 13.08.2027', note: 'Maulidur Rasul (15.08.2027 - Ahad)' },
            { m: 30, start: '2027-08-16', range: '16.08.2027 - 20.08.2027', note: '' },
            { m: 31, start: '2027-08-23', range: '23.08.2027 - 27.08.2027', note: 'Sebelum Cuti Penggal 2 (28.08 - 05.09.2027 & Hari Kebangsaan)' },
            { m: 32, start: '2027-09-06', range: '06.09.2027 - 10.09.2027', note: '' },
            { m: 33, start: '2027-09-13', range: '13.09.2027 - 17.09.2027', note: 'Cuti Hari Malaysia (16.09.2027 - Khamis)' },
            { m: 34, start: '2027-09-20', range: '20.09.2027 - 24.09.2027', note: 'Ujian Akhir Sesi Akademik (UAT)' },
            { m: 35, start: '2027-09-27', range: '27.09.2027 - 01.10.2027', note: 'UJIAN AKHIR SESI AKADEMIK (UAT) T1, T2 & T3', special: 'UAT' },
            { m: 36, start: '2027-10-04', range: '04.10.2027 - 08.10.2027', note: '' },
            { m: 37, start: '2027-10-11', range: '11.10.2027 - 15.10.2027', note: '' },
            { m: 38, start: '2027-10-18', range: '18.10.2027 - 22.10.2027', note: '' },
            { m: 39, start: '2027-10-25', range: '25.10.2027 - 29.10.2027', note: 'Cuti Hari Deepavali & Cuti Tambahan KPM (27.10 - 29.10.2027)' },
            { m: 40, start: '2027-11-01', range: '01.11.2027 - 05.11.2027', note: '' },
            { m: 41, start: '2027-11-08', range: '08.11.2027 - 12.11.2027', note: '' },
            { m: 42, start: '2027-11-15', range: '15.11.2027 - 19.11.2027', note: '' },
            { m: 43, start: '2027-11-22', range: '22.11.2027 - 26.11.2027', note: '' },
            { m: 44, start: '2027-11-29', range: '29.11.2027 - 03.12.2027', note: 'Penutupan Sesi Akademik 2027' }
        ];

        const ASK_RPT = {
            1: { bab: 'Program Minggu Pertama Persekolahan', topik: 'Orientasi & Pengenalan ASK Tingkatan 2', sp: '-', akt: 'Aktiviti JERI & pendedahan silibus 2027' },
            2: { bab: '1.0 PERWAKILAN DATA', topik: '1.1 Sistem Nombor Perlapanan', sp: '1.1.1 Membezakan nombor perlapanan dan nombor perpuluhan', akt: 'Aktiviti 1.1 Membilang secara perlapanan' },
            3: { bab: '1.0 PERWAKILAN DATA', topik: '1.1 Sistem Nombor Perlapanan', sp: '1.1.2 (i) Menukar nombor perpuluhan kepada nombor perlapanan', akt: 'Aktiviti 1.3 Menukar nombor perpuluhan kepada perlapanan' },
            4: { bab: '1.0 PERWAKILAN DATA', topik: '1.1 Sistem Nombor Perlapanan', sp: '1.1.2 (ii) Menukar nombor perlapanan kepada nombor perpuluhan', akt: 'Aktiviti 1.4 Menukar nombor perlapanan kepada perpuluhan' },
            5: { bab: '1.0 PERWAKILAN DATA', topik: '1.1 Sistem Nombor Perlapanan', sp: '1.1.2 (iii) Menukar nombor perlapanan kepada nombor perduaan', akt: 'Aktiviti 1.5 Menukar nombor perlapanan kepada perduaan' },
            6: { bab: 'CUTI PERAYAAN', topik: 'CUTI TAHUN BAHARU CINA & CUTI TAMBAHAN KPM', sp: '-', akt: 'Tiada aktiviti PdP' },
            7: { bab: '1.0 PERWAKILAN DATA', topik: '1.1 Sistem Nombor Perlapanan', sp: '1.1.2 (iv) Menukar nombor perduaan kepada nombor perlapanan', akt: 'Aktiviti 1.6 Menukar nombor perduaan kepada perlapanan' },
            8: { bab: '1.0 PERWAKILAN DATA', topik: '1.1 Sistem Nombor Perlapanan', sp: '1.1.3 Menukar pengekodan ASCII kepada nombor perlapanan', akt: 'Aktiviti 1.7 Kaedah pengiraan ASCII kepada perlapanan' },
            9: { bab: '1.0 PERWAKILAN DATA', topik: '1.1 Sistem Nombor Perlapanan', sp: '1.1.4 Menghubungkaitkan nombor perlapanan dengan pengekodan ASCII dalam bahasa mesin', akt: 'Latihan 11 & Latihan 12' },
            10: { bab: '1.0 PERWAKILAN DATA', topik: '1.2 Sistem Nombor Perenambelas', sp: '1.2.1 Membezakan nombor perenambelasan dan nombor perpuluhan', akt: 'Latihan 13' },
            11: { bab: '1.0 PERWAKILAN DATA', topik: '1.2 Sistem Nombor Perenambelas', sp: '1.2.2 (i) perpuluhan kepada perenambelasan (ii) perenambelasan kepada perpuluhan', akt: 'Latihan 14' },
            12: { bab: '1.0 PERWAKILAN DATA', topik: '1.2 Sistem Nombor Perenambelas', sp: '1.2.2 (iii) perenambelasan kepada perduaan (iv) perduaan kepada perenambelasan', akt: 'Latihan 15' },
            13: { bab: '1.0 PERWAKILAN DATA', topik: '1.2 Sistem Nombor Perenambelas', sp: '1.2.3 Menukar pengekodan ASCII kepada nombor perenambelasan', akt: 'Latihan 17 & Latihan 18' },
            14: { bab: '1.0 PERWAKILAN DATA', topik: '1.2 Sistem Nombor Perenambelas', sp: '1.2.4 Menghubungkaitkan nombor perenambelasan dengan pengekodan ASCII', akt: 'Latihan 21 & Latihan 22' },
            15: { bab: '2.0 ALGORITMA', topik: '2.1 Pembangunan Algoritma', sp: '2.1.1 (i) Pseudokod & carta alir struktur kawalan pilihan bersarang', akt: 'Latihan 23 & Latihan 24' },
            16: { bab: '2.0 ALGORITMA', topik: '2.1 Pembangunan Algoritma', sp: '2.1.1 (ii) Pseudokod & carta alir struktur kawalan ulangan (for, while-do)', akt: 'Latihan 25' },
            17: { bab: 'PENTAKSIRAN', topik: 'UPSA Tingkatan 1, 2 & 3', sp: '-', akt: 'Ujian Pertengahan Sesi Akademik' },
            18: { bab: 'PENTAKSIRAN', topik: 'UPSA Tingkatan 1, 2 & 3', sp: '-', akt: 'Ujian Pertengahan Sesi Akademik' },
            19: { bab: 'CUTI PERAYAAN', topik: 'CUTI HARI RAYA KORBAN & WESAK', sp: '-', akt: 'Tiada aktiviti PdP' },
            20: { bab: '2.0 ALGORITMA', topik: '2.1 Pembangunan Algoritma', sp: '2.1.2 Mengesan dan membaiki ralat daripada pseudokod dan carta alir', akt: 'Latihan 26 & Latihan 27' },
            21: { bab: '2.0 ALGORITMA', topik: '2.1 Pembangunan Algoritma', sp: '2.1.3 Menyelesaikan masalah menggabungkan pelbagai struktur kawalan', akt: 'Latihan 28' },
            22: { bab: '3.0 KOD ARAHAN', topik: '3.1 Persekitaran Kod Arahan', sp: '3.1.1 Menggunakan jenis data (integer, Boolean, double, char, string)', akt: 'Latihan 29' },
            23: { bab: '3.0 KOD ARAHAN', topik: '3.1 Persekitaran Kod Arahan', sp: '3.1.2 Membezakan pemboleh ubah dan pemalar dalam kod segmen', akt: 'Latihan 30' },
            24: { bab: '3.0 KOD ARAHAN', topik: '3.1 Persekitaran Kod Arahan', sp: '3.1.3 (i)(ii) Input/output & operator perbandingan; 3.1.4 Baiki ralat', akt: 'Latihan 32' },
            25: { bab: '3.0 KOD ARAHAN', topik: '3.1 Persekitaran Kod Arahan', sp: '3.1.4 Mengesan dan membaiki ralat pada kod segmen', akt: 'Latihan 32 (Pengukuhan)' },
            26: { bab: '3.0 KOD ARAHAN', topik: '3.2 Struktur Kod Arahan', sp: '3.1.3 (iii) Operator logik dalam kod segmen', akt: 'Latihan Kod Segmen' },
            27: { bab: '3.0 KOD ARAHAN', topik: '3.2 Struktur Kod Arahan', sp: '3.1.5 Gabungan jenis data, pemboleh ubah, pemalar dan operator', akt: 'Latihan 34' },
            28: { bab: '3.0 KOD ARAHAN', topik: '3.2 Struktur Kod Arahan', sp: '3.2.1 (i) Jujukan (ii) Pilihan dalam aturcara', akt: 'Latihan 35 & Latihan 36' },
            29: { bab: '3.0 KOD ARAHAN', topik: '3.2 Struktur Kod Arahan', sp: '3.2.1 (iii) Pilihan bersarang (iv) Ulangan dalam aturcara', akt: 'Latihan 37' },
            30: { bab: '3.0 KOD ARAHAN', topik: '3.2 Struktur Kod Arahan', sp: '3.2.2 Menguji atur cara dan membaiki ralat', akt: 'Latihan 38 & Latihan 39' },
            31: { bab: '3.0 KOD ARAHAN', topik: '3.2 Struktur Kod Arahan', sp: '3.2.3 Gabungan pelbagai struktur kawalan dalam atur cara', akt: 'Latihan 40' },
            32: { bab: 'PERSEDIAAN UAT', topik: 'Persediaan Ujian Akhir Sesi Akademik', sp: '-', akt: 'Ulang kaji Bab 1–3' },
            33: { bab: 'PERSEDIAAN UAT', topik: 'Persediaan Ujian Akhir Sesi Akademik', sp: '-', akt: 'Latih tubi soalan berfokus' },
            34: { bab: 'PENTAKSIRAN', topik: 'Ujian Akhir Sesi Akademik (UAT)', sp: '-', akt: 'Pelaksanaan UAT' },
            35: { bab: 'PENTAKSIRAN', topik: 'Ujian Akhir Sesi Akademik (UAT)', sp: '-', akt: 'Pelaksanaan UAT' },
            36: { bab: 'PASCA UAT', topik: 'Perbincangan & Semakan Jawapan Pentaksiran', sp: '-', akt: 'Semakan skrip jawapan' },
            37: { bab: 'PASCA UAT', topik: 'Perbincangan & Semakan Jawapan Pentaksiran', sp: '-', akt: 'Penambahbaikan konsep' },
            38: { bab: 'PASCA UAT', topik: 'Program Selepas Pentaksiran / Kemas Kini PBD / Pemantapan Bab 3.2', sp: '-', akt: 'Pemantapan Kod Arahan' },
            39: { bab: 'PASCA UAT', topik: 'Program Selepas Pentaksiran / Kemas Kini PBD / Pemantapan Bab 3.2', sp: '-', akt: 'Cuti Deepavali (27–29 Okt)' },
            40: { bab: 'PEMANTAPAN', topik: 'Pemantapan Coding Semasa Persekolahan Bergilir', sp: '-', akt: 'Mini Projek Python' },
            41: { bab: 'PEMANTAPAN', topik: 'Pemantapan Coding Semasa Persekolahan Bergilir', sp: '-', akt: 'Mini Projek Python' },
            42: { bab: 'PEMANTAPAN', topik: 'Pemantapan Coding Semasa Persekolahan Bergilir', sp: '-', akt: 'Mini Projek Python' },
            43: { bab: 'PEMANTAPAN', topik: 'Pemantapan Coding Semasa Persekolahan Bergilir', sp: '-', akt: 'Mini Projek Python' },
            44: { bab: 'PEMANTAPAN', topik: 'Pemantapan Coding & Penutupan Sesi 2027', sp: '-', akt: 'Refleksi akhir tahun' }
        };

        const TND_PROJECTS = {
            1: {
                name: 'Projek 1.0: Penyiasat Muda',
                bidang: 'Teknologi Kelestarian',
                units: [
                    { sk: '1.1 Pengenalan Teknologi dan Kelestarian', sp: '1.1.1 Menerangkan maksud teknologi dan kelestarian; 1.1.2 Menyatakan amalan kelestarian di sekolah', akt: 'Round Robin & Peta Bulatan: Pengenalan PBP & tinjauan sekolah' },
                    { sk: '1.1 Pengenalan Teknologi dan Kelestarian', sp: '1.1.3 Menghasilkan borang digital data kerosakan peralatan (elektrik, perpaipan, perabot)', akt: 'MISI PASUKAN: Bina Google Form data kerosakan' },
                    { sk: '1.1 Pengenalan Teknologi dan Kelestarian', sp: '1.1.4 Merekod data kerosakan peralatan; 1.1.5 Menganalisis data kerosakan (hamparan elektronik)', akt: 'Kajian Lapangan & Gallery Walk #KBAT' },
                    { sk: '1.2 Merancang Kerja Baik Pulih', sp: '1.2.1 Menyatakan aspek keselamatan; 1.2.2 Menyatakan kerosakan yang perlu dibaik pulih', akt: 'MISI PASUKAN: Detektif Keselamatan (Hot Seat)' },
                    { sk: '1.2 Merancang Kerja Baik Pulih', sp: '1.2.3 Mengenal pasti kemahiran; 1.2.4 Menyenaraikan bahan dan alatan kerja baik pulih', akt: 'MISI PASUKAN: Kompas Kemahiran (Jigsaw)' },
                    { sk: '1.2 Merancang Kerja Baik Pulih', sp: '1.2.5 Merancang proses kerja baik pulih; 1.2.6 Membuat anggaran kos bahan', akt: 'Peta Alir & Hamparan Elektronik (Pendidikan Kewangan)' },
                    { sk: '1.3 Membaik Pulih dan Menilai', sp: '1.3.1 (i) Membaik pulih kerosakan peralatan elektrik pada set simulasi', akt: 'MISI PASUKAN: Penyelamat Arus (Plag 3 Pin)' },
                    { sk: '1.3 Membaik Pulih dan Menilai', sp: '1.3.1 (ii) Membaik pulih kerosakan peralatan perpaipan pada set simulasi', akt: 'MISI PASUKAN: Aliran Sempurna (Paip PVC)' },
                    { sk: '1.3 Membaik Pulih dan Menilai', sp: '1.3.1 (iii) Membaik pulih kerosakan peralatan perabot pada set simulasi', akt: 'MISI PASUKAN: Wira Papan (Meja Murid)' },
                    { sk: '1.3 Membaik Pulih dan Menilai', sp: '1.3.2 Menguji peralatan yang dibaik pulih; 1.3.3 Membuat penilaian dan rumusan', akt: 'Two Stay Two Stray #KBAT' },
                    { sk: '1.4 Inovasi & AI / 1.5 Pelaporan', sp: '1.4.1 Mencadangkan inovasi menggunakan AI secara beretika; 1.5.1 Menghasilkan laporan kerja', akt: 'Gallery Walk #KBAT #AI & Laporan Digital' },
                    { sk: 'PBD Projek 1.0', sp: 'Pentaksiran Bilik Darjah (PBD) Projek 1.0: Pembentangan hasil, refleksi & penilaian rakan sebaya', akt: 'Rekod PBD Projek 1 (TP1–TP4)' }
                ]
            },
            2: {
                name: 'Projek 2.0: Promo Saji',
                bidang: 'Teknologi Makanan',
                units: [
                    { sk: '2.1 Pengenalan Makanan Sihat', sp: '2.1.1 Maksud makanan sihat; 2.1.2 Keselamatan & sanitasi; 2.1.3–2.1.4 Ciri-ciri', akt: 'Jejak Nutrisi (Peta Pokok & Think-Pair-Share)' },
                    { sk: '2.2 Merancang Menu & Bahan Promosi', sp: '2.2.1 Memilih resipi menu sihat; 2.2.2 Mengenal pasti bahan berdasarkan resipi', akt: 'Cef Muda: Brainstorming & Round Table' },
                    { sk: '2.2 Merancang Menu & Bahan Promosi', sp: '2.2.3 Peralatan dan fungsinya; 2.2.4 Mengira kos bahan menu makanan sihat', akt: 'Kira Kos Menu Sihat (Hamparan Elektronik)' },
                    { sk: '2.2 Merancang Menu & Bahan Promosi', sp: '2.2.5 Etika digital (hak cipta); 2.2.6 Media kreatif digital untuk promosi', akt: 'Dari Menu ke Media (Table Talkers)' },
                    { sk: '2.3 Menyediakan Makanan & Promosi', sp: '2.3.1 Menyediakan peralatan dan bahan; 2.3.2 Melaksanakan langkah penyediaan makanan sihat', akt: 'Amali Memasak mengikut keselamatan & sanitasi' },
                    { sk: '2.3 Menyediakan Makanan & Promosi', sp: '2.3.3 Menghidang makanan sihat secara kreatif (rekod maklum balas)', akt: 'Cef Kreatif: Sedia, Hias dan Hidang (Gallery Walk)' },
                    { sk: '2.3 Menyediakan Makanan & Promosi', sp: '2.3.4 Menghasilkan bahan promosi menggunakan media kreatif digital dengan beretika', akt: 'Karya Kreatif Promosi Beretika (Fasih Digital)' },
                    { sk: '2.3 Bahan Promosi & 2.4 Inovasi AI', sp: '2.3.5 Mempersembahkan bahan promosi; 2.4.1 Mencadangkan inovasi menggunakan AI', akt: 'Pembentangan & Revolusi Inovasi Pintar (#AI)' },
                    { sk: '2.5 Menilai Persembahan & PBD Projek 2.0', sp: '2.5.1 Mengumpul maklum balas pengguna; 2.5.2 Menganalisis maklum balas & PBD Projek 2.0', akt: 'Inovasi Sihat: Nilai & Tambah Baik (Rekod PBD)' }
                ]
            },
            3: {
                name: 'Projek 3.0: Adiwira Digital',
                bidang: 'Pengaturcaraan',
                units: [
                    { sk: '3.1 Pengenalan Permainan Digital Interaktif', sp: '3.1.1 Konsep permainan digital interaktif; 3.1.2 Contoh perkakasan & perisian', akt: 'Jejak Alam Digital (Peta Buih)' },
                    { sk: '3.1 Pengenalan Permainan Digital Interaktif', sp: '3.1.3 Etika & amalan sihat; 3.1.4 Jenis permainan & sasaran pengguna; 3.1.5 Input, proses, output', akt: 'Perwira Beradab (Role Play)' },
                    { sk: '3.2 Mereka Bentuk Permainan Digital', sp: '3.2.1 Menyediakan konsep permainan; 3.2.2 Mereka bentuk mekanik permainan', akt: 'Kanvas Permainan Digital (Storyboard)' },
                    { sk: '3.2 Mereka Bentuk Permainan Digital', sp: '3.2.3 Mereka bentuk algoritma permainan (pseudokod & carta alir)', akt: 'Pemikiran Komputasional (Think-Pair-Share #KBAT)' },
                    { sk: '3.2 Mereka Bentuk Permainan Digital', sp: '3.2.4 Mereka bentuk antara muka pengguna (UI) dan pengalaman pengguna (UX)', akt: 'Interaksi Pintar (Gallery Walk)' },
                    { sk: '3.3 Membangunkan Permainan Digital', sp: '3.3.1 Membangunkan kod arahan berpandukan dokumen & algoritma', akt: 'Makmal Komputer: Pair Programming #KBAT' },
                    { sk: '3.3 Membangunkan Permainan Digital', sp: '3.3.2 Mengesan dan membaiki ralat (sintaks, logik, masa larian)', akt: 'Pengaturcara Muda (Peer Review)' },
                    { sk: '3.4 Langkah & Pelancaran Permainan', sp: '3.4.1 Menyediakan langkah permainan; 3.4.2 Melancarkan permainan digital interaktif', akt: 'Detik Keramat: Pelancaran Permainan' },
                    { sk: '3.5 Menilai Permainan Digital', sp: '3.5.1 Mengumpul maklum balas; 3.5.2 Menganalisis maklum balas; 3.5.3 Cadangan penambahbaikan', akt: 'Evolusi Keunggulan (Borang Digital)' }
                ]
            }
        };

        const PHASE_WEEKS = {
            1: [2, 3, 4, 5, 7, 8, 9, 10, 11, 12, 13, 14],
            2: [16, 17, 18, 20, 21, 22, 23, 24, 25],
            3: [26, 27, 28, 29, 30, 31, 32, 33, 34]
        };
        const TND_CLASSES = ['1 ALFA', '1 BETA', '1 GAMMA', '1 DELTA'];

        /* =========================================================
         * 2. STATE & LOCALSTORAGE
         * ========================================================= */
        function getDefaultState() {
            return {
                activeTab: 'tab-rph',
                selectedWeek: 9,
                rotations: {
                    '1 ALFA': [1, 2, 3],
                    '1 BETA': [1, 2, 3],
                    '1 GAMMA': [2, 3, 1],
                    '1 DELTA': [3, 1, 2]
                },
                schedule: {
                    'ISNIN': [
                        { start: 2, span: 2, subject: 'TnD', className: '1 ALFA', note: '' },
                        { start: 4, span: 2, subject: 'TnD', className: '1 BETA', note: '' },
                        { start: 7, span: 2, subject: 'ASK', className: '2 ALFA', note: '' }
                    ],
                    'SELASA': [
                        { start: 2, span: 2, subject: 'TnD', className: '1 GAMMA', note: '' },
                        { start: 4, span: 2, subject: 'TnD', className: '1 DELTA', note: '' },
                        { start: 7, span: 2, subject: 'ASK', className: '2 KAA', note: '' },
                        { start: 10, span: 2, subject: 'TnD', className: '1 ALFA', note: '' }
                    ],
                    'RABU': [
                        { start: 2, span: 2, subject: 'TnD', className: '1 BETA', note: '' },
                        { start: 4, span: 2, subject: 'TnD', className: '1 GAMMA', note: '' },
                        { start: 9, span: 2, subject: 'ASK', className: '2 ALFA', note: '' }
                    ],
                    'KHAMIS': [
                        { start: 2, span: 2, subject: 'TnD', className: '1 DELTA', note: '' },
                        { start: 4, span: 2, subject: 'TnD', className: '1 ALFA', note: '' },
                        { start: 8, span: 2, subject: 'ASK', className: '2 KAA', note: '' },
                        { start: 10, span: 2, subject: 'TnD', className: '1 BETA', note: '' }
                    ],
                    'JUMAAT': [
                        { start: 6, span: 2, subject: 'TnD', className: '1 GAMMA', note: '3:20 - 4:20' },
                        { start: 10, span: 2, subject: 'TnD', className: '1 DELTA', note: '' }
                    ]
                },
                rphEdits: {}
            };
        }

        let state = loadState();
        let activeSlotEdit = null;

        function loadState() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (raw) return { ...getDefaultState(), ...JSON.parse(raw) };
            } catch (e) { console.warn('Gagal muat localStorage:', e); }
            return getDefaultState();
        }

        function saveState(msg) {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
                if (msg) showToast(msg);
            } catch (e) { console.warn('Gagal simpan localStorage:', e); }
        }

        function showToast(msg) {
            const box = document.getElementById('toastBox');
            document.getElementById('toastText').textContent = msg;
            box.classList.remove('hidden');
            clearTimeout(window._toastTimer);
            window._toastTimer = setTimeout(() => box.classList.add('hidden'), 2200);
        }

        function resetAllData() {
            state = getDefaultState();
            saveState('Semua data telah ditetapkan semula.');
            initUI();
        }

        /* =========================================================
         * 3. NAVIGATION & TABS (DESKTOP + MOBILE)
         * ========================================================= */
        function switchTab(tabId) {
            state.activeTab = tabId;
            saveState();

            document.querySelectorAll('.tab-panel').forEach(p => p.classList.add('hidden'));
            document.getElementById(tabId).classList.remove('hidden');

            // Desktop tabs
            document.querySelectorAll('.tab-btn').forEach(b => {
                b.className = 'tab-btn px-4 py-2.5 text-sm font-semibold rounded-t-lg border-b-2 whitespace-nowrap transition cursor-pointer border-transparent text-slate-300 hover:text-white';
            });
            const activeBtn = document.getElementById('btn-' + tabId);
            if (activeBtn) {
                activeBtn.className = 'tab-btn px-4 py-2.5 text-sm font-bold rounded-t-lg border-b-2 whitespace-nowrap transition cursor-pointer border-smk-gold bg-slate-800/80 text-smk-gold';
            }

            // Mobile bottom nav
            document.querySelectorAll('.mtab-btn').forEach(b => {
                b.className = 'mtab-btn py-2.5 px-1 flex flex-col items-center justify-center gap-0.5 text-[11px] font-semibold transition cursor-pointer text-slate-400';
            });
            const activeMbtn = document.getElementById('mbtn-' + tabId);
            if (activeMbtn) {
                activeMbtn.className = 'mtab-btn py-2.5 px-1 flex flex-col items-center justify-center gap-0.5 text-[11px] font-bold transition cursor-pointer text-smk-gold bg-slate-800/70';
            }

            window.scrollTo({ top: 0, behavior: 'smooth' });

            if (tabId === 'tab-settings') renderRotationTable();
            if (tabId === 'tab-schedule') renderSchedule();
            if (tabId === 'tab-rph') renderRPHWeek();
        }

        /* =========================================================
         * 4. TAB 1: GILIRAN PROJEK TnD
         * ========================================================= */
        function renderRotationTable() {
            const tbody = document.getElementById('rotationTableBody');
            tbody.innerHTML = '';

            TND_CLASSES.forEach(cls => {
                const rot = state.rotations[cls] || [1, 2, 3];
                const tr = document.createElement('tr');
                tr.className = 'hover:bg-slate-50';

                const isG1 = rot.join(',') === '1,2,3';
                const isG2 = rot.join(',') === '2,3,1';
                const isG3 = rot.join(',') === '3,1,2';
                const groupVal = isG1 ? '1' : isG2 ? '2' : isG3 ? '3' : 'custom';

                tr.innerHTML = `
                    <td class="px-4 py-3 font-extrabold text-smk-navy whitespace-nowrap">${cls}</td>
                    <td class="px-4 py-3">
                        <select onchange="setClassGroup('${cls}', this.value)" class="px-2.5 py-2 rounded-lg border border-slate-300 text-xs font-semibold bg-white w-full">
                            <option value="1" ${groupVal==='1'?'selected':''}>Kump 1 (P1 → P2 → P3)</option>
                            <option value="2" ${groupVal==='2'?'selected':''}>Kump 2 (P2 → P3 → P1)</option>
                            <option value="3" ${groupVal==='3'?'selected':''}>Kump 3 (P3 → P1 → P2)</option>
                            <option value="custom" ${groupVal==='custom'?'selected':''}>Susunan Custom</option>
                        </select>
                    </td>
                    ${[0, 1, 2].map(idx => `
                        <td class="px-4 py-3">
                            <select onchange="setClassPhaseProject('${cls}', ${idx}, parseInt(this.value))" class="px-2.5 py-2 rounded-lg border border-slate-300 text-xs font-medium bg-white w-full">
                                <option value="1" ${rot[idx]===1?'selected':''}>Projek 1.0: Penyiasat Muda</option>
                                <option value="2" ${rot[idx]===2?'selected':''}>Projek 2.0: Promo Saji</option>
                                <option value="3" ${rot[idx]===3?'selected':''}>Projek 3.0: Adiwira Digital</option>
                            </select>
                        </td>
                    `).join('')}
                `;
                tbody.appendChild(tr);
            });
        }

        function setClassGroup(cls, val) {
            if (val === '1') state.rotations[cls] = [1, 2, 3];
            if (val === '2') state.rotations[cls] = [2, 3, 1];
            if (val === '3') state.rotations[cls] = [3, 1, 2];
            saveState(`Giliran projek ${cls} dikemas kini.`);
            renderRotationTable();
        }

        function setClassPhaseProject(cls, phaseIdx, projNum) {
            if (!state.rotations[cls]) state.rotations[cls] = [1, 2, 3];
            state.rotations[cls][phaseIdx] = projNum;
            saveState(`Susunan Fasa ${phaseIdx+1} bagi ${cls} dikemas kini.`);
            renderRotationTable();
        }

        function applyPresetAll(groupNum) {
            const preset = groupNum === 1 ? [1, 2, 3] : groupNum === 2 ? [2, 3, 1] : [3, 1, 2];
            TND_CLASSES.forEach(cls => state.rotations[cls] = [...preset]);
            saveState('Semua kelas ditetapkan ke Kumpulan 1 (Projek 1→2→3).');
            renderRotationTable();
        }

        /* =========================================================
         * 5. TAB 2: JADUAL WAKTU (32 WAKTU)
         * ========================================================= */
        function renderSchedule() {
            const tbody = document.getElementById('scheduleBody');
            tbody.innerHTML = '';

            let tnd = 0, ask = 0, other = 0;

            DAYS.forEach(day => {
                const tr = document.createElement('tr');
                const dayTd = document.createElement('td');
                dayTd.className = 'asc-sticky-col font-extrabold text-xs bg-slate-100 text-smk-navy';
                dayTd.textContent = day;
                tr.appendChild(dayTd);

                const blocks = state.schedule[day] || [];
                let p = 1;
                while (p <= 12) {
                    const block = blocks.find(b => b.start === p);
                    const td = document.createElement('td');
                    td.className = 'asc-slot bg-white';

                    if (block) {
                        const span = Math.min(block.span, 13 - p);
                        td.colSpan = span;
                        const s = (block.subject || '').toUpperCase();
                        if (s === 'TND') { td.classList.add('slot-tnd'); tnd += span; }
                        else if (s === 'ASK') { td.classList.add('slot-ask'); ask += span; }
                        else if (s !== '') { td.classList.add('slot-other'); other += span; }

                        td.innerHTML = `
                            ${block.note ? `<div class="text-[10px] font-semibold text-slate-600 mb-0.5">${escapeHtml(block.note)}</div>` : ''}
                            <div class="text-sm font-extrabold text-slate-900 leading-tight">${escapeHtml(block.subject)}</div>
                            <div class="text-[11px] font-bold text-slate-700 mt-0.5">${escapeHtml(block.className)}</div>
                        `;
                        const startP = p;
                        td.onclick = () => openSlotModal(day, startP, span, block);
                        p += span;
                    } else {
                        const startP = p;
                        td.onclick = () => openSlotModal(day, startP, 1, null);
                        p += 1;
                    }
                    tr.appendChild(td);
                }
                tbody.appendChild(tr);
            });

            document.getElementById('statTnD').textContent = `${tnd} waktu`;
            document.getElementById('statASK').textContent = `${ask} waktu`;
            document.getElementById('statOther').textContent = `${other} waktu`;
            document.getElementById('statTotal').textContent = `${tnd + ask + other} waktu`;
        }

        function openSlotModal(day, start, span, block) {
            activeSlotEdit = { day, start, span };
            document.getElementById('modalSlotSubtitle').textContent = `${day} • Waktu ${span > 1 ? start + '–' + (start + span - 1) : start}`;
            document.getElementById('mSubject').value = block ? block.subject : '';
            document.getElementById('mClass').value = block ? block.className : '';
            document.getElementById('mNote').value = block ? (block.note || '') : '';
            const modal = document.getElementById('slotModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeSlotModal() {
            const modal = document.getElementById('slotModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
            activeSlotEdit = null;
        }

        function saveSlotData() {
            if (!activeSlotEdit) return;
            const { day, start, span } = activeSlotEdit;
            const subject = document.getElementById('mSubject').value.trim();
            const className = document.getElementById('mClass').value.trim();
            const note = document.getElementById('mNote').value.trim();

            state.schedule[day] = (state.schedule[day] || []).filter(b => b.start !== start);
            if (subject) {
                state.schedule[day].push({ start, span, subject, className, note });
                state.schedule[day].sort((a, b) => a.start - b.start);
            }
            saveState('Slot jadual waktu dikemas kini.');
            closeSlotModal();
            renderSchedule();
        }

        function clearSlotData() {
            if (!activeSlotEdit) return;
            const { day, start } = activeSlotEdit;
            state.schedule[day] = (state.schedule[day] || []).filter(b => b.start !== start);
            saveState('Slot dikosongkan.');
            closeSlotModal();
            renderSchedule();
        }

        function resetScheduleOnly() {
            state.schedule = getDefaultState().schedule;
            saveState('Jadual waktu ditetapkan semula kepada 32 waktu asal.');
            renderSchedule();
        }

        /* =========================================================
         * 5B. AI SCAN JADUAL WAKTU (GEMINI VISION API)
         * ========================================================= */
        let uploadedScheduleImage = null;

        function handleDragOver(e) {
            e.preventDefault();
            e.stopPropagation();
            document.getElementById('scheduleDropzone').classList.add('border-smk-gold', 'bg-amber-50');
        }
        function handleDragLeave(e) {
            e.preventDefault();
            e.stopPropagation();
            document.getElementById('scheduleDropzone').classList.remove('border-smk-gold', 'bg-amber-50');
        }
        function handleDrop(e) {
            e.preventDefault();
            e.stopPropagation();
            document.getElementById('scheduleDropzone').classList.remove('border-smk-gold', 'bg-amber-50');
            const files = e.dataTransfer?.files;
            if (files && files.length > 0) processScheduleImageFile(files[0]);
        }
        function handleScheduleImageUpload(event) {
            const file = event.target.files?.[0];
            if (file) processScheduleImageFile(file);
        }
        function processScheduleImageFile(file) {
            const validTypes = ['image/jpeg', 'image/png', 'image/webp'];
            if (!validTypes.includes(file.type)) {
                showScanMessage('Format fail tidak disokong. Sila pilih gambar JPG, PNG atau WebP.', 'error');
                return;
            }
            const reader = new FileReader();
            reader.onload = function(e) {
                const dataUrl = e.target.result;
                uploadedScheduleImage = { base64: dataUrl.split(',')[1], mimeType: file.type, fileName: file.name, dataUrl };
                document.getElementById('scanPreviewImg').src = dataUrl;
                document.getElementById('scanFileName').textContent = file.name;
                document.getElementById('scanStatusText').textContent = 'Gambar dimuat naik. Memulakan imbasan AI...';
                document.getElementById('scanPreviewArea').classList.remove('hidden');
                document.getElementById('scanResultBox').classList.add('hidden');
                runScheduleAiScan();
            };
            reader.readAsDataURL(file);
        }
        function clearUploadedScheduleImage() {
            uploadedScheduleImage = null;
            document.getElementById('scheduleImageInput').value = '';
            document.getElementById('scanPreviewImg').src = '';
            document.getElementById('scanPreviewArea').classList.add('hidden');
            document.getElementById('scanLoadingBox').classList.add('hidden');
            document.getElementById('scanResultBox').classList.add('hidden');
            showToast('Gambar jadual dipadam.');
        }
        function showScanMessage(text, type = 'success') {
            const box = document.getElementById('scanResultBox');
            box.className = 'rounded-lg px-3.5 py-2.5 text-xs font-medium border ' + (type === 'error' ? 'bg-red-50 border-red-200 text-red-900' : 'bg-emerald-50 border-emerald-200 text-emerald-900');
            box.textContent = text;
        }
        function mapTimeToPeriodStart(masaMula) {
            if (!masaMula) return null;
            const c = String(masaMula).replace(/\s+/g, '').replace('.', ':').toLowerCase();
            if (c.includes('12:30')) return 1;
            if (c.includes('1:10') || c.includes('13:10')) return 2;
            if (c.includes('1:40') || c.includes('13:40')) return 3;
            if (c.includes('2:10') || c.includes('14:10')) return 4;
            if (c.includes('2:40') || c.includes('14:40')) return 5;
            if (c.includes('3:10') || c.includes('15:10') || c.includes('3:20') || c.includes('15:20')) return 6;
            if (c.includes('3:50') || c.includes('15:50')) return 7;
            if (c.includes('4:20') || c.includes('16:20')) return 8;
            if (c.includes('4:50') || c.includes('16:50')) return 9;
            if (c.includes('5:20') || c.includes('17:20')) return 10;
            if (c.includes('5:50') || c.includes('17:50')) return 11;
            if (c.includes('6:20') || c.includes('18:20')) return 12;
            return null;
        }
        async function fetchWithBackoff(url, options, maxRetries = 3) {
            let delay = 1000;
            for (let i = 0; i <= maxRetries; i++) {
                const res = await fetch(url, options);
                if (res.ok) return res;
                if (i < maxRetries && (res.status === 429 || res.status >= 500)) {
                    await new Promise(r => setTimeout(r, delay));
                    delay *= 2;
                    continue;
                }
                throw new Error(`HTTP ${res.status}`);
            }
        }
        async function runScheduleAiScan() {
            if (!uploadedScheduleImage) return;
            const loadingBox = document.getElementById('scanLoadingBox');
            const btn = document.getElementById('btnRunAiScan');
            const statusText = document.getElementById('scanStatusText');
            loadingBox.classList.remove('hidden');
            document.getElementById('scanResultBox').classList.add('hidden');
            btn.disabled = true;
            btn.classList.add('opacity-60');
            statusText.textContent = 'Sedang mengekstrak slot jadual...';

            try {
                const apiKey = "";
                const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;
                const prompt = `Analisis gambar jadual waktu persekolahan Malaysia ini. Ekstrak SEMUA slot mengajar:
- "hari": "ISNIN", "SELASA", "RABU", "KHAMIS", atau "JUMAAT"
- "masa_mula": masa mula (contoh "1:10")
- "masa_tamat": masa tamat (contoh "2:10")
- "waktu_mula": nombor waktu 1 hingga 12
- "bilangan_waktu": bilangan waktu dicantumkan (biasanya 1 atau 2)
- "subjek": ringkasan subjek (contoh "TnD", "ASK")
- "kelas": nama kelas (contoh "1 ALFA", "2 KAA")
- "nota": nota masa khas jika ada, selain itu ""`;
                const payload = {
                    contents: [{
                        role: "user",
                        parts: [{ text: prompt }, { inlineData: { mimeType: uploadedScheduleImage.mimeType, data: uploadedScheduleImage.base64 } }]
                    }],
                    generationConfig: {
                        responseMimeType: "application/json",
                        responseSchema: {
                            type: "ARRAY",
                            items: {
                                type: "OBJECT",
                                properties: {
                                    hari: { type: "STRING" },
                                    masa_mula: { type: "STRING" },
                                    masa_tamat: { type: "STRING" },
                                    waktu_mula: { type: "INTEGER" },
                                    bilangan_waktu: { type: "INTEGER" },
                                    subjek: { type: "STRING" },
                                    kelas: { type: "STRING" },
                                    nota: { type: "STRING" }
                                },
                                required: ["hari", "subjek", "kelas"]
                            }
                        }
                    }
                };
                const response = await fetchWithBackoff(apiUrl, { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(payload) });
                const result = await response.json();
                const rawText = result?.candidates?.[0]?.content?.parts?.[0]?.text;
                if (!rawText) throw new Error('Tiada data JSON dikembalikan oleh AI.');
                const slots = JSON.parse(rawText);
                const newSchedule = { 'ISNIN': [], 'SELASA': [], 'RABU': [], 'KHAMIS': [], 'JUMAAT': [] };
                let count = 0;
                slots.forEach(item => {
                    const dayKey = String(item.hari || '').toUpperCase().trim();
                    if (!newSchedule[dayKey]) return;
                    let startP = Number(item.waktu_mula);
                    if (!startP || startP < 1 || startP > 12) startP = mapTimeToPeriodStart(item.masa_mula) || 1;
                    const spanP = Math.max(1, Math.min(4, Number(item.bilangan_waktu) || 2));
                    const subject = String(item.subjek || '').trim();
                    const className = String(item.kelas || '').trim().toUpperCase();
                    const note = String(item.nota || '').trim();
                    if (subject) {
                        newSchedule[dayKey].push({ start: startP, span: spanP, subject, className, note });
                        count++;
                    }
                });
                DAYS.forEach(d => newSchedule[d].sort((a, b) => a.start - b.start));
                if (count === 0) throw new Error('Tiada slot subjek sah ditemui.');
                state.schedule = newSchedule;
                saveState(`Berjaya! ${count} slot jadual dikemas kini.`);
                renderSchedule();
                statusText.textContent = `Selesai! ${count} slot diekstrak.`;
                showScanMessage(`✅ Berjaya! ${count} slot jadual waktu telah dimasukkan dan disimpan.`);
            } catch (err) {
                statusText.textContent = 'Imbasan gagal.';
                showScanMessage(`❌ Gagal mengimbas: ${err.message}`, 'error');
            } finally {
                loadingBox.classList.add('hidden');
                btn.disabled = false;
                btn.classList.remove('opacity-60');
            }
        }

        /* =========================================================
         * 6. ENJIN PENJANAAN eRPH (AUTO-GENERATE)
         * ========================================================= */
        function autoResizeTextarea(el) {
            if (!el) return;
            el.style.height = 'auto';
            el.style.height = (el.scrollHeight + 2) + 'px';
        }

        function autoResizeAllTextareas() {
            document.querySelectorAll('textarea.rph-edit').forEach(autoResizeTextarea);
        }

        function getDateForWeekDay(weekNum, dayName) {
            const meta = WEEK_META.find(w => w.m === weekNum);
            if (!meta) return '2027-01-01';
            const d = new Date(meta.start + 'T00:00:00');
            d.setDate(d.getDate() + (DAY_OFFSET[dayName] || 0));
            return d.toISOString().split('T')[0];
        }

        function resolveTnDContent(weekNum, className) {
            if (weekNum === 1) return { bab: 'Program Minggu Pertama Persekolahan', topik: 'Orientasi TnD & Pengenalan PBP', sp: '-', akt: 'Aktiviti JERI & pembentukan kumpulan projek' };
            if (weekNum === 6) return { bab: 'CUTI PERAYAAN', topik: 'CUTI TAHUN BAHARU CINA & CUTI TAMBAHAN KPM', sp: '-', akt: 'Tiada aktiviti PdP' };
            if (weekNum === 15) return { bab: 'PENTAKSIRAN', topik: 'Ujian Pertengahan Tahun (UPT) Tingkatan 1, 2 & 3', sp: '-', akt: 'Pelaksanaan UPT' };
            if (weekNum === 19) return { bab: 'CUTI PERAYAAN', topik: 'CUTI HARI RAYA KORBAN & WESAK', sp: '-', akt: 'Tiada aktiviti PdP' };
            if (weekNum === 35) return { bab: 'PENTAKSIRAN', topik: 'Ujian Akhir Tahun (UAT) Tingkatan 1, 2 & 3', sp: '-', akt: 'Pelaksanaan UAT' };
            if (weekNum >= 36) {
                const postMap = {
                    36: ['PBD Projek 3.0', 'Pentaksiran Bilik Darjah Projek 3.0', 'TP1–TP4', 'Demonstrasi, refleksi kendiri & penilaian rakan sebaya'],
                    37: ['Pasca UAT', 'Persediaan Pameran / Karnival Projek TnD', '-', 'Penyediaan poster & bahan pameran'],
                    38: ['Pameran Projek', 'Karnival / Pameran Projek TnD Tingkatan 1', '-', 'Gallery Walk & penilaian pelawat'],
                    39: ['Cuti Perayaan', 'Cuti Hari Deepavali & Tambahan KPM (27–29 Okt)', '-', 'Pengukuhan kendiri'],
                    40: ['Pemulihan & Pengayaan', 'Aktiviti Pemulihan dan Pengayaan', 'TP1–TP4', 'Pembelajaran terbeza'],
                    41: ['Pengukuhan', 'Pemurnian Portfolio Digital', '-', 'Kemaskini storan awan'],
                    42: ['Pelaporan PBD', 'Pengurusan dan Pelaporan PBD TnD', '-', 'Muktamadkan TP murid'],
                    43: ['Pengurusan Akhir Tahun', 'Pengurusan Bengkel / Makmal & Inventori', '-', 'Semakan peralatan'],
                    44: ['Penutupan Sesi', 'Refleksi Keseluruhan & Penutupan Sesi 2027', '-', 'Penutupan sesi 2027']
                };
                const item = postMap[weekNum];
                return { bab: item[0], topik: item[1], sp: item[2], akt: item[3] };
            }

            let phaseIdx = 0, unitIdx = 0;
            for (let p = 1; p <= 3; p++) {
                const idx = PHASE_WEEKS[p].indexOf(weekNum);
                if (idx !== -1) { phaseIdx = p - 1; unitIdx = idx; break; }
            }
            const rot = state.rotations[className] || [1, 2, 3];
            const proj = TND_PROJECTS[rot[phaseIdx] || 1];
            const unit = proj.units[unitIdx % proj.units.length];
            return { bab: `${proj.name} (${proj.bidang})`, topik: unit.sk, sp: unit.sp, akt: unit.akt };
        }

        function buildDefaultRPH(weekNum, day, block) {
            const isASK = (block.subject || '').toUpperCase() === 'ASK';
            const dateStr = getDateForWeekDay(weekNum, day);
            const tStart = PERIOD_TIMES[block.start] ? PERIOD_TIMES[block.start][0] : '1:10 ptg';
            const endP = block.start + (block.span || 1) - 1;
            const tEnd = PERIOD_TIMES[endP] ? PERIOD_TIMES[endP][1] : '2:10 ptg';
            const masaStr = block.note ? block.note : `${tStart} – ${tEnd}`;
            const content = isASK ? (ASK_RPT[weekNum] || ASK_RPT[2]) : resolveTnDContent(weekNum, block.className);
            const isCuti = content.bab === 'CUTI PERAYAAN';

            return {
                minggu: weekNum,
                tarikh: dateStr,
                tingkatan: isASK ? '2' : '1',
                kelas: block.className,
                masa: masaStr,
                subjek: isASK ? 'Asas Sains Komputer (ASK)' : 'Teknologi dan Digital (TnD)',
                bab: content.bab,
                topik: content.topik,
                sp: content.sp,
                emk: isASK ? 'Teknologi Maklumat dan Komunikasi' : 'Kreativiti, Inovasi & Fasih Digital',
                nilai: isASK ? 'Berdikari & Bekerjasama' : 'Bekerjasama & Beretika',
                lo: isCuti ? '-' : `Murid dapat memahami dan mengaplikasikan konsep bagi topik ${content.topik} dengan baik.`,
                sc1: isCuti ? '-' : `1. Menyatakan konsep asas berkaitan ${content.topik}.`,
                sc2: isCuti ? '-' : `2. Melaksanakan aktiviti: ${content.akt}.`,
                sc3: isCuti ? '-' : `3. Membuat semakan kendiri / penilaian rakan sebaya (AfL) mengikut kriteria.`,
                vocab: isASK ? 'nombor, algoritma, kod arahan' : 'projek, PBP, digital, inovasi',
                sumber: isASK ? 'Buku Teks, Komputer/Laptop, Lembaran Kerja' : 'Buku Teks TnD, Bahan Bercetak, Peralatan Bengkel/Makmal, Internet',
                pemula: isCuti
                    ? 'TIADA PdP (Cuti Umum / Cuti Tambahan KPM).'
                    : `1. Guru meminta murid memberikan pendapat pantas (share-your-view / name jar) untuk mengimbas pembelajaran terdahulu.\n2. Guru menerangkan Objektif Pembelajaran (LO) dan Kriteria Kejayaan (SC1, SC2, SC3).`,
                aktiviti: isCuti
                    ? 'TIADA PdP.'
                    : `Aktiviti 1 (Berpasangan / Penerangan)\n1. Guru membimbing konsep utama menggunakan slaid / tunjuk cara.\n2. Murid membincangkan dapatan dan merujuk buku teks / peta i-Think.\n3. Perbincangan LO dan SC1 (AfL - soal jawab lisan).\n\nAktiviti 2 (Berkumpulan - Differentiation Produk & Proses)\n1. ${content.akt}.\n2. Kumpulan aras rendah diberi bimbingan berstruktur; aras sederhana/tinggi menyelesaikan cabaran lanjutan.\n3. Wakil kumpulan membentangkan hasil kerja (Gallery Walk / Show Your View) dan semakan rakan sebaya.\n4. Guru menyemak LO dan SC2.`,
                penutup: isCuti
                    ? '-'
                    : `1. Guru memberikan penghargaan kepada murid yang memberikan kerjasama baik.\n2. Guru dan murid menyemak semula pencapaian LO, SC1, SC2 dan SC3 serta merumuskan isi pelajaran.`,
                refleksi: isCuti ? '-' : 'PdP berjalan dengan lancar. ___% murid dapat menguasai objektif pembelajaran.',
                susulan: 'Lembaran kerja',
                pemulihan: 'Guru Muda (peer coaching)',
                pengukuhan: 'Buku rujukan / Latihan',
                pengayaan: 'Modul Hebat / Cabaran Tambahan'
            };
        }

        function populateWeekDropdown() {
            const sel = document.getElementById('weekSelect');
            sel.innerHTML = '';
            WEEK_META.forEach(w => {
                const opt = document.createElement('option');
                opt.value = w.m;
                opt.textContent = `Minggu ${w.m} (${w.range})${w.special === 'CUTI' ? ' — CUTI' : ''}`;
                if (w.m === state.selectedWeek) opt.selected = true;
                sel.appendChild(opt);
            });
        }

        function onWeekChange() {
            state.selectedWeek = parseInt(document.getElementById('weekSelect').value);
            saveState();
            renderRPHWeek();
        }

        function stepWeek(delta) {
            const next = Math.max(1, Math.min(44, state.selectedWeek + delta));
            state.selectedWeek = next;
            document.getElementById('weekSelect').value = next;
            saveState();
            renderRPHWeek();
        }

        function regenerateCurrentWeek() {
            const w = state.selectedWeek;
            Object.keys(state.rphEdits).forEach(k => {
                if (k.startsWith(`${w}_`)) delete state.rphEdits[k];
            });
            saveState(`Semua RPH Minggu ${w} telah dijana semula.`);
            renderRPHWeek();
        }

        function regenerateSingleCard(key) {
            delete state.rphEdits[key];
            saveState('Kad RPH dijana semula.');
            renderRPHWeek();
        }

        function updateRphField(key, field, el, weekNum, day, blockJson, mirrorId) {
            const value = el.value;
            if (!state.rphEdits[key]) {
                state.rphEdits[key] = buildDefaultRPH(weekNum, day, JSON.parse(decodeURIComponent(blockJson)));
            }
            state.rphEdits[key][field] = value;
            if (mirrorId) {
                const mirrorEl = document.getElementById(mirrorId);
                if (mirrorEl) mirrorEl.textContent = value;
            }
            if (el.tagName === 'TEXTAREA') autoResizeTextarea(el);
            saveState();
        }

        function renderRPHWeek() {
            const w = state.selectedWeek;
            const meta = WEEK_META.find(x => x.m === w) || WEEK_META[0];
            const banner = document.getElementById('weekBanner');
            const container = document.getElementById('rphCardsContainer');

            banner.innerHTML = `
                <div>
                    <div class="text-sm font-extrabold text-smk-navy">Minggu ${meta.m} &bull; ${meta.range}</div>
                    <div class="text-xs text-slate-600 mt-0.5">${meta.note ? '📌 ' + meta.note : 'Sesi PdP biasa mengikut jadual waktu 32 waktu.'}</div>
                </div>
                <div class="text-xs font-semibold px-3 py-1.5 rounded-lg self-start sm:self-auto ${meta.special === 'CUTI' ? 'bg-red-100 text-red-800' : 'bg-blue-50 text-blue-800'}">
                    ${meta.special === 'CUTI' ? 'Minggu Cuti' : 'Sedia Disunting & Cetak PDF'}
                </div>
            `;

            container.innerHTML = '';
            let cardCount = 0;

            DAYS.forEach(day => {
                const blocks = state.schedule[day] || [];
                blocks.forEach(block => {
                    if (!block.subject) return;
                    cardCount++;
                    const key = `${w}_${day}_${block.start}`;
                    const data = state.rphEdits[key] || buildDefaultRPH(w, day, block);
                    const blockEncoded = encodeURIComponent(JSON.stringify(block));
                    const masaParts = String(data.masa || '').split(/\s*[–-]\s*/);
                    const masaMula = masaParts[0] || data.masa || '-';
                    const masaTamat = masaParts[1] || '-';

                    const card = document.createElement('article');
                    card.className = 'rph-card bg-white rounded-2xl md:rounded-xl shadow-sm border border-slate-200 p-3.5 sm:p-6';

                    card.innerHTML = `
                        <div class="no-print flex flex-wrap items-center justify-between gap-2 mb-3 pb-2.5 border-b border-slate-100">
                            <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg text-xs font-bold ${data.subjek.includes('ASK') ? 'bg-amber-100 text-amber-900' : 'bg-blue-100 text-blue-900'}">
                                ${day} &bull; ${data.kelas} &bull; ${data.masa}
                            </span>
                            <button onclick="regenerateSingleCard('${key}')" class="px-2.5 py-1.5 text-[11px] font-bold rounded-lg border border-slate-300 bg-slate-50 hover:bg-amber-50 hover:border-amber-300 transition cursor-pointer">
                                🔄 Jana Semula
                            </button>
                        </div>

                        <div class="rph-header-band text-center font-extrabold text-sm sm:text-base tracking-wide uppercase">
                            RANCANGAN MENGAJAR
                        </div>

                        <table class="rph-table">
                            <tr>
                                <td class="rph-label w-[15%]">MINGGU</td>
                                <td class="w-[18%] font-bold">${data.minggu}</td>
                                <td class="rph-label w-[15%]">TARIKH</td>
                                <td class="w-[52%]" colspan="3">${data.tarikh}</td>
                            </tr>
                            <tr>
                                <td class="rph-label">TINGKATAN</td>
                                <td class="font-bold">${data.tingkatan}</td>
                                <td class="rph-label">MASA MULA :</td>
                                <td class="w-[17%]">${escapeHtml(masaMula)}</td>
                                <td class="rph-label w-[15%]">TAMAT :</td>
                                <td class="w-[20%]">${escapeHtml(masaTamat)}</td>
                            </tr>
                            <tr>
                                <td class="rph-label">NAMA KELAS</td>
                                <td class="font-bold">${escapeHtml(data.kelas)}</td>
                                <td class="rph-label">BAB :</td>
                                <td colspan="3">${escapeHtml(data.bab)}</td>
                            </tr>
                            <tr>
                                <td class="rph-label">MATA PELAJARAN :</td>
                                <td colspan="2" class="font-bold">${escapeHtml(data.subjek)}</td>
                                <td class="rph-label">TOPIK :</td>
                                <td colspan="2">
                                    <input class="rph-edit font-semibold" value="${escapeAttr(data.topik)}" oninput="updateRphField('${key}','topik',this,${w},'${day}','${blockEncoded}','m_${key}_topik')">
                                    <div class="print-text font-semibold" id="m_${key}_topik">${escapeHtml(data.topik)}</div>
                                </td>
                            </tr>
                            <tr>
                                <td class="rph-label">KOD STANDARD PEMBELAJARAN</td>
                                <td colspan="5">
                                    <textarea rows="1" class="rph-edit" oninput="updateRphField('${key}','sp',this,${w},'${day}','${blockEncoded}','m_${key}_sp')">${escapeHtml(data.sp)}</textarea>
                                    <div class="print-text" id="m_${key}_sp">${escapeHtml(data.sp)}</div>
                                </td>
                            </tr>
                            <tr>
                                <td class="rph-label">HUBUNGAN MERENTAS KURIKULUM:</td>
                                <td colspan="2">
                                    <input class="rph-edit" value="${escapeAttr(data.emk)}" oninput="updateRphField('${key}','emk',this,${w},'${day}','${blockEncoded}','m_${key}_emk')">
                                    <div class="print-text" id="m_${key}_emk">${escapeHtml(data.emk)}</div>
                                </td>
                                <td class="rph-label">NILAI MURNI :</td>
                                <td colspan="2">
                                    <input class="rph-edit" value="${escapeAttr(data.nilai)}" oninput="updateRphField('${key}','nilai',this,${w},'${day}','${blockEncoded}','m_${key}_nilai')">
                                    <div class="print-text" id="m_${key}_nilai">${escapeHtml(data.nilai)}</div>
                                </td>
                            </tr>
                            <tr>
                                <td class="rph-label">ASPIRASI MURID</td>
                                <td colspan="5" class="text-[11px]">
                                    <span class="mr-3 inline-block">☑ PENGETAHUAN</span>
                                    <span class="mr-3 inline-block">☑ KEMAHIRAN BERFIKIR</span>
                                    <span class="mr-3 inline-block">☐ KEMAHIRAN DWIBAHASA</span>
                                    <span class="mr-3 inline-block">☐ ETIKA DAN KEROHANIAN</span>
                                    <span class="inline-block">☐ IDENTITI NASIONAL</span>
                                </td>
                            </tr>
                            <tr>
                                <td class="rph-label" colspan="3">OBJEKTIF PEMBELAJARAN</td>
                                <td class="rph-label" colspan="3">Kriteria Kejayaan: Diakhir pembelajaran murid dapat</td>
                            </tr>
                            <tr>
                                <td colspan="3">
                                    <div class="font-bold text-[11px] mb-1">Murid dapat:</div>
                                    <textarea rows="2" class="rph-edit" oninput="updateRphField('${key}','lo',this,${w},'${day}','${blockEncoded}','m_${key}_lo')">${escapeHtml(data.lo)}</textarea>
                                    <div class="print-text" id="m_${key}_lo">${escapeHtml(data.lo)}</div>
                                </td>
                                <td colspan="3" class="space-y-1">
                                    <div>
                                        <input class="rph-edit" value="${escapeAttr(data.sc1)}" oninput="updateRphField('${key}','sc1',this,${w},'${day}','${blockEncoded}','m_${key}_sc1')">
                                        <div class="print-text" id="m_${key}_sc1">${escapeHtml(data.sc1)}</div>
                                    </div>
                                    <div>
                                        <input class="rph-edit" value="${escapeAttr(data.sc2)}" oninput="updateRphField('${key}','sc2',this,${w},'${day}','${blockEncoded}','m_${key}_sc2')">
                                        <div class="print-text" id="m_${key}_sc2">${escapeHtml(data.sc2)}</div>
                                    </div>
                                    <div>
                                        <input class="rph-edit" value="${escapeAttr(data.sc3)}" oninput="updateRphField('${key}','sc3',this,${w},'${day}','${blockEncoded}','m_${key}_sc3')">
                                        <div class="print-text" id="m_${key}_sc3">${escapeHtml(data.sc3)}</div>
                                    </div>
                                </td>
                            </tr>
                            <tr>
                                <td class="rph-label">KONSEP / PERBENDAHARAN KATA UTAMA:</td>
                                <td colspan="2">
                                    <input class="rph-edit" value="${escapeAttr(data.vocab)}" oninput="updateRphField('${key}','vocab',this,${w},'${day}','${blockEncoded}','m_${key}_vocab')">
                                    <div class="print-text" id="m_${key}_vocab">${escapeHtml(data.vocab)}</div>
                                </td>
                                <td class="rph-label">SUMBER</td>
                                <td colspan="2">
                                    <input class="rph-edit" value="${escapeAttr(data.sumber)}" oninput="updateRphField('${key}','sumber',this,${w},'${day}','${blockEncoded}','m_${key}_sumber')">
                                    <div class="print-text" id="m_${key}_sumber">${escapeHtml(data.sumber)}</div>
                                </td>
                            </tr>
                        </table>

                        <!-- Classic 3-Column RANGKA PENGAJARAN Table (Matches _rph minggu 9_2.pdf Exactly) -->
                        <table class="rph-table" style="border-top: none;">
                            <tr class="rph-subband">
                                <th class="text-left" style="width: 25%;">RANGKA PENGAJARAN</th>
                                <th class="text-left" style="width: 55%;">AKTIVITI / PELAKSANAAN</th>
                                <th class="text-left" style="width: 20%;">IMPAK / REFLEKSI</th>
                            </tr>
                            <tr>
                                <td class="rph-checklist-cell">
                                    <div class="font-bold text-xs text-slate-900 mb-1">Pemula</div>
                                    <div>• aktiviti untuk menarik minat murid (Aktiviti Pemula)</div>
                                    <div>• memaklumkan kepada murid tentang objektif pembelajaran</div>
                                    <div>• merangsang ingatan terhadap pembelajaran terdahulu</div>
                                </td>
                                <td>
                                    <textarea rows="3" class="rph-edit" oninput="updateRphField('${key}','pemula',this,${w},'${day}','${blockEncoded}','m_${key}_pemula')">${escapeHtml(data.pemula)}</textarea>
                                    <div class="print-text" id="m_${key}_pemula">${escapeHtml(data.pemula)}</div>
                                </td>
                                <td rowspan="3">
                                    <textarea rows="6" class="rph-edit" oninput="updateRphField('${key}','refleksi',this,${w},'${day}','${blockEncoded}','m_${key}_refleksi')">${escapeHtml(data.refleksi)}</textarea>
                                    <div class="print-text" id="m_${key}_refleksi">${escapeHtml(data.refleksi)}</div>
                                </td>
                            </tr>
                            <tr>
                                <td class="rph-checklist-cell">
                                    <div class="font-bold text-xs text-slate-900 mb-1">Aktiviti Utama</div>
                                    <div>• penerangan kandungan pembelajaran dan tunjuk cara</div>
                                    <div>• contoh</div>
                                    <div>• peluang membuat latihan</div>
                                    <div>• bimbingan dan maklum balas berterusan</div>
                                    <div>• memenuhi pelbagai gaya pembelajaran</div>
                                    <div>• cabaran bersesuaian untuk semua murid</div>
                                    <div>• peluang untuk belajar secara kolaboratif</div>
                                    <div>• bimbingan dan maklum balas berterusan (Pentaksiran untuk Pembelajaran-AfL)</div>
                                </td>
                                <td>
                                    <textarea rows="7" class="rph-edit" oninput="updateRphField('${key}','aktiviti',this,${w},'${day}','${blockEncoded}','m_${key}_aktiviti')">${escapeHtml(data.aktiviti)}</textarea>
                                    <div class="print-text" id="m_${key}_aktiviti">${escapeHtml(data.aktiviti)}</div>
                                </td>
                            </tr>
                            <tr>
                                <td class="rph-checklist-cell">
                                    <div class="font-bold text-xs text-slate-900 mb-1">Penutup</div>
                                    <div>• Refleksi kajian dan penilaian pembelajaran</div>
                                    <div>• Akan datang: kenal pasti langkah-langkah seterusnya</div>
                                    <div>• Aktiviti penutup</div>
                                </td>
                                <td>
                                    <textarea rows="3" class="rph-edit" oninput="updateRphField('${key}','penutup',this,${w},'${day}','${blockEncoded}','m_${key}_penutup')">${escapeHtml(data.penutup)}</textarea>
                                    <div class="print-text" id="m_${key}_penutup">${escapeHtml(data.penutup)}</div>
                                </td>
                            </tr>
                        </table>

                        <!-- Footer Table -->
                        <table class="rph-table" style="border-top: none;">
                            <tr>
                                <td class="rph-label" style="width: 25%;">TINDAKAN SUSULAN MURID:</td>
                                <td class="rph-label" style="width: 25%;">PEMULIHAN:</td>
                                <td class="rph-label" style="width: 25%;">PENGUKUHAN:</td>
                                <td class="rph-label" style="width: 25%;">PENGAYAAN:</td>
                            </tr>
                            <tr>
                                <td>
                                    <input class="rph-edit" value="${escapeAttr(data.susulan)}" oninput="updateRphField('${key}','susulan',this,${w},'${day}','${blockEncoded}','m_${key}_susulan')">
                                    <div class="print-text" id="m_${key}_susulan">${escapeHtml(data.susulan)}</div>
                                </td>
                                <td>
                                    <input class="rph-edit" value="${escapeAttr(data.pemulihan)}" oninput="updateRphField('${key}','pemulihan',this,${w},'${day}','${blockEncoded}','m_${key}_pemulihan')">
                                    <div class="print-text" id="m_${key}_pemulihan">${escapeHtml(data.pemulihan)}</div>
                                </td>
                                <td>
                                    <input class="rph-edit" value="${escapeAttr(data.pengukuhan)}" oninput="updateRphField('${key}','pengukuhan',this,${w},'${day}','${blockEncoded}','m_${key}_pengukuhan')">
                                    <div class="print-text" id="m_${key}_pengukuhan">${escapeHtml(data.pengukuhan)}</div>
                                </td>
                                <td>
                                    <input class="rph-edit" value="${escapeAttr(data.pengayaan)}" oninput="updateRphField('${key}','pengayaan',this,${w},'${day}','${blockEncoded}','m_${key}_pengayaan')">
                                    <div class="print-text" id="m_${key}_pengayaan">${escapeHtml(data.pengayaan)}</div>
                                </td>
                            </tr>
                        </table>
                    `;
                    container.appendChild(card);
                });
            });

            if (cardCount === 0) {
                container.innerHTML = `<div class="bg-white rounded-xl p-8 text-center text-slate-500 border border-slate-200">Tiada slot jadual waktu ditemui. Sila tambah slot di Tab Jadual Waktu.</div>`;
            } else {
                setTimeout(autoResizeAllTextareas, 30);
            }
        }

        function escapeHtml(str) {
            return String(str || '').replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');
        }
        function escapeAttr(str) {
            return String(str || '').replace(/&/g, '&amp;').replace(/"/g, '&quot;').replace(/</g, '&lt;').replace(/>/g, '&gt;');
        }

        function initUI() {
            populateWeekDropdown();
            switchTab(state.activeTab || 'tab-rph');
        }

        window.addEventListener('resize', () => {
            if (state.activeTab === 'tab-rph') autoResizeAllTextareas();
        });
        window.onload = initUI;
    </script>
</body>
</html>