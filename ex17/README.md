# ex17 — Account Registration Form with JavaScript Validation

## Description

An account registration form (`"Đăng ký tài khoản"`) rendered as a centered `560px` card with real-time JavaScript validation. The exercise practises client-side input validation on `input` and `submit`, regex email checking, password confirmation matching, and dynamic `.is-valid` / `.is-invalid` feedback states.

- `<form class="register-form" id="register-form" novalidate>` wraps `.form-header` and four `.form-group` fields: `#full-name`, `#email`, `#password`, and `#confirm-password`, each paired with a `.feedback` element.
- `js/script.js` validates full name (`>= 2` characters), email format (`EMAIL_REGEX`), password length (`>= 6` characters), and password confirmation match via `setFieldState()`.
- Valid fields receive `.is-valid` (`#16a34a` border and `"✓ Hợp lệ"`), while invalid fields receive `.is-invalid` (`#dc2626` border, `#fef2f2` background, and an `"✗ ..."` error message).
- Submitting a valid form displays a confirmation message inside `#form-status`.
- Colours are declared once in `:root`: `--bg-page`, `--bg-card`, `--border-card`, `--primary-orange`, `--error-color`, `--error-bg`, `--valid-color`, `--text-main`, `--text-muted`, `--border-input`.

## Installation & Run

```bash
git clone https://github.com/vudan150907-beep/cse122-2551260998.git
cd cse122-2551260998/ex17
```

Open `index.html` in Chrome or Edge. No dependency, no build step, works offline.

## Usage

1. Load the page — the registration form renders centered with empty fields.
2. Type into each field to trigger live validation feedback (`✓ Hợp lệ` or `✗ ...` error messages).
3. Click **Đăng ký** with all valid fields to see the `#form-status` success banner.

## Screenshot

![ex17 result](images/ex17-ket-qua.png)

*Figure: ex17 rendered in Chrome at a desktop window width.*

## Author & Contact

- **Name:** Vũ Thế Đan
- **Student ID:** 2551260998
- **Course:** CSE122 — Fundamental Web Application Development
- **GitHub:** https://github.com/vudan150907-beep/cse122-2551260998.git
