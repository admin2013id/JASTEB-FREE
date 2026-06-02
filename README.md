<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>JASTEB ROYALE - VIP Dashboard</title>
    <!-- Font Mewah: Playfair Display (Judul) & Inter (Isi) -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500&family=Playfair+Display:wght@600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            /* PALET WARNA BANGSAWAN */
            --royal-gold: #d4af37;          /* Emas Klasik */
            --royal-gold-light: #f3e5ab;    /* Emas Muda untuk Highlight */
            --midnight-blue: #0a192f;       /* Biru Gelap Malam */
            --deep-navy: #112240;           /* Biru Laut Dalam */
            --rich-black: #020c1b;          /* Hitam Pekat */
            --ivory-white: #fdfbf7;         /* Putih Gading (tidak menyilaukan) */
            --text-gold: #e6c200;           /* Emas Terang untuk Teks */
            
            /* EFEK */
            --glass-bg: rgba(10, 25, 47, 0.85);
            --border-gold: 1px solid rgba(212, 175, 55, 0.3);
            --shadow-luxury: 0 20px 50px rgba(0, 0, 0, 0.5);
            --glow: 0 0 15px rgba(212, 175, 55, 0.15);
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }

        body {
            background-color: var(--rich-black);
            /* Background Gradient Mewah */
            background-image: radial-gradient(circle at 50% 0%, #1b2e4b 0%, var(--rich-black) 70%);
            height: 100vh;
            overflow: hidden;
            display: flex;
            justify-content: center;
            align-items: center;
            color: var(--ivory-white);
            font-family: 'Inter', sans-serif;
        }

        /* --- LOGIN PAGE (THE GATE) --- */
        #login-container {
            background: var(--glass-bg);
            backdrop-filter: blur(10px);
            padding: 60px 50px;
            border-radius: 4px; /* Sudut tajam lebih elegan */
            width: 100%;
            max-width: 450px;
            text-align: center;
            position: relative;
            border: var(--border-gold);
            box-shadow: var(--shadow-luxury), inset 0 0 30px rgba(0,0,0,0.5);
            transition: all 0.5s ease;
        }

        /* Garis emas dekoratif */
        #login-container::before {
            content: '';
            position: absolute;
            top: 0; left: 50%;
            transform: translateX(-50%);
            width: 60px;
            height: 3px;
            background: var(--royal-gold);
        }

        .brand-logo {
            font-family: 'Playfair Display', serif;
            font-size: 32px;
            font-weight: 700;
            color: var(--ivory-white);
            margin-bottom: 5px;
            letter-spacing: 2px;
            text-transform: uppercase;
        }
        
        .brand-logo span { color: var(--royal-gold); }

        .login-subtitle {
            color: #8892b0;
            font-size: 12px;
            letter-spacing: 3px;
            text-transform: uppercase;
            margin-bottom: 40px;
            border-bottom: 1px solid rgba(255,255,255,0.1);
            padding-bottom: 20px;
            display: inline-block;
        }

        .login-input {
            width: 100%;
            padding: 18px;
            margin-bottom: 25px;
            border: 1px solid #233554;
            border-radius: 2px;
            font-size: 16px;
            background: rgba(2, 12, 27, 0.6);
            color: var(--royal-gold);
            text-align: center;
            letter-spacing: 2px;
            transition: all 0.3s;
        }

        .login-input:focus { 
            border-color: var(--royal-gold); 
            outline: none;
            box-shadow: var(--glow);
        }
        
        .login-input::placeholder { color: #495670; }

        .btn-login {
            width: 100%;
            padding: 18px;
            background: transparent;
            color: var(--royal-gold);
            border: 1px solid var(--royal-gold);
            font-size: 14px;
            font-weight: 600;
            letter-spacing: 2px;
            text-transform: uppercase;
            cursor: pointer;
            transition: all 0.4s ease;
            font-family: 'Inter', sans-serif;
            position: relative;
            overflow: hidden;
        }

        .btn-login:hover { 
            background: rgba(212, 175, 55, 0.1);
            box-shadow: var(--glow);
            letter-spacing: 3px;
        }

        .error-text {
            color: #ff5f5f;
            font-size: 13px;
            margin-top: 20px;
            display: none;
            letter-spacing: 1px;
        }

        /* --- DASHBOARD LAYOUT --- */
        #dashboard-container {
            display: none;
            width: 95%;
            height: 90%;
            background: var(--midnight-blue);
            border: var(--border-gold);
            box-shadow: var(--shadow-luxury);
            display: flex;
            overflow: hidden;
        }

        /* Sidebar Kiri */
        .message-list-panel {
            width: 400px;
            border-right: var(--border-gold);
            background: rgba(17, 34, 64, 0.5);
            display: flex;
            flex-direction: column;
        }

        .sidebar-header {
            padding: 30px;
            background: var(--deep-navy);
            border-bottom: var(--border-gold);
        }

        .sidebar-title {
            font-family: 'Playfair Display', serif;
            font-weight: 700;
            font-size: 20px;
            color: var(--royal-gold);
            margin-bottom: 20px;
            letter-spacing: 1px;
        }

        .search-bar {
            width: 100%;
            padding: 12px;
            border-radius: 2px;
            border: 1px solid #233554;
            background: var(--rich-black);
            color: white;
            font-family: 'Inter', sans-serif;
        }
        
        .search-bar:focus { border-color: var(--royal-gold); outline: none; }

        .list-scroll { flex: 1; overflow-y: auto; }
        
        /* Scrollbar Mewah */
        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: var(--rich-black); }
        ::-webkit-scrollbar-thumb { background: #233554; border-radius: 3px; }
        ::-webkit-scrollbar-thumb:hover { background: var(--royal-gold); }

        /* Item Pesan */
        .msg-item {
            padding: 25px 30px;
            border-bottom: 1px solid rgba(255,255,255,0.05);
            cursor: pointer;
            transition: all 0.3s;
            border-left: 3px solid transparent;
        }

        .msg-item:hover { 
            background: rgba(255,255,255,0.02); 
            padding-left: 35px; /* Efek geser sedikit */
        }
        
        .msg-item.active { 
            background: linear-gradient(90deg, rgba(212, 175, 55, 0.1) 0%, transparent 100%);
            border-left: 3px solid var(--royal-gold);
        }

        .msg-sender {
            font-family: 'Playfair Display', serif;
            font-size: 16px;
            color: var(--ivory-white);
            margin-bottom: 5px;
        }

        .msg-preview {
            font-size: 12px;
            color: #8892b0;
            letter-spacing: 0.5px;
        }

        .status-dot {
            height: 6px; width: 6px; border-radius: 50%; display: inline-block; margin-right: 8px;
            box-shadow: 0 0 5px currentColor;
        }
        .dot-green { background-color: #64ffda; color: #64ffda; }
        .dot-yellow { background-color: var(--royal-gold); color: var(--royal-gold); }

        /* Panel Kanan (Detail) */
        .message-detail-panel {
            flex: 1;
            background: url('data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI0IiBoZWlnaHQ9IjQiPgo8cmVjdCB3aWR0aD0iNCIgaGVpZ2h0PSI0IiBmaWxsPSIjMGExOTJmIi8+CjxyZWN0IHdpZHRoPSIxIiBoZWlnaHQ9IjEiIGZpbGw9IiMxMTIyNDAiLz4KPC9zdmc+'); /* Pattern halus */
            padding: 50px;
            display: flex;
            flex-direction: column;
            position: relative;
        }

        .empty-state {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100%;
            color: #233554;
            text-align: center;
        }
        .empty-state h3 { font-family: 'Playfair Display'; color: var(--royal-gold); opacity: 0.5; margin-top: 20px;}

        .detail-card {
            background: var(--midnight-blue);
            border: var(--border-gold);
            padding: 50px;
            max-width: 750px;
            width: 100%;
            margin: 0 auto;
            display: none;
            animation: fadeInLuxury 0.6s cubic-bezier(0.2, 0.8, 0.2, 1);
            position: relative;
        }
        
        /* Hiasan sudut kartu */
        .detail-card::after {
            content: ''; position: absolute; bottom: 0; right: 0;
            width: 30px; height: 30px;
            border-bottom: 2px solid var(--royal-gold);
            border-right: 2px solid var(--royal-gold);
        }

        @keyframes fadeInLuxury { from { opacity: 0; transform: translateY(30px); } to { opacity: 1; transform: translateY(0); } }

        .detail-header {
            border-bottom: 1px solid rgba(212, 175, 55, 0.2);
            padding-bottom: 25px;
            margin-bottom: 35px;
        }

        .detail-title { 
            font-family: 'Playfair Display', serif;
            font-size: 32px; 
            color: var(--ivory-white); 
            margin-bottom: 10px; 
        }
        
        .detail-meta { 
            font-size: 12px; 
            color: var(--royal-gold); 
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        .wa-number-box {
            background: var(--rich-black);
            border: 1px solid #233554;
            padding: 30px;
            text-align: center;
            margin: 40px 0;
            position: relative;
        }

        .wa-number-display {
            font-family: 'Playfair Display', serif;
            font-size: 36px;
            color: var(--royal-gold);
            letter-spacing: 2px;
            text-shadow: 0 0 10px rgba(212, 175, 55, 0.2);
        }

        .action-group {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            margin-top: 40px;
        }

        .action-btn {
            padding: 18px;
            border-radius: 2px;
            border: none;
            font-weight: 600;
            font-size: 13px;
            letter-spacing: 2px;
            text-transform: uppercase;
            cursor: pointer;
            transition: all 0.3s;
            font-family: 'Inter', sans-serif;
        }

        .btn-copy {
            background: transparent;
            border: 1px solid #8892b0;
            color: #8892b0;
        }
        .btn-copy:hover { border-color: var(--ivory-white); color: var(--ivory-white); }

        .btn-verify {
            background: var(--royal-gold);
            color: var(--rich-black);
            font-weight: 700;
            box-shadow: 0 0 20px rgba(212, 175, 55, 0.3);
        }
        .btn-verify:hover { 
            background: #fff; 
            box-shadow: 0 0 30px rgba(255, 255, 255, 0.5);
            transform: translateY(-3px);
        }
        .btn-verify:disabled { background: #233554; color: #8892b0; box-shadow: none; cursor: not-allowed; transform: none; }

        .feedback-box {
            margin-top: 25px;
            padding: 15px;
            border: 1px solid;
            font-size: 14px;
            text-align: center;
            display: none;
            letter-spacing: 1px;
        }
        .feedback-success { background: rgba(100, 255, 218, 0.1); color: #64ffda; border-color: rgba(100, 255, 218, 0.3); }
        .feedback-info { background: rgba(212, 175, 55, 0.1); color: var(--royal-gold); border-color: rgba(212, 175, 55, 0.3); }

        /* Mobile Responsive */
        @media (max-width: 768px) {
            #dashboard-container { flex-direction: column; width: 100%; height: 100%; border: none; }
            .message-list-panel { width: 100%; height: 100%; }
            .message-detail-panel { 
                position: absolute; top: 0; left: 0; width: 100%; height: 100%; 
                background: var(--midnight-blue);
                z-index: 10; transform: translateX(100%); transition: transform 0.4s ease;
            }
            .message-detail-panel.show { transform: translateX(0); }
            .back-btn { display: block; margin-bottom: 20px; color: var(--royal-gold); cursor: pointer; letter-spacing: 2px; font-size: 12px; text-transform: uppercase;}
            .action-group { grid-template-columns: 1fr; }
        }
        @media (min-width: 769px) { .back-btn { display: none; } }
    </style>
</head>
<body>

    <!-- HALAMAN LOGIN -->
    <div id="login-container">
        <div class="brand-logo">JASTEB<span>ROYALE</span></div>
        <p class="login-subtitle">Exclusive Access Portal</p>
        <input type="password" id="accessCode" class="login-input" placeholder="ENTER PASSKEY" onkeypress="handleEnter(event)">
        <button onclick="checkLogin()" class="btn-login">Enter System</button>
        <p id="errorMessage" class="error-text">ACCESS DENIED</p>
    </div>

    <!-- HALAMAN DASHBOARD -->
    <div id="dashboard-container" style="display: none;">
        
        <!-- Sidebar Kiri -->
        <div class="message-list-panel">
            <div class="sidebar-header">
                <div class="sidebar-title">VIP DATABASE</div>
                <input type="text" class="search-bar" placeholder="Search High Value Leads..." onkeyup="filterMessages(this.value)">
            </div>
            <div class="list-scroll" id="msgListContainer">
                <!-- Data generated by JS -->
            </div>
        </div>

        <!-- Panel Kanan -->
        <div class="message-detail-panel" id="detailPanel">
            <div class="empty-state" id="emptyState">
                <svg width="60" height="60" viewBox="0 0 24 24" fill="none" stroke="#233554" stroke-width="1" stroke-linecap="round" stroke-linejoin="round"><path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"></path></svg>
                <h3>WAITING FOR SELECTION</h3>
            </div>

            <div class="detail-card" id="detailCard">
                <div class="back-btn" onclick="closeDetail()">← Return to List</div>
                
                <div class="detail-header">
                    <div class="detail-title" id="detailSubject">Client Profile</div>
                    <div class="detail-meta">
                        ID: <span id="detailID">#000</span> | DATE: <span id="detailDate">-</span>
                    </div>
                </div>

                <div style="color: #8892b0; font-size: 14px; letter-spacing: 1px;">
                    <p>REGISTERED WHATSAPP NUMBER:</p>
                    
                    <div class="wa-number-box">
                        <div class="wa-number-display" id="detailNumber">+62 8xx-xxxx-xxxx</div>
                        <div style="margin-top: 15px; font-size: 11px; color: #64ffda; letter-spacing: 2px; text-transform: uppercase;">
                            ● Verified Active Status
                        </div>
                    </div>
                </div>
                
                <div class="action-group">
                    <button class="action-btn btn-copy" onclick="copyToClipboard()">
                        Copy Number
                    </button>
                    
                    <button class="action-btn btn-verify" id="btnVerify" onclick="simulateSendCode()">
                        REQUEST VERIFICATION CODE
                    </button>
                </div>

                <div id="feedbackBox" class="feedback-box"></div>
            </div>
        </div>
    </div>

    <script>
        // --- KONFIGURASI ---
        const CORRECT_CODE = ""; // Kode akses baru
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
                }, 500);
            } else {
                errorMsg.style.display = 'block';
                const inputField = document.getElementById('accessCode');
                inputField.style.borderColor = '#ff5f5f';
                inputField.value = '';
                inputField.focus();
                
                loginBox.animate([
                    { transform: 'translateX(0)' },
                    { transform: 'translateX(-5px)' },
                    { transform: 'translateX(5px)' },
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
            
            for (let i = 1; i <= 100; i++) { // Dibuat 100 agar terlihat eksklusif
                const p1 = Math.floor(Math.random() * 900) + 100;
                const p2 = Math.floor(Math.random() * 9000) + 1000;
                const p3 = Math.floor(Math.random() * 9000) + 1000;
                const fullNumber = `+62 ${p1}-${p2}-${p3}`;
                const cleanNumber = `62${p1}${p2}${p3}`;

                const isActive = Math.random() > 0.2;
                const statusDot = isActive ? `<span class="status-dot dot-green"></span>` : `<span class="status-dot dot-yellow"></span>`;
                const statusText = isActive ? "ACTIVE CLIENT" : "PENDING APPROVAL";

                messagesData.push({
                    id: 8000 + i,
                    sender: `VIP Client ${i}`,
                    number: fullNumber,
                    cleanNumber: cleanNumber,
                    subject: `Priority Verification #${i}`,
                    date: `02 JUN 2026`,
                    statusText: statusText,
                    preview: `Number: ${fullNumber} | Status: ${statusText}`
                });

                html += `
                    <div class="msg-item" onclick="openMessage(${i-1})" id="msg-item-${i-1}">
                        <div class="msg-sender">${statusDot} VIP Client ${i}</div>
                        <div class="msg-preview">${fullNumber}</div>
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
                showFeedback("NUMBER COPIED TO CLIPBOARD", "success");
            });
        }

        // --- SIMULASI KODE VERIFIKASI ---
        function simulateSendCode() {
            const btn = document.getElementById('btnVerify');
            const feedback = document.getElementById('feedbackBox');
            
            const originalHTML = btn.innerHTML;
            btn.innerHTML = `PROCESSING REQUEST...`;
            btn.disabled = true;
            hideFeedback();

            // Animasi loading simple
            btn.style.opacity = "0.7";

            setTimeout(() => {
                // Generate Random 6 Digit Code
                const randomCode = Math.floor(Math.random() * 900000) + 100000;
                
                // Tampilkan Hasil
                showFeedback(`CODE GENERATED: ${randomCode}`, "info");
                
                btn.innerHTML = originalHTML;
                btn.disabled = false;
                btn.style.opacity = "1";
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
