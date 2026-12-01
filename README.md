<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SISWA SMART SULINGJAR — Kenali Lingkungan Sekolahmu, Ceritakan Pengalamanmu!</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            display: ['Fredoka', 'sans-serif'],
            sans: ['Plus Jakarta Sans', 'sans-serif'],
          },
          colors: {
            brand: {
              sky: '#0284C7',
              indigo: '#4F46E5',
              sun: '#F59E0B',
              mint: '#10B981',
              coral: '#F43F5E',
            }
          }
        }
      }
    }
  </script>
  <style>
    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      background-color: #F8FAFC;
      color: #0F172A;
      overflow-x: hidden;
    }
    h1, h2, h3, .font-display {
      font-family: 'Fredoka', sans-serif;
    }
    .glass-card {
      background: rgba(255, 255, 255, 0.94);
      backdrop-filter: blur(10px);
    }
    .soft-shadow {
      box-shadow: 0 10px 25px -5px rgba(15, 23, 42, 0.06), 0 8px 10px -6px rgba(15, 23, 42, 0.04);
    }
    .btn-bubbly {
      transition: transform 0.14s ease, box-shadow 0.14s ease;
    }
    .btn-bubbly:active {
      transform: scale(0.97);
    }
    /* Custom scrollbar for smooth mobile/desktop tables */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-thumb {
      background: #CBD5E1;
      border-radius: 9999px;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col bg-gradient-to-br from-sky-50 via-white to-indigo-50/60">

  <!-- Top Navigation Bar -->
  <header class="sticky top-0 z-40 bg-white/95 backdrop-blur border-b border-slate-200/80 shadow-sm">
    <div class="max-w-7xl mx-auto px-3 sm:px-6 h-16 flex items-center justify-between gap-2">
      <!-- Brand Identity (Nationwide, no specific district/subdistrict names) -->
      <button onclick="navigateTo('home')" class="flex items-center gap-2.5 text-left group focus:outline-none">
        <div class="w-10 h-10 sm:w-11 sm:h-11 rounded-2xl bg-gradient-to-tr from-brand-indigo via-brand-sky to-cyan-400 flex items-center justify-center text-white shadow-md group-hover:scale-105 transition-transform shrink-0">
          <!-- Inline SVG Logo -->
          <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M22 10v6M2 10l10-5 10 5-10 5z"/>
            <path d="M6 12v5c3 3 9 3 12 0v-5"/>
          </svg>
        </div>
        <div class="leading-tight">
          <div class="font-display font-bold text-base sm:text-lg tracking-tight text-slate-900 flex items-center gap-1.5">
            <span>SISWA SMART SULINGJAR</span>
            <span class="hidden md:inline-flex text-[10px] font-sans font-bold uppercase tracking-wider px-2 py-0.5 rounded-full bg-indigo-100 text-brand-indigo">Nasional</span>
          </div>
          <p class="text-[11px] sm:text-xs text-slate-500 line-clamp-1">Kenali Lingkungan Sekolahmu, Ceritakan Pengalamanmu!</p>
        </div>
      </button>

      <!-- Desktop Quick Nav -->
      <nav class="hidden lg:flex items-center gap-1">
        <button onclick="navigateTo('home')" data-nav="home" class="nav-link px-3 py-2 rounded-xl text-sm font-semibold text-slate-600 hover:bg-slate-100 transition">Beranda</button>
        <button onclick="navigateTo('intro')" data-nav="intro" class="nav-link px-3 py-2 rounded-xl text-sm font-semibold text-slate-600 hover:bg-slate-100 transition">Pengenalan</button>
        <button onclick="navigateTo('materials')" data-nav="materials" class="nav-link px-3 py-2 rounded-xl text-sm font-semibold text-slate-600 hover:bg-slate-100 transition">Materi</button>
        <button onclick="navigateTo('practice')" data-nav="practice" class="nav-link px-3 py-2 rounded-xl text-sm font-semibold text-slate-600 hover:bg-slate-100 transition">Latihan</button>
        <button onclick="navigateTo('simulation')" data-nav="simulation" class="nav-link px-3 py-2 rounded-xl text-sm font-semibold text-slate-600 hover:bg-slate-100 transition">Simulasi Survei</button>
        <button onclick="navigateTo('recap')" data-nav="recap" class="nav-link px-3 py-2 rounded-xl text-sm font-semibold text-slate-600 hover:bg-slate-100 transition">Rekap</button>
      </nav>

      <!-- Session / Role Controls -->
      <div class="flex items-center gap-2 shrink-0">
        <div id="header-user-badge" class="hidden sm:flex items-center gap-2 bg-slate-100 px-3 py-1.5 rounded-xl border border-slate-200/80">
          <span id="header-role-pill" class="text-[11px] font-bold uppercase px-2 py-0.5 rounded-md bg-brand-sky text-white">Siswa</span>
          <span id="header-user-name" class="text-xs font-semibold text-slate-700 max-w-[130px] truncate">Nama Pengguna</span>
        </div>
        <button id="header-auth-btn" onclick="openAuthModal('login')" class="btn-bubbly px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-brand-indigo text-white shadow-sm hover:bg-indigo-700">
          Masuk / Daftar
        </button>
        <button id="header-logout-btn" onclick="logoutUser()" class="hidden btn-bubbly px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-rose-50 text-brand-coral border border-rose-200 hover:bg-rose-100">
          Keluar
        </button>
      </div>
    </div>

    <!-- Mobile / Tablet Scrollable Sub-nav -->
    <div class="lg:hidden flex items-center gap-1.5 px-3 py-2 overflow-x-auto border-t border-slate-100 bg-white/90 text-xs">
      <button onclick="navigateTo('home')" data-nav="home" class="nav-link whitespace-nowrap px-3 py-1.5 rounded-lg font-semibold text-slate-600 bg-slate-100/80">🏠 Beranda</button>
      <button onclick="navigateTo('intro')" data-nav="intro" class="nav-link whitespace-nowrap px-3 py-1.5 rounded-lg font-semibold text-slate-600 bg-slate-100/80">📘 Pengenalan</button>
      <button onclick="navigateTo('materials')" data-nav="materials" class="nav-link whitespace-nowrap px-3 py-1.5 rounded-lg font-semibold text-slate-600 bg-slate-100/80">📚 Materi</button>
      <button onclick="navigateTo('practice')" data-nav="practice" class="nav-link whitespace-nowrap px-3 py-1.5 rounded-lg font-semibold text-slate-600 bg-slate-100/80">✏️ Latihan</button>
      <button onclick="navigateTo('simulation')" data-nav="simulation" class="nav-link whitespace-nowrap px-3 py-1.5 rounded-lg font-semibold text-slate-600 bg-slate-100/80">📝 Simulasi</button>
      <button onclick="navigateTo('recap')" data-nav="recap" class="nav-link whitespace-nowrap px-3 py-1.5 rounded-lg font-semibold text-slate-600 bg-slate-100/80">📊 Rekap</button>
      <button id="mobile-role-dash-btn" onclick="goToRoleDashboard()" class="hidden whitespace-nowrap px-3 py-1.5 rounded-lg font-bold text-white bg-brand-indigo">🎛️ Dashboard</button>
    </div>
  </header>

  <!-- Inline Notification Banner / Toast Area -->
  <div id="toast-container" class="fixed bottom-4 right-4 z-50 flex flex-col gap-2 max-w-sm w-full px-4 sm:px-0 pointer-events-none"></div>

  <!-- Main Content Container -->
  <main id="app-main" class="flex-1 max-w-7xl w-full mx-auto px-3 sm:px-6 py-5 sm:py-8">
    <!-- Dynamic views are rendered here -->
  </main>

  <!-- Independence & Privacy Notice Footer -->
  <footer class="bg-slate-900 text-slate-300 border-t border-slate-800 mt-12">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-8">
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 pb-6 border-b border-slate-800">
        <div>
          <div class="font-display font-bold text-lg text-white flex items-center gap-2">
            <span>SISWA SMART SULINGJAR</span>
          </div>
          <p class="text-xs text-amber-300 font-medium mt-1">"Kenali Lingkungan Sekolahmu, Ceritakan Pengalamanmu!"</p>
          <p class="text-xs text-slate-400 mt-2 leading-relaxed">
            Platform latihan dan simulasi Survei Lingkungan Belajar untuk siswa kelas 5 dan 6 SD Negeri serta SD Swasta di seluruh Indonesia.
          </p>
        </div>

        <!-- Developer Profile Card -->
        <div>
          <h4 class="text-xs font-bold uppercase tracking-wider text-slate-400 mb-2">Pengembang Aplikasi</h4>
          <div class="flex items-center gap-3 bg-slate-800/80 border border-slate-700/80 p-3 rounded-2xl">
            <img
              src="https://iili.io/oK0I2gj.jpg"
              alt="Foto Pengembang Eti, S.Pd.SD"
              onerror="this.onerror=null;this.src='https://placehold.co/96x96/1e293b/f8fafc?text=Eti';"
              class="w-14 h-14 rounded-xl object-cover border border-slate-600 shrink-0"
            />
            <div class="min-w-0">
              <div class="text-sm font-bold text-white truncate">Eti, S.Pd.SD</div>
              <div class="text-xs text-sky-300 font-medium truncate">SDN 3 Bangunharja</div>
              <div class="text-[11px] text-slate-400 mt-0.5">Pengembang Media Latihan & Simulasi</div>
            </div>
          </div>
        </div>

        <div>
          <h4 class="text-xs font-bold uppercase tracking-wider text-slate-400 mb-2">Prinsip Independensi & Privasi</h4>
          <ul class="text-xs text-slate-300 space-y-1.5 leading-relaxed">
            <li>• Aplikasi ini merupakan media latihan dan simulasi independen, <strong>bukan aplikasi resmi pemerintah</strong>.</li>
            <li>• Pertanyaan pengalaman pribadi dijawab sesuai keadaan sebenarnya tanpa kunci jawaban atau arahan jawaban tertentu.</li>
            <li>• Privasi anak terlindungi dan jawaban simulasi <strong>tidak dikirim ke sistem survei resmi</strong>.</li>
          </ul>
        </div>
        <div>
          <h4 class="text-xs font-bold uppercase tracking-wider text-slate-400 mb-2">Arsitektur & Konektivitas</h4>
          <div id="db-status-indicator" class="inline-flex items-center gap-2 px-3 py-1.5 rounded-lg bg-slate-800 text-xs font-medium text-emerald-300 mb-2">
            <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
            <span id="db-status-text">Mode Lokal + Siap Supabase</span>
          </div>
          <p class="text-xs text-slate-400 leading-relaxed">
            Mendukung pengelolaan data wilayah & sekolah oleh admin, siap di-deploy ke GitHub & Vercel dengan integrasi database Supabase.
          </p>
        </div>
      </div>
      <div class="pt-4 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-400">
        <span>© <span id="footer-year"></span> SISWA SMART SULINGJAR — Dikembangkan oleh Eti, S.Pd.SD (SDN 3 Bangunharja)</span>
        <span>Untuk SD Kelas 5 & 6 di Seluruh Indonesia</span>
      </div>
    </div>
  </footer>

  <!-- Auth / Registration / Account Modal -->
  <div id="auth-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-3 sm:p-4 overflow-y-auto">
    <div class="bg-white rounded-3xl max-w-2xl w-full p-5 sm:p-7 shadow-2xl border border-slate-100 my-auto max-h-[92vh] overflow-y-auto">
      <div class="flex items-center justify-between pb-4 border-b border-slate-100">
        <div>
          <h3 id="auth-modal-title" class="font-display font-bold text-xl sm:text-2xl text-slate-900">Masuk ke SISWA SMART SULINGJAR</h3>
          <p class="text-xs sm:text-sm text-slate-500">Pilih peran: Siswa Kelas 5/6, Guru Pendamping, atau Admin Nasional</p>
        </div>
        <button onclick="closeAuthModal()" class="w-9 h-9 rounded-xl bg-slate-100 hover:bg-slate-200 flex items-center justify-center text-slate-600 font-bold">✕</button>
      </div>

      <!-- Mode Switcher: Login vs Register -->
      <div class="grid grid-cols-2 gap-2 bg-slate-100 p-1 rounded-2xl mt-4">
        <button id="tab-login" onclick="switchAuthTab('login')" class="py-2 rounded-xl text-sm font-bold bg-white text-brand-indigo shadow-xs transition">Masuk Akun</button>
        <button id="tab-register" onclick="switchAuthTab('register')" class="py-2 rounded-xl text-sm font-bold text-slate-600 hover:text-slate-900 transition">Daftar Akun Baru</button>
      </div>

      <!-- Login Form -->
      <form id="login-form" onsubmit="handleLoginSubmit(event)" class="mt-5 space-y-4">
        <div>
          <label class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1.5">Peran Pengguna</label>
          <div class="grid grid-cols-3 gap-2">
            <label class="cursor-pointer">
              <input type="radio" name="loginRole" value="siswa" checked class="sr-only peer">
              <div class="p-2.5 rounded-xl border-2 border-slate-200 peer-checked:border-brand-sky peer-checked:bg-sky-50 text-center transition">
                <div class="text-lg">🎒</div>
                <div class="text-xs font-bold text-slate-800">Siswa</div>
              </div>
            </label>
            <label class="cursor-pointer">
              <input type="radio" name="loginRole" value="guru" class="sr-only peer">
              <div class="p-2.5 rounded-xl border-2 border-slate-200 peer-checked:border-brand-mint peer-checked:bg-emerald-50 text-center transition">
                <div class="text-lg">👩‍🏫</div>
                <div class="text-xs font-bold text-slate-800">Guru</div>
              </div>
            </label>
            <label class="cursor-pointer">
              <input type="radio" name="loginRole" value="admin" class="sr-only peer">
              <div class="p-2.5 rounded-xl border-2 border-slate-200 peer-checked:border-brand-indigo peer-checked:bg-indigo-50 text-center transition">
                <div class="text-lg">🛡️</div>
                <div class="text-xs font-bold text-slate-800">Admin</div>
              </div>
            </label>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Username atau Nama Lengkap</label>
            <input type="text" id="login-identifier" required placeholder="Contoh: alya.k5 atau admin.nasional" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-brand-sky focus:border-brand-sky text-sm">
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Kata Sandi / PIN</label>
            <input type="password" id="login-password" required placeholder="Masukkan kata sandi" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-brand-sky focus:border-brand-sky text-sm">
          </div>
        </div>

        <!-- Quick Demo Access Chips for convenient testing -->
        <div class="bg-slate-50 border border-slate-200/80 rounded-2xl p-3">
          <div class="text-[11px] font-bold uppercase tracking-wider text-slate-500 mb-2">Akses Cepat Akun Contoh (Demo Lokal)</div>
          <div class="flex flex-wrap gap-2">
            <button type="button" onclick="fillDemoCredentials('siswa')" class="px-2.5 py-1.5 rounded-lg bg-sky-100 text-sky-900 text-xs font-semibold hover:bg-sky-200">🎒 Akun Siswa</button>
            <button type="button" onclick="fillDemoCredentials('guru')" class="px-2.5 py-1.5 rounded-lg bg-emerald-100 text-emerald-900 text-xs font-semibold hover:bg-emerald-200">👩‍🏫 Akun Guru</button>
            <button type="button" onclick="fillDemoCredentials('admin')" class="px-2.5 py-1.5 rounded-lg bg-indigo-100 text-indigo-900 text-xs font-semibold hover:bg-indigo-200">🛡️ Admin Nasional</button>
          </div>
        </div>

        <button type="submit" class="w-full btn-bubbly py-3 rounded-xl bg-brand-indigo text-white font-bold text-sm shadow-md hover:bg-indigo-700">
          Masuk Sekarang
        </button>
      </form>

      <!-- Registration Form (Identity & School Selection) -->
      <form id="register-form" onsubmit="handleRegisterSubmit(event)" class="hidden mt-5 space-y-4">
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Peran Pendaftar</label>
            <select id="reg-role" onchange="toggleRegClassField()" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white">
              <option value="siswa">Siswa SD (Kelas 5 atau 6)</option>
              <option value="guru">Guru Pendamping SD</option>
            </select>
          </div>
          <div id="reg-class-wrapper">
            <label class="block text-xs font-semibold text-slate-700 mb-1">Kelas</label>
            <select id="reg-class" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm bg-white">
              <option value="5">Kelas 5</option>
              <option value="6">Kelas 6</option>
            </select>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Nama Lengkap / Nama Panggilan</label>
            <input type="text" id="reg-name" required placeholder="Contoh: Raka Pratama" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm">
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Username & Kata Sandi</label>
            <div class="grid grid-cols-2 gap-2">
              <input type="text" id="reg-username" required placeholder="username" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm">
              <input type="password" id="reg-password" required placeholder="sandi" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm">
            </div>
          </div>
        </div>

        <!-- Wilayah & Sekolah Selection (Managed by Admin, no fabricated official list) -->
        <div class="bg-sky-50/70 border border-sky-200/80 rounded-2xl p-4 space-y-3">
          <div class="flex items-center justify-between gap-2">
            <span class="text-xs font-bold uppercase tracking-wider text-sky-900">Identitas Wilayah & Sekolah</span>
            <span class="text-[11px] text-sky-700">Dikelola Admin</span>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Provinsi</label>
              <select id="reg-provinsi" onchange="onRegProvinsiChange()" required class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white"></select>
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Kabupaten/Kota</label>
              <select id="reg-kabkota" onchange="onRegKabKotaChange()" required class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white"></select>
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Kecamatan</label>
              <select id="reg-kecamatan" onchange="onRegKecamatanChange()" required class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white"></select>
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Status Sekolah</label>
              <select id="reg-status-sekolah" onchange="onRegStatusChange()" required class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white">
                <option value="">-- Pilih Status --</option>
                <option value="Negeri">Negeri</option>
                <option value="Swasta">Swasta</option>
              </select>
            </div>
            <div class="sm:col-span-2">
              <label class="block text-xs font-semibold text-slate-700 mb-1">Nama Sekolah (Terdaftar di Data Admin)</label>
              <select id="reg-sekolah" required class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white"></select>
            </div>
          </div>
          <p class="text-[11px] text-slate-500">
            Jika nama sekolah belum tampil pada pilihan di atas, Admin dapat menambahkannya pada menu <strong>Dashboard Admin → Data Wilayah & Sekolah</strong>.
          </p>
        </div>

        <button type="submit" class="w-full btn-bubbly py-3 rounded-xl bg-brand-mint text-white font-bold text-sm shadow-md hover:bg-emerald-600">
          Daftar & Mulai Belajar
        </button>
      </form>
    </div>
  </div>

  <!-- JavaScript Application Logic -->
  <script>
    /**
     * =========================================================================
     * SISWA SMART SULINGJAR — APPLICATION STATE, DATABASE LAYER & UI CONTROLLER
     * =========================================================================
     * Principles:
     * - Independent learning & simulation platform (not an official government app).
     * - Personal experience questions reflect actual conditions without right/wrong keys
     *   or nudging students toward specific answers.
     * - Child privacy protected; simulation responses are not sent to official systems.
     * - School & regional master data is admin-managed without fabricating official lists.
     * - Structured cleanly to connect to Supabase while working seamlessly offline/locally.
     */

    const STORAGE_KEY = 'siswa_smart_sulingjar_v1';

    // Default initial dataset (admin-manageable master data & sample learning items)
    const INITIAL_STATE = {
      currentUser: null, // { id, name, username, role: 'siswa'|'guru'|'admin', kelas, schoolId, provinsi, kabkota, kecamatan, statusSekolah, namaSekolah }
      currentRoute: 'home',

      // Optional Supabase config (can be edited in Admin -> Pengaturan Supabase)
      supabaseConfig: {
        url: '',
        anonKey: '',
        enabled: false
      },

      // Master data wilayah & sekolah (managed by Admin; no fabricated official data)
      regionsAndSchools: [
        {
          id: 'sch-01',
          provinsi: 'DKI Jakarta',
          kabkota: 'Kota Jakarta Selatan',
          kecamatan: 'Kebayoran Baru',
          namaSekolah: 'SD Negeri Contoh Nusantara 01',
          status: 'Negeri'
        },
        {
          id: 'sch-02',
          provinsi: 'Jawa Barat',
          kabkota: 'Kota Bandung',
          kecamatan: 'Coblong',
          namaSekolah: 'SD Swasta Tunas Bangsa Mandiri',
          status: 'Swasta'
        },
        {
          id: 'sch-03',
          provinsi: 'Jawa Timur',
          kabkota: 'Kota Surabaya',
          kecamatan: 'Gubeng',
          namaSekolah: 'SD Negeri Harapan Pertiwi 02',
          status: 'Negeri'
        },
        {
          id: 'sch-04',
          provinsi: 'Sulawesi Selatan',
          kabkota: 'Kota Makassar',
          kecamatan: 'Panakkukang',
          namaSekolah: 'SD Swasta Cendekia Timur',
          status: 'Swasta'
        }
      ],

      // Registered Users (Students, Teachers, Admin)
      users: [
        {
          id: 'usr-admin-1',
          name: 'Admin Nasional',
          username: 'admin.nasional',
          password: '123',
          role: 'admin',
          kelas: null,
          schoolId: null,
          provinsi: 'Nasional',
          kabkota: 'Semua Wilayah',
          kecamatan: 'Semua Kecamatan',
          statusSekolah: 'Negeri & Swasta',
          namaSekolah: 'Pusat Pengelola Nasional'
        },
        {
          id: 'usr-guru-1',
          name: 'Ibu Ratna Wulandari, S.Pd',
          username: 'guru.ratna',
          password: '123',
          role: 'guru',
          kelas: null,
          schoolId: 'sch-01',
          provinsi: 'DKI Jakarta',
          kabkota: 'Kota Jakarta Selatan',
          kecamatan: 'Kebayoran Baru',
          statusSekolah: 'Negeri',
          namaSekolah: 'SD Negeri Contoh Nusantara 01'
        },
        {
          id: 'usr-siswa-1',
          name: 'Alya Rahmawati',
          username: 'alya.k5',
          password: '123',
          role: 'siswa',
          kelas: '5',
          schoolId: 'sch-01',
          provinsi: 'DKI Jakarta',
          kabkota: 'Kota Jakarta Selatan',
          kecamatan: 'Kebayoran Baru',
          statusSekolah: 'Negeri',
          namaSekolah: 'SD Negeri Contoh Nusantara 01'
        },
        {
          id: 'usr-siswa-2',
          name: 'Bima Saputra',
          username: 'bima.k6',
          password: '123',
          role: 'siswa',
          kelas: '6',
          schoolId: 'sch-02',
          provinsi: 'Jawa Barat',
          kabkota: 'Kota Bandung',
          kecamatan: 'Coblong',
          statusSekolah: 'Swasta',
          namaSekolah: 'SD Swasta Tunas Bangsa Mandiri'
        }
      ],

      // Learning Materials for Grade 5 & 6 SD
      materials: [
        {
          id: 'mat-1',
          title: 'Apa Itu Survei Lingkungan Belajar?',
          category: 'Pengenalan',
          targetClass: 'Kelas 5 & 6',
          summary: 'Memahami tujuan survei untuk melihat suasana belajar, kenyamanan kelas, serta kebiasaan baik di sekolah.',
          points: [
            'Survei Lingkungan Belajar bukan ujian untuk mencari nilai benar atau salah pada pengalaman pribadimu.',
            'Jawabanmu membantu sekolah dan pendidik memahami bagaimana suasana belajar sehari-hari dirasakan siswa.',
            'Ceritakan pengalamanmu secara jujur sesuai keadaan nyata yang kamu alami.'
          ]
        },
        {
          id: 'mat-2',
          title: 'Iklim Keamanan & Kenyamanan di Sekolah',
          category: 'Lingkungan Aman',
          targetClass: 'Kelas 5 & 6',
          summary: 'Mengenali perasaan aman, saling menghargai, dan bagaimana bersikap jika melihat perundungan atau ketidaknyamanan.',
          points: [
            'Lingkungan belajar yang baik membuat setiap siswa merasa dihargai dan tidak takut bertanya.',
            'Saling menyapa, menolong teman, dan menaati kesepakatan kelas menjaga suasana tetap nyaman.',
            'Jika ada hal yang membuat tidak nyaman, bicarakan dengan guru atau orang tua terpercaya.'
          ]
        },
        {
          id: 'mat-3',
          title: 'Kebhinekaan & Sikap Saling Menghargai',
          category: 'Kebhinekaan',
          targetClass: 'Kelas 5 & 6',
          summary: 'Menghargai perbedaan latar belakang, bahasa daerah, kebiasaan, dan pendapat teman di sekolah.',
          points: [
            'Indonesia memiliki beragam budaya, bahasa, dan kebiasaan yang memperkaya pertemanan.',
            'Berteman dengan siapa saja tanpa membeda-bedakan adalah kebiasaan positif di sekolah.',
            'Mendengarkan pendapat teman dengan sabar melatih sikap saling menghormati.'
          ]
        },
        {
          id: 'mat-4',
          title: 'Kualitas Pembelajaran & Refleksi Diri',
          category: 'Proses Belajar',
          targetClass: 'Kelas 5 & 6',
          summary: 'Mengenali cara belajar di kelas, diskusi kelompok, dan membaca bacaan yang sesuai tingkat pemahaman.',
          points: [
            'Kegiatan seperti diskusi, tanya jawab, dan proyek kecil membantu kita memahami pelajaran lebih baik.',
            'Membaca buku bacaan beragam melatih kosakata dan rasa ingin tahu.',
            'Menuliskan pengalaman belajar secara jujur membantu kita merefleksikan kegiatan di sekolah.'
          ]
        }
      ],

      // Editable Question Bank (Practice items + Personal Experience Simulation items)
      // Note: Simulation experience items have NO right/wrong answer key or nudging instructions.
      questionBank: [
        {
          id: 'q-101',
          type: 'latihan', // 'latihan' (concept/comprehension practice) or 'simulasi' (personal experience reflection)
          aspect: 'Pemahaman Konsep Survei',
          prompt: 'Mengapa dalam simulasi Survei Lingkungan Belajar siswa diminta menjawab sesuai keadaan sebenarnya?',
          options: [
            'Agar gambaran tentang suasana belajar sesuai kenyataan yang dialami siswa',
            'Supaya semua siswa memiliki jawaban yang sama persis',
            'Karena setiap pertanyaan hanya menilai hafalan rumus matematika',
            'Agar siswa bisa menebak jawaban tercepat tanpa membaca'
          ],
          correctIndex: 0
        },
        {
          id: 'q-102',
          type: 'latihan',
          aspect: 'Sikap Kebhinekaan',
          prompt: 'Saat ada teman baru dari daerah lain yang logat bicaranya berbeda, sikap yang paling tepat di sekolah adalah...',
          options: [
            'Menertawakan cara bicaranya di depan teman-teman',
            'Mengajak berkenalan dan mendengarkan dengan ramah',
            'Menghindarinya saat jam istirahat',
            'Memaksanya mengubah cara bicara seketika'
          ],
          correctIndex: 1
        },
        {
          id: 'q-103',
          type: 'latihan',
          aspect: 'Kenyamanan & Keamanan',
          prompt: 'Jika kamu melihat teman mengalami tindakan yang tidak menyenangkan di lingkungan sekolah, langkah yang bijak adalah...',
          options: [
            'Melaporkannya kepada guru atau pendamping sekolah',
            'Ikut memperkeruh keadaan agar ramai',
            'Menyebarkan kabar yang belum tentu benar',
            'Mengabaikan begitu saja meski berbahaya'
          ],
          correctIndex: 0
        },
        // Simulation questions: Personal experience reflection (Neutral options, NO answer key, NO nudging)
        {
          id: 's-201',
          type: 'simulasi',
          aspect: 'Pengalaman Suasana Kelas',
          prompt: 'Bagaimana pengalamanmu tentang suasana belajar di kelas selama beberapa minggu terakhir?',
          options: [
            'Sangat sering terasa tenang dan teratur',
            'Sering terasa tenang dan teratur',
            'Kadang tenang, kadang kurang teratur',
            'Jarang terasa tenang dan teratur'
          ]
        },
        {
          id: 's-202',
          type: 'simulasi',
          aspect: 'Pengalaman Interaksi & Pertemanan',
          prompt: 'Seberapa sering kamu merasa dapat bekerja sama atau berdiskusi dengan berbagai teman di sekolah?',
          options: [
            'Hampir selalu / sangat sering',
            'Sering',
            'Kadang-kadang',
            'Jarang / belum pernah'
          ]
        },
        {
          id: 's-203',
          type: 'simulasi',
          aspect: 'Pengalaman Rasa Aman di Sekolah',
          prompt: 'Bagaimana perasaanmu terkait rasa aman saat berada di area sekolah (ruang kelas, halaman, perpustakaan, kantin)?',
          options: [
            'Merasa aman pada sebagian besar waktu dan tempat',
            'Merasa cukup aman dengan beberapa catatan',
            'Merasa kurang aman pada situasi tertentu',
            'Belum dapat memastikan / bervariasi'
          ]
        },
        {
          id: 's-204',
          type: 'simulasi',
          aspect: 'Pengalaman Dukungan Guru',
          prompt: 'Saat kamu mengalami kesulitan memahami pelajaran atau tugas di sekolah, bagaimana pengalamanmu meminta bantuan guru?',
          options: [
            'Mudah menyampaikan dan mendapat penjelasan',
            'Cukup mudah menyampaikan saat jam pelajaran',
            'Kadang ragu untuk menyampaikan',
            'Jarang menyampaikan pertanyaan'
          ]
        }
      ],

      // Activity Logs (Practice attempts & Simulation completions)
      activityLogs: [
        {
          id: 'act-1',
          userId: 'usr-siswa-1',
          userName: 'Alya Rahmawati',
          role: 'siswa',
          kelas: '5',
          schoolId: 'sch-01',
          provinsi: 'DKI Jakarta',
          kabkota: 'Kota Jakarta Selatan',
          kecamatan: 'Kebayoran Baru',
          statusSekolah: 'Negeri',
          namaSekolah: 'SD Negeri Contoh Nusantara 01',
          activityType: 'Latihan Interaktif',
          scoreText: '3 / 3 Benar (100%)',
          timestamp: '2026-11-20 09:15'
        },
        {
          id: 'act-2',
          userId: 'usr-siswa-1',
          userName: 'Alya Rahmawati',
          role: 'siswa',
          kelas: '5',
          schoolId: 'sch-01',
          provinsi: 'DKI Jakarta',
          kabkota: 'Kota Jakarta Selatan',
          kecamatan: 'Kebayoran Baru',
          statusSekolah: 'Negeri',
          namaSekolah: 'SD Negeri Contoh Nusantara 01',
          activityType: 'Simulasi Survei',
          scoreText: '4 Pertanyaan Pengalaman Terisi',
          timestamp: '2026-11-22 10:30'
        },
        {
          id: 'act-3',
          userId: 'usr-siswa-2',
          userName: 'Bima Saputra',
          role: 'siswa',
          kelas: '6',
          schoolId: 'sch-02',
          provinsi: 'Jawa Barat',
          kabkota: 'Kota Bandung',
          kecamatan: 'Coblong',
          statusSekolah: 'Swasta',
          namaSekolah: 'SD Swasta Tunas Bangsa Mandiri',
          activityType: 'Simulasi Survei',
          scoreText: '4 Pertanyaan Pengalaman Terisi',
          timestamp: '2026-11-25 13:10'
        }
      ],

      // Active Interactive Practice & Simulation Runtime State
      practiceState: {
        currentIndex: 0,
        answers: {}, // questionId -> selectedOptionIndex
        submitted: false
      },
      simulationState: {
        currentIndex: 0,
        answers: {}, // questionId -> selectedOptionIndex (neutral experience response)
        submitted: false
      }
    };

    let appState = loadState();

    // Load persisted state with safe fallback
    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return structuredClone(INITIAL_STATE);
        const parsed = JSON.parse(raw);
        return {
          ...structuredClone(INITIAL_STATE),
          ...parsed,
          practiceState: { ...structuredClone(INITIAL_STATE.practiceState), ...(parsed.practiceState || {}) },
          simulationState: { ...structuredClone(INITIAL_STATE.simulationState), ...(parsed.simulationState || {}) }
        };
      } catch (err) {
        console.error('Gagal memuat state lokal:', err);
        return structuredClone(INITIAL_STATE);
      }
    }

    // Save state locally (and optionally sync to Supabase REST if configured)
    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
        updateDbStatusBadge();
      } catch (err) {
        console.error('Gagal menyimpan state:', err);
      }
    }

    // Optional Supabase helper (ready for deployment with Supabase project)
    async function syncToSupabaseIfEnabled(tableName, payload) {
      if (!appState.supabaseConfig?.enabled || !appState.supabaseConfig?.url || !appState.supabaseConfig?.anonKey) {
        return false;
      }
      try {
        const endpoint = `${appState.supabaseConfig.url.replace(/\/+$/, '')}/rest/v1/${tableName}`;
        const res = await fetch(endpoint, {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            'apikey': appState.supabaseConfig.anonKey,
            'Authorization': `Bearer ${appState.supabaseConfig.anonKey}`,
            'Prefer': 'return=representation'
          },
          body: JSON.stringify(payload)
        });
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        return true;
      } catch (e) {
        console.warn('Sinkronisasi Supabase gagal (data tetap aman di penyimpanan lokal):', e.message);
        return false;
      }
    }

    function updateDbStatusBadge() {
      const el = document.getElementById('db-status-text');
      if (!el) return;
      if (appState.supabaseConfig?.enabled && appState.supabaseConfig?.url) {
        el.textContent = 'Supabase Terhubung + Cadangan Lokal';
      } else {
        el.textContent = 'Mode Lokal + Siap Supabase';
      }
    }

    // Show non-blocking toast notification (never using alert/confirm)
    function showToast(message, type = 'info') {
      const container = document.getElementById('toast-container');
      if (!container) return;
      const colorMap = {
        info: 'bg-slate-900 text-white border-slate-700',
        success: 'bg-emerald-600 text-white border-emerald-500',
        warn: 'bg-amber-500 text-slate-950 border-amber-400',
        error: 'bg-rose-600 text-white border-rose-500'
      };
      const toast = document.createElement('div');
      toast.className = `pointer-events-auto px-4 py-3 rounded-2xl border shadow-lg text-xs sm:text-sm font-semibold flex items-center justify-between gap-3 transition-all ${colorMap[type] || colorMap.info}`;
      toast.innerHTML = `<span>${escapeHtml(message)}</span><button onclick="this.parentElement.remove()" class="text-xs opacity-80 hover:opacity-100">✕</button>`;
      container.appendChild(toast);
      setTimeout(() => {
        if (toast.parentElement) toast.remove();
      }, 4000);
    }

    function escapeHtml(str) {
      if (str === null || str === undefined) return '';
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    // Navigation router
    function navigateTo(route) {
      appState.currentRoute = route;
      saveState();
      updateHeaderUI();
      renderCurrentRoute();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function goToRoleDashboard() {
      const u = appState.currentUser;
      if (!u) {
        openAuthModal('login');
        return;
      }
      if (u.role === 'admin') navigateTo('admin');
      else if (u.role === 'guru') navigateTo('teacher');
      else navigateTo('recap');
    }

    function updateHeaderUI() {
      const u = appState.currentUser;
      const badge = document.getElementById('header-user-badge');
      const rolePill = document.getElementById('header-role-pill');
      const userName = document.getElementById('header-user-name');
      const authBtn = document.getElementById('header-auth-btn');
      const logoutBtn = document.getElementById('header-logout-btn');
      const mobileDashBtn = document.getElementById('mobile-role-dash-btn');

      // Highlight active nav links
      document.querySelectorAll('.nav-link').forEach(btn => {
        const isActive = btn.dataset.nav === appState.currentRoute;
        btn.classList.toggle('bg-brand-indigo', isActive);
        btn.classList.toggle('text-white', isActive);
        btn.classList.toggle('bg-indigo-600', isActive);
      });

      if (u) {
        badge.classList.remove('hidden');
        badge.classList.add('sm:flex');
        const roleLabels = { siswa: 'Siswa', guru: 'Guru', admin: 'Admin' };
        const roleColors = {
          siswa: 'bg-brand-sky text-white',
          guru: 'bg-brand-mint text-white',
          admin: 'bg-brand-indigo text-white'
        };
        rolePill.textContent = roleLabels[u.role] || u.role;
        rolePill.className = `text-[11px] font-bold uppercase px-2 py-0.5 rounded-md ${roleColors[u.role] || 'bg-slate-700 text-white'}`;
        userName.textContent = u.name;

        authBtn.textContent = u.role === 'admin' ? 'Dashboard Admin' : (u.role === 'guru' ? 'Dashboard Guru' : 'Profil Saya');
        authBtn.onclick = goToRoleDashboard;
        logoutBtn.classList.remove('hidden');
        mobileDashBtn.classList.remove('hidden');
        mobileDashBtn.textContent = u.role === 'admin' ? '🛡️ Admin' : (u.role === 'guru' ? '👩‍🏫 Guru' : '📊 Rekap');
      } else {
        badge.classList.add('hidden');
        badge.classList.remove('sm:flex');
        authBtn.textContent = 'Masuk / Daftar';
        authBtn.onclick = () => openAuthModal('login');
        logoutBtn.classList.add('hidden');
        mobileDashBtn.classList.add('hidden');
      }
    }

    // Auth Modal handlers
    function openAuthModal(tab = 'login') {
      const modal = document.getElementById('auth-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      switchAuthTab(tab);
      if (tab === 'register') {
        populateRegistrationRegionDropdowns();
      }
    }

    function closeAuthModal() {
      const modal = document.getElementById('auth-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function switchAuthTab(tab) {
      const tabLogin = document.getElementById('tab-login');
      const tabRegister = document.getElementById('tab-register');
      const loginForm = document.getElementById('login-form');
      const registerForm = document.getElementById('register-form');
      const title = document.getElementById('auth-modal-title');

      if (tab === 'login') {
        tabLogin.className = 'py-2 rounded-xl text-sm font-bold bg-white text-brand-indigo shadow-xs transition';
        tabRegister.className = 'py-2 rounded-xl text-sm font-bold text-slate-600 hover:text-slate-900 transition';
        loginForm.classList.remove('hidden');
        registerForm.classList.add('hidden');
        title.textContent = 'Masuk ke SISWA SMART SULINGJAR';
      } else {
        tabRegister.className = 'py-2 rounded-xl text-sm font-bold bg-white text-brand-indigo shadow-xs transition';
        tabLogin.className = 'py-2 rounded-xl text-sm font-bold text-slate-600 hover:text-slate-900 transition';
        registerForm.classList.remove('hidden');
        loginForm.classList.add('hidden');
        title.textContent = 'Daftar Akun Siswa / Guru';
        populateRegistrationRegionDropdowns();
      }
    }

    function fillDemoCredentials(role) {
      const roleRadio = document.querySelector(`input[name="loginRole"][value="${role}"]`);
      if (roleRadio) roleRadio.checked = true;
      const idInput = document.getElementById('login-identifier');
      const passInput = document.getElementById('login-password');
      if (role === 'siswa') {
        idInput.value = 'alya.k5';
        passInput.value = '123';
      } else if (role === 'guru') {
        idInput.value = 'guru.ratna';
        passInput.value = '123';
      } else {
        idInput.value = 'admin.nasional';
        passInput.value = '123';
      }
    }

    function handleLoginSubmit(e) {
      e.preventDefault();
      const selectedRole = document.querySelector('input[name="loginRole"]:checked')?.value || 'siswa';
      const identifier = document.getElementById('login-identifier').value.trim().toLowerCase();
      const password = document.getElementById('login-password').value;

      const found = appState.users.find(u =>
        u.role === selectedRole &&
        (u.username.toLowerCase() === identifier || u.name.toLowerCase() === identifier) &&
        u.password === password
      );

      if (!found) {
        showToast('Akun tidak ditemukan atau kata sandi belum sesuai. Coba gunakan tombol akses cepat atau daftar akun baru.', 'error');
        return;
      }

      appState.currentUser = { ...found };
      saveState();
      closeAuthModal();
      updateHeaderUI();
      showToast(`Selamat datang, ${found.name}!`, 'success');

      if (found.role === 'admin') navigateTo('admin');
      else if (found.role === 'guru') navigateTo('teacher');
      else navigateTo('home');
    }

    function logoutUser() {
      appState.currentUser = null;
      saveState();
      updateHeaderUI();
      showToast('Anda telah keluar dari sesi akun.', 'info');
      if (['admin', 'teacher'].includes(appState.currentRoute)) {
        navigateTo('home');
      } else {
        renderCurrentRoute();
      }
    }

    // Registration region & school cascading dropdowns (derived strictly from admin-managed data)
    function toggleRegClassField() {
      const role = document.getElementById('reg-role').value;
      const classWrapper = document.getElementById('reg-class-wrapper');
      classWrapper.style.display = role === 'siswa' ? 'block' : 'none';
    }

    function populateRegistrationRegionDropdowns() {
      const provSelect = document.getElementById('reg-provinsi');
      const provinces = [...new Set(appState.regionsAndSchools.map(s => s.provinsi))].sort();

      provSelect.innerHTML = '<option value="">-- Pilih Provinsi --</option>' +
        provinces.map(p => `<option value="${escapeHtml(p)}">${escapeHtml(p)}</option>`).join('');

      document.getElementById('reg-kabkota').innerHTML = '<option value="">-- Pilih Kab/Kota --</option>';
      document.getElementById('reg-kecamatan').innerHTML = '<option value="">-- Pilih Kecamatan --</option>';
      document.getElementById('reg-status-sekolah').value = '';
      document.getElementById('reg-sekolah').innerHTML = '<option value="">-- Pilih Sekolah --</option>';
    }

    function onRegProvinsiChange() {
      const prov = document.getElementById('reg-provinsi').value;
      const kabSelect = document.getElementById('reg-kabkota');
      const kecSelect = document.getElementById('reg-kecamatan');
      const schSelect = document.getElementById('reg-sekolah');

      const kabList = [...new Set(
        appState.regionsAndSchools.filter(s => s.provinsi === prov).map(s => s.kabkota)
      )].sort();

      kabSelect.innerHTML = '<option value="">-- Pilih Kab/Kota --</option>' +
        kabList.map(k => `<option value="${escapeHtml(k)}">${escapeHtml(k)}</option>`).join('');
      kecSelect.innerHTML = '<option value="">-- Pilih Kecamatan --</option>';
      schSelect.innerHTML = '<option value="">-- Pilih Sekolah --</option>';
    }

    function onRegKabKotaChange() {
      const prov = document.getElementById('reg-provinsi').value;
      const kab = document.getElementById('reg-kabkota').value;
      const kecSelect = document.getElementById('reg-kecamatan');
      const schSelect = document.getElementById('reg-sekolah');

      const kecList = [...new Set(
        appState.regionsAndSchools.filter(s => s.provinsi === prov && s.kabkota === kab).map(s => s.kecamatan)
      )].sort();

      kecSelect.innerHTML = '<option value="">-- Pilih Kecamatan --</option>' +
        kecList.map(c => `<option value="${escapeHtml(c)}">${escapeHtml(c)}</option>`).join('');
      schSelect.innerHTML = '<option value="">-- Pilih Sekolah --</option>';
    }

    function onRegKecamatanChange() {
      filterRegistrationSchools();
    }

    function onRegStatusChange() {
      filterRegistrationSchools();
    }

    function filterRegistrationSchools() {
      const prov = document.getElementById('reg-provinsi').value;
      const kab = document.getElementById('reg-kabkota').value;
      const kec = document.getElementById('reg-kecamatan').value;
      const status = document.getElementById('reg-status-sekolah').value;
      const schSelect = document.getElementById('reg-sekolah');

      const matches = appState.regionsAndSchools.filter(s =>
        (!prov || s.provinsi === prov) &&
        (!kab || s.kabkota === kab) &&
        (!kec || s.kecamatan === kec) &&
        (!status || s.status === status)
      );

      if (matches.length === 0) {
        schSelect.innerHTML = '<option value="">-- Belum ada sekolah terdaftar di filter ini --</option>';
      } else {
        schSelect.innerHTML = '<option value="">-- Pilih Nama Sekolah --</option>' +
          matches.map(s => `<option value="${escapeHtml(s.id)}">${escapeHtml(s.namaSekolah)} (${escapeHtml(s.status)})</option>`).join('');
      }
    }

    async function handleRegisterSubmit(e) {
      e.preventDefault();
      const role = document.getElementById('reg-role').value;
      const kelas = role === 'siswa' ? document.getElementById('reg-class').value : null;
      const name = document.getElementById('reg-name').value.trim();
      const username = document.getElementById('reg-username').value.trim();
      const password = document.getElementById('reg-password').value;
      const provinsi = document.getElementById('reg-provinsi').value;
      const kabkota = document.getElementById('reg-kabkota').value;
      const kecamatan = document.getElementById('reg-kecamatan').value;
      const statusSekolah = document.getElementById('reg-status-sekolah').value;
      const schoolId = document.getElementById('reg-sekolah').value;

      if (!schoolId) {
        showToast('Silakan pilih nama sekolah yang terdaftar atau minta Admin menambahkan sekolah terlebih dahulu.', 'warn');
        return;
      }

      if (appState.users.some(u => u.username.toLowerCase() === username.toLowerCase())) {
        showToast('Username sudah digunakan. Silakan pilih username lain.', 'error');
        return;
      }

      const schoolObj = appState.regionsAndSchools.find(s => s.id === schoolId);
      const newUser = {
        id: 'usr-' + Date.now(),
        name,
        username,
        password,
        role,
        kelas,
        schoolId,
        provinsi: provinsi || schoolObj?.provinsi || '-',
        kabkota: kabkota || schoolObj?.kabkota || '-',
        kecamatan: kecamatan || schoolObj?.kecamatan || '-',
        statusSekolah: statusSekolah || schoolObj?.status || 'Negeri',
        namaSekolah: schoolObj?.namaSekolah || '-'
      };

      appState.users.push(newUser);
      appState.currentUser = { ...newUser };
      saveState();
      await syncToSupabaseIfEnabled('users', newUser);

      closeAuthModal();
      updateHeaderUI();
      showToast(`Pendaftaran berhasil! Selamat belajar, ${name}.`, 'success');
      navigateTo('home');
    }

    /**
     * =========================================================================
     * ROUTE RENDERERS
     * =========================================================================
     */
    function renderCurrentRoute() {
      const main = document.getElementById('app-main');
      switch (appState.currentRoute) {
        case 'home':
          main.innerHTML = renderHomeView();
          break;
        case 'intro':
          main.innerHTML = renderIntroView();
          break;
        case 'materials':
          main.innerHTML = renderMaterialsView();
          break;
        case 'practice':
          main.innerHTML = renderPracticeView();
          break;
        case 'simulation':
          main.innerHTML = renderSimulationView();
          break;
        case 'recap':
          main.innerHTML = renderRecapView();
          break;
        case 'teacher':
          main.innerHTML = renderTeacherDashboardView();
          break;
        case 'admin':
          main.innerHTML = renderAdminDashboardView();
          break;
        default:
          main.innerHTML = renderHomeView();
      }
    }

    // 1. Home View (Nationwide SD Grade 5 & 6, Ceria & Child-Friendly)
    function renderHomeView() {
      const u = appState.currentUser;
      const totalSchools = appState.regionsAndSchools.length;
      const totalStudents = appState.users.filter(x => x.role === 'siswa').length;
      const totalQuestions = appState.questionBank.length;

      return `
        <!-- Hero Banner -->
        <section class="relative overflow-hidden rounded-3xl bg-gradient-to-br from-brand-indigo via-brand-sky to-cyan-500 text-white p-6 sm:p-10 soft-shadow">
          <div class="relative z-10 grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
            <div class="lg:col-span-7 space-y-4">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white/15 backdrop-blur-xs text-xs font-bold tracking-wide">
                <span>🇮🇩</span>
                <span>SD NEGERI & SWASTA • KELAS 5 & 6 SELURUH INDONESIA</span>
              </div>
              <h1 class="font-display font-bold text-3xl sm:text-5xl leading-tight">
                SISWA SMART SULINGJAR
              </h1>
              <p class="font-display text-lg sm:text-2xl text-amber-200 font-semibold">
                "Kenali Lingkungan Sekolahmu, Ceritakan Pengalamanmu!"
              </p>
              <p class="text-sm sm:text-base text-white/90 max-w-2xl leading-relaxed">
                Platform latihan dan simulasi Survei Lingkungan Belajar yang ramah anak SD. Kenali cara membaca soal, pelajari materi inti, berlatih interaktif, dan coba simulasi pengalaman belajar secara mandiri atau bersama guru pendamping.
              </p>

              <div class="flex flex-wrap gap-3 pt-2">
                <button onclick="navigateTo('simulation')" class="btn-bubbly px-5 py-3 rounded-2xl bg-amber-400 text-slate-950 font-bold text-sm shadow-lg hover:bg-amber-300">
                  🚀 Mulai Simulasi Survei
                </button>
                <button onclick="navigateTo('practice')" class="btn-bubbly px-5 py-3 rounded-2xl bg-white text-brand-indigo font-bold text-sm shadow-md hover:bg-slate-50">
                  ✏️ Latihan Interaktif
                </button>
                <button onclick="navigateTo('materials')" class="btn-bubbly px-5 py-3 rounded-2xl bg-white/15 border border-white/30 text-white font-bold text-sm hover:bg-white/25">
                  📚 Baca Materi
                </button>
              </div>
            </div>

            <!-- Friendly Child-Safe Illustration Card -->
            <div class="lg:col-span-5">
              <div class="bg-white/95 text-slate-800 rounded-3xl p-5 sm:p-6 shadow-xl">
                <div class="flex items-center justify-between mb-3">
                  <span class="text-xs font-bold uppercase tracking-wider text-brand-indigo">Panduan Singkat Siswa</span>
                  <span class="text-2xl">🌟</span>
                </div>
                <ul class="space-y-3 text-xs sm:text-sm">
                  <li class="flex items-start gap-3">
                    <span class="w-6 h-6 rounded-full bg-sky-100 text-brand-sky font-bold flex items-center justify-center shrink-0">1</span>
                    <span><strong>Baca pelan-pelan</strong> setiap kalimat pertanyaan agar kamu memahami maksudnya.</span>
                  </li>
                  <li class="flex items-start gap-3">
                    <span class="w-6 h-6 rounded-full bg-emerald-100 text-brand-mint font-bold flex items-center justify-center shrink-0">2</span>
                    <span><strong>Ceritakan keadaan sebenarnya</strong> yang kamu alami di sekolah tanpa ragu.</span>
                  </li>
                  <li class="flex items-start gap-3">
                    <span class="w-6 h-6 rounded-full bg-amber-100 text-amber-700 font-bold flex items-center justify-center shrink-0">3</span>
                    <span><strong>Latihan & simulasi aman</strong> sebagai media belajar mandiri, bukan sistem survei resmi.</span>
                  </li>
                </ul>

                <div class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between text-xs">
                  ${u
                    ? `<span class="font-semibold text-emerald-700">✓ Aktif: ${escapeHtml(u.name)} (${escapeHtml(u.namaSekolah)})</span>`
                    : `<button onclick="openAuthModal('register')" class="font-bold text-brand-indigo hover:underline">Daftar identitas sekolahmu →</button>`
                  }
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- Quick Stats Strip -->
        <section class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4 mt-6">
          <div class="bg-white rounded-2xl p-4 sm:p-5 border border-slate-200/80 soft-shadow">
            <div class="text-xs font-bold text-slate-400 uppercase">Jenjang Sasaran</div>
            <div class="font-display font-bold text-xl sm:text-2xl text-slate-900 mt-1">SD Kelas 5 & 6</div>
            <p class="text-xs text-slate-500 mt-1">Negeri & Swasta Nasional</p>
          </div>
          <div class="bg-white rounded-2xl p-4 sm:p-5 border border-slate-200/80 soft-shadow">
            <div class="text-xs font-bold text-slate-400 uppercase">Sekolah Terdaftar</div>
            <div class="font-display font-bold text-xl sm:text-2xl text-brand-sky mt-1">${totalSchools}</div>
            <p class="text-xs text-slate-500 mt-1">Dikelola oleh Admin</p>
          </div>
          <div class="bg-white rounded-2xl p-4 sm:p-5 border border-slate-200/80 soft-shadow">
            <div class="text-xs font-bold text-slate-400 uppercase">Akun Terdaftar</div>
            <div class="font-display font-bold text-xl sm:text-2xl text-brand-mint mt-1">${totalStudents} Siswa</div>
            <p class="text-xs text-slate-500 mt-1">Termasuk Guru & Admin</p>
          </div>
          <div class="bg-white rounded-2xl p-4 sm:p-5 border border-slate-200/80 soft-shadow">
            <div class="text-xs font-bold text-slate-400 uppercase">Butir Bank Soal</div>
            <div class="font-display font-bold text-xl sm:text-2xl text-brand-indigo mt-1">${totalQuestions} Butir</div>
            <p class="text-xs text-slate-500 mt-1">Latihan & Simulasi</p>
          </div>
        </section>

        <!-- Core Feature Cards -->
        <section class="mt-8">
          <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-2 mb-4">
            <div>
              <h2 class="font-display font-bold text-xl sm:text-2xl text-slate-900">Fitur Utama Pembelajaran & Simulasi</h2>
              <p class="text-xs sm:text-sm text-slate-500">Pilih menu sesuai kebutuhan belajarmu atau peran pendampingan.</p>
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
            ${renderFeatureCard('📘', 'Pengenalan Sulingjar', 'Pahami tujuan, topik, dan cara menjawab pertanyaan dengan nyaman.', 'intro', 'sky')}
            ${renderFeatureCard('📚', 'Materi Pembelajaran', 'Ringkasan materi iklim keamanan, kebhinekaan, dan suasana belajar.', 'materials', 'indigo')}
            ${renderFeatureCard('✏️', 'Latihan Interaktif', 'Asah pemahaman membaca dan sikap positif di lingkungan sekolah.', 'practice', 'mint')}
            ${renderFeatureCard('📝', 'Simulasi Survei', 'Latihan mengisi pertanyaan pengalaman belajar secara mandiri.', 'simulation', 'amber')}
          </div>
        </section>

        <!-- Role Access & Independence Banner -->
        <section class="mt-8 grid grid-cols-1 lg:grid-cols-3 gap-4">
          <div class="bg-white rounded-2xl p-5 border border-slate-200/80 soft-shadow flex flex-col justify-between">
            <div>
              <span class="inline-block px-2.5 py-1 rounded-lg bg-sky-100 text-brand-sky text-xs font-bold mb-2">Peran Siswa</span>
              <h3 class="font-display font-bold text-lg text-slate-900">Belajar & Simulasi Mandiri</h3>
              <p class="text-xs sm:text-sm text-slate-600 mt-1">Siswa kelas 5 dan 6 dapat membaca materi, berlatih soal, mencoba simulasi, dan melihat rekap aktivitasnya.</p>
            </div>
            <button onclick="navigateTo('simulation')" class="mt-4 w-full py-2.5 rounded-xl bg-sky-50 text-brand-sky font-bold text-xs hover:bg-sky-100 transition">Buka Ruang Siswa →</button>
          </div>

          <div class="bg-white rounded-2xl p-5 border border-slate-200/80 soft-shadow flex flex-col justify-between">
            <div>
              <span class="inline-block px-2.5 py-1 rounded-lg bg-emerald-100 text-brand-mint text-xs font-bold mb-2">Peran Guru Pendamping</span>
              <h3 class="font-display font-bold text-lg text-slate-900">Pantau Latihan & Bank Soal</h3>
              <p class="text-xs sm:text-sm text-slate-600 mt-1">Guru dapat memantau aktivitas siswa sekolahnya, menambah/mengedit soal latihan & simulasi, dan melihat rekap.</p>
            </div>
            <button onclick="${u?.role === 'guru' ? `navigateTo('teacher')` : `openAuthModal('login')`}" class="mt-4 w-full py-2.5 rounded-xl bg-emerald-50 text-brand-mint font-bold text-xs hover:bg-emerald-100 transition">Masuk Dashboard Guru →</button>
          </div>

          <div class="bg-white rounded-2xl p-5 border border-slate-200/80 soft-shadow flex flex-col justify-between">
            <div>
              <span class="inline-block px-2.5 py-1 rounded-lg bg-indigo-100 text-brand-indigo text-xs font-bold mb-2">Peran Admin Nasional</span>
              <h3 class="font-display font-bold text-lg text-slate-900">Dashboard Nasional & Master Data</h3>
              <p class="text-xs sm:text-sm text-slate-600 mt-1">Kelola data wilayah & sekolah (Negeri/Swasta), pantau statistik nasional, kelola akun, dan bank soal.</p>
            </div>
            <button onclick="${u?.role === 'admin' ? `navigateTo('admin')` : `openAuthModal('login')`}" class="mt-4 w-full py-2.5 rounded-xl bg-indigo-50 text-brand-indigo font-bold text-xs hover:bg-indigo-100 transition">Masuk Dashboard Admin →</button>
          </div>
        </section>
      `;
    }

    function renderFeatureCard(emoji, title, desc, route, accent) {
      const accents = {
        sky: 'bg-sky-50 text-brand-sky border-sky-100',
        indigo: 'bg-indigo-50 text-brand-indigo border-indigo-100',
        mint: 'bg-emerald-50 text-brand-mint border-emerald-100',
        amber: 'bg-amber-50 text-amber-700 border-amber-100'
      };
      return `
        <div onclick="navigateTo('${route}')" class="cursor-pointer group bg-white rounded-2xl p-5 border border-slate-200/80 soft-shadow hover:-translate-y-1 transition-all flex flex-col justify-between">
          <div>
            <div class="w-12 h-12 rounded-2xl ${accents[accent] || accents.sky} border flex items-center justify-center text-2xl mb-3 group-hover:scale-105 transition-transform">
              ${emoji}
            </div>
            <h3 class="font-display font-bold text-lg text-slate-900">${title}</h3>
            <p class="text-xs sm:text-sm text-slate-600 mt-1.5 leading-relaxed">${desc}</p>
          </div>
          <div class="mt-4 text-xs font-bold text-brand-indigo flex items-center gap-1">
            <span>Buka Menu</span>
            <span class="group-hover:translate-x-1 transition-transform">→</span>
          </div>
        </div>
      `;
    }

    // 2. Pengenalan Sulingjar
    function renderIntroView() {
      return `
        <div class="max-w-4xl mx-auto space-y-6">
          <div class="bg-white rounded-3xl p-6 sm:p-8 border border-slate-200/80 soft-shadow">
            <span class="inline-block px-3 py-1 rounded-full bg-sky-100 text-brand-sky text-xs font-bold mb-3">Pengenalan Sulingjar</span>
            <h1 class="font-display font-bold text-2xl sm:text-3xl text-slate-900">Mengenal Latihan & Simulasi Survei Lingkungan Belajar</h1>
            <p class="text-sm sm:text-base text-slate-600 mt-2 leading-relaxed">
              Survei Lingkungan Belajar (Sulingjar) membahas kondisi dan suasana proses belajar-mengajar serta lingkungan sekolah. Di aplikasi <strong>SISWA SMART SULINGJAR</strong>, siswa kelas 5 dan 6 SD dapat berlatih memahami jenis pertanyaan dan membiasakan diri mengisi refleksi pengalaman belajar secara jujur.
            </p>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mt-6">
              <div class="p-4 rounded-2xl bg-emerald-50/70 border border-emerald-200/70">
                <h2 class="font-display font-bold text-base text-emerald-950 mb-2">Hal yang Perlu Dipahami</h2>
                <ul class="text-xs sm:text-sm text-emerald-900 space-y-2">
                  <li>✓ Pertanyaan pengalaman mencerminkan situasi yang benar-benar kamu alami di sekolah.</li>
                  <li>✓ Tidak ada jawaban yang "harus disamakan" antar siswa karena pengalaman tiap anak berbeda.</li>
                  <li>✓ Membaca soal dengan teliti membantu kamu memilih opsi yang paling sesuai.</li>
                </ul>
              </div>
              <div class="p-4 rounded-2xl bg-amber-50/80 border border-amber-200/80">
                <h2 class="font-display font-bold text-base text-amber-950 mb-2">Batasan & Privasi Platform</h2>
                <ul class="text-xs sm:text-sm text-amber-900 space-y-2">
                  <li>• Platform ini adalah media latihan dan simulasi independen, <strong>bukan aplikasi resmi pemerintah</strong>.</li>
                  <li>• Jawaban simulasi tidak dikirim ke sistem survei resmi mana pun.</li>
                  <li>• Identitas dan aktivitas belajar dijaga privasinya dalam lingkungan pembelajaran.</li>
                </ul>
              </div>
            </div>

            <div class="mt-6 flex flex-wrap gap-3">
              <button onclick="navigateTo('materials')" class="btn-bubbly px-5 py-2.5 rounded-xl bg-brand-indigo text-white text-sm font-bold">Lanjut ke Materi →</button>
              <button onclick="navigateTo('simulation')" class="btn-bubbly px-5 py-2.5 rounded-xl bg-amber-400 text-slate-950 text-sm font-bold">Coba Simulasi Sekarang</button>
            </div>
          </div>
        </div>
      `;
    }

    // 3. Materi Pembelajaran
    function renderMaterialsView() {
      return `
        <div class="space-y-6">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div>
              <h1 class="font-display font-bold text-2xl sm:text-3xl text-slate-900">Materi Pembelajaran Siswa Kelas 5 & 6</h1>
              <p class="text-xs sm:text-sm text-slate-500">Poin-poin penting mengenai lingkungan belajar yang aman, ramah, dan menghargai keberagaman.</p>
            </div>
            <button onclick="navigateTo('practice')" class="btn-bubbly px-4 py-2.5 rounded-xl bg-brand-mint text-white text-xs sm:text-sm font-bold self-start">
              Uji Pemahaman di Latihan →
            </button>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
            ${appState.materials.map((m, idx) => `
              <article class="bg-white rounded-3xl p-6 border border-slate-200/80 soft-shadow flex flex-col justify-between">
                <div>
                  <div class="flex items-center justify-between gap-2 mb-3">
                    <span class="px-3 py-1 rounded-full bg-indigo-50 text-brand-indigo text-xs font-bold">${escapeHtml(m.category)}</span>
                    <span class="text-xs font-semibold text-slate-400">${escapeHtml(m.targetClass)}</span>
                  </div>
                  <h2 class="font-display font-bold text-xl text-slate-900">${idx + 1}. ${escapeHtml(m.title)}</h2>
                  <p class="text-xs sm:text-sm text-slate-600 mt-1.5 leading-relaxed">${escapeHtml(m.summary)}</p>
                  <ul class="mt-4 space-y-2 text-xs sm:text-sm text-slate-700 bg-slate-50 p-4 rounded-2xl border border-slate-100">
                    ${m.points.map(pt => `<li class="flex items-start gap-2"><span class="text-brand-sky font-bold">•</span><span>${escapeHtml(pt)}</span></li>`).join('')}
                  </ul>
                </div>
              </article>
            `).join('')}
          </div>
        </div>
      `;
    }

    // 4. Latihan Interaktif (Concept & comprehension questions with instant feedback)
    function renderPracticeView() {
      const questions = appState.questionBank.filter(q => q.type === 'latihan');
      if (questions.length === 0) {
        return `
          <div class="bg-white rounded-3xl p-8 text-center border border-slate-200 soft-shadow">
            <h2 class="font-display font-bold text-xl text-slate-800">Belum Ada Soal Latihan Tersedia</h2>
            <p class="text-sm text-slate-500 mt-1">Guru atau Admin dapat menambahkan soal latihan melalui dashboard atau bank soal.</p>
          </div>
        `;
      }

      const state = appState.practiceState;
      const idx = Math.min(Math.max(state.currentIndex, 0), questions.length - 1);
      const currentQ = questions[idx];
      const selectedAns = state.answers[currentQ.id];

      // Calculate score when submitted
      let correctCount = 0;
      questions.forEach(q => {
        if (state.answers[q.id] === q.correctIndex) correctCount++;
      });

      return `
        <div class="max-w-3xl mx-auto space-y-5">
          <div class="bg-white rounded-3xl p-5 sm:p-7 border border-slate-200/80 soft-shadow">
            <div class="flex flex-wrap items-center justify-between gap-2 pb-4 border-b border-slate-100">
              <div>
                <span class="text-xs font-bold uppercase tracking-wider text-brand-mint">Latihan Interaktif</span>
                <h1 class="font-display font-bold text-xl sm:text-2xl text-slate-900">Soal ${idx + 1} dari ${questions.length}</h1>
              </div>
              <span class="px-3 py-1 rounded-xl bg-slate-100 text-xs font-bold text-slate-700">${escapeHtml(currentQ.aspect)}</span>
            </div>

            <!-- Progress bar -->
            <div class="w-full h-2.5 bg-slate-100 rounded-full overflow-hidden mt-4">
              <div class="h-full bg-brand-mint transition-all" style="width: ${Math.round(((idx + 1) / questions.length) * 100)}%"></div>
            </div>

            <!-- Question prompt -->
            <div class="mt-6">
              <p class="text-base sm:text-lg font-bold text-slate-900 leading-relaxed">${escapeHtml(currentQ.prompt)}</p>

              <div class="mt-4 space-y-2.5">
                ${currentQ.options.map((opt, optIdx) => {
                  const isPicked = selectedAns === optIdx;
                  let styleClass = 'border-slate-200 hover:border-brand-sky bg-white text-slate-800';
                  if (isPicked && !state.submitted) {
                    styleClass = 'border-brand-sky bg-sky-50 text-sky-950 font-semibold';
                  } else if (state.submitted) {
                    if (optIdx === currentQ.correctIndex) {
                      styleClass = 'border-emerald-500 bg-emerald-50 text-emerald-950 font-semibold';
                    } else if (isPicked && optIdx !== currentQ.correctIndex) {
                      styleClass = 'border-rose-400 bg-rose-50 text-rose-900';
                    }
                  }
                  return `
                    <button type="button" onclick="selectPracticeOption('${currentQ.id}', ${optIdx})" class="w-full text-left p-3.5 sm:p-4 rounded-2xl border-2 transition flex items-center gap-3 ${styleClass}">
                      <span class="w-7 h-7 rounded-xl bg-slate-100 text-slate-700 font-bold text-xs flex items-center justify-center shrink-0">
                        ${String.fromCharCode(65 + optIdx)}
                      </span>
                      <span class="text-xs sm:text-sm flex-1">${escapeHtml(opt)}</span>
                    </button>
                  `;
                }).join('')}
              </div>

              ${state.submitted ? `
                <div class="mt-4 p-3.5 rounded-2xl bg-slate-50 border border-slate-200 text-xs sm:text-sm text-slate-700">
                  <strong>Pembahasan Singkat:</strong> Pilihan <strong>${String.fromCharCode(65 + currentQ.correctIndex)}</strong> paling sesuai dengan prinsip lingkungan belajar yang positif dan saling menghargai.
                </div>
              ` : ''}
            </div>

            <!-- Navigation & Submit -->
            <div class="mt-6 pt-4 border-t border-slate-100 flex flex-wrap items-center justify-between gap-2">
              <button onclick="movePracticeQuestion(-1)" ${idx === 0 ? 'disabled' : ''} class="px-4 py-2.5 rounded-xl border border-slate-300 text-xs sm:text-sm font-bold text-slate-700 disabled:opacity-40 hover:bg-slate-50">
                ← Sebelumnya
              </button>

              <div class="flex items-center gap-2">
                ${idx < questions.length - 1
                  ? `<button onclick="movePracticeQuestion(1)" class="btn-bubbly px-4 py-2.5 rounded-xl bg-brand-sky text-white text-xs sm:text-sm font-bold hover:bg-sky-700">Berikutnya →</button>`
                  : `<button onclick="submitPracticeQuiz()" class="btn-bubbly px-5 py-2.5 rounded-xl bg-brand-mint text-white text-xs sm:text-sm font-bold shadow-md hover:bg-emerald-600">Selesai & Cek Hasil</button>`
                }
              </div>
            </div>

            ${state.submitted ? `
              <div class="mt-5 p-4 rounded-2xl bg-emerald-50 border border-emerald-200 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                <div>
                  <div class="font-display font-bold text-lg text-emerald-950">Skor Latihan: ${correctCount} / ${questions.length} Benar</div>
                  <p class="text-xs text-emerald-800">Aktivitas latihanmu telah tercatat pada rekap belajar.</p>
                </div>
                <button onclick="resetPracticeQuiz()" class="px-4 py-2 rounded-xl bg-white text-emerald-800 border border-emerald-300 text-xs font-bold hover:bg-emerald-100">
                  Ulangi Latihan
                </button>
              </div>
            ` : ''}
          </div>
        </div>
      `;
    }

    function selectPracticeOption(qId, optIdx) {
      appState.practiceState.answers[qId] = optIdx;
      saveState();
      renderCurrentRoute();
    }

    function movePracticeQuestion(delta) {
      const questions = appState.questionBank.filter(q => q.type === 'latihan');
      const next = Math.min(Math.max(appState.practiceState.currentIndex + delta, 0), questions.length - 1);
      appState.practiceState.currentIndex = next;
      saveState();
      renderCurrentRoute();
    }

    function submitPracticeQuiz() {
      const questions = appState.questionBank.filter(q => q.type === 'latihan');
      const answeredCount = questions.filter(q => appState.practiceState.answers[q.id] !== undefined).length;
      if (answeredCount < questions.length) {
        showToast(`Masih ada ${questions.length - answeredCount} soal latihan yang belum dipilih.`, 'warn');
        return;
      }

      let correctCount = 0;
      questions.forEach(q => {
        if (appState.practiceState.answers[q.id] === q.correctIndex) correctCount++;
      });

      appState.practiceState.submitted = true;
      recordActivity('Latihan Interaktif', `${correctCount} / ${questions.length} Benar (${Math.round((correctCount / questions.length) * 100)}%)`);
      saveState();
      renderCurrentRoute();
      showToast('Hasil latihan tersimpan!', 'success');
    }

    function resetPracticeQuiz() {
      appState.practiceState = { currentIndex: 0, answers: {}, submitted: false };
      saveState();
      renderCurrentRoute();
    }

    // 5. Simulasi Survei (Personal experience reflection — NO right/wrong answer key, NO nudging)
    function renderSimulationView() {
      const simQuestions = appState.questionBank.filter(q => q.type === 'simulasi');
      if (simQuestions.length === 0) {
        return `
          <div class="bg-white rounded-3xl p-8 text-center border border-slate-200 soft-shadow">
            <h2 class="font-display font-bold text-xl text-slate-800">Belum Ada Pertanyaan Simulasi Tersedia</h2>
            <p class="text-sm text-slate-500 mt-1">Tambahkan pertanyaan simulasi melalui menu Bank Soal / Dashboard.</p>
          </div>
        `;
      }

      const state = appState.simulationState;
      const idx = Math.min(Math.max(state.currentIndex, 0), simQuestions.length - 1);
      const currentQ = simQuestions[idx];
      const selectedOpt = state.answers[currentQ.id];
      const filledCount = simQuestions.filter(q => state.answers[q.id] !== undefined).length;

      return `
        <div class="max-w-3xl mx-auto space-y-5">
          <!-- Neutral Experience & Privacy Notice -->
          <div class="rounded-2xl bg-amber-50 border border-amber-200 p-4 text-xs sm:text-sm text-amber-950 flex items-start gap-3">
            <span class="text-xl shrink-0">🛡️</span>
            <div>
              <strong>Simulasi Pengalaman Pribadi (Tanpa Kunci Jawaban):</strong> Jawablah berdasarkan keadaan sebenarnya yang kamu alami di sekolah. Tidak ada jawaban benar atau salah pada refleksi pengalaman, dan data simulasi ini tidak dikirim ke sistem survei resmi.
            </div>
          </div>

          <div class="bg-white rounded-3xl p-5 sm:p-7 border border-slate-200/80 soft-shadow">
            <div class="flex flex-wrap items-center justify-between gap-2 pb-4 border-b border-slate-100">
              <div>
                <span class="text-xs font-bold uppercase tracking-wider text-amber-600">Simulasi Survei Lingkungan Belajar</span>
                <h1 class="font-display font-bold text-xl sm:text-2xl text-slate-900">Pertanyaan ${idx + 1} dari ${simQuestions.length}</h1>
              </div>
              <span class="px-3 py-1 rounded-xl bg-amber-50 text-amber-800 border border-amber-200 text-xs font-bold">
                Terisi: ${filledCount}/${simQuestions.length}
              </span>
            </div>

            <div class="w-full h-2.5 bg-slate-100 rounded-full overflow-hidden mt-4">
              <div class="h-full bg-amber-400 transition-all" style="width: ${Math.round(((idx + 1) / simQuestions.length) * 100)}%"></div>
            </div>

            <div class="mt-6">
              <div class="text-xs font-semibold text-slate-400 mb-1">${escapeHtml(currentQ.aspect)}</div>
              <p class="text-base sm:text-lg font-bold text-slate-900 leading-relaxed">${escapeHtml(currentQ.prompt)}</p>

              <div class="mt-4 space-y-2.5">
                ${currentQ.options.map((opt, optIdx) => {
                  const isSelected = selectedOpt === optIdx;
                  return `
                    <button type="button" onclick="selectSimulationOption('${currentQ.id}', ${optIdx})" class="w-full text-left p-3.5 sm:p-4 rounded-2xl border-2 transition flex items-center gap-3 ${
                      isSelected
                        ? 'border-brand-indigo bg-indigo-50/80 text-indigo-950 font-semibold'
                        : 'border-slate-200 hover:border-slate-300 bg-white text-slate-800'
                    }">
                      <span class="w-5 h-5 rounded-full border-2 flex items-center justify-center shrink-0 ${
                        isSelected ? 'border-brand-indigo bg-brand-indigo' : 'border-slate-400'
                      }">
                        ${isSelected ? '<span class="w-2 h-2 rounded-full bg-white"></span>' : ''}
                      </span>
                      <span class="text-xs sm:text-sm flex-1">${escapeHtml(opt)}</span>
                    </button>
                  `;
                }).join('')}
              </div>
            </div>

            <div class="mt-6 pt-4 border-t border-slate-100 flex flex-wrap items-center justify-between gap-2">
              <button onclick="moveSimulationQuestion(-1)" ${idx === 0 ? 'disabled' : ''} class="px-4 py-2.5 rounded-xl border border-slate-300 text-xs sm:text-sm font-bold text-slate-700 disabled:opacity-40 hover:bg-slate-50">
                ← Sebelumnya
              </button>

              <div class="flex items-center gap-2">
                ${idx < simQuestions.length - 1
                  ? `<button onclick="moveSimulationQuestion(1)" class="btn-bubbly px-4 py-2.5 rounded-xl bg-brand-indigo text-white text-xs sm:text-sm font-bold hover:bg-indigo-700">Berikutnya →</button>`
                  : `<button onclick="submitSimulation()" class="btn-bubbly px-5 py-2.5 rounded-xl bg-amber-400 text-slate-950 text-xs sm:text-sm font-bold shadow-md hover:bg-amber-300">Kirim Refleksi Simulasi</button>`
                }
              </div>
            </div>

            ${state.submitted ? `
              <div class="mt-6 p-5 rounded-2xl bg-slate-50 border border-slate-200 space-y-3">
                <div class="flex items-center justify-between gap-2">
                  <h2 class="font-display font-bold text-lg text-slate-900">Ringkasan Refleksi Pengalamanmu</h2>
                  <button onclick="resetSimulation()" class="px-3 py-1.5 rounded-xl bg-white border border-slate-300 text-xs font-bold text-slate-700 hover:bg-slate-100">Mulai Simulasi Baru</button>
                </div>
                <p class="text-xs text-slate-600">
                  Berikut rangkuman pilihan pengalaman yang kamu isikan pada sesi simulasi ini (tanpa penilaian benar/salah):
                </p>
                <div class="space-y-2">
                  ${simQuestions.map((q, i) => {
                    const ansIdx = state.answers[q.id];
                    const ansText = ansIdx !== undefined ? q.options[ansIdx] : 'Belum dijawab';
                    return `
                      <div class="p-3 rounded-xl bg-white border border-slate-200/80 text-xs sm:text-sm">
                        <div class="font-semibold text-slate-800">${i + 1}. ${escapeHtml(q.prompt)}</div>
                        <div class="text-brand-indigo font-medium mt-1">Jawabanmu: ${escapeHtml(ansText)}</div>
                      </div>
                    `;
                  }).join('')}
                </div>
              </div>
            ` : ''}
          </div>
        </div>
      `;
    }

    function selectSimulationOption(qId, optIdx) {
      appState.simulationState.answers[qId] = optIdx;
      saveState();
      renderCurrentRoute();
    }

    function moveSimulationQuestion(delta) {
      const simQuestions = appState.questionBank.filter(q => q.type === 'simulasi');
      const next = Math.min(Math.max(appState.simulationState.currentIndex + delta, 0), simQuestions.length - 1);
      appState.simulationState.currentIndex = next;
      saveState();
      renderCurrentRoute();
    }

    function submitSimulation() {
      const simQuestions = appState.questionBank.filter(q => q.type === 'simulasi');
      const filled = simQuestions.filter(q => appState.simulationState.answers[q.id] !== undefined).length;
      if (filled < simQuestions.length) {
        showToast(`Lengkapi dahulu ${simQuestions.length - filled} pertanyaan simulasi sebelum mengirim.`, 'warn');
        return;
      }

      appState.simulationState.submitted = true;
      recordActivity('Simulasi Survei', `${filled} Pertanyaan Pengalaman Terisi`);
      saveState();
      renderCurrentRoute();
      showToast('Refleksi simulasi berhasil dicatat pada rekap lokal.', 'success');
    }

    function resetSimulation() {
      appState.simulationState = { currentIndex: 0, answers: {}, submitted: false };
      saveState();
      renderCurrentRoute();
    }

    // Record user activity for Recap, Teacher & Admin dashboards
    async function recordActivity(activityType, scoreText) {
      const u = appState.currentUser;
      const defaultSchool = appState.regionsAndSchools[0] || {};
      const now = new Date();
      const pad = n => String(n).padStart(2, '0');
      const timestamp = `${now.getFullYear()}-${pad(now.getMonth() + 1)}-${pad(now.getDate())} ${pad(now.getHours())}:${pad(now.getMinutes())}`;

      const logEntry = {
        id: 'act-' + Date.now(),
        userId: u ? u.id : 'guest',
        userName: u ? u.name : 'Pengunjung Simulasi',
        role: u ? u.role : 'siswa',
        kelas: u?.kelas || '5',
        schoolId: u?.schoolId || defaultSchool.id || 'sch-01',
        provinsi: u?.provinsi || defaultSchool.provinsi || 'Nasional',
        kabkota: u?.kabkota || defaultSchool.kabkota || '-',
        kecamatan: u?.kecamatan || defaultSchool.kecamatan || '-',
        statusSekolah: u?.statusSekolah || defaultSchool.status || 'Negeri',
        namaSekolah: u?.namaSekolah || defaultSchool.namaSekolah || 'Sekolah Umum',
        activityType,
        scoreText,
        timestamp
      };

      appState.activityLogs.unshift(logEntry);
      saveState();
      await syncToSupabaseIfEnabled('activity_logs', logEntry);
    }

    // 6. Rekap Aktivitas
    function renderRecapView() {
      const u = appState.currentUser;
      const logs = u?.role === 'siswa'
        ? appState.activityLogs.filter(l => l.userId === u.id)
        : appState.activityLogs;

      return `
        <div class="space-y-5">
          <div class="bg-white rounded-3xl p-5 sm:p-7 border border-slate-200/80 soft-shadow">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 pb-4 border-b border-slate-100">
              <div>
                <span class="text-xs font-bold uppercase tracking-wider text-brand-sky">Rekap Aktivitas</span>
                <h1 class="font-display font-bold text-2xl text-slate-900">
                  ${u?.role === 'siswa' ? `Riwayat Belajar — ${escapeHtml(u.name)}` : 'Rekap Aktivitas Latihan & Simulasi'}
                </h1>
                <p class="text-xs sm:text-sm text-slate-500">
                  ${u?.role === 'siswa'
                    ? `Sekolah: ${escapeHtml(u.namaSekolah)} (${escapeHtml(u.statusSekolah)}) • Kelas ${escapeHtml(u.kelas || '-')}`
                    : 'Catatan pengerjaan latihan interaktif dan simulasi survei.'}
                </p>
              </div>
              <div class="flex gap-2">
                <button onclick="navigateTo('practice')" class="px-3.5 py-2 rounded-xl bg-emerald-50 text-brand-mint text-xs font-bold hover:bg-emerald-100">+ Latihan</button>
                <button onclick="navigateTo('simulation')" class="px-3.5 py-2 rounded-xl bg-amber-50 text-amber-800 text-xs font-bold hover:bg-amber-100">+ Simulasi</button>
              </div>
            </div>

            <div class="mt-5 overflow-x-auto">
              <table class="w-full text-left border-collapse text-xs sm:text-sm">
                <thead>
                  <tr class="border-b border-slate-200 text-slate-500 text-xs uppercase">
                    <th class="py-3 px-3">Waktu</th>
                    <th class="py-3 px-3">Pengguna</th>
                    <th class="py-3 px-3">Kelas</th>
                    <th class="py-3 px-3">Sekolah & Wilayah</th>
                    <th class="py-3 px-3">Jenis Aktivitas</th>
                    <th class="py-3 px-3">Keterangan</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-100">
                  ${logs.length === 0
                    ? `<tr><td colspan="6" class="py-8 text-center text-slate-400">Belum ada catatan aktivitas. Coba mulai Latihan atau Simulasi Survei!</td></tr>`
                    : logs.map(item => `
                      <tr class="hover:bg-slate-50/80">
                        <td class="py-3 px-3 whitespace-nowrap text-slate-500">${escapeHtml(item.timestamp)}</td>
                        <td class="py-3 px-3 font-semibold text-slate-900">${escapeHtml(item.userName)}</td>
                        <td class="py-3 px-3">${item.kelas ? `Kelas ${escapeHtml(item.kelas)}` : '-'}</td>
                        <td class="py-3 px-3">
                          <div class="font-medium text-slate-800">${escapeHtml(item.namaSekolah)} <span class="text-[11px] px-1.5 py-0.5 rounded bg-slate-100">${escapeHtml(item.statusSekolah)}</span></div>
                          <div class="text-[11px] text-slate-500">${escapeHtml(item.kecamatan)}, ${escapeHtml(item.kabkota)}, ${escapeHtml(item.provinsi)}</div>
                        </td>
                        <td class="py-3 px-3">
                          <span class="px-2.5 py-1 rounded-lg text-xs font-bold ${item.activityType.includes('Simulasi') ? 'bg-amber-100 text-amber-900' : 'bg-emerald-100 text-emerald-900'}">
                            ${escapeHtml(item.activityType)}
                          </span>
                        </td>
                        <td class="py-3 px-3 font-medium text-slate-700">${escapeHtml(item.scoreText)}</td>
                      </tr>
                    `).join('')
                  }
                </tbody>
              </table>
            </div>
          </div>
        </div>
      `;
    }

    // 7. Dashboard Guru (School student activity & editable question bank)
    function renderTeacherDashboardView() {
      const u = appState.currentUser;
      if (!u || (u.role !== 'guru' && u.role !== 'admin')) {
        return renderRestrictedAccess('Dashboard Guru Pendamping', 'guru');
      }

      const schoolLogs = u.role === 'admin'
        ? appState.activityLogs
        : appState.activityLogs.filter(l => l.schoolId === u.schoolId || l.namaSekolah === u.namaSekolah);

      const schoolStudents = u.role === 'admin'
        ? appState.users.filter(x => x.role === 'siswa')
        : appState.users.filter(x => x.role === 'siswa' && x.schoolId === u.schoolId);

      return `
        <div class="space-y-6">
          <div class="bg-white rounded-3xl p-5 sm:p-7 border border-slate-200/80 soft-shadow">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
              <div>
                <span class="inline-block px-3 py-1 rounded-full bg-emerald-100 text-brand-mint text-xs font-bold mb-1">Dashboard Guru Pendamping</span>
                <h1 class="font-display font-bold text-2xl text-slate-900">${escapeHtml(u.name)}</h1>
                <p class="text-xs sm:text-sm text-slate-500">
                  ${escapeHtml(u.namaSekolah)} (${escapeHtml(u.statusSekolah)}) • ${escapeHtml(u.kecamatan)}, ${escapeHtml(u.kabkota)}, ${escapeHtml(u.provinsi)}
                </p>
              </div>
              <div class="flex items-center gap-4 bg-slate-50 px-4 py-3 rounded-2xl border border-slate-200/80">
                <div>
                  <div class="text-[11px] font-bold text-slate-400 uppercase">Siswa Terdaftar</div>
                  <div class="font-display font-bold text-xl text-slate-900">${schoolStudents.length}</div>
                </div>
                <div class="h-8 w-px bg-slate-200"></div>
                <div>
                  <div class="text-[11px] font-bold text-slate-400 uppercase">Aktivitas Tercatat</div>
                  <div class="font-display font-bold text-xl text-brand-mint">${schoolLogs.length}</div>
                </div>
              </div>
            </div>

            <!-- Student Activity Table -->
            <div class="mt-6">
              <h2 class="font-display font-bold text-lg text-slate-900 mb-3">Aktivitas Latihan & Simulasi Siswa</h2>
              <div class="overflow-x-auto">
                <table class="w-full text-left border-collapse text-xs sm:text-sm">
                  <thead>
                    <tr class="border-b border-slate-200 text-slate-500 text-xs uppercase">
                      <th class="py-2.5 px-3">Nama Siswa</th>
                      <th class="py-2.5 px-3">Kelas</th>
                      <th class="py-2.5 px-3">Aktivitas</th>
                      <th class="py-2.5 px-3">Hasil / Catatan</th>
                      <th class="py-2.5 px-3">Waktu</th>
                    </tr>
                  </thead>
                  <tbody class="divide-y divide-slate-100">
                    ${schoolLogs.length === 0
                      ? `<tr><td colspan="5" class="py-6 text-center text-slate-400">Belum ada aktivitas siswa pada cakupan ini.</td></tr>`
                      : schoolLogs.map(l => `
                        <tr>
                          <td class="py-2.5 px-3 font-semibold text-slate-800">${escapeHtml(l.userName)}</td>
                          <td class="py-2.5 px-3">${l.kelas ? `Kelas ${escapeHtml(l.kelas)}` : '-'}</td>
                          <td class="py-2.5 px-3">${escapeHtml(l.activityType)}</td>
                          <td class="py-2.5 px-3">${escapeHtml(l.scoreText)}</td>
                          <td class="py-2.5 px-3 text-slate-500">${escapeHtml(l.timestamp)}</td>
                        </tr>
                      `).join('')
                    }
                  </tbody>
                </table>
              </div>
            </div>
          </div>

          <!-- Editable Question Bank Section -->
          ${renderQuestionBankManagerSection('teacher')}
        </div>
      `;
    }

    // 8. Dashboard Admin Nasional (Nationwide metrics, multi-level filters, school/region master data, user & question bank management)
    function renderAdminDashboardView() {
      const u = appState.currentUser;
      if (!u || u.role !== 'admin') {
        return renderRestrictedAccess('Dashboard Admin Nasional', 'admin');
      }

      // Read filter selections from DOM if already rendered, else default empty ('all')
      const fProv = document.getElementById('adm-filter-prov')?.value || '';
      const fKab = document.getElementById('adm-filter-kab')?.value || '';
      const fKec = document.getElementById('adm-filter-kec')?.value || '';
      const fSch = document.getElementById('adm-filter-sch')?.value || '';

      const matchesFilter = (item) => {
        if (fProv && item.provinsi !== fProv) return false;
        if (fKab && item.kabkota !== fKab) return false;
        if (fKec && item.kecamatan !== fKec) return false;
        if (fSch && item.namaSekolah !== fSch && item.schoolId !== fSch) return false;
        return true;
      };

      const filteredSchools = appState.regionsAndSchools.filter(matchesFilter);
      const negeriCount = filteredSchools.filter(s => s.status === 'Negeri').length;
      const swastaCount = filteredSchools.filter(s => s.status === 'Swasta').length;

      const filteredUsers = appState.users.filter(usr => {
        if (usr.role === 'admin') return !fProv && !fKab && !fKec && !fSch;
        return matchesFilter(usr);
      });

      const studentsFiltered = filteredUsers.filter(usr => usr.role === 'siswa');
      const k5Count = studentsFiltered.filter(s => String(s.kelas) === '5').length;
      const k6Count = studentsFiltered.filter(s => String(s.kelas) === '6').length;

      const filteredActivities = appState.activityLogs.filter(matchesFilter);

      // Unique options for filter dropdowns from master data
      const allProvs = [...new Set(appState.regionsAndSchools.map(s => s.provinsi))].sort();
      const allKabs = [...new Set(appState.regionsAndSchools.filter(s => !fProv || s.provinsi === fProv).map(s => s.kabkota))].sort();
      const allKecs = [...new Set(appState.regionsAndSchools.filter(s => (!fProv || s.provinsi === fProv) && (!fKab || s.kabkota === fKab)).map(s => s.kecamatan))].sort();
      const allSchs = [...new Set(appState.regionsAndSchools.filter(s => (!fProv || s.provinsi === fProv) && (!fKab || s.kabkota === fKab) && (!fKec || s.kecamatan === fKec)).map(s => s.namaSekolah))].sort();

      return `
        <div class="space-y-6">
          <!-- National Dashboard Header & Filters -->
          <div class="bg-white rounded-3xl p-5 sm:p-7 border border-slate-200/80 soft-shadow">
            <div class="flex flex-col md:flex-row md:items-center justify-between gap-3 pb-4 border-b border-slate-100">
              <div>
                <span class="inline-block px-3 py-1 rounded-full bg-indigo-100 text-brand-indigo text-xs font-bold mb-1">Dashboard Nasional</span>
                <h1 class="font-display font-bold text-2xl sm:text-3xl text-slate-900">Ringkasan Nasional SISWA SMART SULINGJAR</h1>
                <p class="text-xs sm:text-sm text-slate-500">Pantau sekolah Negeri & Swasta, jumlah pengguna, siswa kelas 5 & 6, serta aktivitas latihan di seluruh Indonesia.</p>
              </div>
              <button onclick="resetAdminFilters()" class="px-3.5 py-2 rounded-xl bg-slate-100 text-slate-700 text-xs font-bold hover:bg-slate-200 self-start">
                Reset Filter Wilayah
              </button>
            </div>

            <!-- Filter Bar: Provinsi, Kabupaten/Kota, Kecamatan, Sekolah -->
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3 mt-4 bg-slate-50 p-4 rounded-2xl border border-slate-200/70">
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-500 mb-1">Filter Provinsi</label>
                <select id="adm-filter-prov" onchange="renderCurrentRoute()" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs sm:text-sm bg-white">
                  <option value="">Semua Provinsi</option>
                  ${allProvs.map(p => `<option value="${escapeHtml(p)}" ${fProv === p ? 'selected' : ''}>${escapeHtml(p)}</option>`).join('')}
                </select>
              </div>
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-500 mb-1">Filter Kabupaten/Kota</label>
                <select id="adm-filter-kab" onchange="renderCurrentRoute()" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs sm:text-sm bg-white">
                  <option value="">Semua Kab/Kota</option>
                  ${allKabs.map(k => `<option value="${escapeHtml(k)}" ${fKab === k ? 'selected' : ''}>${escapeHtml(k)}</option>`).join('')}
                </select>
              </div>
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-500 mb-1">Filter Kecamatan</label>
                <select id="adm-filter-kec" onchange="renderCurrentRoute()" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs sm:text-sm bg-white">
                  <option value="">Semua Kecamatan</option>
                  ${allKecs.map(c => `<option value="${escapeHtml(c)}" ${fKec === c ? 'selected' : ''}>${escapeHtml(c)}</option>`).join('')}
                </select>
              </div>
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-500 mb-1">Filter Sekolah</label>
                <select id="adm-filter-sch" onchange="renderCurrentRoute()" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs sm:text-sm bg-white">
                  <option value="">Semua Sekolah</option>
                  ${allSchs.map(s => `<option value="${escapeHtml(s)}" ${fSch === s ? 'selected' : ''}>${escapeHtml(s)}</option>`).join('')}
                </select>
              </div>
            </div>

            <!-- 5 Required National Metrics -->
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-3.5 mt-5">
              <div class="p-4 rounded-2xl bg-sky-50 border border-sky-200/70">
                <div class="text-[11px] font-bold uppercase text-sky-800">Sekolah Terdaftar</div>
                <div class="font-display font-bold text-2xl text-slate-900 mt-1">${filteredSchools.length}</div>
                <div class="text-xs text-slate-600 mt-0.5">Total satuan pendidikan</div>
              </div>

              <div class="p-4 rounded-2xl bg-emerald-50 border border-emerald-200/70">
                <div class="text-[11px] font-bold uppercase text-emerald-800">Negeri & Swasta</div>
                <div class="font-display font-bold text-xl text-slate-900 mt-1">${negeriCount} N / ${swastaCount} S</div>
                <div class="text-xs text-slate-600 mt-0.5">Negeri: ${negeriCount} • Swasta: ${swastaCount}</div>
              </div>

              <div class="p-4 rounded-2xl bg-indigo-50 border border-indigo-200/70">
                <div class="text-[11px] font-bold uppercase text-indigo-800">Jumlah Pengguna</div>
                <div class="font-display font-bold text-2xl text-slate-900 mt-1">${filteredUsers.length}</div>
                <div class="text-xs text-slate-600 mt-0.5">Siswa, Guru & Admin</div>
              </div>

              <div class="p-4 rounded-2xl bg-amber-50 border border-amber-200/70">
                <div class="text-[11px] font-bold uppercase text-amber-800">Siswa Kelas 5 & 6</div>
                <div class="font-display font-bold text-2xl text-slate-900 mt-1">${studentsFiltered.length}</div>
                <div class="text-xs text-slate-600 mt-0.5">Kelas 5: ${k5Count} • Kelas 6: ${k6Count}</div>
              </div>

              <div class="p-4 rounded-2xl bg-purple-50 border border-purple-200/70">
                <div class="text-[11px] font-bold uppercase text-purple-800">Aktivitas Latihan</div>
                <div class="font-display font-bold text-2xl text-slate-900 mt-1">${filteredActivities.length}</div>
                <div class="text-xs text-slate-600 mt-0.5">Latihan & simulasi tercatat</div>
              </div>
            </div>
          </div>

          <!-- Master Data Wilayah & Sekolah Management -->
          <div class="bg-white rounded-3xl p-5 sm:p-7 border border-slate-200/80 soft-shadow">
            <h2 class="font-display font-bold text-xl text-slate-900 mb-1">Kelola Data Wilayah & Sekolah</h2>
            <p class="text-xs sm:text-sm text-slate-500 mb-4">Tambah atau hapus data Provinsi, Kabupaten/Kota, Kecamatan, Nama Sekolah, dan Status (Negeri/Swasta).</p>

            <form onsubmit="handleAddSchool(event)" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-6 gap-2.5 bg-slate-50 p-4 rounded-2xl border border-slate-200/70 mb-5">
              <input type="text" id="new-sch-prov" required placeholder="Provinsi" class="px-3 py-2 rounded-xl border border-slate-300 text-xs sm:text-sm bg-white">
              <input type="text" id="new-sch-kab" required placeholder="Kabupaten/Kota" class="px-3 py-2 rounded-xl border border-slate-300 text-xs sm:text-sm bg-white">
              <input type="text" id="new-sch-kec" required placeholder="Kecamatan" class="px-3 py-2 rounded-xl border border-slate-300 text-xs sm:text-sm bg-white">
              <input type="text" id="new-sch-name" required placeholder="Nama Sekolah" class="px-3 py-2 rounded-xl border border-slate-300 text-xs sm:text-sm bg-white">
              <select id="new-sch-status" required class="px-3 py-2 rounded-xl border border-slate-300 text-xs sm:text-sm bg-white">
                <option value="Negeri">Negeri</option>
                <option value="Swasta">Swasta</option>
              </select>
              <button type="submit" class="btn-bubbly px-4 py-2 rounded-xl bg-brand-sky text-white font-bold text-xs sm:text-sm hover:bg-sky-700">
                + Tambah Sekolah
              </button>
            </form>

            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse text-xs sm:text-sm">
                <thead>
                  <tr class="border-b border-slate-200 text-slate-500 text-xs uppercase">
                    <th class="py-2.5 px-3">Nama Sekolah</th>
                    <th class="py-2.5 px-3">Status</th>
                    <th class="py-2.5 px-3">Kecamatan</th>
                    <th class="py-2.5 px-3">Kabupaten/Kota</th>
                    <th class="py-2.5 px-3">Provinsi</th>
                    <th class="py-2.5 px-3 text-right">Aksi</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-100">
                  ${filteredSchools.map(s => `
                    <tr>
                      <td class="py-2.5 px-3 font-semibold text-slate-900">${escapeHtml(s.namaSekolah)}</td>
                      <td class="py-2.5 px-3">
                        <span class="px-2 py-0.5 rounded-md text-xs font-bold ${s.status === 'Negeri' ? 'bg-emerald-100 text-emerald-900' : 'bg-amber-100 text-amber-900'}">${escapeHtml(s.status)}</span>
                      </td>
                      <td class="py-2.5 px-3">${escapeHtml(s.kecamatan)}</td>
                      <td class="py-2.5 px-3">${escapeHtml(s.kabkota)}</td>
                      <td class="py-2.5 px-3">${escapeHtml(s.provinsi)}</td>
                      <td class="py-2.5 px-3 text-right">
                        <button onclick="deleteSchool('${s.id}')" class="px-2.5 py-1 rounded-lg bg-rose-50 text-brand-coral text-xs font-bold hover:bg-rose-100">Hapus</button>
                      </td>
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>
          </div>

          <!-- User Account Management (Students & Teachers) -->
          <div class="bg-white rounded-3xl p-5 sm:p-7 border border-slate-200/80 soft-shadow">
            <h2 class="font-display font-bold text-xl text-slate-900 mb-1">Kelola Akun Guru & Siswa</h2>
            <p class="text-xs sm:text-sm text-slate-500 mb-4">Daftar akun pengguna yang terdaftar beserta peran, kelas, dan sekolah.</p>

            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse text-xs sm:text-sm">
                <thead>
                  <tr class="border-b border-slate-200 text-slate-500 text-xs uppercase">
                    <th class="py-2.5 px-3">Nama</th>
                    <th class="py-2.5 px-3">Username</th>
                    <th class="py-2.5 px-3">Peran</th>
                    <th class="py-2.5 px-3">Kelas</th>
                    <th class="py-2.5 px-3">Sekolah & Wilayah</th>
                    <th class="py-2.5 px-3 text-right">Aksi</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-100">
                  ${filteredUsers.map(usr => `
                    <tr>
                      <td class="py-2.5 px-3 font-semibold text-slate-900">${escapeHtml(usr.name)}</td>
                      <td class="py-2.5 px-3 text-slate-600">${escapeHtml(usr.username)}</td>
                      <td class="py-2.5 px-3 uppercase text-xs font-bold">${escapeHtml(usr.role)}</td>
                      <td class="py-2.5 px-3">${usr.kelas ? `Kelas ${escapeHtml(usr.kelas)}` : '-'}</td>
                      <td class="py-2.5 px-3">
                        <div>${escapeHtml(usr.namaSekolah)}</div>
                        <div class="text-[11px] text-slate-500">${escapeHtml(usr.kecamatan)}, ${escapeHtml(usr.kabkota)}, ${escapeHtml(usr.provinsi)}</div>
                      </td>
                      <td class="py-2.5 px-3 text-right">
                        ${usr.role !== 'admin'
                          ? `<button onclick="deleteUserAccount('${usr.id}')" class="px-2.5 py-1 rounded-lg bg-rose-50 text-brand-coral text-xs font-bold hover:bg-rose-100">Hapus</button>`
                          : `<span class="text-xs text-slate-400">Utama</span>`
                        }
                      </td>
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>
          </div>

          <!-- Editable Question Bank -->
          ${renderQuestionBankManagerSection('admin')}

          <!-- Supabase Configuration Helper for Deployment -->
          <div class="bg-white rounded-3xl p-5 sm:p-7 border border-slate-200/80 soft-shadow">
            <h2 class="font-display font-bold text-xl text-slate-900 mb-1">Pengaturan Koneksi Database Supabase (Opsional)</h2>
            <p class="text-xs sm:text-sm text-slate-500 mb-4">
              Untuk deployment produksi di GitHub & Vercel, masukkan URL dan Anon Key proyek Supabase Anda agar data tersimpan ke database online.
            </p>
            <form onsubmit="handleSaveSupabaseConfig(event)" class="grid grid-cols-1 md:grid-cols-3 gap-3">
              <input type="url" id="sb-url" value="${escapeHtml(appState.supabaseConfig?.url || '')}" placeholder="https://xxxx.supabase.co" class="px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs sm:text-sm">
              <input type="password" id="sb-key" value="${escapeHtml(appState.supabaseConfig?.anonKey || '')}" placeholder="Supabase Anon Key" class="px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs sm:text-sm">
              <div class="flex items-center gap-2">
                <label class="flex items-center gap-2 text-xs font-semibold text-slate-700 cursor-pointer">
                  <input type="checkbox" id="sb-enabled" ${appState.supabaseConfig?.enabled ? 'checked' : ''} class="rounded">
                  <span>Aktifkan Sinkronisasi</span>
                </label>
                <button type="submit" class="ml-auto btn-bubbly px-4 py-2.5 rounded-xl bg-brand-indigo text-white text-xs sm:text-sm font-bold hover:bg-indigo-700">
                  Simpan
                </button>
              </div>
            </form>
          </div>
        </div>
      `;
    }

    function renderQuestionBankManagerSection(actorRole) {
      return `
        <div class="bg-white rounded-3xl p-5 sm:p-7 border border-slate-200/80 soft-shadow">
          <h2 class="font-display font-bold text-xl text-slate-900 mb-1">Kelola Bank Soal (Latihan & Simulasi)</h2>
          <p class="text-xs sm:text-sm text-slate-500 mb-4">
            Tambah atau hapus butir soal. Untuk pertanyaan <strong>Simulasi Pengalaman</strong>, gunakan pilihan netral tanpa kunci jawaban atau arahan jawaban tertentu.
          </p>

          <form onsubmit="handleAddQuestion(event)" class="bg-slate-50 p-4 rounded-2xl border border-slate-200/70 space-y-3 mb-5">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Jenis Butir</label>
                <select id="qb-type" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs sm:text-sm bg-white">
                  <option value="latihan">Latihan Interaktif (Dengan Kunci Konsep)</option>
                  <option value="simulasi">Simulasi Pengalaman (Netral, Tanpa Kunci)</option>
                </select>
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Aspek / Topik</label>
                <input type="text" id="qb-aspect" required placeholder="Contoh: Suasana Kelas / Kebhinekaan" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs sm:text-sm bg-white">
              </div>
            </div>

            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Pertanyaan</label>
              <input type="text" id="qb-prompt" required placeholder="Tulis pertanyaan yang ramah untuk siswa kelas 5 & 6 SD" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs sm:text-sm bg-white">
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
              <input type="text" id="qb-opt-0" required placeholder="Pilihan A" class="px-3 py-2 rounded-xl border border-slate-300 text-xs sm:text-sm bg-white">
              <input type="text" id="qb-opt-1" required placeholder="Pilihan B" class="px-3 py-2 rounded-xl border border-slate-300 text-xs sm:text-sm bg-white">
              <input type="text" id="qb-opt-2" required placeholder="Pilihan C" class="px-3 py-2 rounded-xl border border-slate-300 text-xs sm:text-sm bg-white">
              <input type="text" id="qb-opt-3" required placeholder="Pilihan D" class="px-3 py-2 rounded-xl border border-slate-300 text-xs sm:text-sm bg-white">
            </div>

            <div class="flex flex-wrap items-center justify-between gap-3 pt-1">
              <div class="flex items-center gap-2">
                <label class="text-xs font-semibold text-slate-700">Kunci Jawaban (Khusus Latihan):</label>
                <select id="qb-correct" class="px-3 py-1.5 rounded-xl border border-slate-300 text-xs bg-white">
                  <option value="0">Pilihan A</option>
                  <option value="1">Pilihan B</option>
                  <option value="2">Pilihan C</option>
                  <option value="3">Pilihan D</option>
                </select>
              </div>
              <button type="submit" class="btn-bubbly px-4 py-2 rounded-xl bg-brand-mint text-white font-bold text-xs sm:text-sm hover:bg-emerald-600">
                + Simpan Butir Soal
              </button>
            </div>
          </form>

          <div class="space-y-2.5">
            ${appState.questionBank.map((q, idx) => `
              <div class="p-3.5 rounded-2xl border border-slate-200/80 flex flex-col sm:flex-row sm:items-center justify-between gap-3 bg-white">
                <div class="space-y-1">
                  <div class="flex flex-wrap items-center gap-2">
                    <span class="px-2.5 py-0.5 rounded-md text-xs font-bold ${q.type === 'simulasi' ? 'bg-amber-100 text-amber-900' : 'bg-emerald-100 text-emerald-900'}">
                      ${q.type === 'simulasi' ? 'Simulasi Pengalaman' : 'Latihan Interaktif'}
                    </span>
                    <span class="text-xs text-slate-500 font-semibold">${escapeHtml(q.aspect)}</span>
                  </div>
                  <div class="text-xs sm:text-sm font-bold text-slate-900">${idx + 1}. ${escapeHtml(q.prompt)}</div>
                  <div class="text-xs text-slate-500">Opsi: ${q.options.map(o => escapeHtml(o)).join(' • ')}</div>
                </div>
                <button onclick="deleteQuestion('${q.id}')" class="px-3 py-1.5 rounded-xl bg-rose-50 text-brand-coral text-xs font-bold hover:bg-rose-100 self-start sm:self-center shrink-0">
                  Hapus
                </button>
              </div>
            `).join('')}
          </div>
        </div>
      `;
    }

    function renderRestrictedAccess(title, requiredRole) {
      return `
        <div class="max-w-lg mx-auto bg-white rounded-3xl p-7 text-center border border-slate-200 soft-shadow">
          <div class="text-4xl mb-3">🔐</div>
          <h1 class="font-display font-bold text-2xl text-slate-900">${escapeHtml(title)}</h1>
          <p class="text-sm text-slate-600 mt-2">
            Silakan masuk menggunakan akun dengan peran <strong>${escapeHtml(requiredRole.toUpperCase())}</strong> untuk mengakses halaman ini.
          </p>
          <button onclick="openAuthModal('login')" class="mt-5 btn-bubbly px-5 py-2.5 rounded-xl bg-brand-indigo text-white text-sm font-bold">
            Masuk Akun
          </button>
        </div>
      `;
    }

    // Admin & Question Bank CRUD Actions
    function resetAdminFilters() {
      ['adm-filter-prov', 'adm-filter-kab', 'adm-filter-kec', 'adm-filter-sch'].forEach(id => {
        const el = document.getElementById(id);
        if (el) el.value = '';
      });
      renderCurrentRoute();
    }

    async function handleAddSchool(e) {
      e.preventDefault();
      const provinsi = document.getElementById('new-sch-prov').value.trim();
      const kabkota = document.getElementById('new-sch-kab').value.trim();
      const kecamatan = document.getElementById('new-sch-kec').value.trim();
      const namaSekolah = document.getElementById('new-sch-name').value.trim();
      const status = document.getElementById('new-sch-status').value;

      const newSch = {
        id: 'sch-' + Date.now(),
        provinsi,
        kabkota,
        kecamatan,
        namaSekolah,
        status
      };

      appState.regionsAndSchools.push(newSch);
      saveState();
      await syncToSupabaseIfEnabled('schools', newSch);
      showToast(`Sekolah "${namaSekolah}" berhasil ditambahkan.`, 'success');
      renderCurrentRoute();
    }

    function deleteSchool(id) {
      appState.regionsAndSchools = appState.regionsAndSchools.filter(s => s.id !== id);
      saveState();
      showToast('Data sekolah dihapus.', 'info');
      renderCurrentRoute();
    }

    function deleteUserAccount(id) {
      if (appState.currentUser?.id === id) {
        showToast('Tidak dapat menghapus akun yang sedang aktif digunakan.', 'warn');
        return;
      }
      appState.users = appState.users.filter(u => u.id !== id);
      saveState();
      showToast('Akun pengguna dihapus.', 'info');
      renderCurrentRoute();
    }

    async function handleAddQuestion(e) {
      e.preventDefault();
      const type = document.getElementById('qb-type').value;
      const aspect = document.getElementById('qb-aspect').value.trim();
      const prompt = document.getElementById('qb-prompt').value.trim();
      const options = [
        document.getElementById('qb-opt-0').value.trim(),
        document.getElementById('qb-opt-1').value.trim(),
        document.getElementById('qb-opt-2').value.trim(),
        document.getElementById('qb-opt-3').value.trim()
      ];
      const correctIndex = parseInt(document.getElementById('qb-correct').value, 10) || 0;

      const newQ = {
        id: (type === 'simulasi' ? 's-' : 'q-') + Date.now(),
        type,
        aspect,
        prompt,
        options,
        ...(type === 'latihan' ? { correctIndex } : {})
      };

      appState.questionBank.push(newQ);
      saveState();
      await syncToSupabaseIfEnabled('question_bank', newQ);
      showToast('Butir soal baru berhasil disimpan ke bank soal.', 'success');
      renderCurrentRoute();
    }

    function deleteQuestion(id) {
      appState.questionBank = appState.questionBank.filter(q => q.id !== id);
      saveState();
      showToast('Butir soal dihapus.', 'info');
      renderCurrentRoute();
    }

    function handleSaveSupabaseConfig(e) {
      e.preventDefault();
      appState.supabaseConfig = {
        url: document.getElementById('sb-url').value.trim(),
        anonKey: document.getElementById('sb-key').value.trim(),
        enabled: document.getElementById('sb-enabled').checked
      };
      saveState();
      showToast('Pengaturan Supabase diperbarui.', 'success');
    }

    // Initialize Application on Load
    window.addEventListener('DOMContentLoaded', () => {
      document.getElementById('footer-year').textContent = new Date().getFullYear();
      updateDbStatusBadge();
      updateHeaderUI();
      renderCurrentRoute();
    });
  </script>
</body>
</html>
