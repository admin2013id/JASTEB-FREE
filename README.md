<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jasteb Pro Dashboard</title>
    <!-- Menggunakan Font Google: Inter & Poppins -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=Poppins:wght@500;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            /* Palette Warna Elegan */
            --primary-blue: #0056b3;       /* Biru Profesional */
            --primary-hover: #004494;
            --accent-red: #dc3545;         /* Merah Elegan */
            --bg-body: #f0f2f5;            /* Abu-abu sangat muda */
            --bg-white: #ffffff;
            --text-main: #1a1a1a;          /* Hitam Pekat */
            --text-secondary: #6c757d;     /* Abu-abu teks */
            --border-light: #e1e4e8;
            
            /* Shadows */
            --shadow-soft: 0 4px 12px rgba(0, 0, 0, 0.05);
            --shadow-hover: 0 8px 24px rgba(0, 0, 0, 0.12);
        }

        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Inter', sans-serif; }

        body {
            background-color: var(--bg-body);
            height: 100vh;
            overflow: hidden;
            display: flex;
            justify-content: center;
            align-items: center;
            color: var(--text-main);
        }

        /* --- LOGIN PAGE --- */
        #login-container {
            background: var(--bg-white);
            padding: 50px 40px;
            border-radius: 16px;
            box-shadow: var(--shadow-hover);
            width: 100%;
            max-width: 420px;
            text-align: center;
            position: relative;
            overflow: hidden;
            border-top: 4px solid var(--primary-blue);
        }

        .brand-logo {
            font-family: 'Poppins', sans-serif;
            font-size: 28px;
            font-weight: 700;
            color: var(--text-main);
            margin-bottom: 5px;
            letter-spacing: -0.5px;
        }
        
        .brand-logo span { color: var(--primary-blue); }

        .login-subtitle {
            color: var(--text-secondary);
            font-size: 14px;
            margin-bottom: 30px;
        }

        .login-input {
            width: 100%;
            padding: 16px;
            margin-bottom: 20px;
            border: 1px solid var(--border-light);
            border-radius: 8px;
            font-size: 16px;
            background: #fafafa;
            transition: all 0.3s;
        }

        .login-input:focus { 
            border-color: var(--primary-blue); 
            background: #fff;
            outline: none;
            box-shadow: 0 0 0 3px rgba(0, 86, 179, 0.1);
        }

        .btn-login {
            width: 100%;
            padding: 16px;
            background: linear-gradient(135deg, var(--primary-blue), #003d80);
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: transform 0.2s, box-shadow 0.2s;
            font-family: 'Poppins', sans-serif;
        }

        .btn-login:hover { 
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(0, 86, 179, 0.3);
        }

        .error-text {
            color: var(--accent-red);
            font-size: 14px;
            margin-top: 15px;
            display: none;
            font-weight: 500;
        }

        /* --- DASHBOARD LAYOUT --- */
        #dashboard-container {
            display: none;
            width: 100%;
            height: 100%;
            background: var(--bg-white);
            display: flex;
            box-shadow: var(--shadow-soft);
        }

        /* Sidebar Kiri */
        .message-list-panel {
            width: 380px;
            border-right: 1px solid var(--border-light);
            background: var(--bg-white);
            display: flex;
            flex-direction: column;
            z-index: 2;
        }

        .sidebar-header {
            padding: 25px;
            background: #fff;
            border-bottom: 1px solid var(--border-light);
        }

        .sidebar-title {
            font-family: 'Poppins', sans-serif;
            font-weight: 600;
            font-size: 18px;
            margin-bottom: 15px;
            color: var(--text-main);
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .sidebar-title::before {
            content: '';
            display: block;
            width: 4px;
            height: 20px;
            background: var(--accent-red);
            border-radius: 2px;
        }

        .search-bar {
            width: 100%;
            padding: 12px 15px;
            border-radius: 8px;
            border: 1px solid var(--border-light);
            background: #f8f9fa;
            font-size: 14px;
            transition: all 0.3s;
        }
        
        .search-bar:focus {
            background: #fff;
            border-color: var(--primary-blue);
            outline: none;
        }

        .list-scroll {
            flex: 1;
            overflow-y: auto;
        }

        /* Item Pesan */
        .msg-item {
            padding: 20px 25px;
            border-bottom: 1px solid #f0f0f0;
            cursor: pointer;
            transition: all 0.2s;
            position: relative;
        }

        .msg-item:hover { background-color: #f8faff; }
        
        .msg-item.active { 
            background-color: #f0f7ff; 
            border-left: 4px solid var(--primary-blue);
        }

        .msg-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 6px;
        }

        .msg-sender {
            font-weight: 600;
            font-size: 15px;
            color: var(--text-main);
        }

        .msg-time {
            font-size: 12px;
            color: #adb5bd;
        }

        .msg-preview {
            font-size: 13px;
            color: var(--text-secondary);
            line-height: 1.4;
            display: -webkit-box;
            -webkit-line-clamp: 2;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }

        .status-dot {
            height: 8px;
            width: 8px;
            border-radius: 50%;
            display: inline-block;
            margin-right: 6px;
        }
        .dot-green { background-color: #28a745; }
        .dot-yellow { background-color: #ffc107; }

        /* Panel Kanan (Detail) */
        .message-detail-panel {
            flex: 1;
            background: #f8f9fa;
            padding: 40px;
            display: flex;
            flex-direction: column;
            position: relative;
            overflow-y: auto;
        }

        .empty-state {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100%;
            color: #adb5bd;
            text-align: center;
        }
        
        .empty-state svg { stroke: #dee2e6; margin-bottom: 15px; }

        .detail-card {
            background: white;
            border-radius: 16px;
            box-shadow: var(--shadow-soft);
            padding: 40px;
            max-width: 700px;
            width: 100%;
            margin: 0 auto;
            display: none;
            animation: slideUp 0.4s cubic-bezier(0.16, 1, 0.3, 1);
            border: 1px solid var(--border-light);
        }

        @keyframes slideUp { 
            from { opacity: 0; transform: translateY(20px); } 
            to { opacity: 1; transform: translateY(0); } 
        }

        .detail-header {
            border-bottom: 1px solid var(--border-light);
            padding-bottom: 25px;
            margin-bottom: 30px;
        }

        .detail-title { 
            font-family: 'Poppins', sans-serif;
            font-size: 26px; 
            font-weight: 600; 
            color: var(--text-main); 
            margin-bottom: 10px; 
        }
        
        .detail-meta { 
            font-size: 14px; 
            color: var(--text-secondary); 
            display: flex;
            gap: 15px;
        }

        .wa-number-box {
            background: #f8f9fa;
            border: 1px dashed var(--border-light);
            border-radius: 12px;
            padding: 20px;
            text-align: center;
            margin: 30px 0;
        }

        .wa-number-display {
            font-family: 'Poppins', sans-serif;
            font-size: 32px;
            font-weight: 700;
            color: var(--primary-blue);
            letter-spacing: 1px;
        }

        .action-group {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
            margin-top: 30px;
        }

        .action-btn {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            padding: 16px;
            border-radius: 10px;
            border: none;
            font-weight: 600;
            font-size: 15px;
            cursor: pointer;
            transition: all 0.3s;
            font-family: 'Poppins', sans-serif;
        }

        .btn-copy {
            background-color: white;
            border: 1px solid var(--border-light);
            color: var(--text-main);
        }
        .btn-copy:hover { background-color: #f8f9fa; border-color: #adb5bd; }

        .btn-verify {
            background: linear-gradient(135deg, var(--accent-red), #b02a37);
            color: white;
            box-shadow: 0 4px 12px rgba(220, 53, 69, 0.2);
        }
        .btn-verify:hover { 
            transform: translateY(-2px);
            box-shadow: 0 6px 16px rgba(220, 53, 69, 0.3);
        }
        .btn-verify:disabled { background: #ccc; box-shadow: none; cursor: not-allowed; transform: none; }

        .feedback-box {
            margin-top: 20px;
            padding: 15px;
            border-radius: 8px;
            font-size: 14px;
            text-align: center;
            display: none;
            font-weight: 500;
        }
        .feedback-success { background: #d4edda; color: #155724; border: 1px solid #c3e6cb; }
        .feedback-info { background: #cce5ff; color: #004085; border: 1px solid #b8daff; }

        /* Mobile Responsive */
        @media (max-width: 768px) {
            #dashboard-container { flex-direction: column; }
            .message-list-panel { width: 100%; height: 100%; }
            .message-detail-panel { 
                position: absolute; top: 0; left: 0; width: 100%; height: 100%; 
                background: rgba(255,255,255,0.95);
                backdrop-filter: blur(5px);
                z-index: 10; 
                transform: translateX(100%); 
                transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            }
            .message-detail-panel.show { transform: translateX(0); }
            .back-btn { display: block; margin-bottom: 20px; cursor: pointer; color: var(--primary-blue); font-weight: 600; }
            .action-group { grid-template-columns: 1fr; }
        }
        @media (min-width: 769px) { .back-btn { display: none; } }
    </style>
</head>
<body>

    <!-- HALAMAN LOGIN -->
    <div id="login-container">
        <div class="brand-logo">JASTEB<span>PRO</span></div>
        <p class="login-subtitle">Secure Management Dashboard</p>
        <input type="password" id="accessCode" class="login-input" placeholder="Enter Access Key..." onkeypress="handleEnter(event)">
        <button onclick="checkLogin()" class="btn-login">Unlock System</button>
        <p id="errorMessage" class="error-text">Access Denied: Invalid Key</p>
    </div>

    <!-- HALAMAN DASHBOARD -->
    <div id="dashboard-container" style="display: none;">
        
        <!-- Sidebar Kiri -->
        <div class="message-list-panel">
            <div class="sidebar-header">
                <div class="sidebar-title">Database Kontak</div>
                <input type="text" class="search-bar" placeholder="Cari nomor, nama, atau status..." onkeyup="filterMessages(this.value)">
            </div>
            <div class="list-scroll" id="msgListContainer">
                <!-- Data generated by JS -->
            </div>
        </div>

        <!-- Panel Kanan -->
        <div class="message-detail-panel" id="detailPanel">
            <div class="empty-state" id="emptyState">
                <svg width="80" height="80" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1" stroke-linecap="round" stroke-linejoin="round"><path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"></path></svg>
                <h3 style="color:var(--text-main); margin-bottom:5px;">Siap Bekerja</h3>
                <p>Pilih kontak dari daftar untuk melihat detail<br>dan melakukan tindakan verifikasi.</p>
            </div>

            <div class="detail-card" id="detailCard">
                <div class="back-btn" onclick="closeDetail()">← Kembali ke Daftar</div>
                
                <div class="detail-header">
                    <div class="detail-title" id="detailSubject">Detail Kontak</div>
                    <div class="detail-meta">
                        <span>ID: <span id="detailID">#000</span></span>
                        <span>•</span>
                        <span>Tanggal: <span id="detailDate">-</span></span>
                    </div>
                </div>

                <div style="color: var(--text-secondary); font-size: 15px;">
                    <p>Nomor WhatsApp terdaftar untuk sistem broadcast:</p>
                    
                    <div class="wa-number-box">
                        <div class="wa-number-display" id="detailNumber">+62 8xx-xxxx-xxxx</div>
                        <div style="margin-top: 10px; font-size: 13px; color: #28a745; font-weight: 600;">
                            ● Online & Active
                        </div>
                    </div>
                </div>
                
                <div class="action-group">
                    <button class="action-btn btn-copy" onclick="copyToClipboard()">
                        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="9" y="9" width="13" height="13" rx="2" ry="2"></rect><path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"></path></svg>
                        Salin Nomor
                    </button>
                    
                    <button class="action-btn btn-verify" id="btnVerify" onclick="simulateSendCode()">
                        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"></path></svg>
                        Kirim Kode Verifikasi
                    </button>
                </div>

                <div id="feedbackBox" class="feedback-box"></div>
            </div>
        </div>
    </div>

    <script>
        // --- KONFIGURASI ---
        const CORRECT_CODE = "JASTEB_FREE"; // Kode login dummy
        let messagesData = [];

        // --- FUNGSI LOGIN ---
        function checkLogin() {
            const input = document.getElementById('accessCode').value;
            const errorMsg = document.getElementById('errorMessage');
            const loginBox = document.getElementById('login-container');
            const dashboard = document.getElementById('dashboard-container');

            if (input === CORRECT_CODE) {
                loginBox.style.transform = 'scale(0.95)';
                loginBox.style.opacity = '0';
                setTimeout(() => {
                    loginBox.style.display = 'none';
                    dashboard.style.display = 'flex';
                    generateData();
                }, 300);
            } else {
                errorMsg.style.display = 'block';
                const inputField = document.getElementById('accessCode');
                inputField.style.borderColor = 'var(--accent-red)';
                inputField.value = '';
                inputField.focus();
                
                // Shake effect
                loginBox.animate([
                    { transform: 'translateX(0)' },
                    { transform: 'translateX(-10px)' },
                    { transform: 'translateX(10px)' },
                    { transform: 'translateX(0)' }
                ], { duration: 300 });
            }
        }

        function handleEnter(e) {
            if (e.key === 'Enter') checkLogin();
        }

        // --- GENERATE DATA ---
        function generateData() {
            const listContainer = document.getElementById('msgListContainer');
            let html = '';
            
            for (let i = 1; i <= 150; i++) {
                const p1 = Math.floor(Math.random() * 900) + 100;
                const p2 = Math.floor(Math.random() * 9000) + 1000;
                const p3 = Math.floor(Math.random() * 9000) + 1000;
                const fullNumber = `+62 ${p1}-${p2}-${p3}`;
                const cleanNumber = `62${p1}${p2}${p3}`;

                const isActive = Math.random() > 0.2;
                const statusDot = isActive ? `<span class="status-dot dot-green"></span>` : `<span class="status-dot dot-yellow"></span>`;
                const statusText = isActive ? "Active" : "Pending";

                messagesData.push({
                    id: 1000 + i,
                    sender: `Customer ${i}`,
                    number: fullNumber,
                    cleanNumber: cleanNumber,
                    subject: `Verifikasi Akun #${i}`,
                    date: `02 Jun 2026`,
                    statusText: statusText,
                    preview: `Nomor terdeteksi: ${fullNumber}. Status: ${statusText}.`
                });

                html += `
                    <div class="msg-item" onclick="openMessage(${i-1})" id="msg-item-${i-1}">
                        <div class="msg-header">
                            <div class="msg-sender">${statusDot} Customer ${i}</div>
                            <div class="msg-time">12:30</div>
                        </div>
                        <div class="msg-preview">${fullNumber} - ${statusText}</div>
                    </div>
                `;
            }
            listContainer.innerHTML = html;
        }

        // --- INTERAKSI DETAIL ---
        function openMessage(index) {
            const data = messagesData[index];
            
            document.querySelectorAll('.msg-item').forEach(el => el.classList.remove('active'));
            document.getElementById(`msg-item-${index}`).classList.add('active');

            document.getElementById('emptyState').style.display = 'none';
            document.getElementById('detailCard').style.display = 'block';
            
            document.getElementById('detailSubject').innerText = data.subject;
            document.getElementById('detailID').innerText = "#" + data.id;
            document.getElementById('detailDate').innerText = data.date;
            document.getElementById('detailNumber').innerText = data.number;
            document.getElementById('detailNumber').dataset.clean = data.cleanNumber;

            document.getElementById('detailPanel').classList.add('show');
            hideFeedback();
        }

        function closeDetail() {
            document.getElementById('detailPanel').classList.remove('show');
        }

        // --- FITUR SALIN ---
        function copyToClipboard() {
            const number = document.getElementById('detailNumber').dataset.clean;
            navigator.clipboard.writeText(number).then(() => {
                showFeedback("Nomor berhasil disalin ke clipboard!", "success");
            });
        }

        // --- SIMULASI KODE VERIFIKASI (LOGIKA RANDOM) ---
        function simulateSendCode() {
            const btn = document.getElementById('btnVerify');
            const feedback = document.getElementById('feedbackBox');
            
            // UI Loading State
            const originalHTML = btn.innerHTML;
            btn.innerHTML = `
                <svg class="spin-icon" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="2" x2="12" y2="6"></line><line x1="12" y1="18" x2="12" y2="22"></line><line x1="4.93" y1="4.93" x2="7.76" y2="7.76"></line><line x1="16.24" y1="16.24" x2="19.07" y2="19.07"></line><line x1="2" y1="12" x2="6" y2="12"></line><line x1="18" y1="12" x2="22" y2="12"></line><line x1="4.93" y1="19.07" x2="7.76" y2="16.24"></line><line x1="16.24" y1="7.76" x2="19.07" y2="4.93"></line></svg>
                Mengirim...
            `;
            btn.disabled = true;
            hideFeedback();

            // Tambahkan style untuk animasi putar
            const style = document.createElement('style');
            style.innerHTML = `
                .spin-icon { animation: spin 1s linear infinite; }
                @keyframes spin { 100% { transform: rotate(360deg); } }
            `;
            document.head.appendChild(style);

            // Simulasi Delay 2 Detik
            setTimeout(() => {
                // Generate Random 6 Digit Code
                const randomCode = Math.floor(Math.random() * 900000) + 100000;
                
                // Tampilkan Hasil
                showFeedback(`Kode Verifikasi Terkirim: <strong>${randomCode}</strong>`, "info");
                
                // Reset Button
                btn.innerHTML = originalHTML;
                btn.disabled = false;
                document.head.removeChild(style);
            }, 2000);
        }

        function showFeedback(msg, type) {
            const box = document.getElementById('feedbackBox');
            box.innerHTML = msg;
            box.className = 'feedback-box ' + (type === 'success' ? 'feedback-success' : 'feedback-info');
            box.style.display = 'block';
        }

        function hideFeedback() {
            document.getElementById('feedbackBox').style.display = 'none';
        }

        // --- PENCARIAN ---
        function filterMessages(keyword) {
            const items = document.querySelectorAll('.msg-item');
            keyword = keyword.toLowerCase();
            items.forEach(item => {
                const text = item.innerText.toLowerCase();
                item.style.display = text.includes(keyword) ? 'block' : 'none';
            });
        }
    </script>
</body>
</html>
