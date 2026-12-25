# India Equity Reports — Auto-Refreshing Mobile Web App

Your personal **MF vs Delivery Position Report**, **NSE Delivery Position Analysis**, **Current MF Analysis**, and **Corporate Actions** suite — ready for **free GitHub Pages hosting**, **automatic weekday NSE refreshes via GitHub Actions**, and **one-tap Home Screen installation** on Android or iPhone.

## 5-Minute One-Time Setup

### 1. Create a Free GitHub Repository
1. Sign in to [github.com](https://github.com) and click **New** to create a repository (for example, `india-equity-reports`).
2. Keep it **Public** (free GitHub Pages + unlimited free GitHub Actions minutes).
3. Unzip this folder on your computer and upload **all files and folders** (`index.html`, `data/`, `scripts/`, `.github/`) into the repository root.
   - *Tip:* Make sure the hidden `.github/workflows/daily-nse-refresh.yml` folder is included! If your browser's drag-and-drop hides `.github`, you can create `.github/workflows/daily-nse-refresh.yml` directly in GitHub via **Add file → Create new file** and paste the YAML content.

### 2. Turn On GitHub Pages (Your Live App URL)
1. In your repository, go to **Settings → Pages**.
2. Under **Build and deployment → Source**, select **Deploy from a branch**.
3. Choose branch `main` and folder `/ (root)`, then click **Save**.
4. After ~1 minute, your live app URL will appear at the top:
   `https://<your-username>.github.io/india-equity-reports/`

### 3. Enable Automatic Daily NSE Refreshes
1. Go to the **Actions** tab in your repository and click **I understand my workflows, go ahead and enable them** (if prompted).
2. Click **Daily NSE Delivery Refresh** on the left → click **Run workflow** once to test an immediate live pull.
3. From now on, GitHub's servers automatically download the latest 10 trading days of NSE `sec_bhavdata_full` files every **Monday–Friday at 6:35 PM IST** (with a backup run at **7:35 PM IST**), compute your exact **NSE Delivery Position Analysis** & **MF vs Delivery Position Report**, and update `data/latest_data.json`.

### 4. Add to Your Phone Home Screen
- **Android (Chrome):** Open your `https://<your-username>.github.io/india-equity-reports/` link → tap the **⋮ menu** → **Add to Home screen** → **Install**.
- **iPhone (Safari):** Open the link in Safari → tap the **Share** icon → **Add to Home Screen** → **Add**.

## How Daily & Monthly Updates Work
- **Daily (Automatic):** Tap **Refresh Data** inside your phone app anytime after market close — it pulls `./data/latest_data.json` in one tap and refreshes all tables and charts.
- **Monthly (Mutual Fund Holdings):** Mutual fund portfolios update once a month. Ask Gemini for a fresh **Current MF Analysis** once a month and replace `data/mf_holdings.json` in your repository.
