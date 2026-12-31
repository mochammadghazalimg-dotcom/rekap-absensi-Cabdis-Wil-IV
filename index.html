<!DOCTYPE html>
<html lang="id">
<head>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/PapaParse/5.4.1/papaparse.min.js"></script>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Sistem Rekap Absensi & Indisipliner - Cabdin Wil IV</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" />
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/sweetalert2@11"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>

    <style>
        body { font-family: 'Inter', sans-serif; background-color: #f8fafc; }
        .sidebar-link { transition: all 0.3s ease; cursor: pointer; }
        .sidebar-link:hover, .sidebar-link.active { background-color: #1e40af; border-left: 4px solid #60a5fa; }
        .glass-card { background: rgba(255, 255, 255, 0.95); box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1); border-radius: 12px; }
        .clickable-row { cursor: pointer; transition: background 0.2s; }
        .clickable-row:hover { background-color: #f1f5f9; }
        .card-certificate { background: linear-gradient(135deg, #0f172a 0%, #1e3a8a 100%); border: 3px solid #f59e0b; }
    </style>
</head>
<body class="text-slate-800 flex h-screen overflow-hidden">
<!-- LAYAR LOGIN ADMIN (BACKGROUND UTUH GOOGLE DRIVE & FORM GLASSMORPHISM) -->
<div id="loginPage" class="fixed inset-0 z-50 flex items-center justify-center md:justify-end px-4 md:px-20 overflow-hidden" style="background: url('https://lh3.googleusercontent.com/d/1tWb2X1aZ6Iwv81qO6CZwCdVxK1PlLWAZ') no-repeat center center / cover;">
    
    <!-- Overlay Gelap Halus untuk Menjaga Kontras Form -->
    <div class="absolute inset-0 bg-slate-950/20 pointer-events-none"></div>

    <!-- FORM LOGIN GLASSMORPHISM (POSISI KANAN) -->
    <div class="relative z-10 w-full max-w-md bg-slate-900/40 backdrop-blur-xl border border-white/25 p-8 rounded-[32px] shadow-[0_20px_50px_rgba(0,0,0,0.6)] text-white">
        <div class="mb-6">
            <h2 class="text-xl font-black uppercase tracking-wide text-white">MASUK KE PORTAL PRESENSI</h2>
            <p class="text-xs text-cyan-100/80 mt-1">Selamat datang kembali.</p>
        </div>

        <form onsubmit="handleLoginSubmit(event)" class="space-y-4">
            <div>
                <label class="block text-xs font-semibold text-cyan-100 mb-1.5">Alamat Email / Username Cabdis</label>
                <input type="text" id="loginUsername" required class="w-full px-4 py-3 bg-white/10 border border-white/20 rounded-xl text-sm text-white placeholder-slate-300 focus:outline-none focus:border-cyan-400 focus:ring-2 focus:ring-cyan-400/50 transition-all" placeholder="email@contoh.id atau username">
            </div>

            <div>
                <label class="block text-xs font-semibold text-cyan-100 mb-1.5">Kata Sandi</label>
                <div class="relative">
                    <input type="password" id="loginPassword" required class="w-full px-4 py-3 bg-white/10 border border-white/20 rounded-xl text-sm text-white placeholder-slate-300 focus:outline-none focus:border-cyan-400 focus:ring-2 focus:ring-cyan-400/50 transition-all pr-10" placeholder="••••••••">
                    <button type="button" onclick="togglePasswordVisibility()" class="absolute right-3 top-3.5 text-slate-300 hover:text-white">
                        <i id="passEyeIcon" class="fa-regular fa-eye text-sm"></i>
                    </button>
                </div>
            </div>

            <div class="flex items-center justify-between text-xs pt-1">
                <label class="flex items-center gap-2 cursor-pointer text-cyan-100/90 hover:text-white">
                    <input type="checkbox" id="loginRemember" class="rounded border-white/30 bg-white/10 text-cyan-500 focus:ring-0">
                    <span>Ingat Saya</span>
                </label>
                <a href="#" onclick="Swal.fire('Info Lupa Password', 'Silakan hubungi Administrator Sistem Cabdin Wil IV untuk mereset kata sandi Anda.', 'info')" class="text-cyan-300 font-medium hover:underline">Lupa kata sandi?</a>
            </div>

            <button type="submit" id="btnLoginSubmit" class="w-full py-3.5 bg-gradient-to-r from-cyan-600 to-teal-500 hover:from-cyan-500 hover:to-teal-400 text-white font-bold rounded-xl shadow-lg transition-all flex items-center justify-center gap-2 mt-2 tracking-wide uppercase text-sm">
                <span>MASUK</span>
            </button>
        </form>

        <div class="mt-6 text-center">
            <p class="text-xs text-slate-300 mb-3">atau masuk dengan</p>
            <div class="flex justify-center gap-4">
                <button type="button" onclick="Swal.fire('Fitur SSO', 'Fitur masuk dengan Google disiapkan untuk versi integrasi domain.', 'info')" class="w-11 h-11 rounded-xl bg-white/10 border border-white/20 flex items-center justify-center text-white hover:bg-white/20 transition-all shadow-md">
                    <i class="fa-brands fa-google text-lg"></i>
                </button>
                <button type="button" onclick="Swal.fire('Fitur SSO', 'Fitur masuk dengan Microsoft disiapkan untuk versi integrasi domain.', 'info')" class="w-11 h-11 rounded-xl bg-white/10 border border-white/20 flex items-center justify-center text-white hover:bg-white/20 transition-all shadow-md">
                    <i class="fa-brands fa-windows text-lg"></i>
                </button>
                <button type="button" onclick="Swal.fire('Fitur SSO', 'Fitur masuk akun Pegawai disiapkan untuk portal mandiri.', 'info')" class="w-11 h-11 rounded-xl bg-white/10 border border-white/20 flex items-center justify-center text-white hover:bg-white/20 transition-all shadow-md">
                    <i class="fa-solid fa-address-card text-lg"></i>
                </button>
            </div>
        </div>

        <div class="mt-6 text-center text-xs text-slate-300 border-t border-white/15 pt-4">
            Baru di Portal Presensi? <a href="#" onclick="Swal.fire('Buat Akun', 'Pendaftaran akun baru wajib melalui MOCHD GHAZALI.', 'info')" class="text-cyan-300 font-bold hover:underline">Buat Akun Baru.</a>
        </div>
    </div>
</div>

    <!-- Sidebar Navigasi -->
    <aside class="w-64 bg-slate-900 text-white flex flex-col shadow-2xl z-20">
        <div class="p-6 flex flex-col items-center justify-center border-b border-slate-700 text-center">
            <div class="w-16 h-16 bg-white/10 rounded-full flex items-center justify-center mb-2 p-1 border border-blue-400/30 drop-shadow-md">
                  <img src="https://plain-apac-prod-public.komododecks.com/202611/06/fHCU5HC2oCy4uHPWxRuw/image.jpg" class="w-full h-full object-contain" alt="Logo Cabdis Wil IV">
            </div>
            <h1 class="text-lg font-bold tracking-wider uppercase text-blue-400">Cabdis Wil. IV</h1>
            <p class="text-xs text-slate-400">Rekap Absensi Satuan Pendidikan</p>
        </div>
        <nav class="flex-1 mt-6">
            <ul class="space-y-1">
                <li><a onclick="switchView('dashboard')" id="nav-dashboard" class="sidebar-link active flex items-center py-3 px-6 text-sm font-medium"><i class="fa-solid fa-chart-line w-6 text-center mr-3"></i> Dashboard Utama</a></li>
                <li><a onclick="switchView('dataPegawai')" id="nav-dataPegawai" class="sidebar-link flex items-center py-3 px-6 text-sm font-medium"><i class="fa-solid fa-users w-6 text-center mr-3"></i> Data Pegawai</a></li>
                <li><a onclick="switchView('dataSekolah')" id="nav-dataSekolah" class="sidebar-link flex items-center py-3 px-6 text-sm font-medium"><i class="fa-solid fa-school w-6 text-center mr-3"></i> Data Sekolah</a></li>
                <li><a onclick="switchView('rekapAbsen')" id="nav-rekapAbsen" class="sidebar-link flex items-center py-3 px-6 text-sm font-medium"><i class="fa-solid fa-calendar-check w-6 text-center mr-3"></i> Rekap Absen</a></li>
                <li><a onclick="switchView('laporanIndisipliner')" id="nav-laporanIndisipliner" class="sidebar-link flex items-center py-3 px-6 text-sm font-medium"><i class="fa-solid fa-user-xmark w-6 text-center mr-3"></i> Lap. Indisipliner</a></li>
                <li><a onclick="switchView('editAbsensi')" id="nav-editAbsensi" class="sidebar-link flex items-center py-3 px-6 text-sm font-medium"><i class="fa-solid fa-pen-to-square w-6 text-center mr-3"></i> Edit Absensi</a></li>
                <li>
                    <a onclick="switchView('hapusPresensi')" id="nav-hapusPresensi" class="sidebar-link flex items-center py-3 px-6 text-sm font-medium">
                    <i class="fa-solid fa-trash-can w-6 text-center mr-3"></i> Hapus Presensi
                    </a>
                </li>
            </ul>
        </nav>
        <div class="p-4 border-t border-slate-700 flex items-center justify-between gap-2">
            <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-full bg-blue-600 flex items-center justify-center text-white font-bold" id="adminAvatar">AC</div>
                <div>
                    <p class="text-sm font-semibold" id="adminNamaLabel">Admin Cabdin</p>
                    <p class="text-xs text-green-400"><i class="fa-solid fa-circle text-[8px] mr-1"></i> Online</p>
                </div>
            </div>
            <button onclick="prosesLogout()" title="Keluar / Logout" class="p-2 text-slate-400 hover:text-red-400 hover:bg-slate-800 rounded-lg transition-all">
                <i class="fa-solid fa-right-from-bracket text-lg"></i>
            </button>
        </div>
    </aside>

    <!-- Content Area -->
    <main class="flex-1 flex flex-col h-screen overflow-y-auto relative bg-slate-50">
        <header class="bg-white shadow-sm border-b border-slate-200 sticky top-0 z-10 px-8 py-4 flex justify-between items-center">
            <h2 id="page-title" class="text-xl font-bold text-slate-800">Dashboard Utama</h2>
            <div class="flex items-center gap-4 text-sm text-slate-500 font-medium">
                <i class="fa-regular fa-clock text-blue-500"></i>
                <span id="current-time">Waktu memuat...</span>
            </div>
        </header>
        <div id="content-area" class="p-8 w-full h-full"></div>
    </main>

    <script>
      // ==========================================================
// ==========================================================
// KONTROL SESI & TAMPILAN LOGIN ADMIN (AMAN & BEBAS LAYAR PUTIH)
// ==========================================================
function periksaSesiLogin() {
    let sessionUser = localStorage.getItem('cabdin_user_session') || sessionStorage.getItem('cabdin_user_session');
    const loginPage = document.getElementById('loginPage');
    const mainSidebar = document.querySelector('aside');
    const mainContent = document.querySelector('main');

    if (sessionUser) {
        // --- JIKA SUDAH LOGIN ---
        try {
            let uData = JSON.parse(sessionUser);
            let namaEl = document.getElementById('adminNamaLabel');
            let avatarEl = document.getElementById('adminAvatar');
            if (namaEl) namaEl.innerText = uData.nama || 'Admin Cabdin';
            if (avatarEl && uData.nama) {
                let inisial = uData.nama.split(' ').map(n => n[0]).join('').substring(0, 2).toUpperCase();
                avatarEl.innerText = inisial || 'AC';
            }
        } catch(e) {}

        // Tampilkan Dashboard & Sembunyikan Modal Login
        if (loginPage) loginPage.classList.add('hidden');
        if (mainSidebar) mainSidebar.classList.remove('hidden');
        if (mainContent) mainContent.classList.remove('hidden');
    } else {
        // --- JIKA BELUM LOGIN / SETELAH LOGOUT ---
        // Sembunyikan Dashboard & Tampilkan Modal Login
        if (loginPage) loginPage.classList.remove('hidden');
        if (mainSidebar) mainSidebar.classList.add('hidden');
        if (mainContent) mainContent.classList.add('hidden');
    }
}

// Panggil pengecekan login saat window selesai dibuka
window.addEventListener('DOMContentLoaded', () => {
    periksaSesiLogin();
});

function togglePasswordVisibility() {
    const passInput = document.getElementById('loginPassword');
    const eyeIcon = document.getElementById('passEyeIcon');
    if (passInput.type === 'password') {
        passInput.type = 'text';
        eyeIcon.classList.remove('fa-eye');
        eyeIcon.classList.add('fa-eye-slash');
    } else {
        passInput.type = 'password';
        eyeIcon.classList.remove('fa-eye-slash');
        eyeIcon.classList.add('fa-eye');
    }
}

function handleLoginSubmit(e) {
    e.preventDefault();
    const uVal = document.getElementById('loginUsername').value;
    const pVal = document.getElementById('loginPassword').value;
    const isRemember = document.getElementById('loginRemember').checked;
    const btn = document.getElementById('btnLoginSubmit');

    btn.disabled = true;
    btn.innerHTML = '<i class="fa-solid fa-spinner fa-spin mr-2"></i> Memeriksa...';

    if (typeof google !== 'undefined' && google.script && google.script.run) {
        google.script.run
            .withSuccessHandler(function(res) {
                btn.disabled = false;
                btn.innerHTML = '<span>MASUK</span>';

                if (res.status === 'success') {
                    let userStr = JSON.stringify(res.user);
                    if (isRemember) {
                        localStorage.setItem('cabdin_user_session', userStr);
                    } else {
                        sessionStorage.setItem('cabdin_user_session', userStr);
                    }

                    Swal.fire({
                        icon: 'success',
                        title: 'Login Berhasil!',
                        text: `Selamat datang kembali, ${res.user.nama}!`,
                        timer: 1500,
                        showConfirmButton: false
                    }).then(() => {
                        periksaSesiLogin();
                    });
                } else {
                    Swal.fire({
                        icon: 'error',
                        title: 'Gagal Masuk',
                        text: res.message || 'Username atau kata sandi tidak cocok.'
                    });
                }
            })
            .withFailureHandler(function(err) {
                btn.disabled = false;
                btn.innerHTML = '<span>MASUK</span>';
                Swal.fire('Error Database', err.message || 'Gagal terhubung ke Google Apps Script.', 'error');
            })
            .prosesLoginAdmin(uVal, pVal);
    } else {
        // Mode Simulasi Lokal (jika dijalankan tanpa Apps Script)
        btn.disabled = false;
        btn.innerHTML = '<span>MASUK</span>';
        if (uVal === 'admin' && pVal === 'admin123') {
            let uObj = { username: 'admin', nama: 'Admin Cabdin', role: 'Super Admin' };
            localStorage.setItem('cabdin_user_session', JSON.stringify(uObj));
            periksaSesiLogin();
        } else {
            Swal.fire('Gagal Masuk', 'Username: admin & Password: admin123', 'error');
        }
    }
}

function prosesLogout() {
    Swal.fire({
        title: 'Keluar dari Sistem?',
        text: 'Anda harus memasukkan username dan kata sandi kembali untuk masuk.',
        icon: 'question',
        showCancelButton: true,
        confirmButtonColor: '#ef4444',
        cancelButtonColor: '#64748b',
        confirmButtonText: 'Ya, Keluar',
        cancelButtonText: 'Batal'
    }).then((res) => {
        if (res.isConfirmed) {
            // 1. Hapus Sesi Admin
            localStorage.removeItem('cabdin_user_session');
            sessionStorage.removeItem('cabdin_user_session');
            
            // 2. Kosongkan Form Input Login
            let uInp = document.getElementById('loginUsername');
            let pInp = document.getElementById('loginPassword');
            if (uInp) uInp.value = '';
            if (pInp) pInp.value = '';

            // 3. Kembali ke Layar Login Instan Tanpa Reload Layar Putih
            periksaSesiLogin();

            Swal.fire({
                icon: 'success',
                title: 'Berhasil Keluar',
                text: 'Sesi Anda telah diakhiri.',
                timer: 1200,
                showConfirmButton: false
            });
        }
    });
}

        let LIBUR_NASIONAL = []; 
        let defaultSekolah = [
            { id: 1, nama: "SMKN 6 WAJO", npsn: "40303160", kepsek: "Drs. Muhammad, M.Pd", nip: "196801011995031001" },
            { id: 2, nama: "SMAN 9 WAJO", npsn: "40303161", kepsek: "Andi Ahmad, S.Pd", nip: "197202022000031002" },
            { id: 3, nama: "SMAN 3 WAJO", npsn: "40303162", kepsek: "Siti Rahma, M.Si", nip: "197503032005012003" }
        ];

        let dummySekolah = [...defaultSekolah];
        let dummyAbsensi = [];      
        let dummyPegawai = []; 
        let dummyLogHarian = []; 
        let dummyArsip = []; 
        let currentChart = null;
        let currentPieChart = null;

        function updateTime() {
            try {
                const now = new Date();
                const options = { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric', hour: '2-digit', minute:'2-digit' };
                const timeEl = document.getElementById('current-time');
                if(timeEl) timeEl.innerText = now.toLocaleDateString('id-ID', options);
            } catch (e) {}
        }
        setInterval(updateTime, 30000);

        function muatKalenderLiburOtomatis() {
            let tahun = new Date().getFullYear();
            if(typeof google !== 'undefined' && google.script && google.script.run) {
                google.script.run.withSuccessHandler(function(data) {
                    if (data && Array.isArray(data)) LIBUR_NASIONAL = data;
                }).getLiburOtomatisDariGoogle(tahun);
            }
        }

        window.onload = function() {
            periksaSesiLogin();
            updateTime();
            muatKalenderLiburOtomatis();

    const contentArea = document.getElementById('content-area');
    if (contentArea) {
        contentArea.innerHTML = '<div class="text-center mt-20 text-slate-500"><i class="fa-solid fa-spinner fa-spin text-3xl mb-3 text-blue-600"></i><br>Menghubungkan ke Database...</div>';
    }

    if (typeof google !== 'undefined' && google.script && google.script.run) {
        google.script.run
            .withSuccessHandler(function(db) {
                if (db) {
                    if (db.sekolah && db.sekolah.length > 0) dummySekolah = db.sekolah;
                    if (db.absensi && db.absensi.length > 0) dummyAbsensi = db.absensi;
                    if (db.pegawai && db.pegawai.length > 0) dummyPegawai = db.pegawai;
                    if (db.logHarian && db.logHarian.length > 0) dummyLogHarian = db.logHarian;
                    if (db.arsip && db.arsip.length > 0) dummyArsip = db.arsip; 
                }
                switchView('dashboard');
                // Panggil periksaBackupOtomatis SETELAH data database dimuat!
                periksaBackupOtomatis();
            })
            .withFailureHandler(function(err) {
                console.warn("Gagal load DB:", err);
                switchView('dashboard');
            })
            .ambilSemuaDataFromSheet();
    } else {
        switchView('dashboard');
    }
};

function periksaBackupOtomatis() {
    let now = new Date();
    let tglHariIni = now.getDate();

    // Hanya berjalan otomatis pada tanggal 1 s/d 3 di awal bulan berjalan
    if (tglHariIni >= 1 && tglHariIni <= 3) {
        let targetBulan = now.getMonth(); 
        let targetTahun = now.getFullYear();
        if (targetBulan === 0) { targetBulan = 12; targetTahun -= 1; }

        // KUNCI NOTIFIKASI: Jika admin sudah pernah mengonfirmasi/melihat di bulan berjalan, hentikan (notif tidak muncul lagi)
        let notifKey = `backup_notif_seen_${targetTahun}_${targetBulan}`;
        if (localStorage.getItem(notifKey) === 'true') {
            return;
        }

        if (typeof google !== 'undefined' && google.script && google.script.run) {
            let snapshotObj = getDashboardData(targetBulan, targetTahun, true);
            let snapshotJSON = JSON.stringify(snapshotObj);

            google.script.run
                .withSuccessHandler(function(res) {
                    if (res.status === 'success') {
                        localStorage.setItem(notifKey, 'true'); // Tandai notif sudah muncul 1x
                        Swal.fire({ 
                            icon: 'success', 
                            title: 'Backup & Snapshot Otomatis Berhasil', 
                            html: '<b style="color:#166534">Data absensi bulan lalu berhasil dibackup dan Snapshot Dashboard terkunci.</b>', 
                            background: '#dcfce7',
                            confirmButtonText: 'Oke, Mengerti'
                        });
                    } else if (res.status === 'already_backed_up') {
                        localStorage.setItem(notifKey, 'true'); // Jika sudah ter-backup, simpan status agar tidak muncul notif lagi
                    } else if (res.status === 'fail') {
                        localStorage.setItem(notifKey, 'true');
                        Swal.fire({
                            icon: 'error',
                            title: 'Proses Backup Gagal',
                            text: res.message || 'Terjadi kesalahan saat memproses backup data SILAKAN DI CEK DATABASE DAN LAKUKAN BAKCUP MANUAL.',
                            confirmButtonText: 'Oke'
                        });
                    }
                })
                .prosesBackupDanResetBulanan(snapshotJSON, targetBulan, targetTahun);
        }
    }
}

        function backupManual() {
            Swal.fire({
                title: 'Backup & Kosongkan Data',
                text: 'Tindakan ini akan membuat Snapshot Dashboard, membackup data mentah, lalu me-reset sistem ini. Lanjutkan?',
                icon: 'warning',
                showCancelButton: true,
                confirmButtonColor: '#4f46e5',
                cancelButtonColor: '#64748b',
                confirmButtonText: 'Ya, Backup & Reset'
            }).then((result) => {
                if (result.isConfirmed) {
                    Swal.fire({ title: 'Memproses Backup...', html: 'Mengamankan Snapshot & Arsip. Mohon tunggu.', allowOutsideClick: false, didOpen: () => { Swal.showLoading(); } });
                    
                    if (typeof google !== 'undefined' && google.script && google.script.run) {
                        let now = new Date();
                        let targetBulan = now.getMonth(); 
                        let targetTahun = now.getFullYear();
                        if (targetBulan === 0) { targetBulan = 12; targetTahun -= 1; }
                        
                        let snapshotObj = getDashboardData(targetBulan, targetTahun, true);
                        let snapshotJSON = JSON.stringify(snapshotObj);

                        google.script.run
                            .withSuccessHandler(function(res) {
                                if (res.status === 'success') {
                                    Swal.fire({ icon: 'success', title: 'Berhasil!', html: '<b style="color:#166534">Data BERHASIL dibackup ke Sheet & Snapshot tersimpan.</b>', background: '#dcfce7' }).then(() => location.reload());
                                } else if (res.status === 'already_backed_up' || res.status === 'no_data') {
                                    Swal.fire('Info Sistem', res.message, 'info');
                                }
                            })
                            .withFailureHandler(function(err) { Swal.fire('Error Database', err.message, 'error'); })
                            .prosesBackupDanResetBulanan(snapshotJSON, targetBulan, targetTahun);
                    }
                }
            });
        }
        function buildOptionTanggalLengkap(tahun, bulan, includeAllOption = false) {
          const namaHari = ["Minggu", "Senin", "Selasa", "Rabu", "Kamis", "Jumat", "Sabtu"];
          const namaBulanShort = ["Jan", "Feb", "Mar", "Apr", "Mei", "Jun", "Jul", "Ags", "Sep", "Okt", "Nov", "Des"];
          const jumlahHari = new Date(tahun, bulan, 0).getDate();

          let html = includeAllOption
            ? `<option value="ALL">Semua Tanggal (Rekap Bulanan)</option>`
            : `<option value="">-- Pilih Tanggal --</option>`;

          for (let d = 1; d <= jumlahHari; d++) {
            const dt = new Date(tahun, bulan - 1, d);
            const dow = dt.getDay();
            const dateStr = `${tahun}-${String(bulan).padStart(2, '0')}-${String(d).padStart(2, '0')}`;
            const isLiburNas = Array.isArray(LIBUR_NASIONAL) && LIBUR_NASIONAL.includes(dateStr);
            const isWeekend = (dow === 0 || dow === 6);

            let label = `${String(d).padStart(2, '0')} ${namaBulanShort[bulan - 1]} ${tahun} (${namaHari[dow]})`;
            let style = '';

            if (isLiburNas) {
              label += ' - Tanggal Merah';
              style = 'color:#dc2626; font-weight:600;';
            } else if (isWeekend) {
              label += ' - Libur Akhir Pekan';
              style = 'color:#64748b;';
            }

            html += `<option value="${d}" style="${style}">${label}</option>`;
          }
          return html;
        }

        function hitungHariKerjaBulanIni(year, month, maxDay = null) {
            let totalWorkdays = 0;
            let daysInMonth = new Date(year, month, 0).getDate();
            let limitDay = maxDay ? Math.min(maxDay, daysInMonth) : daysInMonth;

            for (let d = 1; d <= limitDay; d++) {
                let dateObj = new Date(year, month - 1, d);
                let dayOfWeek = dateObj.getDay();
                let yyyy = dateObj.getFullYear();
                let mm = String(dateObj.getMonth() + 1).padStart(2, '0');
                let dd = String(dateObj.getDate()).padStart(2, '0');
                let dateString = `${yyyy}-${mm}-${dd}`;
                if (dayOfWeek !== 0 && dayOfWeek !== 6 && !LIBUR_NASIONAL.includes(dateString)) { 
                    totalWorkdays++;
                }
            }
            return totalWorkdays; 
        }

        function switchView(viewId) {
            document.querySelectorAll('.sidebar-link').forEach(el => el.classList.remove('active'));
            const activeNav = document.getElementById('nav-' + viewId);
            if(activeNav) activeNav.classList.add('active');

            const contentArea = document.getElementById('content-area');
            const pageTitle = document.getElementById('page-title');

            if (viewId === 'dashboard') { pageTitle.innerText = "Dashboard Utama"; renderDashboard(contentArea); }
            else if (viewId === 'dataPegawai') { pageTitle.innerText = "Data Pegawai ASN"; renderDataPegawai(contentArea); }
            else if (viewId === 'dataSekolah') { pageTitle.innerText = "Data Sekolah"; renderDataSekolah(contentArea); }
            else if (viewId === 'rekapAbsen') { pageTitle.innerText = "Rekap Absen Sekolah"; renderRekapAbsen(contentArea); }
            else if (viewId === 'laporanIndisipliner') { pageTitle.innerText = "Laporan Indisipliner"; renderLaporan(contentArea); }
            else if (viewId === 'editAbsensi') { pageTitle.innerText = "Edit Absensi ASN"; renderEditAbsensi(contentArea); }
            else if (viewId === 'hapusPresensi') { pageTitle.innerText = "Hapus Presensi"; renderHapusPresensi(contentArea); }
        }

        function goToRekapAbsen(sekolahId) {
            switchView('rekapAbsen');
            setTimeout(() => {
                const filterSelect = document.getElementById('filterSekolah');
                if(filterSelect) { 
                    filterSelect.value = sekolahId; 
                    terapkanFilterAbsen(); 
                }
            }, 100);
        }

        function getDashboardData(bulan, tahun, forceCalculate = false) {
            let now = new Date();
            let currentYear = now.getFullYear();
            let currentMonth = now.getMonth() + 1;
            let todayDate = now.getDate();

            let isCurrentMonth = (bulan === currentMonth && tahun === currentYear);

            if (!forceCalculate) {
                let arsipMatch = dummyArsip.find(a => parseInt(a.bulan) === bulan && parseInt(a.tahun) === tahun);
                if (arsipMatch && arsipMatch.snapshot) {
                    try {
                        let parsed = JSON.parse(arsipMatch.snapshot);
                        if (parsed && parsed.totalPegawai > 0 && parsed.totalSekolah > 0) {
                            return parsed;
                        }
                    } catch(e) {}
                }
            }
            let maxDayLimit = isCurrentMonth ? todayDate : null;
            if (isCurrentMonth) {
                let maxTglTerunggah = 0;
                for (let i = 0; i < dummyLogHarian.length; i++) {
                    let l = dummyLogHarian[i];
                    let lYear = parseInt(l.yyyy);
                    if (lYear < 100) lYear += 2000;
                    if (lYear === tahun && parseInt(l.mm) === bulan && (parseInt(l.hadir) || 0) > 0) {
                        let d = parseInt(l.dd) || 0;
                        if (d > maxTglTerunggah) maxTglTerunggah = d;
                    }
                }
                if (maxTglTerunggah > 0) maxDayLimit = Math.min(maxTglTerunggah, maxDayLimit);
            }
            let hkOtomatis = hitungHariKerjaBulanIni(tahun, bulan, maxDayLimit);

            // Indexing Log_Harian & Rekap_Absen 1 kali jalan (dari 78 juta iterasi -> 35 ribu iterasi)
            let logMapBulanIni = {};
            for (let i = 0; i < dummyLogHarian.length; i++) {
                let l = dummyLogHarian[i];
                let lYear = parseInt(l.yyyy);
                if (lYear < 100) lYear += 2000;
                if (parseInt(l.mm) === bulan && lYear === tahun) {
                    let logNipClean = String(l.nip || '').replace(/['\s]/g, '');
                    if (!logMapBulanIni[logNipClean]) logMapBulanIni[logNipClean] = {};
                    logMapBulanIni[logNipClean][parseInt(l.dd)] = l;
                }
            }

            let absenMap = {};
            for (let i = 0; i < dummyAbsensi.length; i++) {
                let a = dummyAbsensi[i];
                absenMap[String(a.nip || '').replace(/['\s]/g, '')] = a;
            }

            let sekolahLookup = dummySekolah.map(s => ({ id: s.id, nama: s.nama, upper: s.nama.toUpperCase() }));

            let absensiDashboard = [];
            let listPegawaiBaseline = dummyPegawai.length > 0 ? dummyPegawai : dummyAbsensi;

            listPegawaiBaseline.forEach(p => {
                let pNipClean = String(p.nip || '').replace(/['\s]/g, '');
                let logUnikDash = logMapBulanIni[pNipClean];

                const toMenit = (jamStr) => {
                    if (!jamStr || !String(jamStr).includes(':')) return null;
                    let [h, m] = String(jamStr).split(':').map(Number);
                    return (isNaN(h) || isNaN(m)) ? null : (h * 60) + m;
                };

                let totHadir = 0, totTelat = 0, totCepat = 0;
                let totIzin = 0, totCuti = 0, totSakit = 0, totDL = 0;
                let sumDatang = 0, cntDatang = 0, sumPulang = 0, cntPulang = 0;

                if (logUnikDash) {
                    Object.values(logUnikDash).forEach(log => {
                        totHadir += (parseInt(log.hadir) || 0);
                        totTelat += (parseInt(log.terlambatMin) || 0);
                        totCepat += (parseInt(log.cepatPulangMin) || 0);
                        totIzin += (parseInt(log.izin) || 0);
                        totCuti += (parseInt(log.cuti) || 0);
                        totSakit += (parseInt(log.sakit) || 0);
                        totDL += (parseInt(log.dinasLuar) || 0);

                        let mDatang = toMenit(log.jamDatang);
                        if (mDatang !== null) { sumDatang += mDatang; cntDatang++; }
                        let mPulang = toMenit(log.jamPulang);
                        if (mPulang !== null) { sumPulang += mPulang; cntPulang++; }
                    });
                } else {
                    let matchAbsen = absenMap[pNipClean];
                    if (matchAbsen) {
                        totHadir = parseInt(matchAbsen.hadir) || 0;
                        totTelat = parseInt(matchAbsen.terlambatMin) || 0;
                        totCepat = parseInt(matchAbsen.cepatPulangMin) || 0;
                        totIzin = parseInt(matchAbsen.izin) || 0;
                        totCuti = parseInt(matchAbsen.cuti) || 0;
                        totSakit = parseInt(matchAbsen.sakit) || 0;
                        totDL = parseInt(matchAbsen.dinasLuar) || 0;
                    }
                }
                let avgDatang = cntDatang > 0 ? (sumDatang / cntDatang) : 9999;
                let avgPulang = cntPulang > 0 ? (sumPulang / cntPulang) : -1;

                let totalTercatat = totHadir + totIzin + totCuti + totSakit + totDL;
                let tk = hkOtomatis - totalTercatat;
                if (tk < 0) tk = 0;

                let matchSekolah = dummySekolah.find(s => s.nama.toUpperCase().includes((p.sekolah || '').toUpperCase()));
                let idSekolahVal = matchSekolah ? matchSekolah.id : (p.sekolahId || "ALL");

                absensiDashboard.push({
                    nip: p.nip,
                    nama: p.nama,
                    sekolah: p.sekolah || (matchSekolah ? matchSekolah.nama : '-'),
                    sekolahId: idSekolahVal,
                    hadir: totHadir,
                    terlambatMin: totTelat,
                    cepatPulangMin: totCepat,
                    izinSakit: totIzin + totSakit + totCuti,
                    hariKerja: hkOtomatis,
                    tanpaKet: tk,
                    avgDatang: avgDatang,
                    avgPulang: avgPulang
                });
            });

            let totalPegawai = dummyPegawai.length > 0 ? dummyPegawai.length : absensiDashboard.length;
            let totalSekolah = dummySekolah.length;
            let totTerlambatMin = 0, totCepatPulangMin = 0, totIzinSakit = 0, totTanpaKet = 0;

            let schoolStats = dummySekolah.map(s => {
                let pegSekolah = absensiDashboard.filter(a => String(a.sekolahId) === String(s.id) || (a.sekolah || '').toUpperCase().includes(s.nama.toUpperCase()));
                let totalASN = pegSekolah.length;

                let sumTelat = 0, sumCepat = 0, sumTanpaKet = 0, sumHadir = 0;
                pegSekolah.forEach(a => {
                    sumTelat += a.terlambatMin;
                    sumCepat += a.cepatPulangMin;
                    sumTanpaKet += a.tanpaKet;
                    sumHadir += a.hadir;
                });

                return {
                    id: s.id,
                    nama: s.nama,
                    totalASN: totalASN,
                    terlambatMin: sumTelat,
                    cepatPulangMin: sumCepat,
                    tanpaKet: sumTanpaKet,
                    hadir: sumHadir,
                    avgTerlambatMin: 0,
                    avgCepatPulangMin: 0,
                    avgTanpaKet: 0
                };
            });

            absensiDashboard.forEach(absen => {
                totTerlambatMin += parseInt(absen.terlambatMin) || 0;
                totCepatPulangMin += parseInt(absen.cepatPulangMin) || 0;
                totIzinSakit += parseInt(absen.izinSakit) || 0;
                totTanpaKet += parseInt(absen.tanpaKet) || 0;
            });

            schoolStats.forEach(s => {
                if (s.totalASN > 0) {
                    s.avgTanpaKet = parseFloat((s.tanpaKet / s.totalASN).toFixed(1));
                    s.avgTerlambatMin = Math.round(s.terlambatMin / s.totalASN);
                    s.avgCepatPulangMin = Math.round(s.cepatPulangMin / s.totalASN);
                } else {
                    s.avgTanpaKet = 0; s.avgTerlambatMin = 0; s.avgCepatPulangMin = 0;
                }
            });

            let activeSchools = schoolStats.filter(s => s.totalASN > 0);

            // 1. EVALUASI PRESENSI (INDISIPLINER TERBANYAK)
            let top5AlpaSekolah = [...activeSchools].sort((a,b) => b.avgTanpaKet - a.avgTanpaKet || b.avgTerlambatMin - a.avgTerlambatMin).slice(0, 5);
            let top5TerlambatSekolah = [...activeSchools].sort((a,b) => b.avgTerlambatMin - a.avgTerlambatMin || b.avgTanpaKet - a.avgTanpaKet).slice(0, 5);
            let top5CepatPulangSekolah = [...activeSchools].sort((a,b) => b.avgCepatPulangMin - a.avgCepatPulangMin || b.avgTanpaKet - a.avgTanpaKet).slice(0, 5);

            // 2. KEDISIPLINAN TERBAIK (DISIPLIN TINGGI & MEMILIKI RIWAYAT KEHADIRAN)
            // Syarat Mutlak: Sekolah harus memiliki setidaknya 1 kehadiran (hadir > 0)
            let eligibleBestSchools = activeSchools.filter(s => s.hadir > 0);
            if (eligibleBestSchools.length === 0) eligibleBestSchools = [...activeSchools];

            // A. Tanpa Keterangan Terendah: Utamakan Alpa terkecil, tie-breaker total pelanggaran & jumlah ASN terbanyak
            let best5AlpaSekolah = [...eligibleBestSchools].sort((a,b) => {
                if (a.avgTanpaKet !== b.avgTanpaKet) return a.avgTanpaKet - b.avgTanpaKet;
                let totalA = a.avgTerlambatMin + a.avgCepatPulangMin;
                let totalB = b.avgTerlambatMin + b.avgCepatPulangMin;
                if (totalA !== totalB) return totalA - totalB;
                return b.totalASN - a.totalASN;
            }).slice(0, 5);

            // B. Keterlambatan Terendah: Utamakan Alpa terkecil, keterlambatan terkecil, pulang cepat terkecil, baru jumlah ASN terbanyak
            let best5TerlambatSekolah = [...eligibleBestSchools].sort((a,b) => {
                if (a.avgTanpaKet !== b.avgTanpaKet) return a.avgTanpaKet - b.avgTanpaKet;
                if (a.avgTerlambatMin !== b.avgTerlambatMin) return a.avgTerlambatMin - b.avgTerlambatMin;
                if (a.avgCepatPulangMin !== b.avgCepatPulangMin) return a.avgCepatPulangMin - b.avgCepatPulangMin;
                return b.totalASN - a.totalASN;
            }).slice(0, 5);

            // C. Pulang Cepat Terendah: Utamakan Alpa terkecil, pulang cepat terkecil, keterlambatan terkecil, baru jumlah ASN terbanyak
            let best5CepatPulangSekolah = [...eligibleBestSchools].sort((a,b) => {
                if (a.avgTanpaKet !== b.avgTanpaKet) return a.avgTanpaKet - b.avgTanpaKet;
                if (a.avgCepatPulangMin !== b.avgCepatPulangMin) return a.avgCepatPulangMin - b.avgCepatPulangMin;
                if (a.avgTerlambatMin !== b.avgTerlambatMin) return a.avgTerlambatMin - b.avgTerlambatMin;
                return b.totalASN - a.totalASN;
            }).slice(0, 5);

            let candidatesASN = absensiDashboard.filter(a => (parseInt(a.hadir) || 0) > 0);
            if (candidatesASN.length === 0) candidatesASN = [...absensiDashboard];

            let top5ASN = candidatesASN.sort((a, b) => {
                let hA = parseInt(a.hadir)||0; let hB = parseInt(b.hadir)||0;
                let tkA = parseInt(a.tanpaKet)||0; let tkB = parseInt(b.tanpaKet)||0;
                let iA = parseInt(a.izinSakit)||0; let iB = parseInt(b.izinSakit)||0;
                let tA = parseInt(a.terlambatMin)||0; let tB = parseInt(b.terlambatMin)||0;
                let cA = parseInt(a.cepatPulangMin)||0; let cB = parseInt(b.cepatPulangMin)||0;

                if (hB !== hA) return hB - hA;
                if (tkA !== tkB) return tkA - tkB;
                if (iA !== iB) return iA - iB;
                if (tA !== tB) return tA - tB;
                if (cA !== cB) return cA - cB;
                if (a.avgDatang !== b.avgDatang) return a.avgDatang - b.avgDatang;
                return b.avgPulang - a.avgPulang;
            }).slice(0, 5);

            return { totalPegawai, totalSekolah, totTerlambatMin, totCepatPulangMin, totIzinSakit, totTanpaKet, top5ASN, top5AlpaSekolah, top5TerlambatSekolah, top5CepatPulangSekolah, best5AlpaSekolah, best5TerlambatSekolah, best5CepatPulangSekolah, schoolStats };
        }

        function renderDashboard(container) {
            if(!container) return;

            const filterBulanEl = document.getElementById('filterBulanDashboard');
            const filterTahunEl = document.getElementById('filterTahunDashboard');
            
            let now = new Date();
            let currentBulan = filterBulanEl ? parseInt(filterBulanEl.value) : now.getMonth() + 1;
            let currentTahun = filterTahunEl ? parseInt(filterTahunEl.value) : now.getFullYear();

            if (!filterBulanEl && !filterTahunEl) {
                if (now.getDate() <= 7) {
                    currentBulan = now.getMonth();
                    if (currentBulan === 0) { currentBulan = 12; currentTahun -= 1; }
                }
            }

            let namaBulanArr = ["Januari", "Februari", "Maret", "April", "Mei", "Juni", "Juli", "Agustus", "September", "Oktober", "November", "Desember"];
            let optionBulan = namaBulanArr.map((b, idx) => `<option value="${idx + 1}" ${idx + 1 === currentBulan ? 'selected' : ''}>${b}</option>`).join('');
            let tahunList = [2024, 2025, 2026, 2027, 2028, 2029, 2030];
            let optionTahun = tahunList.map(t => `<option value="${t}" ${t === currentTahun ? 'selected' : ''}>${t}</option>`).join('');

            let dash = getDashboardData(currentBulan, currentTahun);
            const labelPeriode = `${namaBulanArr[currentBulan - 1]} ${currentTahun}`;

            container.innerHTML = `
                <div class="flex flex-wrap justify-between items-center mb-6 gap-4">
                    <div class="flex items-center gap-3 bg-white p-3 rounded-lg shadow-sm border border-slate-200">
                        <div class="flex items-center gap-2 text-slate-700">
                            <i class="fa-solid fa-calendar-day text-blue-600"></i><span class="text-sm font-bold">Periode Dashboard:</span>
                        </div>
                        <select id="filterBulanDashboard" onchange="renderDashboard(document.getElementById('content-area'))" class="p-2 border border-slate-300 rounded text-sm w-36 bg-slate-50 font-semibold cursor-pointer hover:border-blue-500">${optionBulan}</select>
                        <select id="filterTahunDashboard" onchange="renderDashboard(document.getElementById('content-area'))" class="p-2 border border-slate-300 rounded text-sm w-24 bg-slate-50 font-semibold cursor-pointer hover:border-blue-500">${optionTahun}</select>
                    </div>
                    <button onclick="backupManual()" class="bg-slate-800 hover:bg-slate-900 text-white px-4 py-3 rounded-lg shadow-md flex items-center gap-2 text-sm font-semibold transition-all">
                        <i class="fa-solid fa-server"></i> Backup & Kosongkan Data Server
                    </button>
                </div>
                
                <div class="grid grid-cols-1 md:grid-cols-4 gap-6 mb-8">
                    <div class="glass-card p-6 border-l-4 border-blue-500 flex items-center">
                        <div class="p-3 rounded-full bg-blue-100 text-blue-600 mr-4"><i class="fa-solid fa-school text-xl"></i></div>
                        <div><p class="text-sm text-slate-500 font-medium">Total Sekolah</p><p class="text-2xl font-bold text-slate-800">${dash.totalSekolah}</p></div>
                    </div>
                    <div class="glass-card p-6 border-l-4 border-emerald-500 flex items-center">
                        <div class="p-3 rounded-full bg-emerald-100 text-emerald-600 mr-4"><i class="fa-solid fa-users text-xl"></i></div>
                        <div><p class="text-sm text-slate-500 font-medium">Pegawai Terekam</p><p class="text-2xl font-bold text-slate-800">${dash.totalPegawai}</p></div>
                    </div>
                    <div class="glass-card p-6 border-l-4 border-orange-500 flex items-center">
                        <div class="p-3 rounded-full bg-orange-100 text-orange-600 mr-4"><i class="fa-solid fa-clock text-xl"></i></div>
                        <div><p class="text-sm text-slate-500 font-medium">Total Keterlambatan</p><p class="text-2xl font-bold text-orange-600">${dash.totTerlambatMin} <span class="text-xs font-normal">Menit</span></p></div>
                    </div>
                    <div class="glass-card p-6 border-l-4 border-red-500 flex items-center">
                        <div class="p-3 rounded-full bg-red-100 text-red-600 mr-4"><i class="fa-solid fa-triangle-exclamation text-xl"></i></div>
                        <div><p class="text-sm text-slate-500 font-medium">Tanpa Keterangan</p><p class="text-2xl font-bold text-red-600">${dash.totTanpaKet} <span class="text-xs font-normal">Hari</span></p></div>
                    </div>
                </div>

                <div class="mb-8">
                    <div class="flex justify-between items-center mb-4">
                        <h3 class="font-bold text-lg text-amber-700 flex items-center"><i class="fa-solid fa-certificate text-yellow-500 text-xl mr-2"></i> Top 5 ASN Teladan Presensi (${labelPeriode})</h3>
                        <span class="text-xs font-semibold bg-amber-100 text-amber-800 px-3 py-1 rounded-full"><i class="fa-solid fa-camera mr-1"></i> Klik ASN untuk Download Kartu</span>
                    </div>
                    <div class="grid grid-cols-1 md:grid-cols-5 gap-4">
                        ${dash.top5ASN.length > 0 ? dash.top5ASN.map((asn, i) => `
                            <div onclick="tampilkanKartuASN('${encodeURIComponent(JSON.stringify(asn))}')" class="glass-card bg-gradient-to-b from-amber-50 to-white border border-amber-200 p-4 rounded-xl flex flex-col items-center text-center clickable-row hover-card relative overflow-hidden">
                                <div class="absolute top-0 right-0 bg-amber-500 text-white text-[10px] font-bold px-2 py-0.5 rounded-bl-lg">#${i+1} TELADAN</div>
                                <div class="w-12 h-12 rounded-full bg-amber-100 border-2 border-amber-400 flex items-center justify-center text-amber-600 mb-2 mt-1"><i class="fa-solid fa-user-check text-xl"></i></div>
                                <p class="font-bold text-xs text-slate-800 truncate w-full" title="${asn.nama}">${asn.nama}</p>
                                <p class="text-[10px] text-slate-500 truncate w-full mb-2">${asn.sekolah}</p>
                                <div class="w-full bg-white p-2 rounded border border-amber-100 text-[10px] grid grid-cols-2 gap-1 text-slate-600">
                                    <div>Hadir: <b class="text-emerald-600">${asn.hadir || 0}</b></div><div>Alpa: <b class="text-slate-800">${asn.tanpaKet || 0}</b></div>
                                    <div class="col-span-2">Keterlambatan: <b class="text-amber-600">${asn.terlambatMin || 0}M</b></div><div class="col-span-2">Cepat Pulang: <b class="text-amber-600">${asn.cepatPulangMin || 0}M</b></div>
                                </div>
                            </div>
                        `).join('') : '<div class="col-span-5 p-4 text-center text-slate-400 glass-card">Belum ada arsip data presensi ASN untuk periode ini.</div>'}
                    </div>
                </div>

                <div class="mb-8">
                    <h3 class="font-bold text-lg text-red-700 flex items-center mb-4"><i class="fa-solid fa-box-archive text-red-600 mr-2"></i> Peringkat Evaluasi Presensi (${labelPeriode})</h3>
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                        <div class="glass-card p-0 overflow-hidden border-t-4 border-red-600">
                            <div class="bg-red-50 p-3 font-semibold text-red-800 text-sm flex items-center justify-between"><span><i class="fa-solid fa-square-full text-red-600 mr-2"></i> Tanpa Ket. Terbanyak</span></div>
                            <ul class="p-2">
                                ${dash.top5AlpaSekolah.map((item, i) => `<li onclick="goToRekapAbsen('${item.id}')" class="flex justify-between items-center p-2.5 text-xs border-b last:border-0 border-slate-100 clickable-row"><div class="truncate font-medium text-slate-700"><span>${i+1}. ${item.nama}</span><span class="text-[10px] text-slate-400 block">${item.totalASN} ASN (${item.tanpaKet} Hari)</span></div><span class="bg-red-100 text-red-700 font-bold px-2 py-0.5 rounded whitespace-nowrap">${item.avgTanpaKet} Hari/ASN</span></li>`).join('')}
                            </ul>
                        </div>
                        <div class="glass-card p-0 overflow-hidden border-t-4 border-orange-500">
                            <div class="bg-orange-50 p-3 font-semibold text-orange-800 text-sm flex items-center justify-between"><span><i class="fa-solid fa-square-full text-orange-500 mr-2"></i> Keterlambatan Terbanyak</span></div>
                            <ul class="p-2">
                                ${dash.top5TerlambatSekolah.map((item, i) => `<li onclick="goToRekapAbsen('${item.id}')" class="flex justify-between items-center p-2.5 text-xs border-b last:border-0 border-slate-100 clickable-row"><div class="truncate font-medium text-slate-700"><span>${i+1}. ${item.nama}</span><span class="text-[10px] text-slate-400 block">${item.totalASN} ASN (${item.terlambatMin} Mnt)</span></div><span class="bg-orange-100 text-orange-700 font-bold px-2 py-0.5 rounded whitespace-nowrap">${item.avgTerlambatMin} Mnt/ASN</span></li>`).join('')}
                            </ul>
                        </div>
                        <div class="glass-card p-0 overflow-hidden border-t-4 border-amber-500">
                            <div class="bg-amber-50 p-3 font-semibold text-amber-800 text-sm flex items-center justify-between"><span><i class="fa-solid fa-square-full text-amber-500 mr-2"></i> Pulang Cepat Terbanyak</span></div>
                            <ul class="p-2">
                                ${dash.top5CepatPulangSekolah.map((item, i) => `<li onclick="goToRekapAbsen('${item.id}')" class="flex justify-between items-center p-2.5 text-xs border-b last:border-0 border-slate-100 clickable-row"><div class="truncate font-medium text-slate-700"><span>${i+1}. ${item.nama}</span><span class="text-[10px] text-slate-400 block">${item.totalASN} ASN (${item.cepatPulangMin} Mnt)</span></div><span class="bg-amber-100 text-amber-700 font-bold px-2 py-0.5 rounded whitespace-nowrap">${item.avgCepatPulangMin} Mnt/ASN</span></li>`).join('')}
                            </ul>
                        </div>
                    </div>
                </div>

                <div class="mb-8">
                    <h3 class="font-bold text-lg text-emerald-700 flex items-center mb-4"><i class="fa-solid fa-trophy text-yellow-500 mr-2"></i> Peringkat Kedisiplinan Terbaik (${labelPeriode})</h3>
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                        <div class="glass-card p-0 overflow-hidden border-t-4 border-emerald-500">
                            <div class="bg-emerald-50 p-3 font-semibold text-emerald-800 text-sm flex items-center justify-between"><span><i class="fa-solid fa-shield-check text-emerald-600 mr-2"></i> Tanpa Ket. Terendah</span></div>
                            <ul class="p-2">
                                ${dash.best5AlpaSekolah.map((item, i) => `<li onclick="goToRekapAbsen('${item.id}')" class="flex justify-between items-center p-2.5 text-xs border-b last:border-0 border-slate-100 clickable-row"><div class="truncate font-medium text-slate-700"><span>${i+1}. ${item.nama}</span><span class="text-[10px] text-slate-400 block">${item.totalASN} ASN</span></div><span class="bg-emerald-100 text-emerald-700 font-bold px-2 py-0.5 rounded whitespace-nowrap">${item.avgTanpaKet} Hari/ASN</span></li>`).join('')}
                            </ul>
                        </div>
                        <div class="glass-card p-0 overflow-hidden border-t-4 border-teal-500">
                            <div class="bg-teal-50 p-3 font-semibold text-teal-800 text-sm flex items-center justify-between"><span><i class="fa-solid fa-user-clock text-teal-600 mr-2"></i> Keterlambatan Terendah</span></div>
                            <ul class="p-2">
                                ${dash.best5TerlambatSekolah.map((item, i) => `<li onclick="goToRekapAbsen('${item.id}')" class="flex justify-between items-center p-2.5 text-xs border-b last:border-0 border-slate-100 clickable-row"><div class="truncate font-medium text-slate-700"><span>${i+1}. ${item.nama}</span><span class="text-[10px] text-slate-400 block">${item.totalASN} ASN</span></div><span class="bg-teal-100 text-teal-700 font-bold px-2 py-0.5 rounded whitespace-nowrap">${item.avgTerlambatMin} Mnt/ASN</span></li>`).join('')}
                            </ul>
                        </div>
                        <div class="glass-card p-0 overflow-hidden border-t-4 border-cyan-500">
                            <div class="bg-cyan-50 p-3 font-semibold text-cyan-800 text-sm flex items-center justify-between"><span><i class="fa-solid fa-person-circle-check text-cyan-600 mr-2"></i> Pulang Cepat Terendah</span></div>
                            <ul class="p-2">
                                ${dash.best5CepatPulangSekolah.map((item, i) => `<li onclick="goToRekapAbsen('${item.id}')" class="flex justify-between items-center p-2.5 text-xs border-b last:border-0 border-slate-100 clickable-row"><div class="truncate font-medium text-slate-700"><span>${i+1}. ${item.nama}</span><span class="text-[10px] text-slate-400 block">${item.totalASN} ASN</span></div><span class="bg-cyan-100 text-cyan-700 font-bold px-2 py-0.5 rounded whitespace-nowrap">${item.avgCepatPulangMin} Mnt/ASN</span></li>`).join('')}
                            </ul>
                        </div>
                    </div>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-3 gap-6 mb-8">
                    <div class="glass-card p-6 lg:col-span-2">
                        <h3 class="font-bold text-slate-700 mb-4">Statistik Indisipliner per Sekolah (${labelPeriode})</h3>
                        <canvas id="barChart" style="max-height: 250px;"></canvas>
                    </div>
                    <div class="glass-card p-6 flex flex-col items-center">
                        <h3 class="font-bold text-slate-700 mb-4 w-full text-left">Rasio Keseluruhan (${labelPeriode})</h3>
                        <div class="relative w-full" style="max-width: 250px;"><canvas id="pieChart"></canvas></div>
                    </div>
                </div>
            `;

            setTimeout(() => {
                try {
                    const ctxBar = document.getElementById('barChart');
                    const ctxPie = document.getElementById('pieChart');

                    if(ctxBar) {
                        if (currentChart) currentChart.destroy();
                        currentChart = new Chart(ctxBar, {
                            type: 'bar',
                            data: {
                                labels: dash.schoolStats.map(s => s.nama || '-'),
                                datasets: [
                                    { label: 'Keterlambatan (Mnt)', data: dash.schoolStats.map(s => s.terlambatMin || 0), backgroundColor: '#f97316' },
                                    { label: 'Cepat Pulang (Mnt)', data: dash.schoolStats.map(s => s.cepatPulangMin || 0), backgroundColor: '#eab308' },
                                    { label: 'Tanpa Ket. (Skala x60)', data: dash.schoolStats.map(s => (s.tanpaKet || 0) * 60), backgroundColor: '#ef4444' }
                                ]
                            },
                            options: { responsive: true, maintainAspectRatio: false, scales: { x: { stacked: false }, y: { beginAtZero: true } } }
                        });
                    }

                    if(ctxPie) {
                        if (currentPieChart) currentPieChart.destroy();
                        let hasData = (dash.totTerlambatMin + dash.totCepatPulangMin + dash.totIzinSakit + dash.totTanpaKet) > 0;
                        let pieData = hasData ? [dash.totTerlambatMin, dash.totCepatPulangMin, dash.totIzinSakit, dash.totTanpaKet] : [0,0,0,1];
                        let pieColor = hasData ? ['#f97316', '#eab308', '#22c55e', '#ef4444'] : ['#e2e8f0','#e2e8f0','#e2e8f0','#e2e8f0'];
                        
                        currentPieChart = new Chart(ctxPie, {
                            type: 'doughnut',
                            data: {
                                labels: ['Keterlambatan (Mnt)', 'Cepat Pulang (Mnt)', 'Izin/Sakit (Hari)', 'Tanpa Ket. (Hari)'],
                                datasets: [{ data: pieData, backgroundColor: pieColor, borderWidth: 0 }]
                            },
                            options: { responsive: true, maintainAspectRatio: true, cutout: '65%', plugins: { legend: { position: 'bottom' } } }
                        });
                    }
                } catch(e) {}
            }, 100);
        }

        function tampilkanKartuASN(asnJsonEncoded) {
    let asn = JSON.parse(decodeURIComponent(asnJsonEncoded));

    // ACCESSS FILTER BULAN & TAHUN AKTIF DARI DASHBOARD
    const filterBulanEl = document.getElementById('filterBulanDashboard');
    const filterTahunEl = document.getElementById('filterTahunDashboard');
    
    let now = new Date();
    let currentBulanIndex = filterBulanEl ? (parseInt(filterBulanEl.value) - 1) : now.getMonth();
    let currentTahun = filterTahunEl ? parseInt(filterTahunEl.value) : now.getFullYear();

    const bulanNames = ["Januari", "Februari", "Maret", "April", "Mei", "Juni", "Juli", "Agustus", "September", "Oktober", "November", "Desember"];
    const namaBulanPenilaian = bulanNames[currentBulanIndex];
    const periodeTeks = `${namaBulanPenilaian} ${currentTahun}`;
    
    // Tanggal TTD Akhir Bulan Sesuai Filter
    const lastDayObj = new Date(currentTahun, currentBulanIndex + 1, 0);
    const lastDayDate = lastDayObj.getDate();
    const ttdTanggal = `Wajo, ${lastDayDate} ${namaBulanPenilaian} ${currentTahun}`;

    const logoSulsel = "https://i.imgur.com/N8da60H.png";

    Swal.fire({
        html: `
            <div id="kartuSertifikatASN" style="background: linear-gradient(135deg, #0f172a 0%, #1e3a8a 50%, #0f172a 100%); padding: 32px; border-radius: 24px; color: white; position: relative; overflow: hidden; border: 2px solid #fbbf24; width: 800px; max-width: 100%; margin: 0 auto; text-align: left; font-family: Arial, sans-serif; box-sizing: border-box;">
        
                  <div style="position: absolute; top: -80px; right: -80px; width: 240px; height: 240px; background: rgba(245, 158, 11, 0.1); border-radius: 50%; filter: blur(40px); pointer-events: none;"></div>
                  <div style="position: absolute; bottom: -80px; left: -80px; width: 240px; height: 240px; background: rgba(59, 130, 246, 0.2); border-radius: 50%; filter: blur(40px); pointer-events: none;"></div>

                  <table style="width: 100%; margin-bottom: 20px; border-bottom: 1px solid rgba(251, 191, 36, 0.3); padding-bottom: 15px; position: relative; z-index: 10;">
                      <tr>
                          <td style="width: 60px; padding-right: 15px;">
                              <div style="width: 56px; height: 56px; background: rgba(255,255,255,0.1); border-radius: 12px; border: 1px solid rgba(251, 191, 36, 0.4); text-align: center; line-height: 56px;">
                                  <img src="${logoSulsel}" alt="Logo Sulsel" crossorigin="anonymous" style="max-height: 44px; display: inline-block; vertical-align: middle;" />
                              </div>
                          </td>
                          <td>
                              <h4 style="color: #fbbf24; font-weight: 900; font-size: 16px; text-transform: uppercase; margin: 0;">CABANG DINAS PENDIDIKAN WIL. IV</h4>
                              <p style="color: #cbd5e1; font-weight: 500; font-size: 12px; margin: 4px 0 0 0;">Absensi Satuan Pendidikan Cabang Dinas Pendidikan Wil. IV</p>
                          </td>
                      </tr>
                  </table>

                  <div style="text-align: center; margin: 10px 0; position: relative; z-index: 10;">
                      <span style="display: inline-block; background: linear-gradient(to right, #f59e0b, #facc15, #f59e0b); color: #020617; font-weight: 900; font-size: 12px; text-transform: uppercase; padding: 6px 20px; border-radius: 50px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); border: 1px solid #fcd34d;">
                          &#9733; ASN TELADAN PRESENSI
                      </span>
                      <p style="color: #fde047; font-weight: 600; font-size: 12px; margin: 10px 0 0 0;">Periode Penilaian: ${periodeTeks}</p>
                  </div>

                  <div style="text-align: center; margin: 20px 0; position: relative; z-index: 10;">
                      <h3 style="font-size: 24px; font-weight: 900; color: #ffffff; margin: 0; text-shadow: 1px 1px 2px rgba(0,0,0,0.5);">${asn.nama || 'ASN'}</h3>
                      <p style="font-size: 14px; color: #fde047; font-family: monospace; margin: 5px 0;">NIP: ${asn.nip}</p>
                      <div style="margin-top: 10px;">
                      <span style="display: inline-block; font-size: 12px; color: #e2e8f0; font-weight: 600; background: rgba(30, 58, 138, 0.6); padding: 6px 16px; border-radius: 12px; border: 1px solid rgba(29, 78, 216, 0.5);">
                          &#127979; ${asn.sekolah || 'Instansi'}
                      </span>
                  </div>
              </div>

              <table style="width: 70%; margin: 20px auto; background: rgba(15, 23, 42, 0.9); border: 1px solid rgba(51, 65, 85, 0.8); border-radius: 16px; position: relative; z-index: 10; text-align: center; border-collapse: collapse;">
                  <tr>
                      <td style="padding: 15px; border-right: 1px solid rgba(51, 65, 85, 0.8); width: 33%;">
                          <p style="font-size: 11px; color: #94a3b8; text-transform: uppercase; font-weight: 700; margin: 0;">Kehadiran</p>
                          <p style="font-weight: 900; color: #34d399; font-size: 16px; margin: 5px 0 0 0;">${asn.hadir || 0} Hari</p>
                      </td>
                      <td style="padding: 15px; border-right: 1px solid rgba(51, 65, 85, 0.8); width: 33%;">
                          <p style="font-size: 11px; color: #94a3b8; text-transform: uppercase; font-weight: 700; margin: 0;">Terlambat</p>
                          <p style="font-weight: 900; color: #fbbf24; font-size: 16px; margin: 5px 0 0 0;">${asn.terlambatMin || 0} Mnt</p>
                      </td>
                      <td style="padding: 15px; width: 33%;">
                          <p style="font-size: 11px; color: #94a3b8; text-transform: uppercase; font-weight: 700; margin: 0;">Tanpa Ket.</p>
                          <p style="font-weight: 900; color: #34d399; font-size: 16px; margin: 5px 0 0 0;">${asn.tanpaKet || 0} Hari</p>
                      </td>
                  </tr>
              </table>

              <table style="width: 100%; margin-top: 25px; border-top: 1px solid #1e293b; padding-top: 15px; position: relative; z-index: 10;">
                  <tr>
                      <td style="vertical-align: bottom; width: 50%;">
                          <p style="color: #fbbf24; font-weight: 700; font-size: 12px; margin: 0;">Cabdin Wilayah IV Wajo-Sidrap</p>
                          <p style="color: #64748b; font-size: 10px; margin: 2px 0 0 0;">Sistem Presensi &amp; Indisipliner Terpadu</p>
                      </td>
                      <td style="text-align: right; vertical-align: bottom; width: 50%;">
                          <p style="color: #cbd5e1; font-size: 12px; font-weight: 600; margin: 0 0 2px 0;">${ttdTanggal}</p>
                          <p style="color: #ffffff; font-size: 12px; font-weight: 700; margin: 0 0 10px 0;">Kepala Cabang Dinas Pendidikan Wil. IV</p>
                    
                          <div style="display: inline-block; background: #ffffff; border-radius: 12px; padding: 8px; border: 1px solid #cbd5e1; text-align: left; margin-bottom: 10px;">
                              <table style="border-collapse: collapse;">
                                  <tr>
                                      <td style="padding-right: 8px;">
                                          <img src="${logoSulsel}" crossorigin="anonymous" style="height: 32px; display: block;" />
                                      </td>
                                      <td>
                                          <p style="font-size: 9px; color: #1e3a8a; font-weight: 900; margin: 0; line-height: 1.2;">Pemerintah Provinsi</p>
                                          <p style="font-size: 10px; color: #0f172a; font-weight: 900; margin: 0; line-height: 1.2;">Sulawesi Selatan</p>
                                          <p style="font-size: 7px; color: #64748b; margin: 2px 0 0 0;">Dokumen ini ditandatangani secara digital</p>
                                      </td>
                                  </tr>
                              </table>
                          </div>

                          <p style="color: #fde047; font-size: 12px; font-weight: 900; margin: 0;">DR. H. SETTARAMING, S.Pd., M.Si</p>
                          <p style="color: #cbd5e1; font-size: 11px; font-family: monospace; margin: 2px 0 0 0;">NIP. 197204031998011001</p>
                      </td>
                  </tr>
              </table>
          </div>
        `,
        showCancelButton: true,
        confirmButtonText: '<i class="fa-solid fa-print mr-1"></i> Cetak / Simpan PDF',
        cancelButtonText: 'Tutup',
        confirmButtonColor: '#f59e0b',
        width: '860px',
        customClass: { popup: 'p-2 rounded-3xl bg-transparent shadow-none' }
    }).then((result) => {
        if (result.isConfirmed) {
            let printContent = document.getElementById('kartuSertifikatASN').outerHTML;
            let iframe = document.createElement('iframe');
            iframe.style.position = 'fixed';
            iframe.style.right = '0';
            iframe.style.bottom = '0';
            iframe.style.width = '0';
            iframe.style.height = '0';
            iframe.style.border = '0';
            document.body.appendChild(iframe);
            
            iframe.contentWindow.document.open();
            iframe.contentWindow.document.write(`
                <!DOCTYPE html>
                <html>
                <head>
                    <title>Sertifikat Presensi - ${asn.nama}</title>
                    <style>
                        @page { 
                            size: A4 landscape; 
                            margin: 1cm; 
                        }
                        * { 
                            box-sizing: border-box !important; 
                            -webkit-print-color-adjust: exact !important; 
                            print-color-adjust: exact !important; 
                        }
                        html, body { 
                            width: 100%; 
                            height: 100%; 
                            margin: 0; 
                            padding: 0; 
                            background-color: #0f172a !important; 
                            display: flex; 
                            justify-content: center; 
                            align-items: center; 
                        }
                        #kartuSertifikatASN { 
                            width: 100% !important; 
                            max-width: 960px !important; 
                            margin: auto !important; 
                            transform: scale(0.95);
                            transform-origin: center center;
                            page-break-inside: avoid !important;
                            break-inside: avoid !important;
                        }
                    </style>
                </head>
                <body>${printContent}</body>
                </html>
            `);
            iframe.contentWindow.document.close();
            
            setTimeout(() => {
                iframe.contentWindow.focus();
                iframe.contentWindow.print();
                setTimeout(() => { document.body.removeChild(iframe); }, 1000);
            }, 500);
        }
    });
}

        function renderDataSekolah(container) {
            if(!container) return;

            container.innerHTML = `
                <div class="glass-card p-6">
                    <div class="flex flex-wrap justify-between items-center mb-6 gap-4">
                        <div>
                            <h3 class="font-bold text-slate-700 text-lg">Master Data Sekolah</h3>
                            <p class="text-xs text-slate-500">Daftar Satuan Pendidikan di bawah Naungan Cabdin Wil. IV</p>
                        </div>
                        <div class="flex gap-2 flex-wrap items-center">
                            <button onclick="downloadTemplateSekolah()" class="bg-emerald-600 hover:bg-emerald-700 text-white px-4 py-2 rounded text-sm font-semibold flex items-center gap-2">
                                <i class="fa-solid fa-download"></i> Template Sekolah
                            </button>
                            <input type="file" id="uploadExcelSekolah" accept=".xlsx, .xls, .csv" class="hidden" onchange="prosesUploadSekolah(event)" />
                            <button onclick="document.getElementById('uploadExcelSekolah').click()" class="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded text-sm font-semibold flex items-center gap-2">
                                <i class="fa-solid fa-file-excel"></i> Unggah Excel/CSV Sekolah
                            </button>
                            <button onclick="tambahSekolahBaru()" class="bg-indigo-600 hover:bg-indigo-700 text-white px-4 py-2 rounded text-sm font-semibold flex items-center gap-2">
                                <i class="fa-solid fa-plus"></i> Tambah Sekolah
                            </button>
                        </div>
                    </div>

                    <div class="overflow-x-auto">
                        <table class="w-full text-left border-collapse">
                            <thead>
                                <tr class="bg-slate-100 text-slate-700 text-xs uppercase font-bold">
                                    <th class="p-3 text-center w-12 border-b">No</th>
                                    <th class="p-3 border-b">Nama Sekolah</th>
                                    <th class="p-3 border-b">NPSN</th>
                                    <th class="p-3 border-b">Kepala Sekolah</th>
                                    <th class="p-3 border-b">NIP Kepsek</th>
                                    <th class="p-3 text-center border-b w-32">Aksi</th>
                                </tr>
                            </thead>
                            <tbody id="bodySekolah"></tbody>
                        </table>
                    </div>
                </div>
            `;
            renderTabelSekolah();
        }

        function renderTabelSekolah() {
            const tbody = document.getElementById('bodySekolah');
            if(!tbody) return;

            if(!dummySekolah || dummySekolah.length === 0) {
                tbody.innerHTML = `<tr><td colspan="6" class="p-6 text-center text-slate-500 text-sm">Belum ada data sekolah. Silakan unggah file Data Sekolah.</td></tr>`;
                return;
            }

            tbody.innerHTML = dummySekolah.map((s, i) => `
                <tr class="border-b border-slate-100 hover:bg-slate-50 text-sm">
                    <td class="p-3 text-center text-slate-500">${i+1}</td>
                    <td class="p-3 font-semibold text-slate-800">${s.nama}</td>
                    <td class="p-3 text-slate-600 font-mono text-xs">${s.npsn || '-'}</td>
                    <td class="p-3 text-slate-700">${s.kepsek || '-'}</td>
                    <td class="p-3 text-slate-500 font-mono text-xs">${s.nip || '-'}</td>
                    <td class="p-3 text-center flex justify-center gap-1">
                        <button onclick="editSekolah('${s.id}')" class="bg-yellow-500 hover:bg-yellow-600 text-white px-2 py-1 rounded text-xs"><i class="fa-solid fa-pen"></i> Edit</button>
                        <button onclick="hapusSekolah('${s.id}')" class="bg-red-500 hover:bg-red-600 text-white px-2 py-1 rounded text-xs"><i class="fa-solid fa-trash"></i> Hapus</button>
                    </td>
                </tr>
            `).join('');
        }

        function hapusSekolah(id) {
            Swal.fire({
                title: 'Hapus Sekolah?',
                text: 'Data sekolah akan dihapus dari sistem.',
                icon: 'warning',
                showCancelButton: true,
                confirmButtonColor: '#ef4444',
                confirmButtonText: 'Ya, Hapus'
            }).then((res) => {
                if(res.isConfirmed) {
                    dummySekolah = dummySekolah.filter(s => String(s.id) !== String(id));
                    if (typeof google !== 'undefined' && google.script && google.script.run) {
                        google.script.run.simpanDataSekolahKeSheet(dummySekolah);
                    }
                    renderDataSekolah(document.getElementById('content-area'));
                    Swal.fire('Terhapus', 'Sekolah berhasil dihapus', 'success');
                }
            });
        }

        function editSekolah(id) {
            let s = dummySekolah.find(x => String(x.id) === String(id));
            if(!s) return;

            Swal.fire({
                title: 'Edit Data Sekolah',
                html: `
                    <div class="flex flex-col gap-3 mt-4 text-left">
                        <input id="swal-nama" class="w-full p-2 border rounded" value="${s.nama}" placeholder="Nama Sekolah">
                        <input id="swal-npsn" class="w-full p-2 border rounded" value="${s.npsn || ''}" placeholder="NPSN">
                        <input id="swal-kepsek" class="w-full p-2 border rounded" value="${s.kepsek || ''}" placeholder="Nama Kepsek">
                        <input id="swal-nip" class="w-full p-2 border rounded" value="${s.nip || ''}" placeholder="NIP Kepsek">
                    </div>
                `,
                showCancelButton: true,
                confirmButtonText: 'Simpan Perubahan',
                preConfirm: () => {
                    return { nama: document.getElementById('swal-nama').value, npsn: document.getElementById('swal-npsn').value, kepsek: document.getElementById('swal-kepsek').value, nip: document.getElementById('swal-nip').value };
                }
            }).then((result) => {
                if (result.isConfirmed && result.value.nama) {
                    s.nama = result.value.nama;
                    s.npsn = result.value.npsn;
                    s.kepsek = result.value.kepsek;
                    s.nip = result.value.nip;

                    if (typeof google !== 'undefined' && google.script && google.script.run) {
                        google.script.run.simpanDataSekolahKeSheet(dummySekolah);
                    }
                    renderDataSekolah(document.getElementById('content-area'));
                    Swal.fire('Berhasil', 'Data sekolah diperbarui', 'success');
                }
            });
        }

        function tambahSekolahBaru() {
            Swal.fire({
                title: 'Tambah Sekolah Manual',
                html: `
                    <div class="flex flex-col gap-3 mt-4 text-left">
                        <input id="swal-nama" class="w-full p-2 border rounded" placeholder="Nama Sekolah">
                        <input id="swal-npsn" class="w-full p-2 border rounded" placeholder="NPSN">
                        <input id="swal-kepsek" class="w-full p-2 border rounded" placeholder="Nama Kepsek">
                        <input id="swal-nip" class="w-full p-2 border rounded" placeholder="NIP Kepsek">
                    </div>
                `,
                showCancelButton: true,
                confirmButtonText: 'Simpan',
                preConfirm: () => {
                    return { nama: document.getElementById('swal-nama').value, npsn: document.getElementById('swal-npsn').value, kepsek: document.getElementById('swal-kepsek').value, nip: document.getElementById('swal-nip').value };
                }
            }).then((result) => {
                if (result.isConfirmed && result.value.nama) {
                    dummySekolah.push({ id: Date.now(), ...result.value });
                    if (typeof google !== 'undefined' && google.script && google.script.run) {
                        google.script.run.simpanDataSekolahKeSheet(dummySekolah);
                    }
                    renderDataSekolah(document.getElementById('content-area'));
                    Swal.fire('Berhasil', 'Sekolah baru ditambahkan', 'success');
                }
            });
        }

        function prosesUploadSekolah(event) {
            const file = event.target.files[0];
            if (!file) return;

            const reader = new FileReader();
            reader.onload = function(e) {
                try {
                    const data = new Uint8Array(e.target.result);
                    const workbook = XLSX.read(data, {type: 'array', cellDates: true});
                    const jsonData = XLSX.utils.sheet_to_json(workbook.Sheets[workbook.SheetNames[0]], {raw: false, dateNF: 'yyyy-mm-dd'});
                    
                    if (jsonData.length > 0) {
                        let count = 0;
                        let ditolakSekolah = [];
                        jsonData.forEach(row => {
                            let keys = Object.keys(row);
                            
                            let keyNama = keys.find(k => k.trim().toLowerCase() === 'nama sekolah' || k.trim().toLowerCase() === 'sekolah');
                            let nama = keyNama ? String(row[keyNama]).trim() : '';
                            if(!nama) return;

                            let keyNPSN = keys.find(k => k.trim().toLowerCase() === 'npsn');
                            let npsn = keyNPSN ? String(row[keyNPSN]).trim() : '-';

                            let keyKepsek = keys.find(k => k.trim().toLowerCase().includes('kepala') || k.trim().toLowerCase().includes('kepsek'));
                            let kepsek = keyKepsek ? String(row[keyKepsek]).trim() : '-';

                            let keyNIP = keys.find(k => k.trim().toLowerCase().includes('nip'));
                            let nip = keyNIP ? String(row[keyNIP]).trim() : '-';

                            let nipClean = nip === '-' ? '-' : (nip.replace(/^'+/, '').replace(/['\s]/g, '').trim() || '-');
                            let exist = dummySekolah.find(s => String(s.nama || '').trim().toUpperCase() === nama.toUpperCase());
                            if (exist) {
                                ditolakSekolah.push(nama);
                            } else {
                                dummySekolah.push({ id: Date.now() + Math.random(), nama: nama, npsn: npsn, kepsek: kepsek, nip: nipClean });
                                count++;
                            }
                        });

                        if (count > 0 && typeof google !== 'undefined' && google.script && google.script.run) {
                            google.script.run.simpanDataSekolahKeSheet(dummySekolah);
                        }
                        renderDataSekolah(document.getElementById('content-area'));

                        if (ditolakSekolah.length > 0) {
                            let pesanList = ditolakSekolah.map(nm => `data SEKOLAH (${nm}) sudah ada di data base silahkan dicek manual terlebih dahulu`);
                            Swal.fire({
                                icon: 'warning',
                                title: 'Data Sekolah Ditolak!',
                                html: `<div class="text-left text-xs text-slate-700 max-h-48 overflow-y-auto space-y-1.5">${pesanList.map(m => `<p>• ${m}</p>`).join('')}</div>`,
                                confirmButtonText: 'OKE',
                                confirmButtonColor: '#ef4444'
                            });
                        } else {
                            Swal.fire({ icon: 'success', title: 'Berhasil!', text: `${count} sekolah baru berhasil diunggah.`, confirmButtonText: 'OKE' });
                        }
                    }
                } catch(err) {
                    Swal.fire('Error', 'Gagal memproses file sekolah.', 'error');
                }
            };
            reader.readAsArrayBuffer(file);
            event.target.value = '';
        }

        function renderDataPegawai(container) {
            if(!container) return;
            
            let wajoSchoolPeg = dummySekolah.find(s => s.nama.toUpperCase().includes('SMAN 1 WAJO'));
            let wajoNamaPeg = wajoSchoolPeg ? wajoSchoolPeg.nama : "SMAN 1 WAJO";

            let sekolahOptions = `<option value="ALL">Semua Sekolah</option>` + 
                dummySekolah.map(s => `<option value="${s.nama}" ${s.nama === wajoNamaPeg ? 'selected' : ''}>${s.nama}</option>`).join('');
            
            if (!wajoSchoolPeg) {
                sekolahOptions = `<option value="SMAN 1 WAJO" selected>SMAN 1 WAJO</option>` + sekolahOptions;
            }

            container.innerHTML = `
                <div class="glass-card p-6">
                    <div class="flex flex-wrap justify-between items-center mb-6 gap-4">
                        <div>
                            <h3 class="font-bold text-slate-700 text-lg">Master Data Pegawai ASN</h3>
                            <p class="text-xs text-slate-500">Basis data acuan pegawai untuk presensi seluruh sekolah Cabdin Wil. IV</p>
                        </div>
                        <div class="flex gap-2 flex-wrap items-center">
                            <select id="filterSekolahPegawai" onchange="renderTabelPegawai()" class="p-2 border border-slate-300 rounded text-sm min-w-[200px]">
                                ${sekolahOptions}
                            </select>
                            <input type="file" id="uploadCSVPegawai" accept=".xlsx, .xls, .csv" class="hidden" onchange="prosesUploadPegawaiCSV(event)" />
                            <button onclick="downloadTemplatePegawai()" class="bg-emerald-600 hover:bg-emerald-700 text-white px-4 py-2 rounded text-sm font-semibold flex items-center gap-2">
                                <i class="fa-solid fa-download"></i> Template
                            </button>
                            <button onclick="document.getElementById('uploadCSVPegawai').click()" class="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded text-sm font-semibold flex items-center gap-2">
                                <i class="fa-solid fa-file-excel"></i> Unggah Excel/CSV Pegawai
                            </button>
                        </div>
                    </div>

                    <div class="overflow-x-auto">
                        <table class="w-full text-left border-collapse">
                            <thead>
                                <tr class="bg-slate-100 text-slate-700 text-xs uppercase font-bold">
                                    <th class="p-3 text-center w-12 border-b">No</th>
                                    <th class="p-3 border-b">NIP</th>
                                    <th class="p-3 border-b">Nama Pegawai</th>
                                    <th class="p-3 border-b">Sekolah</th>
                                    <th class="p-3 text-center border-b">Foto Acuan</th>
                                    <th class="p-3 text-center border-b w-24">Aksi</th>
                                </tr>
                            </thead>
                            <tbody id="bodyPegawai"></tbody>
                        </table>
                    </div>
                </div>
            `;
            renderTabelPegawai();
        }

        function renderTabelPegawai() {
    const filterVal = document.getElementById('filterSekolahPegawai') ? document.getElementById('filterSekolahPegawai').value : "ALL";
    const tbody = document.getElementById('bodyPegawai');
    if(!tbody) return;

    let filtered = dummyPegawai;
    if (filterVal !== "ALL") {
        filtered = dummyPegawai.filter(p => (p.sekolah || '').toUpperCase().includes(filterVal.toUpperCase()));
    }

    if(filtered.length === 0) {
        tbody.innerHTML = `<tr><td colspan="6" class="p-6 text-center text-slate-500 text-sm">Belum ada data pegawai. Silakan unggah CSV Data Pegawai.</td></tr>`;
        return;
    }

    tbody.innerHTML = filtered.map((p, i) => `
        <tr class="border-b border-slate-100 hover:bg-slate-50 text-sm">
            <td class="p-3 text-center text-slate-500">${i+1}</td>
            <td class="p-3 font-semibold text-slate-800">${p.nip}</td>
            <td class="p-3 font-semibold text-blue-950">${p.nama}</td>
            <td class="p-3 text-slate-600">${p.sekolah || '-'}</td>
            <td class="p-3 text-center">
                <span class="px-2 py-0.5 text-[11px] font-semibold rounded-full ${p.photo_uploaded === 'True' || p.photo_uploaded === true || p.photo_uploaded === 'true' ? 'bg-emerald-100 text-emerald-700' : 'bg-slate-100 text-slate-500'}">
                    ${p.photo_uploaded === 'True' || p.photo_uploaded === true || p.photo_uploaded === 'true' ? 'Tersedia' : 'Belum Ada'}
                </span>
            </td>
            <td class="p-3 text-center">
                <div class="flex items-center justify-center gap-1.5">
                    <!-- Tombol Edit & Hapus Ditumpuk Atas-Bawah (Ikon Saja) -->
                    <div class="flex flex-col gap-1">
                        <button onclick="editPegawai('${p.nip}')" title="Edit Data ASN" class="bg-yellow-500 hover:bg-yellow-600 text-white p-1.5 rounded text-xs flex items-center justify-center transition-all shadow-sm"><i class="fa-solid fa-pen"></i></button>
                        <button onclick="hapusPegawai('${p.nip}')" title="Hapus Data ASN" class="bg-red-500 hover:bg-red-600 text-white p-1.5 rounded text-xs flex items-center justify-center transition-all shadow-sm"><i class="fa-solid fa-trash"></i></button>
                    </div>
                    <!-- Tombol Mutasi Di Samping Kanan -->
                    <button onclick="mutasiPegawai('${p.nip}')" title="Mutasi Sekolah" class="bg-purple-600 hover:bg-purple-700 text-white px-3 py-3 rounded text-xs font-semibold flex items-center gap-1.5 transition-all shadow-sm"><i class="fa-solid fa-right-left"></i> Mutasi</button>
                </div>
            </td>
        </tr>
    `).join('');
}

        function editPegawai(nip) {
            let p = dummyPegawai.find(x => String(x.nip) === String(nip));
            if(!p) return;

            Swal.fire({
                title: 'Edit Data ASN',
                html: `
                    <div class="flex flex-col gap-3 mt-4 text-left">
                        <label class="text-xs font-semibold text-slate-600">NIP</label>
                        <input id="swal-peg-nip" class="w-full p-2 border rounded" value="${p.nip}">
                        
                        <label class="text-xs font-semibold text-slate-600">Nama Pegawai</label>
                        <input id="swal-peg-nama" class="w-full p-2 border rounded" value="${p.nama}">
                        
                        <label class="text-xs font-semibold text-slate-600">Sekolah</label>
                        <input id="swal-peg-sekolah" class="w-full p-2 border rounded" value="${p.sekolah}">
                    </div>
                `,
                showCancelButton: true,
                confirmButtonText: 'Simpan',
                confirmButtonColor: '#3b82f6',
                preConfirm: () => {
                    return {
                        nip: document.getElementById('swal-peg-nip').value,
                        nama: document.getElementById('swal-peg-nama').value,
                        sekolah: document.getElementById('swal-peg-sekolah').value
                    };
                }
            }).then((result) => {
                if (result.isConfirmed && result.value.nip) {
                    p.nip = result.value.nip;
                    p.nama = result.value.nama;
                    p.sekolah = result.value.sekolah;

                    if (typeof google !== 'undefined' && google.script && google.script.run) {
                        google.script.run.simpanDataPegawaiKeSheet(dummyPegawai);
                    }
                    renderDataPegawai(document.getElementById('content-area'));
                    Swal.fire('Berhasil', 'Data ASN diperbarui', 'success');
                }
            });
        }

        function hapusPegawai(nip) {
    let p = dummyPegawai.find(x => String(x.nip).trim() === String(nip).trim());
    if(!p) return;

    Swal.fire({
        title: 'Hapus Data ASN?',
        html: `Apakah Anda yakin ingin menghapus <b>${p.nama}</b> (NIP: ${p.nip}) dari Master Data Pegawai?<br><br><span class="text-xs text-red-600 bg-red-50 p-2 rounded border border-red-200 block"><i class="fa-solid fa-triangle-exclamation"></i> Gunakan ini untuk ASN yang <b>Pensiun</b> atau <b>Mutasi Keluar Wilayah Cabdin Wil. IV</b>.</span>`,
        icon: 'warning',
        showCancelButton: true,
        confirmButtonColor: '#ef4444',
        cancelButtonColor: '#64748b',
        confirmButtonText: '<i class="fa-solid fa-trash mr-1"></i> Ya, Hapus ASN',
        cancelButtonText: 'Batal'
    }).then((res) => {
        if(res.isConfirmed) {
            let cleanNipHapus = String(nip).replace(/['\s]/g, '');
            dummyPegawai = dummyPegawai.filter(x => String(x.nip).replace(/['\s]/g, '') !== cleanNipHapus);
            dummyAbsensi = dummyAbsensi.filter(a => String(a.nip).replace(/['\s]/g, '') !== cleanNipHapus);
            if (typeof google !== 'undefined' && google.script && google.script.run) {
                google.script.run.simpanDataPegawaiKeSheet(dummyPegawai);
                google.script.run.simpanRekapAbsenKeSheet(dummyAbsensi);
            }
            renderDataPegawai(document.getElementById('content-area'));
            
            // POP-UP NOTIFIKASI DENGAN ANIMASI DOKUMEN MASUK TEMPAT SAMPAH
            Swal.fire({
                html: `
                    <div style="padding: 10px 0;">
                        <div style="position: relative; width: 80px; height: 80px; margin: 0 auto 15px auto;">
                            <style>
                                @keyframes dropTrash {
                                    0% { transform: translateY(-35px) scale(1) rotate(0deg); opacity: 1; }
                                    60% { transform: translateY(15px) scale(0.5) rotate(180deg); opacity: 0.9; }
                                    100% { transform: translateY(30px) scale(0.1) rotate(360deg); opacity: 0; }
                                }
                                @keyframes shakeBin {
                                    0%, 50% { transform: scale(1) rotate(0deg); }
                                    65% { transform: scale(1.15) rotate(-8deg); }
                                    75% { transform: scale(1.15) rotate(8deg); }
                                    85% { transform: scale(1.05) rotate(-3deg); }
                                    100% { transform: scale(1) rotate(0deg); }
                                }
                                .animated-paper {
                                    position: absolute;
                                    top: 0;
                                    left: 28px;
                                    color: #ef4444;
                                    font-size: 24px;
                                    animation: dropTrash 0.9s cubic-bezier(0.55, 0.085, 0.68, 0.53) forwards;
                                }
                                .animated-bin {
                                    position: absolute;
                                    bottom: 0;
                                    left: 18px;
                                    color: #dc2626;
                                    font-size: 48px;
                                    animation: shakeBin 0.9s ease-in-out forwards;
                                }
                            </style>
                            <i class="fa-solid fa-file-user animated-paper"></i>
                            <i class="fa-solid fa-trash-can animated-bin"></i>
                        </div>
                        <h3 style="font-size: 18px; font-weight: 800; color: #1e293b; margin-bottom: 6px;">Data ASN Berhasil Dihapus!</h3>
                        <p style="font-size: 13px; color: #64748b; margin: 0;">Data <b>${p.nama}</b> telah resmi dikeluarkan dari database.</p>
                    </div>
                `,
                showConfirmButton: true,
                confirmButtonText: 'Selesai',
                confirmButtonColor: '#ef4444',
                customClass: { popup: 'rounded-2xl' }
            });
        }
    });
}

        function mutasiPegawai(nip) {
    let p = dummyPegawai.find(x => String(x.nip).trim() === String(nip).trim());
    if(!p) return;

    // Buat Opsi Sekolah Tujuan (Kecuali sekolah asal)
    let opsiSekolah = dummySekolah
        .filter(s => s.nama.toUpperCase() !== (p.sekolah || '').toUpperCase())
        .map(s => `<option value="${s.nama}" data-id="${s.id}">${s.nama}</option>`)
        .join('');

    let tglHariIni = new Date().toISOString().split('T')[0];

    Swal.fire({
        title: 'Form Mutasi ASN',
        html: `
            <div class="flex flex-col gap-3 mt-2 text-left text-xs text-slate-700">
                <div class="bg-purple-50 p-3 rounded-lg border border-purple-200">
                    <p class="font-bold text-purple-900">${p.nama}</p>
                    <p class="text-slate-500 font-mono">NIP: ${p.nip}</p>
                    <p class="text-slate-600 mt-1">Sekolah Saat Ini: <b class="text-slate-800">${p.sekolah || '-'}</b></p>
                </div>
                
                <div>
                    <label class="block font-semibold mb-1 text-slate-600">Pilih Sekolah Tujuan Mutasi:</label>
                    <select id="swal-mutasi-sekolah" class="w-full p-2 border rounded font-semibold text-sm bg-slate-50">
                        <option value="">-- Pilih Sekolah Tujuan --</option>
                        ${opsiSekolah}
                    </select>
                </div>

                <div>
                    <label class="block font-semibold mb-1 text-slate-600">Tanggal Efektif Mutasi:</label>
                    <input type="date" id="swal-mutasi-tanggal" value="${tglHariIni}" class="w-full p-2 border rounded font-semibold text-sm bg-slate-50">
                    <p class="text-[11px] text-amber-600 mt-1"><i class="fa-solid fa-circle-info"></i> Absensi <b>sebelum</b> tanggal ini tetap tercatat di <b>${p.sekolah}</b>. Absensi <b>mulai</b> tanggal ini tercatat di sekolah baru.</p>
                </div>
            </div>
        `,
        showCancelButton: true,
        confirmButtonText: '<i class="fa-solid fa-check mr-1"></i> Proses Mutasi',
        confirmButtonColor: '#9333ea',
        cancelButtonText: 'Batal',
        preConfirm: () => {
            const sekolahTujuan = document.getElementById('swal-mutasi-sekolah').value;
            const tglMutasi = document.getElementById('swal-mutasi-tanggal').value;
            if (!sekolahTujuan) {
                Swal.showValidationMessage('Silakan pilih sekolah tujuan mutasi!');
                return false;
            }
            if (!tglMutasi) {
                Swal.showValidationMessage('Silakan tentukan tanggal efektif mutasi!');
                return false;
            }
            return { sekolahTujuan, tglMutasi };
        }
    }).then((result) => {
        if (result.isConfirmed) {
            let sekolahLama = p.sekolah;
            let sekolahBaru = result.value.sekolahTujuan;
            let tglMutasiObj = new Date(result.value.tglMutasi);
            tglMutasiObj.setHours(0,0,0,0);

            // 1. CATAT RIWAYAT MUTASI & UPDATE MASTER DATA PEGAWAI DENGAN SEKOLAH BARU
            let pNipMutasi = String(p.nip).replace(/['\s]/g, '');
            let riwayatMutasi = JSON.parse(localStorage.getItem('cabdin_riwayat_mutasi') || '[]');
            riwayatMutasi.push({
                nip: pNipMutasi,
                nama: p.nama,
                sekolahLama: sekolahLama,
                sekolahBaru: sekolahBaru,
                tglMutasi: result.value.tglMutasi
            });
            localStorage.setItem('cabdin_riwayat_mutasi', JSON.stringify(riwayatMutasi));
            p.sekolah = sekolahBaru;

            // 2. DISIPLIN LOG HARIAN: PERBARUI SEKOLAH HANYA UNTUK TANGGAL >= TANGGAL MUTASI
            let matchSekolahBaru = dummySekolah.find(s => s.nama.toUpperCase().includes(sekolahBaru.toUpperCase()));
            let idSekolahBaru = matchSekolahBaru ? matchSekolahBaru.id : "ALL";

            let pNipClean = String(p.nip).replace(/['\s]/g, '');

            dummyLogHarian.forEach(log => {
                let logNipClean = String(log.nip || '').replace(/['\s]/g, '');
                if (logNipClean === pNipClean) {
                    let lYear = (parseInt(log.yyyy) < 100 ? parseInt(log.yyyy) + 2000 : parseInt(log.yyyy));
                    let logDate = new Date(lYear, parseInt(log.mm) - 1, parseInt(log.dd));
                    logDate.setHours(0,0,0,0);

                    // Jika tanggal log sama dengan atau setelah tanggal mutasi -> Ubah ke Sekolah Baru
                    if (logDate >= tglMutasiObj) {
                        log.sekolah = sekolahBaru;
                        log.sekolahId = idSekolahBaru;
                    }
                    // Jika tanggal log sebelum tanggal mutasi -> TETAP Sekolah Lama (Tidak Diubah!)
                }
            });

            // 3. SINKRONKAN DATABASE GOOGLE SHEETS
            if (typeof google !== 'undefined' && google.script && google.script.run) {
                google.script.run.simpanDataPegawaiKeSheet(dummyPegawai);
                google.script.run.simpanLogHarianKeSheet(dummyLogHarian);
            }

            // 4. REFRESH TAMPILAN
            renderDataPegawai(document.getElementById('content-area'));
            
            Swal.fire({
                icon: 'success',
                title: 'Mutasi Berhasil!',
                html: `ASN <b>${p.nama}</b> resmi dimutasi dari <b>${sekolahLama}</b> ke <b>${sekolahBaru}</b> terhitung tanggal <b>${result.value.tglMutasi}</b>.`,
                confirmButtonColor: '#9333ea'
            });
        }
    });
}

        function prosesUploadPegawaiCSV(event) {
            const file = event.target.files[0];
            if (!file) return;

            Papa.parse(file, {
                header: true,
                skipEmptyLines: true,
                complete: function(results) {
                    if (!results.data || results.data.length === 0) {
                        Swal.fire('Error', 'File CSV kosong atau format tidak sesuai.', 'error');
                        return;
                    }

                    let ditolakNIP = [];
                    let diterimaCount = 0;

                    results.data.forEach(row => {
                        let nipRaw = String(row['nip'] || row['NIP'] || '').trim();
                        let nipClean = nipRaw.replace(/^'+/, '').replace(/['\s]/g, '').trim();
                        let nama = String(row['name'] || row['nama'] || row['Nama'] || row['Nama Pegawai'] || '').trim();
                        let sekolah = String(row['school_name'] || row['sekolah'] || row['Sekolah'] || '').trim();
                        let photoUploaded = row['photo_uploaded'] || 'False';

                        if (!nipClean || nipClean === '-' || !nama) return;

                        let exists = dummyPegawai.some(p => {
                            let dbNip = String(p.nip || '').replace(/^'+/, '').replace(/['\s]/g, '').trim();
                            return dbNip === nipClean &&
                                   String(p.nama || '').trim().toUpperCase() === nama.toUpperCase() &&
                                   String(p.sekolah || '').trim().toUpperCase() === sekolah.toUpperCase();
                        });

                        if (exists) {
                            ditolakNIP.push({ nip: nipClean, nama: nama, sekolah: sekolah });
                        } else {
                            dummyPegawai.push({
                                id: Date.now() + Math.random(),
                                nip: nipClean,
                                nama: nama,
                                sekolah: sekolah,
                                photo_uploaded: photoUploaded
                            });
                            diterimaCount++;
                        }
                    });

                    if (ditolakNIP.length > 0) {
                        let daftarDitolak = ditolakNIP
                            .map(x => `• data ASN (${x.nama}, ${x.nip}, ${x.sekolah}) sudah ada di data base silahkan dicek manual terlebih dahulu`)
                            .join('<br>');

                        Swal.fire({
                            icon: 'warning',
                            title: 'Data ASN Ditolak!',
                            html: `<div class="text-left text-xs text-slate-700">
                                <p class="font-bold text-emerald-600 mb-1">✔ ${diterimaCount} Pegawai baru berhasil ditambahkan.</p>
                                <p class="font-bold text-red-600 mb-2">✖ ${ditolakNIP.length} Data ASN tertolak:</p>
                                <div class="bg-red-50 p-2.5 rounded border border-red-200 text-[11px] max-h-40 overflow-y-auto leading-relaxed">${daftarDitolak}</div>
                            </div>`,
                            confirmButtonText: 'OKESIII',
                            confirmButtonColor: '#ef4444'
                        });
                    } else {
                        Swal.fire({
                            icon: 'success',
                            title: 'Berhasil!',
                            text: `${diterimaCount} Data Pegawai ASN berhasil diimpor.`,
                            confirmButtonText: 'OKE',
                            confirmButtonColor: '#10b981'
                        });
                    }

                    if (typeof google !== 'undefined' && google.script && google.script.run) {
                        google.script.run.simpanDataPegawaiKeSheet(dummyPegawai);
                    }

                    renderDataPegawai(document.getElementById('content-area'));
                },
                error: function(err) {
                    Swal.fire('Error', 'Gagal memproses file CSV Pegawai.', 'error');
                }
            });

            event.target.value = '';
        }

        function sinkronkanMasterKeAbsensi() {
            let now = new Date();
            let tahunSekarang = now.getFullYear();
            let bulanSekarang = now.getMonth() + 1;
            let rekapTerbaru = ambilDataRekapTerfilter("ALL", bulanSekarang, tahunSekarang);

            dummyAbsensi = rekapTerbaru.map(r => ({
                id: Date.now() + Math.random(),
                nama: r.nama,
                nip: r.nip,
                sekolah: r.sekolah,
                sekolahId: r.sekolahId,
                hariKerja: r.hariKerja || 0,
                hadir: r.hadir || 0,
                terlambatMin: r.terlambatMin || 0,
                cepatPulangMin: r.cepatPulangMin || 0,
                izin: r.izin || 0,
                cuti: r.cuti || 0,
                sakit: r.sakit || 0,
                dinasLuar: r.dinasLuar || 0,
                tanpaKet: r.tanpaKet || 0
            }));
        }

        function renderRekapAbsen(container) {
            if(!container) return;
            
            let now = new Date();
            let currentBulan = now.getMonth() + 1;
            let currentTahun = now.getFullYear();

            let wajoSchoolAbs = dummySekolah.find(s => s.nama.toUpperCase().includes('SMAN 1 WAJO'));
            let wajoIdAbs = wajoSchoolAbs ? wajoSchoolAbs.id : "ALL";

            let optionsSekolah = `<option value="ALL" ${wajoIdAbs === 'ALL' ? 'selected' : ''}>Semua Sekolah</option>` + 
                dummySekolah.map(s => `<option value="${s.id}" ${s.id == wajoIdAbs ? 'selected' : ''}>${s.nama}</option>`).join('');

            let optionTanggal = buildOptionTanggalLengkap(currentTahun, currentBulan, true);

            let namaBulan = [
                "Januari", "Februari", "Maret", "April", "Mei", "Juni", 
                "Juli", "Agustus", "September", "Oktober", "November", "Desember"
            ];

            let optionBulan = namaBulan.map((b, idx) => {
                let val = idx + 1;
                return `<option value="${val}" ${val === currentBulan ? 'selected' : ''}>${b}</option>`;
            }).join('');

            let tahunList = [2024, 2025, 2026, 2027, 2028, 2029, 2030];
            let optionTahun = tahunList.map(t => {
                return `<option value="${t}" ${t === currentTahun ? 'selected' : ''}>${t}</option>`;
            }).join('');

            container.innerHTML = `
                <div class="glass-card p-6 mb-6 flex flex-wrap justify-between items-end bg-blue-50/50 border border-blue-100 gap-4">
                    <div class="flex gap-3 items-end flex-wrap">
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Sekolah</label>
                            <select id="filterSekolah" class="p-2 border border-slate-300 rounded text-sm min-w-[180px] bg-white">${optionsSekolah}</select>
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Pilih Tanggal</label>
                            <select id="filterTanggalAbsen" class="p-2 border border-slate-300 rounded text-sm w-48 bg-white">${optionTanggal}</select>
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Bulan</label>
                            <select id="filterBulanAbsen" class="p-2 border border-slate-300 rounded text-sm w-36 bg-white">${optionBulan}</select>
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Tahun</label>
                            <select id="filterTahunAbsen" class="p-2 border border-slate-300 rounded text-sm w-28 bg-white">${optionTahun}</select>
                        </div>
                        <button onclick="terapkanFilterAbsen()" class="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded text-sm font-semibold flex items-center gap-2">
                            <i class="fa-solid fa-filter"></i> Filter
                        </button>
                    </div>
                    <div class="flex gap-2 flex-wrap items-center">
                        <input type="file" id="uploadExcelAbsen" accept=".xlsx, .xls, .csv" class="hidden" onchange="prosesUploadLogMingguan(event)" />
                        <button onclick="document.getElementById('uploadExcelAbsen').click()" class="bg-orange-500 hover:bg-orange-600 text-white px-4 py-2 rounded text-sm font-semibold flex items-center gap-2">
                            <i class="fa-solid fa-upload"></i> Unggah Log (.csv)
                        </button>
                        <button onclick="downloadExcelAbsen()" class="bg-emerald-600 hover:bg-emerald-700 text-white px-4 py-2 rounded text-sm font-semibold flex items-center gap-2">
                            <i class="fa-solid fa-file-excel"></i> Export Semua Sekolah
                        </button>
                        <button onclick="downloadExcelAbsenPerSekolah()" class="bg-teal-600 hover:bg-teal-700 text-white px-4 py-2 rounded text-sm font-semibold flex items-center gap-2">
                            <i class="fa-solid fa-building-user"></i> Export Per Sekolah
                        </button>
                    </div>
                </div>
                              
                <div class="glass-card p-6">
                    <div class="flex flex-wrap justify-between items-center mb-4 gap-2">
                        <h3 class="font-bold text-slate-700 text-lg flex items-center gap-2">
                            <i class="fa-solid fa-calendar-check text-blue-600"></i> Rekap Presensi Pegawai
                        </h3>
                        <span id="labelPeriodeAbsen" class="text-xs font-bold bg-blue-100 text-blue-800 px-3 py-1 rounded-full"></span>
                    </div>
                    <div class="overflow-x-auto">
                        <table class="w-full text-left border-collapse">
                            <thead>
                                <tr class="bg-slate-800 text-white text-xs uppercase">
                                    <th class="p-3 text-center w-10">No</th>
                                    <th class="p-3">Nama Pegawai</th>
                                    <th class="p-3">NIP</th>
                                    <th class="p-3">Sekolah</th>
                                    <th class="p-3 text-center bg-indigo-600">Hari Kerja</th>
                                    <th class="p-3 text-center bg-blue-700">Hadir</th>
                                    <th class="p-3 text-center bg-orange-600">Terlambat</th>
                                    <th class="p-3 text-center bg-yellow-600">Cepat Pulang</th>
                                    <th class="p-3 text-center bg-emerald-600">Izin</th>
                                    <th class="p-3 text-center bg-teal-600">Cuti</th>
                                    <th class="p-3 text-center bg-purple-600">Sakit</th>
                                    <th class="p-3 text-center bg-cyan-600">Dinas Luar</th>
                                    <th class="p-3 text-center bg-red-600">Tanpa Ket.</th>
                                </tr>
                            </thead>
                            <tbody id="bodyAbsen"></tbody>
                        </table>
                    </div>
                </div>
            `;
            terapkanFilterAbsen();
        }

        function hitungHariKerjaRentang(year, month, startDay, endDay) {
            if (endDay < startDay) return 0;
            let total = 0;
            for (let d = startDay; d <= endDay; d++) {
                let dateObj = new Date(year, month - 1, d);
                let dayOfWeek = dateObj.getDay();
                let dateStr = `${year}-${String(month).padStart(2, '0')}-${String(d).padStart(2, '0')}`;
                if (dayOfWeek !== 0 && dayOfWeek !== 6 && !LIBUR_NASIONAL.includes(dateStr)) total++;
            }
            return total;
        }

        function ambilDataRekapTerfilter(filterTglVal, filterBlnVal, filterThnVal, filterSekolahVal = "ALL") {
            let isHarian = (filterTglVal !== "ALL");
            let now = new Date();
            let isBulanBerjalan = (filterBlnVal === (now.getMonth() + 1) && filterThnVal === now.getFullYear());
            let lastDayMonth = new Date(filterThnVal, filterBlnVal, 0).getDate();
            let maxDay = isBulanBerjalan ? Math.min(now.getDate(), lastDayMonth) : lastDayMonth;

            // Khusus bulan berjalan: sesuaikan maxDay dengan tanggal terakhir yang benar-benar terunggah di Log_Harian
            if (isBulanBerjalan) {
                let maxTglTerunggah = 0;
                for (let i = 0; i < dummyLogHarian.length; i++) {
                    let l = dummyLogHarian[i];
                    let lYear = parseInt(l.yyyy) < 100 ? parseInt(l.yyyy) + 2000 : parseInt(l.yyyy);
                    if (lYear === filterThnVal && parseInt(l.mm) === filterBlnVal && (parseInt(l.hadir) || 0) > 0) {
                        let d = parseInt(l.dd) || 0;
                        if (d > maxTglTerunggah) maxTglTerunggah = d;
                    }
                }
                if (maxTglTerunggah > 0) maxDay = Math.min(maxTglTerunggah, maxDay);
            }

            let semuaMutasi = JSON.parse(localStorage.getItem('cabdin_riwayat_mutasi') || '[]');
            let hasil = [];

            // Indexing Log_Harian berdasarkan NIP (1 kali jalan, bukan 2.407 kali)
            let logByNip = {};
            for (let i = 0; i < dummyLogHarian.length; i++) {
                let l = dummyLogHarian[i];
                let nipClean = String(l.nip || '').replace(/['\s]/g, '');
                if (!logByNip[nipClean]) logByNip[nipClean] = [];
                logByNip[nipClean].push(l);
            }

            let targetSekolahUpper = "";
            if (filterSekolahVal !== "ALL") {
                let sObj = dummySekolah.find(s => String(s.id) === String(filterSekolahVal));
                targetSekolahUpper = sObj ? sObj.nama.toUpperCase() : "";
            }

            // HANYA PROSES ASN YANG MASIH TERDAFTAR DI MASTER DATA PEGAWAI (Data_Pegawai)
            dummyPegawai.forEach(peg => {
                let pegNipClean = String(peg.nip || '').replace(/['\s]/g, '');
                let sekolahSekarang = String(peg.sekolah || '').trim();
                let logsPegawai = logByNip[pegNipClean] || [];

                // Skip lebih awal jika filter sekolah aktif dan ASN tidak terkait dengan sekolah tersebut
                if (targetSekolahUpper) {
                    let matchMaster = sekolahSekarang.toUpperCase().includes(targetSekolahUpper);
                    let matchLog = logsPegawai.some(l => (l.sekolah || '').toUpperCase().includes(targetSekolahUpper));
                    if (!matchMaster && !matchLog) return;
                }

                // Ambil riwayat mutasi HANYA dari memori resmi (tombol Mutasi)
                let riwayat = semuaMutasi
                    .filter(m => String(m.nip).replace(/['\s]/g, '') === pegNipClean)
                    .map(m => ({ ...m }));

                riwayat.sort((a, b) => new Date(a.tglMutasi) - new Date(b.tglMutasi));

                // Susun rentang penempatan sekolah ASN berdasarkan tanggal mutasi
                let segmen = [];
                if (riwayat.length === 0) {
                    segmen.push({ sekolah: sekolahSekarang, start: null, end: null });
                } else {
                    let tgl0 = new Date(riwayat[0].tglMutasi + 'T00:00:00');
                    let sebelum0 = new Date(tgl0); sebelum0.setDate(sebelum0.getDate() - 1);
                    segmen.push({ sekolah: riwayat[0].sekolahLama, start: null, end: sebelum0 });

                    riwayat.forEach((r, idx) => {
                        let tglStart = new Date(r.tglMutasi + 'T00:00:00');
                        let tglEnd = null;
                        if (idx + 1 < riwayat.length) {
                            tglEnd = new Date(riwayat[idx + 1].tglMutasi + 'T00:00:00');
                            tglEnd.setDate(tglEnd.getDate() - 1);
                        }
                        segmen.push({ sekolah: r.sekolahBaru, start: tglStart, end: tglEnd });
                    });
                }

                if (isHarian) {
                    let targetDay = parseInt(filterTglVal);
                    let targetDate = new Date(filterThnVal, filterBlnVal - 1, targetDay);
                    let segAktif = segmen.find(s => (!s.start || targetDate >= s.start) && (!s.end || targetDate <= s.end));
                    if (!segAktif) return;

                    let logMatch = logsPegawai.find(l => {
                        let lYear = (parseInt(l.yyyy) < 100 ? parseInt(l.yyyy) + 2000 : parseInt(l.yyyy));
                        return parseInt(l.dd) === targetDay && parseInt(l.mm) === filterBlnVal && lYear === filterThnVal;
                    });

                    let hadirVal = logMatch ? (parseInt(logMatch.hadir) || 0) : 0;
                    let izVal = logMatch ? (parseInt(logMatch.izin) || 0) : 0;
                    let ctVal = logMatch ? (parseInt(logMatch.cuti) || 0) : 0;
                    let skVal = logMatch ? (parseInt(logMatch.sakit) || 0) : 0;
                    let dlVal = logMatch ? (parseInt(logMatch.dinasLuar) || 0) : 0;
                    let matchSekolah = dummySekolah.find(s => s.nama.toUpperCase().includes(segAktif.sekolah.toUpperCase()));

                    hasil.push({
                        nama: peg.nama, nip: peg.nip, sekolah: segAktif.sekolah,
                        sekolahId: matchSekolah ? matchSekolah.id : "ALL",
                        hariKerja: 1, hadir: hadirVal,
                        terlambatMin: logMatch ? (parseInt(logMatch.terlambatMin) || 0) : 0,
                        cepatPulangMin: logMatch ? (parseInt(logMatch.cepatPulangMin) || 0) : 0,
                        izin: izVal, cuti: ctVal, sakit: skVal, dinasLuar: dlVal,
                        tanpaKet: (hadirVal + izVal + ctVal + skVal + dlVal === 0) ? 1 : 0
                    });
                } else {
                    let periodStart = new Date(filterThnVal, filterBlnVal - 1, 1);
                    let periodEnd = new Date(filterThnVal, filterBlnVal - 1, maxDay);

                    segmen.forEach(s => {
                        let effStart = (s.start && s.start > periodStart) ? s.start : periodStart;
                        let effEnd = (s.end && s.end < periodEnd) ? s.end : periodEnd;
                        if (effStart > effEnd) return;

                        let startD = effStart.getDate();
                        let endD = effEnd.getDate();
                        let hkSeg = hitungHariKerjaRentang(filterThnVal, filterBlnVal, startD, endD);

                        let logsSeg = logsPegawai.filter(l => {
                            let lYear = (parseInt(l.yyyy) < 100 ? parseInt(l.yyyy) + 2000 : parseInt(l.yyyy));
                            let dLog = parseInt(l.dd);
                            return parseInt(l.mm) === filterBlnVal && lYear === filterThnVal && dLog >= startD && dLog <= endD;
                        });

                        let logUnikPerHari = {};
                        logsSeg.forEach(log => {
                            logUnikPerHari[parseInt(log.dd)] = log;
                        });

                        let totHadir = 0, totTelat = 0, totCepat = 0, totIz = 0, totCt = 0, totSk = 0, totDl = 0;
                        Object.values(logUnikPerHari).forEach(log => {
                            totHadir += (parseInt(log.hadir) || 0);
                            totTelat += (parseInt(log.terlambatMin) || 0);
                            totCepat += (parseInt(log.cepatPulangMin) || 0);
                            totIz += (parseInt(log.izin) || 0);
                            totCt += (parseInt(log.cuti) || 0);
                            totSk += (parseInt(log.sakit) || 0);
                            totDl += (parseInt(log.dinasLuar) || 0);
                        });

                        let tk = hkSeg - (totHadir + totIz + totCt + totSk + totDl);
                        let matchSekolah = dummySekolah.find(sk => sk.nama.toUpperCase().includes(s.sekolah.toUpperCase()));

                        hasil.push({
                            nama: peg.nama, nip: peg.nip, sekolah: s.sekolah,
                            sekolahId: matchSekolah ? matchSekolah.id : "ALL",
                            hariKerja: hkSeg, hadir: totHadir, terlambatMin: totTelat, cepatPulangMin: totCepat,
                            izin: totIz, cuti: totCt, sakit: totSk, dinasLuar: totDl,
                            tanpaKet: tk < 0 ? 0 : tk
                        });
                    });
                }
            });

            return hasil;
        }

        function terapkanFilterAbsen() {
            const filterSekolahVal = document.getElementById('filterSekolah') ? document.getElementById('filterSekolah').value : "ALL";
            const filterTglVal = document.getElementById('filterTanggalAbsen') ? document.getElementById('filterTanggalAbsen').value : "ALL";
            const filterBlnVal = document.getElementById('filterBulanAbsen') ? parseInt(document.getElementById('filterBulanAbsen').value) : (new Date().getMonth() + 1);
            const filterThnVal = document.getElementById('filterTahunAbsen') ? parseInt(document.getElementById('filterTahunAbsen').value) : new Date().getFullYear();

            const tbody = document.getElementById('bodyAbsen');
            const labelPeriode = document.getElementById('labelPeriodeAbsen');
            if(!tbody) return;

            let namaBulan = [
                "Januari", "Februari", "Maret", "April", "Mei", "Juni", 
                "Juli", "Agustus", "September", "Oktober", "November", "Desember"
            ];

            let isHarian = (filterTglVal !== "ALL");
            if (labelPeriode) {
                if (isHarian) {
                    labelPeriode.innerText = `Rekap Harian: Tanggal ${filterTglVal} ${namaBulan[filterBlnVal - 1]} ${filterThnVal}`;
                } else {
                    labelPeriode.innerText = `Rekap Bulanan: ${namaBulan[filterBlnVal - 1]} ${filterThnVal}`;
                }
            }

            // Cek jika bulan & tahun yang dipilih adalah bulan yang sedang berjalan saat ini
            let now = new Date();
            let isBulanBerjalan = (filterBlnVal === (now.getMonth() + 1) && filterThnVal === now.getFullYear());
            let limitHari = isBulanBerjalan ? now.getDate() : null;

            let hkOtomatis = isHarian ? 1 : hitungHariKerjaBulanIni(filterThnVal, filterBlnVal, limitHari);
            let dataTampil = ambilDataRekapTerfilter(filterTglVal, filterBlnVal, filterThnVal, filterSekolahVal);

            if (filterSekolahVal !== "ALL") {
                let sekolahObj = dummySekolah.find(s => String(s.id) === String(filterSekolahVal));
                let nmSekolah = sekolahObj ? sekolahObj.nama.toUpperCase() : "";
                
                dataTampil = dataTampil.filter(a => 
                    String(a.sekolahId) === String(filterSekolahVal) || 
                    String(a.sekolah).toUpperCase().includes(nmSekolah)
                );
            }

            if(dataTampil.length === 0) {
                tbody.innerHTML = `<tr><td colspan="10" class="p-6 text-center text-slate-500">Kosong. Silakan unggah Data Pegawai atau Log Absensi.</td></tr>`;
                return;
            }

            tbody.innerHTML = dataTampil.map((a, i) => {
                let nmSekolah = a.sekolah || (dummySekolah.find(s => String(s.id) === String(a.sekolahId))?.nama || '-');
                return `
                <tr class="border-b border-slate-100 hover:bg-slate-50 text-sm">
                    <td class="p-3 text-center text-slate-500 font-semibold">${i+1}</td>
                    <td class="p-3 font-semibold text-slate-800">${a.nama}</td>
                    <td class="p-3 text-slate-500 font-mono text-xs">${a.nip}</td>
                    <td class="p-3 text-slate-600">${nmSekolah}</td>
                    <td class="p-3 text-center font-bold text-indigo-600 bg-indigo-50/50">${a.hariKerja ?? hkOtomatis} Hari</td>
                    <td class="p-3 text-center font-bold text-blue-600">${a.hadir || 0}</td>
                    <td class="p-3 text-center font-bold text-orange-600">${a.terlambatMin || 0} Mnt</td>
                    <td class="p-3 text-center font-bold text-yellow-600">${a.cepatPulangMin || 0} Mnt</td>
                    <td class="p-3 text-center font-bold text-emerald-600">${a.izin || 0}</td>
                    <td class="p-3 text-center font-bold text-teal-600">${a.cuti || 0}</td>
                    <td class="p-3 text-center font-bold text-purple-600">${a.sakit || 0}</td>
                    <td class="p-3 text-center font-bold text-cyan-600">${a.dinasLuar || 0}</td>
                    <td class="p-3 text-center font-bold text-red-600">${a.tanpaKet || 0}</td>
                </tr>`
            }).join('');
        }

        function parseTanggalLog(tanggalInput) {
            let now = new Date();
            let curMonth = now.getMonth() + 1;
            let yyyy = now.getFullYear();
            let mm = curMonth;
            let dd = 1;

            if (!tanggalInput) return { yyyy, mm, dd };
            let str = String(tanggalInput).trim();

            // 1. Jika Excel mengirim angka serial 5 digit (misal: 46357)
            if (/^\d{5}(\.\d+)?$/.test(str)) {
                let excelEpoch = new Date(Date.UTC(1899, 11, 30));
                let dt = new Date(excelEpoch.getTime() + Math.floor(parseFloat(str)) * 86400000);
                return { yyyy: dt.getUTCFullYear(), mm: dt.getUTCMonth() + 1, dd: dt.getUTCDate() };
            }

            let dateStr = str.split(' ')[0];
            let parts = dateStr.split(/[-/.,]/);

            if (parts.length >= 3) {
                let p1 = parseInt(parts[0], 10);
                let p2 = parseInt(parts[1], 10);
                let p3 = parseInt(parts[2], 10);

                if (parts[0].length === 4) {
                    yyyy = p1; mm = p2; dd = p3;
                } else {
                    if (p1 > 12) {
                        dd = p1; mm = p2;
                    } else if (p2 > 12) {
                        mm = p1; dd = p2;
                    } else if (p1 === curMonth && p2 !== curMonth) {
                        // Tangkap format keluaran XLSX US (MM/DD/YY) seperti 12/1/26 -> Bulan 12, Tgl 1
                        mm = p1; dd = p2;
                    } else {
                        dd = p1; mm = p2;
                    }
                    yyyy = p3 < 100 ? p3 + 2000 : p3;
              }
            }
            return { yyyy, mm, dd };
        }

        function prosesUploadLogMingguan(event) {
    const file = event.target.files[0];
    if (!file) return;

    const reader = new FileReader();
    reader.onload = function(e) {
        try {
            const data = new Uint8Array(e.target.result);
            const workbook = XLSX.read(data, { type: 'array', cellDates: true });
            const jsonData = XLSX.utils.sheet_to_json(workbook.Sheets[workbook.SheetNames[0]], { raw: false, dateNF: 'yyyy-mm-dd' });

            if (jsonData.length > 0) {
                let riwayatHarian = {}; 
                let asnTidakTerdaftar = [];
                let asnDoubleStatus = [];
                let jumlahDiabaikanLuarBulan = 0;
                let today = new Date();
                today.setHours(23, 59, 59, 999); // Batas akhir hari ini
                let currentMonth = today.getMonth() + 1;
                let currentYear = today.getFullYear();

                jsonData.forEach(row => {
                    let nipPegawai, namaPegawai, namaSekolah, tanggal, jam, status;
                    const keys = Object.keys(row);

                    if (keys.length === 1 && keys[0].includes(',')) {
                        const headerArr = keys[0].split(',');
                        const valueArr = String(row[keys[0]]).split(',');

                        const nipIdx = headerArr.findIndex(h => h.toLowerCase().trim() === 'nip');
                        const namaIdx = headerArr.findIndex(h => h.toLowerCase().trim() === 'nama');
                        const sekolahIdx = headerArr.findIndex(h => h.toLowerCase().trim() === 'sekolah');
                        const tglIdx = headerArr.findIndex(h => ['tanggal', 'tgl', 'date'].some(kw => h.toLowerCase().trim().includes(kw)));
                        const jamIdx = headerArr.findIndex(h => ['jam', 'waktu', 'time'].some(kw => h.toLowerCase().trim().includes(kw)));
                        const statusIdx = headerArr.findIndex(h => h.toLowerCase().trim() === 'status');

                        nipPegawai = nipIdx !== -1 ? String(valueArr[nipIdx] || '').trim() : '-';
                        namaPegawai = namaIdx !== -1 ? String(valueArr[namaIdx] || '').trim() : '-';
                        namaSekolah = sekolahIdx !== -1 ? String(valueArr[sekolahIdx] || '').trim() : '-';
                        tanggal = tglIdx !== -1 ? String(valueArr[tglIdx] || '').trim() : '';
                        jam = jamIdx !== -1 ? String(valueArr[jamIdx] || '').trim() : '';
                        status = statusIdx !== -1 ? String(valueArr[statusIdx] || '').trim().toUpperCase() : '';
                    } else {
                        const getCol = (keywords) => {
                            let foundKey = keys.find(k => keywords.some(kw => k.toLowerCase().trim() === kw || k.toLowerCase().trim().includes(kw)));
                            return foundKey ? String(row[foundKey] || '').trim() : '';
                        };

                        nipPegawai = getCol(['nip']) || '-';
                        namaPegawai = getCol(['nama pegawai', 'nama', 'name']) || '-';
                        namaSekolah = getCol(['sekolah', 'school_name', 'school']) || '-';
                        tanggal = getCol(['tanggal', 'tgl', 'date']);
                        jam = getCol(['jam', 'waktu', 'time']);
                        status = getCol(['status', 'keterangan']).toUpperCase();
                    }

                    if (nipPegawai === '-' || nipPegawai === '' || !tanggal) return;

                    // --- 1. VALIDASI NIP ASN (Cek Master Pegawai) ---
                    let cleanNipCheck = String(nipPegawai).replace(/['\s]/g, '');
                    let pegEksis = dummyPegawai.find(p => String(p.nip).replace(/['\s]/g, '') === cleanNipCheck);

                    if (!pegEksis) {
                        if (!asnTidakTerdaftar.some(x => String(x.nip).replace(/['\s]/g, '') === cleanNipCheck)) {
                            asnTidakTerdaftar.push({ nip: nipPegawai, nama: namaPegawai, sekolah: namaSekolah });
                        }
                        return; // Abaikan data absensi ini
                    }

                    // FILTER KEAMANAN TANGGAL: HANYA TERIMA BULAN & TAHUN BERJALAN (S/D HARI INI)
                    let tglCheck = parseTanggalLog(tanggal);
                    if (tglCheck.mm !== currentMonth || tglCheck.yyyy !== currentYear) {
                        jumlahDiabaikanLuarBulan++;
                        return; // Abaikan data bulan lalu (mis. Oktober) atau bulan depan (mis. Desember)
                    }

                    let logDateObj = new Date(tglCheck.yyyy, tglCheck.mm - 1, tglCheck.dd);
                    if (logDateObj > today) {
                        return; 
                    }

                    // Abaikan hari Sabtu (6), Minggu (0), dan Tanggal Merah Nasional
                    let dayOfWeek = logDateObj.getDay();
                    let dateStrCheck = `${tglCheck.yyyy}-${String(tglCheck.mm).padStart(2, '0')}-${String(tglCheck.dd).padStart(2, '0')}`;
                    if (dayOfWeek === 0 || dayOfWeek === 6 || LIBUR_NASIONAL.includes(dateStrCheck)) {
                        return;
                    }

                    let key = nipPegawai + "_" + tanggal;

                    // Cek data eksis di DB berdasarkan NIP, Hari, Bulan, dan Tahun (menggunakan tglCheck)
                    let logEksis = dummyLogHarian.find(l => {
                        let cleanNipLog = String(l.nip || l.NIP || '').replace(/['\s]/g, '');
                        let lYear = parseInt(l.yyyy || l.Tahun || 0);
                        if (lYear < 100) lYear += 2000;
                        let lMonth = parseInt(l.mm || l.Bulan || 0);
                        let lDay = parseInt(l.dd || l.Hari || 0);

                        return cleanNipLog === cleanNipCheck && 
                               lDay === tglCheck.dd && 
                               lMonth === tglCheck.mm && 
                               lYear === tglCheck.yyyy;
                    });

                    let izDB = logEksis ? (parseInt(logEksis.izin || 0)) : 0;
                    let ctDB = logEksis ? (parseInt(logEksis.cuti || 0)) : 0;
                    let skDB = logEksis ? (parseInt(logEksis.sakit || 0)) : 0;
                    let dlDB = logEksis ? (parseInt(logEksis.dinasLuar || 0)) : 0;

                    // CEK DATABASE: Jika sudah ada Izin / Cuti / Sakit / Dinas Luar di tanggal yang sama, TOLAK!
                    if (izDB > 0 || ctDB > 0 || skDB > 0 || dlDB > 0) {
                        let statusDbArr = [];
                        if (izDB > 0) statusDbArr.push('Izin');
                        if (ctDB > 0) statusDbArr.push('Cuti');
                        if (skDB > 0) statusDbArr.push('Sakit');
                        if (dlDB > 0) statusDbArr.push('Dinas Luar');

                        let tglRapi = `${String(tglCheck.dd).padStart(2, '0')}/${String(tglCheck.mm).padStart(2, '0')}/${tglCheck.yyyy}`;
                        let dupKey = cleanNipCheck + "_" + tglRapi;

                        if (!asnDoubleStatus.some(x => x.dupKey === dupKey)) {
                            asnDoubleStatus.push({
                                dupKey: dupKey,
                                nama: pegEksis.nama || namaPegawai,
                                nip: nipPegawai,
                                sekolah: pegEksis.sekolah || namaSekolah,
                                statusAda: statusDbArr.join(' / '),
                                tanggal: tglRapi
                            });
                        }
                        return; // Tolak baris ini agar tidak double terinput
                    }

                    if (!riwayatHarian[key]) {
                        riwayatHarian[key] = {
                            nip: nipPegawai, nama: namaPegawai, sekolah: namaSekolah, tanggal: tanggal,
                            datang: null, pulang: null, 
                            izin: 0, cuti: 0, sakit: 0, dinasLuar: 0
                        };
                    }

                    // Cegah juga jika dalam 1 file CSV yang sama ada 2 status berbeda di tanggal yang sama
                    let isStatusKetBaru = (status === 'IZIN' || status === 'CUTI' || status === 'SAKIT' || status === 'DINAS LUAR' || status === 'DL');
                    let sudahAdaKetDiFile = (riwayatHarian[key].izin > 0 || riwayatHarian[key].cuti > 0 || riwayatHarian[key].sakit > 0 || riwayatHarian[key].dinasLuar > 0);

                    if (isStatusKetBaru && sudahAdaKetDiFile) {
                        let statusFileArr = [];
                        if (riwayatHarian[key].izin > 0) statusFileArr.push('Izin');
                        if (riwayatHarian[key].cuti > 0) statusFileArr.push('Cuti');
                        if (riwayatHarian[key].sakit > 0) statusFileArr.push('Sakit');
                        if (riwayatHarian[key].dinasLuar > 0) statusFileArr.push('Dinas Luar');

                        let tglRapi = `${String(tglCheck.dd).padStart(2, '0')}/${String(tglCheck.mm).padStart(2, '0')}/${tglCheck.yyyy}`;
                        let dupKey = cleanNipCheck + "_" + tglRapi;

                        if (!asnDoubleStatus.some(x => x.dupKey === dupKey)) {
                            asnDoubleStatus.push({
                                dupKey: dupKey,
                                nama: pegEksis.nama || namaPegawai,
                                nip: nipPegawai,
                                sekolah: pegEksis.sekolah || namaSekolah,
                                statusAda: statusFileArr.join(' / '),
                                tanggal: tglRapi
                            });
                        }
                        return; // Tolak status ganda
                    }

                    if (status === 'IZIN') riwayatHarian[key].izin = 1;
                    else if (status === 'CUTI') riwayatHarian[key].cuti = 1;
                    else if (status === 'SAKIT') riwayatHarian[key].sakit = 1;
                    else if (status === 'DINAS LUAR' || status === 'DL') riwayatHarian[key].dinasLuar = 1;

                    let hasKeterangan = (riwayatHarian[key].izin > 0 || riwayatHarian[key].cuti > 0 || riwayatHarian[key].sakit > 0 || riwayatHarian[key].dinasLuar > 0);

                    if (hasKeterangan) {
                        riwayatHarian[key].datang = null;
                        riwayatHarian[key].pulang = null;
                    } else {
                        if (status === 'MASUK' || status === 'DATANG') {
                            if (riwayatHarian[key].datang === null || jam < riwayatHarian[key].datang) {
                                riwayatHarian[key].datang = jam;
                            }
                        } else if (status === 'PULANG') {
                            if (riwayatHarian[key].pulang === null || jam > riwayatHarian[key].pulang) {
                                riwayatHarian[key].pulang = jam;
                            }
                        }
                    }
                });

                // Reset hitungan dummyAbsensi sebelum rekap ulang
                dummyAbsensi.forEach(a => {
                    a.hadir = 0;
                    a.terlambatMin = 0;
                    a.cepatPulangMin = 0;
                    a.izin = 0;
                    a.cuti = 0;
                    a.sakit = 0;
                    a.dinasLuar = 0;
                });

                // Hitung keterlambatan & cepat pulang (Aturan Pergub Sulsel 2026: Lupa masuk/pulang = 225 menit)
                Object.values(riwayatHarian).forEach(record => {
                    let hadirBaru = 0, terlambatBaru = 0, cptPulangBaru = 0;
                    let isAdaKet = (record.izin > 0 || record.cuti > 0 || record.sakit > 0 || record.dinasLuar > 0);

                    // Cek data lama di DB terlebih dahulu (pakai penanda denda 225)
                    let tglCek = parseTanggalLog(record.tanggal);
                    let nipCek = String(record.nip).replace(/['\s]/g, '');
                    let existingLog = dummyLogHarian.find(l => {
                        let lYear = parseInt(l.yyyy || 0); if (lYear < 100) lYear += 2000;
                        return String(l.nip || '').replace(/['\s]/g, '') === nipCek && parseInt(l.dd) === tglCek.dd && parseInt(l.mm) === tglCek.mm && lYear === tglCek.yyyy;
                    });
                    let sudahAdaMasukDB = existingLog && parseInt(existingLog.hadir) === 1 && parseInt(existingLog.terlambatMin) < 225;
                    let sudahAdaPulangDB = existingLog && parseInt(existingLog.hadir) === 1 && parseInt(existingLog.cepatPulangMin) < 225;
                    let tglRapi = `${String(tglCek.dd).padStart(2, '0')}/${String(tglCek.mm).padStart(2, '0')}/${tglCek.yyyy}`;

                    if (isAdaKet) {
                        hadirBaru = 0; terlambatBaru = 0; cptPulangBaru = 0;
                    } else if (record.datang !== null || record.pulang !== null) {
                        hadirBaru = 1;

                        if (record.datang !== null) {
                            if (sudahAdaMasukDB) {
                                let dupKey = nipCek + "_" + tglRapi + "_MASUK";
                                if (!asnDoubleStatus.some(x => x.dupKey === dupKey)) {
                                    asnDoubleStatus.push({ dupKey, nama: record.nama, nip: record.nip, sekolah: record.sekolah, statusAda: 'MASUK', tanggal: tglRapi });
                                }
                                terlambatBaru = parseInt(existingLog.terlambatMin) || 0;
                          } else {
                              let [jamD, mntD] = record.datang.split(':').map(Number);
                              let totalDatangMnt = (jamD * 60) + mntD;
                              terlambatBaru = totalDatangMnt > (8 * 60) ? totalDatangMnt - (8 * 60) : 0;
                          }
                        } else {
                            terlambatBaru = sudahAdaMasukDB ? (parseInt(existingLog.terlambatMin) || 0) : 225;
                        }

                        if (record.pulang !== null) {
                            if (sudahAdaPulangDB) {
                                let dupKey = nipCek + "_" + tglRapi + "_PULANG";
                                if (!asnDoubleStatus.some(x => x.dupKey === dupKey)) {
                                    asnDoubleStatus.push({ dupKey, nama: record.nama, nip: record.nip, sekolah: record.sekolah, statusAda: 'PULANG', tanggal: tglRapi });
                                }
                                cptPulangBaru = parseInt(existingLog.cepatPulangMin) || 0;
                            } else {
                                let [jamP, mntP] = record.pulang.split(':').map(Number);
                                let totalPulangMnt = (jamP * 60) + mntP;
                                cptPulangBaru = totalPulangMnt < ((15 * 60) + 30) ? ((15 * 60) + 30) - totalPulangMnt : 0;
                            }
                        } else {
                            cptPulangBaru = sudahAdaPulangDB ? (parseInt(existingLog.cepatPulangMin) || 0) : 225;
                        }
                    }

                    let tglObj = parseTanggalLog(record.tanggal);
                    let yyyy = tglObj.yyyy; let mm = tglObj.mm; let dd = tglObj.dd;

                    let matchSekolah = dummySekolah.find(s => s.nama.toUpperCase().includes(record.sekolah.toUpperCase()));
                    let idSekolahVal = matchSekolah ? matchSekolah.id : "ALL";
                    let namaSekolahFinal = matchSekolah ? matchSekolah.nama : record.sekolah;

                    // Pencarian Indeks Log Eksis berdasarkan Hari, Bulan, dan Tahun
                    let cleanRecNip = String(record.nip).replace(/['\s]/g, '');
                    let existingIndex = dummyLogHarian.findIndex(l => {
                        let cleanNipLog = String(l.nip || l.NIP || '').replace(/['\s]/g, '');
                        let lYear = parseInt(l.yyyy || l.Tahun || 0);
                        if (lYear < 100) lYear += 2000;
                        let lMonth = parseInt(l.mm || l.Bulan || 0);
                        let lDay = parseInt(l.dd || l.Hari || 0);

                        return cleanNipLog === cleanRecNip && 
                               lDay === dd && 
                               lMonth === mm && 
                               lYear === yyyy;
                    });

                    let logData = {
                        nip: record.nip, nama: record.nama, sekolah: namaSekolahFinal, sekolahId: idSekolahVal,
                        tanggalStr: record.tanggal, yyyy: yyyy, mm: mm, dd: dd,
                        hadir: hadirBaru, terlambatMin: terlambatBaru, cepatPulangMin: cptPulangBaru,
                        izin: record.izin || 0, cuti: record.cuti || 0, sakit: record.sakit || 0, dinasLuar: record.dinasLuar || 0,
                        jamDatang: record.datang || '',
                        jamPulang: record.pulang || ''
                    };

                    if (existingIndex !== -1) {
                        dummyLogHarian[existingIndex] = logData;
                    } else {
                        dummyLogHarian.push(logData);
                    }

                    let indexPegawai = dummyAbsensi.findIndex(p => String(p.nip).trim() === String(record.nip).trim());
                    if (indexPegawai !== -1) {
                        dummyAbsensi[indexPegawai].hadir += hadirBaru;
                        dummyAbsensi[indexPegawai].terlambatMin += terlambatBaru;
                        dummyAbsensi[indexPegawai].cepatPulangMin += cptPulangBaru;
                        dummyAbsensi[indexPegawai].izin += (record.izin || 0);
                        dummyAbsensi[indexPegawai].cuti += (record.cuti || 0);
                        dummyAbsensi[indexPegawai].sakit += (record.sakit || 0);
                        dummyAbsensi[indexPegawai].dinasLuar += (record.dinasLuar || 0);
                    } else {
                        dummyAbsensi.push({
                            id: Date.now() + Math.random(),
                            nama: record.nama, nip: record.nip, sekolah: namaSekolahFinal, sekolahId: idSekolahVal,
                            hariKerja: 22, hadir: hadirBaru, terlambatMin: terlambatBaru, cepatPulangMin: cptPulangBaru,
                            izin: record.izin || 0, cuti: record.cuti || 0, sakit: record.sakit || 0, dinasLuar: record.dinasLuar || 0, tanpaKet: 0
                        });
                    }
                });

                sinkronkanMasterKeAbsensi();

                if (typeof google !== 'undefined' && google.script && google.script.run) {
                    google.script.run.simpanRekapAbsenKeSheet(dummyAbsensi);
                    google.script.run.simpanLogHarianKeSheet(dummyLogHarian);
                }

                renderRekapAbsen(document.getElementById('content-area'));

                if (asnDoubleStatus.length > 0 || asnTidakTerdaftar.length > 0) {
                    let htmlPeringatan = '';

                    if (asnDoubleStatus.length > 0) {
                        let listDoubleHtml = asnDoubleStatus.map(x => 
                            `<div class="border-b border-red-200 py-2 text-left text-xs">
                                <p class="text-slate-800 leading-relaxed">
                                    ASN <b class="text-red-700">${x.nama}</b> (NIP: <b class="font-mono">${x.nip}</b>, <b>${x.sekolah}</b>) sudah ada <b class="text-red-700 uppercase">${x.statusAda}</b> di tanggal <b>${x.tanggal}</b>.
                                </p>
                            </div>`
                        ).join('');

                        htmlPeringatan += `
                            <div class="text-xs text-slate-700 mb-2 text-left">
                                <b class="text-red-600">PERINGATAN DOUBLE INPUT:</b> Data berikut <b>DITOLAK</b> karena sudah tersimpan di database pada tanggal yang sama:
                            </div>
                            <div class="bg-red-50 border border-red-200 rounded p-2.5 max-h-48 overflow-y-auto mb-3">
                                ${listDoubleHtml}
                            </div>
                        `;
                    }

                    if (asnTidakTerdaftar.length > 0) {
                        let listHtml = asnTidakTerdaftar.map(x => 
                            `<div class="border-b border-slate-200 py-1.5 text-left text-xs">
                                <p class="font-bold text-slate-800">${x.nama}</p>
                                <p class="text-slate-500 font-mono">NIP: ${x.nip} | ${x.sekolah}</p>
                            </div>`
                        ).join('');

                        htmlPeringatan += `
                            <div class="text-xs text-slate-700 mb-2 text-left">
                                <b>PERINGATAN NIP TIDAK TERDAFTAR:</b> Terdapat <b>${asnTidakTerdaftar.length} ASN</b> yang tidak dibaca karena belum ada di Master Pegawai:
                            </div>
                            <div class="bg-slate-50 border border-slate-200 rounded p-2 max-h-40 overflow-y-auto">
                                ${listHtml}
                            </div>
                        `;
                    }

                    Swal.fire({
                        icon: 'warning',
                        title: 'Peringatan Unggah Data',
                        html: htmlPeringatan,
                        confirmButtonText: 'Mengerti',
                        confirmButtonColor: '#ef4444'
                    });
                } else {
                    Swal.fire('Berhasil!', 'Log absensi berhasil diunggah & direkap otomatis.', 'success');
                }
            }
        } catch (err) {
            Swal.fire('Error', 'Gagal memproses file log absensi: ' + err.message, 'error');
        }
    };
    reader.readAsArrayBuffer(file);
    event.target.value = '';
}

        function downloadExcelAbsen() {
            downloadExcelAbsenInternal("ALL");
        }
            
        function renderLaporan(container) {
            if(!container) return;
            
            let now = new Date();
            let currentBulan = now.getMonth() + 1;
            let currentTahun = now.getFullYear();

            let namaBulan = [
                "Januari", "Februari", "Maret", "April", "Mei", "Juni", 
                "Juli", "Agustus", "September", "Oktober", "November", "Desember"
            ];

            let optionBulan = namaBulan.map((b, idx) => {
                let val = idx + 1;
                return `<option value="${val}" ${val === currentBulan ? 'selected' : ''}>${b}</option>`;
            }).join('');

            let tahunList = [2024, 2025, 2026, 2027, 2028, 2029, 2030];
            let optionTahun = tahunList.map(t => {
                return `<option value="${t}" ${t === currentTahun ? 'selected' : ''}>${t}</option>`;
            }).join('');

            container.innerHTML = `
                <div class="glass-card p-6 mb-6 flex flex-wrap justify-between items-end bg-red-50/50 border border-red-100 gap-4">
                    <div class="flex gap-4 items-end flex-wrap">
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Pilih Bulan</label>
                            <select id="filterBulanIndisipliner" class="p-2 border border-slate-300 rounded text-sm w-40 bg-white">
                                ${optionBulan}
                            </select>
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Pilih Tahun</label>
                            <select id="filterTahunIndisipliner" class="p-2 border border-slate-300 rounded text-sm w-32 bg-white">
                                ${optionTahun}
                            </select>
                        </div>
                        <button onclick="terapkanFilterIndisipliner()" class="bg-red-600 hover:bg-red-700 text-white px-4 py-2 rounded text-sm font-semibold flex items-center gap-2">
                            <i class="fa-solid fa-filter"></i> Filter Laporan
                        </button>
                        <button onclick="downloadExcelIndisipliner()" class="bg-emerald-600 hover:bg-emerald-700 text-white px-4 py-2 rounded text-sm font-semibold flex items-center gap-2">
                            <i class="fa-solid fa-file-excel"></i> Export Excel
                        </button>
                    </div>
                    <div class="text-xs text-slate-500 font-medium">
                        <i class="fa-solid fa-circle-info text-red-500 mr-1"></i> Sumber: <b>Sheet Rekap_Absen</b> | Menampilkan ASN dengan <b>Tanpa Keterangan &ge; 1 Hari</b> (Urut Terbanyak)
                    </div>
                </div>

                <div class="glass-card p-6">
                    <div class="flex flex-wrap justify-between items-center mb-4 gap-2">
                        <h3 class="font-bold text-slate-700 text-lg flex items-center gap-2">
                            <i class="fa-solid fa-user-xmark text-red-600"></i> Daftar Pegawai Indisipliner
                        </h3>
                        <span id="labelPeriodeIndisipliner" class="text-xs font-bold bg-red-100 text-red-800 px-3 py-1 rounded-full"></span>
                    </div>
                    <div class="overflow-x-auto">
                        <table class="w-full text-left border-collapse">
                            <thead>
                                <tr class="bg-red-600 text-white text-xs uppercase">
                                    <th class="p-3 text-center w-10">No</th>
                                    <th class="p-3">Nama Pegawai</th>
                                    <th class="p-3">NIP</th>
                                    <th class="p-3">Sekolah</th>
                                    <th class="p-3 text-center">Hari Kerja</th>
                                    <th class="p-3 text-center">Hadir</th>
                                    <th class="p-3 text-center">Terlambat</th>
                                    <th class="p-3 text-center">Cepat Pulang</th>
                                    <th class="p-3 text-center">Izin</th>
                                    <th class="p-3 text-center">Cuti</th>
                                    <th class="p-3 text-center">Sakit</th>
                                    <th class="p-3 text-center">DL</th>
                                    <th class="p-3 text-center bg-red-800">Tanpa Ket.</th>
                                </tr>
                            </thead>
                            <tbody id="bodyIndisipliner"></tbody>
                        </table>
                    </div>
                    
                    <div id="paginationIndisipliner" class="flex justify-center mt-6 gap-2 flex-wrap"></div>
                </div>
            `;

            terapkanFilterIndisipliner();
        }

        function downloadTemplatePegawai() {
            let csvContent = "data:text/csv;charset=utf-8,";
            csvContent += "nip,nama,sekolah,photo_uploaded\n";
            csvContent += "198001012005011001,Nama Pegawai Contoh,SMAN 1 WAJO,False\n";
            csvContent += "198502022010022002,Budi Santoso,SMKN 6 WAJO,False\n";
    
            let encodedUri = encodeURI(csvContent);
            let link = document.createElement("a");
            link.setAttribute("href", encodedUri);
            link.setAttribute("download", "Template_Data_Pegawai.csv");
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
        }

        function downloadTemplateSekolah() {
            let csvContent = "data:text/csv;charset=utf-8,";
            csvContent += "Nama Sekolah,NPSN,Kepala Sekolah,NIP\n";
            csvContent += "SMAN 1 CONTOH,10001111,Nama Kepsek Contoh,197001012000011001\n";
            csvContent += "SMKN 2 CONTOH,10002222,Ahmad Subarjo,197203032005011003\n";
    
            let encodedUri = encodeURI(csvContent);
            let link = document.createElement("a");
            link.setAttribute("href", encodedUri);
            link.setAttribute("download", "Template_Data_Sekolah.csv");
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
        }

        function terapkanFilterIndisipliner(page = 1, skipFetch = false) {
            const tbody = document.getElementById('bodyIndisipliner');
            if (!tbody) return;

            // Tarik data terbaru langsung dari Spreadsheet sheet Rekap_Absen
            if (!skipFetch && typeof google !== 'undefined' && google.script && google.script.run) {
                tbody.innerHTML = `<tr><td colspan="13" class="p-6 text-center text-slate-500 text-sm"><i class="fa-solid fa-spinner fa-spin text-red-600 mr-2"></i> Menarik data terbaru dari sheet <b>Rekap_Absen</b>...</td></tr>`;
                google.script.run
                    .withSuccessHandler(function(db) {
                        if (db && Array.isArray(db.absensi)) {
                            dummyAbsensi = db.absensi;
                        }
                        renderTabelIndisiplinerDariRekap(page);
                    })
                    .withFailureHandler(function() {
                        renderTabelIndisiplinerDariRekap(page);
                    })
                    .ambilSemuaDataFromSheet();
                return;
            }

            renderTabelIndisiplinerDariRekap(page);
        }

        function renderTabelIndisiplinerDariRekap(page = 1) {
            const elBulan = document.getElementById('filterBulanIndisipliner');
            const elTahun = document.getElementById('filterTahunIndisipliner');
            const tbody = document.getElementById('bodyIndisipliner');
            const labelPeriode = document.getElementById('labelPeriodeIndisipliner');
            const pagContainer = document.getElementById('paginationIndisipliner');

            if (!tbody) return;

            let selectedMonth = elBulan ? parseInt(elBulan.value) : (new Date().getMonth() + 1);
            let selectedYear = elTahun ? parseInt(elTahun.value) : new Date().getFullYear();

            let namaBulan = [
                "Januari", "Februari", "Maret", "April", "Mei", "Juni", 
                "Juli", "Agustus", "September", "Oktober", "November", "Desember"
            ];

            if (labelPeriode) {
                labelPeriode.innerText = `Periode: ${namaBulan[selectedMonth - 1]} ${selectedYear} (Sheet Rekap_Absen)`;
            }

            // Saring ASN dari sheet Rekap_Absen yang memiliki Tanpa Keterangan >= 1 (0 tidak tampil)
            let dataBulanIni = ambilDataRekapTerfilter("ALL", selectedMonth, selectedYear);
            let filtered = dataBulanIni.filter(a => (parseInt(a.tanpaKet) || 0) >= 1);

            filtered.sort((a, b) => {
                let tkA = parseInt(a.tanpaKet) || 0;
                let tkB = parseInt(b.tanpaKet) || 0;
                if (tkB !== tkA) {
                    return tkB - tkA;
                }
                return (parseInt(b.terlambatMin) || 0) - (parseInt(a.terlambatMin) || 0);
            });

            if (filtered.length === 0) {
                tbody.innerHTML = `<tr><td colspan="13" class="p-6 text-center text-slate-500 font-medium">Tidak ada ASN pada sheet <b>Rekap_Absen</b> yang memiliki Tanpa Keterangan.</td></tr>`;
                if (pagContainer) pagContainer.innerHTML = '';
                return;
            }

            let limit = 50;
            let totalPages = Math.ceil(filtered.length / limit);
            if (page < 1) page = 1;
            if (page > totalPages) page = totalPages;

            let startIndex = (page - 1) * limit;
            let paginated = filtered.slice(startIndex, startIndex + limit);

            tbody.innerHTML = paginated.map((a, i) => `
                <tr class="border-b border-slate-100 hover:bg-red-50/50 text-sm">
                    <td class="p-3 text-center font-bold text-slate-500">${startIndex + i + 1}</td>
                    <td class="p-3 font-semibold text-slate-800">${a.nama}</td>
                    <td class="p-3 text-slate-500 font-mono text-xs">${a.nip}</td>
                    <td class="p-3 text-slate-600">${a.sekolah || '-'}</td>
                    <td class="p-3 text-center font-bold text-indigo-600 bg-indigo-50/50">${a.hariKerja || 0} Hari</td>
                    <td class="p-3 text-center font-bold text-blue-600">${a.hadir || 0}</td>
                    <td class="p-3 text-center text-orange-600 font-semibold">${a.terlambatMin || 0} Mnt</td>
                    <td class="p-3 text-center text-yellow-600 font-semibold">${a.cepatPulangMin || 0} Mnt</td>
                    <td class="p-3 text-center text-emerald-600 font-semibold">${a.izin || 0}</td>
                    <td class="p-3 text-center text-teal-600 font-semibold">${a.cuti || 0}</td>
                    <td class="p-3 text-center text-purple-600 font-semibold">${a.sakit || 0}</td>
                    <td class="p-3 text-center text-cyan-600 font-semibold">${a.dinasLuar || 0}</td>
                    <td class="p-3 text-center text-red-700 font-extrabold bg-red-100/80">${a.tanpaKet || 0} Hari</td>
                </tr>
            `).join('');

            if (pagContainer) {
                let paginationHtml = '';
                if (totalPages > 1) {
                    for (let p = 1; p <= totalPages; p++) {
                        paginationHtml += `<button onclick="terapkanFilterIndisipliner(${p}, true)" class="px-3 py-1 rounded text-sm font-semibold transition-all ${p === page ? 'bg-red-600 text-white shadow-md' : 'bg-slate-200 text-slate-700 hover:bg-slate-300'}">${p}</button>`;
                    }
                }
                pagContainer.innerHTML = paginationHtml;
            }
        }

        function downloadExcelIndisipliner() {
            const filterBlnVal = document.getElementById('filterBulanIndisipliner') ? parseInt(document.getElementById('filterBulanIndisipliner').value) : (new Date().getMonth() + 1);
            const filterThnVal = document.getElementById('filterTahunIndisipliner') ? parseInt(document.getElementById('filterTahunIndisipliner').value) : new Date().getFullYear();
            
            let namaBulan = ["Januari", "Februari", "Maret", "April", "Mei", "Juni", "Juli", "Agustus", "September", "Oktober", "November", "Desember"];
            let dataBulanIni = ambilDataRekapTerfilter("ALL", filterBlnVal, filterThnVal);
            let dataIndisipliner = dataBulanIni
                .filter(p => (parseInt(p.tanpaKet) || 0) >= 1)
                .map(p => ({
                    nama: p.nama,
                    nip: "'" + String(p.nip || '').replace(/['\s]/g, ''),
                    sekolah: p.sekolah || '-',
                    hariKerja: parseInt(p.hariKerja) || 0,
                    hadir: parseInt(p.hadir) || 0,
                    terlambatMin: parseInt(p.terlambatMin) || 0,
                    cepatPulangMin: parseInt(p.cepatPulangMin) || 0,
                    izin: parseInt(p.izin) || 0,
                    cuti: parseInt(p.cuti) || 0,
                    sakit: parseInt(p.sakit) || 0,
                    dinasLuar: parseInt(p.dinasLuar) || 0,
                    tanpaKet: parseInt(p.tanpaKet) || 0
                }));

            dataIndisipliner.sort((a, b) => b.tanpaKet - a.tanpaKet || b.terlambatMin - a.terlambatMin); 

            if(dataIndisipliner.length === 0) {
                Swal.fire('Kosong', 'Tidak ada data ASN dengan Tanpa Keterangan pada sheet Rekap_Absen.', 'warning');
                return;
            }

            let dataExport = dataIndisipliner.map((a, i) => ({
                'No': i + 1,
                'Nama Pegawai': a.nama,
                'NIP': a.nip,
                'Sekolah': a.sekolah,
                'Hari Kerja': a.hariKerja,
                'Hadir': a.hadir,
                'Keterlambatan (Mnt)': a.terlambatMin,
                'Cepat Pulang (Mnt)': a.cepatPulangMin,
                'Izin': a.izin,
                'Cuti': a.cuti,
                'Sakit': a.sakit,
                'Dinas Luar': a.dinasLuar,
                'Tanpa Keterangan': a.tanpaKet
            }));

            let today = new Date();
            let dateStr = today.toLocaleDateString('id-ID', {day: 'numeric', month: 'long', year: 'numeric'});
            
            dataExport.push({}); 
            dataExport.push({ 'Izin/Sakit/DL': '', 'Tanpa Keterangan': `.................., ${dateStr}` });
            dataExport.push({ 'Izin/Sakit/DL': '', 'Tanpa Keterangan': 'Mengetahui,' });
            dataExport.push({ 'Izin/Sakit/DL': '', 'Tanpa Keterangan': 'Kepala Sekolah' });
            dataExport.push({}); dataExport.push({}); dataExport.push({}); 
            dataExport.push({ 'Izin/Sakit/DL': '', 'Tanpa Keterangan': 'NAMA' });
            dataExport.push({ 'Izin/Sakit/DL': '', 'Tanpa Keterangan': 'NIP. ....................' });

            let namaFile = `Laporan_Indisipliner_Semua_Sekolah_${namaBulan[filterBlnVal - 1]}_${filterThnVal}.xlsx`;

            let ws = XLSX.utils.json_to_sheet(dataExport);
            ws['!cols'] = [{wch: 5}, {wch: 35}, {wch: 25}, {wch: 30}, {wch: 12}, {wch: 10}, {wch: 18}, {wch: 18}, {wch: 15}, {wch: 25}];

            let wb = XLSX.utils.book_new();
            XLSX.utils.book_append_sheet(wb, ws, "Lap. Indisipliner");
            XLSX.writeFile(wb, namaFile);
        }
        // ==========================================
// FITUR EDIT ABSENSI ASN (VALIDASI KETAT NIP + TANGGAL)
// ==========================================

function renderEditAbsensi(container) {
    if(!container) return;

    let now = new Date();
    let currentBulan = now.getMonth() + 1;
    let currentTahun = now.getFullYear();

    let optionsSekolah = `<option value="ALL">Semua Sekolah</option>` + 
        dummySekolah.map(s => `<option value="${s.id}">${s.nama}</option>`).join('');

    let optionTanggal = buildOptionTanggalLengkap(currentTahun, currentBulan, false);

    let namaBulan = ["Januari", "Februari", "Maret", "April", "Mei", "Juni", "Juli", "Agustus", "September", "Oktober", "November", "Desember"];
    let optionBulan = namaBulan.map((b, idx) => `<option value="${idx + 1}" ${(idx + 1) === currentBulan ? 'selected' : ''}>${b}</option>`).join('');
    let tahunList = [2024, 2025, 2026, 2027, 2028, 2029, 2030];
    let optionTahun = tahunList.map(t => `<option value="${t}" ${t === currentTahun ? 'selected' : ''}>${t}</option>`).join('');

    container.innerHTML = `
        <div class="glass-card p-6 mb-6 border-l-4 border-red-500 bg-red-50 shadow-sm">
            <h3 class="text-red-700 font-bold flex items-center gap-2">
                <i class="fa-solid fa-triangle-exclamation text-2xl"></i> 
                PERHATIAN: Pastikan sebelum ke menu ini sudah ada Surat Keterangan dari Kepala Sekolah!
            </h3>
        </div>

        <div class="glass-card p-6 mb-6 flex flex-wrap items-end gap-3 bg-white border border-slate-200">
            <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">NIP ASN <span class="text-red-600">*Wajib</span></label>
                <input type="text" id="cariNipEdit" class="p-2 border border-slate-300 rounded text-sm w-48 font-mono" placeholder="Masukkan NIP">
            </div>
            <div>
                <label class="block text-xs font-semibold text-slate-600 mb-1">Pilih Sekolah</label>
                <select id="cariSekolahEdit" class="p-2 border border-slate-300 rounded text-sm min-w-[180px] bg-white">${optionsSekolah}</select>
            </div>
            <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Tanggal <span class="text-red-600">*Wajib</span></label>
                <select id="cariTglEdit" class="p-2 border border-slate-300 rounded text-sm w-36 bg-white">${optionTanggal}</select>
            </div>
            <div>
                <label class="block text-xs font-semibold text-slate-600 mb-1">Bulan</label>
                <select id="cariBlnEdit" class="p-2 border border-slate-300 rounded text-sm w-36 bg-white">${optionBulan}</select>
            </div>
            <div>
                <label class="block text-xs font-semibold text-slate-600 mb-1">Tahun</label>
                <select id="cariThnEdit" class="p-2 border border-slate-300 rounded text-sm w-28 bg-white">${optionTahun}</select>
            </div>
            <button onclick="cariDataUntukEdit()" class="bg-blue-600 hover:bg-blue-700 text-white px-5 py-2 rounded text-sm font-semibold flex items-center gap-2 transition-all">
                <i class="fa-solid fa-search"></i> Cari Data
            </button>
        </div>

        <div class="glass-card p-6" id="areaHasilEdit">
            <p class="text-center text-slate-500 text-sm py-4">Silakan masukkan NIP dan pilih Tanggal lalu klik <b>Cari Data</b>.</p>
        </div>
    `;
}

function cariDataUntukEdit() {
    let nipInput = document.getElementById('cariNipEdit').value.trim();
    let idSekolah = document.getElementById('cariSekolahEdit').value;
    let tglVal = document.getElementById('cariTglEdit').value;
    let blnVal = document.getElementById('cariBlnEdit').value;
    let thnVal = document.getElementById('cariThnEdit').value;
    let areaHasil = document.getElementById('areaHasilEdit');

    // VALIDASI KETAT: JIKA NIP ATAU TANGGAL KOSONG, PENCARIAN DITOLAK
    if (nipInput === '' || tglVal === '') {
        Swal.fire({
            icon: 'warning',
            title: 'Pencarian Ditolak!',
            html: '<div class="text-left text-sm text-slate-700"><p class="font-bold text-red-600 mb-1">Peringatan Keamanan Data:</p><p>Admin <b>WAJIB mengisi NIP ASN</b> dan <b>memilih Tanggal</b> sebelum data dapat ditampilkan.</p></div>',
            confirmButtonColor: '#ef4444',
            confirmButtonText: 'Mengerti'
        });
        return;
    }

    let cleanNipInput = nipInput.replace(/['\s]/g, '');

    // PENJARINGAN DATA LOG HARIAN KETAT PER NIP & TANGGAL
    let logDitemukan = dummyLogHarian.filter(l => {
        let cleanNipLog = String(l.nip || '').replace(/['\s]/g, '');

        let matchNip = (cleanNipLog === cleanNipInput);
        let matchSekolah = (idSekolah === "ALL" || String(l.sekolahId) === String(idSekolah));
        let matchTgl = (parseInt(l.dd) === parseInt(tglVal));
        let matchBln = (blnVal === "ALL" || parseInt(l.mm) === parseInt(blnVal));
        let matchThn = (thnVal === "ALL" || parseInt(l.yyyy) === parseInt(thnVal));

        return matchNip && matchSekolah && matchTgl && matchBln && matchThn;
    });

    if (logDitemukan.length === 0) {
        let pegMaster = dummyPegawai.find(p => String(p.nip || '').replace(/['\s]/g, '') === cleanNipInput);
        if (!pegMaster) {
            areaHasil.innerHTML = `<p class="text-center text-red-500 text-sm font-bold py-6">NIP ${nipInput} tidak terdaftar di Master Data Pegawai.</p>`;
            return;
        }
        let matchSek = dummySekolah.find(s => s.nama.toUpperCase().includes((pegMaster.sekolah || '').toUpperCase()));
        let idSekMaster = matchSek ? matchSek.id : "ALL";

        if (idSekolah !== "ALL" && String(idSekMaster) !== String(idSekolah)) {
            areaHasil.innerHTML = `<p class="text-center text-red-500 text-sm font-bold py-6">ASN dengan NIP ${nipInput} tidak berada di sekolah yang dipilih.</p>`;
            return;
        }

        // Buat baris sementara (Tanpa Keterangan = 1) agar tetap bisa diedit jadi Hadir/Izin/Cuti/Sakit/DL
        logDitemukan = [{
            nip: pegMaster.nip,
            nama: pegMaster.nama,
            sekolah: pegMaster.sekolah || '-',
            sekolahId: idSekMaster,
            tanggalStr: `${thnVal}-${String(blnVal).padStart(2, '0')}-${String(tglVal).padStart(2, '0')}`,
            yyyy: parseInt(thnVal),
            mm: parseInt(blnVal),
            dd: parseInt(tglVal),
            hadir: 0, terlambatMin: 0, cepatPulangMin: 0,
            izin: 0, cuti: 0, sakit: 0, dinasLuar: 0
        }];
    }

    let rows = logDitemukan.map((l, index) => {
        // TAMPILAN TANGGAL RINGKAS (DD/MM/YYYY)
        let ddStr = String(l.dd || 1).padStart(2, '0');
        let mmStr = String(l.mm || 1).padStart(2, '0');
        let yyyyStr = l.yyyy || new Date().getFullYear();
        let tglFormatRapi = `${ddStr}/${mmStr}/${yyyyStr}`;

        return `
            <tr class="border-b border-slate-100 hover:bg-slate-50 text-sm">
                <td class="p-3 text-center text-slate-500 font-semibold">${index + 1}</td>
                <td class="p-3 font-bold text-slate-700 font-mono">${tglFormatRapi}</td>
                <td class="p-3 font-semibold text-blue-950">${l.nama}</td>
                <td class="p-3 text-center">
                    <input type="number" id="editHadir_${index}" value="${l.hadir || 0}" min="0" max="1" oninput="aturStatusEdit(${index}, 'hadir')" class="w-14 p-1 border border-slate-300 rounded text-center font-bold text-blue-600 focus:outline-blue-500">
                </td>
                <td class="p-3 text-center">
                    <input type="number" id="editTerlambat_${index}" value="${l.terlambatMin || 0}" min="0" class="w-16 p-1 border border-slate-300 rounded text-center font-bold text-orange-600">
                </td>
                <td class="p-3 text-center">
                    <input type="number" id="editCepatPulang_${index}" value="${l.cepatPulangMin || 0}" min="0" class="w-16 p-1 border border-slate-300 rounded text-center font-bold text-yellow-600">
                </td>
                <td class="p-3 text-center">
                    <input type="number" id="editIzin_${index}" value="${l.izin || l.izinSakit || 0}" min="0" max="1" oninput="aturStatusEdit(${index}, 'izin')" class="w-14 p-1 border border-slate-300 rounded text-center font-bold text-emerald-600">
                </td>
                <td class="p-3 text-center">
                    <input type="number" id="editCuti_${index}" value="${l.cuti || 0}" min="0" max="1" oninput="aturStatusEdit(${index}, 'cuti')" class="w-14 p-1 border border-slate-300 rounded text-center font-bold text-teal-600">
                </td>
                <td class="p-3 text-center">
                    <input type="number" id="editSakit_${index}" value="${l.sakit || 0}" min="0" max="1" oninput="aturStatusEdit(${index}, 'sakit')" class="w-14 p-1 border border-slate-300 rounded text-center font-bold text-purple-600">
                </td>
                <td class="p-3 text-center">
                    <input type="number" id="editDinasLuar_${index}" value="${l.dinasLuar || 0}" min="0" max="1" oninput="aturStatusEdit(${index}, 'dl')" class="w-14 p-1 border border-slate-300 rounded text-center font-bold text-cyan-600">
                </td>
                <td class="p-3 text-center bg-red-50/60">
                    <input type="number" id="editTanpaKet_${index}" value="${((parseInt(l.hadir)||0)+(parseInt(l.izin||l.izinSakit)||0)+(parseInt(l.cuti)||0)+(parseInt(l.sakit)||0)+(parseInt(l.dinasLuar)||0))===0 ? 1 : 0}" min="0" max="1" oninput="aturStatusEdit(${index}, 'tk')" class="w-14 p-1 border border-red-300 rounded text-center font-bold text-red-600">
                </td>
                <td class="p-3 text-center">
                   <button onclick="konfirmasiSimpanEdit('${l.nip}', '${(l.tanggalStr || '') + '|' + l.dd + '|' + l.mm + '|' + yyyyStr}', ${index}, decodeURIComponent('${encodeURIComponent(l.nama || '')}'), decodeURIComponent('${encodeURIComponent(l.sekolah || '-')}'))" class="bg-orange-500 hover:bg-orange-600 text-white px-3 py-1.5 rounded text-xs font-bold shadow flex items-center gap-1 mx-auto">
                        <i class="fa-solid fa-floppy-disk"></i> Simpan
                    </button>
                </td>
            </tr>
        `;
    }).join('');

    areaHasil.innerHTML = `
        <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse bg-white">
                <thead>
                    <tr class="bg-slate-800 text-white text-xs uppercase font-bold">
                        <th class="p-3 text-center w-12">No</th>
                        <th class="p-3">Tanggal</th>
                        <th class="p-3">Nama Pegawai</th>
                        <th class="p-3 text-center bg-blue-700">Hadir</th>
                        <th class="p-3 text-center bg-orange-600">Terlambat (Mnt)</th>
                        <th class="p-3 text-center bg-yellow-600">Cepat Pulang (Mnt)</th>
                        <th class="p-3 text-center bg-emerald-600">Izin</th>
                        <th class="p-3 text-center bg-teal-600">Cuti</th>
                        <th class="p-3 text-center bg-purple-600">Sakit</th>
                        <th class="p-3 text-center bg-cyan-600">Dinas Luar</th>
                        <th class="p-3 text-center bg-red-600">Tanpa Ket.</th>
                        <th class="p-3 text-center bg-slate-700">Aksi</th>
                    </tr>
                </thead>
                <tbody>${rows}</tbody>
            </table>
        </div>
    `;
}

function aturStatusEdit(index, tipe) {
    const ids = { hadir: 'editHadir_', izin: 'editIzin_', cuti: 'editCuti_', sakit: 'editSakit_', dl: 'editDinasLuar_', tk: 'editTanpaKet_' };
    const elAktif = document.getElementById(ids[tipe] + index);
    let val = Math.max(0, Math.min(1, parseInt(elAktif.value) || 0));
    elAktif.value = val;

    if (val === 1) {
        Object.entries(ids).forEach(([k, prefix]) => { if (k !== tipe) document.getElementById(prefix + index).value = 0; });
        if (tipe !== 'hadir') {
            document.getElementById('editTerlambat_' + index).value = 0;
            document.getElementById('editCepatPulang_' + index).value = 0;
        }
    }
    let sum = ['hadir', 'izin', 'cuti', 'sakit', 'dl'].reduce((t, k) => t + (parseInt(document.getElementById(ids[k] + index).value) || 0), 0);
    document.getElementById('editTanpaKet_' + index).value = (sum === 0) ? 1 : 0;
}

function konfirmasiSimpanEdit(nip, tanggalStr, index, nama, sekolah) {
    aturStatusEdit(index, 'tk');
    let dataEdit = {
        hadir: parseInt(document.getElementById('editHadir_' + index).value) || 0,
        terlambat: parseInt(document.getElementById('editTerlambat_' + index).value) || 0,
        cepat: parseInt(document.getElementById('editCepatPulang_' + index).value) || 0,
        izin: parseInt(document.getElementById('editIzin_' + index).value) || 0,
        cuti: parseInt(document.getElementById('editCuti_' + index).value) || 0,
        sakit: parseInt(document.getElementById('editSakit_' + index).value) || 0,
        dl: parseInt(document.getElementById('editDinasLuar_' + index).value) || 0,
        tk: parseInt(document.getElementById('editTanpaKet_' + index).value) || 0
    };

    let namaUpper = String(nama).toUpperCase();
    let sekolahUpper = String(sekolah).toUpperCase();

    // MODAL PERINGATAN DESAIN PROFESIONAL & ANIMASI
    Swal.fire({
        html: `
            <style>
                @keyframes floatTriangle {
                    0% { transform: translateY(0) scale(0.95); }
                    50% { transform: translateY(-8px) scale(1.05); }
                    100% { transform: translateY(0) scale(0.95); }
                }
                @keyframes pulseWarningBg {
                    0%, 100% { filter: drop-shadow(0 6px 12px rgba(239, 68, 68, 0.4)); }
                    50% { filter: drop-shadow(0 12px 20px rgba(239, 68, 68, 0.7)); }
                }
                .warning-wrapper {
                    display: flex;
                    flex-direction: column;
                    align-items: center;
                    padding: 8px 4px;
                }
                .warning-triangle-3d {
                    animation: floatTriangle 2.2s infinite ease-in-out, pulseWarningBg 2.2s infinite ease-in-out;
                    width: 76px;
                    height: 70px;
                    background: linear-gradient(145deg, #ff3b30 0%, #dc2626 100%);
                    clip-path: polygon(50% 0%, 0% 100%, 100% 100%);
                    display: flex;
                    align-items: flex-end;
                    justify-content: center;
                    margin-bottom: 14px;
                    position: relative;
                }
                .warning-exclamation {
                    color: #ffffff;
                    font-weight: 900;
                    font-size: 34px;
                    line-height: 1;
                    margin-bottom: 6px;
                    font-family: 'Arial Black', sans-serif;
                }
                .warning-badge {
                    background: #fee2e2;
                    color: #b91c1c;
                    font-weight: 900;
                    font-size: 11px;
                    letter-spacing: 2px;
                    padding: 4px 14px;
                    border-radius: 30px;
                    border: 1px solid #fca5a5;
                    margin-bottom: 12px;
                    display: inline-flex;
                    align-items: center;
                    gap: 6px;
                }
            </style>
            
            <div class="warning-wrapper">
                <div class="warning-triangle-3d">
                    <span class="warning-exclamation">!</span>
                </div>
                <div class="warning-badge">
                    <i class="fa-solid fa-triangle-exclamation"></i> WARNING
                </div>
                <h3 style="font-size: 17px; font-weight: 800; color: #1e293b; margin-bottom: 10px;">PERINGATAN PERUBAHAN ABSENSI</h3>
                <p style="font-size: 13px; color: #475569; line-height: 1.6; margin: 0 5px;">
                    APAKAH ANDA YAKIN MERUBAH ABSENSI ASN<br>
                    <b style="color: #0f172a; font-size: 14px; font-weight: 800;">${namaUpper}</b><br>
                    <span style="font-family: monospace; color: #dc2626; font-weight: 700;">(${nip})</span> - <b style="color: #1e3a8a;">${sekolahUpper}</b>?
                </p>
            </div>
        `,
        showCancelButton: true,
        confirmButtonColor: '#dc2626',
        cancelButtonColor: '#64748b',
        confirmButtonText: '<i class="fa-solid fa-check mr-1"></i> YA, SAYA YAKIN',
        cancelButtonText: 'Batal',
        customClass: {
            popup: 'rounded-2xl p-6 shadow-2xl border border-slate-100'
        }
    }).then((result) => {
        if (result.isConfirmed) {
            prosesSimpanEditAbsen(nip, tanggalStr, dataEdit);
        }
    });
}

// ==========================================================
// FITUR HAPUS PRESENSI (FILTER TANGGAL, BULAN, TAHUN & SINKRONISASI DATABASE)
// ==========================================================

function renderHapusPresensi(container) {
    if(!container) return;

    let now = new Date();
    let currentBulan = now.getMonth() + 1;
    let currentTahun = now.getFullYear();

    let optionsSekolah = `<option value="">-- Wajib Pilih Sekolah --</option>` + 
        dummySekolah.map(s => `<option value="${s.id}">${s.nama}</option>`).join('');
    let tglDefault = `${currentTahun}-${String(currentBulan).padStart(2, '0')}-${String(now.getDate()).padStart(2, '0')}`;

    let namaBulan = [
        "Januari", "Februari", "Maret", "April", "Mei", "Juni", 
        "Juli", "Agustus", "September", "Oktober", "November", "Desember"
    ];

    let optionBulan = namaBulan.map((b, idx) => {
        let val = idx + 1;
        return `<option value="${val}" ${val === currentBulan ? 'selected' : ''}>${b}</option>`;
    }).join('');

    let tahunList = [2024, 2025, 2026, 2027, 2028, 2029, 2030];
    let optionTahun = tahunList.map(t => {
        return `<option value="${t}" ${t === currentTahun ? 'selected' : ''}>${t}</option>`;
    }).join('');

    container.innerHTML = `
        <div class="glass-card p-6 mb-6 border-l-4 border-red-600 bg-red-50 shadow-sm">
            <h3 class="text-red-700 font-bold flex items-center gap-2 text-base">
                <i class="fa-solid fa-triangle-exclamation text-2xl"></i> 
                PERHATIAN: Menu ini menghapus log presensi secara permanen dari server & database Google Sheets!
            </h3>
            <p class="text-xs text-red-600 mt-1">Gunakan filter di bawah untuk memilih tanggal spesifik atau seluruh bulan yang ingin dihapus.</p>
        </div>

        <div class="glass-card p-6 mb-6 flex flex-wrap items-end gap-3 bg-white border border-slate-200">
            <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Pilih Sekolah <span class="text-red-600">*Wajib</span></label>
                <select id="hapusSekolahFilter" class="p-2 border border-slate-300 rounded text-sm min-w-[200px] bg-white">${optionsSekolah}</select>
            </div>
            <div>
                <label class="block text-xs font-semibold text-slate-600 mb-1">NIP ASN (Opsional)</label>
                <input type="text" id="hapusNipFilter" class="p-2 border border-slate-300 rounded text-sm w-48 font-mono bg-white" placeholder="Kosongkan = 1 Sekolah">
            </div>
            <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Tanggal Mulai <span class="text-red-600">*</span></label>
                <input type="date" id="hapusTglMulai" value="${tglDefault}" class="p-2 border border-slate-300 rounded text-sm bg-white">
            </div>
            <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Tanggal Akhir <span class="text-red-600">*</span></label>
                <input type="date" id="hapusTglAkhir" value="${tglDefault}" class="p-2 border border-slate-300 rounded text-sm bg-white">
            </div>
            <button onclick="cariDataUntukHapus()" class="bg-slate-800 hover:bg-slate-900 text-white px-5 py-2 rounded text-sm font-semibold flex items-center gap-2 transition-all">
                <i class="fa-solid fa-search"></i> Cek Data Log
            </button>
        </div>

        <div class="glass-card p-6" id="areaHasilHapus">
            <p class="text-center text-slate-500 text-sm py-4">Silakan tentukan filter Tanggal, Bulan, dan Tahun lalu klik <b>Cek Data Log</b>.</p>
        </div>
    `;
}

function cariDataUntukHapus(page = 1) {
    let idSekolah = document.getElementById('hapusSekolahFilter').value;
    let nipInput = (document.getElementById('hapusNipFilter')?.value || '').replace(/['\s]/g, '');
    let tglMulai = document.getElementById('hapusTglMulai').value;
    let tglAkhir = document.getElementById('hapusTglAkhir').value;
    let areaHasil = document.getElementById('areaHasilHapus');

    // Wajib pilih Sekolah & rentang tanggal
    if (!idSekolah) {
        Swal.fire({ icon: 'warning', title: 'Sekolah Wajib Dipilih', text: 'Silakan pilih Nama Sekolah terlebih dahulu agar beban data tetap ringan.' });
        return;
    }
    if (!tglMulai || !tglAkhir || tglMulai > tglAkhir) {
        Swal.fire({ icon: 'warning', title: 'Rentang Tanggal Tidak Valid', text: 'Pastikan Tanggal Mulai dan Tanggal Akhir sudah diisi dengan benar.' });
        return;
    }

    let sekolahObj = dummySekolah.find(s => String(s.id) === String(idSekolah));
    let nmSekolahCari = sekolahObj ? sekolahObj.nama.toUpperCase() : "";
    let dMulai = new Date(tglMulai + 'T00:00:00');
    let dAkhir = new Date(tglAkhir + 'T23:59:59');

    // Filter data log harian (Sekolah + NIP Opsional + Rentang Tanggal)
    let logDitemukan = dummyLogHarian.filter(l => {
        let matchSekolah = (String(l.sekolahId) === String(idSekolah) || String(l.sekolah || '').toUpperCase().includes(nmSekolahCari));
        let cleanNipLog = String(l.nip || '').replace(/['\s]/g, '');
        let matchNip = (!nipInput || cleanNipLog === nipInput);
        let lYear = parseInt(l.yyyy) < 100 ? parseInt(l.yyyy) + 2000 : parseInt(l.yyyy);
        let logDate = new Date(lYear, parseInt(l.mm) - 1, parseInt(l.dd));
        return matchSekolah && matchNip && logDate >= dMulai && logDate <= dAkhir;
    });

    // Label target hapus untuk tampilan
    let filterLabel = `${tglMulai} s.d. ${tglAkhir}` + (nipInput ? ` | NIP: ${nipInput}` : ` | ${sekolahObj ? sekolahObj.nama : ''}`);

    if(logDitemukan.length === 0) {
        areaHasil.innerHTML = `
            <div class="text-center py-8">
                <i class="fa-solid fa-folder-open text-slate-300 text-5xl mb-3"></i>
                <p class="text-slate-500 font-semibold text-sm">Tidak ditemukan data log presensi pada filter yang dipilih.</p>
            </div>`;
        return;
    }

    // Pengaturan Pagination 50 Data per Halaman
    let limit = 50;
    let totalData = logDitemukan.length;
    let totalPages = Math.ceil(totalData / limit);
    if (page < 1) page = 1;
    if (page > totalPages) page = totalPages;

    let startIndex = (page - 1) * limit;
    let endIndex = Math.min(startIndex + limit, totalData);
    let paginatedLogs = logDitemukan.slice(startIndex, endIndex);

    let rowsPreview = paginatedLogs.map((l, index) => {
        let ddStr = String(l.dd || 1).padStart(2, '0');
        let mmStr = String(l.mm || 1).padStart(2, '0');
        let tglStr = `${ddStr}/${mmStr}/${l.yyyy}`;
        return `
            <tr class="border-b border-slate-100 hover:bg-slate-50 text-xs">
                <td class="p-2 text-center text-slate-500 font-semibold">${startIndex + index + 1}</td>
                <td class="p-2 font-mono font-semibold text-slate-700">${tglStr}</td>
                <td class="p-2 font-semibold text-slate-800">${l.nama}</td>
                <td class="p-2 font-mono text-slate-500">${l.nip}</td>
                <td class="p-2 text-slate-600">${l.sekolah || '-'}</td>
                <td class="p-2 text-center font-bold text-blue-600">${l.hadir || 0}</td>
                <td class="p-2 text-center text-orange-600 font-semibold">${l.terlambatMin || 0}m</td>
                <td class="p-2 text-center text-yellow-600 font-semibold">${l.cepatPulangMin || 0}m</td>
                <td class="p-2 text-center text-emerald-600 font-semibold">${l.izin || 0}</td>
                <td class="p-2 text-center text-teal-600 font-semibold">${l.cuti || 0}</td>
                <td class="p-2 text-center text-purple-600 font-semibold">${l.sakit || 0}</td>
                <td class="p-2 text-center text-cyan-600 font-semibold">${l.dinasLuar || 0}</td>
            </tr>
        `;
    }).join('');

    // Buat Navigasi Halaman (Page 1: 1-50, Page 2: 51-100, dst.)
    let paginationHtml = '';
    if (totalPages > 1) {
        let pageButtons = '';
        let startPage = Math.max(1, page - 2);
        let endPage = Math.min(totalPages, page + 2);

        if (startPage > 1) {
            pageButtons += `<button onclick="cariDataUntukHapus(1)" class="px-3 py-1.5 rounded text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200">1</button>`;
            if (startPage > 2) pageButtons += `<span class="px-1 text-slate-400 text-xs">...</span>`;
        }

        for (let p = startPage; p <= endPage; p++) {
            pageButtons += `<button onclick="cariDataUntukHapus(${p})" class="px-3 py-1.5 rounded text-xs font-bold transition-all ${p === page ? 'bg-slate-800 text-white shadow' : 'bg-slate-100 text-slate-700 hover:bg-slate-200'}">${p}</button>`;
        }

        if (endPage < totalPages) {
            if (endPage < totalPages - 1) pageButtons += `<span class="px-1 text-slate-400 text-xs">...</span>`;
            pageButtons += `<button onclick="cariDataUntukHapus(${totalPages})" class="px-3 py-1.5 rounded text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200">${totalPages}</button>`;
        }

        let jumpOptions = '';
        for (let p = 1; p <= totalPages; p++) {
            let rStart = (p - 1) * limit + 1;
            let rEnd = Math.min(p * limit, totalData);
            jumpOptions += `<option value="${p}" ${p === page ? 'selected' : ''}>Page ${p} (No. ${rStart} - ${rEnd})</option>`;
        }

        paginationHtml = `
            <div class="mt-4 pt-4 border-t border-slate-200 flex flex-wrap justify-between items-center gap-3">
                <p class="text-xs text-slate-500">
                    Menampilkan data ke <b>${startIndex + 1} s.d. ${endIndex}</b> dari total <b>${totalData}</b> data log presensi (Halaman <b>${page}</b> dari <b>${totalPages}</b>).
                </p>
                <div class="flex flex-wrap items-center gap-1.5">
                    <button onclick="cariDataUntukHapus(${page - 1})" ${page === 1 ? 'disabled' : ''} class="px-3 py-1.5 rounded text-xs font-semibold border border-slate-300 ${page === 1 ? 'bg-slate-50 text-slate-300 cursor-not-allowed' : 'bg-white text-slate-700 hover:bg-slate-100'}">
                        &laquo; Sebelumnya
                    </button>
                    ${pageButtons}
                    <button onclick="cariDataUntukHapus(${page + 1})" ${page === totalPages ? 'disabled' : ''} class="px-3 py-1.5 rounded text-xs font-semibold border border-slate-300 ${page === totalPages ? 'bg-slate-50 text-slate-300 cursor-not-allowed' : 'bg-white text-slate-700 hover:bg-slate-100'}">
                        Selanjutnya &raquo;
                    </button>
                    <select onchange="cariDataUntukHapus(parseInt(this.value))" class="ml-2 p-1.5 border border-slate-300 rounded text-xs font-semibold bg-white text-slate-700">
                        ${jumpOptions}
                    </select>
                </div>
            </div>
        `;
    } else {
        paginationHtml = `<p class="text-xs text-slate-400 mt-3 text-center"><i>Menampilkan seluruh <b>${totalData}</b> data log presensi (Halaman 1 dari 1).</i></p>`;
    }

    areaHasil.innerHTML = `
        <div class="flex flex-wrap justify-between items-center mb-4 gap-4 p-4 bg-red-50/70 border border-red-200 rounded-xl">
            <div>
                <p class="text-xs text-red-600 font-bold uppercase tracking-wider">Target Penghapusan Data Log</p>
                <h4 class="text-base font-extrabold text-slate-800 mt-0.5">${filterLabel} (${totalData} Record Log)</h4>
            </div>
            <button onclick="konfirmasiHapusPresensi('${tglMulai}', '${tglAkhir}', '${idSekolah}', '${nipInput}', ${totalData})" class="bg-red-600 hover:bg-red-700 text-white px-5 py-2.5 rounded-lg text-sm font-bold shadow-lg flex items-center gap-2 transition-all">
                <i class="fa-solid fa-trash-arrow-up"></i> HAPUS SEKARANG
            </button>
        </div>

        <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse bg-white">
                <thead>
                    <tr class="bg-slate-800 text-white text-xs uppercase font-bold">
                        <th class="p-2 text-center w-12">No</th>
                        <th class="p-2">Tanggal</th>
                        <th class="p-2">Nama Pegawai</th>
                        <th class="p-2">NIP</th>
                        <th class="p-2">Sekolah</th>
                        <th class="p-2 text-center">Hadir</th>
                        <th class="p-2 text-center">Terlambat</th>
                        <th class="p-2 text-center">Cepat Pulang</th>
                        <th class="p-2 text-center">Izin</th>
                        <th class="p-2 text-center">Cuti</th>
                        <th class="p-2 text-center">Sakit</th>
                        <th class="p-2 text-center">DL</th>
                    </tr>
                </thead>
                <tbody>${rowsPreview}</tbody>
            </table>
        </div>
        ${paginationHtml}
    `;
}

// ----------------------------------------------------------
// POP-UP PERINGATAN (DESAIN 3D DAN IKON BERGERAK ANIMASI)
// ----------------------------------------------------------
function konfirmasiHapusPresensi(tglMulai, tglAkhir, idSekolah, nipInput, totalRecord) {
    let periodeTeks = `${tglMulai} s.d. ${tglAkhir}` + (nipInput ? ` (NIP: ${nipInput})` : '');

    Swal.fire({
        title: 'YAKIN HAPUS DATA PRESENSI?',
        html: `
            <p class="text-xs text-slate-600 mb-3">
                Anda akan menghapus <b class="text-red-600">${totalRecord} Data Log</b> pada periode <b>${periodeTeks}</b>.<br>
                Silakan isi <b>alasan penghapusan</b> di bawah ini:
            </p>
            <textarea id="alasanHapusLog" rows="3" class="w-full p-2.5 border border-slate-300 rounded-lg text-sm focus:outline-red-500" placeholder="Contoh: Salah unggah file log tanggal tersebut / revisi surat keterangan..."></textarea>
        `,
        icon: 'warning',
        showCancelButton: true,
        confirmButtonColor: '#dc2626',
        cancelButtonColor: '#64748b',
        confirmButtonText: 'OK, Hapus Sekarang',
        cancelButtonText: 'Batal',
        preConfirm: () => {
            const alasan = (document.getElementById('alasanHapusLog')?.value || '').trim();
            if (!alasan) {
                Swal.showValidationMessage('Alasan penghapusan wajib diisi!');
                return false;
            }
            return alasan;
        }
    }).then((result) => {
        if (result.isConfirmed) {
            prosesHapusPresensi(tglMulai, tglAkhir, idSekolah, nipInput, periodeTeks, result.value);
        }
        // Jika klik Batal, tidak ada proses yang dijalankan
    });
}

function prosesHapusPresensi(tglMulai, tglAkhir, idSekolah, nipInput, periodeTeks, alasanHapus) {
    try {
        let sekolahObj = dummySekolah.find(s => String(s.id) === String(idSekolah));
        let nmSekolahCari = sekolahObj ? sekolahObj.nama.toUpperCase() : "";
        let dMulai = new Date(tglMulai + 'T00:00:00');
        let dAkhir = new Date(tglAkhir + 'T23:59:59');

        let jumlahSebelum = dummyLogHarian.length;
        dummyLogHarian = dummyLogHarian.filter(l => {
            let matchSekolah = (String(l.sekolahId) === String(idSekolah) || String(l.sekolah || '').toUpperCase().includes(nmSekolahCari));
            let cleanNipLog = String(l.nip || '').replace(/['\s]/g, '');
            let matchNip = (!nipInput || cleanNipLog === nipInput);
            let lYear = parseInt(l.yyyy) < 100 ? parseInt(l.yyyy) + 2000 : parseInt(l.yyyy);
            let logDate = new Date(lYear, parseInt(l.mm) - 1, parseInt(l.dd));
            return !(matchSekolah && matchNip && logDate >= dMulai && logDate <= dAkhir);
        });

        let jumlahTerhapus = jumlahSebelum - dummyLogHarian.length;
        if (jumlahTerhapus === 0) {
            Swal.fire('GAGAL', 'Tidak ada data log yang cocok untuk dihapus.', 'error');
            return;
        }

        sinkronkanMasterKeAbsensi();

        if (typeof google !== 'undefined' && google.script && google.script.run) {
            google.script.run
                .withSuccessHandler(() => {
                    google.script.run.simpanRekapAbsenKeSheet(dummyAbsensi);
                    Swal.fire({
                        icon: 'success',
                        title: 'SUKSES!',
                        html: `<b>${jumlahTerhapus} data log</b> pada ${periodeTeks} berhasil dihapus.<br><span class="text-xs text-slate-500">Alasan: ${alasanHapus}</span>`,
                        confirmButtonColor: '#10b981'
                    }).then(() => renderHapusPresensi(document.getElementById('content-area')));
                })
                .withFailureHandler((err) => {
                    Swal.fire('GAGAL', 'Gagal menghapus data di Google Sheets: ' + err.message, 'error');
                })
                .simpanLogHarianKeSheet(dummyLogHarian);
        } else {
            Swal.fire('SUKSES!', `${jumlahTerhapus} data log berhasil dihapus.\nAlasan: ${alasanHapus}`, 'success')
                .then(() => renderHapusPresensi(document.getElementById('content-area')));
        }
    } catch (err) {
        Swal.fire('GAGAL', 'Terjadi kesalahan saat menghapus: ' + err.message, 'error');
    }
}

function downloadExcelAbsenPerSekolah() {
    const filterSekolahVal = document.getElementById('filterSekolah') ? document.getElementById('filterSekolah').value : "ALL";
    
    if (filterSekolahVal === "ALL") {
        Swal.fire({
            icon: 'info',
            title: 'Pilih Sekolah',
            text: 'Silakan pilih Sekolah tertentu pada dropdown filter terlebih dahulu untuk menggunakan fitur ini.'
        });
        return;
    }
    
    // Jalankan ekspor terfilter
    downloadExcelAbsenInternal(filterSekolahVal);
}

function downloadExcelAbsenInternal(sekolahFilter = "ALL") {
    const filterTglVal = document.getElementById('filterTanggalAbsen') ? document.getElementById('filterTanggalAbsen').value : "ALL";
    const filterBlnVal = document.getElementById('filterBulanAbsen') ? parseInt(document.getElementById('filterBulanAbsen').value) : (new Date().getMonth() + 1);
    const filterThnVal = document.getElementById('filterTahunAbsen') ? parseInt(document.getElementById('filterTahunAbsen').value) : new Date().getFullYear();

    let namaBulan = ["Januari", "Februari", "Maret", "April", "Mei", "Juni", "Juli", "Agustus", "September", "Oktober", "November", "Desember"];
    let isHarian = (filterTglVal !== "ALL");
    
    let now = new Date();
    let isBulanBerjalan = (filterBlnVal === (now.getMonth() + 1) && filterThnVal === now.getFullYear());
    let limitHari = isBulanBerjalan ? now.getDate() : null;

    let dataTampil = ambilDataRekapTerfilter(filterTglVal, filterBlnVal, filterThnVal);

    if (sekolahFilter !== "ALL") {
        let sekolahObj = dummySekolah.find(s => String(s.id) === String(sekolahFilter));
        let nmSekolah = sekolahObj ? sekolahObj.nama.toUpperCase() : "";
        
        dataTampil = dataTampil.filter(a => 
            String(a.sekolahId) === String(sekolahFilter) || 
            String(a.sekolah).toUpperCase().includes(nmSekolah)
        );
    }

    if(dataTampil.length === 0) {
        Swal.fire('Kosong', 'Tidak ada data rekap untuk di-export.', 'warning');
        return;
    }

    let dataExport = dataTampil.map((a, i) => ({
        'No': i + 1,
        'Nama Pegawai': a.nama,
        'NIP': "'" + String(a.nip).replace(/['\s]/g, ''),
        'Sekolah': a.sekolah,
        'Hari Kerja': a.hariKerja,
        'Hadir': a.hadir,
        'Keterlambatan (Mnt)': a.terlambatMin,
        'Cepat Pulang (Mnt)': a.cepatPulangMin,
        'Izin': a.izin || 0,
        'Cuti': a.cuti || 0,
        'Sakit': a.sakit || 0,
        'Dinas Luar': a.dinasLuar || 0,
        'Tanpa Keterangan': a.tanpaKet || 0
    }));

    let today = new Date();
    let dateStr = today.toLocaleDateString('id-ID', {day: 'numeric', month: 'long', year: 'numeric'});
    
    dataExport.push({}); 
    dataExport.push({ 'Izin/Sakit/DL': '', 'Tanpa Keterangan': `.................., ${dateStr}` });
    dataExport.push({ 'Izin/Sakit/DL': '', 'Tanpa Keterangan': 'Mengetahui,' });
    dataExport.push({ 'Izin/Sakit/DL': '', 'Tanpa Keterangan': 'Kepala Sekolah' });
    dataExport.push({}); dataExport.push({}); dataExport.push({}); 
    dataExport.push({ 'Izin/Sakit/DL': '', 'Tanpa Keterangan': 'NAMA' });
    dataExport.push({ 'Izin/Sakit/DL': '', 'Tanpa Keterangan': 'NIP. ....................' });

    let nmSekolahFile = sekolahFilter !== "ALL" ? (dummySekolah.find(s => String(s.id) === String(sekolahFilter))?.nama || "Sekolah") : "Semua_Sekolah";
    let namaFile = isHarian 
        ? `Rekap_${nmSekolahFile}_Harian_${filterTglVal}_${namaBulan[filterBlnVal - 1]}_${filterThnVal}.xlsx`
        : `Rekap_${nmSekolahFile}_Bulanan_${namaBulan[filterBlnVal - 1]}_${filterThnVal}.xlsx`;

    let ws = XLSX.utils.json_to_sheet(dataExport);
    ws['!cols'] = [{wch: 5}, {wch: 35}, {wch: 25}, {wch: 30}, {wch: 12}, {wch: 10}, {wch: 18}, {wch: 18}, {wch: 10}, {wch: 10}, {wch: 10}, {wch: 14}, {wch: 25}];

    let wb = XLSX.utils.book_new();
    XLSX.utils.book_append_sheet(wb, ws, "Rekap Absensi");
    XLSX.writeFile(wb, namaFile);
}

function prosesSimpanEditAbsen(nip, tanggalStr, dataEdit) {
    let cleanNip = String(nip).replace(/['\s]/g, '');
    let [tglAsli, dd, mm, yyyy] = String(tanggalStr).split('|');
    let logIndex = dummyLogHarian.findIndex(l => {
        let lYear = (parseInt(l.yyyy) < 100 ? parseInt(l.yyyy) + 2000 : parseInt(l.yyyy));
        return String(l.nip || '').replace(/['\s]/g, '') === cleanNip && parseInt(l.dd) === parseInt(dd) && parseInt(l.mm) === parseInt(mm) && lYear === parseInt(yyyy);
    });

    if (logIndex !== -1) {
        dummyLogHarian[logIndex].hadir = dataEdit.hadir;
        dummyLogHarian[logIndex].terlambatMin = dataEdit.terlambat;
        dummyLogHarian[logIndex].cepatPulangMin = dataEdit.cepat;
        dummyLogHarian[logIndex].izin = dataEdit.izin;
        dummyLogHarian[logIndex].cuti = dataEdit.cuti;
        dummyLogHarian[logIndex].sakit = dataEdit.sakit;
        dummyLogHarian[logIndex].dinasLuar = dataEdit.dl;
    } else {
        let pegMaster = dummyPegawai.find(p => String(p.nip || '').replace(/['\s]/g, '') === cleanNip);
        let matchSek = dummySekolah.find(s => s.nama.toUpperCase().includes(((pegMaster?.sekolah) || '').toUpperCase()));
        dummyLogHarian.push({
            nip: pegMaster ? pegMaster.nip : nip, nama: pegMaster ? pegMaster.nama : '-',
            sekolah: pegMaster ? pegMaster.sekolah : '-', sekolahId: matchSek ? matchSek.id : "ALL",
            tanggalStr: tglAsli || `${yyyy}-${String(mm).padStart(2,'0')}-${String(dd).padStart(2,'0')}`,
            yyyy: parseInt(yyyy), mm: parseInt(mm), dd: parseInt(dd),
            hadir: dataEdit.hadir, terlambatMin: dataEdit.terlambat, cepatPulangMin: dataEdit.cepat,
            izin: dataEdit.izin, cuti: dataEdit.cuti, sakit: dataEdit.sakit, dinasLuar: dataEdit.dl
        });
    }

    if (true) {
        let now = new Date();
        let hkBerjalan = hitungHariKerjaBulanIni(now.getFullYear(), now.getMonth() + 1, now.getDate());
        let absenIndex = dummyAbsensi.findIndex(p => String(p.nip || '').replace(/['\s]/g, '') === cleanNip);
        if (absenIndex !== -1) {
            let logsBln = dummyLogHarian.filter(l => String(l.nip || '').replace(/['\s]/g, '') === cleanNip && parseInt(l.mm) === (now.getMonth() + 1));
            dummyAbsensi[absenIndex].hariKerja = hkBerjalan;
            dummyAbsensi[absenIndex].hadir = logsBln.reduce((s, x) => s + (parseInt(x.hadir) || 0), 0);
            dummyAbsensi[absenIndex].terlambatMin = logsBln.reduce((s, x) => s + (parseInt(x.terlambatMin) || 0), 0);
            dummyAbsensi[absenIndex].cepatPulangMin = logsBln.reduce((s, x) => s + (parseInt(x.cepatPulangMin) || 0), 0);
            dummyAbsensi[absenIndex].izin = logsBln.reduce((s, x) => s + (parseInt(x.izin) || 0), 0);
            dummyAbsensi[absenIndex].cuti = logsBln.reduce((s, x) => s + (parseInt(x.cuti) || 0), 0);
            dummyAbsensi[absenIndex].sakit = logsBln.reduce((s, x) => s + (parseInt(x.sakit) || 0), 0);
            dummyAbsensi[absenIndex].dinasLuar = logsBln.reduce((s, x) => s + (parseInt(x.dinasLuar) || 0), 0);
            let tercatat = dummyAbsensi[absenIndex].hadir + dummyAbsensi[absenIndex].izin + dummyAbsensi[absenIndex].cuti + dummyAbsensi[absenIndex].sakit + dummyAbsensi[absenIndex].dinasLuar;
            dummyAbsensi[absenIndex].tanpaKet = Math.max(0, hkBerjalan - tercatat);
        }

       let logYangDiedit = dummyLogHarian.find(l => {
            let lYear = (parseInt(l.yyyy) < 100 ? parseInt(l.yyyy) + 2000 : parseInt(l.yyyy));
            return String(l.nip || '').replace(/['\s]/g, '') === cleanNip &&
                   parseInt(l.dd) === parseInt(dd) && parseInt(l.mm) === parseInt(mm) && lYear === parseInt(yyyy);
        });

        if (typeof google !== 'undefined' && google.script && google.script.run && logYangDiedit) {
            google.script.run.updateSatuLogHarianKeSheet(logYangDiedit);
            google.script.run.simpanRekapAbsenKeSheet(dummyAbsensi);
        }

        // NOTIFIKASI SUKSES DENGAN JEMPOL PROPORSIONAL DAN ANIMASI POP-UP
        Swal.fire({
            html: `
                <style>
                    @keyframes popThumb {
                        0% { transform: scale(0) rotate(-25deg); opacity: 0; }
                        60% { transform: scale(1.2) rotate(10deg); opacity: 1; }
                        80% { transform: scale(0.95) rotate(-5deg); }
                        100% { transform: scale(1) rotate(0deg); opacity: 1; }
                    }
                    @keyframes ringGlow {
                        0%, 100% { box-shadow: 0 0 0 0 rgba(16, 185, 129, 0.4); }
                        50% { box-shadow: 0 0 0 12px rgba(16, 185, 129, 0); }
                    }
                    .success-wrapper {
                        display: flex;
                        flex-direction: column;
                        align-items: center;
                        padding: 10px 4px;
                    }
                    .thumb-badge-modern {
                        animation: popThumb 0.6s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards, ringGlow 2s infinite;
                        width: 64px;
                        height: 64px;
                        background: linear-gradient(135deg, #10b981 0%, #059669 100%);
                        border-radius: 50%;
                        display: flex;
                        align-items: center;
                        justify-content: center;
                        color: #ffffff;
                        font-size: 28px;
                        margin-bottom: 14px;
                    }
                </style>
                <div class="success-wrapper">
                    <div class="thumb-badge-modern">
                        <i class="fa-solid fa-thumbs-up"></i>
                    </div>
                    <h3 style="font-size: 19px; font-weight: 800; color: #065f46; margin-bottom: 6px;">SUKSES!</h3>
                    <p style="font-size: 13px; color: #475569; margin: 0; line-height: 1.5;">
                        Data absensi harian dan rekap bulanan berhasil diperbarui secara otomatis.
                    </p>
                </div>
            `,
            showConfirmButton: false,
            timer: 2200,
            customClass: {
                popup: 'rounded-2xl p-6 shadow-2xl border border-emerald-100'
            }
        });

    } else {
        Swal.fire('Error', 'Data log absensi harian tidak ditemukan.', 'error');
    }
}
    </script>
</body>
</html>
