<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>WORD BOOK - พจนานุกรมคำศัพท์เทคนิค (จีน - อังกฤษ - ไทย)</title>
  
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  
  <!-- Google Fonts: Cute Rounded Headers + Clean Multilingual Body (Thai, English, Chinese, Japanese) -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@600;700&family=Noto+Sans+JP:wght@400;500;700&family=Noto+Sans+SC:wght@400;500;700&family=Nunito:wght@600;700;800&family=Sarabun:wght@400;500;600;700&display=swap" rel="stylesheet">

  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>

  <style>
    :root {
      --font-header: 'Fredoka', 'Nunito', sans-serif;
      --font-body: 'Sarabun', 'Noto Sans SC', 'Noto Sans JP', sans-serif;
      --theme-header-bg: #F38B76;
      --theme-header-text: #FFFFFF;
      --theme-grid-line: #E6D7EE;
      --theme-paper-bg: #FAF6FD;
      --theme-accent: #E06D58;
      --theme-soft: #FCECE8;
    }

    body {
      font-family: var(--font-body);
      background-color: #EFECE6;
      background-image: radial-gradient(#D5D0C5 1px, transparent 1px);
      background-size: 20px 20px;
      color: #374151;
    }

    .font-wordbook {
      font-family: var(--font-header);
    }

    /* Sticker Text Effect matching the "WORD BOOK" title in reference image */
    .wordbook-sticker {
      font-family: 'Fredoka', cursive, sans-serif;
      color: #8BA8E8;
      -webkit-text-stroke: 2px #1E293B;
      text-shadow: 3px 3px 0px #1E293B;
      letter-spacing: 0.04em;
    }

    /* Notebook Paper & Grid Lines */
    .notebook-sheet {
      background-color: var(--theme-paper-bg);
      box-shadow: 0 12px 30px -6px rgba(30, 41, 59, 0.12), 0 4px 10px -2px rgba(30, 41, 59, 0.05);
      border: 2px solid #E5E7EB;
      transition: background-color 0.3s ease;
    }

    .notebook-header-banner {
      background-color: var(--theme-header-bg);
      color: var(--theme-header-text);
      transition: background-color 0.3s ease, color 0.3s ease;
    }

    .notebook-table th,
    .notebook-table td {
      border-bottom: 1.5px solid var(--theme-grid-line);
      border-right: 1.5px solid var(--theme-grid-line);
      transition: border-color 0.3s ease;
    }

    .notebook-table th:last-child,
    .notebook-table td:last-child {
      border-right: none;
    }

    /* Double vertical margin line like Japanese/Korean stationery wordbooks */
    .double-divider-right {
      border-right: 3px double var(--theme-grid-line) !important;
    }

    /* Chinese Typography Enhancement */
    .font-chinese {
      font-family: 'Noto Sans SC', 'Sarabun', sans-serif;
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: rgba(0,0,0,0.03);
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb {
      background: rgba(148, 163, 184, 0.5);
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: rgba(100, 116, 139, 0.7);
    }

    /* Print Styles */
    @media print {
      body {
        background: #FFFFFF !important;
      }
      .no-print {
        display: none !important;
      }
      .notebook-sheet, .summary-card-box {
        box-shadow: none !important;
        break-inside: avoid;
      }
    }
  </style>
</head>
<body class="min-h-screen pb-16">

  <!-- Toast Notification Container -->
  <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

  <!-- Top Header Banner (Styled after the reference image) -->
  <header class="max-w-6xl mx-auto pt-5 pb-3 px-4 sm:px-6 no-print">
    <div class="flex flex-col md:flex-row items-center justify-between gap-4">
      
      <!-- Left: Cute "WORD BOOK" Sticker Logo -->
      <div class="flex items-center gap-3 select-none">
        <div class="relative transform -rotate-3 hover:rotate-0 transition-transform duration-200">
          <div class="text-3xl sm:text-4xl font-extrabold leading-none wordbook-sticker">
            WORD<br/>
            <span class="ml-3">Book</span>
          </div>
        </div>
        <div class="h-10 w-0.5 bg-slate-300 rounded-full hidden sm:block"></div>
        <div class="text-xs sm:text-sm text-slate-600">
          <div class="flex flex-wrap items-center gap-2">
            <p class="font-bold text-slate-800">พจนานุกรมคำศัพท์เทคนิค (จีน • อังกฤษ • ไทย)</p>
            <span id="sync-status-badge" class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-[11px] font-bold bg-emerald-100 text-emerald-800 border border-emerald-200/80 shadow-2xs">
              <span class="w-2 h-2 rounded-full bg-emerald-500"></span>
              <span>พร้อมใช้งาน (บันทึกในเครื่อง)</span>
            </span>
          </div>
          <p class="text-slate-500">ภาษาจีน • พินอิน • ภาษาอังกฤษ • ภาษาไทย • คำอธิบาย</p>
        </div>
      </div>

      <!-- Center/Right: Mode Indicator & Editor Unlock / Actions -->
      <div class="flex flex-wrap items-center justify-center gap-2 sm:gap-2.5">
        <div class="bg-[#D96342] text-white px-4 py-1.5 rounded-full shadow-sm border-2 border-[#C25233] text-center hidden xl:block">
          <div class="text-[9px] tracking-widest uppercase font-bold opacity-90">TECHNICAL GLOSSARY</div>
          <div class="text-[11px] font-semibold tracking-wider">中文 • PINYIN • EN • ไทย</div>
        </div>

        <!-- Viewer Mode: Unlock Button -->
        <button id="unlock-editor-btn" onclick="openUnlockModal()" class="flex items-center gap-1.5 bg-slate-800 hover:bg-slate-700 text-white px-4 py-2 rounded-xl text-sm font-bold shadow-sm transition active:scale-95">
          <i data-lucide="lock" class="w-4 h-4 text-amber-400"></i>
          <span>ปลดล็อกโหมดแก้ไข (Editor)</span>
        </button>

        <!-- Editor Mode Controls (Hidden in Viewer Mode) -->
        <div id="editor-header-actions" class="hidden flex-wrap items-center gap-2">
          <button onclick="openImportModal()" class="flex items-center gap-1.5 bg-white hover:bg-amber-50 text-slate-800 border-2 border-slate-200 hover:border-amber-400 px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold shadow-sm transition active:scale-95">
            <i data-lucide="file-up" class="w-4 h-4 text-amber-600"></i>
            <span>นำเข้า / กู้คืนไฟล์</span>
          </button>

          <button onclick="openExportModal()" class="flex items-center gap-1.5 bg-white hover:bg-emerald-50 text-slate-800 border-2 border-slate-200 hover:border-emerald-400 px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold shadow-sm transition active:scale-95">
            <i data-lucide="download" class="w-4 h-4 text-emerald-600"></i>
            <span>สำรองข้อมูล (.JSON / .CSV)</span>
          </button>

          <button onclick="openSnapshotModal()" class="flex items-center gap-1.5 bg-white hover:bg-indigo-50 text-slate-800 border-2 border-slate-200 hover:border-indigo-400 px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold shadow-sm transition active:scale-95" title="กู้คืนข้อมูลย้อนหลัง (Auto-Snapshot 3 รอบล่าสุด)">
            <i data-lucide="history" class="w-4 h-4 text-indigo-600"></i>
            <span class="hidden sm:inline">กู้คืนย้อนหลัง</span>
          </button>

          <button onclick="openChangePasswordModal()" class="flex items-center gap-1 bg-white hover:bg-slate-100 text-slate-700 border-2 border-slate-200 px-2.5 py-2 rounded-xl text-xs sm:text-sm font-semibold shadow-sm transition" title="เปลี่ยนรหัสผ่าน Editor">
            <i data-lucide="key-round" class="w-4 h-4 text-slate-600"></i>
          </button>

          <button onclick="lockEditorMode()" class="flex items-center gap-1.5 bg-amber-500 hover:bg-amber-600 text-white px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold shadow-sm transition active:scale-95" title="ล็อกกลับเป็นโหมดอ่านอย่างเดียว">
            <i data-lucide="lock-open" class="w-4 h-4"></i>
            <span>โหมดแก้ไข (คลิกเพื่อล็อก)</span>
          </button>
        </div>
      </div>
    </div>
  </header>

  <!-- Main Workspace -->
  <main class="max-w-7xl mx-auto px-3 sm:px-6">

    <!-- Primary View Mode Switcher & Category Tabs Bar -->
    <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-2.5 mb-3 no-print">
      
      <!-- Left: Main View Mode Switcher (Notebook View vs Summary View) -->
      <div class="inline-flex items-center bg-white/90 p-1 rounded-2xl border-2 border-slate-200/90 shadow-2xs self-start">
        <button id="view-btn-notebook" onclick="switchMainView('notebook')"
          class="flex items-center gap-1.5 px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-bold transition bg-slate-800 text-white shadow-2xs">
          <i data-lucide="book-open" class="w-4 h-4"></i>
          <span>สมุดรายหมวด (Notebook)</span>
        </button>
        <button id="view-btn-summary" onclick="switchMainView('summary')"
          class="flex items-center gap-1.5 px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-bold transition text-slate-600 hover:text-slate-900">
          <i data-lucide="layout-grid" class="w-4 h-4 text-amber-600"></i>
          <span>หน้ารวม Summary</span>
        </button>
      </div>

      <!-- Right: Category Tabs (Shown in Notebook View) -->
      <div id="category-bar-wrapper" class="flex items-center justify-between gap-2 overflow-x-auto pb-1 flex-1 lg:justify-end">
        <div class="flex items-center gap-2 flex-nowrap" id="category-tabs-container">
          <!-- Category tabs injected dynamically -->
        </div>

        <button id="add-category-btn" onclick="openCategoryModal()" class="hidden flex-shrink-0 items-center gap-1 bg-slate-800 hover:bg-slate-700 text-white px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold shadow-sm transition active:scale-95">
          <i data-lucide="folder-plus" class="w-4 h-4"></i>
          <span>+ เพิ่มหมวดหมู่</span>
        </button>
      </div>
    </div>

    <!-- ==================== VIEW 1: NOTEBOOK GRID VIEW ==================== -->
    <div id="notebook-sheet" class="notebook-sheet rounded-2xl overflow-hidden transition-all">

      <!-- Cute Stationery Top Bar with Mascot Stickers & Sheet Info -->
      <div id="notebook-banner" class="notebook-header-banner px-4 py-2.5 flex flex-wrap items-center justify-between gap-2">
        <div class="flex items-center gap-2.5">
          <span class="bg-white/25 backdrop-blur-xs px-3 py-1 rounded-full text-xs sm:text-sm font-bold flex items-center gap-1.5 shadow-2xs">
            <span id="current-cat-icon">🏭</span>
            <span id="current-cat-title">คำศัพท์เทคนิคทั้งหมด (All Terms)</span>
          </span>
          <span id="word-count-badge" class="text-xs font-semibold bg-black/15 px-2.5 py-0.5 rounded-full">
            0 คำ
          </span>
          <span id="role-banner-badge" class="text-[11px] font-bold bg-white/90 text-slate-800 px-2.5 py-0.5 rounded-full flex items-center gap-1">
            <span>👁️ โหมดอ่านอย่างเดียว (Viewer)</span>
          </span>
        </div>

        <!-- Theme Color Picker for Current Category + Category Edit (Editor Only) -->
        <div id="editor-banner-tools" class="hidden items-center gap-2 no-print">
          <div class="flex items-center gap-1 bg-white/20 px-2 py-1 rounded-full" title="เปลี่ยนสีกระดาษสมุดของหมวดนี้">
            <span class="text-[11px] font-semibold mr-1 hidden sm:inline">สีสมุด:</span>
            <div id="theme-swatches" class="flex items-center gap-1"></div>
          </div>

          <button id="edit-cat-btn" onclick="openEditCurrentCategory()" class="hidden bg-white/25 hover:bg-white/40 px-2.5 py-1 rounded-lg text-xs font-bold flex items-center gap-1 transition" title="เปลี่ยนชื่อ / สี / ลบหมวดหมู่นี้">
            <i data-lucide="settings-2" class="w-3.5 h-3.5"></i>
            <span class="hidden sm:inline">จัดการหมวดนี้</span>
          </button>
        </div>
      </div>

      <!-- Control Toolbar: Search Bar (Always visible) + Quick Add Form (Editor Only) -->
      <div class="bg-white/85 backdrop-blur-xs border-b border-slate-200/80 p-3 sm:p-4 space-y-3 no-print">
        
        <!-- Quick Add Bar (Editor Mode Only - 5 Fields + Category + Button) -->
        <form id="quick-add-form" onsubmit="handleQuickAdd(event)" class="hidden grid-cols-1 sm:grid-cols-12 gap-2 items-center pb-3 border-b border-slate-200/70">
          <div class="sm:col-span-2">
            <input type="text" id="input-chinese" required placeholder="ภาษาจีน (中文) *"
              class="w-full px-3 py-2 bg-white border border-slate-300 rounded-xl text-sm font-chinese focus:outline-none focus:ring-2 focus:ring-amber-400 font-bold text-slate-800" />
          </div>
          <div class="sm:col-span-2">
            <input type="text" id="input-pinyin" placeholder="พินอิน (Pinyin)"
              class="w-full px-3 py-2 bg-white border border-slate-300 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-amber-400 text-slate-700" />
          </div>
          <div class="sm:col-span-2">
            <input type="text" id="input-english" placeholder="ภาษาอังกฤษ (English)"
              class="w-full px-3 py-2 bg-white border border-slate-300 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-amber-400 font-semibold text-blue-900" />
          </div>
          <div class="sm:col-span-2">
            <input type="text" id="input-thai" required placeholder="ความหมายภาษาไทย *"
              class="w-full px-3 py-2 bg-white border border-slate-300 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-amber-400 font-semibold text-slate-800" />
          </div>
          <div class="sm:col-span-2">
            <select id="input-category" aria-label="เลือกหมวดหมู่"
              class="w-full px-2.5 py-2 bg-white border border-slate-300 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-amber-400 text-slate-700">
            </select>
          </div>
          <div class="sm:col-span-2 flex gap-1.5">
            <input type="text" id="input-desc" placeholder="คำอธิบายเพิ่มเติม"
              class="w-full px-2.5 py-2 bg-white border border-slate-300 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-amber-400 text-slate-700" />
            <button type="submit" class="flex-shrink-0 bg-slate-800 hover:bg-slate-700 text-white px-3 py-2 rounded-xl text-sm font-bold shadow-xs transition active:scale-95 flex items-center gap-1" title="เพิ่มคำศัพท์">
              <i data-lucide="plus" class="w-4 h-4"></i>
            </button>
          </div>
        </form>

        <!-- Search & Dictionary Helper Controls (Visible for Everyone) -->
        <div class="flex flex-col sm:flex-row items-stretch sm:items-center justify-between gap-2.5">
          
          <!-- Smart Dictionary Search Box -->
          <div class="relative flex-1 max-w-xl">
            <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
            <input type="text" id="search-input" oninput="renderActiveView()" placeholder="ค้นหาพจนานุกรม: พิมพ์ภาษาจีน, พินอิน, อังกฤษ, ไทย หรือคำอธิบาย..."
              class="w-full pl-10 pr-9 py-2 bg-slate-50 border border-slate-200 rounded-xl text-sm focus:bg-white focus:outline-none focus:ring-2 focus:ring-amber-400" />
            <button id="clear-search-btn" onclick="clearSearch()" class="hidden absolute right-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-600">
              <i data-lucide="x" class="w-4 h-4"></i>
            </button>
          </div>

          <!-- Right Controls: Reader Helper Tip & Editor Bulk Move -->
          <div class="flex flex-wrap items-center gap-2 text-xs">
            <span class="text-slate-500 bg-slate-100/80 px-3 py-1.5 rounded-xl flex items-center gap-1.5">
              <i data-lucide="volume-2" class="w-3.5 h-3.5 text-amber-600"></i>
              <span>กดปุ่มลำโพงเพื่อฟังเสียงอ่านจีน / อังกฤษ</span>
            </span>

            <!-- Bulk Move / Select Toggle (Editor Only) -->
            <button onclick="toggleBulkSelectMode()" id="bulk-select-btn" class="hidden items-center gap-1.5 px-3 py-1.5 rounded-xl border border-slate-200 bg-white hover:bg-amber-50 text-slate-700 font-semibold transition" title="เลือกหลายคำเพื่อย้ายหมวดหมู่พร้อมกัน">
              <i data-lucide="check-square" class="w-3.5 h-3.5 text-amber-600"></i>
              <span>จัดหมวดหมู่ทีละหลายคำ</span>
            </button>
          </div>
        </div>

        <!-- Bulk Action Bar (Visible when Bulk Select Mode is active in Editor Mode) -->
        <!-- Bulk Action Bar (Visible when Bulk Select Mode is active in Editor Mode) -->
        <div id="bulk-action-bar" class="hidden bg-amber-50 border border-amber-200 rounded-xl px-3 py-2 flex flex-wrap items-center justify-between gap-2 text-xs">
          <div class="flex items-center gap-2">
            <input type="checkbox" id="select-all-checkbox" onchange="toggleSelectAllVisible(this.checked)" class="w-4 h-4 rounded text-amber-600 focus:ring-amber-500">
            <span class="font-bold text-amber-900">เลือกแล้ว <span id="selected-count">0</span> คำ</span>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <span class="text-amber-800">ย้ายไปหมวด:</span>
            <select id="bulk-target-category" class="px-2.5 py-1 bg-white border border-amber-300 rounded-lg font-semibold text-slate-700"></select>
            <button onclick="bulkMoveSelected()" class="bg-amber-600 hover:bg-amber-700 text-white px-3 py-1 rounded-lg font-bold transition">ย้ายหมวดหมู่</button>
            <button onclick="bulkDeleteSelected()" class="bg-rose-500 hover:bg-rose-600 text-white px-3 py-1 rounded-lg font-bold transition">ลบที่เลือก</button>
            <button onclick="toggleBulkSelectMode()" class="text-slate-500 hover:text-slate-800 px-2 py-1 font-semibold">ยกเลิก</button>
          </div>
        </div>
      </div>

      <!-- Dictionary Grid Table (6 Columns: NO. | 中文 | Pinyin | English | ภาษาไทย | คำอธิบายเพิ่มเติม) -->
      <div class="overflow-x-auto">
        <table class="w-full border-collapse notebook-table text-left">
          <thead>
            <tr class="notebook-header-banner text-[11px] sm:text-xs tracking-wider font-extrabold select-none">
              <th id="th-bulk" class="hidden py-2 px-2 text-center w-9 bg-black/10">✓</th>
              <th class="py-2.5 px-2 text-center w-11 sm:w-12 double-divider-right">
                <span>NO.</span>
              </th>
              <th class="py-2.5 px-3 w-[17%] min-w-[145px] double-divider-right">
                <div class="flex items-center gap-1.5">
                  <span>🐶 ภาษาจีน (中文)</span>
                </div>
              </th>
              <th class="py-2.5 px-3 w-[14%] min-w-[120px] double-divider-right">
                <div class="flex items-center gap-1.5">
                  <span>🍞 พินอิน (PINYIN)</span>
                </div>
              </th>
              <th class="py-2.5 px-3 w-[17%] min-w-[145px] double-divider-right">
                <div class="flex items-center gap-1.5">
                  <span>🔤 ภาษาอังกฤษ (EN)</span>
                </div>
              </th>
              <th class="py-2.5 px-3 w-[20%] min-w-[155px] double-divider-right">
                <div class="flex items-center gap-1.5">
                  <span>🍮 ความหมายไทย</span>
                </div>
              </th>
              <th class="py-2.5 px-3 min-w-[180px]">
                <div class="flex items-center justify-between">
                  <span>💎 คำอธิบายเพิ่มเติม / บริบท</span>
                </div>
              </th>
            </tr>
          </thead>
          <tbody id="vocab-tbody" class="text-sm sm:text-[15px]">
            <!-- Rows rendered via JavaScript -->
          </tbody>
        </table>
      </div>

      <!-- Bottom Notebook Footer -->
      <div class="px-4 py-3 bg-white/60 border-t border-slate-200/70 flex flex-wrap items-center justify-between gap-2 text-xs text-slate-500 no-print">
        <div class="flex items-center gap-2">
          <span class="font-semibold text-slate-600" id="footer-summary-text">พจนานุกรมคำศัพท์ทางเทคนิค • แสดงทั้งหมด 0 รายการ</span>
        </div>
        <div class="flex items-center gap-3">
          <button onclick="window.print()" class="hover:text-slate-800 flex items-center gap-1 font-medium">
            <i data-lucide="printer" class="w-3.5 h-3.5"></i>
            <span>พิมพ์พจนานุกรมหน้านี้</span>
          </button>
        </div>
      </div>
    </div>

    <!-- ==================== VIEW 2: SUMMARY VIEW (A-Z MASTER LIST & CATEGORY CARDS GRID) ==================== -->
    <div id="summary-view-container" class="hidden space-y-4">
      
      <!-- Poster-Style Header Banner (Inspired by reference poster) -->
      <div class="bg-[#FFFDF9] rounded-3xl p-4 sm:p-6 border-2 border-slate-200/90 shadow-md relative overflow-hidden">
        <div class="flex flex-col items-center text-center space-y-2">
          <div class="inline-flex items-center gap-2 bg-[#FCE7F3] text-[#1E3A8A] px-6 py-2 rounded-full border-2 border-[#FBCFE8] shadow-2xs">
            <span class="text-lg sm:text-2xl font-extrabold tracking-tight">
              ✨ สรุปรวมคำศัพท์เทคนิคทั้งหมด (<span id="summary-total-badge">0</span> คำ) ✨
            </span>
          </div>
          <div class="bg-[#E0E7FF] text-[#3730A3] px-4 py-1 rounded-full text-xs sm:text-sm font-bold">
            ภาษาจีน (中文) • พินอิน • ภาษาอังกฤษ • ความหมายไทย • คำอธิบาย
          </div>
        </div>

        <!-- Summary Controls: Sub-mode Toggle (Category Cards vs A-Z List) + Search + Print -->
        <div class="mt-5 pt-4 border-t border-slate-200/70 flex flex-col md:flex-row items-stretch md:items-center justify-between gap-3 no-print">
          
          <!-- Sub-view Switcher -->
          <div class="flex flex-wrap items-center gap-2">
            <div class="inline-flex bg-slate-100 p-1 rounded-xl border border-slate-200">
              <button id="subview-cards-btn" onclick="switchSummarySubMode('cards')"
                class="flex items-center gap-1.5 px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-bold transition bg-white text-slate-800 shadow-2xs">
                <i data-lucide="columns-3" class="w-4 h-4 text-pink-500"></i>
                <span>แยกตามกรอบหมวดหมู่</span>
              </button>
              <button id="subview-az-btn" onclick="switchSummarySubMode('az')"
                class="flex items-center gap-1.5 px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-bold transition text-slate-600 hover:text-slate-900">
                <i data-lucide="arrow-down-a-z" class="w-4 h-4 text-indigo-600"></i>
                <span>เรียงตามตัวอักษร A–Z</span>
              </button>
            </div>

            <!-- Sort field selector (visible in A-Z mode) -->
            <div id="az-sort-options" class="hidden items-center gap-1.5 text-xs bg-indigo-50 px-3 py-1.5 rounded-xl border border-indigo-100">
              <span class="font-bold text-indigo-900">เรียงตาม:</span>
              <select id="az-sort-by" onchange="renderSummaryView()" class="bg-white border border-indigo-200 rounded-lg px-2 py-0.5 font-semibold text-slate-700 focus:outline-none">
                <option value="english">ภาษาอังกฤษ (A → Z)</option>
                <option value="pinyin">พินอิน (A → Z)</option>
              </select>
            </div>
          </div>

          <!-- Search & Print -->
          <div class="flex items-center gap-2 flex-1 md:max-w-md justify-end">
            <div class="relative flex-1">
              <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3 top-1/2 -translate-y-1/2"></i>
              <input type="text" id="summary-search-input" oninput="syncSummarySearch(this.value)" placeholder="ค้นหาในหน้ารวม..."
                class="w-full pl-9 pr-3 py-1.5 bg-slate-50 border border-slate-200 rounded-xl text-xs sm:text-sm focus:bg-white focus:outline-none focus:ring-2 focus:ring-amber-400" />
            </div>
            <button onclick="window.print()" class="flex-shrink-0 flex items-center gap-1.5 bg-slate-800 hover:bg-slate-700 text-white px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-bold shadow-2xs transition">
              <i data-lucide="printer" class="w-4 h-4"></i>
              <span>พิมพ์หน้ารวม</span>
            </button>
          </div>
        </div>

        <!-- A-Z Quick Jump Alphabet Bar (Visible only in A-Z mode) -->
        <div id="az-jump-bar" class="hidden mt-3 pt-3 border-t border-slate-100 flex-wrap items-center justify-center gap-1 no-print">
          <!-- A-Z pills rendered via JS -->
        </div>
      </div>

      <!-- Summary Content Area -->
      <div id="summary-content-area">
        <!-- Rendered dynamically as either Category Cards Grid or A-Z Master List -->
      </div>
    </div>
  </main>

  <!-- ==================== MODALS ==================== -->

  <!-- Word Detail Quick-View Modal (When clicking any word inside Summary Cards) -->
  <div id="word-detail-modal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full shadow-2xl border border-slate-200 overflow-hidden">
      <div id="detail-modal-header" class="px-5 py-3.5 bg-slate-800 text-white flex items-center justify-between">
        <span id="detail-modal-cat" class="text-xs font-bold bg-white/20 px-2.5 py-0.5 rounded-full">หมวดหมู่</span>
        <button onclick="closeModal('word-detail-modal')" class="p-1 text-white/80 hover:text-white rounded-lg">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>
      <div class="p-5 space-y-4">
        <div class="flex items-start justify-between gap-3 border-b border-slate-100 pb-3">
          <div>
            <div class="text-xs text-slate-400 font-semibold">ภาษาจีน (中文) & พินอิน</div>
            <div id="detail-chinese" class="text-2xl font-chinese font-bold text-slate-900 mt-0.5"></div>
            <div id="detail-pinyin" class="text-sm text-amber-700 font-semibold mt-0.5"></div>
          </div>
          <button id="detail-speak-zh-btn" class="p-2.5 rounded-xl bg-amber-50 hover:bg-amber-100 text-amber-700 border border-amber-200 transition" title="ฟังเสียงภาษาจีน">
            <i data-lucide="volume-2" class="w-5 h-5"></i>
          </button>
        </div>

        <div class="flex items-start justify-between gap-3 border-b border-slate-100 pb-3">
          <div>
            <div class="text-xs text-slate-400 font-semibold">ภาษาอังกฤษ (English)</div>
            <div id="detail-english" class="text-base font-bold text-blue-900 mt-0.5"></div>
          </div>
          <button id="detail-speak-en-btn" class="p-2.5 rounded-xl bg-blue-50 hover:bg-blue-100 text-blue-700 border border-blue-200 transition" title="ฟังเสียงภาษาอังกฤษ">
            <i data-lucide="volume-2" class="w-5 h-5"></i>
          </button>
        </div>

        <div>
          <div class="text-xs text-slate-400 font-semibold">ความหมายภาษาไทย</div>
          <div id="detail-thai" class="text-base font-bold text-slate-900 mt-0.5"></div>
        </div>

        <div class="bg-slate-50 p-3.5 rounded-xl border border-slate-200/80">
          <div class="text-xs text-slate-500 font-bold mb-1">คำอธิบายเพิ่มเติม / บริบทการใช้งาน</div>
          <p id="detail-desc" class="text-sm text-slate-700 leading-relaxed"></p>
        </div>

        <div class="flex justify-end pt-1">
          <button onclick="closeModal('word-detail-modal')" class="px-4 py-2 rounded-xl text-sm font-bold bg-slate-800 text-white hover:bg-slate-700">ปิดหน้าต่าง</button>
        </div>
      </div>
    </div>
  </div>

  <!-- 0. Unlock Editor Mode Modal -->
  <div id="unlock-modal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-sm w-full shadow-2xl border border-slate-200 overflow-hidden">
      <div class="px-5 py-4 bg-slate-800 text-white flex items-center justify-between">
        <div class="flex items-center gap-2">
          <i data-lucide="shield-alert" class="w-5 h-5 text-amber-400"></i>
          <h3 class="font-bold text-base">ปลดล็อกโหมดแก้ไข (Editor)</h3>
        </div>
        <button onclick="closeModal('unlock-modal')" class="p-1 text-slate-400 hover:text-white rounded-lg">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>

      <form onsubmit="handleUnlockSubmit(event)" class="p-5 space-y-4">
        <p class="text-xs text-slate-600 leading-relaxed">
          หน้านี้ถูกตั้งค่าเป็น <b>โหมดอ่านอย่างเดียว (Viewer)</b> เพื่อป้องกันการแก้ไขข้อมูลโดยไม่ตั้งใจ กรุณากรอกรหัสผ่านสำหรับผู้ดูแลเพื่อเพิ่มหรือแก้ไขคำศัพท์
        </p>
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">รหัสผ่าน Editor (ค่าเริ่มต้น: 1234):</label>
          <input type="password" id="editor-password-input" required placeholder="กรอกรหัสผ่าน..."
            class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-amber-400" />
          <p id="unlock-error-msg" class="hidden text-xs text-rose-600 font-semibold mt-1.5">
            รหัสผ่านไม่ถูกต้อง กรุณาลองใหม่อีกครั้ง
          </p>
        </div>
        <div class="flex justify-end gap-2 pt-1">
          <button type="button" onclick="closeModal('unlock-modal')" class="px-4 py-2 rounded-xl text-sm font-semibold text-slate-600 hover:bg-slate-100">ยกเลิก</button>
          <button type="submit" class="px-4 py-2 rounded-xl text-sm font-bold bg-amber-500 hover:bg-amber-600 text-white shadow-sm">ปลดล็อก</button>
        </div>
      </form>
    </div>
  </div>

  <!-- 0.5 Change Editor Password Modal -->
  <div id="change-password-modal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-sm w-full shadow-2xl border border-slate-200 overflow-hidden">
      <div class="px-5 py-4 bg-slate-800 text-white flex items-center justify-between">
        <div class="flex items-center gap-2">
          <i data-lucide="key-round" class="w-5 h-5 text-amber-400"></i>
          <h3 class="font-bold text-base">เปลี่ยนรหัสผ่าน Editor</h3>
        </div>
        <button onclick="closeModal('change-password-modal')" class="p-1 text-slate-400 hover:text-white rounded-lg">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>

      <form onsubmit="handleSaveNewPassword(event)" class="p-5 space-y-4">
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">รหัสผ่านใหม่ (อย่างน้อย 4 ตัวอักษร):</label>
          <input type="text" id="new-editor-password-input" required minlength="4" placeholder="ตั้งรหัสผ่านใหม่..."
            class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-amber-400" />
        </div>
        <div class="flex justify-end gap-2 pt-1">
          <button type="button" onclick="closeModal('change-password-modal')" class="px-4 py-2 rounded-xl text-sm font-semibold text-slate-600 hover:bg-slate-100">ยกเลิก</button>
          <button type="submit" class="px-4 py-2 rounded-xl text-sm font-bold bg-slate-800 hover:bg-slate-700 text-white shadow-sm">บันทึกรหัสผ่าน</button>
        </div>
      </form>
    </div>
  </div>

  <!-- 1. Bulk Import & Restore Modal (Supports .JSON backup, .CSV, .TXT, and Excel Paste) -->
  <div id="import-modal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-40 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-3xl w-full max-h-[90vh] flex flex-col shadow-2xl border border-slate-200 overflow-hidden">
      <div class="px-5 py-4 bg-amber-50 border-b border-amber-100 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="p-2 bg-amber-500 text-white rounded-xl">
            <i data-lucide="file-spreadsheet" class="w-5 h-5"></i>
          </div>
          <div>
            <h3 class="font-bold text-slate-800 text-base">นำเข้าคำศัพท์ หรือกู้คืนไฟล์สำรอง (.JSON / .CSV)</h3>
            <p class="text-xs text-slate-500">รองรับไฟล์สำรอง .JSON เต็มรูปแบบ, ไฟล์ Excel (.CSV) หรือก๊อปปี้วางจากตาราง</p>
          </div>
        </div>
        <button onclick="closeModal('import-modal')" class="p-1.5 text-slate-400 hover:text-slate-700 rounded-lg">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>

      <div class="p-5 overflow-y-auto space-y-4 flex-1">
        <!-- Step 1: Choose File or Category -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 bg-slate-50 p-3.5 rounded-xl border border-slate-200">
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">1. อัปโหลดไฟล์ (.json, .csv, .txt):</label>
            <input type="file" id="import-file-input" accept=".json,.csv,.txt,.tsv" onchange="handleFileUpload(event)"
              class="w-full text-xs text-slate-600 file:mr-3 file:py-2 file:px-3 file:rounded-xl file:border-0 file:text-xs file:font-bold file:bg-amber-100 file:text-amber-800 hover:file:bg-amber-200 cursor-pointer" />
          </div>
          <div id="import-cat-box">
            <label class="block text-xs font-bold text-slate-700 mb-1">2. หมวดหมู่ปลายทาง (กรณีนำเข้าข้อความ/CSV):</label>
            <select id="import-category-select" class="w-full px-3 py-2 bg-white border border-slate-300 rounded-xl text-sm font-semibold text-slate-800"></select>
          </div>
        </div>

        <!-- Import Mode Selection (Merge vs Replace) -->
        <div class="bg-indigo-50/70 p-3.5 rounded-xl border border-indigo-200/80 space-y-2">
          <div class="text-xs font-bold text-indigo-950">รูปแบบการนำเข้าข้อมูล:</div>
          <div class="flex flex-col sm:flex-row gap-3 text-xs">
            <label class="flex items-center gap-2 cursor-pointer bg-white px-3 py-2 rounded-xl border border-indigo-200 flex-1">
              <input type="radio" name="import-merge-mode" value="merge" checked class="text-indigo-600 focus:ring-indigo-500">
              <div>
                <span class="font-bold text-slate-800 block">เพิ่มต่อจากของเดิม (Merge - แนะนำ)</span>
                <span class="text-slate-500 text-[11px]">เก็บคำศัพท์เดิมไว้ทั้งหมด และเพิ่มรายการใหม่เข้าไป</span>
              </div>
            </label>
            <label class="flex items-center gap-2 cursor-pointer bg-white px-3 py-2 rounded-xl border border-rose-200 flex-1">
              <input type="radio" name="import-merge-mode" value="replace" class="text-rose-600 focus:ring-rose-500">
              <div>
                <span class="font-bold text-rose-700 block">แทนที่ข้อมูลทั้งหมด (Replace)</span>
                <span class="text-slate-500 text-[11px]">ล้างข้อมูลปัจจุบันและใช้ชุดข้อมูลที่นำเข้าแทน</span>
              </div>
            </label>
          </div>
        </div>

        <!-- JSON Backup Detected Banner -->
        <div id="json-backup-banner" class="hidden bg-emerald-50 border border-emerald-200 rounded-xl p-3.5 text-xs text-emerald-900 space-y-1">
          <div class="font-bold flex items-center gap-1.5">
            <i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-600"></i>
            <span id="json-backup-summary">ตรวจพบไฟล์สำรอง JSON</span>
          </div>
          <p class="text-emerald-700">ระบบจะนำเข้าทั้งหมวดหมู่ สีกระดาษสมุด และคำศัพท์ทั้งหมดตามรูปแบบที่คุณเลือกด้านบน</p>
        </div>

        <!-- Step 2: Paste Area -->
        <div id="import-paste-section">
          <div class="flex items-center justify-between mb-1">
            <label class="text-xs font-bold text-slate-700">3. หรือวางรายการคำศัพท์ที่นี่ (1 บรรทัด = 1 คำ):</label>
            <span class="text-[11px] text-slate-400">ก๊อปปี้ 5 คอลัมน์จาก Excel มาวางได้ทันที</span>
          </div>
          <textarea id="import-textarea" rows="4" oninput="previewImportText()"
            placeholder="ตัวอย่างรูปแบบที่รองรับ (ภาษาจีน | พินอิน | ภาษาอังกฤษ | ภาษาไทย | คำอธิบาย):&#10;注塑机	zhù sù jī	Injection Molding Machine	เครื่องฉีดพลาสติก	ใช้หลอมเม็ดพลาสติกและฉีดขึ้นรูปลงแม่พิมพ์&#10;良品率, liáng pǐn lǜ, Yield Rate, อัตราของดี, สัดส่วนสินค้าที่ผ่านเกณฑ์คุณภาพต่อจำนวนผลิตทั้งหมด"
            class="w-full p-3 border border-slate-300 rounded-xl text-sm font-mono focus:outline-none focus:ring-2 focus:ring-amber-400"></textarea>
        </div>

        <!-- Step 3: Live Preview Table -->
        <div>
          <div class="flex items-center justify-between mb-1.5">
            <span class="text-xs font-bold text-slate-700">ตัวอย่างรายการที่จะนำเข้า (<span id="import-preview-count" class="text-amber-600">0</span> คำ):</span>
            <label id="import-skip-header-label" class="flex items-center gap-1.5 text-xs text-slate-600 cursor-pointer">
              <input type="checkbox" id="import-skip-header" onchange="previewImportText()" class="rounded text-amber-600">
              <span>ข้ามบรรทัดแรก (กรณีมีหัวตาราง)</span>
            </label>
          </div>
          <div class="border border-slate-200 rounded-xl overflow-hidden max-h-40 overflow-y-auto">
            <table class="w-full text-xs text-left">
              <thead class="bg-slate-100 text-slate-600 font-bold sticky top-0">
                <tr>
                  <th class="p-2 border-b">คำศัพท์จีน (中文)</th>
                  <th class="p-2 border-b">พินอิน</th>
                  <th class="p-2 border-b">ภาษาอังกฤษ</th>
                  <th class="p-2 border-b">ความหมายไทย</th>
                  <th class="p-2 border-b">คำอธิบาย</th>
                </tr>
              </thead>
              <tbody id="import-preview-tbody" class="divide-y divide-slate-100">
                <tr><td colspan="5" class="p-4 text-center text-slate-400">วางข้อความหรือเลือกไฟล์ด้านบนเพื่อดูตัวอย่าง</td></tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>

      <div class="px-5 py-3.5 bg-slate-50 border-t border-slate-200 flex items-center justify-end gap-2">
        <button onclick="closeModal('import-modal')" class="px-4 py-2 rounded-xl text-sm font-semibold text-slate-600 hover:bg-slate-200 transition">ยกเลิก</button>
        <button onclick="confirmBulkImport()" class="px-5 py-2 rounded-xl text-sm font-bold bg-amber-500 hover:bg-amber-600 text-white shadow-sm transition active:scale-95">
          ยืนยันการนำเข้าข้อมูล
        </button>
      </div>
    </div>
  </div>

  <!-- 2. Add / Edit Category Modal -->
  <div id="category-modal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-40 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full shadow-2xl border border-slate-200 overflow-hidden">
      <div class="px-5 py-4 bg-slate-50 border-b border-slate-200 flex items-center justify-between">
        <h3 id="cat-modal-title" class="font-bold text-slate-800 text-base">เพิ่มหมวดหมู่คำศัพท์เทคนิค</h3>
        <button onclick="closeModal('category-modal')" class="p-1.5 text-slate-400 hover:text-slate-700 rounded-lg">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>

      <form onsubmit="saveCategory(event)" class="p-5 space-y-4">
        <input type="hidden" id="edit-cat-id" value="" />
        
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">ชื่อหมวดหมู่ (ตั้งหรือเปลี่ยนชื่อได้ตามต้องการ):</label>
          <input type="text" id="cat-name-input" required placeholder="เช่น กระบวนการผลิต, เครื่องจักร, ตรวจสอบคุณภาพ..."
            class="w-full px-3.5 py-2 border border-slate-300 rounded-xl text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-amber-400" />
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1.5">ไอคอนประจำหมวด:</label>
          <div id="cat-icon-picker" class="flex flex-wrap gap-2"></div>
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1.5">เลือกโทนสีกระดาษสมุด (8 สไตล์พาสเทล):</label>
          <div id="cat-theme-picker" class="grid grid-cols-4 gap-2"></div>
        </div>

        <div class="pt-2 flex items-center justify-between gap-2 border-t border-slate-100">
          <button type="button" id="delete-cat-btn" onclick="openDeleteCategoryOptions()" class="hidden px-3 py-2 rounded-xl text-xs font-bold text-rose-600 hover:bg-rose-50 transition flex items-center gap-1">
            <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
            <span>ลบหมวดหมู่นี้</span>
          </button>
          <div class="flex items-center gap-2 ml-auto">
            <button type="button" onclick="closeModal('category-modal')" class="px-4 py-2 rounded-xl text-sm font-semibold text-slate-600 hover:bg-slate-100">ยกเลิก</button>
            <button type="submit" class="px-5 py-2 rounded-xl text-sm font-bold bg-slate-800 hover:bg-slate-700 text-white shadow-sm">บันทึกหมวดหมู่</button>
          </div>
        </div>
      </form>
    </div>
  </div>

  <!-- 2.5 Delete Category Options Modal (Move words vs Delete all words in category) -->
  <div id="delete-cat-options-modal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full p-5 shadow-2xl border border-slate-200 space-y-4">
      <div class="flex items-start gap-3">
        <div class="p-2 bg-rose-100 text-rose-600 rounded-xl flex-shrink-0">
          <i data-lucide="folder-x" class="w-5 h-5"></i>
        </div>
        <div>
          <h4 class="font-bold text-slate-800 text-base">ยืนยันการลบหมวดหมู่ "<span id="del-cat-name-label"></span>"</h4>
          <p class="text-xs text-slate-600 mt-1">
            หมวดหมู่นี้มีคำศัพท์อยู่ <strong id="del-cat-word-count" class="text-slate-900">0</strong> คำ คุณต้องการจัดการคำศัพท์เหล่านี้อย่างไร?
          </p>
        </div>
      </div>

      <div class="space-y-2.5 bg-slate-50 p-3.5 rounded-xl border border-slate-200 text-xs">
        <label class="flex items-start gap-2.5 cursor-pointer">
          <input type="radio" name="del-cat-mode" value="move" checked class="mt-0.5 text-amber-600 focus:ring-amber-500">
          <div class="flex-1">
            <span class="font-bold text-slate-800 block">ย้ายคำศัพท์ทั้งหมดไปเก็บไว้ในหมวดอื่น (แนะนำ)</span>
            <select id="del-cat-fallback-select" class="mt-1.5 w-full px-2.5 py-1.5 bg-white border border-slate-300 rounded-lg font-semibold text-slate-700"></select>
          </div>
        </label>

        <label class="flex items-start gap-2.5 cursor-pointer pt-2 border-t border-slate-200/70">
          <input type="radio" name="del-cat-mode" value="purge" class="mt-0.5 text-rose-600 focus:ring-rose-500">
          <div>
            <span class="font-bold text-rose-700 block">ลบคำศัพท์ทั้งหมดในหมวดนี้ทิ้งถาวร</span>
            <span class="text-slate-500">คำศัพท์ในหมวดนี้จะถูกลบออกจากระบบทั้งหมด</span>
          </div>
        </label>
      </div>

      <div class="flex justify-end gap-2">
        <button onclick="closeModal('delete-cat-options-modal')" class="px-4 py-2 rounded-xl text-sm font-semibold text-slate-600 hover:bg-slate-100">ยกเลิก</button>
        <button onclick="confirmDeleteCategory()" class="px-4 py-2 rounded-xl text-sm font-bold bg-rose-600 hover:bg-rose-700 text-white">ยืนยันการลบหมวดหมู่</button>
      </div>
    </div>
  </div>

  <!-- 3. Edit Word Modal (Includes English field) -->
  <div id="edit-word-modal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-40 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full shadow-2xl border border-slate-200 overflow-hidden">
      <div class="px-5 py-4 bg-slate-50 border-b border-slate-200 flex items-center justify-between">
        <h3 class="font-bold text-slate-800 text-base">แก้ไขคำศัพท์เทคนิค</h3>
        <button onclick="closeModal('edit-word-modal')" class="p-1.5 text-slate-400 hover:text-slate-700 rounded-lg">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>

      <form onsubmit="saveEditedWord(event)" class="p-5 space-y-3">
        <input type="hidden" id="edit-word-id" />
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">คำศัพท์ภาษาจีน (中文) *</label>
            <input type="text" id="edit-word-chinese" required class="w-full px-3 py-2 border border-slate-300 rounded-xl text-base font-chinese font-bold" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">พินอิน (Pinyin)</label>
            <input type="text" id="edit-word-pinyin" class="w-full px-3 py-2 border border-slate-300 rounded-xl text-sm" />
          </div>
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">ภาษาอังกฤษ (English)</label>
          <input type="text" id="edit-word-english" class="w-full px-3 py-2 border border-slate-300 rounded-xl text-sm font-semibold text-blue-900" />
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">ความหมายภาษาไทย *</label>
          <input type="text" id="edit-word-thai" required class="w-full px-3 py-2 border border-slate-300 rounded-xl text-sm font-semibold" />
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">หมวดหมู่ (Category)</label>
          <select id="edit-word-category" class="w-full px-3 py-2 border border-slate-300 rounded-xl text-sm font-semibold"></select>
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">คำอธิบายเพิ่มเติม / บริบทการใช้งาน</label>
          <textarea id="edit-word-desc" rows="2" class="w-full px-3 py-2 border border-slate-300 rounded-xl text-sm"></textarea>
        </div>
        <div class="pt-2 flex justify-end gap-2">
          <button type="button" onclick="closeModal('edit-word-modal')" class="px-4 py-2 rounded-xl text-sm font-semibold text-slate-600 hover:bg-slate-100">ยกเลิก</button>
          <button type="submit" class="px-5 py-2 rounded-xl text-sm font-bold bg-slate-800 hover:bg-slate-700 text-white">บันทึกการแก้ไข</button>
        </div>
      </form>
    </div>
  </div>

  <!-- 4. Export / Backup Modal -->
  <div id="export-modal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-40 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full shadow-2xl border border-slate-200 overflow-hidden">
      <div class="px-5 py-4 bg-emerald-50 border-b border-emerald-100 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <i data-lucide="shield-check" class="w-5 h-5 text-emerald-600"></i>
          <h3 class="font-bold text-slate-800 text-base">สำรองข้อมูลและส่งออกไฟล์</h3>
        </div>
        <button onclick="closeModal('export-modal')" class="p-1.5 text-slate-400 hover:text-slate-700 rounded-lg">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>
      <div class="p-5 space-y-3">
        <p class="text-xs text-slate-600 leading-relaxed">
          ข้อมูลของคุณถูกบันทึกในเบราว์เซอร์นี้อัตโนมัติ (คีย์ถาวร <code class="bg-slate-100 px-1 rounded">wordbook_v3_data</code>) แนะนำให้ดาวน์โหลดไฟล์สำรองเก็บไว้ในเครื่องหรือ Google Drive เป็นระยะเพื่อความปลอดภัยสูงสุด
        </p>

        <button onclick="exportToJSON()" class="w-full flex items-center justify-between p-3.5 rounded-xl border-2 border-indigo-200 hover:border-indigo-500 bg-indigo-50/50 hover:bg-indigo-50 transition text-left">
          <div>
            <div class="font-bold text-sm text-indigo-950">สำรองข้อมูลเต็มรูปแบบ (.JSON - แนะนำ)</div>
            <div class="text-xs text-indigo-700">เก็บครบทั้งหมวดหมู่ สีกระดาษสมุด รหัสผ่าน และคำศัพท์ทั้งหมด</div>
          </div>
          <i data-lucide="database" class="w-6 h-6 text-indigo-600"></i>
        </button>

        <button onclick="exportToCSV()" class="w-full flex items-center justify-between p-3.5 rounded-xl border-2 border-emerald-200 hover:border-emerald-500 bg-emerald-50/50 hover:bg-emerald-50 transition text-left">
          <div>
            <div class="font-bold text-sm text-emerald-900">ส่งออกเป็นไฟล์ Excel (.CSV)</div>
            <div class="text-xs text-emerald-700">เปิดอ่านและแก้ไขใน Microsoft Excel หรือ Google Sheets ได้ทันที</div>
          </div>
          <i data-lucide="file-spreadsheet" class="w-6 h-6 text-emerald-600"></i>
        </button>
      </div>
    </div>
  </div>

  <!-- 4.5 Auto-Snapshot Recovery Modal (3 Latest Automatic Snapshots) -->
  <div id="snapshot-modal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-lg w-full shadow-2xl border border-slate-200 overflow-hidden">
      <div class="px-5 py-4 bg-indigo-50 border-b border-indigo-100 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <i data-lucide="history" class="w-5 h-5 text-indigo-600"></i>
          <div>
            <h3 class="font-bold text-slate-800 text-base">กู้คืนข้อมูลย้อนหลัง (Auto-Snapshot)</h3>
            <p class="text-xs text-slate-500">ระบบสำรองข้อมูลอัตโนมัติในเครื่อง 3 รอบล่าสุดทุกครั้งที่มีการแก้ไข</p>
          </div>
        </div>
        <button onclick="closeModal('snapshot-modal')" class="p-1.5 text-slate-400 hover:text-slate-700 rounded-lg">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>
      <div class="p-5 space-y-3">
        <div id="snapshot-list-container" class="space-y-2.5 max-h-72 overflow-y-auto">
          <!-- Snapshots rendered dynamically -->
        </div>
        <div class="flex justify-end pt-2 border-t border-slate-100">
          <button onclick="closeModal('snapshot-modal')" class="px-4 py-2 rounded-xl text-sm font-semibold text-slate-600 hover:bg-slate-100">ปิดหน้าต่าง</button>
        </div>
      </div>
    </div>
  </div>

  <!-- 5. Custom Confirmation Modal (Replaces native confirm/alert) -->
  <div id="confirm-modal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-sm w-full p-5 shadow-2xl border border-slate-200 space-y-4">
      <div class="flex items-start gap-3">
        <div class="p-2 bg-rose-100 text-rose-600 rounded-xl">
          <i data-lucide="alert-triangle" class="w-5 h-5"></i>
        </div>
        <div>
          <h4 id="confirm-title" class="font-bold text-slate-800 text-base">ยืนยันการทำรายการ</h4>
          <p id="confirm-message" class="text-xs text-slate-600 mt-1">คุณแน่ใจหรือไม่?</p>
        </div>
      </div>
      <div class="flex justify-end gap-2">
        <button onclick="closeModal('confirm-modal')" class="px-4 py-1.5 rounded-xl text-sm font-semibold text-slate-600 hover:bg-slate-100">ยกเลิก</button>
        <button id="confirm-ok-btn" class="px-4 py-1.5 rounded-xl text-sm font-bold bg-rose-600 hover:bg-rose-700 text-white">ยืนยัน</button>
      </div>
    </div>
  </div>

  <script>
    // ==================== 1. STATIONERY THEMES (8 Pastel Sheets) ====================
    const NOTEBOOK_THEMES = [
      { id: 'coral', name: 'Coral Lavender', headerBg: '#F38B76', headerText: '#FFFFFF', gridLine: '#DFD2EC', paperBg: '#F9F6FD' },
      { id: 'yellow', name: 'Pastel Lemon', headerBg: '#F5E584', headerText: '#4A4218', gridLine: '#E8E3C5', paperBg: '#FFFDF7' },
      { id: 'mint', name: 'Mint Pastel', headerBg: '#6BC5A8', headerText: '#FFFFFF', gridLine: '#D8D4EC', paperBg: '#F8F7FC' },
      { id: 'blue', name: 'Sky Blue', headerBg: '#83A8F0', headerText: '#FFFFFF', gridLine: '#D6E2F5', paperBg: '#F9FBFF' },
      { id: 'cream', name: 'Cream Grid', headerBg: '#F7C297', headerText: '#4A3525', gridLine: '#E7E4C8', paperBg: '#FEFDF3' },
      { id: 'pink', name: 'Sakura Pink', headerBg: '#F39CB2', headerText: '#FFFFFF', gridLine: '#C8E0DF', paperBg: '#F7FCFC' },
      { id: 'teal', name: 'Aqua Mint', headerBg: '#2BB3B1', headerText: '#FFFFFF', gridLine: '#E8C6C6', paperBg: '#FFFBFB' },
      { id: 'charcoal', name: 'Charcoal Mono', headerBg: '#1E242B', headerText: '#FFFFFF', gridLine: '#CBD5E1', paperBg: '#FFFFFF' }
    ];

    const CATEGORY_ICONS = ['🏭', '⚙️', '💎', '📋', '🔧', '⚡', '🧪', '📦', '🖥️', '📐', '🛡️', '📚'];

    // ==================== 2. DEFAULT TECHNICAL GLOSSARY DATA (Seeded ONLY on very first run) ====================
    const DEFAULT_CATEGORIES = [
      { id: 'cat_process', name: 'กระบวนการผลิต', icon: '🏭', themeId: 'coral' },
      { id: 'cat_machine', name: 'เครื่องจักรและอุปกรณ์', icon: '⚙️', themeId: 'mint' },
      { id: 'cat_qc', name: 'การตรวจสอบคุณภาพ', icon: '💎', themeId: 'blue' },
      { id: 'cat_doc', name: 'เอกสารและมาตรฐาน', icon: '📋', themeId: 'yellow' }
    ];

    const DEFAULT_WORDS = [
      {
        id: 'w_tech_1',
        chinese: '标准作业程序',
        pinyin: 'biāo zhǔn zuò yè chéng xù',
        english: 'Standard Operating Procedure (SOP)',
        thai: 'ขั้นตอนการปฏิบัติงานมาตรฐาน',
        categoryId: 'cat_doc',
        description: 'เอกสารคู่มือที่กำหนดลำดับขั้นตอนการทำงานให้เป็นมาตรฐานเดียวกันทั้งโรงงาน',
        createdAt: 1700000001000
      },
      {
        id: 'w_tech_2',
        chinese: '良品率',
        pinyin: 'liáng pǐn lǜ',
        english: 'Yield Rate',
        thai: 'อัตราของดี',
        categoryId: 'cat_qc',
        description: 'สัดส่วนร้อยละของชิ้นงานที่ผ่านเกณฑ์คุณภาพเมื่อเทียบกับจำนวนที่ผลิตทั้งหมด',
        createdAt: 1700000002000
      },
      {
        id: 'w_tech_3',
        chinese: '注塑机',
        pinyin: 'zhù sù jī',
        english: 'Injection Molding Machine',
        thai: 'เครื่องฉีดพลาสติก',
        categoryId: 'cat_machine',
        description: 'เครื่องจักรสำหรับหลอมเม็ดพลาสติกด้วยความร้อนแล้วฉีดอัดเข้าสู่แม่พิมพ์เพื่อขึ้นรูปชิ้นส่วน',
        createdAt: 1700000003000
      },
      {
        id: 'w_tech_4',
        chinese: '预防性维护',
        pinyin: 'yù fáng xìng wéi hù',
        english: 'Preventive Maintenance (PM)',
        thai: 'การบำรุงรักษาเชิงป้องกัน',
        categoryId: 'cat_machine',
        description: 'การตรวจเช็ก เปลี่ยนอะไหล่ และซ่อมบำรุงเครื่องจักรตามรอบเวลาที่กำหนดก่อนเกิดการชำรุดเสียหาย',
        createdAt: 1700000004000
      },
      {
        id: 'w_tech_5',
        chinese: '物料清单',
        pinyin: 'wù liào qīng dān',
        english: 'Bill of Materials (BOM)',
        thai: 'รายการวัสดุและชิ้นส่วน',
        categoryId: 'cat_process',
        description: 'ตารางแสดงรายการวัตถุดิบ ชิ้นส่วนย่อย และปริมาณที่ต้องใช้ในการประกอบสินค้า 1 หน่วย',
        createdAt: 1700000005000
      },
      {
        id: 'w_tech_6',
        chinese: '来料检验',
        pinyin: 'lái liào jiǎn yàn',
        english: 'Incoming Quality Control (IQC)',
        thai: 'การตรวจสอบคุณภาพวัตถุดิบรับเข้า',
        categoryId: 'cat_qc',
        description: 'ขั้นตอนการสุ่มตรวจวัดขนาดและคุณสมบัติของวัตถุดิบจากซัพพลายเออร์ก่อนนำเข้าคลังหรือไลน์ผลิต',
        createdAt: 1700000006000
      }
    ];

    // ==================== 3. SAFE LOCAL-FIRST STORAGE & AUTO-SNAPSHOT SYSTEM ====================
    const PRIMARY_STORAGE_KEY = 'wordbook_v3_data';
    const SNAPSHOT_STORAGE_KEY = 'wordbook_v3_snapshots';
    const LEGACY_KEYS = ['wordbook_v2_data', 'wordbook_v1_data', 'wordbook_data', 'technical_glossary_data'];

    let appState = {
      categories: [],
      words: [],
      mainView: 'notebook', // 'notebook' | 'summary'
      summarySubMode: 'cards', // 'cards' | 'az'
      activeCategoryId: 'all',
      allTabThemeId: 'coral',
      editorPassword: '1234',
      isEditor: false, // Default to Read-Only Viewer Mode
      bulkSelectMode: false,
      selectedWordIds: new Set()
    };

    let selectedModalIcon = '🏭';
    let selectedModalTheme = 'coral';
    let parsedImportRows = [];
    let parsedJsonBackup = null;

    function formatTimeHHMM(timestamp) {
      const d = timestamp ? new Date(timestamp) : new Date();
      const hh = String(d.getHours()).padStart(2, '0');
      const mm = String(d.getMinutes()).padStart(2, '0');
      return `${hh}:${mm}`;
    }

    function formatFullDateTime(timestamp) {
      const d = new Date(timestamp);
      return d.toLocaleString('th-TH', {
        day: '2-digit',
        month: 'short',
        year: 'numeric',
        hour: '2-digit',
        minute: '2-digit',
        second: '2-digit'
      });
    }

    function updateSaveStatusBadge(statusText, isSuccess = true) {
      const badge = document.getElementById('sync-status-badge');
      if (!badge) return;
      if (isSuccess) {
        badge.className = 'inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-[11px] font-bold bg-emerald-100 text-emerald-800 border border-emerald-200/80 shadow-2xs transition-all';
        badge.innerHTML = `<span class="w-2 h-2 rounded-full bg-emerald-500"></span><span>${escapeHtml(statusText)}</span>`;
      } else {
        badge.className = 'inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-[11px] font-bold bg-rose-100 text-rose-800 border border-rose-200/80 shadow-2xs';
        badge.innerHTML = `<span class="w-2 h-2 rounded-full bg-rose-500"></span><span>${escapeHtml(statusText)}</span>`;
      }
    }

    // Safely load data from localStorage without ever overwriting existing user data
    function loadSafeLocalData() {
      try {
        // 1. Check primary permanent storage key first
        const rawPrimary = localStorage.getItem(PRIMARY_STORAGE_KEY);
        if (rawPrimary !== null) {
          const parsed = JSON.parse(rawPrimary);
          if (parsed && typeof parsed === 'object') {
            appState.categories = Array.isArray(parsed.categories) && parsed.categories.length > 0
              ? parsed.categories
              : JSON.parse(JSON.stringify(DEFAULT_CATEGORIES));
            appState.words = Array.isArray(parsed.words) ? parsed.words : [];
            appState.allTabThemeId = parsed.allTabThemeId || 'coral';
            appState.editorPassword = parsed.editorPassword ? String(parsed.editorPassword) : '1234';
            const lastSavedStr = parsed.updatedAt ? ` (อัปเดตล่าสุด ${formatTimeHHMM(parsed.updatedAt)})` : '';
            updateSaveStatusBadge(`โหลดข้อมูลในเครื่องแล้ว${lastSavedStr}`, true);
            return;
          }
        }

        // 2. Scan legacy keys in case user had data from an earlier version in the same browser
        for (const oldKey of LEGACY_KEYS) {
          const rawLegacy = localStorage.getItem(oldKey);
          if (rawLegacy) {
            try {
              const legacyParsed = JSON.parse(rawLegacy);
              if (legacyParsed && Array.isArray(legacyParsed.words) && legacyParsed.words.length > 0) {
                appState.categories = Array.isArray(legacyParsed.categories) && legacyParsed.categories.length > 0
                  ? legacyParsed.categories
                  : JSON.parse(JSON.stringify(DEFAULT_CATEGORIES));
                appState.words = legacyParsed.words;
                appState.allTabThemeId = legacyParsed.allTabThemeId || 'coral';
                appState.editorPassword = legacyParsed.editorPassword ? String(legacyParsed.editorPassword) : '1234';
                // Migrate safely to primary key without creating a destructive overwrite
                persistStateToLocal(false);
                updateSaveStatusBadge(`กู้คืนข้อมูลเดิมสำเร็จ (${appState.words.length} คำ)`, true);
                showToast(`กู้คืนคำศัพท์เดิมจากเบราว์เซอร์ได้ ${appState.words.length} คำ!`);
                return;
              }
            } catch (e) {
              console.warn('Skipping unreadable legacy key:', oldKey);
            }
          }
        }

        // 3. Very first time ever (no existing data found anywhere): initialize defaults once
        appState.categories = JSON.parse(JSON.stringify(DEFAULT_CATEGORIES));
        appState.words = JSON.parse(JSON.stringify(DEFAULT_WORDS));
        appState.allTabThemeId = 'coral';
        appState.editorPassword = '1234';
        persistStateToLocal(false);
        updateSaveStatusBadge(`บันทึกในเครื่องเรียบร้อย (เวลา ${formatTimeHHMM()})`, true);
      } catch (err) {
        console.error('Error loading local storage:', err);
        appState.categories = JSON.parse(JSON.stringify(DEFAULT_CATEGORIES));
        appState.words = JSON.parse(JSON.stringify(DEFAULT_WORDS));
        updateSaveStatusBadge('ไม่สามารถเข้าถึงพื้นที่บันทึกของเบราว์เซอร์', false);
      }
    }

    // Save current state to PRIMARY_STORAGE_KEY and maintain 3 rolling Auto-Snapshots
    function persistStateToLocal(createSnapshot = true) {
      try {
        const now = Date.now();
        const payload = {
          version: 3,
          categories: appState.categories,
          words: appState.words,
          allTabThemeId: appState.allTabThemeId,
          editorPassword: appState.editorPassword,
          updatedAt: now
        };

        // Save previous state as an Auto-Snapshot before overwriting PRIMARY_STORAGE_KEY
        if (createSnapshot) {
          const previousRaw = localStorage.getItem(PRIMARY_STORAGE_KEY);
          if (previousRaw) {
            try {
              const prevData = JSON.parse(previousRaw);
              if (prevData && Array.isArray(prevData.words)) {
                let snapshots = [];
                const rawSnaps = localStorage.getItem(SNAPSHOT_STORAGE_KEY);
                if (rawSnaps) {
                  snapshots = JSON.parse(rawSnaps);
                  if (!Array.isArray(snapshots)) snapshots = [];
                }
                snapshots.unshift({
                  snapshotId: 'snap_' + now + '_' + Math.random().toString(36).slice(2, 5),
                  savedAt: prevData.updatedAt || now,
                  wordCount: prevData.words.length,
                  categoryCount: Array.isArray(prevData.categories) ? prevData.categories.length : 0,
                  data: prevData
                });
                // Keep only the 3 most recent snapshots
                snapshots = snapshots.slice(0, 3);
                localStorage.setItem(SNAPSHOT_STORAGE_KEY, JSON.stringify(snapshots));
              }
            } catch (snapErr) {
              console.warn('Snapshot save skipped:', snapErr);
            }
          }
        }

        localStorage.setItem(PRIMARY_STORAGE_KEY, JSON.stringify(payload));
        updateSaveStatusBadge(`บันทึกในเครื่องเรียบร้อย (เวลา ${formatTimeHHMM(now)})`, true);
      } catch (err) {
        console.error('Failed to persist state to localStorage:', err);
        updateSaveStatusBadge('บันทึกข้อมูลไม่สำเร็จ (พื้นที่เต็ม)', false);
        showToast('ไม่สามารถบันทึกข้อมูลลงในเบราว์เซอร์ได้ กรุณาดาวน์โหลดไฟล์ .JSON สำรองไว้', 'error');
      }
    }

    function initApp() {
      loadSafeLocalData();
      updateEditorUI();
      renderCategoryTabs();
      populateCategoryDropdowns();
      applyActiveTheme();
      renderActiveView();
      lucide.createIcons();
    }

    // ==================== 4. VIEWER / EDITOR ACCESS CONTROL ====================
    function openUnlockModal() {
      document.getElementById('editor-password-input').value = '';
      document.getElementById('unlock-error-msg').classList.add('hidden');
      const modal = document.getElementById('unlock-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      setTimeout(() => document.getElementById('editor-password-input').focus(), 50);
    }

    function handleUnlockSubmit(event) {
      event.preventDefault();
      const entered = document.getElementById('editor-password-input').value.trim();
      const errEl = document.getElementById('unlock-error-msg');

      if (entered === appState.editorPassword) {
        appState.isEditor = true;
        closeModal('unlock-modal');
        updateEditorUI();
        applyActiveTheme();
        renderActiveView();
        showToast('ปลดล็อกโหมดแก้ไข (Editor) สำเร็จ!');
      } else {
        errEl.classList.remove('hidden');
        document.getElementById('editor-password-input').select();
      }
    }

    function lockEditorMode() {
      appState.isEditor = false;
      appState.bulkSelectMode = false;
      appState.selectedWordIds.clear();
      updateEditorUI();
      applyActiveTheme();
      renderActiveView();
      showToast('ล็อกกลับเป็นโหมดอ่านอย่างเดียว (Viewer) แล้ว');
    }

    function openChangePasswordModal() {
      if (!appState.isEditor) return;
      document.getElementById('new-editor-password-input').value = appState.editorPassword;
      const modal = document.getElementById('change-password-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      setTimeout(() => document.getElementById('new-editor-password-input').focus(), 50);
    }

    function handleSaveNewPassword(event) {
      event.preventDefault();
      if (!appState.isEditor) return;
      const newPass = document.getElementById('new-editor-password-input').value.trim();
      if (newPass.length < 4) {
        showToast('รหัสผ่านต้องมีอย่างน้อย 4 ตัวอักษร', 'error');
        return;
      }
      appState.editorPassword = newPass;
      persistStateToLocal(true);
      closeModal('change-password-modal');
      showToast(`เปลี่ยนรหัสผ่าน Editor เป็น "${newPass}" เรียบร้อยแล้ว`);
    }

    function updateEditorUI() {
      const unlockBtn = document.getElementById('unlock-editor-btn');
      const editorHeaderActions = document.getElementById('editor-header-actions');
      const addCatBtn = document.getElementById('add-category-btn');
      const bannerTools = document.getElementById('editor-banner-tools');
      const quickAddForm = document.getElementById('quick-add-form');
      const bulkSelectBtn = document.getElementById('bulk-select-btn');
      const bulkActionBar = document.getElementById('bulk-action-bar');
      const roleBadge = document.getElementById('role-banner-badge');

      if (appState.isEditor) {
        unlockBtn.classList.add('hidden');
        editorHeaderActions.classList.remove('hidden');
        editorHeaderActions.classList.add('flex');
        addCatBtn.classList.remove('hidden');
        addCatBtn.classList.add('flex');
        bannerTools.classList.remove('hidden');
        bannerTools.classList.add('flex');
        quickAddForm.classList.remove('hidden');
        quickAddForm.classList.add('grid');
        bulkSelectBtn.classList.remove('hidden');
        bulkSelectBtn.classList.add('flex');

        roleBadge.className = 'text-[11px] font-bold bg-amber-300 text-slate-900 px-2.5 py-0.5 rounded-full flex items-center gap-1 shadow-2xs';
        roleBadge.innerHTML = '<span>✏️ โหมดผู้แก้ไข (Editor)</span>';
      } else {
        unlockBtn.classList.remove('hidden');
        editorHeaderActions.classList.add('hidden');
        editorHeaderActions.classList.remove('flex');
        addCatBtn.classList.add('hidden');
        addCatBtn.classList.remove('flex');
        bannerTools.classList.add('hidden');
        bannerTools.classList.remove('flex');
        quickAddForm.classList.add('hidden');
        quickAddForm.classList.remove('grid');
        bulkSelectBtn.classList.add('hidden');
        bulkSelectBtn.classList.remove('flex');
        bulkActionBar.classList.add('hidden');

        roleBadge.className = 'text-[11px] font-bold bg-white/90 text-slate-800 px-2.5 py-0.5 rounded-full flex items-center gap-1';
        roleBadge.innerHTML = '<span>👁️ โหมดอ่านอย่างเดียว (Viewer)</span>';
      }
    }

    // ==================== 5. TEXT-TO-SPEECH (CHINESE & ENGLISH) & COPY ====================
    function speakText(text, lang, btnEl) {
      if (!text) return;
      try {
        if (!('speechSynthesis' in window)) {
          showToast('เบราว์เซอร์นี้ไม่รองรับการอ่านออกเสียง', 'error');
          return;
        }
        window.speechSynthesis.cancel();
        const utterance = new SpeechSynthesisUtterance(text);
        utterance.lang = lang || 'zh-CN';
        utterance.rate = 0.92;
        if (btnEl) {
          btnEl.classList.add('ring-2', 'ring-amber-400');
          utterance.onend = () => btnEl.classList.remove('ring-2', 'ring-amber-400');
          utterance.onerror = () => btnEl.classList.remove('ring-2', 'ring-amber-400');
        }
        window.speechSynthesis.speak(utterance);
      } catch (e) {
        console.error('Speech synthesis error:', e);
      }
    }

    function copyTextToClipboard(text) {
      if (!text) return;
      const textarea = document.createElement('textarea');
      textarea.value = text;
      textarea.style.position = 'fixed';
      textarea.style.opacity = '0';
      document.body.appendChild(textarea);
      textarea.select();
      try {
        document.execCommand('copy');
        showToast(`คัดลอก "${text}" แล้ว`);
      } catch (err) {
        showToast('ไม่สามารถคัดลอกข้อความได้', 'error');
      }
      document.body.removeChild(textarea);
    }

    // ==================== 6. THEME & CATEGORY MANAGEMENT ====================
    function getThemeById(themeId) {
      return NOTEBOOK_THEMES.find(t => t.id === themeId) || NOTEBOOK_THEMES[0];
    }

    function applyActiveTheme() {
      let themeId = appState.allTabThemeId;
      let catTitle = 'คำศัพท์เทคนิคทั้งหมด (All Terms)';
      let catIcon = '📚';
      const editCatBtn = document.getElementById('edit-cat-btn');

      if (appState.activeCategoryId !== 'all') {
        const cat = appState.categories.find(c => c.id === appState.activeCategoryId);
        if (cat) {
          themeId = cat.themeId;
          catTitle = cat.name;
          catIcon = cat.icon || '🏭';
          if (appState.isEditor) editCatBtn.classList.remove('hidden');
          else editCatBtn.classList.add('hidden');
        } else {
          appState.activeCategoryId = 'all';
          editCatBtn.classList.add('hidden');
        }
      } else {
        editCatBtn.classList.add('hidden');
      }

      const theme = getThemeById(themeId);
      const root = document.documentElement;
      root.style.setProperty('--theme-header-bg', theme.headerBg);
      root.style.setProperty('--theme-header-text', theme.headerText);
      root.style.setProperty('--theme-grid-line', theme.gridLine);
      root.style.setProperty('--theme-paper-bg', theme.paperBg);

      document.getElementById('current-cat-title').textContent = catTitle;
      document.getElementById('current-cat-icon').textContent = catIcon;

      // Render quick theme swatches in the top banner
      const swatchesContainer = document.getElementById('theme-swatches');
      swatchesContainer.innerHTML = NOTEBOOK_THEMES.map(t => `
        <button type="button" onclick="changeCurrentTheme('${t.id}')"
          class="w-4 h-4 rounded-full border transition-transform ${t.id === themeId ? 'scale-125 border-white ring-2 ring-black/30' : 'border-white/70 hover:scale-110'}"
          style="background-color: ${t.headerBg}"
          title="${t.name}">
        </button>
      `).join('');
    }

    async function changeCurrentTheme(themeId) {
      if (!appState.isEditor) return;
      if (appState.activeCategoryId === 'all') {
        appState.allTabThemeId = themeId;
      } else {
        const cat = appState.categories.find(c => c.id === appState.activeCategoryId);
        if (cat) cat.themeId = themeId;
      }
      applyActiveTheme();
      renderCategoryTabs();
      persistStateToLocal(false);
    }

    function selectCategory(catId) {
      appState.activeCategoryId = catId;
      appState.selectedWordIds.clear();
      
      const quickCatSelect = document.getElementById('input-category');
      if (catId !== 'all' && quickCatSelect) {
        quickCatSelect.value = catId;
      }

      if (appState.mainView !== 'notebook') {
        switchMainView('notebook');
        return;
      }

      renderCategoryTabs();
      applyActiveTheme();
      renderTable();
    }

    function renderCategoryTabs() {
      const container = document.getElementById('category-tabs-container');
      const totalCount = appState.words.length;

      let html = `
        <button onclick="selectCategory('all')"
          class="flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition shadow-2xs border-2 whitespace-nowrap ${
            appState.activeCategoryId === 'all'
              ? 'bg-slate-800 text-white border-slate-800'
              : 'bg-white text-slate-700 border-slate-200 hover:border-slate-300'
          }">
          <span>📚 ทั้งหมด</span>
          <span class="px-1.5 py-0.2 rounded-full text-[11px] ${appState.activeCategoryId === 'all' ? 'bg-white/20 text-white' : 'bg-slate-100 text-slate-600'}">${totalCount}</span>
        </button>
      `;

      appState.categories.forEach(cat => {
        const count = appState.words.filter(w => w.categoryId === cat.id).length;
        const theme = getThemeById(cat.themeId);
        const isActive = appState.activeCategoryId === cat.id;

        html += `
          <button onclick="selectCategory('${cat.id}')"
            style="${isActive ? `background-color: ${theme.headerBg}; color: ${theme.headerText}; border-color: ${theme.headerBg};` : `border-bottom: 3px solid ${theme.headerBg};`}"
            class="flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition shadow-2xs whitespace-nowrap ${
              isActive
                ? 'shadow-sm scale-[1.02]'
                : 'bg-white text-slate-700 border border-slate-200 hover:bg-slate-50'
            }">
            <span>${cat.icon || '📁'} ${escapeHtml(cat.name)}</span>
            <span class="px-1.5 py-0.2 rounded-full text-[11px] ${isActive ? 'bg-black/15' : 'bg-slate-100 text-slate-600'}">${count}</span>
          </button>
        `;
      });

      container.innerHTML = html;
    }

    function populateCategoryDropdowns() {
      const optionsHtml = appState.categories.map(c =>
        `<option value="${c.id}">${c.icon || '📁'} ${escapeHtml(c.name)}</option>`
      ).join('');

      const ids = ['input-category', 'import-category-select', 'edit-word-category', 'bulk-target-category'];
      ids.forEach(id => {
        const el = document.getElementById(id);
        if (el) {
          const prevVal = el.value;
          el.innerHTML = optionsHtml;
          if (prevVal && appState.categories.some(c => c.id === prevVal)) {
            el.value = prevVal;
          } else if (appState.activeCategoryId !== 'all') {
            el.value = appState.activeCategoryId;
          }
        }
      });
    }

    function openCategoryModal(editCat = null) {
      if (!appState.isEditor) return;
      const modal = document.getElementById('category-modal');
      const titleEl = document.getElementById('cat-modal-title');
      const idInput = document.getElementById('edit-cat-id');
      const nameInput = document.getElementById('cat-name-input');
      const deleteBtn = document.getElementById('delete-cat-btn');

      if (editCat) {
        titleEl.textContent = 'แก้ไขหมวดหมู่';
        idInput.value = editCat.id;
        nameInput.value = editCat.name;
        selectedModalIcon = editCat.icon || '🏭';
        selectedModalTheme = editCat.themeId || 'coral';
        if (appState.categories.length > 1) {
          deleteBtn.classList.remove('hidden');
        } else {
          deleteBtn.classList.add('hidden');
        }
      } else {
        titleEl.textContent = 'เพิ่มหมวดหมู่คำศัพท์เทคนิค';
        idInput.value = '';
        nameInput.value = '';
        selectedModalIcon = CATEGORY_ICONS[appState.categories.length % CATEGORY_ICONS.length];
        selectedModalTheme = NOTEBOOK_THEMES[appState.categories.length % NOTEBOOK_THEMES.length].id;
        deleteBtn.classList.add('hidden');
      }

      renderCategoryModalPickers();
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      setTimeout(() => nameInput.focus(), 50);
    }

    function openEditCurrentCategory() {
      const cat = appState.categories.find(c => c.id === appState.activeCategoryId);
      if (cat) openCategoryModal(cat);
    }

    function renderCategoryModalPickers() {
      document.getElementById('cat-icon-picker').innerHTML = CATEGORY_ICONS.map(icon => `
        <button type="button" onclick="selectModalIcon('${icon}')"
          class="w-9 h-9 rounded-xl text-lg flex items-center justify-center border-2 transition ${
            selectedModalIcon === icon ? 'border-amber-500 bg-amber-50 scale-105' : 'border-slate-200 hover:bg-slate-50'
          }">
          ${icon}
        </button>
      `).join('');

      document.getElementById('cat-theme-picker').innerHTML = NOTEBOOK_THEMES.map(t => `
        <button type="button" onclick="selectModalTheme('${t.id}')"
          style="background-color: ${t.headerBg}; color: ${t.headerText};"
          class="py-2 px-2 rounded-xl text-[11px] font-bold border-2 transition truncate ${
            selectedModalTheme === t.id ? 'border-slate-900 scale-105 shadow-sm' : 'border-transparent opacity-85 hover:opacity-100'
          }">
          ${t.name.split(' ')[0]}
        </button>
      `).join('');
    }

    function selectModalIcon(icon) {
      selectedModalIcon = icon;
      renderCategoryModalPickers();
    }

    function selectModalTheme(themeId) {
      selectedModalTheme = themeId;
      renderCategoryModalPickers();
    }

    async function saveCategory(event) {
      event.preventDefault();
      if (!appState.isEditor) return;
      const id = document.getElementById('edit-cat-id').value;
      const name = document.getElementById('cat-name-input').value.trim();
      if (!name) return;

      if (id) {
        const cat = appState.categories.find(c => c.id === id);
        if (cat) {
          cat.name = name;
          cat.icon = selectedModalIcon;
          cat.themeId = selectedModalTheme;
        }
        showToast('บันทึกการแก้ไขหมวดหมู่แล้ว');
      } else {
        const newCat = {
          id: 'cat_' + Date.now(),
          name,
          icon: selectedModalIcon,
          themeId: selectedModalTheme
        };
        appState.categories.push(newCat);
        appState.activeCategoryId = newCat.id;
        showToast(`สร้างหมวดหมู่ "${name}" เรียบร้อย`);
      }

      closeModal('category-modal');
      renderCategoryTabs();
      populateCategoryDropdowns();
      applyActiveTheme();
      renderActiveView();
      persistStateToLocal(true);
    }

    function openDeleteCategoryOptions() {
      if (!appState.isEditor) return;
      const id = document.getElementById('edit-cat-id').value;
      if (!id || appState.categories.length <= 1) return;

      const cat = appState.categories.find(c => c.id === id);
      const otherCats = appState.categories.filter(c => c.id !== id);
      const wordCount = appState.words.filter(w => w.categoryId === id).length;

      document.getElementById('del-cat-name-label').textContent = cat.name;
      document.getElementById('del-cat-word-count').textContent = wordCount;

      const fallbackSelect = document.getElementById('del-cat-fallback-select');
      fallbackSelect.innerHTML = otherCats.map(c =>
        `<option value="${c.id}">${c.icon || '📁'} ${escapeHtml(c.name)}</option>`
      ).join('');

      // Reset radio to 'move' by default
      const moveRadio = document.querySelector('input[name="del-cat-mode"][value="move"]');
      if (moveRadio) moveRadio.checked = true;

      const modal = document.getElementById('delete-cat-options-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    async function confirmDeleteCategory() {
      if (!appState.isEditor) return;
      const id = document.getElementById('edit-cat-id').value;
      if (!id || appState.categories.length <= 1) return;
    function confirmDeleteCategory() {
      if (!appState.isEditor) return;
      const id = document.getElementById('edit-cat-id').value;
      if (!id || appState.categories.length <= 1) return;

      const modeEl = document.querySelector('input[name="del-cat-mode"]:checked');
      const mode = modeEl ? modeEl.value : 'move';
      const fallbackCatId = document.getElementById('del-cat-fallback-select').value;
      const affectedWords = appState.words.filter(w => w.categoryId === id);

      closeModal('delete-cat-options-modal');
      closeModal('category-modal');

      if (mode === 'purge') {
        const count = affectedWords.length;
        appState.words = appState.words.filter(w => w.categoryId !== id);
        showToast(`ลบหมวดหมู่และคำศัพท์ ${count} คำเรียบร้อยแล้ว`);
      } else {
        affectedWords.forEach(w => {
          w.categoryId = fallbackCatId;
        });
        const targetCat = appState.categories.find(c => c.id === fallbackCatId);
        showToast(`ลบหมวดหมู่และย้ายคำศัพท์ไปที่ "${targetCat ? targetCat.name : ''}" แล้ว`);
      }

      appState.categories = appState.categories.filter(c => c.id !== id);
      appState.activeCategoryId = 'all';
      persistStateToLocal(true);

      renderCategoryTabs();
      populateCategoryDropdowns();
      applyActiveTheme();
      renderActiveView();
    }

    // ==================== 7. VIEW SWITCHER (NOTEBOOK VIEW VS SUMMARY VIEW) ====================
    function switchMainView(viewName) {
      appState.mainView = viewName;
      const nbBtn = document.getElementById('view-btn-notebook');
      const sumBtn = document.getElementById('view-btn-summary');
      const nbSheet = document.getElementById('notebook-sheet');
      const sumContainer = document.getElementById('summary-view-container');
      const catBarWrapper = document.getElementById('category-bar-wrapper');

      if (viewName === 'notebook') {
        nbBtn.className = 'flex items-center gap-1.5 px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-bold transition bg-slate-800 text-white shadow-2xs';
        sumBtn.className = 'flex items-center gap-1.5 px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-bold transition text-slate-600 hover:text-slate-900';
        nbSheet.classList.remove('hidden');
        sumContainer.classList.add('hidden');
        catBarWrapper.classList.remove('hidden');
        renderCategoryTabs();
        applyActiveTheme();
        renderTable();
      } else {
        sumBtn.className = 'flex items-center gap-1.5 px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-bold transition bg-slate-800 text-white shadow-2xs';
        nbBtn.className = 'flex items-center gap-1.5 px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-bold transition text-slate-600 hover:text-slate-900';
        nbSheet.classList.add('hidden');
        sumContainer.classList.remove('hidden');
        catBarWrapper.classList.add('hidden');
        document.getElementById('summary-search-input').value = document.getElementById('search-input').value;
        renderSummaryView();
      }
      lucide.createIcons();
    }

    function switchSummarySubMode(subMode) {
      appState.summarySubMode = subMode;
      const cardsBtn = document.getElementById('subview-cards-btn');
      const azBtn = document.getElementById('subview-az-btn');
      const azSortOptions = document.getElementById('az-sort-options');
      const azJumpBar = document.getElementById('az-jump-bar');

      if (subMode === 'cards') {
        cardsBtn.className = 'flex items-center gap-1.5 px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-bold transition bg-white text-slate-800 shadow-2xs';
        azBtn.className = 'flex items-center gap-1.5 px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-bold transition text-slate-600 hover:text-slate-900';
        azSortOptions.classList.add('hidden');
        azSortOptions.classList.remove('flex');
        azJumpBar.classList.add('hidden');
        azJumpBar.classList.remove('flex');
      } else {
        azBtn.className = 'flex items-center gap-1.5 px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-bold transition bg-white text-slate-800 shadow-2xs';
        cardsBtn.className = 'flex items-center gap-1.5 px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-bold transition text-slate-600 hover:text-slate-900';
        azSortOptions.classList.remove('hidden');
        azSortOptions.classList.add('flex');
        azJumpBar.classList.remove('hidden');
        azJumpBar.classList.add('flex');
      }
      renderSummaryView();
      lucide.createIcons();
    }

    function syncSummarySearch(val) {
      document.getElementById('search-input').value = val;
      renderSummaryView();
    }

    function renderActiveView() {
      if (appState.mainView === 'summary') {
        renderSummaryView();
      } else {
        renderTable();
      }
    }

    // ==================== 8. DICTIONARY CRUD & NOTEBOOK TABLE RENDERING ====================
    function handleQuickAdd(event) {
      event.preventDefault();
      if (!appState.isEditor) return;

      const chineseEl = document.getElementById('input-chinese');
      const pinyinEl = document.getElementById('input-pinyin');
      const englishEl = document.getElementById('input-english');
      const thaiEl = document.getElementById('input-thai');
      const catEl = document.getElementById('input-category');
      const descEl = document.getElementById('input-desc');

      const chinese = chineseEl.value.trim();
      const thai = thaiEl.value.trim();
      if (!chinese || !thai) return;

      const newWord = {
        id: 'w_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6),
        chinese,
        pinyin: pinyinEl.value.trim(),
        english: englishEl.value.trim(),
        thai,
        categoryId: catEl.value || appState.categories[0].id,
        description: descEl.value.trim(),
        createdAt: Date.now()
      };

      appState.words.unshift(newWord);
      chineseEl.value = '';
      pinyinEl.value = '';
      englishEl.value = '';
      thaiEl.value = '';
      descEl.value = '';
      chineseEl.focus();

      persistStateToLocal(true);
      renderCategoryTabs();
      renderActiveView();
      showToast(`เพิ่มคำศัพท์ "${chinese}" และบันทึกในเครื่องแล้ว`);
    }

    function getFilteredWords(ignoreCategoryFilter = false) {
      const searchQuery = document.getElementById('search-input').value.trim().toLowerCase();
      const clearBtn = document.getElementById('clear-search-btn');
      if (clearBtn) {
        if (searchQuery) clearBtn.classList.remove('hidden');
        else clearBtn.classList.add('hidden');
      }

      return appState.words.filter(word => {
        if (!ignoreCategoryFilter && appState.activeCategoryId !== 'all' && word.categoryId !== appState.activeCategoryId) {
          return false;
        }
        if (searchQuery) {
          const haystack = `${word.chinese} ${word.pinyin || ''} ${word.english || ''} ${word.thai} ${word.description || ''}`.toLowerCase();
          return haystack.includes(searchQuery);
        }
        return true;
      });
    }

    function renderTable() {
      const tbody = document.getElementById('vocab-tbody');
      const filteredWords = getFilteredWords(false);

      document.getElementById('word-count-badge').textContent = `${filteredWords.length} คำ`;
      document.getElementById('footer-summary-text').textContent = `พจนานุกรมคำศัพท์ทางเทคนิค • แสดง ${filteredWords.length} จากทั้งหมด ${appState.words.length} รายการ`;

      const thBulk = document.getElementById('th-bulk');
      if (appState.isEditor && appState.bulkSelectMode) {
        thBulk.classList.remove('hidden');
      } else {
        thBulk.classList.add('hidden');
      }

      if (filteredWords.length === 0) {
        tbody.innerHTML = `
          <tr>
            <td colspan="7" class="py-12 px-4 text-center">
              <div class="max-w-md mx-auto space-y-2">
                <div class="text-4xl">📖</div>
                <p class="font-bold text-slate-700 text-base">ไม่พบคำศัพท์ในหมวดหมู่นี้</p>
                <p class="text-xs text-slate-500">
                  ${appState.isEditor
                    ? 'พิมพ์คำศัพท์ภาษาจีน พินอิน ภาษาอังกฤษ และคำแปลไทยในช่องด้านบน หรือกด "นำเข้าไฟล์ / Excel" เพื่อเพิ่มคำศัพท์'
                    : 'ลองเปลี่ยนคำค้นหา หรือเลือกดูคำศัพท์ในหมวดหมู่อื่นด้านบน'}
                </p>
              </div>
            </td>
          </tr>
        `;
        return;
      }

      let rowsHtml = '';
      filteredWords.forEach((word, index) => {
        const cat = appState.categories.find(c => c.id === word.categoryId);
        const catTheme = cat ? getThemeById(cat.themeId) : NOTEBOOK_THEMES[0];
        const isChecked = appState.selectedWordIds.has(word.id);
        const safeChineseAttr = escapeHtml(word.chinese).replace(/'/g, "\\'");
        const safeEnglishAttr = escapeHtml(word.english || '').replace(/'/g, "\\'");

        rowsHtml += `
          <tr class="group hover:bg-black/[0.025] transition-colors">
            ${appState.isEditor && appState.bulkSelectMode ? `
              <td class="py-3 px-2 text-center">
                <input type="checkbox" ${isChecked ? 'checked' : ''} onchange="toggleSelectWord('${word.id}', this.checked)"
                  class="w-4 h-4 rounded text-amber-600 focus:ring-amber-500 cursor-pointer" />
              </td>
            ` : ''}

            <!-- 1. NO. -->
            <td class="py-3 px-2 text-center font-mono text-xs sm:text-sm font-bold text-slate-400 double-divider-right">
              ${index + 1}
            </td>

            <!-- 2. CHINESE (中文) + TTS Speaker + Copy -->
            <td class="py-3 px-3 double-divider-right">
              <div class="flex items-center justify-between gap-1.5">
                <span class="font-chinese text-base sm:text-lg font-bold text-slate-900 tracking-wide leading-snug">
                  ${escapeHtml(word.chinese)}
                </span>
                <div class="flex items-center gap-1 flex-shrink-0 no-print">
                  <button type="button" onclick="speakText('${safeChineseAttr}', 'zh-CN', this)"
                    class="p-1.5 rounded-lg bg-white/80 hover:bg-amber-100 text-slate-600 hover:text-amber-700 border border-slate-200/80 shadow-2xs transition active:scale-90"
                    title="ฟังเสียงอ่านภาษาจีน">
                    <i data-lucide="volume-2" class="w-3.5 h-3.5"></i>
                  </button>
                  <button type="button" onclick="copyTextToClipboard('${safeChineseAttr}')"
                    class="p-1.5 rounded-lg bg-white/80 hover:bg-slate-100 text-slate-400 hover:text-slate-700 border border-slate-200/80 opacity-80 sm:opacity-0 group-hover:opacity-100 transition"
                    title="คัดลอกตัวอักษรจีน">
                    <i data-lucide="copy" class="w-3 h-3"></i>
                  </button>
                </div>
              </div>
              ${appState.activeCategoryId === 'all' && cat ? `
                <span class="inline-flex items-center gap-1 mt-1.5 px-2 py-0.5 rounded-md text-[10px] font-semibold"
                  style="background-color: ${catTheme.headerBg}28; color: #334155;">
                  ${cat.icon || '📁'} ${escapeHtml(cat.name)}
                </span>
              ` : ''}
            </td>

            <!-- 3. PINYIN -->
            <td class="py-3 px-3 text-slate-700 font-medium text-xs sm:text-sm double-divider-right">
              ${word.pinyin ? escapeHtml(word.pinyin) : '<span class="text-slate-300">-</span>'}
            </td>

            <!-- 4. ENGLISH + TTS Speaker -->
            <td class="py-3 px-3 double-divider-right">
              ${word.english ? `
                <div class="flex items-center justify-between gap-1.5">
                  <span class="font-semibold text-blue-950 text-xs sm:text-sm leading-snug">
                    ${escapeHtml(word.english)}
                  </span>
                  <button type="button" onclick="speakText('${safeEnglishAttr}', 'en-US', this)"
                    class="p-1 rounded-lg bg-white/80 hover:bg-blue-100 text-slate-500 hover:text-blue-700 border border-slate-200/80 flex-shrink-0 no-print transition active:scale-90"
                    title="ฟังเสียงอ่านภาษาอังกฤษ">
                    <i data-lucide="volume-2" class="w-3.5 h-3.5"></i>
                  </button>
                </div>
              ` : '<span class="text-slate-300">-</span>'}
            </td>

            <!-- 5. THAI MEANING -->
            <td class="py-3 px-3 text-slate-900 font-bold text-xs sm:text-sm leading-snug double-divider-right">
              ${escapeHtml(word.thai)}
            </td>

            <!-- 6. TECHNICAL DESCRIPTION / CONTEXT + Editor Actions -->
            <td class="py-3 px-3">
              <div class="flex items-start justify-between gap-2">
                <p class="text-xs sm:text-sm text-slate-600 break-words leading-relaxed flex-1">
                  ${word.description ? escapeHtml(word.description) : '<span class="text-slate-300 italic">-</span>'}
                </p>

                ${appState.isEditor ? `
                  <div class="flex items-center gap-1 opacity-85 sm:opacity-0 group-hover:opacity-100 transition-opacity no-print flex-shrink-0">
                    <button onclick="openEditWordModal('${word.id}')" class="p-1.5 text-slate-400 hover:text-amber-600 hover:bg-amber-50 rounded-lg transition" title="แก้ไขคำศัพท์">
                      <i data-lucide="pencil" class="w-3.5 h-3.5"></i>
                    </button>
                    <button onclick="deleteWord('${word.id}')" class="p-1.5 text-slate-400 hover:text-rose-600 hover:bg-rose-50 rounded-lg transition" title="ลบคำศัพท์">
                      <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                    </button>
                  </div>
                ` : ''}
              </div>
            </td>
          </tr>
        `;
      });

      // Blank ruled rows at bottom to preserve authentic notebook grid aesthetic
      const minRows = 8;
      if (filteredWords.length < minRows) {
        for (let i = filteredWords.length; i < minRows; i++) {
          rowsHtml += `
            <tr class="h-11 select-none">
              ${appState.isEditor && appState.bulkSelectMode ? '<td></td>' : ''}
              <td class="text-center font-mono text-xs text-slate-300 double-divider-right">${i + 1}</td>
              <td class="double-divider-right"></td>
              <td class="double-divider-right"></td>
              <td class="double-divider-right"></td>
              <td class="double-divider-right"></td>
              <td></td>
            </tr>
          `;
        }
      }

      tbody.innerHTML = rowsHtml;
      lucide.createIcons();
    }

    // ==================== 9. SUMMARY VIEW RENDERING (CARDS GRID & A-Z MASTER LIST) ====================
    function normalizeForAZSort(str) {
      if (!str) return 'zzz';
      // Remove tone marks from Pinyin so ā, á, ǎ, à sort under A cleanly
      return str.normalize('NFD').replace(/[\u0300-\u036f]/g, '').trim().toLowerCase();
    }

    function renderSummaryView() {
      const container = document.getElementById('summary-content-area');
      const allFiltered = getFilteredWords(true);
      document.getElementById('summary-total-badge').textContent = allFiltered.length;

      if (appState.summarySubMode === 'cards') {
        renderSummaryCategoryCards(container, allFiltered);
      } else {
        renderSummaryAZList(container, allFiltered);
      }
      lucide.createIcons();
    }

    // Sub-view A: Pastel Category Cards Grid (Matches the reference poster layout)
    function renderSummaryCategoryCards(container, filteredWords) {
      if (appState.categories.length === 0) {
        container.innerHTML = `<div class="p-8 text-center text-slate-500 bg-white rounded-2xl">ยังไม่มีหมวดหมู่คำศัพท์</div>`;
        return;
      }

      let runningNumber = 1;
      let cardsHtml = `<div class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-4 sm:gap-5">`;

      appState.categories.forEach(cat => {
        const catWords = filteredWords.filter(w => w.categoryId === cat.id);
        // Sort alphabetically by English inside each card for clean reference
        catWords.sort((a, b) => normalizeForAZSort(a.english || a.pinyin).localeCompare(normalizeForAZSort(b.english || b.pinyin)));

        const theme = getThemeById(cat.themeId);

        let listRowsHtml = '';
        if (catWords.length === 0) {
          listRowsHtml = `<div class="py-8 text-center text-xs text-slate-400">ไม่มีคำศัพท์ที่ตรงกับคำค้นหาในหมวดนี้</div>`;
        } else {
          listRowsHtml = catWords.map(w => {
            const num = runningNumber++;
            return `
              <div onclick="openWordDetailModal('${w.id}')"
                class="group px-3.5 py-2.5 hover:bg-black/[0.03] border-b border-dashed border-slate-200/80 last:border-none cursor-pointer transition flex items-start gap-2.5">
                <span class="font-mono text-xs font-bold text-slate-400 w-6 flex-shrink-0 pt-0.5">${num}.</span>
                <div class="flex-1 min-w-0 grid grid-cols-12 gap-1.5 items-baseline">
                  <div class="col-span-5">
                    <div class="font-chinese font-bold text-slate-900 text-sm leading-tight truncate" title="${escapeHtml(w.chinese)}">
                      ${escapeHtml(w.chinese)}
                    </div>
                    <div class="text-[11px] text-slate-500 truncate">${escapeHtml(w.pinyin || '')}</div>
                  </div>
                  <div class="col-span-4 text-xs font-bold text-blue-900 leading-tight break-words">
                    ${escapeHtml(w.english || '-')}
                  </div>
                  <div class="col-span-3 text-xs font-semibold text-slate-700 leading-tight text-right break-words">
                    ${escapeHtml(w.thai)}
                  </div>
                </div>
              </div>
            `;
          }).join('');
        }

        cardsHtml += `
          <div class="summary-card-box rounded-3xl overflow-hidden shadow-sm transition hover:shadow-md flex flex-col"
            style="background-color: ${theme.paperBg}; border: 3px solid ${theme.headerBg}88;">
            
            <!-- Pastel Rounded Card Header -->
            <div onclick="selectCategory('${cat.id}')"
              style="background-color: ${theme.headerBg}; color: ${theme.headerText};"
              class="px-4 py-2.5 flex items-center justify-between cursor-pointer hover:opacity-95 transition"
              title="คลิกเพื่อเปิดดูหมวดหมู่นี้แบบเต็มหน้า">
              <div class="flex items-center gap-2 font-extrabold text-sm sm:text-base">
                <span>${cat.icon || '📁'}</span>
                <span>${escapeHtml(cat.name)}</span>
              </div>
              <span class="text-xs font-bold bg-black/15 px-2.5 py-0.5 rounded-full">
                ${catWords.length} คำ
              </span>
            </div>

            <!-- Compact Column Sub-header -->
            <div class="px-3.5 py-1.5 bg-white/70 border-b border-slate-200/70 text-[10px] font-bold text-slate-500 flex items-center gap-2.5">
              <span class="w-6">#</span>
              <div class="flex-1 grid grid-cols-12 gap-1.5">
                <span class="col-span-5">中文 / Pinyin</span>
                <span class="col-span-4">English</span>
                <span class="col-span-3 text-right">ภาษาไทย</span>
              </div>
            </div>

            <!-- Word Rows inside Card -->
            <div class="divide-y divide-transparent flex-1 bg-white/45">
              ${listRowsHtml}
            </div>
          </div>
        `;
      });

      cardsHtml += `</div>`;
      container.innerHTML = cardsHtml;
    }

    // Sub-view B: A-Z Master Alphabetical List across all categories
    function renderSummaryAZList(container, filteredWords) {
      const sortBy = document.getElementById('az-sort-by').value || 'english';
      const jumpBar = document.getElementById('az-jump-bar');

      const sorted = [...filteredWords].sort((a, b) => {
        const valA = normalizeForAZSort(sortBy === 'pinyin' ? (a.pinyin || a.english) : (a.english || a.pinyin));
        const valB = normalizeForAZSort(sortBy === 'pinyin' ? (b.pinyin || b.english) : (b.english || b.pinyin));
        return valA.localeCompare(valB);
      });

      // Group by First Letter (A-Z or #)
      const groups = {};
      sorted.forEach(w => {
        const keyStr = normalizeForAZSort(sortBy === 'pinyin' ? (w.pinyin || w.english) : (w.english || w.pinyin));
        const firstChar = keyStr.charAt(0).toUpperCase();
        const letter = /^[A-Z]$/.test(firstChar) ? firstChar : '#';
        if (!groups[letter]) groups[letter] = [];
        groups[letter].push(w);
      });

      const alphabet = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ#'.split('');
      jumpBar.innerHTML = alphabet.map(char => {
        const hasItems = !!groups[char];
        return `
          <button type="button" ${hasItems ? `onclick="scrollToAZSection('${char}')"` : 'disabled'}
            class="w-7 h-7 rounded-lg text-xs font-extrabold transition ${
              hasItems
                ? 'bg-indigo-50 hover:bg-indigo-600 text-indigo-700 hover:text-white border border-indigo-200 cursor-pointer'
                : 'bg-slate-50 text-slate-300 cursor-default'
            }">
            ${char}
          </button>
        `;
      }).join('');

      if (sorted.length === 0) {
        container.innerHTML = `
          <div class="bg-white rounded-2xl p-12 text-center border border-slate-200">
            <div class="text-4xl mb-2">🔍</div>
            <p class="font-bold text-slate-700">ไม่พบคำศัพท์ที่ตรงกับคำค้นหา</p>
          </div>
        `;
        return;
      }

      let globalIdx = 1;
      let html = `<div class="space-y-4">`;

      alphabet.forEach(letter => {
        if (!groups[letter]) return;
        const items = groups[letter];

        html += `
          <div id="az-group-${letter}" class="bg-white rounded-2xl border-2 border-slate-200/80 shadow-2xs overflow-hidden">
            <div class="px-4 py-2 bg-slate-800 text-white flex items-center justify-between">
              <div class="flex items-center gap-2">
                <span class="w-7 h-7 rounded-lg bg-amber-400 text-slate-900 font-extrabold flex items-center justify-center text-sm">${letter}</span>
                <span class="text-xs sm:text-sm font-bold">หมวดตัวอักษร ${letter}</span>
              </div>
              <span class="text-xs text-slate-300">${items.length} คำ</span>
            </div>

            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse text-xs sm:text-sm">
                <thead class="bg-slate-50 text-slate-500 font-bold border-b border-slate-200 text-[11px]">
                  <tr>
                    <th class="py-2 px-3 w-12 text-center">NO.</th>
                    <th class="py-2 px-3 w-1/5">ภาษาอังกฤษ (EN)</th>
                    <th class="py-2 px-3 w-1/5">ภาษาจีน (中文)</th>
                    <th class="py-2 px-3 w-1/6">พินอิน (Pinyin)</th>
                    <th class="py-2 px-3 w-1/5">ความหมายไทย</th>
                    <th class="py-2 px-3">คำอธิบาย & หมวดหมู่</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-100">
                  ${items.map(w => {
                    const cat = appState.categories.find(c => c.id === w.categoryId);
                    const theme = cat ? getThemeById(cat.themeId) : NOTEBOOK_THEMES[0];
                    const safeZh = escapeHtml(w.chinese).replace(/'/g, "\\'");
                    const safeEn = escapeHtml(w.english || '').replace(/'/g, "\\'");
                    return `
                      <tr class="hover:bg-amber-50/40 transition">
                        <td class="py-2.5 px-3 text-center font-mono text-xs text-slate-400 font-bold">${globalIdx++}</td>
                        <td class="py-2.5 px-3 font-bold text-blue-950">
                          <div class="flex items-center gap-1.5">
                            <span>${escapeHtml(w.english || '-')}</span>
                            ${w.english ? `
                              <button onclick="speakText('${safeEn}', 'en-US', this)" class="p-1 text-slate-400 hover:text-blue-600 rounded no-print" title="ฟังเสียงอังกฤษ">
                                <i data-lucide="volume-2" class="w-3.5 h-3.5"></i>
                              </button>
                            ` : ''}
                          </div>
                        </td>
                        <td class="py-2.5 px-3 font-chinese font-bold text-base text-slate-900">
                          <div class="flex items-center gap-1.5">
                            <span>${escapeHtml(w.chinese)}</span>
                            <button onclick="speakText('${safeZh}', 'zh-CN', this)" class="p-1 text-slate-400 hover:text-amber-600 rounded no-print" title="ฟังเสียงจีน">
                              <i data-lucide="volume-2" class="w-3.5 h-3.5"></i>
                            </button>
                          </div>
                        </td>
                        <td class="py-2.5 px-3 text-slate-600">${escapeHtml(w.pinyin || '-')}</td>
                        <td class="py-2.5 px-3 font-bold text-slate-800">${escapeHtml(w.thai)}</td>
                        <td class="py-2.5 px-3 text-slate-600">
                          <div class="flex flex-wrap items-center justify-between gap-1.5">
                            <span>${escapeHtml(w.description || '-')}</span>
                            ${cat ? `
                              <span class="inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[10px] font-bold"
                                style="background-color: ${theme.headerBg}30; color: #1E293B;">
                                ${cat.icon || '📁'} ${escapeHtml(cat.name)}
                              </span>
                            ` : ''}
                          </div>
                        </td>
                      </tr>
                    `;
                  }).join('')}
                </tbody>
              </table>
            </div>
          </div>
        `;
      });

      html += `</div>`;
      container.innerHTML = html;
    }

    function scrollToAZSection(letter) {
      const el = document.getElementById(`az-group-${letter}`);
      if (el) {
        el.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
    }

    function openWordDetailModal(wordId) {
      const word = appState.words.find(w => w.id === wordId);
      if (!word) return;

      const cat = appState.categories.find(c => c.id === word.categoryId);
      const theme = cat ? getThemeById(cat.themeId) : NOTEBOOK_THEMES[0];

      const headerEl = document.getElementById('detail-modal-header');
      headerEl.style.backgroundColor = theme.headerBg;
      headerEl.style.color = theme.headerText;

      document.getElementById('detail-modal-cat').textContent = cat ? `${cat.icon || '📁'} ${cat.name}` : 'คำศัพท์เทคนิค';
      document.getElementById('detail-chinese').textContent = word.chinese;
      document.getElementById('detail-pinyin').textContent = word.pinyin || '-';
      document.getElementById('detail-english').textContent = word.english || '-';
      document.getElementById('detail-thai').textContent = word.thai;
      document.getElementById('detail-desc').textContent = word.description || 'ไม่มีคำอธิบายเพิ่มเติม';

      document.getElementById('detail-speak-zh-btn').onclick = function() { speakText(word.chinese, 'zh-CN', this); };
      document.getElementById('detail-speak-en-btn').onclick = function() { speakText(word.english, 'en-US', this); };

      const modal = document.getElementById('word-detail-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      lucide.createIcons();
    }

    function deleteWord(wordId) {
      if (!appState.isEditor) return;
      const word = appState.words.find(w => w.id === wordId);
      if (!word) return;

      showConfirm(
        'ลบคำศัพท์',
        `ต้องการลบคำว่า "${word.chinese} (${word.thai})" ออกจากพจนานุกรมใช่หรือไม่?`,
        () => {
          appState.words = appState.words.filter(w => w.id !== wordId);
          appState.selectedWordIds.delete(wordId);
          persistStateToLocal(true);
          renderCategoryTabs();
          renderActiveView();
          showToast('ลบคำศัพท์เรียบร้อยแล้ว');
        }
      );
    }

    function openEditWordModal(wordId) {
      if (!appState.isEditor) return;
      const word = appState.words.find(w => w.id === wordId);
      if (!word) return;

      populateCategoryDropdowns();
      document.getElementById('edit-word-id').value = word.id;
      document.getElementById('edit-word-chinese').value = word.chinese;
      document.getElementById('edit-word-pinyin').value = word.pinyin || '';
      document.getElementById('edit-word-english').value = word.english || '';
      document.getElementById('edit-word-thai').value = word.thai;
      document.getElementById('edit-word-category').value = word.categoryId;
      document.getElementById('edit-word-desc').value = word.description || '';

      const modal = document.getElementById('edit-word-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function saveEditedWord(event) {
      event.preventDefault();
      if (!appState.isEditor) return;
      const id = document.getElementById('edit-word-id').value;
      const word = appState.words.find(w => w.id === id);
      if (!word) return;

      word.chinese = document.getElementById('edit-word-chinese').value.trim();
      word.pinyin = document.getElementById('edit-word-pinyin').value.trim();
      word.english = document.getElementById('edit-word-english').value.trim();
      word.thai = document.getElementById('edit-word-thai').value.trim();
      word.categoryId = document.getElementById('edit-word-category').value;
      word.description = document.getElementById('edit-word-desc').value.trim();

      persistStateToLocal(true);
      closeModal('edit-word-modal');
      renderCategoryTabs();
      renderActiveView();
      showToast('บันทึกการแก้ไขคำศัพท์แล้ว');
    }

    function clearSearch() {
      const searchEl = document.getElementById('search-input');
      const sumSearchEl = document.getElementById('summary-search-input');
      if (searchEl) searchEl.value = '';
      if (sumSearchEl) sumSearchEl.value = '';
      renderActiveView();
    }

    // ==================== 10. BULK SELECTION & CATEGORY MOVE ====================
    function toggleBulkSelectMode() {
      if (!appState.isEditor) return;
      appState.bulkSelectMode = !appState.bulkSelectMode;
      appState.selectedWordIds.clear();

      const bar = document.getElementById('bulk-action-bar');
      const btn = document.getElementById('bulk-select-btn');
      if (appState.bulkSelectMode) {
        populateCategoryDropdowns();
        bar.classList.remove('hidden');
        bar.classList.add('flex');
        btn.classList.add('bg-amber-100', 'border-amber-400', 'text-amber-900');
      } else {
        bar.classList.add('hidden');
        bar.classList.remove('flex');
        btn.classList.remove('bg-amber-100', 'border-amber-400', 'text-amber-900');
      }
      updateSelectedCountUI();
      renderTable();
    }

    function toggleSelectWord(wordId, checked) {
      if (checked) {
        appState.selectedWordIds.add(wordId);
      } else {
        appState.selectedWordIds.delete(wordId);
      }
      updateSelectedCountUI();
    }

    function toggleSelectAllVisible(checked) {
      const visibleWords = getFilteredWords(false);
      visibleWords.forEach(w => {
        if (checked) appState.selectedWordIds.add(w.id);
        else appState.selectedWordIds.delete(w.id);
      });
      updateSelectedCountUI();
      renderTable();
    }

    function updateSelectedCountUI() {
      const countEl = document.getElementById('selected-count');
      if (countEl) countEl.textContent = appState.selectedWordIds.size;
      const selectAllCb = document.getElementById('select-all-checkbox');
      if (selectAllCb) {
        const visibleWords = getFilteredWords(false);
        selectAllCb.checked = visibleWords.length > 0 && visibleWords.every(w => appState.selectedWordIds.has(w.id));
      }
    }

    function bulkMoveSelected() {
      if (!appState.isEditor) return;
      if (appState.selectedWordIds.size === 0) {
        showToast('กรุณาติ๊กเลือกคำศัพท์ที่ต้องการย้ายก่อน', 'error');
        return;
      }
      const targetCatId = document.getElementById('bulk-target-category').value;
      const targetCat = appState.categories.find(c => c.id === targetCatId);

      appState.words.forEach(w => {
        if (appState.selectedWordIds.has(w.id)) {
          w.categoryId = targetCatId;
        }
      });

      const movedCount = appState.selectedWordIds.size;
      appState.selectedWordIds.clear();
      persistStateToLocal(true);
      renderCategoryTabs();
      renderTable();
      updateSelectedCountUI();
      showToast(`ย้ายคำศัพท์ ${movedCount} คำ ไปยังหมวด "${targetCat.name}" แล้ว`);
    }

    function bulkDeleteSelected() {
      if (!appState.isEditor || appState.selectedWordIds.size === 0) return;
      const count = appState.selectedWordIds.size;

      showConfirm(
        'ลบคำศัพท์ที่เลือก',
        `ต้องการลบคำศัพท์ที่เลือกทั้ง ${count} คำ ใช่หรือไม่?`,
        () => {
          appState.words = appState.words.filter(w => !appState.selectedWordIds.has(w.id));
          appState.selectedWordIds.clear();
          persistStateToLocal(true);
          renderCategoryTabs();
          renderTable();
          updateSelectedCountUI();
          showToast(`ลบคำศัพท์ ${count} คำเรียบร้อยแล้ว`);
        }
      );
    }

    // ==================== 11. BULK IMPORT & JSON RESTORE (MERGE OR REPLACE) ====================
    function openImportModal() {
      if (!appState.isEditor) return;
      populateCategoryDropdowns();
      document.getElementById('import-textarea').value = '';
      document.getElementById('import-file-input').value = '';
      parsedImportRows = [];
      parsedJsonBackup = null;

      // Reset UI visibility for standard text/CSV mode
      document.getElementById('json-backup-banner').classList.add('hidden');
      document.getElementById('import-paste-section').classList.remove('hidden');
      document.getElementById('import-cat-box').classList.remove('opacity-50', 'pointer-events-none');
      document.getElementById('import-skip-header-label').classList.remove('hidden');
      const mergeRadio = document.querySelector('input[name="import-merge-mode"][value="merge"]');
      if (mergeRadio) mergeRadio.checked = true;

      renderImportPreview();

      const modal = document.getElementById('import-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      lucide.createIcons();
    }

    function handleFileUpload(event) {
      const file = event.target.files[0];
      if (!file) return;

      const reader = new FileReader();
      reader.onload = function(e) {
        const content = e.target.result;
        if (file.name.toLowerCase().endsWith('.json')) {
          try {
            const data = JSON.parse(content);
            if (data && Array.isArray(data.words)) {
              parsedJsonBackup = data;
              parsedImportRows = data.words.map(w => ({
                chinese: w.chinese || '',
                pinyin: w.pinyin || '',
                english: w.english || '',
                thai: w.thai || '',
                description: w.description || ''
              }));

              const catCount = Array.isArray(data.categories) ? data.categories.length : 0;
              document.getElementById('json-backup-summary').textContent =
                `ตรวจพบไฟล์สำรอง JSON (${data.words.length} คำศัพท์, ${catCount} หมวดหมู่)`;
              document.getElementById('json-backup-banner').classList.remove('hidden');
              document.getElementById('import-paste-section').classList.add('hidden');
              document.getElementById('import-cat-box').classList.add('opacity-50', 'pointer-events-none');
              document.getElementById('import-skip-header-label').classList.add('hidden');
              renderImportPreview();
              lucide.createIcons();
              return;
            }
          } catch (err) {
            showToast('ไฟล์ .JSON ไม่ถูกต้องหรือไม่สามารถอ่านได้', 'error');
            return;
          }
        }

        // Otherwise treat as CSV / TXT
        parsedJsonBackup = null;
        document.getElementById('json-backup-banner').classList.add('hidden');
        document.getElementById('import-paste-section').classList.remove('hidden');
        document.getElementById('import-cat-box').classList.remove('opacity-50', 'pointer-events-none');
        document.getElementById('import-skip-header-label').classList.remove('hidden');
        document.getElementById('import-textarea').value = content;
        previewImportText();
      };
      reader.readAsText(file, 'UTF-8');
    }

    function parseLineSmart(line) {
      if (line.includes('\t')) {
        return line.split('\t').map(s => s.trim());
      }
      if (line.includes(',')) {
        const result = [];
        let current = '';
        let inQuotes = false;
        for (let i = 0; i < line.length; i++) {
          const char = line[i];
          if (char === '"') {
            inQuotes = !inQuotes;
          } else if (char === ',' && !inQuotes) {
            result.push(current.trim());
            current = '';
          } else {
            current += char;
          }
        }
        result.push(current.trim());
        return result;
      }
      if (line.includes(' - ')) {
        return line.split(' - ').map(s => s.trim());
      }
      if (line.includes(' | ')) {
        return line.split(' | ').map(s => s.trim());
      }
      return [line.trim()];
    }

    function previewImportText() {
      parsedJsonBackup = null;
      const raw = document.getElementById('import-textarea').value;
      const skipHeader = document.getElementById('import-skip-header').checked;
      const lines = raw.split(/\r?\n/).map(l => l.trim()).filter(l => l.length > 0);

      const dataLines = skipHeader ? lines.slice(1) : lines;
      parsedImportRows = dataLines.map(line => {
        const cols = parseLineSmart(line);
        if (cols.length === 2) {
          return { chinese: cols[0] || '', pinyin: '', english: '', thai: cols[1] || '', description: '' };
        }
        if (cols.length === 3) {
          return { chinese: cols[0] || '', pinyin: cols[1] || '', english: '', thai: cols[2] || '', description: '' };
        }
        return {
          chinese: cols[0] || '',
          pinyin: cols[1] || '',
          english: cols[2] || '',
          thai: cols[3] || '',
          description: cols.slice(4).join(' ') || ''
        };
      }).filter(item => item.chinese.length > 0);

      renderImportPreview();
    }

    function renderImportPreview() {
      const tbody = document.getElementById('import-preview-tbody');
      document.getElementById('import-preview-count').textContent = parsedImportRows.length;

      if (parsedImportRows.length === 0) {
        tbody.innerHTML = '<tr><td colspan="5" class="p-4 text-center text-slate-400">วางข้อความหรือเลือกไฟล์ด้านบนเพื่อดูตัวอย่าง</td></tr>';
        return;
      }

      tbody.innerHTML = parsedImportRows.slice(0, 50).map(row => `
        <tr>
          <td class="p-2 font-chinese font-bold text-slate-800">${escapeHtml(row.chinese)}</td>
          <td class="p-2 text-slate-500">${escapeHtml(row.pinyin || '-')}</td>
          <td class="p-2 font-semibold text-blue-900">${escapeHtml(row.english || '-')}</td>
          <td class="p-2 font-semibold text-slate-700">${escapeHtml(row.thai || '-')}</td>
          <td class="p-2 text-slate-500">${escapeHtml(row.description || '-')}</td>
        </tr>
      `).join('');
    }

    function confirmBulkImport() {
      if (!appState.isEditor) return;

      const modeEl = document.querySelector('input[name="import-merge-mode"]:checked');
      const importMode = modeEl ? modeEl.value : 'merge'; // 'merge' | 'replace'

      // Case A: Full JSON Backup Restore
      if (parsedJsonBackup && Array.isArray(parsedJsonBackup.words)) {
        const incomingCats = Array.isArray(parsedJsonBackup.categories) ? parsedJsonBackup.categories : [];
        const incomingWords = parsedJsonBackup.words;

        if (importMode === 'replace') {
          appState.categories = incomingCats.length > 0 ? incomingCats : JSON.parse(JSON.stringify(DEFAULT_CATEGORIES));
          appState.words = incomingWords;
          appState.activeCategoryId = 'all';
          persistStateToLocal(true);
          closeModal('import-modal');
          renderCategoryTabs();
          populateCategoryDropdowns();
          applyActiveTheme();
          renderActiveView();
          showToast(`กู้คืนข้อมูลทั้งหมดสำเร็จ (${incomingWords.length} คำ)!`);
        } else {
          // Merge categories without duplicates
          const existingCatIds = new Set(appState.categories.map(c => c.id));
          incomingCats.forEach(c => {
            if (!existingCatIds.has(c.id)) {
              appState.categories.push(c);
              existingCatIds.add(c.id);
            }
          });

          // Merge words without duplicating existing IDs
          const existingWordIds = new Set(appState.words.map(w => w.id));
          const fallbackCatId = appState.categories[0] ? appState.categories[0].id : 'cat_process';
          let addedCount = 0;

          incomingWords.forEach((w, idx) => {
            const validCatId = existingCatIds.has(w.categoryId) ? w.categoryId : fallbackCatId;
            if (!existingWordIds.has(w.id)) {
              appState.words.unshift({ ...w, categoryId: validCatId });
              existingWordIds.add(w.id);
              addedCount++;
            } else {
              // If ID collides but word is imported in merge mode, assign fresh ID
              const freshId = 'w_' + (Date.now() + idx) + '_' + Math.random().toString(36).slice(2, 6);
              appState.words.unshift({ ...w, id: freshId, categoryId: validCatId });
              addedCount++;
            }
          });

          persistStateToLocal(true);
          closeModal('import-modal');
          renderCategoryTabs();
          populateCategoryDropdowns();
          applyActiveTheme();
          renderActiveView();
          showToast(`นำเข้าเพิ่มต่อจากของเดิมสำเร็จ ${addedCount} คำ!`);
        }
        return;
      }

      // Case B: CSV / Text Rows Import
      if (parsedImportRows.length === 0) {
        showToast('ไม่พบรายการคำศัพท์ที่จะนำเข้า กรุณาวางข้อความหรือเลือกไฟล์', 'error');
        return;
      }

      const targetCatId = document.getElementById('import-category-select').value || appState.categories[0].id;
      const now = Date.now();

      const newItems = parsedImportRows.map((row, idx) => ({
        id: 'w_' + (now + idx) + '_' + Math.random().toString(36).slice(2, 6),
        chinese: row.chinese,
        pinyin: row.pinyin,
        english: row.english,
        thai: row.thai || '(ยังไม่ได้ระบุความหมาย)',
        categoryId: targetCatId,
        description: row.description,
        createdAt: now + idx
      }));

      if (importMode === 'replace') {
        appState.words = newItems;
      } else {
        appState.words = [...newItems, ...appState.words];
      }
      appState.activeCategoryId = targetCatId;

      persistStateToLocal(true);
      closeModal('import-modal');
      renderCategoryTabs();
      applyActiveTheme();
      renderActiveView();
      showToast(`นำเข้าคำศัพท์สำเร็จ ${newItems.length} คำ!`);
    }

    // ==================== 12. EXPORT, BACKUP & AUTO-SNAPSHOT RECOVERY ====================
    function openExportModal() {
      const modal = document.getElementById('export-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      lucide.createIcons();
    }

    function openSnapshotModal() {
      if (!appState.isEditor) return;
      const container = document.getElementById('snapshot-list-container');
      let snapshots = [];
      try {
        const raw = localStorage.getItem(SNAPSHOT_STORAGE_KEY);
        if (raw) snapshots = JSON.parse(raw);
      } catch (e) {
        snapshots = [];
      }

      if (!Array.isArray(snapshots) || snapshots.length === 0) {
        container.innerHTML = `
          <div class="p-8 text-center bg-slate-50 rounded-xl border border-slate-200 text-xs text-slate-500">
            <div class="text-2xl mb-1.5">🕒</div>
            <p class="font-bold text-slate-700">ยังไม่มีประวัติสำรองย้อนหลัง</p>
            <p class="mt-1">ระบบจะสร้างจุดสำรองอัตโนมัติทุกครั้งที่มีการเพิ่ม แก้ไข หรือลบคำศัพท์</p>
          </div>
        `;
      } else {
        container.innerHTML = snapshots.map((snap, idx) => `
          <div class="p-3.5 rounded-xl border border-slate-200 bg-slate-50/70 hover:bg-indigo-50/40 flex items-center justify-between gap-3 transition">
            <div>
              <div class="flex items-center gap-2">
                <span class="px-2 py-0.5 rounded-md text-[10px] font-extrabold bg-indigo-100 text-indigo-800">รอบที่ ${idx + 1}</span>
                <span class="text-xs font-bold text-slate-800">${formatFullDateTime(snap.savedAt)}</span>
              </div>
              <div class="text-[11px] text-slate-500 mt-1">
                จำนวนคำศัพท์: <strong class="text-slate-700">${snap.wordCount} คำ</strong> • หมวดหมู่: <strong class="text-slate-700">${snap.categoryCount} หมวด</strong>
              </div>
            </div>
            <button onclick="restoreFromSnapshot('${snap.snapshotId}')"
              class="flex-shrink-0 px-3 py-1.5 rounded-xl text-xs font-bold bg-indigo-600 hover:bg-indigo-700 text-white shadow-2xs transition">
              กู้คืนชุดนี้
            </button>
          </div>
        `).join('');
      }

      const modal = document.getElementById('snapshot-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      lucide.createIcons();
    }

    function restoreFromSnapshot(snapshotId) {
      if (!appState.isEditor) return;
      try {
        const raw = localStorage.getItem(SNAPSHOT_STORAGE_KEY);
        const snapshots = raw ? JSON.parse(raw) : [];
        const target = snapshots.find(s => s.snapshotId === snapshotId);
        if (!target || !target.data) {
          showToast('ไม่พบข้อมูลจุดสำรองนี้', 'error');
          return;
        }

        showConfirm(
          'ยืนยันการกู้คืนข้อมูลย้อนหลัง',
          `ต้องการย้อนกลับไปใช้ข้อมูลเมื่อ ${formatFullDateTime(target.savedAt)} (${target.wordCount} คำ) ใช่หรือไม่?`,
          () => {
            appState.categories = Array.isArray(target.data.categories) && target.data.categories.length > 0
              ? target.data.categories
              : JSON.parse(JSON.stringify(DEFAULT_CATEGORIES));
            appState.words = Array.isArray(target.data.words) ? target.data.words : [];
            appState.allTabThemeId = target.data.allTabThemeId || 'coral';
            appState.activeCategoryId = 'all';

            persistStateToLocal(true);
            closeModal('snapshot-modal');
            renderCategoryTabs();
            populateCategoryDropdowns();
            applyActiveTheme();
            renderActiveView();
            showToast(`กู้คืนข้อมูลย้อนหลังสำเร็จ (${appState.words.length} คำ)`);
          }
        );
      } catch (e) {
        showToast('เกิดข้อผิดพลาดในการกู้คืนข้อมูล', 'error');
      }
    }

    function exportToCSV() {
      const headers = ['No.', 'Category', 'Chinese (中文)', 'Pinyin', 'English', 'Thai Meaning', 'Technical Description'];
      const rows = appState.words.map((w, idx) => {
        const cat = appState.categories.find(c => c.id === w.categoryId);
        return [
          idx + 1,
          cat ? cat.name : '',
          w.chinese,
          w.pinyin || '',
          w.english || '',
          w.thai,
          w.description || ''
        ].map(val => `"${String(val).replace(/"/g, '""')}"`).join(',');
      });

      const csvContent = '\uFEFF' + [headers.join(','), ...rows].join('\n');
      const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
      downloadBlob(blob, `Technical_Dictionary_ZH_EN_TH_${new Date().toISOString().slice(0, 10)}.csv`);
      closeModal('export-modal');
      showToast('ดาวน์โหลดไฟล์ Excel (.CSV) เรียบร้อยแล้ว');
    }

    function exportToJSON() {
      const backup = {
        exportedAt: new Date().toISOString(),
        version: 3,
        allTabThemeId: appState.allTabThemeId,
        categories: appState.categories,
        words: appState.words
      };
      const blob = new Blob([JSON.stringify(backup, null, 2)], { type: 'application/json' });
      downloadBlob(blob, `Technical_Dictionary_Backup_${new Date().toISOString().slice(0, 10)}.json`);
      closeModal('export-modal');
      showToast('สำรองข้อมูลไฟล์ .JSON เรียบร้อยแล้ว');
    }

    function downloadBlob(blob, filename) {
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
    }

    // ==================== 13. UI HELPERS & GLOBAL EXPORTS ====================
    function closeModal(modalId) {
      const modal = document.getElementById(modalId);
      if (modal) {
        modal.classList.add('hidden');
        modal.classList.remove('flex');
      }
    }

    function showConfirm(title, message, onConfirm) {
      document.getElementById('confirm-title').textContent = title;
      document.getElementById('confirm-message').textContent = message;
      const okBtn = document.getElementById('confirm-ok-btn');
      okBtn.onclick = () => {
        closeModal('confirm-modal');
        onConfirm();
      };
      const modal = document.getElementById('confirm-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function showToast(message, type = 'success') {
      const container = document.getElementById('toast-container');
      const toast = document.createElement('div');
      const bgClass = type === 'error' ? 'bg-rose-600' : 'bg-slate-800';
      toast.className = `${bgClass} text-white px-4 py-2.5 rounded-xl shadow-lg text-xs sm:text-sm font-semibold flex items-center gap-2 transition-all transform translate-y-2 opacity-0`;
      toast.innerHTML = `<span>${type === 'error' ? '⚠️' : '✨'}</span><span>${escapeHtml(message)}</span>`;
      container.appendChild(toast);

      requestAnimationFrame(() => {
        toast.classList.remove('translate-y-2', 'opacity-0');
      });

      setTimeout(() => {
        toast.classList.add('opacity-0', 'translate-y-2');
        setTimeout(() => toast.remove(), 300);
      }, 3200);
    }

    function escapeHtml(str) {
      if (!str) return '';
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#039;');
    }

    // Expose handlers to window for inline HTML attributes
    window.switchMainView = switchMainView;
    window.switchSummarySubMode = switchSummarySubMode;
    window.syncSummarySearch = syncSummarySearch;
    window.scrollToAZSection = scrollToAZSection;
    window.openWordDetailModal = openWordDetailModal;
    window.openUnlockModal = openUnlockModal;
    window.handleUnlockSubmit = handleUnlockSubmit;
    window.lockEditorMode = lockEditorMode;
    window.openChangePasswordModal = openChangePasswordModal;
    window.handleSaveNewPassword = handleSaveNewPassword;
    window.openImportModal = openImportModal;
    window.handleFileUpload = handleFileUpload;
    window.previewImportText = previewImportText;
    window.confirmBulkImport = confirmBulkImport;
    window.openExportModal = openExportModal;
    window.openSnapshotModal = openSnapshotModal;
    window.restoreFromSnapshot = restoreFromSnapshot;
    window.exportToCSV = exportToCSV;
    window.exportToJSON = exportToJSON;
    window.openCategoryModal = openCategoryModal;
    window.openEditCurrentCategory = openEditCurrentCategory;
    window.selectModalIcon = selectModalIcon;
    window.selectModalTheme = selectModalTheme;
    window.saveCategory = saveCategory;
    window.openDeleteCategoryOptions = openDeleteCategoryOptions;
    window.confirmDeleteCategory = confirmDeleteCategory;
    window.selectCategory = selectCategory;
    window.changeCurrentTheme = changeCurrentTheme;
    window.handleQuickAdd = handleQuickAdd;
    window.renderTable = renderTable;
    window.renderSummaryView = renderSummaryView;
    window.renderActiveView = renderActiveView;
    window.clearSearch = clearSearch;
    window.speakText = speakText;
    window.copyTextToClipboard = copyTextToClipboard;
    window.openEditWordModal = openEditWordModal;
    window.saveEditedWord = saveEditedWord;
    window.deleteWord = deleteWord;
    window.toggleBulkSelectMode = toggleBulkSelectMode;
    window.toggleSelectWord = toggleSelectWord;
    window.toggleSelectAllVisible = toggleSelectAllVisible;
    window.bulkMoveSelected = bulkMoveSelected;
    window.bulkDeleteSelected = bulkDeleteSelected;
    window.closeModal = closeModal;

    // Start App on Load
    window.addEventListener('DOMContentLoaded', initApp);
  </script>
</body>
</html>
