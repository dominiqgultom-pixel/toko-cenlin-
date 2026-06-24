<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Jajanan Khas Indonesia · Login</title>
    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css" />
    <style>
        /* ── Reset & Base ── */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', 'Poppins', system-ui, -apple-system, sans-serif;
            background: #f8f3ed;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 24px;
            transition: background 0.3s;
        }

        /* ── Card Container ── */
        .card {
            max-width: 720px;
            width: 100%;
            background: #ffffff;
            border-radius: 32px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.10), 0 8px 24px rgba(0, 0, 0, 0.06);
            padding: 40px 36px 32px;
            transition: transform 0.2s ease;
        }

        .card:hover {
            transform: translateY(-4px);
        }

        /* ── Login Box ── */
        .login-box {
            max-width: 380px;
            margin: 0 auto;
            padding: 12px 0 6px;
        }

        .login-box h2 {
            font-size: 24px;
            font-weight: 600;
            color: #2d1b0e;
            text-align: center;
            margin-bottom: 6px;
        }

        .login-box .login-sub {
            text-align: center;
            color: #8b7a6b;
            font-size: 14px;
            margin-bottom: 24px;
        }

        .login-box .login-sub i {
            color: #e67e22;
        }

        .login-form .form-group {
            margin-bottom: 18px;
        }

        .login-form label {
            display: block;
            font-weight: 500;
            font-size: 14px;
            color: #3d2a1a;
            margin-bottom: 5px;
        }

        .login-form label i {
            width: 20px;
            color: #e67e22;
        }

        .login-form input {
            width: 100%;
            padding: 12px 16px;
            border: 2px solid #efe6dc;
            border-radius: 40px;
            font-size: 15px;
            background: #fdfaf7;
            transition: border 0.2s, box-shadow 0.2s;
            outline: none;
            color: #2d1b0e;
        }

        .login-form input:focus {
            border-color: #e67e22;
            box-shadow: 0 0 0 4px rgba(230, 126, 34, 0.12);
            background: #ffffff;
        }

        .login-form .btn-login {
            width: 100%;
            padding: 13px;
            background: linear-gradient(135deg, #e67e22, #d35400);
            border: none;
            border-radius: 40px;
            font-size: 17px;
            font-weight: 600;
            color: #fff;
            cursor: pointer;
            transition: all 0.25s ease;
            box-shadow: 0 4px 14px rgba(230, 126, 34, 0.30);
            letter-spacing: 0.5px;
            margin-top: 6px;
        }

        .login-form .btn-login:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 24px rgba(230, 126, 34, 0.35);
            background: linear-gradient(135deg, #f39c12, #e67e22);
        }

        .login-form .btn-login:active {
            transform: scale(0.98);
        }

        .login-error {
            background: #fde8e8;
            color: #b33c3c;
            padding: 10px 16px;
            border-radius: 40px;
            font-size: 14px;
            text-align: center;
            margin-bottom: 16px;
            border-left: 4px solid #b33c3c;
            display: none;
        }

        .login-error.show {
            display: block;
        }

        .login-error i {
            margin-right: 8px;
        }

        /* ── Snack Grid (hidden by default) ── */
        .snack-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
            gap: 12px;
            margin: 20px 0 28px;
        }

        .snack-item {
            background: #fdf8f3;
            padding: 12px 10px;
            border-radius: 16px;
            text-align: center;
            font-size: 15px;
            font-weight: 500;
            color: #3d2a1a;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
            border: 1px solid #f0e8e0;
            transition: all 0.2s ease;
            cursor: default;
            letter-spacing: 0.3px;
        }

        .snack-item:hover {
            background: #fef6ed;
            border-color: #e67e22;
            box-shadow: 0 4px 14px rgba(230, 126, 34, 0.12);
            transform: scale(1.02);
        }

        .snack-item .emoji {
            display: block;
            font-size: 20px;
            margin-bottom: 4px;
        }

        /* ── Header ── */
        .header {
            text-align: center;
            margin-bottom: 28px;
            position: relative;
        }

        .header::after {
            content: '';
            display: block;
            width: 80px;
            height: 4px;
            background: linear-gradient(90deg, #e67e22, #f1c40f);
            border-radius: 4px;
            margin: 14px auto 0;
        }

        .header h1 {
            font-size: 28px;
            font-weight: 700;
            color: #2d1b0e;
            letter-spacing: 1px;
        }

        .header h1 i {
            color: #e67e22;
            margin-right: 8px;
        }

        .header .subtitle {
            font-size: 14px;
            color: #8b7a6b;
            margin-top: 4px;
            font-weight: 400;
            letter-spacing: 0.5px;
        }

        /* ── Divider ── */
        .divider {
            border: none;
            height: 2px;
            background: linear-gradient(90deg, transparent, #e8ddd0, transparent);
            margin: 10px 0 22px;
        }

        /* ── Contact Info ── */
        .contact {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            align-items: center;
            gap: 18px 28px;
            padding: 16px 12px 4px;
            border-radius: 20px;
            background: #fcf8f4;
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 14px;
            color: #3d2a1a;
            background: #ffffff;
            padding: 8px 18px 8px 14px;
            border-radius: 40px;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
            border: 1px solid #efe6dc;
            transition: all 0.2s ease;
        }

        .contact-item:hover {
            border-color: #d4b8a0;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
        }

        .contact-item i {
            font-size: 18px;
            color: #e67e22;
            width: 22px;
            text-align: center;
        }

        .contact-item .label {
            font-weight: 300;
            color: #8b7a6b;
            margin-right: 2px;
        }

        .contact-item .value {
            font-weight: 600;
            color: #2d1b0e;
        }

        /* ── Footer ── */
        .footer {
            text-align: center;
            margin-top: 20px;
            font-size: 12px;
            color: #b8a89a;
            letter-spacing: 0.5px;
        }

        .footer i {
            color: #e67e22;
            font-size: 11px;
        }

        /* ── Hidden content (logged-in view) ── */
        .content-protected {
            display: none;
        }

        .content-protected.show {
            display: block;
        }

        .login-box.hide {
            display: none;
        }

        /* ── Responsive ── */
        @media (max-width: 540px) {
            .card {
                padding: 24px 18px 20px;
                border-radius: 24px;
            }
            .header h1 {
                font-size: 22px;
            }
            .snack-grid {
                grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
                gap: 10px;
            }
            .snack-item {
                font-size: 13px;
                padding: 10px 6px;
            }
            .contact {
                flex-direction: column;
                gap: 10px;
                padding: 12px 8px;
            }
            .contact-item {
                width: 100%;
                justify-content: center;
                padding: 8px 12px;
                font-size: 13px;
            }
            .login-box {
                padding: 0 4px;
            }
        }

        @media (max-width: 400px) {
            .snack-grid {
                grid-template-columns: repeat(2, 1fr);
                gap: 8px;
            }
            .snack-item {
                font-size: 12px;
                padding: 8px 4px;
            }
        }
    </style>
</head>
<body>

    <div class="card" id="appCard">

        <!-- ===== LOGIN SECTION ===== -->
        <div class="login-box" id="loginBox">
            <h2><i class="fas fa-lock" style="color:#e67e22; margin-right:6px;"></i>Masuk</h2>
            <div class="login-sub">
                <i class="fas fa-utensils"></i> &nbsp;Untuk melihat daftar jajanan
            </div>

            <div class="login-error" id="loginError">
                <i class="fas fa-exclamation-circle"></i> Email atau password salah. Coba lagi.
            </div>

            <form class="login-form" id="loginForm" autocomplete="off">
                <div class="form-group">
                    <label for="emailInput"><i class="fas fa-envelope"></i> Email</label>
                    <input type="email" id="emailInput" placeholder="dominiqgultom@gmail.com" value="dominiqgultom@gmail.com" required />
                </div>
                <div class="form-group">
                    <label for="passwordInput"><i class="fas fa-key"></i> Password</label>
                    <input type="password" id="passwordInput" placeholder="••••••••" required />
                </div>
                <button type="submit" class="btn-login"><i class="fas fa-sign-in-alt" style="margin-right:8px;"></i> Masuk</button>
            </form>

            <div style="text-align:center; margin-top:18px; font-size:13px; color:#b8a89a;">
                <i class="fas fa-info-circle"></i> Gunakan password: <strong style="color:#e67e22;">semiganteng</strong>
            </div>
        </div>

        <!-- ===== PROTECTED CONTENT (snacks + contact) ===== -->
        <div class="content-protected" id="protectedContent">

            <!-- HEADER -->
            <div class="header">
                <h1>
                    <i class="fas fa-utensils"></i> Jajanan Khas Indonesia
                </h1>
                <div class="subtitle">🇮🇩 19 cita rasa tradisional</div>
            </div>

            <!-- SNACK GRID -->
            <div class="snack-grid">
                <div class="snack-item"><span class="emoji">🍘</span>Cireng</div>
                <div class="snack-item"><span class="emoji">🫕</span>Tahu Gejrot</div>
                <div class="snack-item"><span class="emoji">🍡</span>Luis</div>
                <div class="snack-item"><span class="emoji">🥟</span>Cehil</div>
                <div class="snack-item"><span class="emoji">🍢</span>Batagar</div>
                <div class="snack-item"><span class="emoji">🥗</span>Bala-bala</div>
                <div class="snack-item"><span class="emoji">🌯</span>Risol</div>
                <div class="snack-item"><span class="emoji">🧁</span>Putu Ayu</div>
                <div class="snack-item"><span class="emoji">🍙</span>Lemper</div>
                <div class="snack-item"><span class="emoji">🧇</span>Kue Mangkok</div>
                <div class="snack-item"><span class="emoji">🍩</span>Onde-onde</div>
                <div class="snack-item"><span class="emoji">🥞</span>Dadar Gulung</div>
                <div class="snack-item"><span class="emoji">🍡</span>Cilok</div>
                <div class="snack-item"><span class="emoji">🥞</span>Martabak Manis</div>
                <div class="snack-item"><span class="emoji">🍟</span>Kerupuk</div>
                <div class="snack-item"><span class="emoji">🍯</span>Jalabia</div>
                <div class="snack-item"><span class="emoji">🧺</span>Jajanan Pasar</div>
                <div class="snack-item"><span class="emoji">🍬</span>Peyeum</div>
                <div class="snack-item"><span class="emoji">🥞</span>Serabi</div>
            </div>

            <hr class="divider" />

            <!-- CONTACT -->
            <div class="contact">
                <div class="contact-item">
                    <i class="fas fa-user"></i>
                    <span class="label">Nama</span>
                    <span class="value">Chenlyn Dominiq Gultom</span>
                </div>
                <div class="contact-item">
                    <i class="fas fa-envelope"></i>
                    <span class="label">Email</span>
                    <span class="value">dominiqgultom@gmail.com</span>
                </div>
                <div class="contact-item">
                    <i class="fas fa-phone-alt"></i>
                    <span class="label">Telepon</span>
                    <span class="value">0831 9229 1980</span>
                </div>
            </div>

            <div class="footer">
                <i class="fas fa-heart"></i> &nbsp;Kuliner Nusantara &nbsp; <i class="fas fa-heart"></i>
                <br />
                <span style="font-size:11px; color:#ccc; margin-top:4px; display:inline-block;">
                    <i class="fas fa-sign-out-alt" style="cursor:pointer; color:#e67e22;" id="logoutBtn" title="Keluar"></i> &nbsp; Logout
                </span>
            </div>
        </div>

    </div>

    <script>
        (function() {
            const loginBox = document.getElementById('loginBox');
            const protectedContent = document.getElementById('protectedContent');
            const loginForm = document.getElementById('loginForm');
            const loginError = document.getElementById('loginError');
            const emailInput = document.getElementById('emailInput');
            const passwordInput = document.getElementById('passwordInput');
            const logoutBtn = document.getElementById('logoutBtn');

            // --- Validasi login ---
            function handleLogin(e) {
                e.preventDefault();

                const email = emailInput.value.trim();
                const password = passwordInput.value.trim();

                // Password yang benar: "semiganteng" (case sensitive)
                // Email boleh apa saja, asal terisi (bisa juga dikosongkan, tapi kita minta minimal @)
                const isValidEmail = email.length > 0 && email.includes('@');
                const isValidPassword = password === 'semiganteng';

                if (isValidEmail && isValidPassword) {
                    // Sembunyikan error
                    loginError.classList.remove('show');
                    // Tampilkan konten, sembunyikan login
                    loginBox.classList.add('hide');
                    protectedContent.classList.add('show');
                    // Reset form
                    loginForm.reset();
                } else {
                    loginError.classList.add('show');
                    // Clear password untuk keamanan
                    passwordInput.value = '';
                    // Fokus ke password
                    passwordInput.focus();
                }
            }

            // --- Logout ---
            function handleLogout() {
                protectedContent.classList.remove('show');
                loginBox.classList.remove('hide');
                loginError.classList.remove('show');
                emailInput.value = 'dominiqgultom@gmail.com';
                passwordInput.value = '';
                // Fokus ke email
                emailInput.focus();
            }

            // --- Event listeners ---
            loginForm.addEventListener('submit', handleLogin);

            if (logoutBtn) {
                logoutBtn.addEventListener('click', handleLogout);
            }

            // --- Opsional: tekan Enter di form sudah terhandle oleh submit ---

            // --- Pre-fill email untuk kemudahan (sudah di value) ---

            // --- Jika pengguna sudah login (misal dari session) tidak ada, default ke login ---
            // Pastikan state awal: login terlihat, konten tersembunyi
            loginBox.classList.remove('hide');
            protectedContent.classList.remove('show');
            loginError.classList.remove('show');

            // Tampilkan pesan password di bawah form (sudah ada)

        })();
    </script>

</body>
</html>
