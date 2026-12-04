<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Bài tập 35 - Form Đăng Ký Người Dùng</title>
  <style>
    :root {
      --bg-gradient-start: #eef2ff;
      --bg-gradient-end: #e0e7ff;
      --card-bg: #ffffff;
      --text-primary: #0f172a;
      --text-secondary: #475569;
      --border-color: #cbd5e1;
      --primary: #2563eb;
      --primary-hover: #1d4ed8;
      --error: #dc2626;
      --error-bg: #fef2f2;
      --success: #15803d;
      --success-bg: #f0fdf4;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: linear-gradient(135deg, var(--bg-gradient-start), var(--bg-gradient-end));
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
      color: var(--text-primary);
    }

    .container {
      width: 100%;
      max-width: 440px;
      background: var(--card-bg);
      border-radius: 14px;
      padding: 28px 24px;
      box-shadow: 0 12px 30px rgba(15, 23, 42, 0.08);
      border: 1px solid #e2e8f0;
    }

    .header {
      margin-bottom: 22px;
    }

    .header h1 {
      font-size: 1.45rem;
      font-weight: 700;
      margin-bottom: 6px;
    }

    .header p {
      font-size: 0.9rem;
      color: var(--text-secondary);
      line-height: 1.45;
    }

    .form-group {
      margin-bottom: 16px;
    }

    label.field-label {
      display: block;
      font-size: 0.9rem;
      font-weight: 600;
      margin-bottom: 6px;
      color: var(--text-primary);
    }

    input[type="text"],
    input[type="email"],
    input[type="password"] {
      width: 100%;
      padding: 11px 12px;
      font-size: 0.95rem;
      border: 1.5px solid var(--border-color);
      border-radius: 8px;
      outline: none;
      transition: border-color 0.2s, box-shadow 0.2s;
      background: #fff;
    }

    input[type="text"]:focus,
    input[type="email"]:focus,
    input[type="password"]:focus {
      border-color: var(--primary);
      box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.15);
    }

    input.invalid {
      border-color: var(--error);
      background-color: var(--error-bg);
    }

    .hint {
      font-size: 0.78rem;
      color: var(--text-secondary);
      margin-top: 5px;
      line-height: 1.35;
    }

    .error-msg {
      display: none;
      font-size: 0.8rem;
      color: var(--error);
      margin-top: 5px;
      font-weight: 500;
    }

    .error-msg.active {
      display: block;
    }

    .checkbox-group {
      display: flex;
      align-items: flex-start;
      gap: 10px;
      margin-top: 8px;
      margin-bottom: 18px;
    }

    .checkbox-group input[type="checkbox"] {
      width: 18px;
      height: 18px;
      margin-top: 2px;
      flex-shrink: 0;
      accent-color: var(--primary);
      cursor: pointer;
    }

    .checkbox-label {
      font-size: 0.88rem;
      color: var(--text-secondary);
      line-height: 1.4;
      cursor: pointer;
    }

    .btn-submit {
      width: 100%;
      padding: 12px;
      font-size: 1rem;
      font-weight: 600;
      color: #ffffff;
      background-color: var(--primary);
      border: none;
      border-radius: 8px;
      cursor: pointer;
      transition: background-color 0.2s, transform 0.05s;
    }

    .btn-submit:hover {
      background-color: var(--primary-hover);
    }

    .btn-submit:active {
      transform: scale(0.99);
    }

    .alert-success {
      display: none;
      margin-top: 18px;
      padding: 14px;
      border-radius: 8px;
      background-color: var(--success-bg);
      border: 1px solid #86efac;
      color: var(--success);
      font-size: 0.88rem;
      line-height: 1.45;
    }

    .alert-success.active {
      display: block;
    }

    .stored-preview {
      margin-top: 8px;
      padding: 10px;
      background: #ffffff;
      border-radius: 6px;
      border: 1px dashed #86efac;
      color: var(--text-primary);
      font-size: 0.82rem;
      word-break: break-word;
    }

    @media (max-width: 480px) {
      .container {
        padding: 22px 18px;
        border-radius: 12px;
      }

      .header h1 {
        font-size: 1.25rem;
      }
    }
  </style>
