https://github.com/zowamanzwm/-/blob/<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>倉庫進出貨條碼掃描核對系統（多出貨單支援版）</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>
    <script src="https://unpkg.com/lucide@latest"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;900&family=Noto+Sans+TC:wght@400;500;700;900&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', 'Noto Sans TC', sans-serif;
            background-color: #f1f5f9;
            -webkit-tap-highlight-color: transparent;
        }
        #reader {
            width: 100%;
            border: none !important;
            border-radius: 0.75rem;
            overflow: hidden;
            background: #0f172a;
        }
        #reader video {
            object-fit: cover !important;
            border-radius: 0.75rem;
            max-height: 24dvh;
        }
        #reader__dashboard_section_csr span,
        #reader__dashboard_section_swaplink {
            display: none !important;
        }
        @keyframes pop-in {
            0% { transform: scale(0.96); opacity: 0.85; }
            100% { transform: scale(1); opacity: 1; }
        }
        .pop-animate {
            animation: pop-in 0.2s ease-out;
        }
        @keyframes cooldown-shrink {
            from { width: 100%; }
            to { width: 0%; }
        }
        .cooldown-bar-active {
            animation: cooldown-shrink 2s linear forwards;
        }
    </style>
</head>
<body class="min-h-dvh pb-10 text-slate-900">

    <!-- 主導航與模式切換 -->
    <header class="bg-slate-900 text-white sticky top-0 z-40 shadow-md border-b border-slate-700">
        <div class="max-w-3xl mx-auto px-3 py-2">
            <div class="flex items-center justify-between gap-2 mb-1.5">
                    <h1 class="text-sm sm:text-base font-black tracking-wide truncate">倉庫進出貨條碼掃描核對</h1>
                </div>
                <div class="flex items-center gap-1.5 shrink-0">
                    <button onclick="openBackupRestoreModal()" class="flex items-center gap-1 px-2.5 py-1.5 rounded-lg bg-amber-500 hover:bg-amber-400 text-slate-950 text-[11px] font-black shadow-sm transition">
                        <i data-lucide="database-backup" class="w-3.5 h-3.5"></i>
                        <span>備份/還原</span>
                    </button>
                    <span id="modeBadge" class="hidden sm:inline-block px-2 py-1 rounded-lg text-[11px] font-black bg-emerald-100 text-emerald-800">📤 出貨核對</span>
                    <button onclick="toggleSound()" class="flex items-center gap-1 px-2 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-[11px] font-bold border border-slate-700 transition">
                        <i data-lucide="volume-2" id="soundIcon" class="w-3.5 h-3.5 text-emerald-400"></i>
                        <span id="soundText">音效開</span>
                    </button>
                </div>
            </div>

            <!-- 雙分頁切換：「📤 出貨核對（多單）」與「📥 入庫登記」 -->
            <div class="grid grid-cols-2 gap-1.5 bg-slate-800 p-1 rounded-xl border border-slate-700">
                <button id="tabOutboundBtn" onclick="switchMode('outbound')" class="py-2 px-2.5 rounded-lg font-black text-xs sm:text-sm flex items-center justify-center gap-1.5 transition bg-emerald-600 text-white shadow">
                    <span>📤 出貨核對（多單）</span>
                </button>
                <button id="tabInboundBtn" onclick="switchMode('inbound')" class="py-2 px-2.5 rounded-lg font-black text-xs sm:text-sm flex items-center justify-center gap-1.5 transition text-slate-300 hover:text-white">
                    <span>📥 入庫總倉登記</span>
                </button>
            </div>
        </div>
    </header>

    <!-- 多出貨單管理列（僅在出貨模式顯示） -->
    <section id="multiOrderBar" class="bg-slate-800 text-white border-b border-slate-700 shadow-inner">
        <div class="max-w-3xl mx-auto px-3 py-2.5 space-y-2">
            <div class="flex items-center justify-between gap-2">
                <span class="text-[11px] font-black text-emerald-400 uppercase tracking-wider flex items-center gap-1">
                    <i data-lucide="folder-kanban" class="w-3.5 h-3.5"></i> 目前作業出貨單 / 案場
                </span>
                <span id="orderTotalCountBadge" class="text-[11px] font-bold text-slate-300">共 2 張單據</span>
            </div>

            <!-- 下拉選擇器 -->
            <div class="relative">
                <select id="orderSelector" onchange="switchActiveOrder(this.value)" class="w-full py-2.5 pl-3 pr-9 rounded-xl bg-slate-900 border-2 border-emerald-500/70 text-white font-black text-sm focus:outline-none focus:border-emerald-400 appearance-none">
                </select>
                <i data-lucide="chevron-down" class="w-4 h-4 text-emerald-400 absolute right-3 top-1/2 -translate-y-1/2 pointer-events-none"></i>
            </div>

            <!-- 單號操作按鈕列 -->
            <div class="grid grid-cols-3 gap-1.5">
                <button onclick="openCreateOrderModal()" class="py-2 px-2 rounded-xl bg-emerald-600 hover:bg-emerald-500 active:bg-emerald-700 text-white font-black text-xs flex items-center justify-center gap-1 transition whitespace-nowrap">
                    <i data-lucide="folder-plus" class="w-3.5 h-3.5 shrink-0"></i>
                    <span>+ 新增單號</span>
                </button>
                <button onclick="openBatchImportModal()" class="py-2 px-2 rounded-xl bg-blue-600 hover:bg-blue-500 active:bg-blue-700 text-white font-black text-xs flex items-center justify-center gap-1 transition whitespace-nowrap">
                    <i data-lucide="file-up" class="w-3.5 h-3.5 shrink-0"></i>
                    <span>匯入清單/CSV</span>
                </button>
                <button onclick="confirmDeleteCurrentOrder()" class="py-2 px-2 rounded-xl bg-rose-950/80 hover:bg-rose-900 text-rose-200 border border-rose-700/70 font-black text-xs flex items-center justify-center gap-1 transition whitespace-nowrap">
                    <i data-lucide="trash-2" class="w-3.5 h-3.5 shrink-0"></i>
                    <span>刪除目前單號</span>
                </button>
            </div>
        </div>
    </section>

    <!-- 全域狀態提示橫幅（顯示最近掃描與操作結果） -->
    <div id="toastBanner" class="max-w-3xl mx-auto px-3 mt-2.5 hidden">
        <div id="toastBox" class="rounded-xl p-3 shadow-sm border-2 flex items-center justify-between gap-2">
            <div class="flex items-center gap-2 min-w-0 flex-1">
                <i data-lucide="check-circle-2" id="toastIcon" class="w-5 h-5 shrink-0"></i>
                <div id="toastText" class="text-xs sm:text-sm font-black leading-snug">操作成功</div>
            </div>
            <div id="toastActionSlot" class="shrink-0"></div>
            <button onclick="hideToast()" class="p-1 opacity-70 hover:opacity-100 shrink-0">
                <i data-lucide="x" class="w-4 h-4"></i>
            </button>
        </div>
    </div>

    <main class="max-w-3xl mx-auto px-3 mt-2.5 space-y-3">

        <!-- 區塊一：掃描與防重複冷卻控制區 -->
        <section class="bg-white rounded-2xl shadow-sm border border-slate-200 p-3 space-y-2.5">

            <!-- 防重複冷卻計時條（成功登記後顯示 2 秒冷卻進度） -->
            <div id="cooldownContainer" class="hidden rounded-xl bg-amber-50 border border-amber-300 px-3 py-2 space-y-1">
                <div class="flex items-center justify-between text-[11px] font-black text-amber-900">
                    <span class="flex items-center gap-1">
                        <i data-lucide="shield-check" class="w-3.5 h-3.5 text-amber-600"></i>
                        <span>防重複冷卻中（可立即掃下一件不同條碼）</span>
                    </span>
                    <span id="cooldownSecondsText">2.0s</span>
                </div>
                <div class="w-full h-1.5 bg-amber-200 rounded-full overflow-hidden">
                    <div id="cooldownProgressBar" class="h-full bg-amber-500 rounded-full"></div>
                </div>
            </div>

            <!-- 型號識別卡 -->
            <div id="viewfinderCard" class="rounded-xl border-2 border-slate-300 bg-slate-50 px-3 py-2.5 transition-all">
                <div id="vfEmpty" class="text-center py-1">
                    <div class="text-xs sm:text-sm font-black text-slate-600 flex items-center justify-center gap-1.5">
                        <i data-lucide="crosshair" class="w-4 h-4 text-slate-400 shrink-0"></i>
                        <span>請瞄準條碼或使用條碼槍掃描（登記後自動重置防重複）</span>
                    </div>
                </div>

                <div id="vfDetected" class="hidden space-y-2 pop-animate">
                    <div class="flex items-start justify-between gap-2">
                        <div class="min-w-0 flex-1">
                            <div class="flex items-center gap-1.5 flex-wrap">
                                <span class="font-mono text-[11px] font-black px-2 py-0.5 rounded bg-slate-900 text-amber-400" id="vfBarcode">-</span>
                                <span class="text-[11px] font-bold text-slate-600" id="vfStockText">總倉庫存：0 台</span>
                            </div>
                            <div id="vfModelName" class="text-base sm:text-lg font-black text-slate-900 mt-1 leading-tight break-words">
                                未命名機型
                            </div>
                        </div>
                        <button onclick="openNamingModalForDetected()" class="px-2.5 py-1.5 rounded-lg bg-slate-900 hover:bg-slate-800 text-white text-xs font-black flex items-center gap-1 shrink-0">
                            <i data-lucide="pencil" class="w-3.5 h-3.5"></i>
                            <span>命名</span>
                        </button>
                    </div>

                    <!-- 出貨核對模式專屬狀態列 + 一鍵加入本單防呆 -->
                    <div id="vfOutboundStatus" class="hidden rounded-lg px-2.5 py-2 font-black text-xs sm:text-sm flex items-center justify-between gap-2 flex-wrap">
                        <span id="vfOutboundStatusText">✅ 符合出貨單</span>
                        <button id="vfQuickAddOrderBtn" onclick="quickAddDetectedToCurrentOrder()" class="hidden px-2.5 py-1 rounded-lg bg-white text-rose-700 hover:bg-rose-50 font-black text-xs shadow-sm shrink-0">
                            + 加入此出貨單
                        </button>
                    </div>
                </div>
            </div>

            <!-- 相機畫面容器 -->
            <div id="cameraWrapper" class="hidden relative">
                <div id="reader" class="w-full max-h-[24dvh]"></div>
                <div class="flex items-center justify-between mt-1.5 px-1">
                    <span class="text-[11px] font-bold text-slate-500">瞄準條碼帶入後，按下方綠色/藍色確認鈕登記</span>
                    <button id="switchCamBtn" onclick="switchCamera()" class="hidden text-[11px] font-bold text-slate-700 bg-slate-100 hover:bg-slate-200 px-2.5 py-1 rounded-lg flex items-center gap-1">
                        <i data-lucide="refresh-cw" class="w-3 h-3"></i> 切換前後鏡頭
                    </button>
                </div>
            </div>

            <!-- 確認登記 (+1) 快門按鈕 + 復原上一筆 -->
            <div class="grid grid-cols-3 gap-2">
                <button id="shutterBtn" onclick="confirmRegisterScanned()" disabled class="col-span-2 py-3.5 px-2.5 rounded-xl bg-slate-300 text-slate-700 font-black text-xs sm:text-sm shadow-sm flex items-center justify-center gap-1.5 transition cursor-not-allowed whitespace-nowrap">
                    <i data-lucide="check-circle-2" class="w-4 h-4 shrink-0"></i>
                    <span id="shutterBtnText">✅ 確認出貨登記（+1）</span>
                </button>

                <button id="undoLastBtn" onclick="undoLastAction()" disabled class="py-3.5 px-2 rounded-xl bg-slate-100 text-slate-600 font-black text-xs sm:text-sm border border-slate-200 flex items-center justify-center gap-1 transition cursor-not-allowed whitespace-nowrap">
                    <i data-lucide="undo-2" class="w-4 h-4 shrink-0"></i>
                    <span>復原上一筆</span>
                </button>
            </div>

            <!-- 開啟/關閉鏡頭 與 實體條碼槍/手動輸入框 -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 pt-1.5 border-t border-slate-100">
                <button id="toggleCameraBtn" onclick="toggleCamera()" class="w-full py-2.5 px-3 rounded-xl bg-amber-500 hover:bg-amber-400 active:bg-amber-600 text-slate-950 font-black text-sm shadow-sm flex items-center justify-center gap-1.5 transition">
                    <i data-lucide="camera" id="cameraBtnIcon" class="w-4 h-4"></i>
                    <span id="cameraBtnText">開啟手機鏡頭掃描</span>
                </button>

                <form onsubmit="handleManualBarcodeSubmit(event)" class="flex gap-1.5">
                    <input type="text" id="manualBarcodeInput" autocomplete="off" placeholder="條碼槍掃入 / 手動輸入條碼..." class="w-full min-h-[42px] px-3 rounded-xl border-2 border-slate-300 focus:border-slate-900 focus:outline-none font-mono font-bold text-sm bg-slate-50 focus:bg-white">
                    <button type="submit" class="px-4 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-black text-xs shrink-0">
                        帶入
                    </button>
                </form>
            </div>
        </section>

        <!-- 區塊二-B：出貨核對模式下的「目前出貨單核對清單」 -->
        <section id="outboundSection" class="bg-white rounded-2xl shadow-sm border border-slate-200 p-3.5 space-y-3">
            <!-- 單據標題與總進度 -->
            <div class="flex flex-wrap items-center justify-between gap-2 pb-2.5 border-b border-slate-100">
                <div class="min-w-0">
                    <div class="text-[11px] font-black text-emerald-700" id="activeOrderSubLabel">出貨單明細</div>
                    <h2 class="text-base sm:text-lg font-black text-slate-900 flex items-center gap-2 flex-wrap">
                        <span id="activeOrderTitleDisplay">-</span>
                        <span class="px-2.5 py-0.5 rounded-full text-xs font-black bg-slate-900 text-amber-400" id="outboundProgressText">0 / 0 台 (0%)</span>
                    </h2>
                </div>
                <div class="flex items-center gap-1.5 shrink-0">
                    <button onclick="openAddOutboundOrderModal()" class="px-3 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-black flex items-center gap-1">
                        <i data-lucide="plus" class="w-4 h-4"></i> 新增型號
                    </button>
                    <button onclick="confirmResetOutbound()" class="px-2.5 py-2 rounded-xl bg-rose-50 hover:bg-rose-100 text-rose-700 text-xs font-bold">
                        歸零進度
                    </button>
                </div>
            </div>

            <!-- 進度條視覺化 -->
            <div class="w-full h-2.5 bg-slate-100 rounded-full overflow-hidden border border-slate-200">
                <div id="outboundProgressBar" class="h-full bg-emerald-500 transition-all duration-300" style="width: 0%"></div>
            </div>

            <!-- 篩選頁籤：全部 / 未完成 / 已完成 -->
            <div class="grid grid-cols-3 gap-1.5 bg-slate-100 p-1 rounded-xl">
                <button id="filterAllBtn" onclick="setOrderFilter('all')" class="py-2 px-2 rounded-lg font-black text-xs bg-white text-slate-900 shadow-sm transition">
                    全部 (<span id="countAll">0</span>)
                </button>
                <button id="filterPendingBtn" onclick="setOrderFilter('pending')" class="py-2 px-2 rounded-lg font-black text-xs text-slate-600 hover:text-slate-900 transition">
                    未完成 (<span id="countPending">0</span>)
                </button>
                <button id="filterDoneBtn" onclick="setOrderFilter('done')" class="py-2 px-2 rounded-lg font-black text-xs text-slate-600 hover:text-slate-900 transition">
                    已完成 (<span id="countDone">0</span>)
                </button>
            </div>

            <!-- 該出貨單備註 -->
            <div class="flex items-center gap-2 bg-slate-50 px-3 py-2 rounded-xl border border-slate-200">
                <i data-lucide="truck" class="w-4 h-4 text-slate-500 shrink-0"></i>
                <input type="text" id="orderNoteInput" onchange="updateActiveOrderNote()" placeholder="輸入此單備註（如：司機車號、聯絡人、樓層）..." class="bg-transparent text-xs sm:text-sm font-bold text-slate-900 placeholder-slate-400 w-full focus:outline-none">
            </div>

            <!-- 該單條碼核對卡片列表 -->
            <div id="outboundListContainer" class="space-y-2.5"></div>
        </section>

        <!-- 區塊二-A：入庫模式下的「目前倉庫庫存總覽」 -->
        <section id="inboundSection" class="hidden bg-white rounded-2xl shadow-sm border border-slate-200 p-3.5 space-y-3">
            <div class="flex items-center justify-between pb-2.5 border-b border-slate-100">
                <h2 class="text-base font-black text-slate-900 flex items-center gap-2">
                    <i data-lucide="warehouse" class="w-5 h-5 text-blue-600"></i>
                    <span>總倉庫存主檔 (<span id="totalStockCount">0</span> 台)</span>
                </h2>
                <button onclick="openAddModelModal()" class="px-3 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs font-black flex items-center gap-1">
                    <i data-lucide="plus" class="w-4 h-4"></i> 手動建檔
                </button>
            </div>
            <div id="inventoryListContainer" class="space-y-2.5"></div>
        </section>

        <!-- 區塊三：LINE 回報與 Excel CSV 匯出 -->
        <section class="bg-white rounded-2xl shadow-sm border border-slate-200 p-3.5 space-y-3">
            <div class="flex items-center justify-between gap-2">
                <h2 class="text-sm font-black text-slate-900 flex items-center gap-2">
                    <i data-lucide="share-2" class="w-4 h-4 text-slate-700"></i> LINE 回報、報表與資料備份
                </h2>
                <button onclick="openBackupRestoreModal()" class="px-2.5 py-1 rounded-lg bg-amber-100 hover:bg-amber-200 text-amber-950 border border-amber-300 text-xs font-black flex items-center gap-1">
                    <i data-lucide="database-backup" class="w-3.5 h-3.5"></i> 完整備份/還原 (JSON)
                </button>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                <button onclick="copyLineReport(false)" class="py-3 px-3 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-black text-xs sm:text-sm shadow-sm flex items-center justify-center gap-1.5">
                    <i data-lucide="copy" class="w-4 h-4 shrink-0"></i>
                    <span>複製本單 LINE 回報</span>
                </button>
                <button onclick="copyLineReport(true)" class="py-3 px-3 rounded-xl bg-teal-700 hover:bg-teal-600 text-white font-black text-xs sm:text-sm shadow-sm flex items-center justify-center gap-1.5">
                    <i data-lucide="layers" class="w-4 h-4 shrink-0"></i>
                    <span>複製全部單號總回報</span>
                </button>
                <button onclick="exportCSV(false)" class="py-3 px-3 rounded-xl bg-slate-800 hover:bg-slate-700 text-white font-black text-xs sm:text-sm shadow-sm flex items-center justify-center gap-1.5">
                    <i data-lucide="file-spreadsheet" class="w-4 h-4 shrink-0"></i>
                    <span>匯出本單 CSV</span>
                </button>
                <button onclick="exportCSV(true)" class="py-3 px-3 rounded-xl bg-slate-700 hover:bg-slate-600 text-white font-black text-xs sm:text-sm shadow-sm flex items-center justify-center gap-1.5">
                    <i data-lucide="download" class="w-4 h-4 shrink-0"></i>
                    <span>匯出全部單號 CSV</span>
                </button>
            </div>
        </section>

        <!-- 區塊四：操作時間軸紀錄（出貨模式顯示目前單號紀錄；入庫模式顯示總倉紀錄） -->
        <section class="bg-white rounded-2xl shadow-sm border border-slate-200 p-3.5">
            <div class="flex items-center justify-between mb-2.5">
                <h2 class="text-sm font-black text-slate-900 flex items-center gap-2">
                    <i data-lucide="history" class="w-4 h-4 text-slate-700"></i>
                    <span id="logsSectionTitle">本單掃描登記紀錄</span>
                </h2>
                <button onclick="clearHistoryLogs()" class="text-xs text-slate-400 hover:text-slate-700 font-bold">清除紀錄</button>
            </div>
            <div id="logsContainer" class="space-y-2 max-h-60 overflow-y-auto text-xs"></div>
        </section>
    </main>

    <!-- 自訂互動彈窗 -->
    <div id="customModal" class="fixed inset-0 bg-slate-950/75 z-50 hidden items-center justify-center p-3 sm:p-4 overflow-y-auto">
        <div class="bg-white rounded-2xl max-w-md w-full p-4 sm:p-5 shadow-2xl border border-slate-200 my-auto">
            <h3 id="modalTitle" class="text-base sm:text-lg font-black text-slate-900 mb-3">標題</h3>
            <div id="modalBody" class="space-y-3 max-h-[65dvh] overflow-y-auto pr-0.5"></div>
            <div id="modalFooter" class="mt-4 pt-3 border-t border-slate-100 flex justify-end gap-2"></div>
        </div>
    </div>

    <textarea id="clipboardHelper" class="fixed -left-full top-0 opacity-0"></textarea>

    <script>
        const STORAGE_KEY = 'warehouse_scanner_persistent_data';
        const LEGACY_STORAGE_KEYS = ['warehouse_multi_order_scanner_v3'];
        const SCHEMA_VERSION = 4;
        const SAME_BARCODE_COOLDOWN_MS = 2000;

        let state = {
            schemaVersion: SCHEMA_VERSION,
            mode: 'outbound', // 'outbound' | 'inbound'
            soundEnabled: true,
            activeOrderId: '',
            orderFilter: 'all', // 'all' | 'pending' | 'done'
            catalog: {}, // { [barcode]: { barcode, name, stock } }
            orders: {},  // { [orderId]: { id, name, note, createdAt, items: [{ barcode, expected, shipped }], logs: [], lastAction: null } }
            inboundLogs: [],
            inboundLastAction: null
        };
