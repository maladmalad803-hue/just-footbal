[nwes.html](https://github.com/user-attachments/files/36511459/nwes.html)

<!doctype html>
<html lang="ar" dir="rtl">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>just.footbal | عالم كرة القدم</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Font: Cairo & Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&family=Inter:wght@600;700;800&display=swap"
      rel="stylesheet"
    />

    <script>
      tailwind.config = {
        theme: {
          extend: {
            fontFamily: {
              cairo: ["Cairo", "sans-serif"],
              inter: ["Inter", "sans-serif"],
            },
            colors: {
              pitch: {
                dark: "#050b09",
                card: "#0b1612",
                surface: "#0f201a",
                emerald: "#10b981",
                glow: "#059669",
                gold: "#f59e0b",
                goldLight: "#fbbf24",
              },
            },
          },
        },
      };
    </script>

    <style>
      * {
        box-sizing: border-box;
      }

      body {
        font-family: "Cairo", sans-serif;
        background-color: #050b09;
        background-image:
          radial-gradient(
            circle at 15% 15%,
            rgba(16, 185, 129, 0.14) 0%,
            transparent 40%
          ),
          radial-gradient(
            circle at 85% 20%,
            rgba(245, 158, 11, 0.1) 0%,
            transparent 38%
          ),
          radial-gradient(
            circle at 50% 90%,
            rgba(5, 150, 105, 0.12) 0%,
            transparent 45%
          );
        background-attachment: fixed;
        color: #f1f5f9;
        min-height: 100vh;
        overflow-x: hidden;
      }

      /* Glassmorphism Cards */
      .glass-card {
        background: rgba(11, 22, 18, 0.78);
        backdrop-filter: blur(14px);
        -webkit-backdrop-filter: blur(14px);
        border: 1px solid rgba(16, 185, 129, 0.2);
        box-shadow: 0 10px 30px rgba(0, 0, 0, 0.38);
        transition:
          transform 0.25s ease,
          border-color 0.25s ease,
          box-shadow 0.25s ease;
      }

      .glass-card:hover {
        border-color: rgba(16, 185, 129, 0.55);
        box-shadow: 0 12px 32px rgba(16, 185, 129, 0.14);
      }

      .gold-glow {
        border-color: rgba(245, 158, 11, 0.45);
        box-shadow: 0 0 22px rgba(245, 158, 11, 0.12);
      }

      /* Ticker Animation */
      @keyframes tickerMove {
        0% {
          transform: translateX(0);
        }
        100% {
          transform: translateX(50%);
        }
      }

      .ticker-track {
        display: flex;
        width: max-content;
        animation: tickerMove 38s linear infinite;
      }

      .ticker-track:hover {
        animation-play-state: paused;
      }

      /* Soccer Pitch Styling */
      .soccer-pitch {
        position: relative;
        background: repeating-linear-gradient(
          to bottom,
          rgba(6, 78, 59, 0.92) 0%,
          rgba(6, 78, 59, 0.92) 10%,
          rgba(4, 96, 72, 0.92) 10%,
          rgba(4, 96, 72, 0.92) 20%
        );
        border: 3px solid rgba(255, 255, 255, 0.72);
        border-radius: 16px;
        overflow: hidden;
        min-height: 520px;
        box-shadow: inset 0 0 60px rgba(0, 0, 0, 0.45);
      }

      .pitch-center-line {
        position: absolute;
        top: 50%;
        left: 0;
        right: 0;
        height: 2px;
        background: rgba(255, 255, 255, 0.65);
      }

      .pitch-center-circle {
        position: absolute;
        top: 50%;
        left: 50%;
        width: 110px;
        height: 110px;
        transform: translate(-50%, -50%);
        border: 2px solid rgba(255, 255, 255, 0.65);
        border-radius: 50%;
      }

      .pitch-box-top {
        position: absolute;
        top: 0;
        left: 50%;
        transform: translateX(-50%);
        width: 56%;
        height: 15%;
        border: 2px solid rgba(255, 255, 255, 0.65);
        border-top: none;
      }

      .pitch-box-bottom {
        position: absolute;
        bottom: 0;
        left: 50%;
        transform: translateX(-50%);
        width: 56%;
        height: 15%;
        border: 2px solid rgba(255, 255, 255, 0.65);
        border-bottom: none;
      }

      .player-node {
        position: absolute;
        transform: translate(-50%, -50%);
        display: flex;
        flex-direction: column;
        align-items: center;
        cursor: pointer;
        transition: transform 0.2s ease;
        z-index: 10;
      }

      .player-node:hover {
        transform: translate(-50%, -50%) scale(1.12);
        z-index: 20;
      }

      /* Smooth View Entrance */
      .fade-in {
        animation: fadeInUp 0.35s ease forwards;
      }

      @keyframes fadeInUp {
        from {
          opacity: 0;
          transform: translateY(12px);
        }
        to {
          opacity: 1;
          transform: translateY(0);
        }
      }

      /* Custom Scrollbar */
      ::-webkit-scrollbar {
        width: 8px;
        height: 8px;
      }
      ::-webkit-scrollbar-track {
        background: #050b09;
      }
      ::-webkit-scrollbar-thumb {
        background: #059669;
        border-radius: 99px;
      }
      ::-webkit-scrollbar-thumb:hover {
        background: #10b981;
      }
    </style>
  </head>
  <body class="antialiased selection:bg-emerald-500 selection:text-black">
    <!-- Breaking News Ticker -->
    <div
      class="bg-gradient-to-l from-emerald-950 via-emerald-900 to-emerald-950 border-b border-emerald-500/30 py-2 overflow-hidden relative z-50"
    >
      <div class="flex items-center">
        <div
          class="bg-amber-500 text-slate-950 font-extrabold text-xs px-3 py-1 rounded-l-lg shadow-lg z-10 shrink-0 mr-0 flex items-center gap-1.5"
        >
          <span class="w-2 h-2 rounded-full bg-red-600 animate-ping"></span>
          عاجل
        </div>
        <div class="overflow-hidden flex-1">
          <div
            id="ticker-content"
            class="ticker-track text-xs sm:text-sm font-semibold text-emerald-100 gap-10 px-4"
          >
            <!-- Populated dynamically via JS -->
          </div>
        </div>
      </div>
    </div>

    <!-- Navbar -->
    <header
      class="sticky top-0 z-40 glass-card border-x-0 border-t-0 rounded-none border-b border-emerald-500/25"
    >
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <!-- Logo -->
          <button
            onclick="navigateTo('home')"
            class="flex items-center gap-2.5 group focus:outline-none"
          >
            <div
              class="w-10 h-10 rounded-xl bg-gradient-to-br from-emerald-500 to-emerald-700 flex items-center justify-center text-2xl shadow-lg shadow-emerald-500/25 group-hover:scale-105 transition"
            >
              ⚽
            </div>
            <div class="text-right">
              <div
                class="font-inter font-extrabold text-xl tracking-tight leading-none text-white"
                dir="ltr"
              >
                just.<span class="text-emerald-400">foot</span
                ><span class="text-amber-400">bal</span>
              </div>
              <span class="text-[11px] text-emerald-300/80 font-semibold block"
                >نبض كرة القدم لحظة بلحظة</span
              >
            </div>
          </button>

          <!-- Search Bar -->
          <div
            class="relative flex-1 min-w-[200px] max-w-md order-3 md:order-2 w-full md:w-auto"
          >
            <div class="relative">
              <input
                id="global-search"
                type="text"
                placeholder="ابحث عن خبر، فريق، لاعب، مباراة أو صفقة..."
                oninput="handleSearch(this.value)"
                class="w-full bg-slate-950/75 border border-emerald-500/35 focus:border-amber-400 rounded-xl py-2.5 pr-10 pl-4 text-sm text-white placeholder-slate-400 outline-none transition shadow-inner"
              />
              <svg
                class="w-4 h-4 text-emerald-400 absolute right-3.5 top-1/2 -translate-y-1/2 pointer-events-none"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  d="M21 21l-4.35-4.35M17 11a6 6 0 11-12 0 6 6 0 0112 0z"
                />
              </svg>
            </div>
            <!-- Live Search Dropdown -->
            <div
              id="search-results"
              class="hidden absolute top-full mt-2 w-full glass-card rounded-2xl border border-emerald-500/40 shadow-2xl max-h-96 overflow-y-auto z-50 p-2"
            ></div>
          </div>

          <!-- Refresh & Status -->
          <div class="flex items-center gap-2 order-2 md:order-3">
            <div
              class="hidden sm:flex flex-col text-left text-[11px] text-slate-400 leading-tight ml-1"
            >
              <span>آخر تحديث:</span>
              <span id="last-updated" class="text-emerald-300 font-bold"
                >--:--</span
              >
            </div>
            <button
              id="refresh-btn"
              onclick="refreshLiveData()"
              class="flex items-center gap-1.5 bg-gradient-to-l from-emerald-600 to-emerald-500 hover:from-emerald-500 hover:to-emerald-400 text-slate-950 font-bold text-xs sm:text-sm px-3.5 py-2 rounded-xl shadow-lg shadow-emerald-600/20 transition active:scale-95"
            >
              <svg
                id="refresh-icon"
                class="w-4 h-4"
                fill="none"
                stroke="currentColor"
                stroke-width="2.2"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"
                />
              </svg>
              <span>تحديث الآن</span>
            </button>
          </div>
        </div>

        <!-- Navigation Tabs -->
        <nav
          class="flex items-center gap-1.5 sm:gap-2 overflow-x-auto pt-3 mt-2 border-t border-white/5 pb-1 no-scrollbar"
        >
          <button
            data-tab="home"
            onclick="navigateTo('home')"
            class="nav-tab whitespace-nowrap px-4 py-2 rounded-xl text-sm font-bold transition"
          >
            🏠 الرئيسية
          </button>
          <button
            data-tab="matches"
            onclick="navigateTo('matches')"
            class="nav-tab whitespace-nowrap px-4 py-2 rounded-xl text-sm font-bold transition"
          >
            ⚔️ المباريات
          </button>
          <button
            data-tab="standings"
            onclick="navigateTo('standings')"
            class="nav-tab whitespace-nowrap px-4 py-2 rounded-xl text-sm font-bold transition"
          >
            🏆 ترتيب الدوريات
          </button>
          <button
            data-tab="teams"
            onclick="navigateTo('teams')"
            class="nav-tab whitespace-nowrap px-4 py-2 rounded-xl text-sm font-bold transition"
          >
            🛡️ الفرق والتشكيلات
          </button>
          <button
            data-tab="transfers"
            onclick="navigateTo('transfers')"
            class="nav-tab whitespace-nowrap px-4 py-2 rounded-xl text-sm font-bold transition"
          >
            🔁 الانتقالات
          </button>
        </nav>
      </div>
    </header>

    <!-- Notification Toast -->
    <div
      id="toast"
      class="fixed bottom-5 left-5 z-50 hidden glass-card border-amber-400/60 px-4 py-3 rounded-xl text-sm font-bold text-amber-200 shadow-2xl flex items-center gap-2"
    >
      <span id="toast-icon">✅</span>
      <span id="toast-text">تم التحديث بنجاح</span>
    </div>

    <!-- Main Dynamic Container -->
    <main
      id="app-content"
      class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8 min-h-[68vh]"
    >
      <!-- Views are rendered dynamically here -->
    </main>

    <!-- Footer -->
    <footer
      class="mt-12 border-t border-emerald-500/20 bg-slate-950/75 backdrop-blur-md"
    >
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
        <div
          class="flex flex-col md:flex-row items-center justify-between gap-4"
        >
          <div class="flex items-center gap-2.5">
            <span class="text-2xl">⚽</span>
            <div>
              <div
                class="font-inter font-extrabold text-lg text-white"
                dir="ltr"
              >
                just.<span class="text-emerald-400">foot</span
                ><span class="text-amber-400">bal</span>
              </div>
              <p class="text-xs text-slate-400">
                بوابتك الرياضية العربية لأخبار المباريات، الترتيب، التشكيلات
                وسوق الانتقالات.
              </p>
            </div>
          </div>
          <div
            class="flex flex-wrap justify-center gap-4 text-xs text-slate-400"
          >
            <button
              onclick="navigateTo('home')"
              class="hover:text-emerald-400 transition"
            >
              الرئيسية
            </button>
            <button
              onclick="navigateTo('matches')"
              class="hover:text-emerald-400 transition"
            >
              المباريات
            </button>
            <button
              onclick="navigateTo('standings')"
              class="hover:text-emerald-400 transition"
            >
              ترتيب الدوريات
            </button>
            <button
              onclick="navigateTo('teams')"
              class="hover:text-emerald-400 transition"
            >
              الفرق والتشكيلات
            </button>
            <button
              onclick="navigateTo('transfers')"
              class="hover:text-emerald-400 transition"
            >
              الانتقالات
            </button>
          </div>
        </div>
        <div
          class="mt-6 pt-4 border-t border-white/5 text-center text-xs text-slate-500"
        >
          © 2026
          <span class="font-inter font-bold text-emerald-400" dir="ltr"
            >just.footbal</span
          >
          — جميع الحقوق محفوظة • يتم جلب الأخبار الحية تلقائياً مع دعم العمل
          بدون إنترنت.
        </div>
      </div>
    </footer>

    <script>
      // =========================================================================
      // 1. RICH FALLBACK & CORE DATA (Teams, Lineups, Standings, Matches, Transfers, News)
      // =========================================================================

      const fallbackNews = [
        {
          id: "n1",
          title:
            "قمة نارية في دوري أبطال أوروبا: ريال مدريد يقلب الطاولة بهدف قاتل في الدقائق الأخيرة",
          category: "دوري الأبطال",
          date: "2026-12-17",
          time: "منذ ساعتين",
          source: "just.footbal",
          image:
            "https://placehold.co/900x500/064e3b/fbbf24?text=just.footbal+%7C+%D9%82%D9%85%D8%A9+%D8%A3%D9%88%D8%B1%D9%88%D8%A8%D8%A7",
          summary:
            "شهدت المواجهة الأوروبية المرتقبة إثارة غير مسبوقة بعد عودة درامية في الشوط الثاني وسط حضور جماهيري غفير.",
          content: `في واحدة من أجمل ليالي دوري أبطال أوروبا هذا الموسم، نجح ريال مدريد في انتزاع فوز مثير بعد أن كان متأخراً في النتيجة حتى الدقيقة 78.\n\nاعتمد الفريق على الضغط العالي وتبديلات هجومية جريئة فتحت المساحات أمام الأطراف السريعة، ليتمكن من تسجيل هدفين متتاليين وسط ذهول الدفاع المنافس.\n\nوأكد المدرب في المؤتمر الصحفي عقب اللقاء أن الروح القتالية وخبرة اللاعبين في المباريات الكبرى كانت كلمة السر في حسم النقاط الثلاث وصدارة المجموعة.`,
        },
        {
          id: "n2",
          title:
            "برشلونة يواصل صحوته المحلية برباعية رائعة وتألق لافت للمواهب الشابة",
          category: "الدوري الإسباني",
          date: "2026-12-17",
          time: "منذ 3 ساعات",
          source: "just.footbal",
          image:
            "https://placehold.co/800x450/0f172a/10b981?text=%D8%A7%D9%84%D8%AF%D9%88%D8%B1%D9%8A+%D8%A7%D9%84%D8%A5%D8%B3%D8%A8%D8%A7%D9%86%D9%8A",
          summary:
            "أداء هجومي ممتع وسيطرة شبه كاملة على وسط الملعب تمنح الفريق دفعة معنوية كبيرة قبل الكلاسيكو المنتظر.",
          content: `قدم برشلونة عرضاً كروياً راقياً أمام جماهيره في الجولة الحالية من الدوري الإسباني، حيث فرض أسلوب الاستحواذ والتمريرات القصيرة منذ صافرة البداية.\n\nوبرزت المواهب الشابة بصناعة الفارق عبر المراوغات والتسديدات الدقيقة من خارج المنطقة، ليؤكد الفريق جاهزيته الكاملة للمنافسة على اللقب حتى الجولات الأخيرة.`,
        },
        {
          id: "n3",
          title:
            "الرجاء والوداد يشعلان سباق الصدارة في البطولة المغربية الاحترافية",
          category: "الدوري المغربي",
          date: "2026-12-16",
          time: "منذ 5 ساعات",
          source: "just.footbal",
          image:
            "https://placehold.co/800x450/065f46/ffffff?text=%D8%A7%D9%84%D8%A8%D8%B7%D9%88%D9%84%D8%A9+%D8%A7%D9%84%D9%85%D8%BA%D8%B1%D8%A8%D9%8A%D8%A9",
          summary:
            "تقارب كبير في النقاط بين فرق المقدمة يرفع من وتيرة الإثارة قبل انطلاق الجولات الحاسمة من الموسم.",
          content: `تتواصل المنافسة الشرسة في البطولة الاحترافية المغربية، حيث تبتعد فرق المقدمة بفارق ضئيل من النقاط.\n\nويستعد كل من الرجاء الرياضي والوداد الرياضي والجيش الملكي لمواجهات قوية خارج الديار، وسط ترقب جماهيري كبير وأجواء حماسية في المدرجات المغربية.`,
        },
        {
          id: "n4",
          title: "ليفربول يحسم قمة البريميرليغ ويعزز صدارته بفارق مريح",
          category: "الدوري الإنجليزي",
          date: "2026-12-16",
          time: "منذ 7 ساعات",
          source: "just.footbal",
          image:
            "https://placehold.co/800x450/7f1d1d/fbbf24?text=Premier+League",
          summary:
            "تألق هجومي وتنظيم دفاعي محكم يقود الريدز إلى فوز جديد يحافظ على سجلهم الخالي من الهزائم على ملعب أنفيلد.",
          content: `واصل ليفربول سلسلة انتصاراته المتتالية في الدوري الإنجليزي الممتاز بعد تغلبه على منافس مباشر في صراع المربع الذهبي.\n\nوشهدت المباراة سرعة هائلة في التحولات الهجومية وتألقاً لافتاً لحارس المرمى الذي تصدى لعدة فرص محققة.`,
        },
        {
          id: "n5",
          title:
            "انفراجة في سوق الانتقالات الشتوية: أندية أوروبا تتسابق لضم صانع ألعاب مغربي",
          category: "الانتقالات",
          date: "2026-12-15",
          time: "أمس",
          source: "just.footbal",
          image:
            "https://placehold.co/800x450/1e293b/f59e0b?text=%D8%B3%D9%88%D9%82+%D8%A7%D9%84%D8%A7%D9%86%D8%AA%D9%82%D8%A7%D9%84%D8%A7%D8%AA",
          summary:
            "تقارير إعلامية تؤكد وجود عروض رسمية بقيم مالية مرتفعة من أندية إنجليزية وإسبانية.",
          content: `مع اقتراب فترة الانتقالات الشتوية، تتجه الأنظار إلى التحركات المكثفة التي تجريها الأندية الكبرى لتدعيم صفوفها.\n\nوتشير المصادر إلى أن مفاوضات متقدمة تدور حالياً في الكواليس لإتمام صفقات تبادلية ومالية قد تغير موازين القوى في النصف الثاني من الموسم.`,
        },
      ];

      const teamsData = [
        {
          id: "realmadrid",
          name: "ريال مدريد",
          short: "RMA",
          league: "الدوري الإسباني",
          badge: "⚪",
          color: "#f8fafc",
          accent: "#f59e0b",
          coach: "كارلو أنشيلوتي",
          stadium: "سانتياغو برنابيو",
          founded: "1902",
          trophies: "15 دوري أبطال • 36 دوري إسباني",
          formation: "4-3-3",
          description:
            "النادي الملكي الأكثر تتويجاً في تاريخ كرة القدم الأوروبية، يشتهر بهويته الهجومية وشخصيته الفريدة في البطولات القارية.",
          lineup: [
            { name: "كورتوا", num: 1, pos: "GK", x: 50, y: 90 },
            { name: "كارفاخال", num: 2, pos: "RB", x: 84, y: 72 },
            { name: "ميليتاو", num: 3, pos: "CB", x: 62, y: 75 },
            { name: "روديغر", num: 22, pos: "CB", x: 38, y: 75 },
            { name: "ميندي", num: 23, pos: "LB", x: 16, y: 72 },
            { name: "فالفيردي", num: 8, pos: "CM", x: 74, y: 50 },
            { name: "تشواميني", num: 14, pos: "CDM", x: 50, y: 56 },
            { name: "بيلينغهام", num: 5, pos: "CAM", x: 26, y: 46 },
            { name: "رودريغو", num: 11, pos: "RW", x: 80, y: 24 },
            { name: "مبابي", num: 9, pos: "ST", x: 50, y: 18 },
            { name: "فينيسيوس", num: 7, pos: "LW", x: 20, y: 24 },
          ],
          subs: [
            "لونين",
            "كامافينغا",
            "مودريتش",
            "أردا غولر",
            "إبراهيم دياز",
            "إندريك",
          ],
        },
        {
          id: "barcelona",
          name: "برشلونة",
          short: "BAR",
          league: "الدوري الإسباني",
          badge: "🔵🔴",
          color: "#2563eb",
          accent: "#ef4444",
          coach: "هانزي فليك",
          stadium: "سبوتيفاي كامب نو",
          founded: "1899",
          trophies: "5 دوري أبطال • 27 دوري إسباني",
          formation: "4-2-3-1",
          description:
            'عملاق كتالونيا وصاحب مدرسة "لا ماسيا" الشهيرة التي أخرجت أبرز أساطير كرة القدم الحديثة.',
          lineup: [
            { name: "تير شتيغن", num: 1, pos: "GK", x: 50, y: 90 },
            { name: "كوندي", num: 23, pos: "RB", x: 84, y: 72 },
            { name: "كوبارسي", num: 2, pos: "CB", x: 62, y: 75 },
            { name: "إينيغو", num: 5, pos: "CB", x: 38, y: 75 },
            { name: "بالدي", num: 3, pos: "LB", x: 16, y: 72 },
            { name: "كاسادو", num: 17, pos: "CDM", x: 64, y: 55 },
            { name: "بيدري", num: 8, pos: "CM", x: 36, y: 55 },
            { name: "داني أولمو", num: 20, pos: "CAM", x: 50, y: 38 },
            { name: "لامين يامال", num: 19, pos: "RW", x: 82, y: 25 },
            { name: "ليفاندوفسكي", num: 9, pos: "ST", x: 50, y: 16 },
            { name: "رافينيا", num: 11, pos: "LW", x: 18, y: 25 },
          ],
          subs: [
            "إينياكي بينيا",
            "غافي",
            "فيرمين لوبيز",
            "فرينكي دي يونغ",
            "فيران توريس",
            "أراوخو",
          ],
        },
        {
          id: "liverpool",
          name: "ليفربول",
          short: "LIV",
          league: "الدوري الإنجليزي",
          badge: "🔴",
          color: "#dc2626",
          accent: "#fbbf24",
          coach: "أرني سلوت",
          stadium: "أنفيلد",
          founded: "1892",
          trophies: "6 دوري أبطال • 19 دوري إنجليزي",
          formation: "4-2-3-1",
          description:
            "أحد أعرق الأندية الإنجليزية والأوروبية، يعرف بأجوائه الساحرة في أنفيلد وهجومه السريع.",
          lineup: [
            { name: "أليسون", num: 1, pos: "GK", x: 50, y: 90 },
            { name: "أرنولد", num: 66, pos: "RB", x: 84, y: 72 },
            { name: "كوناتي", num: 5, pos: "CB", x: 62, y: 75 },
            { name: "فان دايك", num: 4, pos: "CB", x: 38, y: 75 },
            { name: "روبرتسون", num: 26, pos: "LB", x: 16, y: 72 },
            { name: "غرافيـنبرخ", num: 38, pos: "CDM", x: 64, y: 56 },
            { name: "ماك أليستر", num: 10, pos: "CM", x: 36, y: 56 },
            { name: "سوبوسلاي", num: 8, pos: "CAM", x: 50, y: 38 },
            { name: "محمد صلاح", num: 11, pos: "RW", x: 82, y: 24 },
            { name: "جوتا", num: 20, pos: "ST", x: 50, y: 17 },
            { name: "لويس دياز", num: 7, pos: "LW", x: 18, y: 24 },
          ],
          subs: [
            "كيليهر",
            "كورتيس جونز",
            "نونييز",
            "غاكبو",
            "تسيميكاس",
            "كوانساه",
          ],
        },
        {
          id: "raja",
          name: "الرجاء الرياضي",
          short: "RCA",
          league: "الدوري المغربي",
          badge: "🟢",
          color: "#10b981",
          accent: "#ffffff",
          coach: "ريكاردو سابينتو",
          stadium: "مركب محمد الخامس",
          founded: "1949",
          trophies: "3 دوري أبطال إفريقيا • 13 بطولة مغربية",
          formation: "4-3-3",
          description:
            "النسور الخضر، أحد أعمدة الكرة المغربية والإفريقية ويتميز بقاعدة جماهيرية عالمية.",
          lineup: [
            { name: "الزنيتي", num: 1, pos: "GK", x: 50, y: 90 },
            { name: "بولكسوت", num: 27, pos: "RB", x: 84, y: 72 },
            { name: "خفيفي", num: 4, pos: "CB", x: 62, y: 75 },
            { name: "عراسي", num: 28, pos: "CB", x: 38, y: 75 },
            { name: "بلعامري", num: 5, pos: "LB", x: 16, y: 72 },
            { name: "الزريدة", num: 19, pos: "CM", x: 72, y: 51 },
            { name: "بوغرين", num: 8, pos: "CDM", x: 50, y: 56 },
            { name: "فردوسي", num: 6, pos: "CM", x: 28, y: 51 },
            { name: "بوزوق", num: 26, pos: "RW", x: 80, y: 25 },
            { name: "النفاتي", num: 10, pos: "ST", x: 50, y: 18 },
            { name: "الرحيمي", num: 15, pos: "LW", x: 20, y: 25 },
          ],
          subs: ["لحرار", "المقدم", "موزيتا", "العماري", "زرهوني", "بناني"],
        },
        {
          id: "wydad",
          name: "الوداد الرياضي",
          short: "WAC",
          league: "الدوري المغربي",
          badge: "🔴⚪",
          color: "#ef4444",
          accent: "#f8fafc",
          coach: "رولاني موكوينا",
          stadium: "مركب محمد الخامس",
          founded: "1937",
          trophies: "3 دوري أبطال إفريقيا • 22 بطولة مغربية",
          formation: "4-3-3",
          description:
            "وداد الأمة، النادي الأكثر تتويجاً بالبطولة الوطنية المغربية وصاحب الحضور القوي في المسابقات الإفريقية.",
          lineup: [
            { name: "المطيع", num: 32, pos: "GK", x: 50, y: 90 },
            { name: "موفيد", num: 22, pos: "RB", x: 84, y: 72 },
            { name: "حركاس", num: 4, pos: "CB", x: 62, y: 75 },
            { name: "البطو", num: 16, pos: "CB", x: 38, y: 75 },
            { name: "بوشتة", num: 18, pos: "LB", x: 16, y: 72 },
            { name: "مباريك", num: 6, pos: "CDM", x: 50, y: 57 },
            { name: "بيدرينيو", num: 8, pos: "CM", x: 72, y: 49 },
            { name: "أرثر", num: 10, pos: "CM", x: 28, y: 49 },
            { name: "مايلولا", num: 11, pos: "RW", x: 80, y: 25 },
            { name: "نيانغ", num: 9, pos: "ST", x: 50, y: 18 },
            { name: "رايحي", num: 7, pos: "LW", x: 20, y: 25 },
          ],
          subs: [
            "أقزداو",
            "المترجي",
            "سيدي بنعبيد",
            "الساخي",
            "محروس",
            "الناصيري",
          ],
        },
      ];

      const matchesData = [
        {
          id: "m1",
          status: "upcoming",
          league: "الدوري الإسباني",
          homeId: "realmadrid",
          homeName: "ريال مدريد",
          awayId: "barcelona",
          awayName: "برشلونة",
          homeScore: null,
          awayScore: null,
          date: "السبت 19 ديسمبر 2026",
          time: "20:00",
          stadium: "سانتياغو برنابيو",
          referee: "خيسوس خيل مانزانو",
          channel: "beIN Sports 1 HD",
          stats: {
            possession: [52, 48],
            shots: [0, 0],
            corners: [0, 0],
            fouls: [0, 0],
          },
        },
        {
          id: "m2",
          status: "upcoming",
          league: "الدوري المغربي",
          homeId: "raja",
          homeName: "الرجاء الرياضي",
          awayId: "wydad",
          awayName: "الوداد الرياضي",
          homeScore: null,
          awayScore: null,
          date: "الأحد 20 ديسمبر 2026",
          time: "18:00",
          stadium: "مركب محمد الخامس",
          referee: "رضوان جيد",
          channel: "الرياضية المغربية TNT",
          stats: {
            possession: [50, 50],
            shots: [0, 0],
            corners: [0, 0],
            fouls: [0, 0],
          },
        },
        {
          id: "m3",
          status: "upcoming",
          league: "الدوري الإنجليزي",
          homeId: "liverpool",
          homeName: "ليفربول",
          awayId: "realmadrid",
          awayName: "ريال مدريد",
          homeScore: null,
          awayScore: null,
          date: "الأربعاء 23 ديسمبر 2026",
          time: "20:00",
          stadium: "أنفيلد",
          referee: "مايكل أوليفر",
          channel: "beIN Sports 2 HD",
          stats: {
            possession: [50, 50],
            shots: [0, 0],
            corners: [0, 0],
            fouls: [0, 0],
          },
        },
        {
          id: "m4",
          status: "past",
          league: "دوري أبطال أوروبا",
          homeId: "realmadrid",
          homeName: "ريال مدريد",
          awayId: "liverpool",
          awayName: "ليفربول",
          homeScore: 2,
          awayScore: 1,
          date: "الأربعاء 16 ديسمبر 2026",
          time: "انتهت",
          stadium: "سانتياغو برنابيو",
          referee: "داني ماكيلي",
          channel: "beIN Sports 1 HD",
          stats: {
            possession: [54, 46],
            shots: [17, 12],
            corners: [7, 4],
            fouls: [11, 14],
          },
        },
        {
          id: "m5",
          status: "past",
          league: "الدوري المغربي",
          homeId: "wydad",
          homeName: "الوداد الرياضي",
          awayId: "raja",
          awayName: "الرجاء الرياضي",
          homeScore: 1,
          awayScore: 1,
          date: "الثلاثاء 15 ديسمبر 2026",
          time: "انتهت",
          stadium: "مركب محمد الخامس",
          referee: "سمير الكزاز",
          channel: "الرياضية المغربية TNT",
          stats: {
            possession: [49, 51],
            shots: [13, 14],
            corners: [5, 6],
            fouls: [18, 16],
          },
        },
        {
          id: "m6",
          status: "past",
          league: "الدوري الإسباني",
          homeId: "barcelona",
          homeName: "برشلونة",
          awayId: "realmadrid",
          awayName: "ريال مدريد",
          homeScore: 4,
          awayScore: 0,
          date: "الأحد 13 ديسمبر 2026",
          time: "انتهت",
          stadium: "سبوتيفاي كامب نو",
          referee: "سانشيز مارتينيز",
          channel: "beIN Sports 1 HD",
          stats: {
            possession: [61, 39],
            shots: [19, 9],
            corners: [8, 3],
            fouls: [10, 13],
          },
        },
      ];

      const standingsData = {
        "الدوري الإسباني": [
          {
            pos: 1,
            teamId: "barcelona",
            name: "برشلونة",
            p: 17,
            w: 13,
            d: 2,
            l: 2,
            gf: 48,
            ga: 18,
            pts: 41,
          },
          {
            pos: 2,
            teamId: "realmadrid",
            name: "ريال مدريد",
            p: 17,
            w: 12,
            d: 3,
            l: 2,
            gf: 39,
            ga: 16,
            pts: 39,
          },
          {
            pos: 3,
            teamId: null,
            name: "أتلتيكو مدريد",
            p: 17,
            w: 10,
            d: 5,
            l: 2,
            gf: 31,
            ga: 13,
            pts: 35,
          },
          {
            pos: 4,
            teamId: null,
            name: "أتلتيك بيلباو",
            p: 17,
            w: 9,
            d: 5,
            l: 3,
            gf: 28,
            ga: 17,
            pts: 32,
          },
          {
            pos: 5,
            teamId: null,
            name: "فياريال",
            p: 17,
            w: 8,
            d: 5,
            l: 4,
            gf: 30,
            ga: 24,
            pts: 29,
          },
        ],
        "الدوري الإنجليزي": [
          {
            pos: 1,
            teamId: "liverpool",
            name: "ليفربول",
            p: 16,
            w: 12,
            d: 3,
            l: 1,
            gf: 36,
            ga: 14,
            pts: 39,
          },
          {
            pos: 2,
            teamId: null,
            name: "تشيلسي",
            p: 16,
            w: 10,
            d: 4,
            l: 2,
            gf: 35,
            ga: 18,
            pts: 34,
          },
          {
            pos: 3,
            teamId: null,
            name: "أرسنال",
            p: 16,
            w: 9,
            d: 5,
            l: 2,
            gf: 31,
            ga: 16,
            pts: 32,
          },
          {
            pos: 4,
            teamId: null,
            name: "مانشستر سيتي",
            p: 16,
            w: 8,
            d: 4,
            l: 4,
            gf: 29,
            ga: 21,
            pts: 28,
          },
          {
            pos: 5,
            teamId: null,
            name: "أستون فيلا",
            p: 16,
            w: 8,
            d: 3,
            l: 5,
            gf: 25,
            ga: 22,
            pts: 27,
          },
        ],
        "الدوري المغربي": [
          {
            pos: 1,
            teamId: "raja",
            name: "الرجاء الرياضي",
            p: 14,
            w: 9,
            d: 4,
            l: 1,
            gf: 26,
            ga: 10,
            pts: 31,
          },
          {
            pos: 2,
            teamId: "wydad",
            name: "الوداد الرياضي",
            p: 14,
            w: 9,
            d: 3,
            l: 2,
            gf: 23,
            ga: 11,
            pts: 30,
          },
          {
            pos: 3,
            teamId: null,
            name: "الجيش الملكي",
            p: 14,
            w: 8,
            d: 4,
            l: 2,
            gf: 27,
            ga: 13,
            pts: 28,
          },
          {
            pos: 4,
            teamId: null,
            name: "نهضة بركان",
            p: 14,
            w: 8,
            d: 3,
            l: 3,
            gf: 20,
            ga: 12,
            pts: 27,
          },
          {
            pos: 5,
            teamId: null,
            name: "الفتح الرباطي",
            p: 14,
            w: 6,
            d: 5,
            l: 3,
            gf: 18,
            ga: 14,
            pts: 23,
          },
        ],
      };

      const transfersData = [
        {
          id: "t1",
          player: "ألفونسو ديفيز",
          position: "ظهير أيسر",
          from: "بايرن ميونخ",
          to: "ريال مدريد",
          fee: "مجاني / انتقال حر",
          status: "negotiations",
          statusLabel: "مفاوضات متقدمة",
          date: "2026-12-17",
          details:
            "تواصل إدارة ريال مدريد محادثاتها مع وكيل اللاعب الكندي لحسم اتفاق مبدئي قبل بداية فترة الانتقالات الشتوية، مع رغبة واضحة من اللاعب في خوض تجربة الليغا.",
        },
        {
          id: "t2",
          player: "محمد صلاح",
          position: "جناح أيمن",
          from: "ليفربول",
          to: "الهلال السعودي",
          fee: "75 مليون €",
          status: "rumor",
          statusLabel: "شائعات",
          date: "2026-12-16",
          details:
            "تتجدد التقارير الصحفية حول اهتمام أندية الدوري السعودي بالتعاقد مع النجم المصري، بينما يؤكد مقربون من النادي أن الأولوية هي تجديد عقده لموسمين إضافيين.",
        },
        {
          id: "t3",
          player: "أشرف حكيمي",
          position: "ظهير أيمن",
          from: "باريس سان جيرمان",
          to: "باريس سان جيرمان (تجديد)",
          fee: "تمديد حتى 2029",
          status: "official",
          statusLabel: "رسمي",
          date: "2026-12-15",
          details:
            "أعلن النادي الباريسي رسمياً توصله إلى اتفاق نهائي لتجديد عقد الدولي المغربي أشرف حكيمي بعد المستويات الاستثنائية التي يقدمها كأحد قادة الفريق.",
        },
        {
          id: "t4",
          player: "يوسف النصيري",
          position: "مهاجم صريح",
          from: "فنربخشة",
          to: "مانشستر يونايتد",
          fee: "32 مليون €",
          status: "rumor",
          statusLabel: "شائعات",
          date: "2026-12-14",
          details:
            "يضع نادي مانشستر يونايتد المهاجم المغربي ضمن قائمة خياراته لتدعيم الخط الأمامي في النصف الثاني من الموسم نظراً لقوته في الكرات الهوائية.",
        },
        {
          id: "t5",
          player: "نيكو ويليامز",
          position: "جناح أيسر",
          from: "أتلتيك بيلباو",
          to: "برشلونة",
          fee: "58 مليون €",
          status: "negotiations",
          statusLabel: "مفاوضات متقدمة",
          date: "2026-12-13",
          details:
            "يواصل برشلونة دراسة الصيغة المالية المناسبة لتفعيل الشرط الجزائي في عقد نيكو ويليامز وتشكيل ثنائي هجومي ناري مع لامين يامال.",
        },
        {
          id: "t6",
          player: "سفيان رحيمي",
          position: "جناح / مهاجم",
          from: "العين الإماراتي",
          to: "الرجاء الرياضي (إعارة محتملة)",
          fee: "تفاصيل غير معلنة",
          status: "official",
          statusLabel: "رسمي",
          date: "2026-12-12",
          details:
            "صفقة جماهيرية وتاريخية تشعل حماس أنصار الكرة المغربية بعد اتفاق نهائي بين جميع الأطراف لإسعاد الجماهير في البطولات الكبرى.",
        },
      ];

      // =========================================================================
      // 2. STATE MANAGEMENT
      // =========================================================================
      let state = {
        view: "home",
        previousView: "home",
        news: [...fallbackNews],
        matchFilter: "upcoming",
        standingLeague: "الدوري الإسباني",
        transferFilter: "all",
        detailItem: null,
        detailType: null,
        isLoadingNews: false,
      };

      // =========================================================================
      // 3. LIVE RSS FETCH + AUTO-UPDATE
      // =========================================================================
      async function refreshLiveData(silent = false) {
        if (state.isLoadingNews) return;
        state.isLoadingNews = true;

        const icon = document.getElementById("refresh-icon");
        if (icon) icon.classList.add("animate-spin");

        try {
          const rssUrl = "https://feeds.bbci.co.uk/arabic/sport/rss.xml";
          const apiUrl = `https://api.rss2json.com/v1/api.json?rss_url=${encodeURIComponent(rssUrl)}`;

          const controller = new AbortController();
          const timeoutId = setTimeout(() => controller.abort(), 5000);

          const response = await fetch(apiUrl, { signal: controller.signal });
          clearTimeout(timeoutId);

          const data = await response.json();

          if (
            data &&
            data.status === "ok" &&
            Array.isArray(data.items) &&
            data.items.length > 0
          ) {
            const liveItems = data.items.slice(0, 8).map((item, idx) => {
              const cleanDesc = item.description
                ? item.description.replace(/<[^>]*>?/gm, "").trim()
                : "تابع تفاصيل هذا الخبر الرياضي المحدث مباشرة عبر just.footbal.";
              return {
                id: `live-${idx}`,
                title: item.title,
                category: "أخبار حية",
                date: item.pubDate ? item.pubDate.slice(0, 10) : "اليوم",
                time: "تحديث مباشر",
                source: "BBC Arabic Sport",
                externalLink: item.link,
                image:
                  item.thumbnail ||
                  item.enclosure?.link ||
                  "https://placehold.co/800x450/064e3b/fbbf24?text=just.footbal+LIVE",
                summary:
                  cleanDesc.slice(0, 140) +
                  (cleanDesc.length > 140 ? "..." : ""),
                content:
                  cleanDesc +
                  "\n\nتم جلب هذا الخبر تلقائياً من خلاصة BBC Arabic Sport الحية إلى منصة just.footbal.",
              };
            });

            // Combine live news with rich fallback sports news
            state.news = [...liveItems, ...fallbackNews.slice(0, 3)];
            if (!silent) showToast("تم تحديث الأخبار الحية بنجاح!", "🟢");
          } else {
            if (!silent)
              showToast("تم عرض أحدث البيانات المخزنة في just.footbal", "⚡");
          }
        } catch (err) {
          if (!silent)
            showToast(
              "تعذر الاتصال بالمصدر الخارجي — تم تحميل البيانات الاحتياطية بنجاح",
              "📡",
            );
        } finally {
          state.isLoadingNews = false;
          if (icon) icon.classList.remove("animate-spin");
          updateLastUpdatedTime();
          renderTicker();
          if (state.view === "home") renderCurrentView();
        }
      }

      function updateLastUpdatedTime() {
        const now = new Date();
        const formatted = now.toLocaleTimeString("ar-MA", {
          hour: "2-digit",
          minute: "2-digit",
        });
        const el = document.getElementById("last-updated");
        if (el) el.textContent = formatted;
      }

      function showToast(text, icon = "✅") {
        const toast = document.getElementById("toast");
        document.getElementById("toast-text").textContent = text;
        document.getElementById("toast-icon").textContent = icon;
        toast.classList.remove("hidden");
        clearTimeout(window._toastTimer);
        window._toastTimer = setTimeout(() => {
          toast.classList.add("hidden");
        }, 3200);
      }

      // =========================================================================
      // 4. TICKER & SEARCH
      // =========================================================================
      function renderTicker() {
        const ticker = document.getElementById("ticker-content");
        if (!ticker) return;
        const headlines = state.news.slice(0, 6).map((n) => `⚽ ${n.title}`);
        const fullList = [...headlines, ...headlines];
        ticker.innerHTML = fullList
          .map(
            (h) =>
              `<span class="inline-flex items-center gap-2 shrink-0">${h} <span class="text-amber-400">•</span></span>`,
          )
          .join("");
      }

      function handleSearch(query) {
        const resultsBox = document.getElementById("search-results");
        const q = query.trim().toLowerCase();

        if (!q) {
          resultsBox.classList.add("hidden");
          resultsBox.innerHTML = "";
          return;
        }

        const newsMatches = state.news
          .filter(
            (n) =>
              n.title.toLowerCase().includes(q) ||
              n.category.toLowerCase().includes(q),
          )
          .slice(0, 3);
        const teamMatches = teamsData.filter(
          (t) =>
            t.name.toLowerCase().includes(q) ||
            t.league.toLowerCase().includes(q) ||
            t.lineup.some((p) => p.name.toLowerCase().includes(q)),
        );
        const transferMatches = transfersData.filter(
          (tr) =>
            tr.player.toLowerCase().includes(q) ||
            tr.from.toLowerCase().includes(q) ||
            tr.to.toLowerCase().includes(q),
        );
        const matchMatches = matchesData.filter(
          (m) =>
            m.homeName.toLowerCase().includes(q) ||
            m.awayName.toLowerCase().includes(q) ||
            m.league.toLowerCase().includes(q),
        );

        const total =
          newsMatches.length +
          teamMatches.length +
          transferMatches.length +
          matchMatches.length;

        if (total === 0) {
          resultsBox.innerHTML = `<div class="p-4 text-center text-sm text-slate-400">لا توجد نتائج مطابقة لـ "<span class="text-white font-bold">${query}</span>"</div>`;
          resultsBox.classList.remove("hidden");
          return;
        }

        let html = "";

        if (teamMatches.length) {
          html += `<div class="px-3 py-1.5 text-[11px] font-bold text-amber-400">الفرق واللاعبون</div>`;
          teamMatches.forEach((t) => {
            html += `<button onclick="openDetail('team','${t.id}'); closeSearch();" class="w-full text-right flex items-center gap-3 p-2.5 rounded-xl hover:bg-emerald-500/15 transition">
            <span class="text-xl">${t.badge}</span>
            <div>
              <div class="text-sm font-bold text-white">${t.name}</div>
              <div class="text-[11px] text-slate-400">${t.league} • خطة ${t.formation}</div>
            </div>
          </button>`;
          });
        }

        if (matchMatches.length) {
          html += `<div class="px-3 py-1.5 text-[11px] font-bold text-amber-400 mt-1">المباريات</div>`;
          matchMatches.forEach((m) => {
            html += `<button onclick="openDetail('match','${m.id}'); closeSearch();" class="w-full text-right flex items-center justify-between p-2.5 rounded-xl hover:bg-emerald-500/15 transition">
            <span class="text-sm font-bold text-white">${m.homeName} × ${m.awayName}</span>
            <span class="text-[11px] text-emerald-400 font-semibold">${m.status === "past" ? `${m.homeScore} - ${m.awayScore}` : m.time}</span>
          </button>`;
          });
        }

        if (transferMatches.length) {
          html += `<div class="px-3 py-1.5 text-[11px] font-bold text-amber-400 mt-1">الانتقالات</div>`;
          transferMatches.forEach((tr) => {
            html += `<button onclick="openDetail('transfer','${tr.id}'); closeSearch();" class="w-full text-right flex items-center justify-between p-2.5 rounded-xl hover:bg-emerald-500/15 transition">
            <div>
              <div class="text-sm font-bold text-white">${tr.player}</div>
              <div class="text-[11px] text-slate-400">${tr.from} ← ${tr.to}</div>
            </div>
            <span class="text-[11px] px-2 py-0.5 rounded-full bg-emerald-500/20 text-emerald-300">${tr.statusLabel}</span>
          </button>`;
          });
        }

        if (newsMatches.length) {
          html += `<div class="px-3 py-1.5 text-[11px] font-bold text-amber-400 mt-1">الأخبار</div>`;
          newsMatches.forEach((n) => {
            html += `<button onclick="openDetail('news','${n.id}'); closeSearch();" class="w-full text-right block p-2.5 rounded-xl hover:bg-emerald-500/15 transition">
            <div class="text-sm font-bold text-white line-clamp-1">${n.title}</div>
            <div class="text-[11px] text-slate-400">${n.category} • ${n.time}</div>
          </button>`;
          });
        }

        resultsBox.innerHTML = html;
        resultsBox.classList.remove("hidden");
      }

      function closeSearch() {
        document.getElementById("search-results").classList.add("hidden");
        document.getElementById("global-search").value = "";
      }

      document.addEventListener("click", (e) => {
        const searchContainer =
          document.getElementById("global-search").parentElement.parentElement;
        if (!searchContainer.contains(e.target)) {
          document.getElementById("search-results").classList.add("hidden");
        }
      });

      // =========================================================================
      // 5. NAVIGATION & SPA ROUTING
      // =========================================================================
      function navigateTo(tab) {
        state.previousView =
          state.view === "detail" ? state.previousView : state.view;
        state.view = tab;
        state.detailItem = null;
        state.detailType = null;
        updateNavHighlight();
        renderCurrentView();
        window.scrollTo({ top: 0, behavior: "smooth" });
      }

      function openDetail(type, id) {
        state.previousView =
          state.view === "detail" ? state.previousView : state.view;
        state.detailType = type;

        if (type === "news")
          state.detailItem = state.news.find((n) => n.id === id);
        if (type === "team")
          state.detailItem = teamsData.find((t) => t.id === id);
        if (type === "match")
          state.detailItem = matchesData.find((m) => m.id === id);
        if (type === "transfer")
          state.detailItem = transfersData.find((tr) => tr.id === id);

        if (!state.detailItem) return;
        state.view = "detail";
        updateNavHighlight();
        renderCurrentView();
        window.scrollTo({ top: 0, behavior: "smooth" });
      }

      function goBack() {
        state.view = state.previousView || "home";
        state.detailItem = null;
        state.detailType = null;
        updateNavHighlight();
        renderCurrentView();
        window.scrollTo({ top: 0, behavior: "smooth" });
      }

      function updateNavHighlight() {
        document.querySelectorAll(".nav-tab").forEach((btn) => {
          const isActive = btn.dataset.tab === state.view;
          if (isActive) {
            btn.className =
              "nav-tab whitespace-nowrap px-4 py-2 rounded-xl text-sm font-extrabold bg-gradient-to-l from-emerald-500 to-emerald-400 text-slate-950 shadow-lg shadow-emerald-500/20 transition";
          } else {
            btn.className =
              "nav-tab whitespace-nowrap px-4 py-2 rounded-xl text-sm font-bold text-slate-300 hover:bg-emerald-500/15 hover:text-emerald-300 transition";
          }
        });
      }

      function renderCurrentView() {
        const container = document.getElementById("app-content");
        if (state.view === "home") container.innerHTML = renderHomeView();
        else if (state.view === "matches")
          container.innerHTML = renderMatchesView();
        else if (state.view === "standings")
          container.innerHTML = renderStandingsView();
        else if (state.view === "teams")
          container.innerHTML = renderTeamsView();
        else if (state.view === "transfers")
          container.innerHTML = renderTransfersView();
        else if (state.view === "detail")
          container.innerHTML = renderDetailView();
      }

      // =========================================================================
      // 6. VIEW RENDERERS
      // =========================================================================

      function renderHomeView() {
        const hero = state.news[0];
        const latestNews = state.news.slice(1, 7);
        const upcomingMatches = matchesData
          .filter((m) => m.status === "upcoming")
          .slice(0, 3);

        return `
        <div class="space-y-10 fade-in">
          <!-- Hero Featured News -->
          <section class="glass-card gold-glow rounded-3xl overflow-hidden grid grid-cols-1 lg:grid-cols-12">
            <div class="lg:col-span-7 relative min-h-[260px] lg:min-h-[360px]">
              <img src="${hero.image}" onerror="this.src='https://placehold.co/900x500/064e3b/fbbf24?text=just.footbal'" alt="${hero.title}" class="w-full h-full object-cover" />
              <div class="absolute inset-0 bg-gradient-to-t from-pitch-dark via-pitch-dark/30 to-transparent"></div>
              <span class="absolute top-4 right-4 bg-amber-500 text-slate-950 font-extrabold text-xs px-3 py-1 rounded-full shadow-lg">
                🔥 خبر القمة • ${hero.category}
              </span>
            </div>
            <div class="lg:col-span-5 p-6 sm:p-8 flex flex-col justify-center">
              <div class="text-xs text-emerald-400 font-bold mb-2">${hero.time} • ${hero.source}</div>
              <h1 class="text-2xl sm:text-3xl font-black text-white leading-snug mb-4">${hero.title}</h1>
              <p class="text-slate-300 text-sm sm:text-base leading-relaxed mb-6">${hero.summary}</p>
              <button onclick="openDetail('news','${hero.id}')" class="w-fit flex items-center gap-2 bg-gradient-to-l from-emerald-500 to-emerald-400 hover:from-emerald-400 hover:to-amber-300 text-slate-950 font-extrabold px-6 py-3 rounded-xl shadow-lg transition">
                <span>عرض التفاصيل الكاملة</span>
                <span>←</span>
              </button>
            </div>
          </section>

          <!-- Quick Matches Strip -->
          <section>
            <div class="flex items-center justify-between mb-4">
              <h2 class="text-xl sm:text-2xl font-extrabold text-white flex items-center gap-2">
                <span class="w-1.5 h-7 rounded-full bg-gradient-to-b from-emerald-400 to-amber-400 inline-block"></span>
                أبرز المباريات القادمة
              </h2>
              <button onclick="navigateTo('matches')" class="text-xs sm:text-sm font-bold text-emerald-400 hover:text-amber-400 transition">عرض كل المباريات ←</button>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
              ${upcomingMatches.map((m) => renderMatchCard(m)).join("")}
            </div>
          </section>

          <!-- Latest News Grid -->
          <section>
            <div class="flex items-center justify-between mb-4">
              <h2 class="text-xl sm:text-2xl font-extrabold text-white flex items-center gap-2">
                <span class="w-1.5 h-7 rounded-full bg-gradient-to-b from-emerald-400 to-amber-400 inline-block"></span>
                أحدث أخبار كرة القدم
              </h2>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5">
              ${latestNews
                .map(
                  (n) => `
                <article class="glass-card rounded-2xl overflow-hidden flex flex-col">
                  <div class="relative h-44 overflow-hidden">
                    <img src="${n.image}" onerror="this.src='https://placehold.co/600x360/064e3b/ffffff?text=just.footbal'" alt="${n.title}" class="w-full h-full object-cover hover:scale-105 transition duration-500" />
                    <span class="absolute top-3 right-3 bg-emerald-950/90 border border-emerald-500/40 text-emerald-300 text-[11px] font-bold px-2.5 py-1 rounded-full">${n.category}</span>
                  </div>
                  <div class="p-5 flex flex-col flex-1">
                    <h3 class="text-base font-extrabold text-white leading-snug mb-2 line-clamp-2">${n.title}</h3>
                    <p class="text-xs sm:text-sm text-slate-400 leading-relaxed mb-4 flex-1 line-clamp-2">${n.summary}</p>
                    <div class="flex items-center justify-between pt-3 border-t border-white/10">
                      <span class="text-[11px] text-slate-400">${n.time}</span>
                      <button onclick="openDetail('news','${n.id}')" class="text-xs font-extrabold text-emerald-400 hover:text-amber-400 transition">عرض المزيد ←</button>
                    </div>
                  </div>
                </article>
              `,
                )
                .join("")}
            </div>
          </section>
        </div>
      `;
      }

      function renderMatchCard(m) {
        const isPast = m.status === "past";
        return `
        <div onclick="openDetail('match','${m.id}')" class="glass-card rounded-2xl p-5 cursor-pointer group">
          <div class="flex items-center justify-between text-[11px] font-bold mb-4">
            <span class="text-emerald-300 bg-emerald-500/15 px-2.5 py-1 rounded-full">${m.league}</span>
            <span class="${isPast ? "text-slate-400" : "text-amber-400"}">${m.date}</span>
          </div>
          <div class="flex items-center justify-between gap-2 my-2">
            <div class="text-center flex-1">
              <div class="text-sm sm:text-base font-extrabold text-white group-hover:text-emerald-300 transition">${m.homeName}</div>
            </div>
            <div class="px-4 py-2 rounded-xl bg-slate-950 border border-emerald-500/35 font-inter font-extrabold text-base sm:text-lg ${isPast ? "text-amber-400" : "text-emerald-400"}">
              ${isPast ? `${m.homeScore} - ${m.awayScore}` : m.time}
            </div>
            <div class="text-center flex-1">
              <div class="text-sm sm:text-base font-extrabold text-white group-hover:text-emerald-300 transition">${m.awayName}</div>
            </div>
          </div>
          <div class="mt-4 pt-3 border-t border-white/5 flex items-center justify-between text-[11px] text-slate-400">
            <span>🏟️ ${m.stadium}</span>
            <span class="text-emerald-400 font-bold group-hover:underline">التفاصيل ←</span>
          </div>
        </div>
      `;
      }

      function renderMatchesView() {
        const filtered = matchesData.filter(
          (m) => m.status === state.matchFilter,
        );
        return `
        <div class="space-y-6 fade-in">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
            <h1 class="text-2xl sm:text-3xl font-black text-white flex items-center gap-2.5">
              <span>⚔️</span> المباريات والنتائج
            </h1>
            <div class="inline-flex bg-slate-950/80 p-1.5 rounded-2xl border border-emerald-500/25 w-fit">
              <button onclick="state.matchFilter='upcoming'; renderCurrentView();" class="px-5 py-2 rounded-xl text-sm font-extrabold transition ${state.matchFilter === "upcoming" ? "bg-emerald-500 text-slate-950" : "text-slate-300 hover:text-white"}">القادمة</button>
              <button onclick="state.matchFilter='past'; renderCurrentView();" class="px-5 py-2 rounded-xl text-sm font-extrabold transition ${state.matchFilter === "past" ? "bg-amber-500 text-slate-950" : "text-slate-300 hover:text-white"}">السابقة</button>
            </div>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
            ${filtered.map((m) => renderMatchCard(m)).join("")}
          </div>
        </div>
      `;
      }

      function renderStandingsView() {
        const leagues = Object.keys(standingsData);
        const rows = standingsData[state.standingLeague] || [];

        return `
        <div class="space-y-6 fade-in">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
            <h1 class="text-2xl sm:text-3xl font-black text-white flex items-center gap-2.5">
              <span>🏆</span> ترتيب الدوريات
            </h1>
            <div class="flex flex-wrap gap-2">
              ${leagues
                .map(
                  (lg) => `
                <button onclick="state.standingLeague='${lg}'; renderCurrentView();" class="px-4 py-2 rounded-xl text-xs sm:text-sm font-extrabold transition ${state.standingLeague === lg ? "bg-gradient-to-l from-amber-500 to-amber-400 text-slate-950 shadow-lg" : "glass-card text-slate-300 hover:text-white"}">${lg}</button>
              `,
                )
                .join("")}
            </div>
          </div>

          <div class="glass-card rounded-3xl overflow-hidden">
            <div class="overflow-x-auto">
              <table class="w-full text-right border-collapse min-w-[600px]">
                <thead>
                  <tr class="bg-emerald-950/80 border-b border-emerald-500/30 text-emerald-300 text-xs sm:text-sm">
                    <th class="p-4 text-center w-16">#</th>
                    <th class="p-4">الفريق</th>
                    <th class="p-4 text-center">لعب</th>
                    <th class="p-4 text-center">فوز</th>
                    <th class="p-4 text-center">تعادل</th>
                    <th class="p-4 text-center">خسارة</th>
                    <th class="p-4 text-center">له / عليه</th>
                    <th class="p-4 text-center text-amber-400">النقاط</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-white/5 text-sm">
                  ${rows
                    .map(
                      (r) => `
                    <tr class="hover:bg-emerald-500/10 transition ${r.teamId ? "cursor-pointer" : ""}" ${r.teamId ? `onclick="openDetail('team','${r.teamId}')"` : ""}>
                      <td class="p-4 text-center font-inter font-extrabold">
                        <span class="inline-flex w-7 h-7 items-center justify-center rounded-lg ${r.pos === 1 ? "bg-amber-500 text-slate-950" : r.pos <= 4 ? "bg-emerald-500/20 text-emerald-300" : "text-slate-400"}">${r.pos}</span>
                      </td>
                      <td class="p-4 font-extrabold text-white flex items-center gap-2">
                        <span>${r.name}</span>
                        ${r.teamId ? `<span class="text-[10px] bg-emerald-500/20 text-emerald-300 px-2 py-0.5 rounded-full">عرض التشكيلة</span>` : ""}
                      </td>
                      <td class="p-4 text-center text-slate-300 font-inter">${r.p}</td>
                      <td class="p-4 text-center text-emerald-400 font-inter font-bold">${r.w}</td>
                      <td class="p-4 text-center text-slate-400 font-inter">${r.d}</td>
                      <td class="p-4 text-center text-rose-400 font-inter">${r.l}</td>
                      <td class="p-4 text-center text-slate-300 font-inter" dir="ltr">${r.gf}:${r.ga}</td>
                      <td class="p-4 text-center font-inter font-black text-amber-400 text-base">${r.pts}</td>
                    </tr>
                  `,
                    )
                    .join("")}
                </tbody>
              </table>
            </div>
          </div>
          <p class="text-xs text-slate-400">💡 اضغط على أي فريق يحمل شارة <span class="text-emerald-400 font-bold">"عرض التشكيلة"</span> لفتح صفحته الرسمية مع الرسم التكتيكي للملعب.</p>
        </div>
      `;
      }

      function renderTeamsView() {
        return `
        <div class="space-y-6 fade-in">
          <h1 class="text-2xl sm:text-3xl font-black text-white flex items-center gap-2.5">
            <span>🛡️</span> الفرق والتشكيلات التكتيكية
          </h1>
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5">
            ${teamsData
              .map(
                (t) => `
              <div onclick="openDetail('team','${t.id}')" class="glass-card rounded-3xl p-6 cursor-pointer flex flex-col justify-between group">
                <div>
                  <div class="flex items-center justify-between mb-4">
                    <span class="text-4xl">${t.badge}</span>
                    <span class="text-xs font-extrabold px-3 py-1 rounded-full bg-amber-500/20 text-amber-300 border border-amber-500/30">خطة ${t.formation}</span>
                  </div>
                  <h2 class="text-xl font-black text-white group-hover:text-emerald-300 transition mb-1">${t.name}</h2>
                  <p class="text-xs text-emerald-400 font-bold mb-3">${t.league} • تأسس ${t.founded}</p>
                  <p class="text-xs text-slate-400 leading-relaxed mb-4">${t.description}</p>
                </div>
                <div class="pt-4 border-t border-white/10 flex items-center justify-between text-xs">
                  <span class="text-slate-300">المدرب: <strong class="text-white">${t.coach}</strong></span>
                  <span class="text-emerald-400 font-extrabold">عرض التشكيلة ←</span>
                </div>
              </div>
            `,
              )
              .join("")}
          </div>
        </div>
      `;
      }

      function renderTransfersView() {
        const filters = [
          { key: "all", label: "الكل" },
          { key: "official", label: "رسمي" },
          { key: "negotiations", label: "مفاوضات متقدمة" },
          { key: "rumor", label: "شائعات" },
        ];

        const filtered =
          state.transferFilter === "all"
            ? transfersData
            : transfersData.filter((tr) => tr.status === state.transferFilter);

        const badgeClass = (status) => {
          if (status === "official")
            return "bg-emerald-500/20 text-emerald-300 border-emerald-500/40";
          if (status === "negotiations")
            return "bg-amber-500/20 text-amber-300 border-amber-500/40";
          return "bg-slate-500/20 text-slate-300 border-slate-400/30";
        };

        return `
        <div class="space-y-6 fade-in">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
            <h1 class="text-2xl sm:text-3xl font-black text-white flex items-center gap-2.5">
              <span>🔁</span> سوق انتقالات اللاعبين
            </h1>
            <div class="flex flex-wrap gap-2">
              ${filters
                .map(
                  (f) => `
                <button onclick="state.transferFilter='${f.key}'; renderCurrentView();" class="px-4 py-2 rounded-xl text-xs sm:text-sm font-extrabold transition ${state.transferFilter === f.key ? "bg-emerald-500 text-slate-950" : "glass-card text-slate-300 hover:text-white"}">${f.label}</button>
              `,
                )
                .join("")}
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
            ${filtered
              .map(
                (tr) => `
              <div onclick="openDetail('transfer','${tr.id}')" class="glass-card rounded-2xl p-5 cursor-pointer group flex flex-col justify-between">
                <div>
                  <div class="flex items-center justify-between mb-3">
                    <span class="text-xs font-extrabold px-2.5 py-1 rounded-full border ${badgeClass(tr.status)}">${tr.statusLabel}</span>
                    <span class="text-[11px] text-slate-400">${tr.date}</span>
                  </div>
                  <h2 class="text-lg font-black text-white group-hover:text-amber-400 transition">${tr.player}</h2>
                  <p class="text-xs text-emerald-400 font-semibold mb-4">${tr.position}</p>
                  <div class="bg-slate-950/75 rounded-xl p-3 border border-white/5 flex items-center justify-between text-xs mb-4">
                    <span class="text-slate-300 font-bold truncate max-w-[40%]">${tr.from}</span>
                    <span class="text-amber-400 font-black">←</span>
                    <span class="text-emerald-300 font-bold truncate max-w-[40%]">${tr.to}</span>
                  </div>
                </div>
                <div class="flex items-center justify-between pt-3 border-t border-white/10 text-xs">
                  <span class="text-amber-400 font-extrabold">${tr.fee}</span>
                  <span class="text-emerald-400 font-bold group-hover:underline">عرض التفاصيل ←</span>
                </div>
              </div>
            `,
              )
              .join("")}
          </div>
        </div>
      `;
      }

      // =========================================================================
      // 7. DEDICATED DETAIL PAGE RENDERERS
      // =========================================================================
      function renderDetailView() {
        const backBtn = `
        <button onclick="goBack()" class="mb-6 inline-flex items-center gap-2 glass-card hover:bg-emerald-500/20 px-4 py-2 rounded-xl text-sm font-extrabold text-emerald-300 transition">
          <span>→</span>
          <span>العودة</span>
        </button>
      `;

        if (state.detailType === "news") {
          const n = state.detailItem;
          return `
          <div class="fade-in max-w-4xl mx-auto">
            ${backBtn}
            <article class="glass-card rounded-3xl overflow-hidden">
              <div class="relative h-64 sm:h-96">
                <img src="${n.image}" onerror="this.src='https://placehold.co/900x500/064e3b/fbbf24?text=just.footbal'" alt="${n.title}" class="w-full h-full object-cover" />
                <div class="absolute inset-0 bg-gradient-to-t from-pitch-dark via-transparent to-transparent"></div>
                <span class="absolute bottom-4 right-4 bg-emerald-500 text-slate-950 font-extrabold text-xs px-3 py-1 rounded-full">${n.category}</span>
              </div>
              <div class="p-6 sm:p-10">
                <div class="text-xs text-slate-400 mb-3">${n.date} • ${n.time} • المصدر: <span class="text-emerald-400 font-bold">${n.source}</span></div>
                <h1 class="text-2xl sm:text-3xl font-black text-white leading-snug mb-6">${n.title}</h1>
                <div class="text-slate-200 text-base leading-loose whitespace-pre-line mb-8">${n.content}</div>
                ${
                  n.externalLink
                    ? `
                  <a href="${n.externalLink}" target="_blank" class="inline-flex items-center gap-2 bg-amber-500 hover:bg-amber-400 text-slate-950 font-extrabold px-5 py-2.5 rounded-xl transition">
                    <span>قراءة الخبر الأصلي من المصدر</span>
                    <span>↗</span>
                  </a>
                `
                    : ""
                }
              </div>
            </article>
          </div>
        `;
        }

        if (state.detailType === "team") {
          const t = state.detailItem;
          return `
          <div class="fade-in space-y-6">
            ${backBtn}
            <!-- Team Header Card -->
            <div class="glass-card gold-glow rounded-3xl p-6 sm:p-8 flex flex-col md:flex-row items-start md:items-center justify-between gap-6">
              <div class="flex items-center gap-5">
                <div class="w-20 h-20 rounded-2xl bg-slate-950 border border-emerald-500/40 flex items-center justify-center text-5xl shadow-xl">${t.badge}</div>
                <div>
                  <span class="text-xs font-extrabold text-amber-400">${t.league}</span>
                  <h1 class="text-3xl sm:text-4xl font-black text-white mb-1">${t.name}</h1>
                  <p class="text-sm text-slate-300 max-w-xl">${t.description}</p>
                </div>
              </div>
              <div class="bg-emerald-950/70 border border-emerald-500/40 rounded-2xl p-4 text-center shrink-0">
                <div class="text-[11px] text-emerald-300 font-bold">التشكيلة الأساسية</div>
                <div class="text-2xl font-inter font-black text-amber-400">${t.formation}</div>
              </div>
            </div>

            <!-- Team Stats Grid -->
            <div class="grid grid-cols-2 lg:grid-cols-4 gap-4">
              <div class="glass-card rounded-2xl p-4">
                <div class="text-xs text-slate-400 mb-1">المدرب</div>
                <div class="text-sm sm:text-base font-extrabold text-white">${t.coach}</div>
              </div>
              <div class="glass-card rounded-2xl p-4">
                <div class="text-xs text-slate-400 mb-1">الملعب الرسمي</div>
                <div class="text-sm sm:text-base font-extrabold text-white">${t.stadium}</div>
              </div>
              <div class="glass-card rounded-2xl p-4">
                <div class="text-xs text-slate-400 mb-1">سنة التأسيس</div>
                <div class="text-sm sm:text-base font-inter font-extrabold text-emerald-400">${t.founded}</div>
              </div>
              <div class="glass-card rounded-2xl p-4">
                <div class="text-xs text-slate-400 mb-1">أبرز البطولات</div>
                <div class="text-xs sm:text-sm font-extrabold text-amber-300">${t.trophies}</div>
              </div>
            </div>

            <!-- Tactical Pitch & Subs -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
              <div class="lg:col-span-8">
                <h2 class="text-xl font-extrabold text-white mb-3">📋 الرسم التكتيكي للتشكيلة (${t.formation})</h2>
                <div class="soccer-pitch">
                  <div class="pitch-center-line"></div>
                  <div class="pitch-center-circle"></div>
                  <div class="pitch-box-top"></div>
                  <div class="pitch-box-bottom"></div>

                  ${t.lineup
                    .map(
                      (p) => `
                    <div class="player-node" style="left: ${p.x}%; top: ${p.y}%;" onclick="showToast('${p.name} (#${p.num}) — المركز: ${p.pos}', '⚽')">
                      <div class="w-10 h-10 sm:w-11 sm:h-11 rounded-full bg-slate-950/90 border-2 ${p.pos === "GK" ? "border-amber-400 text-amber-300" : "border-white text-white"} flex items-center justify-center font-inter font-extrabold text-xs sm:text-sm shadow-xl">
                        ${p.num}
                      </div>
                      <span class="mt-1 bg-slate-950/90 text-white text-[10px] sm:text-xs font-bold px-2 py-0.5 rounded-md border border-emerald-500/30 whitespace-nowrap shadow">
                        ${p.name}
                      </span>
                    </div>
                  `,
                    )
                    .join("")}
                </div>
              </div>

              <div class="lg:col-span-4 glass-card rounded-3xl p-6">
                <h2 class="text-lg font-extrabold text-white mb-4 flex items-center gap-2">
                  <span>🔄</span> قائمة البدلاء
                </h2>
                <ul class="space-y-2.5">
                  ${t.subs
                    .map(
                      (sub, i) => `
                    <li class="flex items-center justify-between bg-slate-950/60 border border-white/5 rounded-xl px-4 py-3 text-sm font-bold text-slate-200">
                      <span>${sub}</span>
                      <span class="text-xs text-emerald-400">بديل #${i + 1}</span>
                    </li>
                  `,
                    )
                    .join("")}
                </ul>
              </div>
            </div>
          </div>
        `;
        }

        if (state.detailType === "match") {
          const m = state.detailItem;
          const isPast = m.status === "past";
          return `
          <div class="fade-in max-w-4xl mx-auto space-y-6">
            ${backBtn}
            <div class="glass-card gold-glow rounded-3xl p-6 sm:p-10 text-center">
              <div class="inline-block bg-emerald-500/20 text-emerald-300 text-xs font-extrabold px-4 py-1.5 rounded-full mb-4">${m.league}</div>
              <div class="flex items-center justify-between gap-4 my-4">
                <button onclick="openDetail('team','${m.homeId}')" class="flex-1 text-xl sm:text-3xl font-black text-white hover:text-emerald-300 transition">${m.homeName}</button>
                <div class="px-6 py-3 rounded-2xl bg-slate-950 border border-amber-400/50 font-inter font-black text-2xl sm:text-4xl text-amber-400 shadow-lg">
                  ${isPast ? `${m.homeScore} - ${m.awayScore}` : m.time}
                </div>
                <button onclick="openDetail('team','${m.awayId}')" class="flex-1 text-xl sm:text-3xl font-black text-white hover:text-emerald-300 transition">${m.awayName}</button>
              </div>
              <p class="text-sm text-slate-300 font-semibold mt-4">${m.date} • ${isPast ? "نتيجة نهائية" : "مباراة قادمة"}</p>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
              <div class="glass-card rounded-2xl p-4 text-center">
                <div class="text-xs text-slate-400 mb-1">🏟️ الملعب</div>
                <div class="text-sm font-extrabold text-white">${m.stadium}</div>
              </div>
              <div class="glass-card rounded-2xl p-4 text-center">
                <div class="text-xs text-slate-400 mb-1">👨‍⚖️ الحكم</div>
                <div class="text-sm font-extrabold text-white">${m.referee}</div>
              </div>
              <div class="glass-card rounded-2xl p-4 text-center">
                <div class="text-xs text-slate-400 mb-1">📺 القناة الناقلة</div>
                <div class="text-sm font-extrabold text-emerald-400">${m.channel}</div>
              </div>
            </div>

            ${
              isPast
                ? `
              <div class="glass-card rounded-3xl p-6 sm:p-8 space-y-5">
                <h2 class="text-xl font-extrabold text-white">📊 إحصائيات المباراة</h2>
                ${renderStatBar("الاستحواذ (%)", m.stats.possession[0], m.stats.possession[1], 100)}
                ${renderStatBar("التسديدات", m.stats.shots[0], m.stats.shots[1], 25)}
                ${renderStatBar("الركنيات", m.stats.corners[0], m.stats.corners[1], 12)}
                ${renderStatBar("الأخطاء", m.stats.fouls[0], m.stats.fouls[1], 25)}
              </div>
            `
                : `
              <div class="glass-card rounded-3xl p-6 text-center text-sm text-slate-300">
                اضغط على اسم أي فريق أعلاه (<strong class="text-emerald-400">${m.homeName}</strong> أو <strong class="text-emerald-400">${m.awayName}</strong>) لاستعراض تشكيلته المتوقعة والرسم التكتيكي قبل صافرة البداية.
              </div>
            `
            }
          </div>
        `;
        }

        if (state.detailType === "transfer") {
          const tr = state.detailItem;
          return `
          <div class="fade-in max-w-3xl mx-auto space-y-6">
            ${backBtn}
            <div class="glass-card gold-glow rounded-3xl p-6 sm:p-10">
              <div class="flex items-center justify-between mb-4">
                <span class="bg-emerald-500/20 border border-emerald-500/40 text-emerald-300 text-xs font-extrabold px-3 py-1 rounded-full">${tr.statusLabel}</span>
                <span class="text-xs text-slate-400">${tr.date}</span>
              </div>
              <h1 class="text-3xl font-black text-white mb-1">${tr.player}</h1>
              <p class="text-sm text-amber-400 font-bold mb-6">${tr.position} • القيمة: ${tr.fee}</p>

              <div class="bg-slate-950/80 border border-white/10 rounded-2xl p-5 flex items-center justify-between gap-4 mb-6">
                <div class="text-center flex-1">
                  <div class="text-[11px] text-slate-400 mb-1">من نادي</div>
                  <div class="text-base sm:text-lg font-extrabold text-white">${tr.from}</div>
                </div>
                <div class="text-2xl text-emerald-400 font-black">←</div>
                <div class="text-center flex-1">
                  <div class="text-[11px] text-slate-400 mb-1">إلى نادي</div>
                  <div class="text-base sm:text-lg font-extrabold text-emerald-300">${tr.to}</div>
                </div>
              </div>

              <h2 class="text-lg font-extrabold text-white mb-2">تفاصيل الصفقة</h2>
              <p class="text-slate-300 leading-loose text-sm sm:text-base">${tr.details}</p>
            </div>
          </div>
        `;
        }
      }

      function renderStatBar(label, homeVal, awayVal, maxVal) {
        const hPct = Math.min(100, Math.round((homeVal / maxVal) * 100));
        const aPct = Math.min(100, Math.round((awayVal / maxVal) * 100));
        return `
        <div>
          <div class="flex justify-between text-xs sm:text-sm font-bold mb-1.5">
            <span class="text-emerald-400 font-inter">${homeVal}</span>
            <span class="text-slate-300">${label}</span>
            <span class="text-amber-400 font-inter">${awayVal}</span>
          </div>
          <div class="grid grid-cols-2 gap-2">
            <div class="h-2.5 bg-slate-900 rounded-full overflow-hidden flex justify-start">
              <div class="h-full bg-emerald-500 rounded-full" style="width:${hPct}%"></div>
            </div>
            <div class="h-2.5 bg-slate-900 rounded-full overflow-hidden flex justify-end">
              <div class="h-full bg-amber-500 rounded-full" style="width:${aPct}%"></div>
            </div>
          </div>
        </div>
      `;
      }

      // =========================================================================
      // 8. INITIALIZATION
      // =========================================================================
      document.addEventListener("DOMContentLoaded", () => {
        updateNavHighlight();
        renderTicker();
        renderCurrentView();
        updateLastUpdatedTime();
        // Attempt silent live RSS update on startup
        refreshLiveData(true);
      });
    </script>
  </body>
</html>