</head>
<body>
  <main class="container">
    <div class="header">
      <h1>Đăng ký tài khoản</h1>
      <p>Điền đầy đủ thông tin bên dưới để tạo tài khoản mới.</p>
    </div>

    <form id="registerForm" novalidate>
      <div class="form-group">
        <label class="field-label" for="fullName">Họ và tên</label>
        <input type="text" id="fullName" name="fullName" placeholder="Ví dụ: Nguyễn Văn A" autocomplete="name" />
        <div class="error-msg" id="nameError">Vui lòng nhập họ và tên (ít nhất 2 ký tự).</div>
      </div>

      <div class="form-group">
        <label class="field-label" for="email">Email</label>
        <input type="email" id="email" name="email" placeholder="ten@example.com" autocomplete="email" />
        <div class="error-msg" id="emailError">Vui lòng nhập địa chỉ email hợp lệ.</div>
      </div>

      <div class="form-group">
        <label class="field-label" for="password">Mật khẩu</label>
        <input type="password" id="password" name="password" placeholder="Tối thiểu 8 ký tự" autocomplete="new-password" />
        <div class="hint">Ít nhất 8 ký tự, bao gồm chữ hoa, chữ thường và chữ số.</div>
        <div class="error-msg" id="passwordError">Mật khẩu chưa đạt yêu cầu (≥ 8 ký tự, có chữ hoa, chữ thường và số).</div>
      </div>

      <div class="checkbox-group">
        <input type="checkbox" id="terms" name="terms" />
        <label class="checkbox-label" for="terms">
          Tôi đồng ý với các điều khoản dịch vụ và chính sách bảo mật.
        </label>
      </div>
      <div class="error-msg" id="termsError" style="margin-top: -12px; margin-bottom: 14px;">
        Bạn cần đồng ý với điều khoản trước khi đăng ký.
      </div>

      <button type="submit" class="btn-submit">Đăng ký</button>
    </form>

    <div class="alert-success" id="successBox" role="status" aria-live="polite">
      <strong>Đăng ký thành công!</strong> Dữ liệu đã được lưu vào LocalStorage.
      <div class="stored-preview" id="storedInfo"></div>
    </div>
  </main>

  <script>
    const form = document.getElementById("registerForm");
    const nameInput = document.getElementById("fullName");
    const emailInput = document.getElementById("email");
    const passwordInput = document.getElementById("password");
    const termsInput = document.getElementById("terms");

    const nameError = document.getElementById("nameError");
    const emailError = document.getElementById("emailError");
    const passwordError = document.getElementById("passwordError");
    const termsError = document.getElementById("termsError");
    const successBox = document.getElementById("successBox");
    const storedInfo = document.getElementById("storedInfo");

    const STORAGE_KEY = "registered_users_demo";

    function isValidEmail(email) {
      return /^[^\s@]+@[^\s@]+\.[^\s@]{2,}$/.test(email.trim());
    }

    function isStrongPassword(password) {
      return /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d).{8,}$/.test(password);
    }

    function setFieldState(input, errorEl, isValid) {
      if (isValid) {
        input.classList.remove("invalid");
        errorEl.classList.remove("active");
      } else {
        input.classList.add("invalid");
        errorEl.classList.add("active");
      }
      return isValid;
    }

    function validateForm() {
      const nameValid = setFieldState(
        nameInput,
        nameError,
        nameInput.value.trim().length >= 2
      );
      const emailValid = setFieldState(
        emailInput,
        emailError,
        isValidEmail(emailInput.value)
      );
      const passwordValid = setFieldState(
        passwordInput,
        passwordError,
        isStrongPassword(passwordInput.value)
      );

      const termsValid = termsInput.checked;
      if (termsValid) {
        termsError.classList.remove("active");
      } else {
        termsError.classList.add("active");
      }

      return nameValid && emailValid && passwordValid && termsValid;
    }

    // Kiểm tra lại khi người dùng sửa dữ liệu
    [nameInput, emailInput, passwordInput].forEach((input) => {
      input.addEventListener("input", () => {
        if (input.classList.contains("invalid")) {
          validateForm();
        }
      });
    });

    termsInput.addEventListener("change", () => {
      if (termsError.classList.contains("active")) {
        termsError.classList.toggle("active", !termsInput.checked);
      }
    });

    form.addEventListener("submit", function (event) {
      event.preventDefault();
      successBox.classList.remove("active");

      if (!validateForm()) {
        return;
      }

      const existingUsers = JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]");
      const newUser = {
        id: Date.now(),
        fullName: nameInput.value.trim(),
        email: emailInput.value.trim().toLowerCase(),
        agreedTerms: true,
        createdAt: new Date().toISOString()
      };

      existingUsers.push(newUser);
      localStorage.setItem(STORAGE_KEY, JSON.stringify(existingUsers));

      storedInfo.innerHTML = `
        <div><strong>Họ tên:</strong> ${escapeHtml(newUser.fullName)}</div>
        <div><strong>Email:</strong> ${escapeHtml(newUser.email)}</div>
        <div><strong>Mật khẩu:</strong> •••••••• (không lưu plaintext vào LocalStorage)</div>
      `;
      successBox.classList.add("active");
      form.reset();
    });

    function escapeHtml(str) {
      return str
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#039;");
    }
  </script>
</body>
</html>