// ... existing code ... -->
        function createCleanInitialState() {
            const today = new Date();
            const dateCode = `${today.getFullYear()}${String(today.getMonth() + 1).padStart(2, '0')}${String(today.getDate()).padStart(2, '0')}`;
            const defaultOrderId = `ORD-${dateCode}-01`;
            return {
                schemaVersion: SCHEMA_VERSION,
                mode: 'outbound',
                soundEnabled: true,
                activeOrderId: defaultOrderId,
                orderFilter: 'all',
                catalog: {},
                orders: {
                    [defaultOrderId]: {
                        id: defaultOrderId,
                        name: `${dateCode}-01 出貨單`,
                        note: '',
                        createdAt: Date.now(),
                        items: [],
                        logs: [],
                        lastAction: null
                    }
                },
                inboundLogs: [],
                inboundLastAction: null
            };
        }

        function normalizeAndMigrateState(rawParsed) {
            const base = createCleanInitialState();
            if (!rawParsed || typeof rawParsed !== 'object') return base;

            const merged = {
                ...base,
                ...rawParsed,
                schemaVersion: SCHEMA_VERSION,
                catalog: (rawParsed.catalog && typeof rawParsed.catalog === 'object') ? rawParsed.catalog : {},
                orders: (rawParsed.orders && typeof rawParsed.orders === 'object') ? rawParsed.orders : {},
                inboundLogs: Array.isArray(rawParsed.inboundLogs) ? rawParsed.inboundLogs : [],
                inboundLastAction: rawParsed.inboundLastAction || null
            };

            // 確保每張出貨單結構完整，避免未來版本欄位缺漏
            Object.keys(merged.orders).forEach(orderId => {
                const ord = merged.orders[orderId];
                if (!ord || typeof ord !== 'object') {
                    delete merged.orders[orderId];
                    return;
                }
                ord.id = ord.id || orderId;
                ord.name = ord.name || orderId;
                ord.note = ord.note || '';
                ord.createdAt = ord.createdAt || Date.now();
                ord.items = Array.isArray(ord.items) ? ord.items.map(it => ({
                    barcode: String(it.barcode || '').trim(),
                    expected: Math.max(1, parseInt(it.expected, 10) || 1),
                    shipped: Math.max(0, parseInt(it.shipped, 10) || 0)
                })).filter(it => it.barcode) : [];
                ord.logs = Array.isArray(ord.logs) ? ord.logs : [];
                ord.lastAction = ord.lastAction || null;
            });

            return merged;
        }

        function loadState() {
            try {
                let raw = localStorage.getItem(STORAGE_KEY);
                // 若主鍵尚無資料，自動嘗試從舊版 key 遷移保留資料
                if (!raw) {
                    for (const legacyKey of LEGACY_STORAGE_KEYS) {
                        const legacyRaw = localStorage.getItem(legacyKey);
                        if (legacyRaw) {
                            raw = legacyRaw;
                            break;
                        }
                    }
                }

                if (raw) {
                    const parsed = JSON.parse(raw);
                    state = normalizeAndMigrateState(parsed);
                } else {
                    state = createCleanInitialState();
                }
            } catch (e) {
                console.error('讀取本機資料失敗:', e);
                state = createCleanInitialState();
            }
            ensureAtLeastOneOrder();
            saveState();
        }
