<div align="center">

<img src="./assets/naykaa_logo.svg" alt="Nykaa logo" width="220" />

# Customer Retention Analysis

**Why aren't new customers coming back?**
₹6L spent, 2,000 customers won, only 30% reordered. This project finds out why.

<br/>

<a href="https://abhishek88788.github.io/nykaa-analysis/"><img src="https://img.shields.io/badge/Live_Dashboard-Open-FC2779?style=for-the-badge&logo=githubpages&logoColor=white" alt="Live Web Dashboard" /></a>
<a href="https://github.com/Abhishek88788/nykaa-analysis/releases/tag/v1.0.0"><img src="https://img.shields.io/badge/Power_BI-Download_.pbix-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Download Power BI file" /></a>
<a href="https://www.kaggle.com/datasets/memesu/naykaa-dataset-dumy"><img src="https://img.shields.io/badge/Kaggle-Dataset-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle Dataset" /></a>

<sub>Practice project on simulated data · Not affiliated with or endorsed by Nykaa</sub>

</div>

---

## 🎬 Walkthrough

https://github.com/user-attachments/assets/5605a03b-4913-4a2a-904b-fbabb98f67b7

## 🖼️ Dashboard Pages

<table>
  <tr>
    <td width="50%" align="center">
      <img src="./assets/executive_overview_page.png" alt="Executive Overview page" width="100%" /><br/>
      <sub><b>Executive Overview</b></sub>
    </td>
    <td width="50%" align="center">
      <img src="./assets/acquisition_channels_page.png" alt="Acquisition Channels page" width="100%" /><br/>
      <sub><b>Acquisition Channels</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="./assets/welcome_offer_page.png" alt="Welcome Offer page" width="100%" /><br/>
      <sub><b>Welcome Offer</b></sub>
    </td>
    <td width="50%" align="center">
      <img src="./assets/category_retention_page.png" alt="Category Retention page" width="100%" /><br/>
      <sub><b>Category Retention</b></sub>
    </td>
  </tr>
</table>

---

## 📌 Case Study

### The Problem
- ₹5.97L acquisition spend, Jun to Aug 2026
- **2,000** new customers
- **30%** placed a second order by 31 Oct 2026
- Target: **40%** (a 10-point gap)

### The Approach
- Cleaned and validated 4 linked tables (customers, orders, products, channels)
- Tested 3 management hypotheses:
  - 📣 **Channel:** Instagram vs Google Ads
  - 🏷️ **Offer:** the 40% welcome discount
  - 💄 **Category:** skincare vs makeup
- Compared channels on CAC, cost per repeat customer and revenue, not repeat rate alone
- Built the same dashboard twice: **Web (HTML)** and **Power BI**

### Final Outcome

| Hypothesis | What the data shows |
|---|---|
| 📣 Instagram brings one-time buyers | **Not supported.** Instagram 31% repeat vs Google Ads 21%, and about ₹1,382 vs ₹1,820 per repeat customer |
| 🏷️ 40% offer attracts deal hunters | **Supported.** Repeat rate: 40% off → 16%, 20% off → 34%, no offer → 46% |
| 💄 Skincare retains better | **Supported.** Skincare 40% vs makeup 23%, and it holds within every offer tier |

**Recommendations**
- 🔬 Test 20% or a targeted offer against 40%, with a randomised holdout
- ✋ Hold Instagram, and don't shift budget to Google Ads on this evidence
- 🧴 Put retention spend behind skincare, and use makeup as an entry point with a skincare cross-sell
- 🤝 Trial extra budget in Referral, the best-retaining channel (40%)

> Findings are observed patterns, not proven causes. There is no margin data, so channel profit can't be judged.

---

## 🚀 How to Use

**🌐 Web Dashboard**
- Open the [live link](https://abhishek88788.github.io/nykaa-analysis/)
- Explore interactively in **Dark or Light mode**
- No setup needed

**<img src="https://thumb.wikimedia.org/wikipedia/commons/thumb/c/cf/New_Power_BI_Logo.svg/250px-New_Power_BI_Logo.svg.png" alt="Power BI" width="22" /> Power BI Report**
- Download `nykaa_analysis.pbix` (**v1.0.0**) from the [Releases page](https://github.com/Abhishek88788/nykaa-analysis/releases/tag/v1.0.0)
- Open it in **Microsoft Power BI Desktop**

---

## 📦 Dataset

- Get the 4 CSVs straight from the [`./dataset`](./dataset) folder in this repo
- Or download them from [Kaggle](https://www.kaggle.com/datasets/memesu/naykaa-dataset-dumy)

| File | Rows | Contents |
|---|---|---|
| `Customers.csv` | 2,000 | Channel, offer, city tier, age group, first-order date |
| `Orders.csv` | 3,028 | Order lines with discount % and order type |
| `Products.csv` | 29 | Brand, category, MRP |
| `Channels.csv` | 4 | Spend per channel |

---

## 🗂️ Repo Structure

```
nykaa-analysis/
├── assets/          # logo and screenshots
├── dataset/         # 4 CSV files
├── powerbi/         # Power BI project source
└── web-dashboard/   # HTML web dashboard
```

---

## ⚠️ Disclaimer

This is an independent portfolio project using **simulated data**. It is not real Nykaa data and is not affiliated with, or endorsed by, Nykaa. Brand and product names are used only for realism.

<div align="center">

<a href="https://github.com/Abhishek88788">
  <img src="https://img.shields.io/badge/Built_by-Abhishek-181717?style=for-the-badge&logo=github&logoColor=white" alt="Built by Abhishek Nishad on GitHub" />
</a>

<br/><br/>

### ⭐ Found this useful? Give it a star!
<sub>It takes one click and helps others discover the project.</sub>

<br/>

<a href="https://github.com/Abhishek88788/nykaa-analysis">
  <img src="https://img.shields.io/github/stars/Abhishek88788/nykaa-analysis?style=social" alt="GitHub stars" />
</a>

<br/>

<sub>Licensed under MIT</sub>

</div>
