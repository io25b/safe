# safe

<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#0F172A" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="صفي" />
  <title>صفي | منصة طلاب الإعدادية</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-app: #F8FAFC;
      --bg-card: #FFFFFF;
      --bg-subtle: #F1F5F9;
      --bg-nav: rgba(255, 255, 255, 0.94);
      --text-main: #0F172A;
      --text-muted: #475569;
      --text-soft: #64748B;
      --border: #CBD5E1;
      --border-soft: #E2E8F0;
      --navy: #0F172A;
      --navy-2: #1E293B;
      --ice: #0284C7;
      --ice-bright: #38BDF8;
      --ice-tint: #E0F2FE;
      --danger: #B91C1C;
      --danger-bg: #FEE2E2;
      --amber: #B45309;
      --amber-bg: #FEF3C7;
      --shadow: 0 4px 18px rgba(15, 23, 42, 0.06);
      --radius: 14px;
      --radius-sm: 10px;
    }

    body.dark {
      --bg-app: #090D16;
      --bg-card: #111827;
      --bg-subtle: #1E293B;
      --bg-nav: rgba(11, 16, 28, 0.95);
      --text-main: #F1F5F9;
      --text-muted: #CBD5E1;
      --text-soft: #94A3B8;
      --border: #263349;
      --border-soft: #1B2538;
      --navy: #0B1220;
      --navy-2: #17223B;
      --ice: #38BDF8;
      --ice-bright: #7DD3FC;
      --ice-tint: rgba(56, 189, 248, 0.14);
      --danger: #F87171;
      --danger-bg: rgba(248, 113, 113, 0.15);
      --amber: #FBBF24;
      --amber-bg: rgba(251, 191, 36, 0.15);
      --shadow: 0 8px 24px rgba(0, 0, 0, 0.35);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Cairo", system-ui, -apple-system, sans-serif;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      background: var(--bg-app);
      color: var(--text-main);
      min-height: 100vh;
      padding-bottom: 86px;
      transition: background-color 0.2s ease, color 0.2s ease;
    }

    .topbar {
      position: sticky;
      top: 0;
      z-index: 30;
      background: var(--navy);
      color: #F8FAFC;
      border-bottom: 1px solid rgba(148, 163, 184, 0.2);
      padding: 12px 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      min-width: 0;
    }

    .brand-mark {
      width: 38px;
      height: 38px;
      border-radius: 10px;
      background: linear-gradient(135deg, #0284C7, #38BDF8);
      color: #090D16;
      font-weight: 800;
      font-size: 19px;
      display: grid;
      place-items: center;
      flex-shrink: 0;
    }

    .brand-title {
      font-size: 17px;
      font-weight: 800;
      line-height: 1.15;
    }

    .brand-sub {
      font-size: 11px;
      color: #BAE6FD;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
      max-width: 220px;
    }

    .top-actions {
      display: flex;
      align-items: center;
      gap: 6px;
      flex-shrink: 0;
    }

    .icon-btn, .pill-btn {
      background: rgba(255, 255, 255, 0.08);
      color: #F8FAFC;
      border: 1px solid rgba(186, 230, 253, 0.25);
      border-radius: 9px;
      padding: 7px 10px;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 5px;
    }

    .icon-btn:hover, .pill-btn:hover {
      background: rgba(56, 189, 248, 0.2);
    }

    .container {
      max-width: 900px;
      margin: 0 auto;
      padding: 16px 14px;
    }

    .card {
      background: var(--bg-card);
      border: 1px solid var(--border-soft);
      border-radius: var(--radius);
      padding: 16px;
      box-shadow: var(--shadow);
      margin-bottom: 14px;
    }

    .card-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 12px;
      flex-wrap: wrap;
    }

    .card-title {
      font-size: 15px;
      font-weight: 800;
      color: var(--text-main);
    }

    .badge {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 11px;
      font-weight: 700;
      background: var(--ice-tint);
      color: var(--ice);
      border: 1px solid rgba(2, 132, 199, 0.25);
    }

    .badge-navy {
      background: var(--bg-subtle);
      color: var(--text-muted);
      border-color: var(--border);
    }

    .badge-warn {
      background: var(--amber-bg);
      color: var(--amber);
      border-color: transparent;
    }

    .badge-alert {
      background: var(--danger-bg);
      color: var(--danger);
      border-color: transparent;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 10px;
    }

    .grid-4 {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 10px;
    }

    @media (max-width: 680px) {
      .grid-2, .grid-4 {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }
      .brand-sub {
        max-width: 150px;
      }
    }

    .stat-box {
      background: var(--bg-subtle);
      border: 1px solid var(--border-soft);
      border-radius: var(--radius-sm);
      padding: 12px;
    }

    .stat-num {
      font-size: 20px;
      font-weight: 800;
      color: var(--ice);
    }

    .stat-label {
      font-size: 12px;
      color: var(--text-soft);
      margin-top: 2px;
    }

    .btn {
      background: var(--ice);
      color: #FFFFFF;
      border: none;
      border-radius: var(--radius-sm);
      padding: 9px 14px;
      font-size: 13px;
      font-weight: 700;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
    }

    body.dark .btn {
      color: #090D16;
    }

    .btn:hover {
      filter: brightness(1.06);
    }

    .btn-secondary {
      background: var(--bg-subtle);
      color: var(--text-main);
      border: 1px solid var(--border);
    }

    body.dark .btn-secondary {
      color: var(--text-main);
    }

    .btn-sm {
      padding: 6px 11px;
      font-size: 12px;
      border-radius: 8px;
    }

    input, select, textarea {
      width: 100%;
      background: var(--bg-subtle);
      color: var(--text-main);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 9px 12px;
      font-size: 13px;
      outline: none;
    }

    input:focus, select:focus, textarea:focus {
      border-color: var(--ice);
      box-shadow: 0 0 0 3px var(--ice-tint);
    }

    label {
      display: block;
      font-size: 12px;
      font-weight: 700;
      color: var(--text-muted);
      margin-bottom: 5px;
    }

    .field {
      margin-bottom: 11px;
    }

    .tabs-bar {
      display: flex;
      gap: 6px;
      overflow-x: auto;
      padding-bottom: 4px;
      margin-bottom: 12px;
    }

    .chip {
      padding: 6px 12px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--bg-subtle);
      color: var(--text-muted);
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      white-space: nowrap;
    }

    .chip.active {
      background: var(--navy);
      color: #F8FAFC;
      border-color: var(--navy);
    }

    body.dark .chip.active {
      background: var(--ice);
      color: #090D16;
      border-color: var(--ice);
    }

    .list-item {
      border: 1px solid var(--border-soft);
      background: var(--bg-subtle);
      border-radius: var(--radius-sm);
      padding: 11px 12px;
      margin-bottom: 8px;
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 10px;
    }

    .check-row {
      display: flex;
      align-items: flex-start;
      gap: 10px;
      cursor: pointer;
      flex: 1;
    }

    .check-row input[type="checkbox"] {
      width: 18px;
      height: 18px;
      margin-top: 2px;
      accent-color: var(--ice);
      cursor: pointer;
      flex-shrink: 0;
    }

    .done-text {
      text-decoration: line-through;
      opacity: 0.6;
    }

    .progress-track {
      height: 9px;
      background: var(--bg-subtle);
      border-radius: 999px;
      overflow: hidden;
      border: 1px solid var(--border-soft);
    }

    .progress-fill {
      height: 100%;
      background: linear-gradient(90deg, #0284C7, #38BDF8);
      transition: width 0.25s ease;
    }

    .announcement-box {
      border-right: 4px solid var(--ice);
      background: var(--ice-tint);
      border-radius: var(--radius-sm);
      padding: 12px;
      margin-bottom: 12px;
    }

    .flashcard {
      background: var(--navy-2);
      color: #F8FAFC;
      border-radius: var(--radius);
      padding: 20px;
      min-height: 130px;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      cursor: pointer;
      border: 1px solid rgba(56, 189, 248, 0.3);
      margin-bottom: 10px;
    }

    .bottom-nav {
      position: fixed;
      bottom: 0;
      left: 0;
      right: 0;
      z-index: 35;
      background: var(--bg-nav);
      backdrop-filter: blur(10px);
      border-top: 1px solid var(--border-soft);
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      padding: 6px 4px 8px;
    }

    .nav-btn {
      background: none;
      border: none;
      color: var(--text-soft);
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 3px;
      font-size: 11px;
      font-weight: 700;
      cursor: pointer;
      padding: 4px 2px;
      border-radius: 8px;
    }

    .nav-btn .ico {
      font-size: 17px;
      line-height: 1;
    }

    .nav-btn.active {
      color: var(--ice);
      background: var(--ice-tint);
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      z-index: 60;
      background: rgba(9, 13, 22, 0.72);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 14px;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-card {
      width: 100%;
      max-width: 520px;
      max-height: 90vh;
      overflow-y: auto;
      background: var(--bg-card);
      color: var(--text-main);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 18px;
      box-shadow: var(--shadow);
    }

    .toast {
      position: fixed;
      bottom: 82px;
      left: 50%;
      transform: translateX(-50%) translateY(20px);
      background: var(--navy);
      color: #F8FAFC;
      border: 1px solid rgba(56, 189, 248, 0.45);
      padding: 9px 16px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 700;
      opacity: 0;
      pointer-events: none;
      transition: all 0.22s ease;
      z-index: 80;
      white-space: nowrap;
    }

    .toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    .muted {
      color: var(--text-soft);
      font-size: 12px;
    }

    .row-between {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      flex-wrap: wrap;
    }

    .hidden {
      display: none !important;
    }
  </style>
</head>
<body>
  <header class="topbar">
    <div class="brand">
      <div class="brand-mark">ص</div>
      <div>
        <div class="brand-title">صفي</div>
        <div class="brand-sub" id="headerMeta">السادس الإعدادي • العلمي • شعبة أ</div>
      </div>
    </div>
    <div class="top-actions">
      <button class="pill-btn" id="openInviteBtn" title="رابط دعوة الشعبة">🔗 دعوة</button>
      <button class="icon-btn" id="openProfileBtn" title="الحساب والملف الشخصي">👤</button>
      <button class="icon-btn" id="themeToggleBtn" title="الوضع الليلي / النهاري">🌙</button>
    </div>
  </header>

  <main class="container" id="appMain"></main>

  <nav class="bottom-nav" id="bottomNav">
    <button class="nav-btn active" data-tab="home"><span class="ico">🏠</span><span>الرئيسية</span></button>
    <button class="nav-btn" data-tab="tasks"><span class="ico">📝</span><span>الواجبات</span></button>
    <button class="nav-btn" data-tab="library"><span class="ico">📚</span><span>الملازم</span></button>
    <button class="nav-btn" data-tab="ai"><span class="ico">🤖</span><span>المساعد</span></button>
    <button class="nav-btn" data-tab="hub"><span class="ico">🏫</span><span>الشعبة</span></button>
  </nav>

  <!-- نافذة رابط الدعوة والانضمام للشعبة أو الفرع -->
  <div class="modal-backdrop" id="inviteModal">
    <div class="modal-card">
      <div class="row-between" style="margin-bottom:12px;">
        <div class="card-title">دعوة وانضمام للشعبة / الفرع</div>
        <button class="btn btn-secondary btn-sm" data-close="inviteModal">إغلاق</button>
      </div>

      <div class="card" style="background:var(--bg-subtle); margin-bottom:12px;">
        <div class="muted" style="margin-bottom:6px;">رابط الدعوة المباشر للمجموعة الحالية:</div>
        <div class="row-between" style="margin-bottom:8px;">
          <input type="text" id="inviteLinkInput" readonly />
          <button class="btn btn-sm" id="copyInviteLinkBtn">نسخ الرابط</button>
        </div>
        <div class="row-between">
          <div>
            <span class="muted">رمز الانضمام السريع:</span>
            <strong id="inviteCodeDisplay" style="color:var(--ice); font-size:15px; letter-spacing:2px;">482910</strong>
          </div>
          <button class="btn btn-secondary btn-sm" id="regenCodeBtn">توليد رمز جديد</button>
        </div>
      </div>

      <div class="field">
        <label>أو أدخل رمز / رابط دعوة للانضمام إلى شعبة أو فرع آخر:</label>
        <div class="row-between">
          <input type="text" id="joinCodeInput" placeholder="اكتب الرمز المكون من 6 أرقام أو الصق الرابط" />
          <button class="btn btn-sm" id="applyJoinCodeBtn">انضمام</button>
        </div>
      </div>

      <div id="roleMonitorBox" class="card" style="background:var(--bg-subtle); margin-bottom:0;">
        <div class="card-title" style="font-size:13px; margin-bottom:8px;">إنشاء شعبة أو تخصص جديد (للمراقب)</div>
        <div class="grid-2">
          <div class="field">
            <label>المرحلة</label>
            <select id="roomGradeSelect">
              <option>الرابع الإعدادي</option>
              <option>الخامس الإعدادي</option>
              <option selected>السادس الإعدادي</option>
            </select>
          </div>
          <div class="field">
            <label>الفرع / التخصص</label>
            <select id="roomBranchSelect" onchange="toggleSpecSelect('roomBranchSelect','roomSpecWrap')">
              <option value="علمي">علمي</option>
              <option value="أدبي">أدبي</option>
              <option value="مهني">مهني</option>
            </select>
          </div>
        </div>
        <div class="field hidden" id="roomSpecWrap">
          <label>التخصص المهني</label>
          <select id="roomSpecSelect">
            <option value="الأمن السيبراني">الأمن السيبراني</option>
            <option value="الكهرباء">الكهرباء</option>
            <option value="التجاري">التجاري</option>
          </select>
        </div>
        <div class="field">
          <label>اسم الشعبة</label>
          <input type="text" id="roomSectionInput" placeholder="مثال: شعبة أ أو شعبة ب" value="شعبة أ" />
        </div>
        <button class="btn btn-sm" id="createRoomBtn">تحديث رابط الدعوة للشعبة</button>
      </div>
    </div>
  </div>

  <!-- نافذة الحساب والملف الشخصي وتسجيل الدخول -->
  <div class="modal-backdrop" id="profileModal">
    <div class="modal-card">
      <div class="row-between" style="margin-bottom:12px;">
        <div class="card-title">الحساب والملف الشخصي</div>
        <button class="btn btn-secondary btn-sm" data-close="profileModal">إغلاق</button>
      </div>

      <form id="profileForm">
        <div class="grid-2">
          <div class="field">
            <label>الاسم الكامل</label>
            <input type="text" id="inpName" required />
          </div>
          <div class="field">
            <label>اسم المستخدم (Username)</label>
            <input type="text" id="inpUsername" required />
          </div>
        </div>

        <div class="grid-2">
          <div class="field">
            <label>البريد الإلكتروني</label>
            <input type="email" id="inpEmail" required />
          </div>
          <div class="field">
            <label>الدور في التطبيق</label>
            <select id="inpRole">
              <option value="طالب">طالب</option>
              <option value="مراقب الشعبة">مراقب الشعبة</option>
            </select>
          </div>
        </div>

        <div class="grid-2">
          <div class="field">
            <label>المرحلة الدراسية</label>
            <select id="inpGrade">
              <option>الرابع الإعدادي</option>
              <option>الخامس الإعدادي</option>
              <option>السادس الإعدادي</option>
            </select>
          </div>
          <div class="field">
            <label>الفرع</label>
            <select id="inpBranch" onchange="toggleSpecSelect('inpBranch','inpSpecWrap')">
              <option value="علمي">علمي</option>
              <option value="أدبي">أدبي</option>
              <option value="مهني">مهني</option>
            </select>
          </div>
        </div>

        <div class="field hidden" id="inpSpecWrap">
          <label>التخصص المهني (أمن سيبراني / كهرباء / تجاري)</label>
          <select id="inpSpec">
            <option value="الأمن السيبراني">الأمن السيبراني</option>
            <option value="الكهرباء">الكهرباء</option>
            <option value="التجاري">التجاري</option>
          </select>
        </div>

        <div class="grid-2">
          <div class="field">
            <label>اسم المدرسة / الإعدادية</label>
            <input type="text" id="inpSchool" />
          </div>
          <div class="field">
            <label>الشعبة</label>
            <input type="text" id="inpSection" />
          </div>
        </div>

        <div class="row-between" style="margin-top:6px;">
          <button type="submit" class="btn">حفظ البيانات</button>
          <button type="button" class="btn btn-secondary btn-sm" id="quickAdminBtn">دخول كمشرف عام</button>
        </div>
      </form>
    </div>
  </div>

  <div class="toast" id="toast"></div>

  <script>
    const SUPER_ADMIN_EMAIL = "malk.fras.t@gmail.com";
    const STORAGE_KEY = "saffi_app_state_v1";

    const SUBJECTS_BY_TRACK = {
      "علمي": ["الرياضيات", "الفيزياء", "الكيمياء", "الأحياء", "اللغة العربية", "اللغة الإنجليزية", "التربية الإسلامية"],
      "أدبي": ["اللغة العربية", "اللغة الإنجليزية", "التاريخ", "الجغرافيا", "الاقتصاد", "التربية الإسلامية", "الرياضيات"],
      "مهني:الأمن السيبراني": ["شبكات الحاسوب", "أساسيات الأمن السيبراني", "حماية الأنظمة", "المختبر العملي", "اللغة الإنجليزية", "اللغة العربية"],
      "مهني:الكهرباء": ["الدوائر الكهربائية", "الآلات والمحولات", "التمديدات والسيطرة", "الورشة العملية", "الرياضيات", "اللغة الإنجليزية"],
      "مهني:التجاري": ["المحاسبة", "الإدارة", "الاقتصاد", "الرياضيات التجارية", "التدريب العملي", "اللغة العربية"]
    };

    const defaultState = {
      darkMode: false,
      activeTab: "home",
      user: {
        name: "مرتضى فراس",
        username: "murtadha_saffi",
        email: SUPER_ADMIN_EMAIL,
        role: "مراقب الشعبة",
        grade: "السادس الإعدادي",
        branch: "علمي",
        spec: "الأمن السيبراني",
        school: "إعدادية بغداد المركزية",
        section: "شعبة أ"
      },
      invite: {
        code: "482910",
        label: "السادس الإعدادي • علمي • شعبة أ"
      },
      announcements: [
        { id: 1, title: "تنويه مهم بخصوص التحضير والامتحانات", body: "يرجى مراجعة جدول الدروس اليومي وإكمال الواجبات المثبتة قبل موعد الدرس.", time: "اليوم • 09:30 ص", pinned: true },
        { id: 2, title: "رفع ملازم وأسئلة وزارية", body: "تمت إضافة ملخصات ومواد مراجعة داخل قسم الملازم ودفتري.", time: "أمس • 07:15 م", pinned: false }
      ],
      schedule: [
        { period: "الأولى", time: "08:00 - 08:45", subject: "الرياضيات", teacher: "أ. حيدر الكاظمي" },
        { period: "الثانية", time: "08:50 - 09:35", subject: "الفيزياء", teacher: "أ. مهند الربيعي" },
        { period: "الثالثة", time: "09:45 - 10:30", subject: "اللغة العربية", teacher: "أ. علي التميمي" },
        { period: "الرابعة", time: "10:35 - 11:20", subject: "الكيمياء", teacher: "أ. مصطفى العبودي" }
      ],
      exams: [
        { id: 1, title: "امتحان يومي — الفصل الأول", subject: "الرياضيات", daysLeft: 2, syllabus: "الأعداد المركبة والتمثيل الهندسي" },
        { id: 2, title: "امتحان شهري أول", subject: "الفيزياء", daysLeft: 6, syllabus: "المتسعات وربط التوالي والتوازي" },
        { id: 3, title: "الامتحانات الوزارية", subject: "جميع المواد", daysLeft: 48, syllabus: "المنهج الوزاري المقرر" }
      ],
      tasks: [
        { id: 1, title: "حل تمارين (1-2) وتدريبات الكتاب", subject: "الرياضيات", category: "واجبات", done: false },
        { id: 2, title: "تحضير مسائل ربط المتسعات", subject: "الفيزياء", category: "تحضير يومي", done: true },
        { id: 3, title: "مراجعة القواعد والتطبيقات الوزارية", subject: "اللغة العربية", category: "امتحانات", done: false },
        { id: 4, title: "إعداد دفتر المختبر وتدقيق القيم", subject: "الكيمياء", category: "واجبات", done: false }
      ],
      library: [
        { id: 1, title: "ملخص القوانين والملاحظات المهمة", subject: "الرياضيات", type: "ملخص PDF", offline: true },
        { id: 2, title: "أسئلة وزارية محلولة للسنوات السابقة", subject: "الفيزياء", type: "أسئلة وزارية", offline: true },
        { id: 3, title: "دفتر الملاحظات التخصصية والعملي", subject: "شبكات الحاسوب", type: "ملف عملي", offline: false }
      ],
      notebookText: "نقاط مراجعة سريعة: ربط التوالي يثبت الشحنة، وربط التوازي يثبت فرق الجهد.",
      plannerPages: 60,
      plannerDays: 6,
      flashcards: [
        { q: "ما شرط اتزان جسر وتستون؟", a: "تساوي نسبة مقاومات الذراعين أو انعدام التيار في الفرع الوسطي." },
        { q: "ما الهدف الأساسي من جدار الحماية (Firewall)؟", a: "مراقبة وتصفية حركة البيانات الداخلة والخارجة وفق قواعد أمنية محددة." },
        { q: "ما الفرق بين القيد البسيط والقيد المركب في المحاسبة؟", a: "القيد البسيط له طرف مدين واحد وطرف دائن واحد، والمركب يضم أكثر من حساب في أحد الطرفين أو كليهما." }
      ],
      flashIndex: 0,
      flashFlipped: false,
      aiHistory: [
        { role: "ai", text: "أهلاً بك في المساعد الذكي لتطبيق «صفي». الصق أي نص دراسي أو سؤال واختر نوع المساعدة: تلخيص، اختبار، ترجمة، أو بطاقات مراجعة." }
      ],
      polls: [
        {
          id: 1,
          question: "ما أنسب وقت لمراجعة الامتحان الشهري القادم؟",
          votedOption: null,
          options: [
            { id: "a", text: "بعد الظهر مباشرة", votes: 14 },
            { id: "b", text: "بعد صلاة العشاء", votes: 23 },
            { id: "c", text: "في الصباح الباكر", votes: 9 }
          ]
        }
      ],
      qaPosts: [
        { id: 1, author: "علي حسين", subject: "الرياضيات", question: "شلون أميز بين الجذور التربيعية للعدد المركب بسرعة؟", answer: "رتب الجزء الحقيقي والتخيلي أولاً وطبق المعادلتين بترتيب خطوات ثابت." }
      ],
      activityLogs: [
        { time: "الآن", event: "تهيئة منصة صفي وربط لوحة المشرف العام لحساب malk.fras.t@gmail.com" },
        { time: "قبل قليل", event: "توليد رابط دعوة نشط للشعبة الدراسية" }
      ],
      reportWebhookUrl: ""
    };

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return structuredClone(defaultState);
        const parsed = JSON.parse(raw);
        return {
          ...structuredClone(defaultState),
          ...parsed,
          user: { ...structuredClone(defaultState.user), ...(parsed.user || {}) },
          invite: { ...structuredClone(defaultState.invite), ...(parsed.invite || {}) }
        };
      } catch {
        return structuredClone(defaultState);
      }
    }

    let state = loadState();

    function saveState() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    }

    function showToast(msg) {
      const el = document.getElementById("toast");
      el.textContent = msg;
      el.classList.add("show");
      clearTimeout(showToast._t);
      showToast._t = setTimeout(() => el.classList.remove("show"), 2300);
    }

    function logEvent(desc) {
      const now = new Date().toLocaleTimeString("ar-IQ", { hour: "2-digit", minute: "2-digit" });
      state.activityLogs.unshift({ time: now, event: desc });
      state.activityLogs = state.activityLogs.slice(0, 30);

      if (state.reportWebhookUrl && state.reportWebhookUrl.startsWith("http")) {
        fetch(state.reportWebhookUrl, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({
            adminEmail: SUPER_ADMIN_EMAIL,
            event: desc,
            user: state.user.username,
            group: getTrackSummary(),
            timestamp: new Date().toISOString()
          })
        }).catch(() => {});
      }
      saveState();
    }

    function getTrackSummary() {
      if (state.user.branch === "مهني") {
        return `${state.user.grade} • مهني (${state.user.spec}) • ${state.user.section}`;
      }
      return `${state.user.grade} • ${state.user.branch} • ${state.user.section}`;
    }

    function getSubjectsForCurrentUser() {
      if (state.user.branch === "مهني") {
        return SUBJECTS_BY_TRACK[`مهني:${state.user.spec}`] || SUBJECTS_BY_TRACK["مهني:الأمن السيبراني"];
      }
      return SUBJECTS_BY_TRACK[state.user.branch] || SUBJECTS_BY_TRACK["علمي"];
    }

    function isSuperAdmin() {
      return (state.user.email || "").trim().toLowerCase() === SUPER_ADMIN_EMAIL.toLowerCase();
    }

    function applyTheme() {
      document.body.classList.toggle("dark", !!state.darkMode);
      document.getElementById("themeToggleBtn").textContent = state.darkMode ? "☀️" : "🌙";
    }

    function updateHeader() {
      document.getElementById("headerMeta").textContent = getTrackSummary();
      const baseUrl = window.location.href.split("#")[0].split("?")[0];
      document.getElementById("inviteLinkInput").value = `${baseUrl}?invite=${state.invite.code}`;
      document.getElementById("inviteCodeDisplay").textContent = state.invite.code;
      document.getElementById("roleMonitorBox").classList.toggle("hidden", state.user.role !== "مراقب الشعبة");
    }

    function setTab(tab) {
      state.activeTab = tab;
      saveState();
      document.querySelectorAll(".nav-btn").forEach(btn => {
        btn.classList.toggle("active", btn.dataset.tab === tab);
      });
      render();
    }

    function render() {
      applyTheme();
      updateHeader();
      const main = document.getElementById("appMain");
      if (state.activeTab === "home") main.innerHTML = renderHome();
      else if (state.activeTab === "tasks") main.innerHTML = renderTasks();
      else if (state.activeTab === "library") main.innerHTML = renderLibrary();
      else if (state.activeTab === "ai") main.innerHTML = renderAI();
      else if (state.activeTab === "hub") main.innerHTML = renderHub();
      bindDynamicEvents();
    }

    function renderHome() {
      const doneCount = state.tasks.filter(t => t.done).length;
      const pct = state.tasks.length ? Math.round((doneCount / state.tasks.length) * 100) : 0;
      const pinned = state.announcements.find(a => a.pinned) || state.announcements[0];

      const scheduleHtml = state.schedule.map(s => `
        <div class="list-item">
          <div>
            <strong>الحصة ${s.period} — ${s.subject}</strong>
            <div class="muted">${s.teacher}</div>
          </div>
          <span class="badge badge-navy">${s.time}</span>
        </div>
      `).join("");

      const examsHtml = state.exams.map(ex => `
        <div class="list-item">
          <div>
            <strong>${ex.title} (${ex.subject})</strong>
            <div class="muted">المادة الداخلة: ${ex.syllabus}</div>
          </div>
          <span class="badge ${ex.daysLeft <= 3 ? "badge-alert" : "badge-warn"}">بعد ${ex.daysLeft} أيام</span>
        </div>
      `).join("");

      const adminBlock = isSuperAdmin() ? `
        <div class="card">
          <div class="card-header">
            <div class="card-title">لوحة تحليلات المشرف العام</div>
            <span class="badge">${SUPER_ADMIN_EMAIL}</span>
          </div>
          <div class="grid-4" style="margin-bottom:12px;">
            <div class="stat-box">
              <div class="stat-num">128</div>
              <div class="stat-label">الطلاب المسجلون</div>
            </div>
            <div class="stat-box">
              <div class="stat-num">6</div>
              <div class="stat-label">الشعب والتخصصات</div>
            </div>
            <div class="stat-box">
              <div class="stat-num">${state.library.length}</div>
              <div class="stat-label">الملفات والملازم</div>
            </div>
            <div class="stat-box">
              <div class="stat-num">${state.activityLogs.length}</div>
              <div class="stat-label">أحداث النشاط المسجلة</div>
            </div>
          </div>

          <div class="field">
            <label>رابط Webhook لإرسال تقارير النشاط تلقائياً إلى ${SUPER_ADMIN_EMAIL}</label>
            <div class="row-between">
              <input type="url" id="webhookInput" value="${state.reportWebhookUrl || ""}" placeholder="https://hook.example.com/saffi-reports" />
              <button class="btn btn-sm" id="saveWebhookBtn">حفظ الربط</button>
            </div>
          </div>

          <div class="row-between" style="margin-bottom:8px;">
            <strong style="font-size:13px;">سجل الأحداث والنشاط المباشر:</strong>
            <button class="btn btn-secondary btn-sm" id="copyReportBtn">نسخ ملخص التقرير</button>
          </div>
          ${state.activityLogs.slice(0, 5).map(l => `
            <div class="list-item">
              <span style="font-size:13px;">${l.event}</span>
              <span class="badge badge-navy">${l.time}</span>
            </div>
          `).join("")}
        </div>
      ` : "";

      return `
        ${pinned ? `
          <div class="announcement-box">
            <div class="row-between" style="margin-bottom:4px;">
              <strong style="font-size:14px;">📌 ${pinned.title}</strong>
              <span class="muted">${pinned.time}</span>
            </div>
            <p style="font-size:13px; color:var(--text-muted);">${pinned.body}</p>
          </div>
        ` : ""}

        <div class="card">
          <div class="card-header">
            <div>
              <div class="card-title">مرحباً، ${state.user.name}</div>
              <div class="muted">@${state.user.username} • ${state.user.role} • ${getTrackSummary()}</div>
            </div>
            <span class="badge">إنجاز اليوم ${pct}%</span>
          </div>
          <div class="progress-track">
            <div class="progress-fill" style="width:${pct}%"></div>
          </div>
        </div>

        <div class="grid-2">
          <div class="card">
            <div class="card-header">
              <div class="card-title">الجدول اليومي للدروس</div>
              <span class="badge badge-navy">${state.schedule.length} حصص</span>
            </div>
            ${scheduleHtml}
          </div>

          <div class="card">
            <div class="card-header">
              <div class="card-title">العد التنازلي للامتحانات</div>
              <span class="badge badge-warn">تنبيهات</span>
            </div>
            ${examsHtml}
          </div>
        </div>

        ${adminBlock}
      `;
    }

    function renderTasks() {
      const subjects = getSubjectsForCurrentUser();
      const filtered = state.tasks;

      return `
        <div class="card">
          <div class="card-header">
            <div class="card-title">إضافة واجب أو تحضير أو امتحان</div>
            <span class="badge">${state.tasks.filter(t => t.done).length}/${state.tasks.length} مكتمل</span>
          </div>
          <form id="addTaskForm">
            <div class="grid-2">
              <div class="field">
                <label>المادة الدراسية</label>
                <select id="taskSubject">
                  ${subjects.map(s => `<option value="${s}">${s}</option>`).join("")}
                </select>
              </div>
              <div class="field">
                <label>النوع</label>
                <select id="taskCategory">
                  <option value="تحضير يومي">تحضير يومي</option>
                  <option value="واجبات">واجبات</option>
                  <option value="امتحانات">امتحانات</option>
                </select>
              </div>
            </div>
            <div class="field">
              <label>عنوان الواجب أو التحضير</label>
              <input type="text" id="taskTitle" placeholder="مثال: حل أسئلة الفصل الثاني أو مراجعة المسائل" required />
            </div>
            <button type="submit" class="btn btn-sm">إضافة إلى القائمة</button>
          </form>
        </div>

        <div class="card">
          <div class="card-title" style="margin-bottom:10px;">قائمة التحضير والواجبات والامتحانات</div>
          ${filtered.map(t => `
            <div class="list-item">
              <label class="check-row">
                <input type="checkbox" class="task-toggle" data-id="${t.id}" ${t.done ? "checked" : ""} />
                <div>
                  <div class="${t.done ? "done-text" : ""}" style="font-size:13px; font-weight:700;">${t.title}</div>
                  <div class="muted">${t.subject} • ${t.category}</div>
                </div>
              </label>
              <button class="btn btn-secondary btn-sm task-del" data-id="${t.id}">حذف</button>
            </div>
          `).join("")}
        </div>
      `;
    }

    function renderLibrary() {
      const subjects = getSubjectsForCurrentUser();
      const card = state.flashcards[state.flashIndex] || { q: "", a: "" };
      const dailyPages = Math.max(1, Math.ceil((Number(state.plannerPages) || 1) / (Number(state.plannerDays) || 1)));

      return `
        <div class="card">
          <div class="card-header">
            <div class="card-title">الملازم والملخصات والأسئلة الوزارية</div>
            <span class="badge">دعم القراءة دون نت</span>
          </div>

          <form id="addLibForm" style="margin-bottom:12px;">
            <div class="grid-2">
              <div class="field">
                <label>اسم الملزمة أو الملف</label>
                <input type="text" id="libTitle" placeholder="مثال: ملخص الفصل الثالث أو أسئلة 2025" required />
              </div>
              <div class="field">
                <label>المادة</label>
                <select id="libSubject">
                  ${subjects.map(s => `<option value="${s}">${s}</option>`).join("")}
                </select>
              </div>
            </div>
            <button type="submit" class="btn btn-sm">إضافة ملف للمكتبة</button>
          </form>

          ${state.library.map(item => `
            <div class="list-item">
              <div>
                <strong>${item.title}</strong>
                <div class="muted">${item.subject} • ${item.type}</div>
              </div>
              <button class="btn btn-sm ${item.offline ? "btn-secondary" : ""} lib-offline" data-id="${item.id}">
                ${item.offline ? "محفوظ أوفلاين ✓" : "حفظ للأوفلاين"}
              </button>
            </div>
          `).join("")}
        </div>

        <div class="card">
          <div class="card-header">
            <div class="card-title">دفتري — الملاحظات وبطاقات المراجعة ومخطط الامتحان</div>
            <span class="badge badge-navy">أدوات الطالب</span>
          </div>

          <div class="field">
            <label>دفتر ملاحظاتي الدراسية</label>
            <textarea id="notebookArea" rows="3">${state.notebookText}</textarea>
            <div style="margin-top:6px;">
              <button class="btn btn-sm" id="saveNotebookBtn">حفظ الملاحظات</button>
            </div>
          </div>

          <div class="grid-2" style="margin-top:12px; margin-bottom:12px;">
            <div class="stat-box">
              <label>عدد الصفحات المتبقية</label>
              <input type="number" id="plannerPagesInput" value="${state.plannerPages}" min="1" />
            </div>
            <div class="stat-box">
              <label>عدد الأيام قبل الامتحان</label>
              <input type="number" id="plannerDaysInput" value="${state.plannerDays}" min="1" />
            </div>
          </div>
          <div class="announcement-box" style="margin-bottom:14px;">
            <strong>خطة المراجعة المقترحة:</strong> تحتاج إلى دراسة <strong>${dailyPages}</strong> صفحة يومياً لإنهاء المنهج في الموعد المحدد.
          </div>

          <div class="flashcard" id="flashcardBox">
            <div class="badge" style="margin-bottom:8px;">${state.flashFlipped ? "الجواب" : "السؤال / المفهوم"} (${state.flashIndex + 1}/${state.flashcards.length})</div>
            <div style="font-size:15px; font-weight:700;">${state.flashFlipped ? card.a : card.q}</div>
            <div class="muted" style="color:#BAE6FD; margin-top:8px;">انقر لقلب البطاقة</div>
          </div>
          <div class="row-between">
            <button class="btn btn-secondary btn-sm" id="prevFlashBtn">السابقة</button>
            <button class="btn btn-sm" id="nextFlashBtn">البطاقة التالية</button>
          </div>
        </div>
      `;
    }

    function renderAI() {
      return `
        <div class="card">
          <div class="card-header">
            <div class="card-title">المساعد الذكي الدراسي</div>
            <span class="badge">${state.user.branch === "مهني" ? state.user.spec : state.user.branch}</span>
          </div>

          <div class="tabs-bar">
            <button class="chip ai-preset" data-mode="لخص">لخص النص</button>
            <button class="chip ai-preset" data-mode="اختبار">سوي اختبار</button>
            <button class="chip ai-preset" data-mode="ترجم">ترجم للإنجليزي</button>
            <button class="chip ai-preset" data-mode="بطاقات">اصنع بطاقات مراجعة</button>
          </div>

          <div style="max-height:280px; overflow-y:auto; margin-bottom:12px;">
            ${state.aiHistory.map(m => `
              <div class="list-item" style="background:${m.role === "ai" ? "var(--ice-tint)" : "var(--bg-subtle)"}; white-space:pre-line;">
                <div style="font-size:13px;"><strong>${m.role === "ai" ? "المساعد الذكي:" : "أنت:"}</strong>\n${m.text}</div>
              </div>
            `).join("")}
          </div>

          <form id="aiForm">
            <div class="field">
              <label>اكتب سؤالك أو الصق المادة الدراسية هنا</label>
              <textarea id="aiPromptInput" rows="3" placeholder="مثال: اشرح قانون أوم أو لخص موضوع الشبكات أو سوّي لي سؤالين اختيار من متعدد"></textarea>
            </div>
            <button type="submit" class="btn">إرسال للمساعد</button>
          </form>
        </div>
      `;
    }

    function renderHub() {
      const pollsHtml = state.polls.map(p => {
        const totalVotes = p.options.reduce((acc, o) => acc + o.votes, 0) || 1;
        return `
          <div class="card" style="background:var(--bg-subtle); margin-bottom:10px;">
            <strong style="font-size:14px; display:block; margin-bottom:8px;">${p.question}</strong>
            ${p.options.map(o => {
              const pct = Math.round((o.votes / totalVotes) * 100);
              const selected = p.votedOption === o.id;
              return `
                <div style="margin-bottom:8px;">
                  <button class="btn btn-secondary btn-sm vote-btn" data-poll="${p.id}" data-opt="${o.id}" style="width:100%; justify-content:space-between; ${selected ? "border-color:var(--ice);" : ""}">
                    <span>${selected ? "✓ " : ""}${o.text}</span>
                    <span>${pct}% (${o.votes})</span>
                  </button>
                </div>
              `;
            }).join("")}
          </div>
        `;
      }).join("");

      return `
        <div class="card">
          <div class="card-header">
            <div class="card-title">إعلانات الشعبة الرسمية</div>
            ${state.user.role === "مراقب الشعبة" ? `<button class="btn btn-sm" id="addAnnBtn">+ نشر إعلان</button>` : `<span class="badge badge-navy">قراءة فقط</span>`}
          </div>
          ${state.announcements.map(a => `
            <div class="list-item">
              <div>
                <strong>${a.title}</strong>
                <div class="muted" style="margin-top:3px;">${a.body}</div>
              </div>
              <span class="muted">${a.time}</span>
            </div>
          `).join("")}
        </div>

        <div class="card">
          <div class="card-title" style="margin-bottom:10px;">الاستفتاءات السريعة</div>
          ${pollsHtml}
        </div>

        <div class="card">
          <div class="card-title" style="margin-bottom:10px;">الأسئلة والأجوبة بين الطلاب</div>
          <form id="qaForm" style="margin-bottom:12px;">
            <div class="field">
              <label>اطرح سؤالاً دراسياً للشعبة</label>
              <input type="text" id="qaQuestionInput" placeholder="اكتب سؤالك هنا..." required />
            </div>
            <button type="submit" class="btn btn-sm">نشر السؤال</button>
          </form>
          ${state.qaPosts.map(q => `
            <div class="list-item">
              <div>
                <strong>${q.question}</strong>
                <div class="muted">بواسطة ${q.author} • ${q.subject}</div>
                <div style="font-size:13px; margin-top:5px; color:var(--ice);">الإجابة: ${q.answer}</div>
              </div>
            </div>
          `).join("")}
        </div>
      `;
    }

    function bindDynamicEvents() {
      document.querySelectorAll(".task-toggle").forEach(cb => {
        cb.addEventListener("change", () => {
          const item = state.tasks.find(t => String(t.id) === cb.dataset.id);
          if (item) {
            item.done = cb.checked;
            logEvent(`تحديث حالة مهمة: ${item.title}`);
            render();
          }
        });
      });

      document.querySelectorAll(".task-del").forEach(btn => {
        btn.addEventListener("click", () => {
          state.tasks = state.tasks.filter(t => String(t.id) !== btn.dataset.id);
          logEvent("حذف مهمة من قائمة الواجبات");
          render();
        });
      });

      const addTaskForm = document.getElementById("addTaskForm");
      if (addTaskForm) {
        addTaskForm.addEventListener("submit", e => {
          e.preventDefault();
          const title = document.getElementById("taskTitle").value.trim();
          const subject = document.getElementById("taskSubject").value;
          const category = document.getElementById("taskCategory").value;
          if (!title) return;
          state.tasks.unshift({ id: Date.now(), title, subject, category, done: false });
          logEvent(`إضافة ${category}: ${title} (${subject})`);
          showToast("تمت الإضافة");
          render();
        });
      }

      const addLibForm = document.getElementById("addLibForm");
      if (addLibForm) {
        addLibForm.addEventListener("submit", e => {
          e.preventDefault();
          const title = document.getElementById("libTitle").value.trim();
          const subject = document.getElementById("libSubject").value;
          if (!title) return;
          state.library.unshift({ id: Date.now(), title, subject, type: "ملف دراسي", offline: true });
          logEvent(`إضافة ملف للمكتبة: ${title}`);
          showToast("تمت إضافة الملف");
          render();
        });
      }

      document.querySelectorAll(".lib-offline").forEach(btn => {
        btn.addEventListener("click", () => {
          const item = state.library.find(x => String(x.id) === btn.dataset.id);
          if (item) {
            item.offline = !item.offline;
            saveState();
            showToast(item.offline ? "متاح للقراءة دون إنترنت" : "تمت إزالته من الحفظ المحلي");
            render();
          }
        });
      });

      const saveNotebookBtn = document.getElementById("saveNotebookBtn");
      if (saveNotebookBtn) {
        saveNotebookBtn.addEventListener("click", () => {
          state.notebookText = document.getElementById("notebookArea").value;
          saveState();
          showToast("تم حفظ ملاحظات دفتري");
        });
      }

      const pPages = document.getElementById("plannerPagesInput");
      const pDays = document.getElementById("plannerDaysInput");
      if (pPages && pDays) {
        const updatePlanner = () => {
          state.plannerPages = Math.max(1, Number(pPages.value) || 1);
          state.plannerDays = Math.max(1, Number(pDays.value) || 1);
          saveState();
          render();
        };
        pPages.addEventListener("change", updatePlanner);
        pDays.addEventListener("change", updatePlanner);
      }

      const flashcardBox = document.getElementById("flashcardBox");
      if (flashcardBox) {
        flashcardBox.addEventListener("click", () => {
          state.flashFlipped = !state.flashFlipped;
          saveState();
          render();
        });
      }
      const prevFlashBtn = document.getElementById("prevFlashBtn");
      const nextFlashBtn = document.getElementById("nextFlashBtn");
      if (prevFlashBtn) prevFlashBtn.addEventListener("click", () => {
        state.flashFlipped = false;
        state.flashIndex = (state.flashIndex - 1 + state.flashcards.length) % state.flashcards.length;
        render();
      });
      if (nextFlashBtn) nextFlashBtn.addEventListener("click", () => {
        state.flashFlipped = false;
        state.flashIndex = (state.flashIndex + 1) % state.flashcards.length;
        render();
      });

      document.querySelectorAll(".ai-preset").forEach(btn => {
        btn.addEventListener("click", () => {
          const inp = document.getElementById("aiPromptInput");
          if (!inp) return;
          const mode = btn.dataset.mode;
          const base = inp.value.trim() || "موضوع الدرس الحالي";
          inp.value = `${mode}: ${base}`;
        });
      });

      const aiForm = document.getElementById("aiForm");
      if (aiForm) {
        aiForm.addEventListener("submit", e => {
          e.preventDefault();
          const inp = document.getElementById("aiPromptInput");
          const promptText = inp.value.trim();
          if (!promptText) return;
          state.aiHistory.push({ role: "user", text: promptText });

          let reply = "";
          if (promptText.includes("اختبار")) {
            reply = "سؤال تجريبي:\n1) ما الخطوة الأولى لحل مسألة علمية أو محاسبية بشكل منظم؟\nأ- قراءة المعطيات وتحديد المطلوب\nب- التخمين العشوائي\nالجواب الصحيح: أ.";
          } else if (promptText.includes("ترجم")) {
            reply = "Translation / Study Key:\nKey academic terms and structured notes prepared for your study review.";
          } else if (promptText.includes("بطاقات")) {
            reply = "بطاقة مراجعة جديدة:\n• المفهوم: ربط الفكرة الأساسية بالقانون أو القاعدة.\n• التطبيق: مراجعة مثال محلول خطوة بخطوة.";
          } else {
            reply = `ملخص منظم حول (${promptText}):\n1. حدد الفكرة الرئيسية والقانون أو القاعدة المرتبطة بها.\n2. راجع مثالاً محلولاً واحداً وتأكد من الوحدات أو الشروط.\n3. اختبر نفسك بسؤال قصير لتثبيت المعلومة.`;
          }

          state.aiHistory.push({ role: "ai", text: reply });
          logEvent("استخدام المساعد الذكي الدراسي");
          inp.value = "";
          render();
        });
      }

      document.querySelectorAll(".vote-btn").forEach(btn => {
        btn.addEventListener("click", () => {
          const poll = state.polls.find(p => String(p.id) === btn.dataset.poll);
          if (!poll) return;
          if (poll.votedOption) {
            const prev = poll.options.find(o => o.id === poll.votedOption);
            if (prev && prev.votes > 0) prev.votes -= 1;
          }
          const chosen = poll.options.find(o => o.id === btn.dataset.opt);
          if (chosen) {
            chosen.votes += 1;
            poll.votedOption = chosen.id;
          }
          logEvent(`تصويت في استفتاء الشعبة: ${chosen ? chosen.text : ""}`);
          render();
        });
      });

      const qaForm = document.getElementById("qaForm");
      if (qaForm) {
        qaForm.addEventListener("submit", e => {
          e.preventDefault();
          const qInp = document.getElementById("qaQuestionInput");
          const question = qInp.value.trim();
          if (!question) return;
          state.qaPosts.unshift({
            id: Date.now(),
            author: state.user.name,
            subject: getSubjectsForCurrentUser()[0],
            question,
            answer: "بانتظار مشاركة بقية الطلاب أو المراقب."
          });
          logEvent(`طرح سؤال في الشعبة: ${question}`);
          qInp.value = "";
          render();
        });
      }

      const addAnnBtn = document.getElementById("addAnnBtn");
      if (addAnnBtn) {
        addAnnBtn.addEventListener("click", () => {
          const title = prompt("عنوان الإعلان الرسمي للشعبة:");
          if (!title) return;
          const body = prompt("تفاصيل الإعلان:") || "";
          state.announcements.unshift({
            id: Date.now(),
            title: title.trim(),
            body: body.trim(),
            time: "الآن",
            pinned: true
          });
          state.announcements.forEach((a, idx) => { if (idx > 0) a.pinned = false; });
          logEvent(`نشر إعلان جديد من المراقب: ${title.trim()}`);
          render();
        });
      }

      const saveWebhookBtn = document.getElementById("saveWebhookBtn");
      if (saveWebhookBtn) {
        saveWebhookBtn.addEventListener("click", () => {
          state.reportWebhookUrl = document.getElementById("webhookInput").value.trim();
          saveState();
          showToast("تم حفظ رابط إرسال التقارير");
        });
      }

      const copyReportBtn = document.getElementById("copyReportBtn");
      if (copyReportBtn) {
        copyReportBtn.addEventListener("click", () => {
          const summary = `تقرير منصة صفي (${SUPER_ADMIN_EMAIL})\nالمجموعة: ${getTrackSummary()}\nآخر الأحداث:\n` +
            state.activityLogs.slice(0, 6).map(l => `- [${l.time}] ${l.event}`).join("\n");
          navigator.clipboard?.writeText(summary).catch(() => {});
          showToast("تم نسخ ملخص التقرير");
        });
      }
    }

    function toggleSpecSelect(branchId, wrapId) {
      const branch = document.getElementById(branchId).value;
      document.getElementById(wrapId).classList.toggle("hidden", branch !== "مهني");
    }

    document.querySelectorAll(".nav-btn").forEach(btn => {
      btn.addEventListener("click", () => setTab(btn.dataset.tab));
    });

    document.getElementById("themeToggleBtn").addEventListener("click", () => {
      state.darkMode = !state.darkMode;
      saveState();
      applyTheme();
    });

    document.getElementById("openInviteBtn").addEventListener("click", () => {
      updateHeader();
      document.getElementById("inviteModal").classList.add("open");
    });

    document.getElementById("openProfileBtn").addEventListener("click", () => {
      document.getElementById("inpName").value = state.user.name;
      document.getElementById("inpUsername").value = state.user.username;
      document.getElementById("inpEmail").value = state.user.email;
      document.getElementById("inpRole").value = state.user.role;
      document.getElementById("inpGrade").value = state.user.grade;
      document.getElementById("inpBranch").value = state.user.branch;
      document.getElementById("inpSpec").value = state.user.spec || "الأمن السيبراني";
      document.getElementById("inpSchool").value = state.user.school;
      document.getElementById("inpSection").value = state.user.section;
      document.getElementById("inpSpecWrap").classList.toggle("hidden", state.user.branch !== "مهني");
      document.getElementById("profileModal").classList.add("open");
    });

    document.querySelectorAll("[data-close]").forEach(btn => {
      btn.addEventListener("click", () => {
        document.getElementById(btn.dataset.close).classList.remove("open");
      });
    });

    document.getElementById("copyInviteLinkBtn").addEventListener("click", () => {
      const val = document.getElementById("inviteLinkInput").value;
      navigator.clipboard?.writeText(val).catch(() => {});
      showToast("تم نسخ رابط الدعوة");
    });

    document.getElementById("regenCodeBtn").addEventListener("click", () => {
      state.invite.code = String(Math.floor(100000 + Math.random() * 900000));
      logEvent(`توليد رمز دعوة جديد: ${state.invite.code}`);
      updateHeader();
      showToast("تم توليد رمز جديد");
    });

    document.getElementById("applyJoinCodeBtn").addEventListener("click", () => {
      const raw = document.getElementById("joinCodeInput").value.trim();
      if (!raw) return;
      const codeMatch = raw.match(/\d{6}/);
      state.invite.code = codeMatch ? codeMatch[0] : raw.slice(0, 8);
      logEvent(`انضمام عبر رابط/رمز دعوة: ${state.invite.code}`);
      updateHeader();
      document.getElementById("inviteModal").classList.remove("open");
      showToast("تم الانضمام بنجاح");
    });

    document.getElementById("createRoomBtn").addEventListener("click", () => {
      const grade = document.getElementById("roomGradeSelect").value;
      const branch = document.getElementById("roomBranchSelect").value;
      const spec = document.getElementById("roomSpecSelect").value;
      const section = document.getElementById("roomSectionInput").value.trim() || "شعبة أ";

      state.user.grade = grade;
      state.user.branch = branch;
      if (branch === "مهني") state.user.spec = spec;
      state.user.section = section;
      state.invite.code = String(Math.floor(100000 + Math.random() * 900000));
      logEvent(`إنشاء/تحديث شعبة: ${getTrackSummary()}`);
      saveState();
      updateHeader();
      render();
      showToast("تم تحديث رابط الدعوة للشعبة");
    });

    document.getElementById("profileForm").addEventListener("submit", e => {
      e.preventDefault();
      state.user.name = document.getElementById("inpName").value.trim();
      state.user.username = document.getElementById("inpUsername").value.trim();
      state.user.email = document.getElementById("inpEmail").value.trim();
      state.user.role = document.getElementById("inpRole").value;
      state.user.grade = document.getElementById("inpGrade").value;
      state.user.branch = document.getElementById("inpBranch").value;
      state.user.spec = document.getElementById("inpSpec").value;
      state.user.school = document.getElementById("inpSchool").value.trim();
      state.user.section = document.getElementById("inpSection").value.trim() || "شعبة أ";

      logEvent(`تحديث بيانات الحساب (${state.user.username} - ${state.user.email})`);
      saveState();
      document.getElementById("profileModal").classList.remove("open");
      showToast("تم حفظ بيانات الحساب");
      render();
    });

    document.getElementById("quickAdminBtn").addEventListener("click", () => {
      document.getElementById("inpEmail").value = SUPER_ADMIN_EMAIL;
      document.getElementById("inpRole").value = "مراقب الشعبة";
      showToast("تم تعيين بريد المشرف العام — اضغط حفظ البيانات");
    });

    // قراءة رمز الدعوة من الرابط إن وُجد
    const urlParams = new URLSearchParams(window.location.search);
    if (urlParams.get("invite")) {
      state.invite.code = urlParams.get("invite");
      logEvent(`فتح التطبيق عبر رابط دعوة: ${state.invite.code}`);
    }

    render();
  </script>
</body>
</html>
