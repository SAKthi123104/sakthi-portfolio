# Personal Portfolio Website

A responsive dark portfolio website built with HTML, CSS, JavaScript, Python Flask and SQLite.

## Features
- Responsive layout for laptop and mobile
- About, skills and projects sections
- Contact form connected to Flask
- Contact messages saved in `portfolio.db` (SQLite)
- Mobile navigation menu

## Run on Windows

1. Install Python if it is not already installed.
2. Open this folder in VS Code.
3. Open the VS Code terminal in this folder.
4. Install Flask:

   ```bash
   py -m pip install -r requirements.txt
   ```

5. Start the website:

   ```bash
   py app.py
   ```

6. Open this address in your browser:

   `http://127.0.0.1:5000`

## Personalize before publishing

Open `templates/index.html` and update:
- `Sakthi` / `SB` to your preferred display name
- `yourmail@example.com` to your email address
- Skills to match your actual level
- Project descriptions and technology tags to match what you have built
- Add GitHub and LinkedIn links when ready

## View contact messages

Messages submitted through the form are stored in `portfolio.db` in the project folder. Do not publish this database or expose it publicly. For deployment, change `app.secret_key`, turn off Flask debug mode, and use a production WSGI server.