// ... existing code ... -->
        function saveState() {
            try {
                state.schemaVersion = SCHEMA_VERSION;
                localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
            } catch (e) {
                console.error('儲存本機資料失敗:', e);
            }
        }
// ... existing code ... -->
        function confirmClearDemoData() {
            document.getElementById('modalTitle').textContent = '清空目前所有本機資料？';
            document.getElementById('modalBody').innerHTML = `
                <p class="text-sm text-slate-700 font-bold">這將清除目前所有的出貨單、總倉庫存主檔與掃描紀錄，並建立一張全新的空白出貨單。</p>
                <p class="text-xs text-amber-800 bg-amber-50 border border-amber-200 rounded-xl p-2.5 font-bold">💡 建議清空前先點「備份/還原」下載 JSON 備份檔保存。</p>
            `;
            document.getElementById('modalFooter').innerHTML = `
                <button onclick="closeModal()" class="px-4 py-2 rounded-xl bg-slate-100 text-slate-700 font-bold text-sm">取消</button>
                <button onclick="executeClearAllData()" class="px-4 py-2 rounded-xl bg-rose-600 text-white font-black text-sm">確定清空重新開始</button>
            `;
            showModal();
        }

        // 完整資料備份與還原 (JSON)
        let pendingRestorePayload = null;

        function openBackupRestoreModal() {
            pendingRestorePayload = null;
            const orderCount = Object.keys(state.orders).length;
            const catalogCount = Object.keys(state.catalog).length;

            document.getElementById('modalTitle').textContent = '💾 資料備份與還原（JSON 完整快照）';
            document.getElementById('modalBody').innerHTML = `
                <div class="bg-slate-50 border border-slate-200 rounded-xl p-3 space-y-2">
                    <div class="flex items-center justify-between">
                        <span class="text-xs font-black text-slate-800">一、匯出完整備份檔（更新網頁前必備）</span>
                        <span class="text-[11px] font-bold text-slate-500">${orderCount} 張單 / ${catalogCount} 項主檔</span>
                    </div>
                    <p class="text-[11px] text-slate-600 leading-relaxed">將目前所有出貨單、已掃描進度、總倉庫存主檔與操作紀錄打包成 <code class="font-mono bg-white px-1 rounded">.json</code> 檔案保存到手機。</p>
                    <div class="grid grid-cols-2 gap-2 pt-1">
                        <button type="button" onclick="downloadFullBackupJSON()" class="py-2.5 px-3 rounded-xl bg-amber-500 hover:bg-amber-400 text-slate-950 font-black text-xs flex items-center justify-center gap-1.5 shadow-sm">
                            <i data-lucide="download" class="w-4 h-4"></i> 下載 JSON 備份
                        </button>
                        <button type="button" onclick="copyFullBackupJSON()" class="py-2.5 px-3 rounded-xl bg-slate-800 hover:bg-slate-700 text-white font-black text-xs flex items-center justify-center gap-1.5 shadow-sm">
                            <i data-lucide="copy" class="w-4 h-4"></i> 複製備份代碼
                        </button>
                    </div>
                </div>

                <div class="bg-blue-50/70 border border-blue-200 rounded-xl p-3 space-y-2.5">
                    <div class="text-xs font-black text-blue-950">二、從備份檔還原資料</div>
                    <div>
                        <label class="block text-[11px] font-bold text-slate-700 mb-1">選擇先前下載的 <code class="font-mono">.json</code> 備份檔：</label>
                        <input id="backupJsonFileInput" type="file" accept=".json,application/json,text/plain" onchange="handleBackupFileSelected(event)"
                            class="w-full text-xs text-slate-700 file:mr-2.5 file:py-2 file:px-3 file:rounded-xl file:border-0 file:text-xs file:font-black file:bg-blue-600 file:text-white hover:file:bg-blue-500">
                    </div>

                    <div>
                        <label class="block text-[11px] font-bold text-slate-700 mb-1">或直接貼上備份 JSON 文字內容：</label>
                        <textarea id="restoreJsonTextarea" rows="3" oninput="previewRestoreJsonText()" placeholder='貼上 {"backupFormat":"warehouse_scanner_json"...} 內容'
                            class="w-full p-2 rounded-xl border border-slate-300 font-mono text-[11px] bg-white focus:outline-none focus:border-blue-600"></textarea>
                    </div>

                    <div id="restorePreviewBox" class="hidden rounded-lg bg-white border border-blue-300 p-2 text-[11px] font-bold text-slate-800"></div>

                    <div class="grid grid-cols-2 gap-2 pt-0.5">
                        <button type="button" onclick="executeRestoreBackup('replace')" class="py-2.5 px-2.5 rounded-xl bg-rose-600 hover:bg-rose-500 text-white font-black text-xs flex items-center justify-center gap-1 shadow-sm">
                            <i data-lucide="refresh-ccw" class="w-3.5 h-3.5 shrink-0"></i>
                            <span>覆蓋還原（全取代）</span>
                        </button>
                        <button type="button" onclick="executeRestoreBackup('merge')" class="py-2.5 px-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-black text-xs flex items-center justify-center gap-1 shadow-sm">
                            <i data-lucide="git-merge" class="w-3.5 h-3.5 shrink-0"></i>
                            <span>合併匯入（保留現有）</span>
                        </button>
                    </div>
                </div>
            `;
            document.getElementById('modalFooter').innerHTML = `
                <button onclick="closeModal()" class="px-4 py-2 rounded-xl bg-slate-100 text-slate-700 font-bold text-sm">關閉</button>
            `;
            showModal();
            lucide.createIcons();
        }

        function buildBackupSnapshotObject() {
            return {
                backupFormat: 'warehouse_scanner_json',
                schemaVersion: SCHEMA_VERSION,
                exportedAt: new Date().toISOString(),
                data: {
                    activeOrderId: state.activeOrderId,
                    catalog: state.catalog,
                    orders: state.orders,
                    inboundLogs: state.inboundLogs
                }
            };
        }

        function downloadFullBackupJSON() {
            const snapshot = buildBackupSnapshotObject();
            const jsonStr = JSON.stringify(snapshot, null, 2);
            const now = new Date();
            const stamp = `${now.getFullYear()}${String(now.getMonth() + 1).padStart(2, '0')}${String(now.getDate()).padStart(2, '0')}_${String(now.getHours()).padStart(2, '0')}${String(now.getMinutes()).padStart(2, '0')}`;
            const fileName = `倉庫核對系統完整備份_${stamp}.json`;

            const blob = new Blob([jsonStr], { type: 'application/json;charset=utf-8;' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = fileName;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);

            playTone('confirm');
            showToast('success', `💾 已下載完整備份檔：${fileName}`);
        }

        function copyFullBackupJSON() {
            const snapshot = buildBackupSnapshotObject();
            const helper = document.getElementById('clipboardHelper');
            helper.value = JSON.stringify(snapshot);
            helper.select();
            helper.setSelectionRange(0, 999999);
            try {
                document.execCommand('copy');
                playTone('confirm');
                showToast('success', '📋 已複製完整 JSON 備份代碼到剪貼簿！');
            } catch (e) {
                showToast('error', '複製失敗，請改用「下載 JSON 備份」按鈕。');
            }
        }

        function handleBackupFileSelected(event) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function (e) {
                const content = e.target.result || '';
                document.getElementById('restoreJsonTextarea').value = content;
                previewRestoreJsonText();
            };
            reader.readAsText(file, 'UTF-8');
        }

        function parseBackupPayload(rawText) {
            const parsed = JSON.parse(rawText);
            if (!parsed || typeof parsed !== 'object') {
                throw new Error('無效的 JSON 格式');
            }
            const dataObj = parsed.data && typeof parsed.data === 'object' ? parsed.data : parsed;
            if (!dataObj.orders && !dataObj.catalog) {
                throw new Error('找不到出貨單或庫存主檔資料');
            }
            return normalizeAndMigrateState(dataObj);
        }

        function previewRestoreJsonText() {
            const rawText = document.getElementById('restoreJsonTextarea').value.trim();
            const previewBox = document.getElementById('restorePreviewBox');
            if (!rawText) {
                pendingRestorePayload = null;
                previewBox.classList.add('hidden');
                return;
            }
            try {
                const normalized = parseBackupPayload(rawText);
                pendingRestorePayload = normalized;
                const ordCount = Object.keys(normalized.orders).length;
                const catCount = Object.keys(normalized.catalog).length;
                previewBox.className = 'rounded-lg bg-emerald-50 border border-emerald-400 p-2 text-[11px] font-black text-emerald-950';
                previewBox.textContent = `✅ 備份檔解析成功：內含 ${ordCount} 張出貨單、${catCount} 項機型主檔。請選擇下方「覆蓋還原」或「合併匯入」。`;
                previewBox.classList.remove('hidden');
            } catch (e) {
                pendingRestorePayload = null;
                previewBox.className = 'rounded-lg bg-rose-50 border border-rose-400 p-2 text-[11px] font-black text-rose-900';
                previewBox.textContent = `❌ 無法解析備份內容：${e.message}`;
                previewBox.classList.remove('hidden');
            }
        }

        function executeRestoreBackup(strategy) {
            if (!pendingRestorePayload) {
                previewRestoreJsonText();
            }
            if (!pendingRestorePayload) {
                showToast('error', '請先選擇有效的 .json 備份檔或貼上正確備份內容！');
                return;
            }

            if (strategy === 'replace') {
                state = normalizeAndMigrateState(pendingRestorePayload);
                ensureAtLeastOneOrder();
                detectedBarcode = null;
                clearCooldownTimer();
                saveState();
                renderAll();
                closeModal();
                playTone('confirm');
                showToast('success', `✅ 已覆蓋還原完整備份（共 ${Object.keys(state.orders).length} 張出貨單）！`);
            } else {
                // 合併匯入：保留現有單據與主檔，合入備份中的型號與出貨單
                Object.entries(pendingRestorePayload.catalog).forEach(([barcode, item]) => {
                    if (!state.catalog[barcode]) {
                        state.catalog[barcode] = { ...item };
                    } else {
                        if (item.name && !item.name.startsWith('未命名機型')) {
                            state.catalog[barcode].name = item.name;
                        }
                        state.catalog[barcode].stock = Math.max(state.catalog[barcode].stock || 0, item.stock || 0);
                    }
                });

                let mergedOrderCount = 0;
                Object.entries(pendingRestorePayload.orders).forEach(([orderId, incomingOrder]) => {
                    if (!state.orders[orderId]) {
                        state.orders[orderId] = { ...incomingOrder };
                        mergedOrderCount++;
                    } else {
                        // 若單號已存在，合併其明細項目
                        const targetOrder = state.orders[orderId];
                        incomingOrder.items.forEach(inItem => {
                            const existItem = targetOrder.items.find(i => i.barcode === inItem.barcode);
                            if (!existItem) {
                                targetOrder.items.push({ ...inItem });
                            } else {
                                existItem.expected = Math.max(existItem.expected, inItem.expected);
                                existItem.shipped = Math.max(existItem.shipped, inItem.shipped);
                            }
                        });
                        mergedOrderCount++;
                    }
                });

                ensureAtLeastOneOrder();
                saveState();
                renderAll();
                closeModal();
                playTone('confirm');
                showToast('success', `✅ 已合併匯入 ${mergedOrderCount} 張出貨單與機型主檔！`);
            }
        }

        function saveState() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
            } catch (e) {
                console.error('儲存本機資料失敗:', e);
            }
        }

        function getActiveOrder() {
            ensureAtLeastOneOrder();
            return state.orders[state.activeOrderId];
        }

        // 音效與震動回饋 (Web Audio API)
        let audioCtx = null;

        function playTone(type) {
            if (navigator.vibrate) {
                if (type === 'detect') navigator.vibrate(35);
                else if (type === 'confirm') navigator.vibrate([70, 40, 70]);
                else navigator.vibrate([180, 70, 180]);
            }
            if (!state.soundEnabled) return;
            try {
                if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
                if (audioCtx.state === 'suspended') audioCtx.resume();
                const now = audioCtx.currentTime;
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.connect(gain);
                gain.connect(audioCtx.destination);

                if (type === 'detect') {
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(880, now);
                    gain.gain.setValueAtTime(0.12, now);
                    gain.gain.exponentialRampToValueAtTime(0.01, now + 0.08);
                    osc.start(now);
                    osc.stop(now + 0.09);
                } else if (type === 'confirm') {
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(1046.5, now);
                    osc.frequency.setValueAtTime(1318.5, now + 0.07);
                    gain.gain.setValueAtTime(0.28, now);
                    gain.gain.exponentialRampToValueAtTime(0.01, now + 0.18);
                    osc.start(now);
                    osc.stop(now + 0.19);
                } else {
                    // 錯誤或超刷雙短警告音
                    osc.type = 'sawtooth';
                    osc.frequency.setValueAtTime(220, now);
                    osc.frequency.setValueAtTime(180, now + 0.16);
                    gain.gain.setValueAtTime(0.3, now);
                    gain.gain.exponentialRampToValueAtTime(0.01, now + 0.34);
                    osc.start(now);
                    osc.stop(now + 0.35);
                }
            } catch (e) {}
        }

        function toggleSound() {
            state.soundEnabled = !state.soundEnabled;
            saveState();
            updateSoundUI();
            if (state.soundEnabled) playTone('detect');
        }

        function updateSoundUI() {
            const icon = document.getElementById('soundIcon');
            const text = document.getElementById('soundText');
            if (state.soundEnabled) {
                icon.setAttribute('data-lucide', 'volume-2');
                icon.className = 'w-3.5 h-3.5 text-emerald-400';
                text.textContent = '音效開';
            } else {
                icon.setAttribute('data-lucide', 'volume-x');
                icon.className = 'w-3.5 h-3.5 text-slate-400';
                text.textContent = '靜音';
            }
            lucide.createIcons();
        }

        // 相機掃描控制
        async function toggleCamera() {
            if (isCameraRunning) {
                await stopCamera();
            } else {
                await startCamera();
            }
        }

        async function startCamera() {
            const btn = document.getElementById('toggleCameraBtn');
            const btnText = document.getElementById('cameraBtnText');
            const wrapper = document.getElementById('cameraWrapper');

            try {
                btnText.textContent = '正在啟動相機...';
                wrapper.classList.remove('hidden');

                if (!html5QrCode) {
                    html5QrCode = new Html5Qrcode("reader", {
                        formatsToSupport: [
                            Html5QrcodeSupportedFormats.EAN_13,
                            Html5QrcodeSupportedFormats.EAN_8,
                            Html5QrcodeSupportedFormats.CODE_128,
                            Html5QrcodeSupportedFormats.CODE_39,
                            Html5QrcodeSupportedFormats.UPC_A,
                            Html5QrcodeSupportedFormats.UPC_E,
                            Html5QrcodeSupportedFormats.QR_CODE
                        ],
                        verbose: false
                    });
                }

                if (camerasList.length === 0) {
                    camerasList = await Html5Qrcode.getCameras();
                    if (camerasList && camerasList.length > 0) {
                        const backIdx = camerasList.findIndex(c =>
                            c.label.toLowerCase().includes('back') ||
                            c.label.toLowerCase().includes('environment') ||
                            c.label.includes('後')
                        );
                        currentCameraIndex = backIdx >= 0 ? backIdx : camerasList.length - 1;
                    }
                }

                if (camerasList.length > 1) {
                    document.getElementById('switchCamBtn').classList.remove('hidden');
                }

                const camConfig = camerasList.length > 0
                    ? { deviceId: { exact: camerasList[currentCameraIndex].id } }
                    : { facingMode: "environment" };

                await html5QrCode.start(
                    camConfig,
                    {
                        fps: 12,
                        qrbox: function (vw, vh) {
                            const w = Math.min(Math.floor(vw * 0.85), 340);
                            const h = Math.min(Math.floor(vh * 0.45), 150);
                            return { width: Math.max(w, 200), height: Math.max(h, 100) };
                        }
                    },
                    (decodedText) => {
                        onBarcodeAimed(decodedText);
                    },
                    () => {}
                );

                isCameraRunning = true;
                btn.className = "w-full py-2.5 px-3 rounded-xl bg-rose-600 hover:bg-rose-500 text-white font-black text-sm shadow-sm flex items-center justify-center gap-1.5 transition";
                btnText.textContent = '關閉手機鏡頭';
                document.getElementById('cameraBtnIcon').setAttribute('data-lucide', 'camera-off');
                lucide.createIcons();
            } catch (err) {
                console.error('相機啟動失敗:', err);
                wrapper.classList.add('hidden');
                btnText.textContent = '開啟手機鏡頭掃描';
                showToast('error', '無法開啟相機！請確認在 HTTPS 網址開啟並允許相機權限。');
            }
        }

        async function stopCamera() {
            const btn = document.getElementById('toggleCameraBtn');
            const btnText = document.getElementById('cameraBtnText');
            const wrapper = document.getElementById('cameraWrapper');

            try {
                if (html5QrCode && isCameraRunning) {
                    await html5QrCode.stop();
                }
            } catch (e) {} finally {
                isCameraRunning = false;
                wrapper.classList.add('hidden');
                btn.className = "w-full py-2.5 px-3 rounded-xl bg-amber-500 hover:bg-amber-400 active:bg-amber-600 text-slate-950 font-black text-sm shadow-sm flex items-center justify-center gap-1.5 transition";
                btnText.textContent = '開啟手機鏡頭掃描';
                document.getElementById('cameraBtnIcon').setAttribute('data-lucide', 'camera');
                lucide.createIcons();
            }
        }

        async function switchCamera() {
            if (!isCameraRunning || camerasList.length <= 1) return;
            currentCameraIndex = (currentCameraIndex + 1) % camerasList.length;
            await stopCamera();
            await startCamera();
        }

        // 手動或實體條碼槍 Enter 輸入
        function handleManualBarcodeSubmit(e) {
            e.preventDefault();
            const input = document.getElementById('manualBarcodeInput');
            const code = input.value.trim();
            if (!code) return;
            input.value = '';
            // 手動按 Enter 送出時解除同碼冷卻，方便連刷多件同款商品
            clearCooldownTimer();
            onBarcodeAimed(code, true);
        }

        function startCooldownTimer(code) {
            clearCooldownTimer();
            cooldownBarcode = code;
            cooldownUntil = Date.now() + SAME_BARCODE_COOLDOWN_MS;

            const container = document.getElementById('cooldownContainer');
            const bar = document.getElementById('cooldownProgressBar');
            const secText = document.getElementById('cooldownSecondsText');

            container.classList.remove('hidden');
            bar.classList.remove('cooldown-bar-active');
            void bar.offsetWidth; // 觸發重繪重啟動畫
            bar.classList.add('cooldown-bar-active');
            secText.textContent = (SAME_BARCODE_COOLDOWN_MS / 1000).toFixed(1) + 's';

            cooldownInterval = setInterval(() => {
                const remain = cooldownUntil - Date.now();
                if (remain <= 0) {
                    clearCooldownTimer();
                } else {
                    secText.textContent = (remain / 1000).toFixed(1) + 's';
                }
            }, 100);
        }

        function clearCooldownTimer() {
            cooldownBarcode = null;
            cooldownUntil = 0;
            if (cooldownInterval) {
                clearInterval(cooldownInterval);
                cooldownInterval = null;
            }
            const container = document.getElementById('cooldownContainer');
            if (container) container.classList.add('hidden');
        }

        function clearActiveScanOption(withCooldownForCode = null) {
            detectedBarcode = null;
            if (withCooldownForCode) {
                startCooldownTimer(withCooldownForCode);
            }
            renderViewfinderCard();
        }

        function onBarcodeAimed(rawCode, forceRefresh = false) {
            const code = String(rawCode).trim().replace(/\s+/g, '');
            if (!code) return;

            const now = Date.now();
            if (!forceRefresh && cooldownBarcode === code && now < cooldownUntil) {
                return;
            }

            if (cooldownBarcode && (cooldownBarcode !== code || now >= cooldownUntil)) {
                clearCooldownTimer();
            }

            const isNewTarget = detectedBarcode !== code;
            detectedBarcode = code;

            if (isNewTarget || forceRefresh) {
                if (state.mode === 'outbound') {
                    const activeOrder = getActiveOrder();
                    const orderItem = activeOrder.items.find(o => o.barcode === code);
                    if (!orderItem || orderItem.shipped >= orderItem.expected) {
                        playTone('error');
                    } else {
                        playTone('detect');
                    }
                } else {
                    playTone('detect');
                }
            }
            renderViewfinderCard();
        }

        function renderViewfinderCard() {
            const card = document.getElementById('viewfinderCard');
            const emptyEl = document.getElementById('vfEmpty');
            const detectedEl = document.getElementById('vfDetected');
            const barcodeEl = document.getElementById('vfBarcode');
            const stockEl = document.getElementById('vfStockText');
            const modelEl = document.getElementById('vfModelName');
            const outStatusWrap = document.getElementById('vfOutboundStatus');
            const outStatusText = document.getElementById('vfOutboundStatusText');
            const quickAddBtn = document.getElementById('vfQuickAddOrderBtn');
            const shutterBtn = document.getElementById('shutterBtn');
            const shutterText = document.getElementById('shutterBtnText');

            if (!detectedBarcode) {
                card.className = 'rounded-xl border-2 border-slate-300 bg-slate-50 px-3 py-2.5 transition-all';
                emptyEl.classList.remove('hidden');
                detectedEl.classList.add('hidden');
                shutterBtn.disabled = true;
                shutterBtn.className = 'col-span-2 py-3.5 px-2.5 rounded-xl bg-slate-300 text-slate-700 font-black text-xs sm:text-sm shadow-sm flex items-center justify-center gap-1.5 transition cursor-not-allowed whitespace-nowrap';
                shutterText.textContent = state.mode === 'inbound' ? '✅ 確認入庫登記（+1）' : '✅ 確認出貨登記（+1）';
                lucide.createIcons();
                return;
            }

            emptyEl.classList.add('hidden');
            detectedEl.classList.remove('hidden');

            const item = state.catalog[detectedBarcode];
            const modelName = item ? item.name : `未命名機型 (${detectedBarcode})`;
            const currentStock = item ? item.stock : 0;

            barcodeEl.textContent = detectedBarcode;
            stockEl.textContent = `總倉庫存：${currentStock} 台`;
            modelEl.textContent = modelName;

            if (state.mode === 'inbound') {
                card.className = 'rounded-xl border-2 border-blue-500 bg-blue-50/60 px-3 py-2.5 transition-all';
                outStatusWrap.classList.add('hidden');

                shutterBtn.disabled = false;
                shutterBtn.className = 'col-span-2 py-3.5 px-2.5 rounded-xl bg-blue-600 hover:bg-blue-500 active:bg-blue-700 text-white font-black text-xs sm:text-sm shadow-md flex items-center justify-center gap-1.5 transition cursor-pointer whitespace-nowrap';
                shutterText.textContent = '✅ 確認入庫登記（+1）';
            } else {
                outStatusWrap.classList.remove('hidden');
                const activeOrder = getActiveOrder();
                const orderItem = activeOrder.items.find(o => o.barcode === detectedBarcode);

                if (!orderItem) {
                    card.className = 'rounded-xl border-2 border-rose-600 bg-rose-50 px-3 py-2.5 transition-all';
                    outStatusWrap.className = 'rounded-lg px-2.5 py-2 font-black text-xs sm:text-sm flex items-center justify-between gap-2 flex-wrap bg-rose-600 text-white';
                    outStatusText.textContent = `❌ 不在【${activeOrder.name}】清單中`;
                    quickAddBtn.classList.remove('hidden');

                    shutterBtn.disabled = true;
                    shutterBtn.className = 'col-span-2 py-3.5 px-2.5 rounded-xl bg-rose-100 text-rose-800 border border-rose-300 font-black text-xs sm:text-sm flex items-center justify-center gap-1.5 cursor-not-allowed whitespace-nowrap';
                    shutterText.textContent = '🚫 不可出貨（非本單）';
                } else if (orderItem.shipped >= orderItem.expected) {
                    card.className = 'rounded-xl border-2 border-rose-600 bg-rose-50 px-3 py-2.5 transition-all';
                    outStatusWrap.className = 'rounded-lg px-2.5 py-2 font-black text-xs sm:text-sm flex items-center justify-between gap-2 flex-wrap bg-rose-600 text-white';
                    outStatusText.textContent = `❌ 已達應出上限（已出 ${orderItem.shipped} / 應出 ${orderItem.expected}）`;
                    quickAddBtn.classList.add('hidden');

                    shutterBtn.disabled = true;
                    shutterBtn.className = 'col-span-2 py-3.5 px-2.5 rounded-xl bg-rose-100 text-rose-800 border border-rose-300 font-black text-xs sm:text-sm flex items-center justify-center gap-1.5 cursor-not-allowed whitespace-nowrap';
                    shutterText.textContent = '🚫 已刷滿應出數量';
                } else {
                    card.className = 'rounded-xl border-2 border-emerald-500 bg-emerald-50/70 px-3 py-2.5 transition-all';
                    outStatusWrap.className = 'rounded-lg px-2.5 py-2 font-black text-xs sm:text-sm flex items-center justify-between gap-2 flex-wrap bg-emerald-600 text-white';
                    outStatusText.textContent = `✅ 符合本單（已出 ${orderItem.shipped} / 應出 ${orderItem.expected} 台）`;
                    quickAddBtn.classList.add('hidden');

                    shutterBtn.disabled = false;
                    shutterBtn.className = 'col-span-2 py-3.5 px-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 active:bg-emerald-700 text-white font-black text-xs sm:text-sm shadow-md flex items-center justify-center gap-1.5 transition cursor-pointer whitespace-nowrap';
                    shutterText.textContent = `✅ 確認出貨（${orderItem.shipped + 1}/${orderItem.expected}）`;
                }
            }
            lucide.createIcons();
        }

        function quickAddDetectedToCurrentOrder() {
            if (!detectedBarcode) return;
            const code = detectedBarcode;
            const activeOrder = getActiveOrder();

            if (!state.catalog[code]) {
                state.catalog[code] = { barcode: code, name: `未命名機型 (${code})`, stock: 0 };
            }
            const existing = activeOrder.items.find(o => o.barcode === code);
            if (!existing) {
                activeOrder.items.push({ barcode: code, expected: 1, shipped: 0 });
            }
            saveState();
            renderAll();
            showToast('success', `➕ 已將「${state.catalog[code].name}」加入【${activeOrder.name}】（應出 1 台）`);
        }

        function confirmRegisterScanned() {
            if (!detectedBarcode) return;
            const code = detectedBarcode;

            if (!state.catalog[code]) {
                state.catalog[code] = {
                    barcode: code,
                    name: `未命名機型 (${code})`,
                    stock: 0
                };
            }
            const item = state.catalog[code];

            if (state.mode === 'inbound') {
                item.stock += 1;
                const logId = Date.now() + Math.random();
                addInboundLog(logId, code, item.name);
                state.inboundLastAction = { type: 'in', barcode: code, logId };

                saveState();
                clearActiveScanOption(code);
                renderAll();
                playTone('confirm');
                showToast('success', `📥 總倉入庫 +1：${item.name}（目前總庫存 ${item.stock} 台）`);
            } else {
                const activeOrder = getActiveOrder();
                const orderItem = activeOrder.items.find(o => o.barcode === code);
                if (!orderItem || orderItem.shipped >= orderItem.expected) {
                    playTone('error');
                    return;
                }
                orderItem.shipped += 1;
                item.stock = Math.max(0, item.stock - 1);
                const logId = Date.now() + Math.random();
                addOrderLog(activeOrder, logId, code, item.name);
                activeOrder.lastAction = { type: 'out', barcode: code, logId };

                saveState();
                clearActiveScanOption(code);
                renderAll();
                playTone('confirm');
                showToast('success', `📤 【${activeOrder.name}】出貨 +1：${item.name}（${orderItem.shipped}/${orderItem.expected} 台）`);
            }
        }

        function undoLastAction() {
            if (state.mode === 'inbound') {
                if (!state.inboundLastAction) return;
                const { barcode, logId } = state.inboundLastAction;
                const item = state.catalog[barcode];
                if (item && item.stock > 0) item.stock -= 1;
                state.inboundLogs = state.inboundLogs.filter(l => l.id !== logId);
                state.inboundLastAction = null;
                clearCooldownTimer();
                saveState();
                renderAll();
                showToast('warning', `↩ 已復原上一筆總倉入庫（${item ? item.name : barcode}）`);
            } else {
                const activeOrder = getActiveOrder();
                if (!activeOrder.lastAction) return;
                const { barcode, logId } = activeOrder.lastAction;
                const item = state.catalog[barcode];
                const orderItem = activeOrder.items.find(o => o.barcode === barcode);
                if (orderItem && orderItem.shipped > 0) orderItem.shipped -= 1;
                if (item) item.stock += 1;
                activeOrder.logs = activeOrder.logs.filter(l => l.id !== logId);
                activeOrder.lastAction = null;
                clearCooldownTimer();
                saveState();
                renderAll();
                showToast('warning', `↩ 已復原【${activeOrder.name}】上一筆出貨（${item ? item.name : barcode}）`);
            }
        }

        // 多出貨單管理功能
        function switchActiveOrder(orderId) {
            if (!state.orders[orderId]) return;
            state.activeOrderId = orderId;
            detectedBarcode = null;
            clearCooldownTimer();
            saveState();
            renderAll();
        }

        function openCreateOrderModal() {
            const today = new Date();
            const suggestedId = `ORD-${String(today.getMonth() + 1).padStart(2, '0')}${String(today.getDate()).padStart(2, '0')}-${Math.floor(10 + Math.random() * 89)}`;

            document.getElementById('modalTitle').textContent = '📁 新增出貨單 / 案場單號';
            document.getElementById('modalBody').innerHTML = `
                <div>
                    <label class="block text-xs font-black text-slate-700 mb-1">出貨單號 / 案場名稱 *</label>
                    <input id="newOrderNameInput" type="text" placeholder="例如：7882-61 案場 / 王先生出貨單"
                        class="w-full px-3 py-3 rounded-xl border-2 border-slate-300 font-bold text-sm focus:outline-none focus:border-emerald-600">
                </div>
                <div>
                    <label class="block text-xs font-black text-slate-700 mb-1">單據識別碼（選填，系統自動產生）</label>
                    <input id="newOrderIdInput" type="text" value="${suggestedId}"
                        class="w-full px-3 py-2 rounded-xl border border-slate-300 font-mono font-bold text-xs bg-slate-50">
                </div>
                <div>
                    <label class="block text-xs font-black text-slate-700 mb-1">車次 / 聯絡備註（選填）</label>
                    <input id="newOrderNoteInput" type="text" placeholder="例如：下午 14:00 出車 / 司機林先生"
                        class="w-full px-3 py-2.5 rounded-xl border border-slate-300 font-bold text-sm">
                </div>
            `;
            document.getElementById('modalFooter').innerHTML = `
                <button onclick="closeModal()" class="px-4 py-2.5 rounded-xl bg-slate-100 text-slate-700 font-bold text-sm">取消</button>
                <button onclick="executeCreateOrder()" class="px-4 py-2.5 rounded-xl bg-emerald-600 text-white font-black text-sm">建立並切換至此單</button>
            `;
            showModal();
            setTimeout(() => document.getElementById('newOrderNameInput').focus(), 50);
        }

        function executeCreateOrder() {
            const nameInput = document.getElementById('newOrderNameInput').value.trim();
            let idInput = document.getElementById('newOrderIdInput').value.trim().replace(/\s+/g, '-');
            const noteInput = document.getElementById('newOrderNoteInput').value.trim();

            if (!nameInput) {
                showToast('error', '請輸入出貨單號或案場名稱！');
                return;
            }
            if (!idInput || state.orders[idInput]) {
                idInput = `ORD-${Date.now()}`;
            }

            state.orders[idInput] = {
                id: idInput,
                name: nameInput,
                note: noteInput,
                createdAt: Date.now(),
                items: [],
                logs: [],
                lastAction: null
            };
            state.activeOrderId = idInput;
            detectedBarcode = null;
            saveState();
            renderAll();
            closeModal();
            showToast('success', `📁 已建立並切換至【${nameInput}】`);
        }

        function confirmDeleteCurrentOrder() {
            const activeOrder = getActiveOrder();
            document.getElementById('modalTitle').textContent = '🗑️ 刪除目前出貨單？';
            document.getElementById('modalBody').innerHTML = `
                <p class="text-sm text-slate-700 font-bold">確定要刪除「<span class="text-rose-600">${escapeHtml(activeOrder.name)}</span>」嗎？</p>
                <p class="text-xs text-slate-500">刪除後此單的核對進度與紀錄將移除（不影響總倉庫存主檔）。</p>
            `;
            document.getElementById('modalFooter').innerHTML = `
                <button onclick="closeModal()" class="px-4 py-2.5 rounded-xl bg-slate-100 text-slate-700 font-bold text-sm">取消</button>
                <button onclick="executeDeleteCurrentOrder()" class="px-4 py-2.5 rounded-xl bg-rose-600 text-white font-black text-sm">確定刪除</button>
            `;
            showModal();
        }

        function executeDeleteCurrentOrder() {
            const deletedName = getActiveOrder().name;
            delete state.orders[state.activeOrderId];
            ensureAtLeastOneOrder();
            detectedBarcode = null;
            saveState();
            renderAll();
            closeModal();
            showToast('warning', `🗑️ 已刪除出貨單【${deletedName}】`);
        }

        function updateActiveOrderNote() {
            const activeOrder = getActiveOrder();
            activeOrder.note = document.getElementById('orderNoteInput').value.trim();
            saveState();
        }

        function setOrderFilter(filter) {
            state.orderFilter = filter;
            saveState();
            renderOutboundList();
        }

        // 批次貼上與 CSV 檔案匯入（支援 3 欄匯入本單 & 4 欄自動分單建立）
        function openBatchImportModal() {
            const activeOrder = getActiveOrder();
            document.getElementById('modalTitle').textContent = '📥 批次匯入出貨清單 / CSV';
            document.getElementById('modalBody').innerHTML = `
                <div class="bg-blue-50 border border-blue-200 rounded-xl p-2.5 text-xs text-blue-950 space-y-1">
                    <div class="font-black">支援兩種格式（逗號、Tab 或空格分隔皆可）：</div>
                    <div>• <b>3 欄（匯入目前單號【${escapeHtml(activeOrder.name)}】）</b>：<br><code class="font-mono bg-white px-1 rounded">條碼, 機型名稱, 數量</code> 或 <code class="font-mono bg-white px-1 rounded">條碼, 數量</code></div>
                    <div>• <b>4 欄（自動按單號建立／合併多張出貨單）</b>：<br><code class="font-mono bg-white px-1 rounded">單號名稱, 條碼, 機型名稱, 數量</code></div>
                </div>

                <div>
                    <div class="flex items-center justify-between mb-1">
                        <label class="text-xs font-black text-slate-700">方式一：選擇 CSV 檔案匯入</label>
                        <button type="button" onclick="downloadSampleCSV()" class="text-[11px] font-black text-blue-600 hover:underline flex items-center gap-1">
                            <i data-lucide="download" class="w-3 h-3"></i> 下載範例 CSV
                        </button>
                    </div>
                    <input id="csvFileInput" type="file" accept=".csv,.txt" onchange="handleCSVFileSelected(event)"
                        class="w-full text-xs text-slate-600 file:mr-3 file:py-2 file:px-3 file:rounded-xl file:border-0 file:text-xs file:font-black file:bg-slate-900 file:text-white hover:file:bg-slate-800">
                </div>

                <div>
                    <label class="block text-xs font-black text-slate-700 mb-1">方式二：直接貼上文字清單（每行一筆）</label>
                    <textarea id="batchPasteTextarea" rows="5" placeholder="範例（匯入本單）：&#10;4002516689123, Miele 洗碗機, 2&#10;4711234567890, svago 蒸烤箱, 1&#10;&#10;範例（4欄多單自動分組）：&#10;7882-61案場, 4002516689123, Miele 洗碗機, 2&#10;9015-A2案場, 8806094123456, LG 冰箱, 1"
                        class="w-full p-2.5 rounded-xl border-2 border-slate-300 font-mono text-xs focus:outline-none focus:border-blue-600"></textarea>
                </div>
            `;
            document.getElementById('modalFooter').innerHTML = `
                <button onclick="closeModal()" class="px-4 py-2.5 rounded-xl bg-slate-100 text-slate-700 font-bold text-sm">取消</button>
                <button onclick="executeBatchPasteImport()" class="px-4 py-2.5 rounded-xl bg-blue-600 text-white font-black text-sm">開始解析匯入</button>
            `;
            showModal();
            lucide.createIcons();
        }

        function downloadSampleCSV() {
            const sample = '\uFEFF單號名稱,商品條碼,機器型號名稱,應出數量\n' +
                '7882-61案場,4002516689123,Miele 全嵌式洗碗機 G7104,2\n' +
                '7882-61案場,4711234567890,svago 嵌入式蒸烤箱 VE8960,1\n' +
                '9015-A2案場,8806094123456,LG 敲敲看門中門冰箱,1\n';
            const blob = new Blob([sample], { type: 'text/csv;charset=utf-8;' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = '多出貨單匯入範例範本.csv';
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
        }

        function handleCSVFileSelected(event) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function (e) {
                document.getElementById('batchPasteTextarea').value = e.target.result || '';
            };
            reader.readAsText(file, 'UTF-8');
        }

        function parseCSVLine(line) {
            // 支援逗號、Tab 分隔，並去除雙引號
            const sep = line.includes('\t') ? '\t' : ',';
            return line.split(sep).map(cell => cell.trim().replace(/^["']|["']$/g, '').trim());
        }

        function executeBatchPasteImport() {
            const rawText = document.getElementById('batchPasteTextarea').value;
            if (!rawText.trim()) {
                showToast('error', '請先貼上清單或選擇 CSV 檔案！');
                return;
            }

            const lines = rawText.split(/\r?\n/).map(l => l.trim()).filter(Boolean);
            let importedItemsCount = 0;
            let touchedOrders = new Set();
            let lastTargetOrderId = state.activeOrderId;

            lines.forEach((line, idx) => {
                const cols = parseCSVLine(line);
                if (cols.length === 0) return;

                // 跳過標題列
                const firstLower = cols[0].toLowerCase();
                if (idx === 0 && (firstLower.includes('條碼') || firstLower.includes('barcode') || firstLower.includes('單號') || firstLower.includes('order'))) {
                    return;
                }

                let targetOrderName = null;
                let barcode = '';
                let itemName = '';
                let qty = 1;

                if (cols.length >= 4) {
                    // 4欄：單號名稱, 條碼, 機型名稱, 數量
                    targetOrderName = cols[0];
                    barcode = cols[1].replace(/\s+/g, '');
                    itemName = cols[2];
                    qty = Math.max(1, parseInt(cols[3], 10) || 1);
                } else if (cols.length === 3) {
                    // 3欄：條碼, 機型名稱, 數量（或 條碼, 數量, 備註）
                    barcode = cols[0].replace(/\s+/g, '');
                    if (/^\d+$/.test(cols[1]) && isNaN(parseInt(cols[2], 10))) {
                        qty = Math.max(1, parseInt(cols[1], 10) || 1);
                        itemName = cols[2];
                    } else {
                        itemName = cols[1];
                        qty = Math.max(1, parseInt(cols[2], 10) || 1);
                    }
                } else if (cols.length === 2) {
                    // 2欄：條碼, 數量 或 條碼, 機型名稱
                    barcode = cols[0].replace(/\s+/g, '');
                    if (/^\d+$/.test(cols[1])) {
                        qty = Math.max(1, parseInt(cols[1], 10) || 1);
                    } else {
                        itemName = cols[1];
                        qty = 1;
                    }
                } else if (cols.length === 1) {
                    barcode = cols[0].replace(/\s+/g, '');
                    qty = 1;
                }

                if (!barcode) return;

                // 更新總倉型號主檔名稱
                if (!state.catalog[barcode]) {
                    state.catalog[barcode] = {
                        barcode,
                        name: itemName || `未命名機型 (${barcode})`,
                        stock: 0
                    };
                } else if (itemName) {
                    state.catalog[barcode].name = itemName;
                }

                // 決定要寫入哪一張出貨單
                let targetOrder = getActiveOrder();
                if (targetOrderName) {
                    const found = Object.values(state.orders).find(o => o.name === targetOrderName || o.id === targetOrderName);
                    if (found) {
                        targetOrder = found;
                    } else {
                        const newId = `ORD-${Date.now()}-${Math.floor(Math.random() * 1000)}`;
                        state.orders[newId] = {
                            id: newId,
                            name: targetOrderName,
                            note: '',
                            createdAt: Date.now(),
                            items: [],
                            logs: [],
                            lastAction: null
                        };
                        targetOrder = state.orders[newId];
                    }
                }

                const existingItem = targetOrder.items.find(i => i.barcode === barcode);
                if (existingItem) {
                    existingItem.expected += qty;
                } else {
                    targetOrder.items.push({ barcode, expected: qty, shipped: 0 });
                }

                importedItemsCount++;
                touchedOrders.add(targetOrder.name);
                lastTargetOrderId = targetOrder.id;
            });

            if (importedItemsCount === 0) {
                showToast('error', '未解析到有效條碼資料，請檢查格式！');
                return;
            }

            state.activeOrderId = lastTargetOrderId;
            saveState();
            renderAll();
            closeModal();
            showToast('success', `✅ 成功匯入 ${importedItemsCount} 筆明細至 ${touchedOrders.size} 張出貨單！`);
        }

        // 模式切換與畫面總渲染
        function switchMode(newMode) {
            state.mode = newMode;
            detectedBarcode = null;
            saveState();
            renderAll();
        }

        function renderAll() {
            updateSoundUI();
            updateTabsUI();
            renderOrderSelectorBar();
            renderViewfinderCard();
            renderUndoButton();
            renderOutboundList();
            renderInventoryList();
            renderLogs();
        }

        function updateTabsUI() {
            const inBtn = document.getElementById('tabInboundBtn');
            const outBtn = document.getElementById('tabOutboundBtn');
            const badge = document.getElementById('modeBadge');
            const multiBar = document.getElementById('multiOrderBar');
            const inSec = document.getElementById('inboundSection');
            const outSec = document.getElementById('outboundSection');
            const logsTitle = document.getElementById('logsSectionTitle');

            if (state.mode === 'outbound') {
                outBtn.className = 'py-2 px-2.5 rounded-lg font-black text-xs sm:text-sm flex items-center justify-center gap-1.5 transition bg-emerald-600 text-white shadow';
                inBtn.className = 'py-2 px-2.5 rounded-lg font-black text-xs sm:text-sm flex items-center justify-center gap-1.5 transition text-slate-300 hover:text-white';
                badge.className = 'px-2 py-1 rounded-lg text-[11px] font-black bg-emerald-100 text-emerald-800';
                badge.textContent = '📤 出貨核對';
                multiBar.classList.remove('hidden');
                outSec.classList.remove('hidden');
                inSec.classList.add('hidden');
                logsTitle.textContent = '本單掃描登記紀錄';
            } else {
                inBtn.className = 'py-2 px-2.5 rounded-lg font-black text-xs sm:text-sm flex items-center justify-center gap-1.5 transition bg-blue-600 text-white shadow';
                outBtn.className = 'py-2 px-2.5 rounded-lg font-black text-xs sm:text-sm flex items-center justify-center gap-1.5 transition text-slate-300 hover:text-white';
                badge.className = 'px-2 py-1 rounded-lg text-[11px] font-black bg-blue-100 text-blue-800';
                badge.textContent = '📥 總倉入庫';
                multiBar.classList.add('hidden');
                inSec.classList.remove('hidden');
                outSec.classList.add('hidden');
                logsTitle.textContent = '總倉入庫登記紀錄';
            }
        }

        function renderOrderSelectorBar() {
            const selector = document.getElementById('orderSelector');
            const countBadge = document.getElementById('orderTotalCountBadge');
            const ordersList = Object.values(state.orders);

            countBadge.textContent = `共 ${ordersList.length} 張單據`;

            selector.innerHTML = ordersList.map(order => {
                const shipped = order.items.reduce((s, i) => s + i.shipped, 0);
                const expected = order.items.reduce((s, i) => s + i.expected, 0);
                const statusMark = expected > 0 && shipped >= expected ? '✅' : '📦';
                const selected = order.id === state.activeOrderId ? 'selected' : '';
                return `<option value="${escapeHtml(order.id)}" ${selected}>${statusMark} ${escapeHtml(order.name)}（進度 ${shipped}/${expected}）</option>`;
            }).join('');
        }

        function renderUndoButton() {
            const btn = document.getElementById('undoLastBtn');
            const hasUndo = state.mode === 'inbound'
                ? Boolean(state.inboundLastAction)
                : Boolean(getActiveOrder().lastAction);

            if (hasUndo) {
                btn.disabled = false;
                btn.className = 'py-3.5 px-2 rounded-xl bg-amber-100 hover:bg-amber-200 text-amber-900 font-black text-xs sm:text-sm border border-amber-300 flex items-center justify-center gap-1 transition cursor-pointer whitespace-nowrap';
            } else {
                btn.disabled = true;
                btn.className = 'py-3.5 px-2 rounded-xl bg-slate-100 text-slate-600 font-black text-xs sm:text-sm border border-slate-200 flex items-center justify-center gap-1 transition cursor-not-allowed whitespace-nowrap';
            }
        }

        function renderOutboundList() {
            const activeOrder = getActiveOrder();
            const container = document.getElementById('outboundListContainer');
            const titleEl = document.getElementById('activeOrderTitleDisplay');
            const subLabelEl = document.getElementById('activeOrderSubLabel');
            const noteInput = document.getElementById('orderNoteInput');

            titleEl.textContent = activeOrder.name;
            subLabelEl.textContent = `單號識別碼：${activeOrder.id}`;
            noteInput.value = activeOrder.note || '';

            const totalShipped = activeOrder.items.reduce((s, o) => s + o.shipped, 0);
            const totalExpected = activeOrder.items.reduce((s, o) => s + o.expected, 0);
            const pct = totalExpected > 0 ? Math.min(100, Math.round((totalShipped / totalExpected) * 100)) : 0;

            document.getElementById('outboundProgressText').textContent = `${totalShipped} / ${totalExpected} 台 (${pct}%)`;
            document.getElementById('outboundProgressBar').style.width = `${pct}%`;

            // 計算篩選器數量
            const allCount = activeOrder.items.length;
            const doneCount = activeOrder.items.filter(o => o.shipped >= o.expected).length;
            const pendingCount = allCount - doneCount;

            document.getElementById('countAll').textContent = allCount;
            document.getElementById('countPending').textContent = pendingCount;
            document.getElementById('countDone').textContent = doneCount;

            // 更新篩選按鈕樣式
            const fAll = document.getElementById('filterAllBtn');
            const fPen = document.getElementById('filterPendingBtn');
            const fDone = document.getElementById('filterDoneBtn');
            const activeCls = 'py-2 px-2 rounded-lg font-black text-xs bg-white text-slate-900 shadow-sm transition';
            const inactiveCls = 'py-2 px-2 rounded-lg font-black text-xs text-slate-600 hover:text-slate-900 transition';

            fAll.className = state.orderFilter === 'all' ? activeCls : inactiveCls;
            fPen.className = state.orderFilter === 'pending' ? activeCls : inactiveCls;
            fDone.className = state.orderFilter === 'done' ? activeCls : inactiveCls;

            const filteredItems = activeOrder.items.filter(o => {
                if (state.orderFilter === 'pending') return o.shipped < o.expected;
                if (state.orderFilter === 'done') return o.shipped >= o.expected;
                return true;
            });

            if (activeOrder.items.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-8 px-4 bg-slate-50 rounded-2xl border border-dashed border-slate-300 space-y-2">
                        <p class="font-black text-slate-700 text-sm">【${escapeHtml(activeOrder.name)}】尚未建立應出貨型號</p>
                        <p class="text-xs text-slate-500">可點上方「匯入清單/CSV」批次貼入，或點右上角「+ 新增型號」</p>
                    </div>`;
                return;
            }

            if (filteredItems.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-6 px-4 bg-slate-50 rounded-2xl border border-slate-200">
                        <p class="font-bold text-slate-500 text-xs">此篩選分類下目前沒有項目</p>
                    </div>`;
                return;
            }

            container.innerHTML = filteredItems.map(order => {
                const cat = state.catalog[order.barcode];
                const name = cat ? cat.name : `未命名機型 (${order.barcode})`;
                const stock = cat ? cat.stock : 0;
                const isDone = order.shipped >= order.expected;

                return `
                <div class="rounded-2xl border-2 ${isDone ? 'border-emerald-400 bg-emerald-50/50' : 'border-slate-200 bg-white'} p-3.5">
                    <div class="flex items-start justify-between gap-2">
                        <div class="min-w-0 flex-1">
                            <div class="flex items-center gap-1.5 flex-wrap mb-1">
                                <span class="font-mono text-xs font-bold px-2 py-0.5 rounded bg-slate-900 text-amber-400">${escapeHtml(order.barcode)}</span>
                                <span class="px-2 py-0.5 rounded text-[11px] font-black ${isDone ? 'bg-emerald-600 text-white' : 'bg-amber-100 text-amber-800'}">
                                    ${isDone ? '✅ 已核對完成' : `尚缺 ${order.expected - order.shipped} 台`}
                                </span>
                                <span class="text-[11px] text-slate-500 font-bold">總倉庫存：${stock}</span>
                            </div>
                            <div onclick="openNamingModal('${escapeHtml(order.barcode)}')" class="font-black text-slate-900 text-base cursor-pointer hover:underline leading-snug">
                                ${escapeHtml(name)}
                            </div>
                        </div>
                        <button onclick="removeOutboundItem('${escapeHtml(order.barcode)}')" class="p-1.5 text-slate-400 hover:text-rose-600 shrink-0" title="從本單移除">
                            <i data-lucide="trash-2" class="w-4 h-4"></i>
                        </button>
                    </div>

                    <div class="mt-3 pt-2.5 border-t border-slate-100 flex items-center justify-between gap-2">
                        <span class="text-xs font-bold text-slate-500">已核對 / 應出：</span>
                        <div class="flex items-center gap-1.5">
                            <button onclick="adjustOutboundShipped('${escapeHtml(order.barcode)}', -1)" class="w-9 h-9 rounded-xl bg-slate-100 hover:bg-slate-200 border border-slate-300 font-black text-slate-800 text-sm">-1</button>
                            <div class="min-w-[82px] text-center px-2.5 py-1.5 rounded-xl bg-slate-900 text-white font-black text-sm">
                                <span class="${isDone ? 'text-emerald-400' : 'text-amber-400'}">${order.shipped}</span> / ${order.expected} 台
                            </div>
                            <button onclick="adjustOutboundShipped('${escapeHtml(order.barcode)}', 1)" class="w-9 h-9 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-black text-sm">+1</button>
                        </div>
                    </div>
                </div>`;
            }).join('');
            lucide.createIcons();
        }

        function adjustOutboundShipped(barcode, delta) {
            const activeOrder = getActiveOrder();
            const orderItem = activeOrder.items.find(o => o.barcode === barcode);
            if (!orderItem) return;

            const nextVal = orderItem.shipped + delta;
            if (nextVal < 0) return;
            if (nextVal > orderItem.expected) {
                playTone('error');
                showToast('error', `🚫 已達應出上限（${orderItem.expected} 台），不可超刷！`);
                return;
            }

            orderItem.shipped = nextVal;
            const cat = state.catalog[barcode];
            if (cat) {
                cat.stock = Math.max(0, cat.stock - delta);
            }
            if (delta > 0) {
                const logId = Date.now() + Math.random();
                addOrderLog(activeOrder, logId, barcode, cat ? cat.name : barcode);
                activeOrder.lastAction = { type: 'out', barcode, logId };
                playTone('confirm');
            }
            saveState();
            renderAll();
        }

        function removeOutboundItem(barcode) {
            const activeOrder = getActiveOrder();
            activeOrder.items = activeOrder.items.filter(o => o.barcode !== barcode);
            saveState();
            renderAll();
        }

        function renderInventoryList() {
            const container = document.getElementById('inventoryListContainer');
            const items = Object.values(state.catalog);
            const totalStock = items.reduce((sum, i) => sum + (i.stock || 0), 0);
            document.getElementById('totalStockCount').textContent = totalStock;

            if (items.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-8 px-4 bg-slate-50 rounded-2xl border border-dashed border-slate-300">
                        <p class="font-bold text-slate-600 text-sm">目前尚無任何機型庫存資料</p>
                        <p class="text-xs text-slate-400 mt-1">請掃描紙箱條碼並按「確認入庫登記」即可自動建檔累計</p>
                    </div>`;
                return;
            }

            container.innerHTML = items.map(item => `
                <div class="rounded-2xl border border-slate-200 bg-slate-50/70 p-3.5 flex items-center justify-between gap-3">
                    <div class="min-w-0 flex-1">
                        <div class="flex items-center gap-2 mb-1">
                            <span class="font-mono text-xs font-bold px-2 py-0.5 rounded bg-slate-900 text-amber-400">${escapeHtml(item.barcode)}</span>
                        </div>
                        <div onclick="openNamingModal('${escapeHtml(item.barcode)}')" class="font-black text-slate-900 text-base leading-snug cursor-pointer hover:underline flex items-center gap-1.5">
                            <span>${escapeHtml(item.name)}</span>
                            <i data-lucide="pencil" class="w-3.5 h-3.5 text-slate-400 shrink-0"></i>
                        </div>
                    </div>
                    <div class="flex items-center gap-1.5 shrink-0">
                        <button onclick="adjustCatalogStock('${escapeHtml(item.barcode)}', -1)" class="w-9 h-9 rounded-xl bg-white border border-slate-300 font-black text-slate-700 hover:bg-slate-100">-1</button>
                        <div class="min-w-[60px] text-center py-1.5 px-2 rounded-xl bg-slate-900 text-white font-black text-sm">
                            ${item.stock} <span class="text-[11px] font-normal text-slate-300">台</span>
                        </div>
                        <button onclick="adjustCatalogStock('${escapeHtml(item.barcode)}', 1)" class="w-9 h-9 rounded-xl bg-blue-600 text-white font-black hover:bg-blue-500">+1</button>
                    </div>
                </div>
            `).join('');
            lucide.createIcons();
        }

        function adjustCatalogStock(barcode, delta) {
            const item = state.catalog[barcode];
            if (!item) return;
            item.stock = Math.max(0, item.stock + delta);
            saveState();
            renderAll();
        }

        // 命名與新增彈窗
        function openNamingModalForDetected() {
            if (!detectedBarcode) return;
            openNamingModal(detectedBarcode);
        }

        function openNamingModal(barcode) {
            const existing = state.catalog[barcode];
            const currentName = existing ? existing.name : '';

            document.getElementById('modalTitle').textContent = '✏️ 設定機器型號名稱';
            document.getElementById('modalBody').innerHTML = `
                <div class="text-xs font-mono font-bold bg-slate-100 text-slate-700 px-3 py-2 rounded-xl">
                    條碼：${escapeHtml(barcode)}
                </div>
                <div>
                    <label class="block text-xs font-black text-slate-700 mb-1">機器品牌與型號 *</label>
                    <input id="modalModelNameInput" type="text" value="${escapeHtml(currentName)}" placeholder="例如：Miele 洗碗機 G7104 / svago 烤箱"
                        class="w-full px-3 py-3 rounded-xl border-2 border-slate-300 font-bold text-base focus:outline-none focus:border-slate-900">
                </div>
            `;
            document.getElementById('modalFooter').innerHTML = `
                <button onclick="closeModal()" class="px-4 py-2.5 rounded-xl bg-slate-100 text-slate-700 font-bold text-sm">取消</button>
                <button onclick="saveModelName('${escapeHtml(barcode)}')" class="px-4 py-2.5 rounded-xl bg-slate-900 text-white font-black text-sm">儲存型號</button>
            `;
            showModal();
            setTimeout(() => document.getElementById('modalModelNameInput').focus(), 50);
        }

        function saveModelName(barcode) {
            const name = document.getElementById('modalModelNameInput').value.trim();
            if (!name) return;
            if (!state.catalog[barcode]) {
                state.catalog[barcode] = { barcode, name, stock: 0 };
            } else {
                state.catalog[barcode].name = name;
            }
            saveState();
            renderAll();
            closeModal();
            showToast('success', `✅ 已更新型號名稱：${name}`);
        }

        function openAddModelModal() {
            document.getElementById('modalTitle').textContent = '➕ 手動建立總倉機型';
            document.getElementById('modalBody').innerHTML = `
                <div>
                    <label class="block text-xs font-black text-slate-700 mb-1">商品條碼 *</label>
                    <input id="newModelBarcode" type="text" placeholder="輸入或刷入條碼"
                        class="w-full px-3 py-2.5 rounded-xl border border-slate-300 font-mono font-bold text-sm">
                </div>
                <div>
                    <label class="block text-xs font-black text-slate-700 mb-1">機器型號名稱 *</label>
                    <input id="newModelName" type="text" placeholder="輸入品牌與型號"
                        class="w-full px-3 py-2.5 rounded-xl border border-slate-300 font-bold text-sm">
                </div>
                <div>
                    <label class="block text-xs font-black text-slate-700 mb-1">初始總倉庫存台數</label>
                    <input id="newModelStock" type="number" min="0" value="1"
                        class="w-full px-3 py-2.5 rounded-xl border border-slate-300 font-bold text-sm">
                </div>
            `;
            document.getElementById('modalFooter').innerHTML = `
                <button onclick="closeModal()" class="px-4 py-2.5 rounded-xl bg-slate-100 text-slate-700 font-bold text-sm">取消</button>
                <button onclick="saveNewModel()" class="px-4 py-2.5 rounded-xl bg-blue-600 text-white font-black text-sm">確定建立</button>
            `;
            showModal();
        }

        function saveNewModel() {
            const barcode = document.getElementById('newModelBarcode').value.trim().replace(/\s+/g, '');
            const name = document.getElementById('newModelName').value.trim() || `未命名機型 (${barcode})`;
            const stock = Math.max(0, parseInt(document.getElementById('newModelStock').value, 10) || 0);
            if (!barcode) return;

            state.catalog[barcode] = { barcode, name, stock };
            saveState();
            renderAll();
            closeModal();
        }

        function openAddOutboundOrderModal() {
            const activeOrder = getActiveOrder();
            const catalogItems = Object.values(state.catalog);
            const optionsHtml = catalogItems.map(c =>
                `<option value="${escapeHtml(c.barcode)}">${escapeHtml(c.name)} (${escapeHtml(c.barcode)}) - 總庫存:${c.stock}</option>`
            ).join('');

            document.getElementById('modalTitle').textContent = `📤 新增應出貨型號至【${activeOrder.name}】`;
            document.getElementById('modalBody').innerHTML = `
                ${catalogItems.length > 0 ? `
                <div>
                    <label class="block text-xs font-black text-slate-700 mb-1">從現有主檔機型選擇</label>
                    <select id="selectCatalogModel" onchange="onSelectCatalogForOutbound()" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 font-bold text-sm bg-white">
                        <option value="">-- 請選擇或下方直接輸入條碼 --</option>
                        ${optionsHtml}
                    </select>
                </div>` : ''}
                <div>
                    <label class="block text-xs font-black text-slate-700 mb-1">商品條碼 *</label>
                    <input id="outBarcodeInput" type="text" value="${detectedBarcode || ''}" placeholder="輸入或刷入條碼"
                        class="w-full px-3 py-2.5 rounded-xl border border-slate-300 font-mono font-bold text-sm">
                </div>
                <div>
                    <label class="block text-xs font-black text-slate-700 mb-1">機器型號名稱</label>
                    <input id="outNameInput" type="text" placeholder="若為新條碼可填寫型號名稱"
                        class="w-full px-3 py-2.5 rounded-xl border border-slate-300 font-bold text-sm">
                </div>
                <div>
                    <label class="block text-xs font-black text-slate-700 mb-1">本單應出數量 (台) *</label>
                    <input id="outExpectedInput" type="number" min="1" value="1"
                        class="w-full px-3 py-2.5 rounded-xl border border-slate-300 font-bold text-sm">
                </div>
            `;
            document.getElementById('modalFooter').innerHTML = `
                <button onclick="closeModal()" class="px-4 py-2.5 rounded-xl bg-slate-100 text-slate-700 font-bold text-sm">取消</button>
                <button onclick="saveOutboundOrderItem()" class="px-4 py-2.5 rounded-xl bg-emerald-600 text-white font-black text-sm">加入本出貨單</button>
            `;
            showModal();
        }

        function onSelectCatalogForOutbound() {
            const sel = document.getElementById('selectCatalogModel');
            if (!sel || !sel.value) return;
            const item = state.catalog[sel.value];
            if (item) {
                document.getElementById('outBarcodeInput').value = item.barcode;
                document.getElementById('outNameInput').value = item.name;
            }
        }

        function saveOutboundOrderItem() {
            const activeOrder = getActiveOrder();
            const barcode = document.getElementById('outBarcodeInput').value.trim().replace(/\s+/g, '');
            const name = document.getElementById('outNameInput').value.trim();
            const expected = Math.max(1, parseInt(document.getElementById('outExpectedInput').value, 10) || 1);
            if (!barcode) return;

            if (!state.catalog[barcode]) {
                state.catalog[barcode] = {
                    barcode,
                    name: name || `未命名機型 (${barcode})`,
                    stock: 0
                };
            } else if (name) {
                state.catalog[barcode].name = name;
            }

            const existing = activeOrder.items.find(o => o.barcode === barcode);
            if (existing) {
                existing.expected = expected;
            } else {
                activeOrder.items.push({ barcode, expected, shipped: 0 });
            }

            saveState();
            renderAll();
            closeModal();
        }

        function confirmResetOutbound() {
            const activeOrder = getActiveOrder();
            document.getElementById('modalTitle').textContent = '歸零本單核對進度？';
            document.getElementById('modalBody').innerHTML = `<p class="text-sm text-slate-600">這將把【<b>${escapeHtml(activeOrder.name)}</b>】的所有已掃描數量歸零（保留型號清單，方便重新點貨）。</p>`;
            document.getElementById('modalFooter').innerHTML = `
                <button onclick="closeModal()" class="px-4 py-2 rounded-xl bg-slate-100 text-slate-700 font-bold text-sm">取消</button>
                <button onclick="executeResetOutbound()" class="px-4 py-2 rounded-xl bg-rose-600 text-white font-black text-sm">確定歸零</button>
            `;
            showModal();
        }

        function executeResetOutbound() {
            const activeOrder = getActiveOrder();
            activeOrder.items.forEach(item => { item.shipped = 0; });
            activeOrder.logs = [];
            activeOrder.lastAction = null;
            saveState();
            renderAll();
            closeModal();
            showToast('warning', `🔄 已歸零【${activeOrder.name}】核對進度`);
        }

        function confirmClearDemoData() {
            document.getElementById('modalTitle').textContent = '清空所有範例與本機資料？';
            document.getElementById('modalBody').innerHTML = `<p class="text-sm text-slate-600">這將清除目前所有預設範例出貨單與紀錄，並建立一張全新的空白出貨單讓您正式開始作業。</p>`;
            document.getElementById('modalFooter').innerHTML = `
                <button onclick="closeModal()" class="px-4 py-2 rounded-xl bg-slate-100 text-slate-700 font-bold text-sm">取消</button>
                <button onclick="executeClearAllData()" class="px-4 py-2 rounded-xl bg-rose-600 text-white font-black text-sm">確定清空重新開始</button>
            `;
            showModal();
        }

        function executeClearAllData() {
            state.catalog = {};
            state.orders = {};
            state.inboundLogs = [];
            state.inboundLastAction = null;
            state.activeOrderId = '';
            ensureAtLeastOneOrder();
            detectedBarcode = null;
            clearCooldownTimer();
            saveState();
            renderAll();
            closeModal();
            showToast('success', '✨ 已清空範例資料，已建立全新空白出貨單');
        }

        function showModal() {
            const m = document.getElementById('customModal');
            m.classList.remove('hidden');
            m.classList.add('flex');
        }

        function closeModal() {
            const m = document.getElementById('customModal');
            m.classList.add('hidden');
            m.classList.remove('flex');
        }

        // 操作時間軸紀錄
        function addOrderLog(order, id, barcode, name) {
            const now = new Date();
            const time = `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}:${String(now.getSeconds()).padStart(2, '0')}`;
            order.logs.unshift({ id, time, type: 'out', barcode, name });
            if (order.logs.length > 80) order.logs.pop();
        }

        function addInboundLog(id, barcode, name) {
            const now = new Date();
            const time = `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}:${String(now.getSeconds()).padStart(2, '0')}`;
            state.inboundLogs.unshift({ id, time, type: 'in', barcode, name });
            if (state.inboundLogs.length > 80) state.inboundLogs.pop();
        }

        function clearHistoryLogs() {
            if (state.mode === 'inbound') {
                state.inboundLogs = [];
            } else {
                getActiveOrder().logs = [];
            }
            saveState();
            renderLogs();
        }

        function renderLogs() {
            const container = document.getElementById('logsContainer');
            const logs = state.mode === 'inbound' ? state.inboundLogs : getActiveOrder().logs;

            if (!logs || logs.length === 0) {
                container.innerHTML = '<p class="text-slate-400 text-center py-4">尚無掃描登記紀錄</p>';
                return;
            }
            container.innerHTML = logs.map(l => {
                const isIn = l.type === 'in';
                return `
                <div class="flex items-center justify-between gap-2 py-2 px-2.5 rounded-xl bg-slate-50 border border-slate-100">
                    <div class="min-w-0 flex-1">
                        <span class="font-mono text-slate-400 mr-1.5">${l.time}</span>
                        <span class="font-bold text-slate-900">${escapeHtml(l.name)}</span>
                        <span class="font-mono text-[11px] text-slate-500 ml-1">(${escapeHtml(l.barcode)})</span>
                    </div>
                    <span class="px-2 py-0.5 rounded-md font-black shrink-0 ${isIn ? 'bg-blue-100 text-blue-800' : 'bg-emerald-100 text-emerald-800'}">
                        ${isIn ? '📥 入庫 +1' : '📤 出貨 +1'}
                    </span>
                </div>`;
            }).join('');
        }

        // LINE 回報複製（支援本單回報 & 全部單號總回報）
        function copyLineReport(allOrders = false) {
            const now = new Date().toLocaleString('zh-TW', { hour12: false });
            let lines = [];

            if (!allOrders) {
                const order = getActiveOrder();
                const totalShipped = order.items.reduce((s, o) => s + o.shipped, 0);
                const totalExpected = order.items.reduce((s, o) => s + o.expected, 0);
                const pct = totalExpected > 0 ? Math.round((totalShipped / totalExpected) * 100) : 0;

                lines.push(`📦 【倉庫出貨核對回報】`);
                lines.push(`單號/案場：${order.name}`);
                if (order.note) lines.push(`備註資訊：${order.note}`);
                lines.push(`回報時間：${now}`);
                lines.push(`核對總進度：${totalShipped} / ${totalExpected} 台 (${pct}%)`);
                lines.push(`--------------------`);

                const completed = order.items.filter(o => o.shipped >= o.expected);
                const pending = order.items.filter(o => o.shipped < o.expected);

                if (completed.length > 0) {
                    lines.push(`✅ 【已完成項目 (${completed.length}項)】`);
                    completed.forEach((o, i) => {
                        const name = state.catalog[o.barcode] ? state.catalog[o.barcode].name : o.barcode;
                        lines.push(`${i + 1}. ${name}：${o.shipped}/${o.expected} 台`);
                    });
                }

                if (pending.length > 0) {
                    if (completed.length > 0) lines.push(``);
                    lines.push(`⏳ 【未完成 / 尚缺項目 (${pending.length}項)】`);
                    pending.forEach((o, i) => {
                        const name = state.catalog[o.barcode] ? state.catalog[o.barcode].name : o.barcode;
                        lines.push(`${i + 1}. ${name}：已出 ${o.shipped} / 應出 ${o.expected} 台（缺 ${o.expected - o.shipped} 台）`);
                    });
                }

                if (order.items.length === 0) {
                    lines.push(`（本單尚未建立出貨項目）`);
                }
            } else {
                const ordersList = Object.values(state.orders);
                lines.push(`📋 【倉庫多出貨單總彙整回報】`);
                lines.push(`回報時間：${now}`);
                lines.push(`單據總數：共 ${ordersList.length} 張`);
                lines.push(`====================`);

                ordersList.forEach((order, idx) => {
                    const totalShipped = order.items.reduce((s, o) => s + o.shipped, 0);
                    const totalExpected = order.items.reduce((s, o) => s + o.expected, 0);
                    const pct = totalExpected > 0 ? Math.round((totalShipped / totalExpected) * 100) : 0;
                    const mark = totalExpected > 0 && totalShipped >= totalExpected ? '✅' : '⏳';

                    lines.push(`${idx + 1}. ${mark} 【${order.name}】進度：${totalShipped}/${totalExpected} 台 (${pct}%)`);
                    order.items.forEach(o => {
                        const name = state.catalog[o.barcode] ? state.catalog[o.barcode].name : o.barcode;
                        const itemMark = o.shipped >= o.expected ? '✔' : '•';
                        lines.push(`   ${itemMark} ${name}：${o.shipped}/${o.expected} 台`);
                    });
                    lines.push(`--------------------`);
                });
            }

            const helper = document.getElementById('clipboardHelper');
            helper.value = lines.join('\n');
            helper.select();
            helper.setSelectionRange(0, 99999);
            try {
                document.execCommand('copy');
                playTone('confirm');
                showToast('success', allOrders ? '📋 已複製全部出貨單總回報，可貼上 LINE！' : '📋 已複製本單 LINE 回報文字！');
            } catch (e) {
                showToast('error', '複製失敗，請手動選取複製');
            }
        }

        // Excel CSV 匯出（含 UTF-8 BOM 防亂碼）
        function exportCSV(allOrders = false) {
            const dateStr = new Date().toISOString().slice(0, 10);
            let csv = '\uFEFF單號識別碼,出貨單/案場名稱,單據備註,商品條碼,機器型號名稱,應出數量,實出數量,尚缺數量,核對狀態\n';

            const targetOrders = allOrders ? Object.values(state.orders) : [getActiveOrder()];

            targetOrders.forEach(order => {
                if (order.items.length === 0) {
                    csv += `"${escapeCsv(order.id)}","${escapeCsv(order.name)}","${escapeCsv(order.note)}","","","","0","0","尚無明細"\n`;
                } else {
                    order.items.forEach(item => {
                        const name = state.catalog[item.barcode] ? state.catalog[item.barcode].name : item.barcode;
                        const shortage = Math.max(0, item.expected - item.shipped);
                        const status = shortage === 0 ? '已完成' : '未完成';
                        csv += `"${escapeCsv(order.id)}","${escapeCsv(order.name)}","${escapeCsv(order.note)}","\t${escapeCsv(item.barcode)}","${escapeCsv(name)}","${item.expected}","${item.shipped}","${shortage}","${status}"\n`;
                    });
                }
            });

            const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            const fileName = allOrders
                ? `倉庫全部出貨單核對報表_${dateStr}.csv`
                : `出貨單核對_${getActiveOrder().name.replace(/[\\/:*?"<>|]/g, '_')}_${dateStr}.csv`;
            a.download = fileName;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
            showToast('success', `📊 已匯出 Excel CSV 報表（${fileName}）`);
        }

        function escapeCsv(val) {
            return String(val || '').replace(/"/g, '""');
        }

        function showToast(type, text) {
            const banner = document.getElementById('toastBanner');
            const box = document.getElementById('toastBox');
            const icon = document.getElementById('toastIcon');
            const txt = document.getElementById('toastText');

            banner.classList.remove('hidden');
            txt.textContent = text;

            if (type === 'success') {
                box.className = 'rounded-xl p-3 shadow-sm border-2 bg-emerald-50 border-emerald-500 text-emerald-950 flex items-center justify-between gap-2';
                icon.setAttribute('data-lucide', 'check-circle-2');
            } else if (type === 'warning') {
                box.className = 'rounded-xl p-3 shadow-sm border-2 bg-amber-50 border-amber-500 text-amber-950 flex items-center justify-between gap-2';
                icon.setAttribute('data-lucide', 'undo-2');
            } else {
                box.className = 'rounded-xl p-3 shadow-sm border-2 bg-rose-50 border-rose-600 text-rose-950 flex items-center justify-between gap-2';
                icon.setAttribute('data-lucide', 'alert-octagon');
            }
            lucide.createIcons();
        }

        function hideToast() {
            document.getElementById('toastBanner').classList.add('hidden');
        }

        function escapeHtml(str) {
            return String(str)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#039;');
        }
    </script>
</body>
</html>/index.html
