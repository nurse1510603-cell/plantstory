[index.html](https://github.com/user-attachments/files/35727886/index.html)
<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>植感生活館｜AI 植物醫生、植物藝術照與智慧養護管家</title>
  <!-- iOS PWA 原生體驗設定 -->
  <meta name="apple-mobile-web-app-capable" content="yes">
  <meta name="mobile-web-app-capable" content="yes">
  <meta name="apple-mobile-web-app-status-bar-style" content="default">
  <meta name="apple-mobile-web-app-title" content="植感生活館">
  <meta name="theme-color" content="#F4F6F5">
  <link id="dynamic-apple-touch-icon" rel="apple-touch-icon" href="https://placehold.co/180x180/5A7A76/FAFBFB?text=🌿">

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Google Fonts: Noto Sans TC & Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Noto+Sans+TC:wght@400;500;600;700&display=swap" rel="stylesheet">

  <!-- Tailwind 莫蘭迪護眼色系與 Planta/Greg 風格配置 -->
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Noto Sans TC"', 'Inter', 'sans-serif'],
            serif: ['Georgia', '"Noto Serif TC"', 'serif'],
          },
          colors: {
            morandi: {
              bg: '#F4F6F5',          // 柔和霧白/鼠尾草霧底色
              card: '#FAFBFB',        // 柔白卡片底色
              teal: '#5A7A76',        // 莫蘭迪藍綠 (主色)
              tealDark: '#435D5A',    // 深莫蘭迪藍綠
              tealLight: '#E2ECEA',   // 淺莫蘭迪藍綠底
              sage: '#7A9A73',        // 鼠尾草綠 (輔助色)
              sageLight: '#E9F0E7',   // 淺鼠尾草綠底
              yellow: '#E5C470',      // 暖杏黃 (強調/提醒)
              yellowLight: '#FCF6E6', // 淺暖杏黃底
              text: '#2B3634',        // 深灰綠主文字
              muted: '#687774',       // 次要灰綠文字
              border: '#DDE4E2',      // 柔和邊框
              danger: '#C8767A',      // 莫蘭迪陶土紅
              dangerLight: '#F8ECEC'
            }
          },
          boxShadow: {
            'soft': '0 6px 24px -4px rgba(90, 122, 118, 0.08)',
            'float': '0 10px 30px -5px rgba(43, 54, 52, 0.14)',
            'polaroid': '0 12px 28px -6px rgba(43, 54, 52, 0.16)',
          }
        }
      }
    }
  </script>

  <style>
    body {
      background-color: #F4F6F5;
      color: #2B3634;
      -webkit-tap-highlight-color: transparent;
      padding-bottom: 104px;
    }

    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }

    .fade-in {
      animation: fadeIn 0.25s ease-out forwards;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* 語音播報聲波動畫 */
    .sound-wave span {
      display: inline-block;
      width: 3px;
      height: 12px;
      margin: 0 1.5px;
      background-color: #5A7A76;
      border-radius: 999px;
      animation: wave 1s infinite ease-in-out;
    }
    .sound-wave span:nth-child(2) { animation-delay: 0.2s; }
    .sound-wave span:nth-child(3) { animation-delay: 0.4s; }
    .sound-wave span:nth-child(4) { animation-delay: 0.1s; }
    @keyframes wave {
      0%, 100% { height: 6px; }
      50% { height: 18px; }
    }

    /* 拍立得藝術相框質感 */
    .polaroid-frame {
      background: #FCFDFC;
      padding: 12px 12px 18px 12px;
      border-radius: 18px;
      box-shadow: 0 12px 28px -6px rgba(43, 54, 52, 0.15);
      border: 1px solid #E5ECEA;
    }
  </style>
</head>
<body class="antialiased selection:bg-morandi-tealLight selection:text-morandi-tealDark">

  <!-- 頂部狀態列：所在地切換、早晨語音播報、雲端同步狀態與備份捷徑 -->
  <header class="sticky top-0 z-30 bg-morandi-bg/92 backdrop-blur-md border-b border-morandi-border/60 px-4 py-3">
    <div class="max-w-4xl mx-auto flex items-center justify-between gap-2">
      <div class="flex items-center gap-2.5 min-w-0">
        <div class="w-9 h-9 rounded-2xl bg-morandi-teal text-morandi-card flex items-center justify-center shadow-sm shrink-0">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 21v-8m0 0c-3.5 0-6-2.5-6-6 0-1.5.5-3 1.5-4C9 4.5 11 5.5 12 8c1-2.5 3-3.5 4.5-5 1 1 1.5 2.5 1.5 4 0 3.5-2.5 6-6 6z"/>
          </svg>
        </div>
        <div class="min-w-0">
          <div class="flex items-center gap-2">
            <h1 class="text-base font-bold tracking-tight text-morandi-text leading-tight truncate">植感生活館</h1>
            <span id="header-sync-badge" onclick="switchTab('backup')" class="hidden sm:inline-flex items-center gap-1 px-2 py-0.5 rounded-full bg-morandi-sageLight text-morandi-sage text-[10px] font-semibold cursor-pointer">
              ☁️ 已就緒
            </span>
          </div>
          <button onclick="openLocationModal()" class="flex items-center gap-1 text-xs text-morandi-muted hover:text-morandi-teal transition mt-0.5">
            <svg class="w-3.5 h-3.5 text-morandi-teal shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/>
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/>
            </svg>
            <span id="header-location-name" class="truncate">台北市內湖區</span>
            <span class="underline decoration-dotted shrink-0">切換</span>
          </button>
        </div>
      </div>

      <div class="flex items-center gap-1.5 shrink-0">
        <button onclick="openBriefingModal(true)" class="flex items-center gap-1 px-3 py-1.5 rounded-full bg-morandi-yellowLight border border-morandi-yellow/60 text-morandi-text text-xs font-semibold hover:bg-morandi-yellow/35 active:scale-95 transition">
          <span>☀️</span>
          <span>早安播報</span>
        </button>
        <button onclick="switchTab('backup')" title="Google 雲端同步與備份" class="p-2 rounded-full bg-morandi-card border border-morandi-border text-morandi-muted hover:text-morandi-teal active:scale-95 transition">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M7 16a4 4 0 01-.88-7.903A5 5 0 1115.9 6L16 6a5 5 0 011 9.9M15 13l-3-3m0 0l-3 3m3-3v12"/>
          </svg>
        </button>
      </div>
    </div>
  </header>

  <!-- 主內容區塊 -->
  <main class="max-w-4xl mx-auto px-4 pt-4 space-y-5">

    <!-- 即時天氣與養護連動橫幅 -->
    <section id="weather-banner" class="bg-morandi-card rounded-3xl p-4 shadow-soft border border-morandi-border/70 transition-all">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div class="flex items-center gap-3.5">
          <div id="weather-icon-box" class="w-14 h-14 rounded-2xl bg-morandi-tealLight flex items-center justify-center text-3xl shrink-0">
            ⛅
          </div>
          <div>
            <div class="flex items-baseline gap-2">
              <span id="weather-temp" class="text-2xl font-bold text-morandi-text">--°C</span>
              <span id="weather-desc" class="text-sm font-medium text-morandi-teal">載入氣象中...</span>
            </div>
            <div class="flex items-center gap-3 text-xs text-morandi-muted mt-1 flex-wrap">
              <span>💧 濕度 <strong id="weather-humidity" class="text-morandi-text">--%</strong></span>
              <span>☔ 降雨 <strong id="weather-rain" class="text-morandi-text">--%</strong></span>
              <span class="text-morandi-teal font-semibold">• 待給水 <strong id="banner-water-count">0</strong> 盆</span>
            </div>
          </div>
        </div>

        <div id="weather-forecast-mini" class="flex items-center justify-between sm:justify-end gap-2 bg-morandi-bg rounded-2xl px-3 py-2 text-xs">
          <span class="text-morandi-muted">更新預報中...</span>
        </div>
      </div>

      <div class="mt-3 pt-3 border-t border-morandi-border/60 flex items-start gap-2 text-xs leading-relaxed text-morandi-text">
        <span class="px-2 py-0.5 rounded-full bg-morandi-sageLight text-morandi-sage font-semibold shrink-0">氣象智慧連動</span>
        <p id="weather-advice-text">正在分析當地溫濕度與降雨機率，自動微調您的室內外盆栽給水週期...</p>
      </div>
    </section>

    <!-- ================= TAB 1: 我的植物與今日待辦 ================= -->
    <div id="tab-plants" class="space-y-5 fade-in">
      <!-- 今日待辦快篩列 -->
      <section class="space-y-2.5">
        <div class="flex items-center justify-between">
          <h2 class="text-sm font-bold text-morandi-text flex items-center gap-1.5">
            <span class="w-2 h-2 rounded-full bg-morandi-yellow"></span>
            今日養護提醒（已結合氣象調整）
          </h2>
          <button onclick="openLogModal(null, 'photo')" class="text-xs font-semibold text-morandi-teal hover:underline flex items-center gap-1">
            <span>📸 上傳無損原圖</span>
          </button>
        </div>
        <div id="today-tasks-horizontal" class="flex gap-2.5 overflow-x-auto no-scrollbar pb-1"></div>
      </section>

      <!-- 搜尋與新增植物列 -->
      <div class="flex flex-col sm:flex-row gap-2.5">
        <div class="relative flex-1">
          <input type="text" id="plant-search" oninput="renderPlantsList()" placeholder="搜尋植物名稱、土壤介質或室內外位置..." class="w-full pl-9 pr-4 py-2.5 rounded-2xl bg-morandi-card border border-morandi-border text-sm focus:outline-none focus:border-morandi-teal">
          <svg class="w-4 h-4 text-morandi-muted absolute left-3.5 top-3" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"/>
          </svg>
        </div>
        <button onclick="openPlantFormModal()" class="px-4 py-2.5 rounded-2xl bg-morandi-teal text-morandi-card text-sm font-semibold shadow-sm hover:bg-morandi-tealDark active:scale-95 transition flex items-center justify-center gap-1.5 shrink-0">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4"/>
          </svg>
          <span>新增植物</span>
        </button>
      </div>

      <!-- 環境分類篩選膠囊 -->
      <div class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-1" id="env-filter-pills">
        <button onclick="setEnvFilter('ALL')" data-filter="ALL" class="filter-pill px-3.5 py-1.5 rounded-full text-xs font-semibold bg-morandi-teal text-morandi-card transition shrink-0">全部植物 (<span id="count-all">0</span>)</button>
        <button onclick="setEnvFilter('OUTDOOR')" data-filter="OUTDOOR" class="filter-pill px-3.5 py-1.5 rounded-full text-xs font-medium bg-morandi-card text-morandi-muted border border-morandi-border transition shrink-0">☀️ 室外/陽台</button>
        <button onclick="setEnvFilter('INDOOR')" data-filter="INDOOR" class="filter-pill px-3.5 py-1.5 rounded-full text-xs font-medium bg-morandi-card text-morandi-muted border border-morandi-border transition shrink-0">🏠 室內光線處</button>
        <button onclick="setEnvFilter('HYDRO')" data-filter="HYDRO" class="filter-pill px-3.5 py-1.5 rounded-full text-xs font-medium bg-morandi-card text-morandi-muted border border-morandi-border transition shrink-0">💧 水耕植物</button>
        <button onclick="setEnvFilter('TIMELINE')" data-filter="TIMELINE" class="filter-pill px-3.5 py-1.5 rounded-full text-xs font-medium bg-morandi-card text-morandi-muted border border-morandi-border transition shrink-0">🖼️ 原圖生長日誌</button>
      </div>

      <!-- 植物卡片網格 -->
      <div id="plants-grid" class="grid grid-cols-1 md:grid-cols-2 gap-3.5"></div>

      <!-- 原圖生長日誌時間軸 -->
      <div id="all-timeline-section" class="hidden space-y-3">
        <h3 class="text-sm font-bold text-morandi-text">🖼️ 高畫質原圖生長與診斷時間軸（點擊照片可全螢幕放大）</h3>
        <div id="timeline-container" class="space-y-3"></div>
      </div>
    </div>

    <!-- ================= TAB 2: 植物藝術照策展館 ================= -->
    <div id="tab-gallery" class="hidden space-y-4 fade-in">
      <div class="bg-morandi-card rounded-3xl p-5 shadow-soft border border-morandi-border/70 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div>
          <div class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full bg-morandi-yellowLight text-morandi-text text-[11px] font-bold mb-1">
            <span>🎨 BOTANICAL ART GALLERY</span>
          </div>
          <h2 class="text-lg font-bold text-morandi-text">植物藝術照展示館</h2>
          <p class="text-xs text-morandi-muted mt-0.5">為您的高畫質植物原圖命名策展、切換拍立得或無邊界畫廊相框，並可匯出成專屬植物藝術明信片</p>
        </div>
        <div class="flex items-center gap-2 shrink-0">
          <button onclick="setArtFrameMode('polaroid')" id="btn-mode-polaroid" class="px-3 py-2 rounded-xl bg-morandi-teal text-morandi-card text-xs font-semibold transition">
            🎞️ 拍立得相框
          </button>
          <button onclick="setArtFrameMode('editorial')" id="btn-mode-editorial" class="px-3 py-2 rounded-xl bg-morandi-bg border border-morandi-border text-morandi-muted text-xs font-semibold transition">
            🖼️ 策展長廊
          </button>
          <button onclick="openArtCurateModal()" class="px-3.5 py-2 rounded-xl bg-morandi-sage text-morandi-card text-xs font-bold shadow-sm hover:opacity-95 transition">
            + 新增藝術照
          </button>
        </div>
      </div>

      <!-- 植物藝術照展示網格 -->
      <div id="art-gallery-grid" class="grid grid-cols-1 md:grid-cols-2 gap-5"></div>
    </div>

    <!-- ================= TAB 3: 資材倉庫與 AI 植物醫生 ================= -->
    <div id="tab-carehub" class="hidden space-y-5 fade-in">
      <!-- 子分頁切換：資材倉庫 / AI 植物醫生 -->
      <div class="flex gap-2 bg-morandi-card p-1.5 rounded-2xl border border-morandi-border">
        <button onclick="switchCareSubTab('supplies')" id="subtab-btn-supplies" class="flex-1 py-2 rounded-xl bg-morandi-teal text-morandi-card text-xs font-bold transition">
          🧰 資材倉庫（肥/土/防蟲）
        </button>
        <button onclick="switchCareSubTab('doctor')" id="subtab-btn-doctor" class="flex-1 py-2 rounded-xl text-morandi-muted text-xs font-bold hover:text-morandi-text transition">
          🩺 AI 植物醫生病理診斷
        </button>
      </div>

      <!-- 子分頁 A: 資材倉庫 -->
      <div id="subtab-supplies" class="space-y-4">
        <div class="bg-morandi-card rounded-3xl p-5 shadow-soft border border-morandi-border/70 space-y-4">
          <div class="flex items-center justify-between gap-2">
            <div>
              <h2 class="text-base font-bold text-morandi-text">🧰 我的園藝資材倉庫</h2>
              <p class="text-xs text-morandi-muted mt-0.5">登記現有的肥料、培養土/介質與殺蟲劑，AI 自動為每盆植物與病徵配對</p>
            </div>
            <button onclick="openSupplyFormModal()" class="px-3.5 py-2 rounded-2xl bg-morandi-teal text-morandi-card text-xs font-semibold shadow-sm hover:bg-morandi-tealDark active:scale-95 transition shrink-0">
              + 新增資材
            </button>
          </div>

          <div class="flex items-center gap-2 overflow-x-auto no-scrollbar">
            <button onclick="setSupplyFilter('ALL')" data-sfilter="ALL" class="sfilter-pill px-3.5 py-1.5 rounded-full text-xs font-semibold bg-morandi-teal text-morandi-card transition shrink-0">全部資材</button>
            <button onclick="setSupplyFilter('fertilizer')" data-sfilter="fertilizer" class="sfilter-pill px-3.5 py-1.5 rounded-full text-xs font-medium bg-morandi-bg text-morandi-muted border border-morandi-border transition shrink-0">🌱 肥料營養液</button>
            <button onclick="setSupplyFilter('soil')" data-sfilter="soil" class="sfilter-pill px-3.5 py-1.5 rounded-full text-xs font-medium bg-morandi-bg text-morandi-muted border border-morandi-border transition shrink-0">🪴 培養土/介質</button>
            <button onclick="setSupplyFilter('pesticide')" data-sfilter="pesticide" class="sfilter-pill px-3.5 py-1.5 rounded-full text-xs font-medium bg-morandi-bg text-morandi-muted border border-morandi-border transition shrink-0">🛡️ 殺蟲/防蟲劑</button>
          </div>

          <div id="supplies-list" class="grid grid-cols-1 sm:grid-cols-2 gap-3"></div>
        </div>
      </div>

      <!-- 子分頁 B: AI 植物醫生 -->
      <div id="subtab-doctor" class="hidden space-y-4">
        <div class="bg-morandi-card rounded-3xl p-5 shadow-soft border border-morandi-border/70 space-y-4">
          <div class="flex items-center justify-between gap-2">
            <div class="flex items-center gap-3">
              <div class="w-11 h-11 rounded-2xl bg-morandi-sageLight border border-morandi-sage/40 flex items-center justify-center text-2xl shrink-0">
                🩺
              </div>
              <div>
                <h2 class="text-base font-bold text-morandi-text">AI 植物醫生病理診斷室</h2>
                <p class="text-xs text-morandi-muted mt-0.5">上傳無損原圖與症狀，診斷病因並從您的資材倉庫開立處方</p>
              </div>
            </div>
            <button onclick="toggleApiKeyPanel()" class="px-2.5 py-1.5 rounded-xl bg-morandi-bg border border-morandi-border text-[11px] font-semibold text-morandi-teal hover:bg-morandi-tealLight transition shrink-0">
              ⚙️ Gemini Key
            </button>
          </div>

          <div id="gemini-key-panel" class="hidden p-3.5 rounded-2xl bg-morandi-bg border border-morandi-border space-y-2 text-xs">
            <div class="font-bold text-morandi-text">🔑 選填 Google Gemini API Key（啟用真實雲端多模態影像病理辨識）</div>
            <p class="text-morandi-muted leading-relaxed">
              未填寫時預設使用內建「植物病理專家系統」即時離線診斷；填入 Gemini API Key 則會傳送照片進行雲端視覺分析，金鑰僅保存在您的本機。
            </p>
            <div class="flex gap-2">
              <input type="password" id="gemini-api-key-input" placeholder="貼上 AIzaSy... 開頭的 Gemini API Key" class="flex-1 px-3 py-2 rounded-xl bg-morandi-card border border-morandi-border text-xs">
              <button onclick="saveGeminiApiKey()" class="px-3.5 py-2 rounded-xl bg-morandi-teal text-morandi-card font-semibold">儲存</button>
            </div>
          </div>

          <div class="space-y-3.5 text-sm">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-semibold text-morandi-muted mb-1">1. 選擇就診植物 *</label>
                <select id="doc-plant-select" class="w-full px-3.5 py-2.5 rounded-xl bg-morandi-bg border border-morandi-border font-medium"></select>
              </div>
              <div>
                <label class="block text-xs font-semibold text-morandi-muted mb-1">2. 觀察到的症狀（可複選）</label>
                <div class="flex flex-wrap gap-1.5" id="doc-symptom-tags">
                  <button type="button" onclick="toggleSymptomTag(this, '葉片發黃/老葉黃化')" class="sym-tag px-2.5 py-1 rounded-lg bg-morandi-bg border border-morandi-border text-xs text-morandi-text transition">🍂 葉片發黃</button>
                  <button type="button" onclick="toggleSymptomTag(this, '葉尖焦枯/褐邊')" class="sym-tag px-2.5 py-1 rounded-lg bg-morandi-bg border border-morandi-border text-xs text-morandi-text transition">🔥 葉尖焦枯</button>
                  <button type="button" onclick="toggleSymptomTag(this, '葉背細網/紅蜘蛛')" class="sym-tag px-2.5 py-1 rounded-lg bg-morandi-bg border border-morandi-border text-xs text-morandi-text transition">🕷️ 細網/紅蜘蛛</button>
                  <button type="button" onclick="toggleSymptomTag(this, '白色棉絮/白粉/介殼蟲')" class="sym-tag px-2.5 py-1 rounded-lg bg-morandi-bg border border-morandi-border text-xs text-morandi-text transition">❄️ 白粉/介殼蟲</button>
                  <button type="button" onclick="toggleSymptomTag(this, '莖部軟爛/黑腐')" class="sym-tag px-2.5 py-1 rounded-lg bg-morandi-bg border border-morandi-border text-xs text-morandi-text transition">💧 軟爛黑腐</button>
                  <button type="button" onclick="toggleSymptomTag(this, '葉片捲曲/蚜蟲')" class="sym-tag px-2.5 py-1 rounded-lg bg-morandi-bg border border-morandi-border text-xs text-morandi-text transition">🌀 捲曲/蚜蟲</button>
                </div>
              </div>
            </div>

            <div>
              <label class="block text-xs font-semibold text-morandi-muted mb-1">3. 拍攝或上傳植物病徵原圖（100% 原始畫質保存，不壓縮）</label>
              <div class="border-2 border-dashed border-morandi-teal/50 rounded-2xl p-4 text-center bg-morandi-tealLight/20 hover:bg-morandi-tealLight/40 transition relative">
                <input type="file" id="doc-photo-input" accept="image/*" onchange="handleDoctorPhotoSelect(event)" class="absolute inset-0 w-full h-full opacity-0 cursor-pointer">
                <div id="doc-photo-placeholder" class="py-3 space-y-1 pointer-events-none">
                  <div class="text-3xl">📷</div>
                  <div class="text-xs font-bold text-morandi-tealDark">點擊拍照或選取無損原圖</div>
                  <div class="text-[11px] text-morandi-muted">完整保留葉脈與蟲害細節，可一鍵存入植物病歷</div>
                </div>
                <div id="doc-photo-preview-wrap" class="hidden relative">
                  <img id="doc-photo-preview-img" class="mx-auto max-h-60 rounded-xl object-contain shadow-sm" alt="病徵原圖預覽">
                  <span class="inline-block mt-2 px-2.5 py-0.5 rounded-full bg-morandi-teal text-morandi-card text-[11px] font-medium">✓ 已載入無損原圖</span>
                </div>
              </div>
            </div>

            <div>
              <label class="block text-xs font-semibold text-morandi-muted mb-1">補充說明（選填）</label>
              <input type="text" id="doc-extra-note" placeholder="例如：下雨後葉片出現水浸狀黑斑、新葉捲曲..." class="w-full px-3.5 py-2.5 rounded-xl bg-morandi-bg border border-morandi-border text-xs">
            </div>

            <button type="button" id="btn-run-diagnosis" onclick="runPlantDoctorDiagnosis()" class="w-full py-3.5 rounded-2xl bg-morandi-teal text-morandi-card text-sm font-bold shadow-sm hover:bg-morandi-tealDark active:scale-98 transition flex items-center justify-center gap-2">
              <span>🩺 開始 AI 植物醫生診斷與資材配對</span>
            </button>
          </div>
        </div>

        <!-- 診斷報告卡片 -->
        <div id="doctor-result-card" class="hidden bg-morandi-card rounded-3xl p-5 shadow-soft border-2 border-morandi-teal/40 space-y-4 fade-in">
          <div class="flex items-start justify-between border-b border-morandi-border pb-3">
            <div>
              <span id="diag-engine-badge" class="px-2.5 py-0.5 rounded-full bg-morandi-tealLight text-morandi-tealDark text-[11px] font-bold">AI 病理診斷報告</span>
              <h3 id="diag-title" class="text-lg font-bold text-morandi-text mt-1">診斷病因名稱</h3>
            </div>
            <div class="text-right">
              <div class="text-[11px] text-morandi-muted">置信度</div>
              <div id="diag-confidence" class="text-base font-bold text-morandi-sage">91%</div>
            </div>
          </div>

          <div class="space-y-3 text-xs leading-relaxed">
            <div class="p-3.5 rounded-2xl bg-morandi-bg space-y-1">
              <div class="font-bold text-morandi-text">🔍 病理原因與環境關聯</div>
              <p id="diag-cause"></p>
            </div>
            <div class="p-3.5 rounded-2xl bg-morandi-yellowLight/70 border border-morandi-yellow/40 space-y-1">
              <div class="font-bold text-morandi-text">🛠️ 處置步驟</div>
              <div id="diag-steps" class="space-y-1"></div>
            </div>
            <div class="p-4 rounded-2xl bg-morandi-sageLight/70 border border-morandi-sage/40 space-y-2">
              <div class="font-bold text-morandi-tealDark">🧰 資材倉庫 AI 處方配對</div>
              <div id="diag-matched-supplies" class="space-y-1.5"></div>
            </div>
          </div>

          <button onclick="saveDiagnosisToPlantLog()" class="w-full py-3 rounded-2xl bg-morandi-sage text-morandi-card text-xs font-bold shadow-sm hover:opacity-95 active:scale-95 transition">
            💾 將原圖與 AI 診斷病歷存入該植物日誌
          </button>
        </div>
      </div>
    </div>

    <!-- ================= TAB 4: Google 雲端硬碟自動同步、備份與 iPhone 捷徑 ================= -->
    <div id="tab-backup" class="hidden space-y-5 fade-in">

      <!-- 區塊 A: Google 雲端硬碟自動同步 (透過 Google Apps Script Web App) -->
      <section class="bg-morandi-card rounded-3xl p-5 shadow-soft border border-morandi-border/70 space-y-4">
        <div class="flex items-start justify-between gap-3">
          <div class="flex items-center gap-3">
            <div class="w-11 h-11 rounded-2xl bg-morandi-tealLight flex items-center justify-center text-2xl shrink-0">
              ☁️
            </div>
            <div>
              <h2 class="text-base font-bold text-morandi-text">Google 雲端硬碟自動同步</h2>
              <p class="text-xs text-morandi-muted mt-0.5">免費使用您自己的 Google 帳號與雲端硬碟，自動在「植感生活館備份」資料夾保存最新紀錄與原圖</p>
            </div>
          </div>
          <span id="gdrive-status-pill" class="px-2.5 py-1 rounded-full bg-morandi-bg border border-morandi-border text-[11px] font-semibold text-morandi-muted shrink-0">
            未設定網址
          </span>
        </div>

        <!-- Web App URL 輸入與自動同步開關 -->
        <div class="space-y-3 bg-morandi-bg/80 p-4 rounded-2xl border border-morandi-border/70 text-xs">
          <div>
            <label class="block font-bold text-morandi-text mb-1">1. 您的 Google Apps Script Web App 網址</label>
            <div class="flex flex-col sm:flex-row gap-2">
              <input type="url" id="gdrive-webapp-url" oninput="saveGDriveConfig()" placeholder="https://script.google.com/macros/s/AKfycb.../exec" class="flex-1 px-3.5 py-2.5 rounded-xl bg-morandi-card border border-morandi-border font-mono text-xs focus:outline-none focus:border-morandi-teal">
              <button type="button" onclick="testAndSyncToGDrive(true)" class="px-4 py-2.5 rounded-xl bg-morandi-teal text-morandi-card font-bold shadow-sm hover:bg-morandi-tealDark active:scale-95 transition shrink-0">
                ☁️ 立即同步至雲端
              </button>
            </div>
          </div>

          <div class="flex items-center justify-between pt-2 border-t border-morandi-border/60">
            <div>
              <div class="font-bold text-morandi-text">🔄 每次新增/修改植物、資材、照片或澆水後自動同步</div>
              <div id="gdrive-last-sync-text" class="text-[11px] text-morandi-muted mt-0.5">尚未執行過雲端同步</div>
            </div>
            <label class="inline-flex items-center cursor-pointer shrink-0">
              <input type="checkbox" id="gdrive-auto-sync-toggle" onchange="saveGDriveConfig()" class="sr-only peer">
              <div class="w-11 h-6 bg-morandi-border peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-morandi-sage relative"></div>
            </label>
          </div>

          <div class="pt-2 flex flex-wrap gap-2">
            <button type="button" onclick="restoreFromGDrive()" class="px-3.5 py-2 rounded-xl bg-morandi-card border border-morandi-teal text-morandi-tealDark font-bold hover:bg-morandi-tealLight transition">
              ⬇️ 從 Google 雲端硬碟還原最新備份
            </button>
            <button type="button" onclick="toggleAppsScriptGuide()" class="px-3.5 py-2 rounded-xl bg-morandi-yellowLight border border-morandi-yellow/60 text-morandi-text font-semibold hover:bg-morandi-yellow/35 transition">
              📜 顯示/複製 Google Apps Script (Code.gs) 範本
            </button>
          </div>
        </div>

        <!-- 可折疊的 Google Apps Script 程式碼與設定步驟 -->
        <div id="apps-script-guide-box" class="hidden space-y-3 p-4 rounded-2xl bg-morandi-bg border border-morandi-border text-xs leading-relaxed">
          <div class="flex items-center justify-between">
            <h3 class="font-bold text-sm text-morandi-text">🛠️ 2 分鐘建立您的專屬 Google 雲端硬碟同步端點</h3>
            <button onclick="copyAppsScriptCode()" class="px-3 py-1.5 rounded-xl bg-morandi-teal text-morandi-card font-bold hover:bg-morandi-tealDark transition">
              📋 複製 Code.gs 程式碼
            </button>
          </div>
          <ol class="list-decimal list-inside space-y-1 text-morandi-muted">
            <li>前往 <span class="text-morandi-text font-semibold">script.google.com</span> 點擊「新專案」，將下方程式碼完整貼上取代原本內容，按儲存（💾）。</li>
            <li>點擊右上角「<strong>部署</strong>」→「<strong>新增部署作業</strong>」→ 選取類型「<strong>網頁應用程式</strong>」。</li>
            <li>「執行身分」選「<strong>我</strong>」，「誰可以存取」選「<strong>任何人</strong>」→ 點擊「部署」並完成 Google 授權。</li>
            <li>複製產生的「<strong>網頁應用程式網址</strong>（以 <code class="text-morandi-teal">/exec</code> 結尾）」，貼回上方輸入框即可！</li>
          </ol>
          <pre id="apps-script-code-block" class="p-3 rounded-xl bg-morandi-text text-morandi-card font-mono text-[11px] overflow-x-auto max-h-60 select-all">function doPost(e) {
  try {
    var payload = JSON.parse(e.postData.contents);
    var folderName = '植感生活館備份';
    var folders = DriveApp.getFoldersByName(folderName);
    var folder = folders.hasNext() ? folders.next() : DriveApp.createFolder(folderName);

    var fileName = 'plant_gallery_backup_latest.json';
    var files = folder.getFilesByName(fileName);
    var jsonStr = JSON.stringify(payload);

    if (files.hasNext()) {
      var file = files.next();
      file.setContent(jsonStr);
    } else {
      folder.createFile(fileName, jsonStr, MimeType.PLAIN_TEXT);
    }

    return ContentService
      .createTextOutput(JSON.stringify({ ok: true, syncedAt: new Date().toISOString() }))
      .setMimeType(ContentService.MimeType.JSON);
  } catch (err) {
    return ContentService
      .createTextOutput(JSON.stringify({ ok: false, error: err.message }))
      .setMimeType(ContentService.MimeType.JSON);
  }
}

function doGet(e) {
  try {
    var folderName = '植感生活館備份';
    var folders = DriveApp.getFoldersByName(folderName);
    if (!folders.hasNext()) {
      return ContentService.createTextOutput(JSON.stringify({ ok: true, backup: null })).setMimeType(ContentService.MimeType.JSON);
    }
    var folder = folders.next();
    var files = folder.getFilesByName('plant_gallery_backup_latest.json');
    if (!files.hasNext()) {
      return ContentService.createTextOutput(JSON.stringify({ ok: true, backup: null })).setMimeType(ContentService.MimeType.JSON);
    }
    var content = files.next().getBlob().getDataAsString('UTF-8');
    return ContentService
      .createTextOutput(JSON.stringify({ ok: true, backup: JSON.parse(content) }))
      .setMimeType(ContentService.MimeType.JSON);
  } catch (err) {
    return ContentService
      .createTextOutput(JSON.stringify({ ok: false, error: err.message }))
      .setMimeType(ContentService.MimeType.JSON);
  }
}</pre>
        </div>

        <!-- 本機完整備份檔匯出 / 還原（含原圖 Base64 打包） -->
        <div class="pt-3 border-t border-morandi-border/60 flex flex-col sm:flex-row gap-2.5 text-xs">
          <button onclick="exportFullBackupWithPhotos()" class="flex-1 py-2.5 px-4 rounded-2xl bg-morandi-bg border border-morandi-border text-morandi-text font-bold hover:bg-morandi-tealLight transition">
            💾 匯出本機完整備份檔（含所有原圖 .json）
          </button>
          <label class="flex-1 py-2.5 px-4 rounded-2xl bg-morandi-bg border border-morandi-border text-morandi-text font-bold text-center cursor-pointer hover:bg-morandi-sageLight transition">
            📂 匯入本機備份檔還原
            <input type="file" accept=".json" onchange="importFullBackupJSON(event)" class="hidden">
          </label>
        </div>
      </section>

      <!-- 區塊 B: iPhone 鬧鐘早晨自動語音播報捷徑 -->
      <section class="bg-morandi-card rounded-3xl p-5 shadow-soft border border-morandi-border/70 space-y-4">
        <div class="flex items-center gap-3">
          <div class="w-11 h-11 rounded-2xl bg-morandi-yellowLight border border-morandi-yellow flex items-center justify-center text-2xl shrink-0">
            ⏰
          </div>
          <div>
            <h2 class="text-base font-bold text-morandi-text">iPhone 鬧鐘早晨自動語音播報捷徑</h2>
            <p class="text-xs text-morandi-muted mt-0.5">早上按掉鬧鐘時，自動播報今日天氣與需要澆水/換水的植物清單</p>
          </div>
        </div>

        <div class="bg-morandi-bg rounded-2xl p-4 space-y-3 border border-morandi-border/60">
          <div class="flex items-center justify-between">
            <span class="text-xs font-bold text-morandi-teal">今日語音播報稿預覽</span>
            <div id="speech-wave-indicator" class="sound-wave hidden">
              <span></span><span></span><span></span><span></span>
            </div>
          </div>
          <p id="shortcut-preview-script" class="text-xs sm:text-sm text-morandi-text leading-relaxed bg-morandi-card p-3.5 rounded-xl border border-morandi-border/60 whitespace-pre-line"></p>
          <div class="flex flex-wrap gap-2">
            <button onclick="speakMorningBriefing()" class="flex-1 py-2.5 px-4 rounded-xl bg-morandi-teal text-morandi-card text-xs font-semibold hover:bg-morandi-tealDark transition">
              🔊 試聽語音播報
            </button>
            <button onclick="stopSpeaking()" class="py-2.5 px-3 rounded-xl bg-morandi-card border border-morandi-border text-morandi-muted text-xs font-medium">
              停止
            </button>
            <button onclick="copyBriefingText()" class="py-2.5 px-3.5 rounded-xl bg-morandi-yellowLight border border-morandi-yellow/60 text-morandi-text text-xs font-semibold">
              📋 複製播報文字
            </button>
          </div>
        </div>

        <div class="space-y-1.5 text-xs">
          <label class="font-bold text-morandi-text block">🔗 iPhone 捷徑「打開 URL」專屬連結</label>
          <div class="flex gap-2">
            <input type="text" id="briefing-url-input" readonly class="flex-1 px-3 py-2 rounded-xl bg-morandi-bg border border-morandi-border text-morandi-muted font-mono select-all">
            <button onclick="copyBriefingUrl()" class="px-3.5 py-2 rounded-xl bg-morandi-tealLight text-morandi-tealDark font-semibold">複製網址</button>
          </div>
          <p class="text-[11px] text-morandi-muted pt-1">
            設定方式：iPhone「捷徑」App →「自動化」→「+」→「鬧鐘（停止時、立即執行）」→ 動作選「打開 URL」並貼上上方網址。
          </p>
        </div>
      </section>
    </div>

  </main>

  <!-- 底部懸浮圓角導覽列 -->
  <div class="fixed bottom-4 inset-x-0 z-40 px-4 pointer-events-none">
    <nav class="max-w-md mx-auto bg-morandi-card/95 backdrop-blur-md border border-morandi-border shadow-float rounded-full px-2 py-1.5 pointer-events-auto">
      <div class="grid grid-cols-4">
        <button onclick="switchTab('plants')" id="nav-plants" class="nav-btn flex flex-col items-center justify-center py-1.5 rounded-full bg-morandi-tealLight text-morandi-tealDark font-bold transition">
          <span class="text-base leading-none">🌿</span>
          <span class="text-[10px] mt-1">我的植物</span>
        </button>

        <button onclick="switchTab('gallery')" id="nav-gallery" class="nav-btn flex flex-col items-center justify-center py-1.5 rounded-full text-morandi-muted hover:text-morandi-teal transition">
          <span class="text-base leading-none">🎨</span>
          <span class="text-[10px] mt-1">植物藝術照</span>
        </button>

        <button onclick="switchTab('carehub')" id="nav-carehub" class="nav-btn flex flex-col items-center justify-center py-1.5 rounded-full text-morandi-muted hover:text-morandi-teal transition">
          <span class="text-base leading-none">🩺</span>
          <span class="text-[10px] mt-1">倉庫與醫生</span>
        </button>

        <button onclick="switchTab('backup')" id="nav-backup" class="nav-btn flex flex-col items-center justify-center py-1.5 rounded-full text-morandi-muted hover:text-morandi-teal transition">
          <span class="text-base leading-none">☁️</span>
          <span class="text-[10px] mt-1">雲端與捷徑</span>
        </button>
      </div>
    </nav>
  </div>

  <!-- ==================== MODALS ==================== -->

  <!-- 1. 植物詳情與 AI 資材配對 Modal -->
  <div id="modal-plant-detail" class="fixed inset-0 z-50 hidden bg-black/45 backdrop-blur-xs flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-morandi-card w-full max-w-xl rounded-t-3xl sm:rounded-3xl max-h-[90vh] overflow-y-auto p-5 space-y-4 shadow-2xl fade-in">
      <div class="flex items-start justify-between border-b border-morandi-border pb-3">
        <div class="flex items-center gap-3">
          <div id="detail-emoji" class="w-12 h-12 rounded-2xl bg-morandi-tealLight flex items-center justify-center text-2xl shrink-0">🌿</div>
          <div>
            <div class="flex items-center gap-2">
              <h3 id="detail-name" class="text-lg font-bold text-morandi-text">植物名稱</h3>
              <span id="detail-category" class="px-2 py-0.5 rounded-full bg-morandi-sageLight text-morandi-sage text-xs font-medium">香草植物</span>
            </div>
            <p id="detail-env" class="text-xs text-morandi-muted mt-0.5"></p>
          </div>
        </div>
        <button onclick="closeModal('modal-plant-detail')" class="p-2 rounded-full bg-morandi-bg text-morandi-muted">✕</button>
      </div>

      <div class="grid grid-cols-4 gap-2">
        <button id="detail-btn-water" class="py-2.5 px-2 rounded-2xl bg-morandi-tealLight text-morandi-tealDark text-xs font-semibold flex flex-col items-center gap-1 hover:bg-morandi-teal hover:text-morandi-card transition">
          <span>💧</span><span>記錄澆水</span>
        </button>
        <button id="detail-btn-fert" class="py-2.5 px-2 rounded-2xl bg-morandi-sageLight text-morandi-sage text-xs font-semibold flex flex-col items-center gap-1 hover:bg-morandi-sage hover:text-morandi-card transition">
          <span>🌱</span><span>記錄施肥</span>
        </button>
        <button id="detail-btn-photo" class="py-2.5 px-2 rounded-2xl bg-morandi-bg text-morandi-text border border-morandi-border text-xs font-semibold flex flex-col items-center gap-1 hover:bg-morandi-border/50 transition">
          <span>📸</span><span>原圖拍照</span>
        </button>
        <button id="detail-btn-doctor" class="py-2.5 px-2 rounded-2xl bg-morandi-yellowLight text-morandi-text border border-morandi-yellow/60 text-xs font-semibold flex flex-col items-center gap-1 hover:bg-morandi-yellow transition">
          <span>🩺</span><span>AI 問診</span>
        </button>
      </div>

      <!-- AI 資材倉庫精準配對 -->
      <div class="p-4 rounded-2xl bg-morandi-tealLight/60 border border-morandi-teal/30 space-y-2">
        <div class="flex items-center justify-between">
          <h4 class="text-xs font-bold text-morandi-tealDark">🤖 AI 資材倉庫精準配對（根據您手邊庫存）</h4>
          <button onclick="closeModal('modal-plant-detail'); switchTab('carehub'); switchCareSubTab('supplies');" class="text-[11px] text-morandi-teal underline">管理倉庫</button>
        </div>
        <div id="advisor-inventory-match" class="space-y-1.5 text-xs text-morandi-text leading-relaxed"></div>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 text-xs leading-relaxed">
        <div class="p-3 rounded-2xl bg-morandi-bg border border-morandi-border/60">
          <div class="font-bold text-morandi-tealDark mb-0.5">💧 澆水與氣候建議</div>
          <p id="advisor-watering"></p>
        </div>
        <div class="p-3 rounded-2xl bg-morandi-bg border border-morandi-border/60">
          <div class="font-bold text-morandi-sage mb-0.5">🌱 施肥、土壤與害蟲防治</div>
          <p id="advisor-fertilizer"></p>
        </div>
      </div>

      <div class="space-y-2 pt-2 border-t border-morandi-border">
        <div class="flex items-center justify-between">
          <h4 class="text-xs font-bold text-morandi-text">🖼️ 原圖生長紀錄與病歷</h4>
          <div class="flex gap-2">
            <button id="detail-btn-edit" class="text-xs text-morandi-teal font-medium hover:underline">編輯</button>
            <button id="detail-btn-delete" class="text-xs text-morandi-danger font-medium hover:underline">刪除</button>
          </div>
        </div>
        <div id="detail-logs-list" class="space-y-2 max-h-52 overflow-y-auto"></div>
      </div>
    </div>
  </div>

  <!-- 2. 新增 / 編輯植物 Modal -->
  <div id="modal-plant-form" class="fixed inset-0 z-50 hidden bg-black/45 backdrop-blur-xs flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-morandi-card w-full max-w-lg rounded-t-3xl sm:rounded-3xl max-h-[90vh] overflow-y-auto p-5 space-y-4 shadow-2xl fade-in">
      <div class="flex items-center justify-between border-b border-morandi-border pb-3">
        <h3 id="plant-form-title" class="text-base font-bold text-morandi-text">🌿 新增植物檔案</h3>
        <button onclick="closeModal('modal-plant-form')" class="p-1.5 rounded-full bg-morandi-bg text-morandi-muted">✕</button>
      </div>
      <form id="plant-form" onsubmit="handleSavePlant(event)" class="space-y-3.5 text-sm">
        <input type="hidden" id="form-plant-id">
        <div class="grid grid-cols-4 gap-2.5">
          <div class="col-span-1">
            <label class="block text-xs font-semibold text-morandi-muted mb-1">圖示</label>
            <select id="form-plant-emoji" class="w-full px-2 py-2.5 rounded-xl bg-morandi-bg border border-morandi-border text-center text-lg">
              <option value="🌿">🌿</option><option value="🌱">🌱</option><option value="🪴">🪴</option>
              <option value="🌵">🌵</option><option value="🌸">🌸</option><option value="🌻">🌻</option>
              <option value="🍀">🍀</option><option value="🎋">🎋</option><option value="🌳">🌳</option>
            </select>
          </div>
          <div class="col-span-3">
            <label class="block text-xs font-semibold text-morandi-muted mb-1">植物名稱 *</label>
            <input type="text" id="form-plant-name" required placeholder="例如：迷迭香、龜背芋、沙漠玫瑰" class="w-full px-3.5 py-2.5 rounded-xl bg-morandi-bg border border-morandi-border">
          </div>
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-morandi-muted mb-1">植物類別</label>
            <select id="form-plant-category" onchange="autoFillDefaultsByCategory()" class="w-full px-3 py-2.5 rounded-xl bg-morandi-bg border border-morandi-border">
              <option value="香草植物">香草植物</option>
              <option value="室內觀葉">室內觀葉</option>
              <option value="多肉植物">多肉植物</option>
              <option value="開花植物">開花植物</option>
              <option value="水耕植物">水耕植物</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-semibold text-morandi-muted mb-1">擺放環境</label>
            <select id="form-plant-env" class="w-full px-3 py-2.5 rounded-xl bg-morandi-bg border border-morandi-border">
              <option value="室外全日照">☀️ 室外全日照</option>
              <option value="室外半日照">⛅ 室外半日照</option>
              <option value="室內明亮散射光">🪟 室內明亮散射光</option>
              <option value="室內陰涼處">🏠 室內陰涼通風處</option>
              <option value="水耕容器">💧 水耕容器</option>
            </select>
          </div>
        </div>
        <div>
          <label class="block text-xs font-semibold text-morandi-muted mb-1">土壤 / 介質</label>
          <input type="text" id="form-plant-soil" placeholder="例如：泥炭土＋珍珠石 (6:4)" class="w-full px-3.5 py-2.5 rounded-xl bg-morandi-bg border border-morandi-border">
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-morandi-muted mb-1">基礎澆水/換水週期 (天)</label>
            <input type="number" id="form-plant-water-days" min="1" max="60" value="3" required class="w-full px-3.5 py-2.5 rounded-xl bg-morandi-bg border border-morandi-border">
          </div>
          <div>
            <label class="block text-xs font-semibold text-morandi-muted mb-1">基礎施肥週期 (天)</label>
            <input type="number" id="form-plant-fert-days" min="7" max="180" value="21" required class="w-full px-3.5 py-2.5 rounded-xl bg-morandi-bg border border-morandi-border">
          </div>
        </div>
        <div>
          <label class="block text-xs font-semibold text-morandi-muted mb-1">養護筆記</label>
          <textarea id="form-plant-notes" rows="2" class="w-full px-3.5 py-2 rounded-xl bg-morandi-bg border border-morandi-border"></textarea>
        </div>
        <div class="pt-2 flex gap-2">
          <button type="button" onclick="closeModal('modal-plant-form')" class="flex-1 py-2.5 rounded-xl bg-morandi-bg text-morandi-muted font-semibold">取消</button>
          <button type="submit" class="w-2/3 py-2.5 rounded-xl bg-morandi-teal text-morandi-card font-semibold shadow-sm hover:bg-morandi-tealDark">儲存植物</button>
        </div>
      </form>
    </div>
  </div>

  <!-- 3. 新增資材 Modal -->
  <div id="modal-supply-form" class="fixed inset-0 z-50 hidden bg-black/45 backdrop-blur-xs flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-morandi-card w-full max-w-md rounded-t-3xl sm:rounded-3xl p-5 space-y-4 shadow-2xl fade-in">
      <div class="flex items-center justify-between border-b border-morandi-border pb-3">
        <h3 class="text-base font-bold text-morandi-text">🧰 新增手邊園藝資材</h3>
        <button onclick="closeModal('modal-supply-form')" class="p-1.5 rounded-full bg-morandi-bg text-morandi-muted">✕</button>
      </div>
      <form onsubmit="handleSaveSupply(event)" class="space-y-3.5 text-sm">
        <div>
          <label class="block text-xs font-semibold text-morandi-muted mb-1">資材類別 *</label>
          <select id="supply-type" class="w-full px-3.5 py-2.5 rounded-xl bg-morandi-bg border border-morandi-border font-medium">
            <option value="fertilizer">🌱 肥料 / 營養液</option>
            <option value="soil">🪴 培養土 / 顆粒介質</option>
            <option value="pesticide">🛡️ 殺蟲劑 / 天然防蟲液</option>
          </select>
        </div>
        <div>
          <label class="block text-xs font-semibold text-morandi-muted mb-1">資材名稱 *</label>
          <input type="text" id="supply-name" required placeholder="例如：好康多1號、赤玉土、苦楝油" class="w-full px-3.5 py-2.5 rounded-xl bg-morandi-bg border border-morandi-border">
        </div>
        <div>
          <label class="block text-xs font-semibold text-morandi-muted mb-1">適用標籤</label>
          <select id="supply-tag" class="w-full px-3.5 py-2.5 rounded-xl bg-morandi-bg border border-morandi-border">
            <option value="通用型">通用型</option>
            <option value="有機食用安全">天然有機 / 食用香草安全</option>
            <option value="觀葉高氮">觀葉促葉 (高氮)</option>
            <option value="開花高磷鉀">開花促花 (高磷鉀)</option>
            <option value="高排水顆粒">高排水顆粒介質</option>
            <option value="水耕專用">水耕專用</option>
            <option value="刺吸式害蟲">防治紅蜘蛛/蚜蟲/介殼蟲</option>
            <option value="土壤小黑飛">防治盆土小黑飛/根粉蚧</option>
          </select>
        </div>
        <div>
          <label class="block text-xs font-semibold text-morandi-muted mb-1">使用說明 / 稀釋比例</label>
          <input type="text" id="supply-note" placeholder="例如：稀釋 1000 倍噴灑葉背" class="w-full px-3.5 py-2.5 rounded-xl bg-morandi-bg border border-morandi-border">
        </div>
        <div class="pt-2 flex gap-2">
          <button type="button" onclick="closeModal('modal-supply-form')" class="flex-1 py-2.5 rounded-xl bg-morandi-bg text-morandi-muted font-semibold">取消</button>
          <button type="submit" class="w-2/3 py-2.5 rounded-xl bg-morandi-teal text-morandi-card font-semibold">加入倉庫</button>
        </div>
      </form>
    </div>
  </div>

  <!-- 4. 原圖拍照與養護紀錄 Modal (不壓縮) -->
  <div id="modal-log-form" class="fixed inset-0 z-50 hidden bg-black/45 backdrop-blur-xs flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-morandi-card w-full max-w-lg rounded-t-3xl sm:rounded-3xl max-h-[90vh] overflow-y-auto p-5 space-y-4 shadow-2xl fade-in">
      <div class="flex items-center justify-between border-b border-morandi-border pb-3">
        <h3 class="text-base font-bold text-morandi-text">📸 記錄無損原圖與養護</h3>
        <button onclick="closeModal('modal-log-form')" class="p-1.5 rounded-full bg-morandi-bg text-morandi-muted">✕</button>
      </div>
      <form onsubmit="handleSaveLog(event)" class="space-y-3.5 text-sm">
        <div>
          <label class="block text-xs font-semibold text-morandi-muted mb-1">選擇植物</label>
          <select id="log-plant-select" required class="w-full px-3.5 py-2.5 rounded-xl bg-morandi-bg border border-morandi-border font-medium"></select>
        </div>
        <div>
          <label class="block text-xs font-semibold text-morandi-muted mb-1">紀錄類型</label>
          <div class="grid grid-cols-4 gap-2">
            <label class="cursor-pointer">
              <input type="radio" name="log-type" value="water" class="peer hidden">
              <div class="py-2 text-center rounded-xl border border-morandi-border bg-morandi-bg peer-checked:bg-morandi-teal peer-checked:text-morandi-card text-xs font-semibold">💧 澆水</div>
            </label>
            <label class="cursor-pointer">
              <input type="radio" name="log-type" value="fertilize" class="peer hidden">
              <div class="py-2 text-center rounded-xl border border-morandi-border bg-morandi-bg peer-checked:bg-morandi-sage peer-checked:text-morandi-card text-xs font-semibold">🌱 施肥</div>
            </label>
            <label class="cursor-pointer">
              <input type="radio" name="log-type" value="pest" class="peer hidden">
              <div class="py-2 text-center rounded-xl border border-morandi-border bg-morandi-bg peer-checked:bg-morandi-yellow peer-checked:text-morandi-text text-xs font-semibold">🛡️ 除蟲</div>
            </label>
            <label class="cursor-pointer">
              <input type="radio" name="log-type" value="photo" checked class="peer hidden">
              <div class="py-2 text-center rounded-xl border border-morandi-border bg-morandi-bg peer-checked:bg-morandi-tealDark peer-checked:text-morandi-card text-xs font-semibold">📸 原圖照</div>
            </label>
          </div>
        </div>
        <div>
          <label class="block text-xs font-semibold text-morandi-muted mb-1">拍攝或上傳高畫質原圖（不壓縮）</label>
          <div class="border-2 border-dashed border-morandi-border rounded-2xl p-4 text-center bg-morandi-bg/50 hover:border-morandi-teal transition relative">
            <input type="file" id="log-photo-input" accept="image/*" onchange="handleLogPhotoSelect(event)" class="absolute inset-0 w-full h-full opacity-0 cursor-pointer">
            <div id="log-photo-placeholder" class="space-y-1 pointer-events-none">
              <div class="text-2xl">📷</div>
              <div class="text-xs font-medium text-morandi-teal">點擊開啟相機或選取原圖</div>
            </div>
            <img id="log-photo-preview-img" class="hidden mx-auto max-h-48 rounded-xl object-contain" alt="原圖預覽">
          </div>
        </div>
        <div>
          <label class="block text-xs font-semibold text-morandi-muted mb-1">生長或養護筆記</label>
          <input type="text" id="log-note-input" placeholder="例如：長出兩片新葉、使用苦楝油噴灑..." class="w-full px-3.5 py-2.5 rounded-xl bg-morandi-bg border border-morandi-border">
        </div>
        <div class="pt-2 flex gap-2">
          <button type="button" onclick="closeModal('modal-log-form')" class="flex-1 py-2.5 rounded-xl bg-morandi-bg text-morandi-muted font-semibold">取消</button>
          <button type="submit" class="w-2/3 py-2.5 rounded-xl bg-morandi-teal text-morandi-card font-semibold">儲存無損紀錄</button>
        </div>
      </form>
    </div>
  </div>

  <!-- 5. 新增「植物藝術照」策展作品 Modal -->
  <div id="modal-art-curate" class="fixed inset-0 z-50 hidden bg-black/45 backdrop-blur-xs flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-morandi-card w-full max-w-lg rounded-t-3xl sm:rounded-3xl max-h-[90vh] overflow-y-auto p-5 space-y-4 shadow-2xl fade-in">
      <div class="flex items-center justify-between border-b border-morandi-border pb-3">
        <h3 class="text-base font-bold text-morandi-text">🎨 策展新的植物藝術照</h3>
        <button onclick="closeModal('modal-art-curate')" class="p-1.5 rounded-full bg-morandi-bg text-morandi-muted">✕</button>
      </div>
      <form onsubmit="handleSaveArtwork(event)" class="space-y-3.5 text-sm">
        <div>
          <label class="block text-xs font-semibold text-morandi-muted mb-1">作品名稱（替這張植物藝術照取名）*</label>
          <input type="text" id="art-title-input" required placeholder="例如：晨光穿透水晶芋的絲絨葉脈、午後迷迭香的銀綠微風" class="w-full px-3.5 py-2.5 rounded-xl bg-morandi-bg border border-morandi-border">
        </div>
        <div>
          <label class="block text-xs font-semibold text-morandi-muted mb-1">關聯植物</label>
          <select id="art-plant-select" class="w-full px-3.5 py-2.5 rounded-xl bg-morandi-bg border border-morandi-border font-medium"></select>
        </div>
        <div>
          <label class="block text-xs font-semibold text-morandi-muted mb-1">選擇高畫質原圖（不壓縮）*</label>
          <div class="border-2 border-dashed border-morandi-sage/60 rounded-2xl p-4 text-center bg-morandi-sageLight/25 relative">
            <input type="file" id="art-photo-input" accept="image/*" required onchange="handleArtPhotoSelect(event)" class="absolute inset-0 w-full h-full opacity-0 cursor-pointer">
            <div id="art-photo-placeholder" class="space-y-1 pointer-events-none">
              <div class="text-2xl">🎨</div>
              <div class="text-xs font-bold text-morandi-tealDark">點擊選取最美的一張植物原圖</div>
            </div>
            <img id="art-photo-preview-img" class="hidden mx-auto max-h-48 rounded-xl object-contain" alt="藝術照預覽">
          </div>
        </div>
        <div>
          <label class="block text-xs font-semibold text-morandi-muted mb-1">策展隨筆 / 光影故事</label>
          <textarea id="art-caption-input" rows="2" placeholder="記錄這道光線、這片葉子的姿態或當下的心情..." class="w-full px-3.5 py-2 rounded-xl bg-morandi-bg border border-morandi-border"></textarea>
        </div>
        <div class="pt-2 flex gap-2">
          <button type="button" onclick="closeModal('modal-art-curate')" class="flex-1 py-2.5 rounded-xl bg-morandi-bg text-morandi-muted font-semibold">取消</button>
          <button type="submit" class="w-2/3 py-2.5 rounded-xl bg-morandi-sage text-morandi-card font-bold">收入植物藝術照展示館</button>
        </div>
      </form>
    </div>
  </div>

  <!-- 6. 全螢幕高清原圖燈箱 -->
  <div id="modal-lightbox" onclick="closeLightbox()" class="fixed inset-0 z-50 hidden bg-black/92 backdrop-blur-sm flex flex-col items-center justify-center p-4">
    <button onclick="closeLightbox()" class="absolute top-4 right-4 w-10 h-10 rounded-full bg-white/15 text-white flex items-center justify-center text-lg">✕</button>
    <img id="lightbox-img" onclick="event.stopPropagation()" class="max-w-full max-h-[82vh] object-contain rounded-xl shadow-2xl" alt="高畫質原圖檢視">
    <p id="lightbox-caption" class="text-white/90 text-xs mt-3 text-center max-w-lg"></p>
  </div>

  <!-- 7. 早晨播報 Modal -->
  <div id="modal-briefing" class="fixed inset-0 z-50 hidden bg-black/50 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-morandi-card w-full max-w-md rounded-3xl p-6 space-y-4 shadow-2xl border border-morandi-yellow/60 fade-in">
      <div class="flex items-center justify-between">
        <div class="flex items-center gap-2.5">
          <span class="text-3xl">☀️</span>
          <div>
            <h3 class="text-lg font-bold text-morandi-text">早安！今日植感播報</h3>
            <p id="briefing-date-str" class="text-xs text-morandi-muted"></p>
          </div>
        </div>
        <button onclick="closeBriefingModal()" class="p-2 rounded-full bg-morandi-bg text-morandi-muted">✕</button>
      </div>
      <div class="bg-morandi-yellowLight/60 border border-morandi-yellow/50 rounded-2xl p-4 space-y-2">
        <div class="flex items-center justify-between">
          <span class="text-xs font-bold text-morandi-tealDark">📢 語音播報摘要</span>
          <div id="modal-speech-wave" class="sound-wave hidden"><span></span><span></span><span></span><span></span></div>
        </div>
        <p id="modal-briefing-text" class="text-sm text-morandi-text leading-relaxed whitespace-pre-line"></p>
      </div>
      <div id="briefing-quick-water-list" class="space-y-2 max-h-44 overflow-y-auto"></div>
      <div class="grid grid-cols-2 gap-2.5">
        <button onclick="speakMorningBriefing()" class="py-3 px-4 rounded-2xl bg-morandi-teal text-morandi-card text-xs font-bold">🔊 重新朗讀</button>
        <button onclick="copyBriefingText()" class="py-3 px-4 rounded-2xl bg-morandi-bg border border-morandi-border text-morandi-text text-xs font-bold">📋 複製清單</button>
      </div>
    </div>
  </div>

  <!-- 8. 所在地設定 Modal -->
  <div id="modal-location" class="fixed inset-0 z-50 hidden bg-black/45 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-morandi-card w-full max-w-sm rounded-3xl p-5 space-y-4 shadow-2xl fade-in">
      <div class="flex items-center justify-between border-b border-morandi-border pb-3">
        <h3 class="text-base font-bold text-morandi-text">📍 設定植物所在地區</h3>
        <button onclick="closeModal('modal-location')" class="p-1.5 rounded-full bg-morandi-bg text-morandi-muted">✕</button>
      </div>
      <button onclick="detectUserLocation()" class="w-full py-2.5 px-4 rounded-2xl bg-morandi-tealLight text-morandi-tealDark text-xs font-bold flex items-center justify-center gap-2 hover:bg-morandi-teal hover:text-morandi-card transition">
        <span>🎯 使用目前 GPS 定位</span>
      </button>
      <div class="grid grid-cols-2 gap-2 text-xs">
        <button onclick="selectPresetLocation('台北市內湖區', 25.0830, 121.5880)" class="p-2.5 rounded-xl bg-morandi-bg hover:bg-morandi-tealLight text-left font-medium">台北市內湖區</button>
        <button onclick="selectPresetLocation('新北市板橋區', 25.0143, 121.4672)" class="p-2.5 rounded-xl bg-morandi-bg hover:bg-morandi-tealLight text-left font-medium">新北市板橋區</button>
        <button onclick="selectPresetLocation('桃園市中壢區', 24.9722, 121.2254)" class="p-2.5 rounded-xl bg-morandi-bg hover:bg-morandi-tealLight text-left font-medium">桃園市中壢區</button>
        <button onclick="selectPresetLocation('台中市西屯區', 24.1631, 120.6478)" class="p-2.5 rounded-xl bg-morandi-bg hover:bg-morandi-tealLight text-left font-medium">台中市西屯區</button>
        <button onclick="selectPresetLocation('台南市安平區', 23.0016, 120.1606)" class="p-2.5 rounded-xl bg-morandi-bg hover:bg-morandi-tealLight text-left font-medium">台南市安平區</button>
        <button onclick="selectPresetLocation('高雄市鼓山區', 22.6366, 120.2736)" class="p-2.5 rounded-xl bg-morandi-bg hover:bg-morandi-tealLight text-left font-medium">高雄市鼓山區</button>
      </div>
    </div>
  </div>

  <!-- Toast 提示訊息 -->
  <div id="toast-notification" class="fixed top-16 left-1/2 -translate-x-1/2 z-50 hidden bg-morandi-text text-morandi-card px-4 py-2.5 rounded-full text-xs font-medium shadow-lg flex items-center gap-2">
    <span id="toast-icon">✅</span>
    <span id="toast-message">操作成功</span>
  </div>

  <!-- ==================== JAVASCRIPT 核心邏輯 ==================== -->
  <script>
    /**
     * 植感生活館 v3.0
     * - 無損原圖 IndexedDB 儲存 (完全不壓縮)
     * - 植物藝術照策展館 (取名、拍立得/策展框、一鍵匯出藝術明信片)
     * - 資材倉庫 + AI 植物醫生
     * - Google 雲端硬碟自動同步 (透過 Google Apps Script Web App) + 本機完整備份還原
     * - iPhone 鬧鐘早晨自動語音播報捷徑
     */
    const STORAGE_KEY_PLANTS = 'morandi_plants_v3';
    const STORAGE_KEY_LOGS = 'morandi_plant_logs_v3';
    const STORAGE_KEY_ARTWORKS = 'morandi_artworks_v3';
    const STORAGE_KEY_SUPPLIES = 'morandi_supplies_v3';
    const STORAGE_KEY_LOC = 'morandi_loc_v3';
    const STORAGE_KEY_API = 'morandi_gemini_api_key';
    const STORAGE_KEY_GDRIVE = 'morandi_gdrive_sync_cfg';

    const IDB_NAME = 'MorandiBotanicalOriginalPhotosDB';
    const IDB_STORE = 'photos';
    let photoDB = null;
    const objectUrlCache = new Map();

    function initPhotoIndexedDB() {
      return new Promise((resolve) => {
        if (!window.indexedDB) { resolve(null); return; }
        const req = indexedDB.open(IDB_NAME, 1);
        req.onupgradeneeded = (e) => {
          const db = e.target.result;
          if (!db.objectStoreNames.contains(IDB_STORE)) {
            db.createObjectStore(IDB_STORE, { keyPath: 'id' });
          }
        };
        req.onsuccess = (e) => { photoDB = e.target.result; resolve(photoDB); };
        req.onerror = () => resolve(null);
      });
    }

    // 儲存原始高畫質 Blob 至 IndexedDB (絕不壓縮)
    function saveOriginalPhotoBlob(photoId, fileBlob) {
      return new Promise((resolve, reject) => {
        if (!photoDB || !fileBlob) { resolve(null); return; }
        const tx = photoDB.transaction(IDB_STORE, 'readwrite');
        tx.objectStore(IDB_STORE).put({ id: photoId, blob: fileBlob, createdAt: Date.now() });
        tx.oncomplete = () => {
          const url = URL.createObjectURL(fileBlob);
          objectUrlCache.set(photoId, url);
          resolve(url);
        };
        tx.onerror = (err) => reject(err);
      });
    }

    function getOriginalPhotoUrl(photoId) {
      return new Promise((resolve) => {
        if (!photoId) { resolve(null); return; }
        if (objectUrlCache.has(photoId)) { resolve(objectUrlCache.get(photoId)); return; }
        if (!photoDB) { resolve(null); return; }
        const tx = photoDB.transaction(IDB_STORE, 'readonly');
        const req = tx.objectStore(IDB_STORE).get(photoId);
        req.onsuccess = () => {
          if (req.result && req.result.blob) {
            const url = URL.createObjectURL(req.result.blob);
            objectUrlCache.set(photoId, url);
            resolve(url);
          } else { resolve(null); }
        };
        req.onerror = () => resolve(null);
      });
    }

    function getOriginalPhotoBlob(photoId) {
      return new Promise((resolve) => {
        if (!photoDB || !photoId) { resolve(null); return; }
        const tx = photoDB.transaction(IDB_STORE, 'readonly');
        const req = tx.objectStore(IDB_STORE).get(photoId);
        req.onsuccess = () => resolve(req.result ? req.result.blob : null);
        req.onerror = () => resolve(null);
      });
    }

    function deleteOriginalPhotoBlob(photoId) {
      if (!photoDB || !photoId) return;
      const tx = photoDB.transaction(IDB_STORE, 'readwrite');
      tx.objectStore(IDB_STORE).delete(photoId);
      if (objectUrlCache.has(photoId)) {
        URL.revokeObjectURL(objectUrlCache.get(photoId));
        objectUrlCache.delete(photoId);
      }
    }

    function blobToDataUrl(blob) {
      return new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.onload = () => resolve(reader.result);
        reader.onerror = reject;
        reader.readAsDataURL(blob);
      });
    }

    function dataUrlToBlob(dataUrl) {
      const parts = dataUrl.split(',');
      const mimeMatch = parts[0].match(/:(.*?);/);
      const mime = mimeMatch ? mimeMatch[1] : 'image/jpeg';
      const bstr = atob(parts[1]);
      let n = bstr.length;
      const u8arr = new Uint8Array(n);
      while (n--) u8arr[n] = bstr.charCodeAt(n);
      return new Blob([u8arr], { type: mime });
    }

    // 全域狀態
    let currentLocation = { name: '台北市內湖區', lat: 25.0830, lon: 121.5880 };
    let weatherState = {
      loaded: false, temp: 22, humidity: 72, rainProb: 20,
      weatherCode: 2, desc: '晴時多雲', icon: '⛅', dailyForecast: []
    };

    let plants = [];
    let logs = [];
    let artworks = [];
    let supplies = [];
    let gdriveConfig = { webAppUrl: '', autoSync: true, lastSyncAt: '' };

    let currentEnvFilter = 'ALL';
    let currentSupplyFilter = 'ALL';
    let artFrameMode = 'polaroid'; // 'polaroid' | 'editorial'

    let pendingLogPhotoFile = null;
    let pendingDoctorPhotoFile = null;
    let pendingArtPhotoFile = null;
    let selectedSymptoms = new Set();
    let latestDiagnosisReport = null;
    let autoSyncDebounceTimer = null;

    function getDateOffsetStr(daysOffset = 0) {
      const d = new Date();
      d.setDate(d.getDate() + daysOffset);
      return d.toISOString().split('T')[0];
    }

    function getDefaultSupplies() {
      return [
        { id: 'sup_1', type: 'fertilizer', name: '好康多 1 號緩釋肥 (14-12-14)', tag: '通用型', note: '撒於盆土表面，約 3 個月補一次' },
        { id: 'sup_2', type: 'fertilizer', name: '天然海藻精有機液肥', tag: '有機食用安全', note: '稀釋 1000 倍，香草與開根安全可用' },
        { id: 'sup_3', type: 'soil', name: '赤玉土＋火山石＋珍珠石顆粒土', tag: '高排水顆粒', note: '高透氣不積水，適合多肉與觀葉' },
        { id: 'sup_4', type: 'soil', name: '泥炭土＋蛭石有機培養土', tag: '通用型', note: '保水保肥，適合香草與草花' },
        { id: 'sup_5', type: 'pesticide', name: '冷壓天然苦楝油', tag: '刺吸式害蟲', note: '稀釋 500 倍傍晚噴葉背，防紅蜘蛛與蚜蟲' },
        { id: 'sup_6', type: 'pesticide', name: '蘇力菌 / 天然防蟲粉', tag: '土壤小黑飛', note: '撒於表土防治小黑飛幼蟲' }
      ];
    }

    function getDefaultPlants() {
      return [
        { id: 'p_rosemary', name: '迷迭香', emoji: '🌿', category: '香草植物', env: '室外全日照', soil: '泥炭土＋珍珠石 (6:4)', waterDays: 3, fertDays: 30, lastWatered: getDateOffsetStr(-3), lastFertilized: getDateOffsetStr(-15), notes: '喜歡通風日照，表土乾透再澆透。' },
        { id: 'p_anthurium', name: '水晶芋', emoji: '🪴', category: '室內觀葉', env: '室內明亮散射光', soil: '赤玉土＋火山石＋珍珠石顆粒土', waterDays: 4, fertDays: 21, lastWatered: getDateOffsetStr(-2), lastFertilized: getDateOffsetStr(-10), notes: '絲絨葉脈非常適合拍成植物藝術照。' },
        { id: 'p_desert_rose', name: '沙漠玫瑰', emoji: '🌸', category: '多肉植物', env: '室外全日照', soil: '高比例顆粒土', waterDays: 7, fertDays: 30, lastWatered: getDateOffsetStr(-7), lastFertilized: getDateOffsetStr(-20), notes: '塊根儲水佳，寧乾勿濕。' },
        { id: 'p_bamboo', name: '富貴竹 (水耕)', emoji: '🎋', category: '水耕植物', env: '水耕容器', soil: '純水培', waterDays: 5, fertDays: 21, lastWatered: getDateOffsetStr(-5), lastFertilized: getDateOffsetStr(-12), notes: '定期換水保持清澈。' }
      ];
    }

    function getDefaultLogs() {
      return [
        { id: 'log_1', plantId: 'p_anthurium', type: 'photo', date: getDateOffsetStr(-1), note: '新葉展開，葉脈紋理清晰。', photoId: null }
      ];
    }

    function getDefaultArtworks() {
      return [
        {
          id: 'art_1',
          plantId: 'p_anthurium',
          title: '絲絨葉脈與晨光靜物',
          date: getDateOffsetStr(-1),
          caption: '窗邊散射光落在葉片表面，呈現溫潤的莫蘭迪質感。',
          photoId: null,
          sampleImage: 'https://placehold.co/800x600/E2ECEA/2B3634?text=Botanical+Art+%7C+Velvet+Leaf'
        },
        {
          id: 'art_2',
          plantId: 'p_rosemary',
          title: '陽台微風中的銀綠迷迭香',
          date: getDateOffsetStr(-3),
          caption: '輕輕撥動枝葉就能聞到清新的草本香氣。',
          photoId: null,
          sampleImage: 'https://placehold.co/800x600/E9F0E7/435D5A?text=Botanical+Art+%7C+Rosemary'
        }
      ];
    }

    // 初始化
    window.onload = async function() {
      await initPhotoIndexedDB();
      loadAllData();
      updateLocationUI();
      updateGDriveUI();
      setupBriefingUrlInput();
      populatePlantSelects();

      const savedApiKey = localStorage.getItem(STORAGE_KEY_API);
      if (savedApiKey) document.getElementById('gemini-api-key-input').value = savedApiKey;

      await renderAllViews();
      await fetchRealTimeWeather();
      await renderAllViews();

      const params = new URLSearchParams(window.location.search);
      if (params.get('briefing') === '1') {
        setTimeout(() => openBriefingModal(true), 600);
      }
    };

    function loadAllData() {
      try {
        const loc = localStorage.getItem(STORAGE_KEY_LOC);
        if (loc) currentLocation = JSON.parse(loc);

        const p = localStorage.getItem(STORAGE_KEY_PLANTS);
        plants = p ? JSON.parse(p) : getDefaultPlants();
        if (!p) localStorage.setItem(STORAGE_KEY_PLANTS, JSON.stringify(plants));

        const l = localStorage.getItem(STORAGE_KEY_LOGS);
        logs = l ? JSON.parse(l) : getDefaultLogs();
        if (!l) localStorage.setItem(STORAGE_KEY_LOGS, JSON.stringify(logs));

        const a = localStorage.getItem(STORAGE_KEY_ARTWORKS);
        artworks = a ? JSON.parse(a) : getDefaultArtworks();
        if (!a) localStorage.setItem(STORAGE_KEY_ARTWORKS, JSON.stringify(artworks));

        const s = localStorage.getItem(STORAGE_KEY_SUPPLIES);
        supplies = s ? JSON.parse(s) : getDefaultSupplies();
        if (!s) localStorage.setItem(STORAGE_KEY_SUPPLIES, JSON.stringify(supplies));

        const g = localStorage.getItem(STORAGE_KEY_GDRIVE);
        if (g) gdriveConfig = { ...gdriveConfig, ...JSON.parse(g) };
      } catch (err) {
        plants = getDefaultPlants();
        logs = getDefaultLogs();
        artworks = getDefaultArtworks();
        supplies = getDefaultSupplies();
      }
    }

    function persistState(triggerCloudSync = true) {
      localStorage.setItem(STORAGE_KEY_PLANTS, JSON.stringify(plants));
      localStorage.setItem(STORAGE_KEY_LOGS, JSON.stringify(logs));
      localStorage.setItem(STORAGE_KEY_ARTWORKS, JSON.stringify(artworks));
      localStorage.setItem(STORAGE_KEY_SUPPLIES, JSON.stringify(supplies));
      if (triggerCloudSync && gdriveConfig.autoSync && gdriveConfig.webAppUrl) {
        scheduleAutoSyncToGDrive();
      }
    }

    // ==================== 8. GOOGLE 雲端硬碟自動同步 (Google Apps Script) ====================
    function saveGDriveConfig() {
      const urlInput = document.getElementById('gdrive-webapp-url');
      const toggleInput = document.getElementById('gdrive-auto-sync-toggle');
      if (urlInput) gdriveConfig.webAppUrl = urlInput.value.trim();
      if (toggleInput) gdriveConfig.autoSync = toggleInput.checked;
      localStorage.setItem(STORAGE_KEY_GDRIVE, JSON.stringify(gdriveConfig));
      updateGDriveUI();
    }

    function updateGDriveUI() {
      const urlInput = document.getElementById('gdrive-webapp-url');
      const toggleInput = document.getElementById('gdrive-auto-sync-toggle');
      const pill = document.getElementById('gdrive-status-pill');
      const lastSyncEl = document.getElementById('gdrive-last-sync-text');
      const headerBadge = document.getElementById('header-sync-badge');

      if (urlInput && urlInput.value !== gdriveConfig.webAppUrl) urlInput.value = gdriveConfig.webAppUrl || '';
      if (toggleInput) toggleInput.checked = Boolean(gdriveConfig.autoSync);

      if (!gdriveConfig.webAppUrl) {
        if (pill) { pill.textContent = '未設定網址'; pill.className = 'px-2.5 py-1 rounded-full bg-morandi-bg border border-morandi-border text-[11px] font-semibold text-morandi-muted shrink-0'; }
        if (headerBadge) headerBadge.textContent = '☁️ 尚未綁定';
      } else {
        if (pill) {
          pill.textContent = gdriveConfig.autoSync ? '自動同步已開啟' : '手動同步模式';
          pill.className = 'px-2.5 py-1 rounded-full bg-morandi-sageLight text-morandi-sage text-[11px] font-bold shrink-0';
        }
        if (headerBadge) headerBadge.textContent = gdriveConfig.autoSync ? '☁️ 自動同步中' : '☁️ 雲端已連結';
      }

      if (lastSyncEl) {
        lastSyncEl.textContent = gdriveConfig.lastSyncAt
          ? `上次同步時間：${gdriveConfig.lastSyncAt}（已存於 Google 雲端硬碟「植感生活館備份」）`
          : '尚未執行過雲端同步';
      }
    }

    async function buildFullBackupPayload() {
      // 將 IndexedDB 原圖轉為 DataURL 以便寫入雲端 JSON 備份
      const photosMap = {};
      const allPhotoIds = new Set();
      logs.forEach(l => { if (l.photoId) allPhotoIds.add(l.photoId); });
      artworks.forEach(a => { if (a.photoId) allPhotoIds.add(a.photoId); });

      for (const pid of allPhotoIds) {
        const blob = await getOriginalPhotoBlob(pid);
        if (blob) {
          photosMap[pid] = await blobToDataUrl(blob);
        }
      }

      return {
        app: '植感生活館',
        version: 3,
        exportedAt: new Date().toISOString(),
        location: currentLocation,
        plants,
        logs,
        artworks,
        supplies,
        photos: photosMap
      };
    }

    function scheduleAutoSyncToGDrive() {
      if (!gdriveConfig.webAppUrl || !gdriveConfig.autoSync) return;
      if (autoSyncDebounceTimer) clearTimeout(autoSyncDebounceTimer);
      autoSyncDebounceTimer = setTimeout(() => {
        testAndSyncToGDrive(false);
      }, 1500);
    }

    async function testAndSyncToGDrive(showFeedbackToast = true) {
      const url = (gdriveConfig.webAppUrl || '').trim();
      if (!url) {
        showToast('請先貼上您的 Google Apps Script Web App 網址', '⚠️');
        return;
      }

      const pill = document.getElementById('gdrive-status-pill');
      const headerBadge = document.getElementById('header-sync-badge');
      if (pill) pill.textContent = '同步中...';
      if (headerBadge) headerBadge.textContent = '☁️ 同步中...';

      try {
        const payload = await buildFullBackupPayload();
        // 使用 no-cors 相容 Google Apps Script Web App 跨來源呼叫
        await fetch(url, {
          method: 'POST',
          mode: 'no-cors',
          headers: { 'Content-Type': 'text/plain;charset=utf-8' },
          body: JSON.stringify(payload)
        });

        const nowStr = new Date().toLocaleString('zh-TW', { hour12: false });
        gdriveConfig.lastSyncAt = nowStr;
        localStorage.setItem(STORAGE_KEY_GDRIVE, JSON.stringify(gdriveConfig));
        updateGDriveUI();

        if (showFeedbackToast) {
          showToast('已同步至 Google 雲端硬碟「植感生活館備份」資料夾！', '☁️');
        }
      } catch (err) {
        console.error('GDrive sync error:', err);
        if (pill) pill.textContent = '同步失敗';
        if (showFeedbackToast) showToast('雲端同步失敗，請確認 Web App 網址與權限設定', '⚠️');
      }
    }

    async function restoreFromGDrive() {
      const url = (gdriveConfig.webAppUrl || '').trim();
      if (!url) {
        showToast('請先輸入 Google Apps Script Web App 網址', '⚠️');
        return;
      }

      showToast('正在從 Google 雲端硬碟讀取最新備份...', '☁️');
      try {
        const res = await fetch(url);
        const data = await res.json();
        if (!data || !data.ok || !data.backup) {
          showToast('雲端尚無備份檔案，請先執行一次同步', 'ℹ️');
          return;
        }
        await applyRestoredBackupData(data.backup);
        showToast('已從 Google 雲端硬碟還原最新植物、資材與原圖！', '🎉');
      } catch (err) {
        console.error('GDrive restore error:', err);
        showToast('無法讀取雲端備份，請確認 Apps Script 已部署為「任何人皆可存取」', '⚠️');
      }
    }

    async function applyRestoredBackupData(parsed) {
      if (Array.isArray(parsed.plants)) plants = parsed.plants;
      if (Array.isArray(parsed.logs)) logs = parsed.logs;
      if (Array.isArray(parsed.artworks)) artworks = parsed.artworks;
      if (Array.isArray(parsed.supplies)) supplies = parsed.supplies;
      if (parsed.location) {
        currentLocation = parsed.location;
        localStorage.setItem(STORAGE_KEY_LOC, JSON.stringify(currentLocation));
        updateLocationUI();
      }

      // 還原無損原圖至 IndexedDB
      if (parsed.photos && typeof parsed.photos === 'object') {
        for (const [pid, dataUrl] of Object.entries(parsed.photos)) {
          if (typeof dataUrl === 'string' && dataUrl.startsWith('data:')) {
            const blob = dataUrlToBlob(dataUrl);
            await saveOriginalPhotoBlob(pid, blob);
          }
        }
      }

      persistState(false);
      populatePlantSelects();
      await renderAllViews();
    }

    async function exportFullBackupWithPhotos() {
      showToast('正在打包所有植物、資材與無損原圖...', '💾');
      const payload = await buildFullBackupPayload();
      const blob = new Blob([JSON.stringify(payload)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `植感生活館完整備份_${getDateOffsetStr(0)}.json`;
      a.click();
      URL.revokeObjectURL(url);
      showToast('已下載完整備份檔（可存入 iCloud 或 Google 雲端硬碟）', '✅');
    }

    function importFullBackupJSON(event) {
      const file = event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = async function(e) {
        try {
          const parsed = JSON.parse(e.target.result);
          await applyRestoredBackupData(parsed);
          showToast('已成功還原本機備份檔！', '🎉');
        } catch (err) {
          showToast('備份檔格式無效', '⚠️');
        }
      };
      reader.readAsText(file);
    }

    function toggleAppsScriptGuide() {
      document.getElementById('apps-script-guide-box').classList.toggle('hidden');
    }

    function copyAppsScriptCode() {
      const code = document.getElementById('apps-script-code-block').textContent;
      copyTextFallback(code, '已複製 Google Apps Script (Code.gs) 程式碼！');
    }

    // ==================== 3. 天氣與養護引擎 ====================
    async function fetchRealTimeWeather() {
      try {
        const url = `https://api.open-meteo.com/v1/forecast?latitude=${currentLocation.lat}&longitude=${currentLocation.lon}&current=temperature_2m,relative_humidity_2m,weather_code&daily=weather_code,temperature_2m_max,temperature_2m_min,precipitation_probability_max&timezone=Asia%2FTaipei&forecast_days=3`;
        const res = await fetch(url);
        if (!res.ok) throw new Error('Weather API failed');
        const data = await res.json();
        const code = data.current.weather_code;
        const parsed = parseWeatherCode(code);
        weatherState = {
          loaded: true,
          temp: Math.round(data.current.temperature_2m),
          humidity: Math.round(data.current.relative_humidity_2m),
          rainProb: data.daily.precipitation_probability_max[0] ?? 10,
          weatherCode: code,
          desc: parsed.desc,
          icon: parsed.icon,
          dailyForecast: data.daily.time.map((dStr, i) => ({
            date: dStr.slice(5).replace('-', '/'),
            icon: parseWeatherCode(data.daily.weather_code[i]).icon,
            max: Math.round(data.daily.temperature_2m_max[i]),
            min: Math.round(data.daily.temperature_2m_min[i]),
            rain: data.daily.precipitation_probability_max[i] ?? 0
          }))
        };
      } catch (e) {
        weatherState.loaded = false;
      }
      updateWeatherBannerUI();
    }

    function parseWeatherCode(code) {
      if (code === 0) return { desc: '晴朗無雲', icon: '☀️' };
      if (code <= 3) return { desc: '晴時多雲', icon: '⛅' };
      if (code <= 48) return { desc: '起霧/陰天', icon: '☁️' };
      if (code <= 67) return { desc: '陣雨/細雨', icon: '🌧️' };
      if (code <= 82) return { desc: '雷陣雨', icon: '⛈️' };
      return { desc: '多雲有雨', icon: '🌦️' };
    }

    function updateWeatherBannerUI() {
      document.getElementById('weather-icon-box').textContent = weatherState.icon;
      document.getElementById('weather-temp').textContent = `${weatherState.temp}°C`;
      document.getElementById('weather-desc').textContent = weatherState.desc;
      document.getElementById('weather-humidity').textContent = `${weatherState.humidity}%`;
      document.getElementById('weather-rain').textContent = `${weatherState.rainProb}%`;

      const mini = document.getElementById('weather-forecast-mini');
      if (weatherState.dailyForecast.length > 0) {
        mini.innerHTML = weatherState.dailyForecast.map((d, i) => `
          <div class="flex flex-col items-center px-2 py-1 rounded-xl ${i === 0 ? 'bg-morandi-card shadow-2xs' : ''}">
            <span class="text-[10px] text-morandi-muted">${i === 0 ? '今天' : d.date}</span>
            <span class="text-sm my-0.5">${d.icon}</span>
            <span class="font-semibold text-morandi-text">${d.min}°~${d.max}°</span>
            <span class="text-[10px] text-morandi-teal">☔${d.rain}%</span>
          </div>
        `).join('');
      }

      let advice = '';
      if (weatherState.rainProb >= 60 || [51,53,55,61,63,65,80,81,82].includes(weatherState.weatherCode)) {
        advice = `今日降雨機率 ${weatherState.rainProb}%，室外盆栽由雨水滋潤，系統已自動順延室外給水防爛根；室內植物維持正常觀察。`;
      } else if (weatherState.temp >= 30 && weatherState.humidity < 60) {
        advice = `今日高溫乾燥 (${weatherState.temp}°C)，室外植物水分蒸散快，建議清晨或傍晚澆透水。`;
      } else if (weatherState.temp <= 16) {
        advice = `今日氣溫偏涼 (${weatherState.temp}°C)，蒸散減緩，系統已微幅延長給水間隔，請使用常溫水。`;
      } else {
        advice = `今日溫濕度宜人 (${weatherState.temp}°C / 濕度 ${weatherState.humidity}%)，非常適合賞植、拍照策展與保養。`;
      }
      document.getElementById('weather-advice-text').textContent = advice;
    }

    function calculateSmartPlantStatus(plant) {
      const today = new Date(); today.setHours(0,0,0,0);
      const lastWater = new Date(plant.lastWatered); lastWater.setHours(0,0,0,0);
      const daysSinceWater = Math.max(0, Math.floor((today - lastWater) / 86400000));

      const isOutdoor = plant.env.includes('室外');
      const isHydro = plant.env.includes('水耕') || plant.category === '水耕植物';
      const isRainingHeavy = weatherState.rainProb >= 65 || [61,63,65,80,81,82].includes(weatherState.weatherCode);

      let adjustedWaterDays = Number(plant.waterDays);
      let weatherAdjustmentReason = '';
      if (!isHydro) {
        if (isOutdoor && isRainingHeavy) { adjustedWaterDays += 2; weatherAdjustmentReason = '☔ 遇雨順延2天'; }
        else if (isOutdoor && weatherState.temp >= 31 && weatherState.humidity < 60) { adjustedWaterDays = Math.max(1, adjustedWaterDays - 1); weatherAdjustmentReason = '☀️ 高溫提前1天'; }
        else if (weatherState.temp <= 15 || weatherState.humidity >= 85) { adjustedWaterDays += 1; weatherAdjustmentReason = '☁️ 低溫高濕順延1天'; }
      }

      const daysUntilWater = adjustedWaterDays - daysSinceWater;
      const needsWater = daysUntilWater <= 0;
      const waterLevelPercent = Math.max(0, Math.min(100, Math.round((daysUntilWater / adjustedWaterDays) * 100)));

      const lastFert = new Date(plant.lastFertilized || plant.lastWatered); lastFert.setHours(0,0,0,0);
      const daysSinceFert = Math.max(0, Math.floor((today - lastFert) / 86400000));
      const fertDays = Number(plant.fertDays);
      const daysUntilFert = fertDays - daysSinceFert;
      const needsFert = daysUntilFert <= 0;
      const fertLevelPercent = Math.max(0, Math.min(100, Math.round((daysUntilFert / fertDays) * 100)));

      return { isOutdoor, isHydro, adjustedWaterDays, daysUntilWater, needsWater, waterLevelPercent, weatherAdjustmentReason, daysUntilFert, needsFert, fertLevelPercent };
    }

    // ==================== 4. 資材倉庫與 AI 配對 ====================
    function matchSuppliesForPlant(plant) {
      const fers = supplies.filter(s => s.type === 'fertilizer');
      const soils = supplies.filter(s => s.type === 'soil');
      const pests = supplies.filter(s => s.type === 'pesticide');

      let matchedFert = plant.category === '香草植物'
        ? (fers.find(f => f.tag.includes('有機')) || fers.find(f => f.tag === '通用型') || fers[0])
        : (fers.find(f => f.tag === '通用型') || fers[0]);

      let matchedSoil = (plant.category === '多肉植物' || plant.name.includes('水晶芋') || plant.soil.includes('顆粒'))
        ? (soils.find(s => s.tag.includes('顆粒')) || soils[0])
        : (soils.find(s => s.tag === '通用型') || soils[0]);

      let matchedPest = plant.env.includes('室內')
        ? (pests.find(p => p.tag.includes('小黑飛')) || pests[0])
        : (pests.find(p => p.tag.includes('害蟲')) || pests[0]);

      return { matchedFert, matchedSoil, matchedPest };
    }

    function renderSuppliesList() {
      const container = document.getElementById('supplies-list');
      if (!container) return;
      const filtered = currentSupplyFilter === 'ALL' ? supplies : supplies.filter(s => s.type === currentSupplyFilter);
      if (filtered.length === 0) {
        container.innerHTML = `<div class="col-span-full text-center py-6 text-xs text-morandi-muted">此分類尚無資材，點擊「+ 新增資材」登記您手邊的肥/土/防蟲劑</div>`;
        return;
      }
      const badgeMap = {
        fertilizer: { icon: '🌱', label: '肥料', cls: 'bg-morandi-sageLight text-morandi-sage' },
        soil: { icon: '🪴', label: '培養土/介質', cls: 'bg-morandi-tealLight text-morandi-tealDark' },
        pesticide: { icon: '🛡️', label: '殺蟲/防蟲劑', cls: 'bg-morandi-yellowLight text-morandi-text' }
      };
      container.innerHTML = filtered.map(sup => {
        const b = badgeMap[sup.type] || badgeMap.fertilizer;
        return `
          <div class="p-3.5 rounded-2xl bg-morandi-bg/80 border border-morandi-border/70 space-y-1.5">
            <div class="flex items-center justify-between">
              <span class="px-2 py-0.5 rounded-full text-[11px] font-bold ${b.cls}">${b.icon} ${b.label}</span>
              <button onclick="deleteSupply('${sup.id}')" class="text-xs text-morandi-muted hover:text-morandi-danger">✕</button>
            </div>
            <div class="font-bold text-sm text-morandi-text">${sup.name}</div>
            <div class="text-[11px] text-morandi-teal font-medium">標籤：${sup.tag}</div>
            <p class="text-xs text-morandi-muted">${sup.note || ''}</p>
          </div>
        `;
      }).join('');
    }

    function setSupplyFilter(f) {
      currentSupplyFilter = f;
      document.querySelectorAll('.sfilter-pill').forEach(btn => {
        btn.className = btn.dataset.sfilter === f
          ? 'sfilter-pill px-3.5 py-1.5 rounded-full text-xs font-semibold bg-morandi-teal text-morandi-card transition shrink-0'
          : 'sfilter-pill px-3.5 py-1.5 rounded-full text-xs font-medium bg-morandi-bg text-morandi-muted border border-morandi-border transition shrink-0';
      });
      renderSuppliesList();
    }

    function openSupplyFormModal() {
      document.getElementById('supply-name').value = '';
      document.getElementById('supply-note').value = '';
      openModal('modal-supply-form');
    }

    function handleSaveSupply(e) {
      e.preventDefault();
      supplies.unshift({
        id: 'sup_' + Date.now(),
        type: document.getElementById('supply-type').value,
        name: document.getElementById('supply-name').value.trim(),
        tag: document.getElementById('supply-tag').value,
        note: document.getElementById('supply-note').value.trim()
      });
      persistState(true);
      renderSuppliesList();
      closeModal('modal-supply-form');
      showToast('已加入資材倉庫！', '🧰');
    }

    function deleteSupply(id) {
      supplies = supplies.filter(s => s.id !== id);
      persistState(true);
      renderSuppliesList();
      showToast('已移除資材', '🗑️');
    }

    // ==================== 5. AI 植物醫生 ====================
    function populatePlantSelects() {
      const opts = plants.map(p => `<option value="${p.id}">${p.emoji} ${p.name}</option>`).join('');
      const docSel = document.getElementById('doc-plant-select');
      const logSel = document.getElementById('log-plant-select');
      const artSel = document.getElementById('art-plant-select');
      if (docSel) docSel.innerHTML = opts;
      if (logSel) logSel.innerHTML = opts;
      if (artSel) artSel.innerHTML = opts;
    }

    function jumpToDoctorForPlant(plantId) {
      switchTab('carehub');
      switchCareSubTab('doctor');
      populatePlantSelects();
      document.getElementById('doc-plant-select').value = plantId;
    }

    function toggleApiKeyPanel() { document.getElementById('gemini-key-panel').classList.toggle('hidden'); }
    function saveGeminiApiKey() {
      const k = document.getElementById('gemini-api-key-input').value.trim();
      localStorage.setItem(STORAGE_KEY_API, k);
      toggleApiKeyPanel();
      showToast(k ? '已儲存 Gemini API Key' : '已清除金鑰', '🔑');
    }

    function toggleSymptomTag(btn, text) {
      if (selectedSymptoms.has(text)) {
        selectedSymptoms.delete(text);
        btn.className = 'sym-tag px-2.5 py-1 rounded-lg bg-morandi-bg border border-morandi-border text-xs text-morandi-text transition';
      } else {
        selectedSymptoms.add(text);
        btn.className = 'sym-tag px-2.5 py-1 rounded-lg bg-morandi-teal text-morandi-card border border-morandi-teal text-xs font-semibold transition';
      }
    }

    function handleDoctorPhotoSelect(e) {
      const file = e.target.files[0];
      if (!file) return;
      pendingDoctorPhotoFile = file;
      const img = document.getElementById('doc-photo-preview-img');
      img.src = URL.createObjectURL(file);
      document.getElementById('doc-photo-preview-wrap').classList.remove('hidden');
      document.getElementById('doc-photo-placeholder').classList.add('hidden');
    }

    async function runPlantDoctorDiagnosis() {
      const plant = plants.find(p => p.id === document.getElementById('doc-plant-select').value);
      if (!plant) return;
      const note = document.getElementById('doc-extra-note').value.trim();
      const syms = Array.from(selectedSymptoms);
      const apiKey = (localStorage.getItem(STORAGE_KEY_API) || '').trim();

      const btn = document.getElementById('btn-run-diagnosis');
      btn.disabled = true;
      btn.innerHTML = `<span>⏳ AI 植物醫生分析中...</span>`;

      let report = null;
      if (apiKey) {
        try {
          report = await callGeminiVisionDoctor(apiKey, plant, syms, note, pendingDoctorPhotoFile);
        } catch (err) {
          showToast('雲端辨識異常，改用內建病理專家系統', '🩺');
        }
      }
      if (!report) {
        await new Promise(r => setTimeout(r, 500));
        report = runOfflineExpertDiagnosis(plant, syms, note);
      }

      const matched = matchSuppliesForPlant(plant);
      let prescriptionHtml = '';
      if (report.categoryKey === 'pest_mite') {
        prescriptionHtml = matched.matchedPest
          ? `<div>✅ 使用您倉庫中的 <strong>【${matched.matchedPest.name}】</strong>（${matched.matchedPest.note}）</div>`
          : `<div>⚠️ 倉庫尚無防蟲劑，建議補充天然苦楝油。</div>`;
      } else if (report.categoryKey === 'fungus_rot') {
        prescriptionHtml = matched.matchedSoil
          ? `<div>✅ 使用您倉庫中的 <strong>【${matched.matchedSoil.name}】</strong> 改善排水透氣。</div>`
          : `<div>⚠️ 建議補充赤玉土或珍珠石等高排水顆粒介質。</div>`;
      } else {
        prescriptionHtml = matched.matchedFert
          ? `<div>✅ 使用您倉庫中的 <strong>【${matched.matchedFert.name}】</strong>（${matched.matchedFert.note}）</div>`
          : `<div>⚠️ 建議補充天然有機液肥或緩釋肥。</div>`;
      }

      latestDiagnosisReport = { plantId: plant.id, title: report.title, cause: report.cause, photoFile: pendingDoctorPhotoFile };

      document.getElementById('diag-engine-badge').textContent = report.engineName;
      document.getElementById('diag-title').textContent = report.title;
      document.getElementById('diag-confidence').textContent = report.confidence;
      document.getElementById('diag-cause').textContent = report.cause;
      document.getElementById('diag-steps').innerHTML = report.steps.map((s, i) => `<p>${i + 1}. ${s}</p>`).join('');
      document.getElementById('diag-matched-supplies').innerHTML = prescriptionHtml;

      const card = document.getElementById('doctor-result-card');
      card.classList.remove('hidden');
      card.scrollIntoView({ behavior: 'smooth', block: 'nearest' });

      btn.disabled = false;
      btn.innerHTML = `<span>🩺 重新執行 AI 植物醫生診斷</span>`;
    }

    async function callGeminiVisionDoctor(apiKey, plant, syms, note, photoFile) {
      const prompt = `你是植物病理專家。請診斷「${plant.name}」（類別：${plant.category}，環境：${plant.env}，介質：${plant.soil}）。天氣：${weatherState.temp}°C、濕度${weatherState.humidity}%、降雨${weatherState.rainProb}%。症狀：${syms.join('、') || '依照片判斷'}。補充：${note || '無'}。請回傳 JSON：{"title":"病因","confidence":"92%","categoryKey":"pest_mite|fungus_rot|water_sun|nutrient_def","cause":"原因說明","steps":["步驟1","步驟2"]}`;
      const parts = [{ text: prompt }];
      if (photoFile) {
        const b64 = await new Promise((res, rej) => {
          const r = new FileReader();
          r.onload = () => res(r.result.split(',')[1]);
          r.onerror = rej;
          r.readAsDataURL(photoFile);
        });
        parts.push({ inlineData: { mimeType: photoFile.type || 'image/jpeg', data: b64 } });
      }
      const resp = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${apiKey}`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ contents: [{ parts }], generationConfig: { responseMimeType: 'application/json' } })
      });
      if (!resp.ok) throw new Error('API error');
      const d = await resp.json();
      const parsed = JSON.parse(d.candidates[0].content.parts[0].text);
      return { engineName: '✨ Gemini Vision 視覺病理 AI', ...parsed };
    }

    function runOfflineExpertDiagnosis(plant, syms, note) {
      const txt = (syms.join(' ') + ' ' + note).toLowerCase();
      if (txt.includes('細網') || txt.includes('紅蜘蛛') || txt.includes('白粉') || txt.includes('介殼蟲') || txt.includes('捲曲') || txt.includes('蚜蟲')) {
        return {
          engineName: '🩺 植物病理專家系統',
          title: '疑似刺吸式害蟲危害（紅蜘蛛 / 蚜蟲 / 介殼蟲）',
          confidence: '91%',
          categoryKey: 'pest_mite',
          cause: `${plant.env} 環境下葉背容易聚集害蟲吸食汁液，造成葉面斑點或捲曲。`,
          steps: ['隔離病株並用清水沖洗葉背', '傍晚噴灑天然防蟲劑，每 5～7 天一次連續 3 週']
        };
      }
      if (txt.includes('軟爛') || txt.includes('黑腐') || (txt.includes('發黃') && weatherState.rainProb >= 60)) {
        return {
          engineName: '🩺 植物病理專家系統',
          title: '疑似盆土過濕悶根 / 早期根腐',
          confidence: '89%',
          categoryKey: 'fungus_rot',
          cause: `近期降雨機率 ${weatherState.rainProb}% 或介質排水不佳，導致根系缺氧。`,
          steps: ['停止澆水並倒除底盤積水，移至通風明亮處', '必要時修剪黑爛根並更換高排水顆粒介質']
        };
      }
      return {
        engineName: '🩺 植物病理專家系統',
        title: '疑似養分補給不足或光溫適應調整',
        confidence: '86%',
        categoryKey: 'nutrient_def',
        cause: `依目前「${plant.soil}」與 ${weatherState.temp}°C 氣溫判斷，建議適度修剪老葉並補充營養。`,
        steps: ['摘除底部枯黃老葉保持通風', '依週期補給合適肥料並觀察新芽生長']
      };
    }

    async function saveDiagnosisToPlantLog() {
      if (!latestDiagnosisReport) return;
      let photoId = null;
      if (latestDiagnosisReport.photoFile) {
        photoId = 'photo_' + Date.now();
        await saveOriginalPhotoBlob(photoId, latestDiagnosisReport.photoFile);
      }
      logs.unshift({
        id: 'log_' + Date.now(),
        plantId: latestDiagnosisReport.plantId,
        type: 'diagnosis',
        date: getDateOffsetStr(0),
        note: `【AI 醫生：${latestDiagnosisReport.title}】${latestDiagnosisReport.cause}`,
        photoId
      });
      persistState(true);
      await renderAllViews();
      showToast('已將原圖與診斷病歷存入植物日誌！', '🩺');
    }

    // ==================== 6. 植物藝術照策展館 + 匯出藝術明信片 ====================
    function setArtFrameMode(mode) {
      artFrameMode = mode;
      document.getElementById('btn-mode-polaroid').className = mode === 'polaroid'
        ? 'px-3 py-2 rounded-xl bg-morandi-teal text-morandi-card text-xs font-semibold transition'
        : 'px-3 py-2 rounded-xl bg-morandi-bg border border-morandi-border text-morandi-muted text-xs font-semibold transition';
      document.getElementById('btn-mode-editorial').className = mode === 'editorial'
        ? 'px-3 py-2 rounded-xl bg-morandi-teal text-morandi-card text-xs font-semibold transition'
        : 'px-3 py-2 rounded-xl bg-morandi-bg border border-morandi-border text-morandi-muted text-xs font-semibold transition';
      renderArtGallery();
    }

    function openArtCurateModal() {
      populatePlantSelects();
      document.getElementById('art-title-input').value = '';
      document.getElementById('art-caption-input').value = '';
      document.getElementById('art-photo-input').value = '';
      pendingArtPhotoFile = null;
      document.getElementById('art-photo-preview-img').classList.add('hidden');
      document.getElementById('art-photo-placeholder').classList.remove('hidden');
      openModal('modal-art-curate');
    }

    function handleArtPhotoSelect(e) {
      const file = e.target.files[0];
      if (!file) return;
      pendingArtPhotoFile = file;
      const img = document.getElementById('art-photo-preview-img');
      img.src = URL.createObjectURL(file);
      img.classList.remove('hidden');
      document.getElementById('art-photo-placeholder').classList.add('hidden');
    }

    async function handleSaveArtwork(e) {
      e.preventDefault();
      if (!pendingArtPhotoFile) {
        showToast('請先選取一張植物原圖', '⚠️');
        return;
      }
      const photoId = 'art_photo_' + Date.now();
      await saveOriginalPhotoBlob(photoId, pendingArtPhotoFile);

      const newArt = {
        id: 'art_' + Date.now(),
        plantId: document.getElementById('art-plant-select').value,
        title: document.getElementById('art-title-input').value.trim(),
        date: getDateOffsetStr(0),
        caption: document.getElementById('art-caption-input').value.trim(),
        photoId,
        sampleImage: null
      };
      artworks.unshift(newArt);
      persistState(true);
      await renderArtGallery();
      closeModal('modal-art-curate');
      showToast(`已策展藝術作品「${newArt.title}」！`, '🎨');
    }

    async function renderArtGallery() {
      const grid = document.getElementById('art-gallery-grid');
      if (!grid) return;

      const itemsHtml = await Promise.all(artworks.map(async (art) => {
        const plant = plants.find(p => p.id === art.plantId) || { name: '植感收藏', emoji: '🌿' };
        const imgUrl = art.photoId ? await getOriginalPhotoUrl(art.photoId) : art.sampleImage;

        if (artFrameMode === 'polaroid') {
          return `
            <article class="polaroid-frame flex flex-col justify-between space-y-3 fade-in">
              <div onclick="openLightbox('${imgUrl}', '${art.title} — ${plant.name} (${art.date})')" class="cursor-zoom-in overflow-hidden rounded-xl bg-morandi-bg">
                <img src="${imgUrl}" alt="${art.title}" class="w-full h-60 object-cover hover:scale-103 transition duration-500">
              </div>
              <div class="px-1 space-y-1">
                <div class="flex items-center justify-between gap-2">
                  <h3 class="font-serif font-bold text-base text-morandi-text truncate">${art.title}</h3>
                  <button onclick="deleteArtwork('${art.id}')" class="text-xs text-morandi-muted hover:text-morandi-danger">✕</button>
                </div>
                <div class="text-[11px] text-morandi-teal font-semibold">${plant.emoji} ${plant.name} • ${art.date}</div>
                <p class="text-xs text-morandi-muted leading-relaxed">${art.caption || ''}</p>
              </div>
              <button onclick="downloadArtPostcard('${art.id}')" class="w-full py-2 rounded-xl bg-morandi-tealLight text-morandi-tealDark text-xs font-bold hover:bg-morandi-teal hover:text-morandi-card transition">
                💌 匯出植物藝術明信片 (.png)
              </button>
            </article>
          `;
        } else {
          return `
            <article class="bg-morandi-card rounded-3xl overflow-hidden shadow-soft border border-morandi-border/70 flex flex-col justify-between fade-in">
              <div onclick="openLightbox('${imgUrl}', '${art.title} — ${plant.name} (${art.date})')" class="cursor-zoom-in relative">
                <img src="${imgUrl}" alt="${art.title}" class="w-full h-64 object-cover">
                <span class="absolute top-3 left-3 px-2.5 py-1 rounded-full bg-morandi-card/90 text-morandi-text text-[11px] font-bold shadow-2xs">${plant.emoji} ${plant.name}</span>
              </div>
              <div class="p-4 space-y-2">
                <div class="flex items-start justify-between gap-2">
                  <h3 class="font-serif font-bold text-base text-morandi-text">${art.title}</h3>
                  <span class="text-[11px] text-morandi-muted shrink-0">${art.date}</span>
                </div>
                <p class="text-xs text-morandi-muted leading-relaxed">${art.caption || ''}</p>
                <div class="pt-2 flex items-center justify-between">
                  <button onclick="downloadArtPostcard('${art.id}')" class="px-3.5 py-2 rounded-xl bg-morandi-sage text-morandi-card text-xs font-bold hover:opacity-95 transition">
                    💌 匯出藝術明信片
                  </button>
                  <button onclick="deleteArtwork('${art.id}')" class="text-xs text-morandi-muted hover:text-morandi-danger">刪除作品</button>
                </div>
              </div>
            </article>
          `;
        }
      }));

      grid.innerHTML = itemsHtml.join('');
    }

    async function deleteArtwork(id) {
      const target = artworks.find(a => a.id === id);
      if (target && target.photoId) deleteOriginalPhotoBlob(target.photoId);
      artworks = artworks.filter(a => a.id !== id);
      persistState(true);
      await renderArtGallery();
      showToast('已移除藝術照作品', '🗑️');
    }

    // 匯出莫蘭迪風格植物藝術明信片 PNG
    async function downloadArtPostcard(artId) {
      const art = artworks.find(a => a.id === artId);
      if (!art) return;
      const plant = plants.find(p => p.id === art.plantId) || { name: '植感生活館', emoji: '🌿' };
      const imgUrl = art.photoId ? await getOriginalPhotoUrl(art.photoId) : art.sampleImage;

      const img = new Image();
      img.crossOrigin = 'anonymous';
      img.onload = function() {
        const canvas = document.createElement('canvas');
        const w = 1080, h = 1350;
        canvas.width = w;
        canvas.height = h;
        const ctx = canvas.getContext('2d');

        // 莫蘭迪霧白明信片底色
        ctx.fillStyle = '#F4F6F5';
        ctx.fillRect(0, 0, w, h);

        // 畫作主體區域
        const pad = 64;
        const imgBoxW = w - pad * 2;
        const imgBoxH = 820;
        ctx.save();
        ctx.beginPath();
        ctx.roundRect(pad, pad, imgBoxW, imgBoxH, 28);
        ctx.clip();

        // 等比填滿裁切
        const scale = Math.max(imgBoxW / img.width, imgBoxH / img.height);
        const dw = img.width * scale;
        const dh = img.height * scale;
        const dx = pad + (imgBoxW - dw) / 2;
        const dy = pad + (imgBoxH - dh) / 2;
        ctx.drawImage(img, dx, dy, dw, dh);
        ctx.restore();

        // 底部策展文字區
        ctx.fillStyle = '#2B3634';
        ctx.font = 'bold 42px "Noto Sans TC", sans-serif';
        ctx.fillText(art.title, pad, pad + imgBoxH + 74);

        ctx.fillStyle = '#5A7A76';
        ctx.font = '600 26px "Noto Sans TC", sans-serif';
        ctx.fillText(`${plant.emoji} ${plant.name}  •  ${art.date}  •  ${currentLocation.name}`, pad, pad + imgBoxH + 124);

        if (art.caption) {
          ctx.fillStyle = '#687774';
          ctx.font = '24px "Noto Sans TC", sans-serif';
          ctx.fillText(art.caption.slice(0, 34), pad, pad + imgBoxH + 172);
        }

        ctx.fillStyle = '#7A9A73';
        ctx.font = '600 20px Inter, sans-serif';
        ctx.fillText('BOTANICAL ART POSTCARD  |  植感生活館', pad, h - 54);

        const link = document.createElement('a');
        link.download = `植物藝術明信片_${art.title}.png`;
        link.href = canvas.toDataURL('image/png');
        link.click();
        showToast('已匯出植物藝術明信片！', '💌');
      };
      img.src = imgUrl;
    }

    // ==================== 植物 CRUD、日誌與畫面渲染 ====================
    async function renderAllViews() {
      renderTodayUrgentBar();
      await renderPlantsList();
      await renderArtGallery();
      renderSuppliesList();
      await renderTimeline();
      updateBriefingText();
    }

    function renderTodayUrgentBar() {
      const container = document.getElementById('today-tasks-horizontal');
      const due = [];
      plants.forEach(p => {
        const st = calculateSmartPlantStatus(p);
        if (st.needsWater || st.needsFert) due.push({ plant: p, st });
      });
      document.getElementById('banner-water-count').textContent = plants.filter(p => calculateSmartPlantStatus(p).needsWater).length;
      document.getElementById('count-all').textContent = plants.length;

      if (due.length === 0) {
        container.innerHTML = `<div class="w-full bg-morandi-sageLight/60 border border-morandi-sage/30 rounded-2xl px-4 py-3 text-xs text-morandi-tealDark">✨ 太棒了！今日所有植物的水分與養分都很充足</div>`;
        return;
      }

      container.innerHTML = due.map(({ plant, st }) => `
        <div class="shrink-0 w-56 bg-morandi-card rounded-2xl p-3 border border-morandi-border shadow-2xs flex flex-col justify-between gap-2">
          <div onclick="openPlantDetail('${plant.id}')" class="flex items-center gap-2.5 cursor-pointer">
            <span class="text-2xl">${plant.emoji}</span>
            <div class="min-w-0">
              <div class="text-xs font-bold text-morandi-text truncate">${plant.name}</div>
              <div class="text-[11px] text-morandi-teal font-medium">${st.needsWater ? (st.isHydro ? '💧 今日換水' : '💧 今日澆水') : '🌱 今日施肥'}</div>
            </div>
          </div>
          <div class="flex gap-1.5">
            ${st.needsWater ? `<button onclick="quickCareAction('${plant.id}','water')" class="flex-1 py-1.5 rounded-xl bg-morandi-teal text-morandi-card text-[11px] font-bold">完成${st.isHydro ? '換水' : '澆水'}</button>` : ''}
            ${st.needsFert ? `<button onclick="quickCareAction('${plant.id}','fertilize')" class="flex-1 py-1.5 rounded-xl bg-morandi-sage text-morandi-card text-[11px] font-bold">完成施肥</button>` : ''}
          </div>
        </div>
      `).join('');
    }

    async function renderPlantsList() {
      const grid = document.getElementById('plants-grid');
      const tlSec = document.getElementById('all-timeline-section');
      if (currentEnvFilter === 'TIMELINE') {
        grid.classList.add('hidden');
        tlSec.classList.remove('hidden');
        return;
      }
      grid.classList.remove('hidden');
      tlSec.classList.add('hidden');

      const kw = (document.getElementById('plant-search')?.value || '').trim().toLowerCase();
      const list = plants.filter(p => {
        const match = !kw || p.name.toLowerCase().includes(kw) || p.soil.toLowerCase().includes(kw) || p.env.toLowerCase().includes(kw);
        if (!match) return false;
        if (currentEnvFilter === 'OUTDOOR') return p.env.includes('室外');
        if (currentEnvFilter === 'INDOOR') return p.env.includes('室內');
        if (currentEnvFilter === 'HYDRO') return p.env.includes('水耕') || p.category === '水耕植物';
        return true;
      });

      const htmlArr = await Promise.all(list.map(async (plant) => {
        const st = calculateSmartPlantStatus(plant);
        const pLog = logs.find(l => l.plantId === plant.id && l.photoId);
        const url = pLog ? await getOriginalPhotoUrl(pLog.photoId) : null;
        return `
          <div class="bg-morandi-card rounded-3xl p-4 shadow-soft border border-morandi-border/70 flex flex-col justify-between space-y-3 hover:border-morandi-teal/50 transition">
            <div onclick="openPlantDetail('${plant.id}')" class="cursor-pointer space-y-3">
              <div class="flex items-start justify-between gap-2.5">
                <div class="flex items-center gap-3 min-w-0">
                  ${url
                    ? `<img src="${url}" alt="${plant.name}" class="w-14 h-14 rounded-2xl object-cover border border-morandi-border shrink-0">`
                    : `<div class="w-14 h-14 rounded-2xl bg-morandi-tealLight flex items-center justify-center text-2xl shrink-0">${plant.emoji}</div>`
                  }
                  <div class="min-w-0">
                    <h3 class="font-bold text-sm text-morandi-text truncate">${plant.name}</h3>
                    <div class="flex items-center gap-1.5 mt-1 flex-wrap">
                      <span class="text-[11px] px-2 py-0.5 rounded-full bg-morandi-bg text-morandi-muted">${plant.env}</span>
                      ${st.weatherAdjustmentReason ? `<span class="text-[10px] text-morandi-teal font-semibold">${st.weatherAdjustmentReason}</span>` : ''}
                    </div>
                  </div>
                </div>
                <span class="text-[11px] font-bold px-2.5 py-1 rounded-full shrink-0 ${st.needsWater ? 'bg-morandi-yellowLight text-morandi-text border border-morandi-yellow/60' : 'bg-morandi-sageLight text-morandi-sage'}">
                  ${st.needsWater ? '今日給水' : `${st.daysUntilWater}天後`}
                </span>
              </div>

              <div class="space-y-1.5 bg-morandi-bg/70 p-2.5 rounded-2xl">
                <div class="flex justify-between text-[11px]">
                  <span class="text-morandi-muted">💧 ${st.isHydro ? '水質狀態' : '土壤水分'}</span>
                  <span class="font-semibold">${st.needsWater ? '需立即補充' : `剩餘 ${st.daysUntilWater} 天`}</span>
                </div>
                <div class="w-full h-1.5 bg-morandi-border rounded-full overflow-hidden">
                  <div class="h-full rounded-full ${st.needsWater ? 'bg-morandi-yellow' : 'bg-morandi-teal'}" style="width:${Math.max(12, st.waterLevelPercent)}%"></div>
                </div>
                <div class="flex justify-between text-[11px] pt-1">
                  <span class="text-morandi-muted">🌱 肥料週期</span>
                  <span class="font-semibold">${st.needsFert ? '建議施肥' : `剩餘 ${st.daysUntilFert} 天`}</span>
                </div>
                <div class="w-full h-1.5 bg-morandi-border rounded-full overflow-hidden">
                  <div class="h-full rounded-full ${st.needsFert ? 'bg-morandi-yellow' : 'bg-morandi-sage'}" style="width:${Math.max(12, st.fertLevelPercent)}%"></div>
                </div>
              </div>
            </div>

            <div class="grid grid-cols-4 gap-1.5 pt-1 border-t border-morandi-border/50">
              <button onclick="quickCareAction('${plant.id}','water')" class="py-1.5 rounded-xl bg-morandi-tealLight/80 hover:bg-morandi-teal hover:text-morandi-card text-morandi-tealDark text-xs font-semibold transition">💧 ${st.isHydro ? '換水' : '澆水'}</button>
              <button onclick="quickCareAction('${plant.id}','fertilize')" class="py-1.5 rounded-xl bg-morandi-sageLight/80 hover:bg-morandi-sage hover:text-morandi-card text-morandi-sage text-xs font-semibold transition">🌱 施肥</button>
              <button onclick="openLogModal('${plant.id}','photo')" class="py-1.5 rounded-xl bg-morandi-bg hover:bg-morandi-border text-morandi-text text-xs font-semibold transition">📸 原圖</button>
              <button onclick="jumpToDoctorForPlant('${plant.id}')" class="py-1.5 rounded-xl bg-morandi-yellowLight/80 hover:bg-morandi-yellow text-morandi-text text-xs font-semibold transition">🩺 問診</button>
            </div>
          </div>
        `;
      }));
      grid.innerHTML = htmlArr.join('');
    }

    function setEnvFilter(f) {
      currentEnvFilter = f;
      document.querySelectorAll('.filter-pill').forEach(btn => {
        btn.className = btn.dataset.filter === f
          ? 'filter-pill px-3.5 py-1.5 rounded-full text-xs font-semibold bg-morandi-teal text-morandi-card transition shrink-0'
          : 'filter-pill px-3.5 py-1.5 rounded-full text-xs font-medium bg-morandi-card text-morandi-muted border border-morandi-border transition shrink-0';
      });
      renderPlantsList();
    }

    async function openPlantDetail(plantId) {
      const plant = plants.find(p => p.id === plantId);
      if (!plant) return;
      document.getElementById('detail-emoji').textContent = plant.emoji;
      document.getElementById('detail-name').textContent = plant.name;
      document.getElementById('detail-category').textContent = plant.category;
      document.getElementById('detail-env').textContent = `${plant.env} • ${plant.soil}`;

      const matched = matchSuppliesForPlant(plant);
      document.getElementById('advisor-inventory-match').innerHTML = `
        <div>🌱 <strong>推薦肥料：</strong>${matched.matchedFert ? `【${matched.matchedFert.name}】— ${matched.matchedFert.note}` : '尚未登記肥料'}</div>
        <div>🪴 <strong>推薦介質：</strong>${matched.matchedSoil ? `【${matched.matchedSoil.name}】— ${matched.matchedSoil.note}` : '無需土壤'}</div>
        <div>🛡️ <strong>防蟲建議：</strong>${matched.matchedPest ? `【${matched.matchedPest.name}】— ${matched.matchedPest.note}` : '尚未登記防蟲劑'}</div>
      `;

      const st = calculateSmartPlantStatus(plant);
      document.getElementById('advisor-watering').textContent = st.isHydro
        ? `每 ${plant.waterDays} 天更換潔淨水。`
        : `結合當地 ${weatherState.temp}°C 與降雨 ${weatherState.rainProb}%，建議每 ${st.adjustedWaterDays} 天澆透一次。`;
      document.getElementById('advisor-fertilizer').textContent = `每 ${plant.fertDays} 天補肥一次；${plant.notes || '保持通風與合適光線。'}`;

      document.getElementById('detail-btn-water').onclick = () => { quickCareAction(plant.id, 'water'); openPlantDetail(plant.id); };
      document.getElementById('detail-btn-fert').onclick = () => { quickCareAction(plant.id, 'fertilize'); openPlantDetail(plant.id); };
      document.getElementById('detail-btn-photo').onclick = () => { closeModal('modal-plant-detail'); openLogModal(plant.id, 'photo'); };
      document.getElementById('detail-btn-doctor').onclick = () => { closeModal('modal-plant-detail'); jumpToDoctorForPlant(plant.id); };
      document.getElementById('detail-btn-edit').onclick = () => { closeModal('modal-plant-detail'); openPlantFormModal(plant.id); };
      document.getElementById('detail-btn-delete').onclick = () => deletePlant(plant.id);

      const pLogs = logs.filter(l => l.plantId === plant.id);
      const listEl = document.getElementById('detail-logs-list');
      if (pLogs.length === 0) {
        listEl.innerHTML = `<p class="text-xs text-morandi-muted">尚無紀錄</p>`;
      } else {
        const items = await Promise.all(pLogs.map(async (l) => {
          const url = l.photoId ? await getOriginalPhotoUrl(l.photoId) : null;
          return `
            <div class="p-2.5 rounded-xl bg-morandi-bg flex items-center gap-3 text-xs">
              ${url ? `<img src="${url}" onclick="openLightbox('${url}','${plant.name} (${l.date})')" class="w-12 h-12 rounded-lg object-cover cursor-zoom-in shrink-0">` : `<span class="text-base">📝</span>`}
              <div class="flex-1 min-w-0">
                <div class="flex justify-between font-bold"><span>${l.type}</span><span class="text-morandi-muted font-normal">${l.date}</span></div>
                <p class="text-morandi-muted truncate">${l.note}</p>
              </div>
            </div>
          `;
        }));
        listEl.innerHTML = items.join('');
      }
      openModal('modal-plant-detail');
    }

    function quickCareAction(plantId, type) {
      const plant = plants.find(p => p.id === plantId);
      if (!plant) return;
      const today = getDateOffsetStr(0);
      if (type === 'water') plant.lastWatered = today;
      if (type === 'fertilize') plant.lastFertilized = today;
      logs.unshift({ id: 'log_' + Date.now(), plantId, type, date: today, note: type === 'water' ? '完成澆水/換水' : '完成施肥', photoId: null });
      persistState(true);
      renderAllViews();
      showToast(`已記錄「${plant.name}」${type === 'water' ? '澆水/換水' : '施肥'}！`, '💧');
    }

    function openLogModal(plantId = null, defaultType = 'photo') {
      populatePlantSelects();
      if (plantId) document.getElementById('log-plant-select').value = plantId;
      document.querySelectorAll('input[name="log-type"]').forEach(r => { r.checked = (r.value === defaultType); });
      document.getElementById('log-note-input').value = '';
      document.getElementById('log-photo-input').value = '';
      pendingLogPhotoFile = null;
      document.getElementById('log-photo-preview-img').classList.add('hidden');
      document.getElementById('log-photo-placeholder').classList.remove('hidden');
      openModal('modal-log-form');
    }

    function handleLogPhotoSelect(e) {
      const file = e.target.files[0];
      if (!file) return;
      pendingLogPhotoFile = file;
      const img = document.getElementById('log-photo-preview-img');
      img.src = URL.createObjectURL(file);
      img.classList.remove('hidden');
      document.getElementById('log-photo-placeholder').classList.add('hidden');
    }

    async function handleSaveLog(e) {
      e.preventDefault();
      const plantId = document.getElementById('log-plant-select').value;
      const type = document.querySelector('input[name="log-type"]:checked').value;
      const note = document.getElementById('log-note-input').value.trim();
      const today = getDateOffsetStr(0);

      let photoId = null;
      if (pendingLogPhotoFile) {
        photoId = 'photo_' + Date.now();
        await saveOriginalPhotoBlob(photoId, pendingLogPhotoFile);
      }

      const plant = plants.find(p => p.id === plantId);
      if (plant) {
        if (type === 'water') plant.lastWatered = today;
        if (type === 'fertilize') plant.lastFertilized = today;
      }

      logs.unshift({ id: 'log_' + Date.now(), plantId, type, date: today, note: note || '日常紀錄', photoId });
      persistState(true);
      await renderAllViews();
      closeModal('modal-log-form');
      showToast('已儲存無損原圖紀錄！', '📸');
    }

    async function renderTimeline() {
      const container = document.getElementById('timeline-container');
      if (!container) return;
      const items = await Promise.all(logs.map(async (l) => {
        const p = plants.find(x => x.id === l.plantId) || { name: '植物', emoji: '🌿' };
        const url = l.photoId ? await getOriginalPhotoUrl(l.photoId) : null;
        return `
          <div class="bg-morandi-card rounded-3xl p-4 shadow-soft border border-morandi-border/70 space-y-2">
            <div class="flex justify-between items-center text-xs">
              <span class="font-bold">${p.emoji} ${p.name} • ${l.type}</span>
              <span class="text-morandi-muted">${l.date}</span>
            </div>
            ${url ? `<img src="${url}" onclick="openLightbox('${url}','${p.name} (${l.date})')" class="w-full max-h-72 object-cover rounded-2xl cursor-zoom-in">` : ''}
            <p class="text-xs text-morandi-text">${l.note}</p>
          </div>
        `;
      }));
      container.innerHTML = items.join('');
    }

    function openPlantFormModal(plantId = null) {
      document.getElementById('plant-form').reset();
      document.getElementById('form-plant-id').value = '';
      if (plantId) {
        const p = plants.find(x => x.id === plantId);
        if (p) {
          document.getElementById('plant-form-title').textContent = '✏️ 編輯植物';
          document.getElementById('form-plant-id').value = p.id;
          document.getElementById('form-plant-emoji').value = p.emoji;
          document.getElementById('form-plant-name').value = p.name;
          document.getElementById('form-plant-category').value = p.category;
          document.getElementById('form-plant-env').value = p.env;
          document.getElementById('form-plant-soil').value = p.soil;
          document.getElementById('form-plant-water-days').value = p.waterDays;
          document.getElementById('form-plant-fert-days').value = p.fertDays;
          document.getElementById('form-plant-notes').value = p.notes || '';
        }
      } else {
        document.getElementById('plant-form-title').textContent = '🌿 新增植物';
        autoFillDefaultsByCategory();
      }
      openModal('modal-plant-form');
    }

    function autoFillDefaultsByCategory() {
      const cat = document.getElementById('form-plant-category').value;
      const map = {
        '香草植物': ['室外全日照', '泥炭土＋珍珠石 (6:4)', 3, 21],
        '室內觀葉': ['室內明亮散射光', '泥炭土＋樹皮＋珍珠石', 5, 30],
        '多肉植物': ['室外全日照', '高排水顆粒土', 8, 30],
        '開花植物': ['室外全日照', '肥沃疏鬆培養土', 3, 14],
        '水耕植物': ['水耕容器', '純水培', 5, 21]
      };
      const cfg = map[cat] || map['室內觀葉'];
      document.getElementById('form-plant-env').value = cfg[0];
      document.getElementById('form-plant-soil').value = cfg[1];
      document.getElementById('form-plant-water-days').value = cfg[2];
      document.getElementById('form-plant-fert-days').value = cfg[3];
    }

    async function handleSavePlant(e) {
      e.preventDefault();
      const id = document.getElementById('form-plant-id').value;
      const data = {
        emoji: document.getElementById('form-plant-emoji').value,
        name: document.getElementById('form-plant-name').value.trim(),
        category: document.getElementById('form-plant-category').value,
        env: document.getElementById('form-plant-env').value,
        soil: document.getElementById('form-plant-soil').value.trim() || '一般培養土',
        waterDays: parseInt(document.getElementById('form-plant-water-days').value, 10) || 3,
        fertDays: parseInt(document.getElementById('form-plant-fert-days').value, 10) || 21,
        notes: document.getElementById('form-plant-notes').value.trim()
      };
      if (id) {
        const idx = plants.findIndex(p => p.id === id);
        if (idx !== -1) plants[idx] = { ...plants[idx], ...data };
      } else {
        plants.unshift({ id: 'p_' + Date.now(), ...data, lastWatered: getDateOffsetStr(0), lastFertilized: getDateOffsetStr(0) });
      }
      persistState(true);
      populatePlantSelects();
      await renderAllViews();
      closeModal('modal-plant-form');
      showToast(`已儲存「${data.name}」`, '🌿');
    }

    async function deletePlant(plantId) {
      logs.filter(l => l.plantId === plantId && l.photoId).forEach(l => deleteOriginalPhotoBlob(l.photoId));
      plants = plants.filter(p => p.id !== plantId);
      logs = logs.filter(l => l.plantId !== plantId);
      persistState(true);
      populatePlantSelects();
      closeModal('modal-plant-detail');
      await renderAllViews();
      showToast('已刪除植物', '🗑️');
    }

    // ==================== 7. 早晨語音播報與定位 ====================
    function generateMorningBriefingScript() {
      const waterNames = plants.filter(p => calculateSmartPlantStatus(p).needsWater).map(p => p.name);
      const fertNames = plants.filter(p => calculateSmartPlantStatus(p).needsFert).map(p => p.name);
      let s = `早安！今天${currentLocation.name}天氣${weatherState.desc}，氣溫 ${weatherState.temp} 度，降雨機率 ${weatherState.rainProb}%。`;
      s += waterNames.length > 0
        ? `\n今日需澆水或換水的植物有 ${waterNames.length} 盆：${waterNames.join('、')}。`
        : `\n今日所有植物水分充足，暫不需澆水。`;
      if (fertNames.length > 0) s += `\n提醒施肥：${fertNames.join('、')}。`;
      return s;
    }

    function updateBriefingText() {
      const txt = generateMorningBriefingScript();
      const p1 = document.getElementById('shortcut-preview-script');
      const p2 = document.getElementById('modal-briefing-text');
      if (p1) p1.textContent = txt;
      if (p2) p2.textContent = txt;
    }

    function openBriefingModal(autoSpeak = false) {
      const d = new Date();
      document.getElementById('briefing-date-str').textContent = `${d.getFullYear()}年${d.getMonth()+1}月${d.getDate()}日 • ${currentLocation.name}`;
      updateBriefingText();
      const due = plants.filter(p => calculateSmartPlantStatus(p).needsWater);
      document.getElementById('briefing-quick-water-list').innerHTML = due.length > 0
        ? due.map(p => `<div class="flex justify-between items-center bg-morandi-bg px-3 py-2 rounded-xl text-xs"><span class="font-bold">${p.emoji} ${p.name}</span><button onclick="quickCareAction('${p.id}','water');openBriefingModal(false);" class="px-2.5 py-1 rounded-lg bg-morandi-teal text-morandi-card font-semibold">完成給水</button></div>`).join('')
        : `<div class="text-center text-xs text-morandi-sage py-1">✨ 今日無澆水任務</div>`;
      openModal('modal-briefing');
      if (autoSpeak) speakMorningBriefing();
    }

    function closeBriefingModal() { stopSpeaking(); closeModal('modal-briefing'); }

    function speakMorningBriefing() {
      if (!('speechSynthesis' in window)) { showToast('瀏覽器不支援語音播報', '⚠️'); return; }
      window.speechSynthesis.cancel();
      const u = new SpeechSynthesisUtterance(generateMorningBriefingScript().replace(/\n/g, ' '));
      u.lang = 'zh-TW';
      const w1 = document.getElementById('speech-wave-indicator');
      const w2 = document.getElementById('modal-speech-wave');
      u.onstart = () => { w1?.classList.remove('hidden'); w2?.classList.remove('hidden'); };
      u.onend = () => { w1?.classList.add('hidden'); w2?.classList.add('hidden'); };
      window.speechSynthesis.speak(u);
    }

    function stopSpeaking() {
      if ('speechSynthesis' in window) window.speechSynthesis.cancel();
      document.getElementById('speech-wave-indicator')?.classList.add('hidden');
      document.getElementById('modal-speech-wave')?.classList.add('hidden');
    }

    function setupBriefingUrlInput() {
      const inp = document.getElementById('briefing-url-input');
      if (inp) inp.value = `${window.location.href.split('?')[0]}?briefing=1`;
    }

    function copyTextFallback(text, msg) {
      const ta = document.createElement('textarea');
      ta.value = text; ta.style.position = 'fixed'; ta.style.opacity = '0';
      document.body.appendChild(ta); ta.select();
      try { document.execCommand('copy'); showToast(msg, '📋'); } catch (e) { showToast('複製失敗', '⚠️'); }
      document.body.removeChild(ta);
    }

    function copyBriefingText() { copyTextFallback(generateMorningBriefingScript(), '已複製今日播報文字！'); }
    function copyBriefingUrl() { copyTextFallback(document.getElementById('briefing-url-input').value, '已複製捷徑網址！'); }

    function openLocationModal() { openModal('modal-location'); }
    function updateLocationUI() { document.getElementById('header-location-name').textContent = currentLocation.name; }

    async function selectPresetLocation(name, lat, lon) {
      currentLocation = { name, lat, lon };
      localStorage.setItem(STORAGE_KEY_LOC, JSON.stringify(currentLocation));
      updateLocationUI();
      closeModal('modal-location');
      await fetchRealTimeWeather();
      await renderAllViews();
      showToast(`已切換至 ${name}`, '📍');
    }

    function detectUserLocation() {
      if (!navigator.geolocation) { showToast('不支援 GPS 定位', '⚠️'); return; }
      navigator.geolocation.getCurrentPosition(async (pos) => {
        currentLocation = { name: '目前所在地 (GPS)', lat: Number(pos.coords.latitude.toFixed(4)), lon: Number(pos.coords.longitude.toFixed(4)) };
        localStorage.setItem(STORAGE_KEY_LOC, JSON.stringify(currentLocation));
        updateLocationUI();
        closeModal('modal-location');
        await fetchRealTimeWeather();
        await renderAllViews();
        showToast('已更新為目前位置天氣', '🎯');
      }, () => showToast('無法取得定位權限', '⚠️'));
    }

    // ==================== 分頁、燈箱與 Toast ====================
    function switchTab(tab) {
      ['plants', 'gallery', 'carehub', 'backup'].forEach(t => {
        document.getElementById(`tab-${t}`).classList.add('hidden');
        const nb = document.getElementById(`nav-${t}`);
        nb.className = 'nav-btn flex flex-col items-center justify-center py-1.5 rounded-full text-morandi-muted hover:text-morandi-teal transition';
      });
      document.getElementById(`tab-${tab}`).classList.remove('hidden');
      document.getElementById(`nav-${tab}`).className = 'nav-btn flex flex-col items-center justify-center py-1.5 rounded-full bg-morandi-tealLight text-morandi-tealDark font-bold transition';
      if (tab === 'backup') { updateBriefingText(); updateGDriveUI(); }
      if (tab === 'carehub') { populatePlantSelects(); renderSuppliesList(); }
      if (tab === 'gallery') { renderArtGallery(); }
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function switchCareSubTab(sub) {
      const isSup = sub === 'supplies';
      document.getElementById('subtab-supplies').classList.toggle('hidden', !isSup);
      document.getElementById('subtab-doctor').classList.toggle('hidden', isSup);
      document.getElementById('subtab-btn-supplies').className = isSup
        ? 'flex-1 py-2 rounded-xl bg-morandi-teal text-morandi-card text-xs font-bold transition'
        : 'flex-1 py-2 rounded-xl text-morandi-muted text-xs font-bold hover:text-morandi-text transition';
      document.getElementById('subtab-btn-doctor').className = !isSup
        ? 'flex-1 py-2 rounded-xl bg-morandi-teal text-morandi-card text-xs font-bold transition'
        : 'flex-1 py-2 rounded-xl text-morandi-muted text-xs font-bold hover:text-morandi-text transition';
    }

    function openLightbox(url, caption) {
      document.getElementById('lightbox-img').src = url;
      document.getElementById('lightbox-caption').textContent = caption || '';
      openModal('modal-lightbox');
    }
    function closeLightbox() { closeModal('modal-lightbox'); }

    function openModal(id) { document.getElementById(id).classList.remove('hidden'); }
    function closeModal(id) { document.getElementById(id).classList.add('hidden'); }

    let toastTimer = null;
    function showToast(msg, icon = '✅') {
      const el = document.getElementById('toast-notification');
      document.getElementById('toast-message').textContent = msg;
      document.getElementById('toast-icon').textContent = icon;
      el.classList.remove('hidden');
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(() => el.classList.add('hidden'), 2800);
    }
  </script>
</body>
</html>
