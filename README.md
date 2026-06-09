# Noor Ali Therapy — Website

A professional therapy website built with [Astro](https://astro.build), designed for Noor Ali's psychotherapy practice.

---

## Before You Start

You will need:
- [Node.js](https://nodejs.org) installed (version 18 or later — download the LTS version)
- A free [GitHub](https://github.com) account
- A free [Formspree](https://formspree.io) account (for the contact form)

---

## 1. Add Your Images

Copy the following photos into the `public/images/` folder, naming them exactly as shown:

| Filename             | Which photo                          |
|----------------------|--------------------------------------|
| `beach.jpg`          | Beach / ocean scene                  |
| `noor.jpg`           | Noor's portrait photo                |
| `daisies.jpg`        | Close-up daisy photo                 |
| `garden-daisies.jpg` | Daisies in the garden                |
| `heart-rock.jpg`     | Heart-shaped rock                    |

**Tip:** Before adding images, resize them so background images are no wider than 1600px
and portraits no wider than 900px. Use [Squoosh](https://squoosh.app) (free, browser-based).

---

## 2. Set Up the Contact Form (Formspree)

The contact form uses Formspree, which is free for up to 50 submissions per month.

1. Go to [formspree.io](https://formspree.io) and create a free account.
2. Click **New Form**, give it a name (e.g. "Noor Ali Therapy Contact"), and enter Noor's email address.
3. Copy the **Form ID** — it looks like `xrgvwkpb` (8 characters).
4. Open `src/pages/contact.astro` and find this line near the top of the `<form>` tag:

   ```html
   action="https://formspree.io/f/YOUR_FORM_ID"
   ```

   Replace `YOUR_FORM_ID` with the ID you copied. For example:

   ```html
   action="https://formspree.io/f/xrgvwkpb"
   ```

5. Save the file.

---

## 3. Run the Site Locally (Preview on Your Computer)

Open a terminal (search for "Terminal" or "PowerShell" on Windows), navigate to this folder,
and run:

```bash
npm install
npm run dev
```

Then open your browser and go to: **http://localhost:4321**

You should see the site. Press `Ctrl + C` to stop the server.

---

## 4. Deploy to GitHub Pages

### Step 4a — Create a GitHub Repository

1. Log in to [github.com](https://github.com).
2. Click the **+** icon in the top-right corner → **New repository**.
3. Name it something like `noor-ali-therapy` (no spaces — use hyphens).
4. Set it to **Public** (required for free GitHub Pages).
5. Leave everything else as default and click **Create repository**.

### Step 4b — Update the Astro Config

Open `astro.config.mjs` and update the two values at the top:

```js
export default defineConfig({
  site: 'https://YOUR_GITHUB_USERNAME.github.io',
  base: '/YOUR_REPOSITORY_NAME',
});
```

**Example:** If your GitHub username is `joebrown` and your repository is named `noor-ali-therapy`:

```js
export default defineConfig({
  site: 'https://joebrown.github.io',
  base: '/noor-ali-therapy',
});
```

Save the file.

### Step 4c — Push the Code to GitHub

In your terminal (make sure you are still in the `noor-ali-therapy` folder), run these commands
one at a time:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/YOUR_REPOSITORY_NAME.git
git push -u origin main
```

Replace `YOUR_GITHUB_USERNAME` and `YOUR_REPOSITORY_NAME` with your actual values.

**Example:**
```bash
git remote add origin https://github.com/joebrown/noor-ali-therapy.git
```

GitHub will ask for your username and password the first time. Use your GitHub username and a
**Personal Access Token** (not your password) — see below if you haven't set one up.

> **How to create a Personal Access Token:**
> 1. Go to GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
> 2. Click **Generate new token (classic)**
> 3. Give it a name, set expiry to 1 year, and tick the **repo** checkbox
> 4. Click **Generate token** and copy it — use this as your password when prompted

### Step 4d — Enable GitHub Pages

1. Go to your repository on GitHub.
2. Click **Settings** (tab along the top).
3. Click **Pages** in the left sidebar.
4. Under **Source**, select **GitHub Actions**.
5. Click **Save**.

GitHub will now automatically build and deploy the site every time you push to the `main` branch.
The first deployment takes about 2–3 minutes.

### Step 4e — View Your Live Site

After the deployment completes, your site will be live at:

```
https://YOUR_GITHUB_USERNAME.github.io/YOUR_REPOSITORY_NAME
```

You can also see deployment progress under the **Actions** tab of your repository.

---

## 5. Making Changes Later

Whenever you want to update the site (change text, add a photo, etc.):

1. Make your edits to the files.
2. Open your terminal and run:

```bash
git add .
git commit -m "Describe what you changed"
git push
```

The site will automatically rebuild and go live within a few minutes.

---

## Project Structure

```
noor-ali-therapy/
├── public/
│   ├── favicon.svg
│   └── images/          ← Put your photos here
├── src/
│   ├── components/
│   │   ├── Header.astro
│   │   └── Footer.astro
│   ├── layouts/
│   │   └── Layout.astro
│   ├── pages/
│   │   ├── index.astro   ← Home page
│   │   ├── about.astro   ← About page
│   │   ├── services.astro
│   │   └── contact.astro
│   └── styles/
│       └── global.css
├── astro.config.mjs      ← Update site + base before deploying
└── README.md
```

---

## Getting Help

- Astro docs: [docs.astro.build](https://docs.astro.build)
- Formspree docs: [help.formspree.io](https://help.formspree.io)
- GitHub Pages docs: [docs.github.com/pages](https://docs.github.com/en/pages)
