### 🗂 Folder Structure

```
node-auth-app/
├── index.html
├── js/
│   └── main.js
|   └── update-users.js
├── data/
│   └── users.json
├── .github/
|   └── workflows/
|       └── update-users.yml
├── package.json
└── package-lock.json
```

---

### 🔵 `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Mini Auth App</title>
  <style>
    body { font-family: sans-serif; margin: 2em; }
    label, input { display: block; margin-bottom: 1em; }
    button { padding: 0.5em 1em; }
  </style>
</head>
<body>
  <h1>🧑‍💻 Register</h1>
  <form id="register-form">
    <label>
      Username:
      <input type="text" id="username" required />
    </label>
    <label>
      Password:
      <input type="password" id="password" required />
    </label>
    <button type="submit">Register</button>
  </form>

  <script src="js/main.js"></script>
</body>
</html>
```

---

### 🟨 `js/main.js`

```js
document.getElementById('register-form').addEventListener('submit', async function (e) {
  e.preventDefault();

  const username = document.getElementById('username').value.trim();
  const password = document.getElementById('password').value.trim();

  if (!username || !password) {
    alert('Please fill out both fields.');
    return;
  }

  const payload = {
    username: username,
    password: password
  };

  try {
    const response = await fetch('http://localhost:3000/register', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify(payload)
    });

    if (response.ok) {
      alert('Registration submitted successfully!');
    } else {
      alert('Failed to submit registration.');
    }
  } catch (error) {
    console.error('Error:', error);
    alert('An error occurred.');
  }
});

```

> 🔧 Replace `YOUR_USERNAME` and `YOUR_REPO` with your actual GitHub username and repository name.

---

### 🟩 `data/users.json`

```json
[]
```

> This file will store your registered users. Leave it as an empty array initially.

---

### 🟦 `.github/workflows/update-users.yml`

```yaml
name: Update Users JSON

on:
  issues:
    types: [opened]  # Trigger action when an issue is created

jobs:
  update-users-json:
    runs-on: ubuntu-latest
    steps:
      # Checkout the repository code
      - name: Checkout code
        uses: actions/checkout@v2

      # Set up Node.js
      - name: Set up Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '14'

      # Install dependencies
      - name: Install dependencies
        run: npm install

      # Run the script to update the JSON file
      - name: Update users.json file
        run: node js/update-users.js
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}  # Pass the secret to the script

      # Commit and push changes to GitHub
      - name: Commit changes
        run: |
          git config --global user.name "GitHub Actions"
          git config --global user.email "actions@github.com"
          git add data/users.json
          git commit -m "Update users.json with new registration"
          git push

```