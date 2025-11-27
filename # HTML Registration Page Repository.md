# HTML Registration Page Repository

This document contains a ready-to-use Git repository layout for a simple HTML registration page, including the full `registration.html` file, a `README.md` with setup instructions, a `.gitignore`, and an MIT `LICENSE`.

---

## Repository structure

```
registration-page/
├── registration.html
├── README.md
├── .gitignore
└── LICENSE
```

---

## registration.html

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Registration Page</title>
  <style>
    :root{--card-bg:#ffffff;--bg:#f4f6fb;--accent:#4f46e5}
    body{font-family:Inter,system-ui,Segoe UI,Roboto,Helvetica,Arial,sans-serif;background:var(--bg);display:flex;align-items:center;justify-content:center;min-height:100vh;margin:0}
    .container{background:var(--card-bg);padding:28px;border-radius:12px;box-shadow:0 10px 25px rgba(16,24,40,0.08);width:420px;max-width:92%}
    h1{font-size:20px;margin:0 0 8px}
    p.lead{margin:0 0 18px;color:#555}
    label{display:block;font-size:13px;margin-bottom:6px}
    input,select{width:100%;padding:10px 12px;border:1px solid #d6d8df;border-radius:8px;font-size:14px;box-sizing:border-box}
    .row{display:grid;grid-template-columns:1fr 1fr;gap:10px}
    .actions{display:flex;justify-content:space-between;align-items:center;margin-top:18px}
    button{background:var(--accent);color:#fff;border:0;padding:10px 16px;border-radius:10px;font-weight:600;cursor:pointer}
    button.secondary{background:#fff;color:var(--accent);border:1px solid #e0e6ff}
    .help{font-size:12px;color:#666;margin-top:8px}
    .error{color:#b91c1c;font-size:13px;margin-top:8px}
    small{display:block;margin-top:6px;color:#666}
    footer{font-size:12px;color:#777;margin-top:12px;text-align:center}
  </style>
</head>
<body>
  <div class="container">
    <h1>Create your account</h1>
    <p class="lead">Fill in the details below to register.</p>

    <form id="regForm" autocomplete="on">
      <label for="fullname">Full name</label>
      <input id="fullname" name="fullname" type="text" placeholder="Jane Doe" required minlength="2" />

      <label for="email" style="margin-top:12px">Email address</label>
      <input id="email" name="email" type="email" placeholder="you@example.com" required />

      <div class="row" style="margin-top:12px">
        <div>
          <label for="password">Password</label>
          <input id="password" name="password" type="password" placeholder="Create a password" required minlength="6" />
        </div>
        <div>
          <label for="confirm">Confirm password</label>
          <input id="confirm" name="confirm" type="password" placeholder="Repeat password" required minlength="6" />
        </div>
      </div>

      <label for="course" style="margin-top:12px">Select course</label>
      <select id="course" name="course" required>
        <option value="">-- choose a course --</option>
        <option>Web Development</option>
        <option>Data Science</option>
        <option>Operating Systems</option>
        <option>Algorithms</option>
      </select>

      <div class="actions">
        <div>
          <button type="submit">Register</button>
          <button type="button" class="secondary" id="resetBtn">Reset</button>
        </div>
      </div>

      <div id="msg" class="help" aria-live="polite"></div>
    </form>

    <footer>Already have an account? <a href="#">Sign in</a></footer>
  </div>

  <script>
    const form = document.getElementById('regForm');
    const msg = document.getElementById('msg');
    const resetBtn = document.getElementById('resetBtn');

    resetBtn.addEventListener('click', () => {
      form.reset();
      msg.textContent = '';
    });

    form.addEventListener('submit', (e) => {
      e.preventDefault();
      msg.textContent = '';

      const fullname = form.fullname.value.trim();
      const email = form.email.value.trim();
      const password = form.password.value;
      const confirm = form.confirm.value;
      const course = form.course.value;

      // simple client-side validation
      if (fullname.length < 2) return msg.textContent = 'Please enter your full name.';
      if (!email.includes('@')) return msg.textContent = 'Please enter a valid email.';
      if (password.length < 6) return msg.textContent = 'Password must be at least 6 characters.';
      if (password !== confirm) return msg.textContent = 'Passwords do not match.';
      if (!course) return msg.textContent = 'Please select a course.';

      // simulate saving (in a real app you'd send to a server)
      const user = {fullname,email,course,registeredAt:new Date().toISOString()};
      // store in localStorage for demo
      const existing = JSON.parse(localStorage.getItem('registrations') || '[]');
      existing.push(user);
      localStorage.setItem('registrations', JSON.stringify(existing));

      msg.textContent = `Thanks ${fullname.split(' ')[0]}! You registered for ${course}.`;
      form.reset();
    });
  </script>
</body>
</html>
```

---

## README.md

````markdown
# Registration Page

A simple static HTML registration page with client-side validation and a demo localStorage save.

## Files

- `registration.html` — the registration form you can open in a browser.

## How to use locally

1. Clone or download this repository.
2. Open `registration.html` in your browser (double-click or `File -> Open`).

## How to turn this into a Git repository and push to GitHub

```bash
# create the repo locally
mkdir registration-page
cd registration-page
# save the files (registration.html, README.md, .gitignore, LICENSE)

# initialize git
git init
git add .
git commit -m "Initial commit: registration page"

# create a GitHub repo and push (replace <YOUR-USERNAME> and repo name)
# on GitHub create a new repo named registration-page (no README)

git remote add origin https://github.com/<YOUR-USERNAME>/registration-page.git
git branch -M main
git push -u origin main
````

## License

This project is provided under the MIT License.

```

---

## .gitignore

```

# Ignore system files

.DS_Store
Thumbs.db

# Node modules (if you later add tooling)

node_modules/

# IDE settings

.vscode/

````

---

## LICENSE (MIT)

```text
MIT License

Copyright (c) 2025

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
````

---

If you'd like, I can:

* Generate a ZIP file with these files for you to download.
* Create a GitHub repository (I'll give you the exact commands and a template `README` and commit message).
* Add more features: server-side example (Node/Express), validation improvements, CSS framework, or responsive tweaks.

Tell me which one you want next and I'll do it. 🎉
