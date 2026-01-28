# 🏁 Tucson Derby Brats Website

This is the official repository for the **Tucson Jr. Roller Derby** website. Built with a "Modern Grunge" aesthetic, this site serves as our primary recruitment tool for kids aged 8-17 and a resource hub for our punk, alternative, and queer-affirming community.

## 🛠 The Tech Stack
To keep hosting costs at **$0/month** and performance high, we use:
* **SSG:** [Hugo](https://gohugo.io/) (Extended Version)
* **Theme:** Custom logic based on the **Ananke** framework.
* **Hosting:** TBD (Auto-deploys on every `git push`).
* **Forms/Payments:** Tally.so + Stripe.
* **Styling:** Custom CSS featuring "Prickly Pear" Pink and "Void" Black.

---

## 🚀 Local Development Setup

To make changes to the site or add content, follow these steps:

### 1. Prerequisites
You must have the **Hugo Extended** version installed (minimum v0.146.0).
* **Mac:** Install manually from [here](https://github.com/gohugoio/hugo/releases/latest)
* **Windows:** `winget install hugo.hugo`

### 2. Clone the Repo
```bash
git clone [https://github.com/](https://github.com/)cnieren/tucson-derby-brats.git
cd tucson-derby-brats
```

### 3. Initialize Theme Submodules
```bash
git submodule update --init --recursive
```

### 4. Run Local Server
```bash
hugo server -D
```
The site will be live at http://localhost:1313/. Changes will live-reload as you save files.

---
📂 Project Structure
    content/ - Where the Markdown (.md) files live (Join Us, About, etc.).
    assets/css/custom.css - The "Punk" styling rules (colors, fonts, grain textures).
    static/ - All images, videos, and logo assets.
    layouts/ - Custom HTML templates that override the theme.
    data/ - (Coming Soon) YAML files for our Sponsor "Sticker Wall."

🎨 Design Guide
    Primary Pink: #FF00FF (Electric Prickly Pear)
    Background: #1A1A1B (Void Black)
    Fonts: Special Elite (Headers) and Montserrat (Body).

🤝 Contributing
    Create a new branch: git checkout -b feature/new-content-name
    Commit your changes: git commit -m 'Added new skater FAQ'
    Push to the branch: git push origin feature/new-content-name
    Open a Pull Request.

⚖️ License
This project is for the Tucson Jr. Roller Derby (501c3). All rights reserved.