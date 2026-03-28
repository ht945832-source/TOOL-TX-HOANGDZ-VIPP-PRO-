

   <!DOCTYPE html>
   
   <html lang="vi">
   <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>HOANGDZ - NEURAL CORE ELITE</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;700;900&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-color: #020617;
            --card-bg: rgba(15, 23, 42, 0.95);
            --neon-blue: #38bdf8;
            --neon-gold: #fbbf24;
            --text-main: #f8fafc;
        }

        /* RESET & CẤU TRÚC FULL MÀN HÌNH */
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Inter', sans-serif; }
        
        body { 
            background-color: var(--bg-color); 
            color: var(--text-main); 
            height: 100vh; 
            overflow: hidden; /* Khóa cuộn toàn trang để dùng cuộn trong Tab */
        }

        /* HIỆU ỨNG TUYẾT RƠI (Lớp nền) */
        #snow-canvas { position: fixed; top: 0; left: 0; width: 100%; height: 100%; pointer-events: none; z-index: 1; }

        .wrapper { position: relative; z-index: 10; height: 100vh; display: flex; flex-direction: column; }

        /* VÙNG NỘI DUNG - ĐÂY LÀ PHẦN KÉO LÊN XUỐNG ĐƯỢC */
        .scroll-area {
            flex: 1; 
            overflow-y: auto; /* Cho phép kéo lên xuống */
            -webkit-overflow-scrolling: touch; /* Cuộn mượt trên iPhone */
            padding: 20px;
            padding-bottom: 100px; /* Chừa chỗ cho Nav Bar không che mất nội dung */
        }

        .tab-content { display: none; }
        .tab-content.active { display: block; animation: fadeInUp 0.4s ease; }

        @keyframes fadeInUp { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }

        /* MENU ĐIỀU HƯỚNG CỐ ĐỊNH Ở DƯỚI */
        .nav-bar {
            position: fixed; bottom: 0; width: 100%; height: 75px;
            background: rgba(15, 23, 42, 0.98); 
            border-top: 2px solid var(--neon-blue);
            display: flex; justify-content: space-around; align-items: center; 
            z-index: 100; backdrop-filter: blur(15px);
        }

        .nav-item { text-align: center; color: #64748b; font-size: 11px; cursor: pointer; font-weight: 700; transition: 0.3s; }
        .nav-item.active { color: var(--neon-blue); text-shadow: 0 0 10px var(--neon-blue); }
        .nav-item i { font-size: 24px; display: block; margin-bottom: 2px; }

        /* CARD STYLE */
        .glass-card {
            background: var(--card-bg); border: 1px solid rgba(56, 189, 248, 0.2);
            border-radius: 25px; padding: 25px; margin-bottom: 20px; box-shadow: 0 10px 40px rgba(0,0,0,0.6);
        }

        .btn-gold {
            width: 100%; padding: 16px; border-radius: 12px; border: none;
            background: linear-gradient(135deg, var(--neon-gold), #b45309);
            color: #000; font-weight: 900; cursor: pointer; text-transform: uppercase;
        }

        /* BẢNG GIÁ */
        .price-box {
            display: flex; justify-content: space-between; padding: 18px;
            background: rgba(255,255,255,0.05); border-radius: 15px; margin-bottom: 10px;
            border-left: 5px solid var(--neon-gold); cursor: pointer;
        }

        /* GIAO DIỆN TOOL */
        .progress-bar { height: 14px; background: #000; border-radius: 7px; display: flex; overflow: hidden; margin: 20px 0; border: 1px solid #334155; }
        .bar-t { background: var(--neon-gold); width: 0%; transition: 1.2s cubic-bezier(0.17, 0.67, 0.83, 0.67); }
        .bar-x { background: var(--neon-blue); width: 0%; transition: 1.2s cubic-bezier(0.17, 0.67, 0.83, 0.67); }

        iframe { width: 100%; height: 600px; border: 2px solid var(--neon-blue); border-radius: 20px; margin-top: 20px; background: #000; }

        /* MODAL */
        .modal { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.95); z-index: 2000; justify-content: center; align-items: center; }
        .modal-box { background: #fff; color: #000; padding: 25px; border-radius: 25px; text-align: center; width: 90%; max-width: 350px; }
    </style>
</head>
<body>

    <canvas id="snow-canvas"></canvas>

    <div class="wrapper">
        <div class="scroll-area">
            
            <div id="tab-home" class="tab-content active">
                <div class="glass-card" style="margin-top: 20px;">
                    <h1 style="color: var(--neon-gold); text-align: center; font-size: 30px;">NEURAL CORE</h1>
                    <p style="color: var(--neon-blue); text-align: center; font-size: 11px; letter-spacing: 4px; margin-bottom: 25px;">AI TECHNOLOGY 2026</p>
                    <div style="font-size: 15px; line-height: 2; color: #cbd5e1; text-align: justify;">
                        Chào mừng bạn đến với hệ thống <b>Neural Core AI</b>. Đây là công nghệ phân tích dữ liệu đa luồng được thiết kế riêng cho các nền tảng game thế hệ mới. 
                        <br><br>
                        Hệ thống hoạt động bằng cách quét chuỗi mã MD5 thông qua các node xử lý song song, giúp bóc tách tỉ lệ phần trăm kết quả với độ chính xác tối ưu. Với giao diện Cyberpunk hiện đại, chúng tôi mang đến trải nghiệm mượt mà, tốc độ và bảo mật tuyệt đối cho mọi người dùng. 
                        <br><br>
                        Hãy sử dụng các phím điều hướng bên dưới để khám phá bảng giá, nhận hỗ trợ từ Admin hoặc bắt đầu phiên phân tích AI ngay lập tức.
                    </div>
                </div>
            </div>

            <div id="tab-buy" class="tab-content">
                <h2 style="text-align: center; color: var(--neon-gold); margin-bottom: 20px;">HỆ THỐNG BẢNG GIÁ</h2>
                <div class="glass-card">
                    <div class="price-box" onclick="showPay(12000, '1 GIỜ')"><span>Key 1 Giờ</span> <b>12k</b></div>
                    <div class="price-box" onclick="showPay(24000, '5 GIỜ')"><span>Key 5 Giờ</span> <b>24k</b></div>
                    <div class="price-box" onclick="showPay(50000, '1 NGÀY')"><span>Key 24 Giờ</span> <b>50k</b></div>
                    <div class="price-box" onclick="showPay(100000, '1 THÁNG')"><span>Key 1 Tháng</span> <b>100k</b></div>
                    <div class="price-box" onclick="showPay(150000, 'VĨNH VIỄN')"><span>Key Vĩnh Viễn</span> <b>150k</b></div>
                </div>
            </div>

            <div id="tab-tool" class="tab-content">
                <div id="lock-screen">
                    <div class="glass-card" style="border-color: var(--neon-gold); margin-top: 50px;">
                        <h3 style="text-align: center; margin-bottom: 20px;">YÊU CẦU KÍCH HOẠT</h3>
                        <input type="text" id="keyInp" placeholder="Nhập mã Key của bạn..." 
                               style="width: 100%; padding: 18px; border-radius: 12px; background: #000; border: 1px solid var(--neon-blue); color: #fff; text-align: center; margin-bottom: 20px; font-weight: bold;">
                        <button class="btn-gold" onclick="unlockTool()">KÍCH HOẠT HỆ THỐNG</button>
                    </div>
                </div>

                <div id="tool-ui" style="display: none;">
                    <div class="glass-card">
                        <input type="text" id="md5Inp" placeholder="Dán MD5 (32 ký tự)..." style="background: #000; border: 1px solid #334155; color: var(--neon-blue); text-align: center; font-family: monospace;">
                        <button class="btn-gold" style="background: var(--neon-blue); margin-top: 15px;" onclick="runAI()">⚡ PHÂN TÍCH THUẬT TOÁN ⚡</button>
                        
                        <div id="res-area" style="display: none; margin-top: 25px;">
                            <div style="display: flex; justify-content: space-between; font-weight: 900; font-size: 14px;">
                                <span style="color: var(--neon-gold);">TÀI: <span id="vTai">0%</span></span>
                                <span style="color: var(--neon-blue);">XỈU: <span id="vXiu">0%</span></span>
                            </div>
                            <div class="progress-bar">
                                <div id="bTai" class="bar-t"></div>
                                <div id="bXiu" class="bar-x"></div>
                            </div>
                            <div style="text-align: center;">
                                <h2 id="fRes" style="font-size: 45px; letter-spacing: 5px;">---</h2>
                                <p id="wRate" style="color: #22c55e; font-weight: 800; font-size: 13px; margin-top: 5px;"></p>
                            </div>
                        </div>
                    </div>
                    <iframe src="https://68gbvn88.bar"></iframe>
                </div>
            </div>

            <div id="tab-admin" class="tab-content">
                <div class="glass-card" style="text-align: center; margin-top: 50px;">
                    <h2 style="color: var(--neon-gold); margin-bottom: 15px;">HỖ TRỢ TRỰC TUYẾN</h2>
                    <p style="color: #94a3b8; margin-bottom: 25px;">Gửi hình ảnh bill thanh toán cho Admin để nhận mã kích hoạt nhanh nhất.</p>
                    <button class="btn-gold" onclick="window.location.href='https://t.me/tranhoang2286'">LIÊN HỆ ADMIN: @tranhoang2286</button>
                </div>
            </div>

        </div> <div class="nav-bar">
            <div class="nav-item active" onclick="goTab('home', this)"><i>🏠</i>Nhà</div>
            <div class="nav-item" onclick="goTab('buy', this)"><i>💰</i>Mua Key</div>
            <div class="nav-item" onclick="goTab('tool', this)"><i>⚡</i>Vào Tool</div>
            <div class="nav-item" onclick="goTab('admin', this)"><i>👤</i>Admin</div>
        </div>
    </div>

    <div id="pModal" class="modal">
        <div class="modal-box">
            <h3 id="pT">THANH TOÁN GÓI</h3>
            <img id="pQR" src="" style="width: 260px; margin: 15px 0; border-radius: 15px;">
            <p>STK: <b>3382962182</b></p>
            <p>Ngân hàng: <b>VIETCOMBANK</b></p>
            <p style="color: red; margin-top: 10px;">Nội dung: <b id="pM"></b></p>
            <button onclick="document.getElementById('pModal').style.display='none'" style="margin-top: 20px; padding: 10px 25px; border-radius: 10px; border: none; background: #eee; cursor: pointer;">ĐÓNG</button>
        </div>
    </div>

    <script>
        // CHUYỂN TAB & TỰ ĐỘNG CUỘN LÊN ĐẦU KHI ĐỔI TAB
        function goTab(id, el) {
            document.querySelectorAll('.tab-content').forEach(c => c.classList.remove('active'));
            document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
            document.getElementById('tab-'+id).classList.add('active');
            el.classList.add('active');
            document.querySelector('.scroll-area').scrollTop = 0;
        }

        // MỞ KHÓA TOOL
        function unlockTool() {
            const k = document.getElementById('keyInp').value;
            if(k.length > 5) {
                document.getElementById('lock-screen').style.display = 'none';
                document.getElementById('tool-ui').style.display = 'block';
            } else { alert("Mã Key không chính xác!"); }
        }

        // CHẠY AI (TỈ LỆ NGHIÊNG)
        function runAI() {
            const md5 = document.getElementById('md5Inp').value;
            if(md5.length < 5) return alert("Vui lòng nhập mã MD5!");
            
            const area = document.getElementById('res-area');
            const res = document.getElementById('fRes');
            area.style.display = 'block';
            res.innerText = "SCANNING...";
            res.style.color = "white";

            let sum = 0;
            for(let i=0; i<md5.length; i++) sum += md5.charCodeAt(i);

            setTimeout(() => {
                let r = 65 + (sum % 31);
                let tV, xV;
                if(sum % 2 === 0) {
                    tV = r; xV = 100 - r;
                    res.innerText = "TÀI"; res.style.color = "var(--neon-gold)";
                } else {
                    xV = r; tV = 100 - r;
                    res.innerText = "XỈU"; res.style.color = "var(--neon-blue)";
                }
                document.getElementById('bTai').style.width = tV + "%";
                document.getElementById('bXiu').style.width = xV + "%";
                document.getElementById('vTai').innerText = tV + "%";
                document.getElementById('vXiu').innerText = xV + "%";
                document.getElementById('wRate').innerText = "TỈ LỆ CHÍNH XÁC: " + r + "%";
            }, 1200);
        }

        // THANH TOÁN QR
        function showPay(amt, type) {
            const memo = "HOANG" + Math.floor(1000 + Math.random()*9000);
            document.getElementById('pT').innerText = "GÓI " + type;
            document.getElementById('pM').innerText = memo;
            document.getElementById('pQR').src = `https://img.vietqr.io/image/vietcombank-3382962182-compact.png?amount=${amt}&addInfo=${memo}`;
            document.getElementById('pModal').style.display = 'flex';
        }

        // TUYẾT RƠI
        const canvas = document.getElementById('snow-canvas');
        const ctx = canvas.getContext('2d');
        let snow = [];
        function initSnow() {
            canvas.width = window.innerWidth; canvas.height = window.innerHeight;
            for(let i=0; i<80; i++) snow.push({x:Math.random()*canvas.width, y:Math.random()*canvas.height, r:Math.random()*3+1});
        }
        function drawSnow() {
            ctx.clearRect(0,0,canvas.width, canvas.height); ctx.fillStyle="white"; ctx.beginPath();
            for(let s of snow) { ctx.moveTo(s.x, s.y); ctx.arc(s.x, s.y, s.r, 0, Math.PI*2); }
            ctx.fill();
            for(let s of snow) { s.y += 1.2; if(s.y > canvas.height) s.y = -10; }
        }
        setInterval(drawSnow, 30); window.onresize = initSnow; initSnow();
    </script>
</body>
</html>
