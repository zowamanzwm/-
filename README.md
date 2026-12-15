<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>倉庫進出貨系統 v1.1.0</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://unpkg.com/html5-qrcode" type="text/javascript"></script>
  <style>
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, "Noto Sans TC", sans-serif;
      background-color: #f1f5f9;
      -webkit-tap-highlight-color: transparent;
    }
    @keyframes cooldownShrink {
      from { width: 100%; }
      to { width: 0%; }
    }
    .cooldown-bar {
      animation: cooldownShrink 2s linear forwards;
    }
    #reader video {
      border-radius: 0.75rem;
      object-fit: cover;
    }
  </style>
</head>
<body class="text-slate-800 pb-12">

  <!-- 頂部深色主控區 -->
  <header class="bg-slate-900 text-white px-4 pt-5 pb-6 rounded-b-3xl shadow-lg">
    <div class="max-w-xl mx-auto">
      <div class="flex items-center justify-between gap-2 pb-3 border-b border-slate-700">
        <div>
          <div class="flex items-center gap-2 flex-wrap">
            <h1 class="text-xl font-bold tracking-wide">倉庫進出貨系統</h1>
            <span class="text-xs font-mono bg-emerald-600/30 text-emerald-300 border border-emerald-500/40 px-2 py-0.5 rounded-full">v1.1.0 乾淨空殼與備份版</span>
          </div>
          <p class="text-xs text-slate-400 mt-1">多單號條碼核對 · 本機儲存 · 備份還原</p>
        </div>
        <button id="soundToggleBtn" onclick="toggleSound()" class="shrink-0 text-xs bg-slate-800 hover:bg-slate-700 border border-slate-600 px-3 py-1.5 rounded-full flex items-center gap-1">
          <span id="soundIcon">🔊</span>
          <span id="soundText">音效開</span>
        </button>
      </div>

      <!-- 工具快捷列 -->
      <div class="flex flex-wrap items-center gap-2 mt-3">
        <button onclick="openBackupModal()" class="text-xs bg-amber-500 hover:bg-amber-600 text-slate-950 font-semibold px-3 py-1.5 rounded-full flex items-center gap-1 shadow-sm">
          <span>💾</span> 備份 / 還原
        </button>
        <span id="modeBadge" class="text-xs bg-slate-800 border border-slate-700 text-sky-300 px-3 py-1.5 rounded-full">
          📦 出貨核對模式
        </span>
      </div>

      <!-- 模式切換 -->
      <div class="grid grid-cols-2 gap-2 bg-slate-800 p-1 rounded-xl mt-3 border border-slate-700">
        <button id="tabOutbound" onclick="switchMode('outbound')" class="py-2 text-sm font-bold rounded-lg bg-emerald-600 text-white shadow transition">
          🚚 出貨核對 (多單)
        </button>
        <button id="tabInbound" onclick="switchMode('inbound')" class="py-2 text-sm font-bold rounded-lg text-slate-300 hover:text-white transition">
          📥 入庫總倉登記
        </button>
      </div>

      <!-- 出貨單切換區 (僅出貨模式顯示) -->
      <div id="orderSelectorBox" class="mt-4 bg-slate-800/90 border border-slate-700 rounded-2xl p-3">
        <div class="flex items-center justify-between text-xs text-slate-400 mb-1.5">
          <span>📋 目前作業出貨單 / 案場</span>
          <span id="orderCountLabel">共 0 張單據</span>
        </div>
        <select id="orderSelect" onchange="changeCurrentOrder(this.value)" class="w-full bg-slate-900 text-white text-sm font-semibold border border-emerald-500/60 rounded-xl px-3 py-2.5 focus:outline-none focus:ring-2 focus:ring-emerald-500">
          <option value="">（尚無出貨單，請新增或匯入）</option>
        </select>

        <div class="grid grid-cols-3 gap-2 mt-2.5">
          <button onclick="createNewOrderPrompt()" class="bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-bold py-2 px-2 rounded-xl flex items-center justify-center gap-1">
            <span>➕</span> 新增單號
          </button>
          <button onclick="openImportModal()" class="bg-blue-600 hover:bg-blue-500 text-white text-xs font-bold py-2 px-2 rounded-xl flex items-center justify-center gap-1">
            <span>📄</span> 匯入清單/CSV
          </button>
          <button onclick="deleteCurrentOrder()" class="bg-rose-950/90 hover:bg-rose-900 text-rose-200 border border-rose-700/60 text-xs font-bold py-2 px-2 rounded-xl flex items-center justify-center gap-1">
            <span>🗑️</span> 刪除目前單號
          </button>
        </div>
      </div>
    </div>
  </header>

  <main class="max-w-xl mx-auto px-4 mt-4 space-y-4">

    <!-- 掃描與輸入操作卡片 -->
    <section class="bg-white rounded-2xl shadow-sm border border-slate-200 p-4 space-y-3">
      <div id="scanStatusBanner" class="bg-slate-50 border border-slate-200 rounded-xl px-3 py-2.5 text-center text-xs text-slate-600">
        🎯 請瞄準條碼、使用條碼槍掃描，或直接點擊下方清單品項登記
      </div>

      <!-- 冷卻條 -->
      <div id="cooldownWrapper" class="hidden w-full bg-slate-200 h-1.5 rounded-full overflow-hidden">
        <div id="cooldownBar" class="bg-amber-500 h-full"></div>
      </div>

      <!-- 條碼槍/手動輸入框 -->
      <div class="flex gap-2">
        <input
          id="barcodeInput"
          type="text"
          placeholder="掃描條碼或輸入料號後按 Enter..."
          class="flex-1 border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500"
          onkeydown="if(event.key==='Enter'){ event.preventDefault(); handleManualScan(); }"
        />
        <button onclick="handleManualScan()" class="bg-slate-800 hover:bg-slate-700 text-white text-sm font-bold px-4 py-2.5 rounded-xl shrink-0">
          確認
        </button>
      </div>

      <!-- 復原按鈕 -->
      <div class="flex justify-end">
        <button id="undoBtn" onclick="undoLastAction()" disabled class="text-xs bg-slate-100 disabled:opacity-40 hover:bg-slate-200 text-slate-700 font-semibold px-3 py-1.5 rounded-lg border border-slate-300 flex items-center gap-1">
          <span>↩️</span> 復原上一筆
        </button>
      </div>

      <!-- 手機鏡頭掃描按鈕 -->
      <button id="cameraToggleBtn" onclick="toggleCameraScanner()" class="w-full bg-amber-500 hover:bg-amber-600 text-slate-950 font-bold py-3 rounded-xl shadow-sm flex items-center justify-center gap-2 text-sm">
        <span>📷</span> <span id="cameraBtnText">開啟手機鏡頭掃描</span>
      </button>

      <!-- 鏡頭預覽區 -->
      <div id="cameraContainer" class="hidden pt-2">
        <div id="reader" class="w-full overflow-hidden rounded-xl border border-slate-300"></div>
        <p class="text-[11px] text-slate-500 text-center mt-1.5">辨識成功後自動登記並冷卻 2 秒防重複刷入</p>
      </div>
    </section>

    <!-- 進度統計與篩選區 -->
    <section class="bg-white rounded-2xl shadow-sm border border-slate-200 p-4">
      <div class="flex items-center justify-between mb-2">
        <h2 id="listTitle" class="font-bold text-sm text-slate-800">核對清單</h2>
        <span id="progressText" class="text-xs font-bold text-emerald-600">0 / 0 件 (0%)</span>
      </div>

      <div class="w-full bg-slate-200 h-2.5 rounded-full overflow-hidden mb-3">
        <div id="progressBar" class="bg-emerald-500 h-full transition-all duration-300" style="width: 0%"></div>
      </div>

      <!-- 篩選按鈕 + 新增單筆品項 -->
      <div class="flex items-center justify-between gap-2 flex-wrap">
        <div class="flex gap-1.5">
          <button onclick="setFilter('all')" id="filterAll" class="text-xs font-bold px-2.5 py-1 rounded-lg bg-slate-800 text-white">全部</button>
          <button onclick="setFilter('pending')" id="filterPending" class="text-xs font-bold px-2.5 py-1 rounded-lg bg-slate-100 text-slate-600">未完成</button>
          <button onclick="setFilter('done')" id="filterDone" class="text-xs font-bold px-2.5 py-1 rounded-lg bg-slate-100 text-slate-600">已完成</button>
        </div>
        <button onclick="addSingleItemPrompt()" class="text-xs font-bold text-emerald-700 bg-emerald-50 hover:bg-emerald-100 border border-emerald-200 px-2.5 py-1 rounded-lg">
          + 新增單筆料號
        </button>
      </div>

      <!-- 清單列表 -->
      <div id="itemList" class="mt-3 space-y-2"></div>
    </section>

    <!-- 回報與匯出工具區 -->
    <section class="bg-white rounded-2xl shadow-sm border border-slate-200 p-4 space-y-2.5">
      <h3 class="text-xs font-bold text-slate-500 uppercase tracking-wider">回報與報表輸出</h3>
      <div class="grid grid-cols-2 gap-2">
        <button onclick="copyLineReport(false)" class="bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold py-2.5 px-3 rounded-xl">
          📋 複製本單 LINE 回報
        </button>
        <button onclick="copyLineReport(true)" class="bg-teal-700 hover:bg-teal-800 text-white text-xs font-bold py-2.5 px-3 rounded-xl">
          📑 複製全部單號總回報
        </button>
        <button onclick="exportCSV(false)" class="bg-slate-100 hover:bg-slate-200 text-slate-800 border border-slate-300 text-xs font-bold py-2.5 px-3 rounded-xl">
          ⬇️ 匯出本單 CSV
        </button>
        <button onclick="exportCSV(true)" class="bg-slate-100 hover:bg-slate-200 text-slate-800 border border-slate-300 text-xs font-bold py-2.5 px-3 rounded-xl">
          ⬇️ 匯出全部單號 CSV
        </button>
      </div>
    </section>

  </main>

  <!-- 匯入清單 Modal -->
  <div id="importModal" class="hidden fixed inset-0 bg-slate-900/60 z-50 flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-lg w-full p-5 space-y-3 shadow-xl">
      <div class="flex items-center justify-between">
        <h3 class="font-bold text-base text-slate-800">📄 批次匯入清單 / CSV</h3>
        <button onclick="closeImportModal()" class="text-slate-400 hover:text-slate-600 text-lg font-bold">✕</button>
      </div>

      <p class="text-xs text-slate-600 leading-relaxed">
        支援兩種格式（逗號或 Tab 分隔皆可）：<br/>
        1. <b>3 欄（匯入目前單號）</b>：<code>條碼, 品名/機型, 數量</code><br/>
        2. <b>4 欄（自動按單號分組建單）</b>：<code>單號名稱, 條碼, 品名/機型, 數量</code>
      </p>

      <div class="flex items-center justify-between gap-2">
        <input type="file" id="csvFileInput" accept=".csv,.txt" onchange="handleCSVFileUpload(event)" class="text-xs text-slate-600 file:mr-2 file:py-1.5 file:px-3 file:rounded-lg file:border-0 file:text-xs file:font-bold file:bg-blue-50 file:text-blue-700 hover:file:bg-blue-100" />
        <button onclick="downloadSampleCSV()" class="text-xs text-blue-600 underline shrink-0">下載範例 CSV</button>
      </div>

      <textarea id="importTextarea" rows="6" placeholder="範例 1（加入目前單號）：&#10;4710001234567, 嵌入式洗碗機, 2&#10;4710009876543, 倒T型排油煙機, 1&#10;&#10;範例 2（4欄自動分單）：&#10;單號A-01, 4710001234567, 嵌入式洗碗機, 2&#10;單號B-02, 4710009876543, 倒T型排油煙機, 1" class="w-full border border-slate-300 rounded-xl p-3 text-xs font-mono focus:outline-none focus:ring-2 focus:ring-blue-500"></textarea>

      <div class="flex justify-end gap-2 pt-1">
        <button onclick="closeImportModal()" class="px-4 py-2 text-xs font-bold text-slate-600 bg-slate-100 rounded-xl">取消</button>
        <button onclick="processImportText()" class="px-4 py-2 text-xs font-bold text-white bg-blue-600 hover:bg-blue-700 rounded-xl">確認匯入</button>
      </div>
    </div>
  </div>

  <!-- 備份與還原 Modal -->
  <div id="backupModal" class="hidden fixed inset-0 bg-slate-900/60 z-50 flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full p-5 space-y-4 shadow-xl">
      <div class="flex items-center justify-between">
        <h3 class="font-bold text-base text-slate-800">💾 資料備份與還原 (JSON)</h3>
        <button onclick="closeBackupModal()" class="text-slate-400 hover:text-slate-600 text-lg font-bold">✕</button>
      </div>

      <p class="text-xs text-slate-600 leading-relaxed">
        更新程式前建議先「下載完整備份檔」，更新完成後再匯入該檔案，即可完整保留所有出貨單與已掃描進度。
      </p>

      <button onclick="downloadJSONBackup()" class="w-full bg-amber-500 hover:bg-amber-600 text-slate-950 font-bold text-xs py-3 rounded-xl shadow-sm">
        ⬇️ 下載完整備份檔 (.json)
      </button>

      <div class="border-t border-slate-200 pt-3 space-y-2">
        <label class="block text-xs font-bold text-slate-700">從備份檔還原：</label>
        <input type="file" id="jsonRestoreInput" accept=".json" class="w-full text-xs text-slate-600 file:mr-2 file:py-1.5 file:px-3 file:rounded-lg file:border-0 file:text-xs file:font-bold file:bg-slate-800 file:text-white" />
        <div class="grid grid-cols-2 gap-2 pt-1">
          <button onclick="restoreJSONBackup('merge')" class="bg-blue-600 hover:bg-blue-700 text-white text-xs font-bold py-2.5 rounded-xl">
            合併還原 (保留現有)
          </button>
          <button onclick="restoreJSONBackup('replace')" class="bg-rose-600 hover:bg-rose-700 text-white text-xs font-bold py-2.5 rounded-xl">
            完全覆蓋還原
          </button>
        </div>
      </div>
    </div>
  </div>

  <script>
    const APP_VERSION = "v1.1.0";
    const STORAGE_KEY = "warehouse_scanner_data_v1";

    let state = {
      mode: "outbound", // 'outbound' | 'inbound'
      currentOrderId: "",
      orders: {}, // { [orderId]: { id, name, items: [{ barcode, name, target, scanned }], history: [] } }
      inbound: {
        items: [], // [{ barcode, name, target, scanned }]
        history: []
      },
      filter: "all",
      soundEnabled: true
    };

    let html5QrCode = null;
    let isCameraRunning = false;
    let scanCooldown = false;

    // 初始化載入 (乾淨空殼，不寫死假資料)
    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          state.mode = parsed.mode || "outbound";
          state.orders = parsed.orders || {};
          state.currentOrderId = parsed.currentOrderId || Object.keys(state.orders)[0] || "";
          state.inbound = parsed.inbound || { items: [], history: [] };
          state.soundEnabled = parsed.soundEnabled !== undefined ? parsed.soundEnabled : true;
        }
      } catch (e) {
        console.error("讀取本機資料失敗", e);
      }
      renderAll();
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify({
          version: APP_VERSION,
          mode: state.mode,
          currentOrderId: state.currentOrderId,
          orders: state.orders,
          inbound: state.inbound,
          soundEnabled: state.soundEnabled
        }));
      } catch (e) {
        alert("儲存失敗，瀏覽器空間可能已滿，請先匯出備份！");
      }
    }

    // 音效回饋
    function playBeep(type) {
      if (!state.soundEnabled) return;
      try {
        const ctx = new (window.AudioContext || window.webkitAudioContext)();
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.connect(gain);
        gain.connect(ctx.destination);
        if (type === "success") {
          osc.frequency.value = 880;
          gain.gain.value = 0.15;
          osc.start();
          osc.stop(ctx.currentTime + 0.12);
        } else if (type === "complete") {
          osc.frequency.value = 1174;
          gain.gain.value = 0.18;
          osc.start();
          osc.stop(ctx.currentTime + 0.25);
        } else {
          osc.type = "sawtooth";
          osc.frequency.value = 220;
          gain.gain.value = 0.2;
          osc.start();
          osc.stop(ctx.currentTime + 0.3);
        }
      } catch (e) {}
    }

    function toggleSound() {
      state.soundEnabled = !state.soundEnabled;
      saveState();
      renderSoundBtn();
    }

    function renderSoundBtn() {
      document.getElementById("soundIcon").textContent = state.soundEnabled ? "🔊" : "🔇";
      document.getElementById("soundText").textContent = state.soundEnabled ? "音效開" : "靜音";
    }

    //
