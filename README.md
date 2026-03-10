<div align="center">

# ⚡ M4DI NEWS REAPER PRO V2.6 ⚡

[![MQL5](https://img.shields.io/badge/MQL5-MetaTrader%205-blue?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgo=)](https://www.mql5.com)
[![Version](https://img.shields.io/badge/Version-2.6-gold?style=for-the-badge)](https://github.com/RizkyEvory)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![Author](https://img.shields.io/badge/Author-M4DI~UciH4-red?style=for-the-badge)](https://github.com/RizkyEvory)

**Ultimate Automated News Trading System for MetaTrader 5**

*Smart Pending Orders • ATR Dynamic Distance • Advanced Risk Management*

---

![Image](https://github.com/user-attachments/assets/c28ea1f8-d4be-45a2-969b-c2cfa048d769)
![M4DI News Reaper PRO Banner](https://via.placeholder.com/900x200/0a0f1f/FFD700?text=⚡+M4DI+NEWS+REAPER+PRO+V2.6+⚡)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [How It Works](#-how-it-works)
- [Installation](#-installation)
- [Configuration Guide](#-configuration-guide)
  - [News Settings](#-news-settings)
  - [Order Distance](#-order-distance)
  - [Risk Management](#-risk-management)
  - [Stop Loss & Take Profit](#-stop-loss--take-profit)
  - [Breakeven & Trailing](#-breakeven--trailing)
  - [Session Filter](#-session-filter)
  - [Indicators](#-indicators)
  - [Alerts & Notifications](#-alerts--notifications)
  - [Display Settings](#-display-settings)
  - [EA Settings](#-ea-settings)
- [Dashboard Guide](#-dashboard-guide)
- [Trading Logic](#-trading-logic)
- [Risk Warning](#-risk-warning)
- [Changelog](#-changelog)
- [Author](#-author)

---

## 🌟 Overview

**M4DI News Reaper PRO** adalah Expert Advisor (EA) MetaTrader 5 yang dirancang khusus untuk **automated news trading**. EA ini memanfaatkan kalender ekonomi bawaan MT5 untuk mendeteksi event berita berdampak tinggi, lalu secara otomatis menempatkan pending orders (Buy Stop & Sell Stop) di kedua sisi harga — menangkap volatilitas besar yang sering terjadi saat rilis data fundamental.

> 💡 **Strategi Utama:** Straddle pending orders menjelang rilis berita ekonomi berdampak tinggi (NFP, FOMC, CPI, dll.) dengan jarak dinamis berbasis ATR.

### Mengapa M4DI News Reaper PRO?

| Fitur | Keterangan |
|-------|-----------|
| 📰 **News-Driven** | Terintegrasi langsung dengan kalender MT5 |
| 📊 **ATR Dynamic** | Jarak order menyesuaikan kondisi pasar |
| 🛡️ **Multi-layer Protection** | Drawdown, Daily Loss, Max Positions |
| 🎨 **Live Dashboard** | Panel interaktif real-time di chart |
| 🔔 **Multi-channel Alerts** | Alert, Push, Email, Sound |
| 🤖 **Full Automation** | Zero manual intervention diperlukan |

---

## ✨ Key Features

### 🗞️ Smart News Detection
- Menggunakan **MQL5 Calendar API** bawaan MT5 (tidak perlu plugin tambahan)
- Filter berdasarkan **currency pair**, **keyword berita**, dan **tingkat impact**
- Mendukung semua mata uang utama: USD, EUR, GBP, JPY, AUD, CAD, CHF, NZD + XAU (Gold)
- Keyword default: `NFP, FOMC, CPI, GDP, Interest Rate, Employment, Retail, PMI, PPI, Unemployment`

### 📐 ATR-Based Dynamic Distance
- Jarak penempatan pending order dihitung secara dinamis berdasarkan **ATR (Average True Range)**
- Mencegah entry terlalu dekat/jauh dari harga saat ini
- Batas minimum dan maksimum yang dapat dikonfigurasi

### 💰 Advanced Risk Management
- **Lot sizing berbasis % risiko** dari balance/equity
- **Max Drawdown Protection** — EA berhenti trading jika drawdown melebihi batas
- **Daily Loss Limit** — Proteksi loss harian
- **Daily Profit Target** — Kunci profit harian otomatis
- **Max Trades per Day** — Kontrol frekuensi trading
- **Spread Filter** — Hindari entry saat spread tinggi

### 🎯 Smart Stop Loss & Take Profit
- **SL/TP berbasis ATR** (dinamis mengikuti volatilitas)
- **SL/TP Fixed Points** sebagai alternatif
- Multiplier yang dapat dikustomisasi untuk masing-masing

### 🔄 Breakeven & Trailing Stop
- **Auto Breakeven** — Geser SL ke entry saat profit mencapai trigger
- **ATR Trailing Stop** — Trailing dinamis berbasis ATR
- **Fixed Trailing Stop** — Trailing dengan poin tetap
- Configurable trigger, distance, dan step

### 📊 Live Dashboard Panel
- Panel interaktif dengan **countdown timer** menuju event berikutnya
- Progress bar real-time
- Statistik trading (Win Rate, Profit Factor, Net Profit)
- Status indikator (Spread, ATR, Session, Auto, Trading)
- **Tombol kontrol manual** lengkap

### 🔔 Multi-Channel Notifications
- Alert popup di terminal
- Push notification ke mobile app
- Email notification
- Sound alert

---

## ⚙️ How It Works

```
┌─────────────────────────────────────────────────────────────┐
│                    ALUR KERJA EA                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. MT5 Calendar API ──→ Scan event berita (setiap 1 menit) │
│                                                             │
│  2. Filter Event ──→ Impact Level ≥ 3 (High Impact)         │
│                   ──→ Currency match dengan pair aktif      │
│                   ──→ Keyword match (opsional)              │
│                                                             │
│  3. T-minus [InpNewsMinutesBefore] menit sebelum berita:    │
│     ├── Hitung ATR distance                                 │
│     ├── Place BUY STOP  @ Ask + Distance                   │
│     └── Place SELL STOP @ Bid - Distance                   │
│                                                             │
│  4. Saat salah satu order ter-fill:                         │
│     └── Cancel order sisi berlawanan (OCO logic)           │
│                                                             │
│  5. Position Management:                                    │
│     ├── Auto Breakeven (jika diaktifkan)                   │
│     ├── Trailing Stop (ATR atau Fixed)                     │
│     └── Auto close saat Max Trade Minutes tercapai         │
│                                                             │
│  6. Proteksi Equity:                                        │
│     ├── Max Drawdown → Hentikan trading                    │
│     ├── Daily Loss → Hentikan trading hari ini             │
│     └── Daily Profit → Kunci profit, hentikan trading      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📥 Installation

### Persyaratan
- **MetaTrader 5** (build terbaru direkomendasikan)
- **Koneksi internet** aktif (untuk kalender ekonomi)
- **Allow Algo Trading** diaktifkan di terminal

### Langkah Instalasi

1. **Download file EA**
   ```
   M4DI_News_Reaper_PRO.mq5
   ```

2. **Copy ke folder MQL5**
   - Buka MT5 → `File` → `Open Data Folder`
   - Navigate ke: `MQL5\Experts\`
   - Paste file `.mq5` ke folder tersebut

3. **Compile EA**
   - Buka **MetaEditor** (tekan `F4` di MT5)
   - Buka file `M4DI_News_Reaper_PRO.mq5`
   - Klik **Compile** (`F7`) — pastikan 0 errors

4. **Pasang ke Chart**
   - Buka chart pair yang ingin di-trade
   - Di Navigator panel → `Expert Advisors` → drag & drop ke chart
   - Atau double-click nama EA

5. **Konfigurasi & Aktifkan**
   - Sesuaikan parameter di tab **Inputs**
   - Centang **"Allow Algo Trading"**
   - Klik **OK**
   - Pastikan tombol **AutoTrading** di toolbar aktif (warna hijau)

> ⚠️ **Penting:** Pastikan MT5 terhubung ke internet dan tidak dalam mode offline agar kalender ekonomi berfungsi.

---

## ⚙️ Configuration Guide

### 📰 News Settings

| Parameter | Default | Keterangan |
|-----------|---------|-----------|
| `InpUseNewsFilter` | `true` | Aktifkan filter berita. Jika `false`, EA tidak akan trade |
| `InpNewsImpact` | `3` | Minimum level impact: 1=Low, 2=Medium, 3=High |
| `InpNewsKeywords` | `NFP,FOMC,...` | Filter keyword berita (kosongkan untuk semua berita) |
| `InpNewsMinutesBefore` | `2` | Menit sebelum berita untuk menempatkan pending orders |
| `InpNewsExpiryMinutes` | `30` | Berapa menit pending order akan expire setelah berita |
| `InpTradeBothSides` | `true` | Pasang Buy Stop DAN Sell Stop (straddle) |
| `InpNewsCurrencies` | `USD,EUR,...` | Filter mata uang berita yang di-trade |
| `InpTradeHighImpactOnly` | `true` | Hanya trade berita high impact (merah) |

---

### 📏 Order Distance

| Parameter | Default | Keterangan |
|-----------|---------|-----------|
| `InpBaseDistance` | `50` | Jarak dasar pending order dari harga (dalam points) |
| `InpUseDynamicDistance` | `true` | Gunakan jarak dinamis berbasis ATR |
| `InpDistanceATRMult` | `0.5` | Multiplier ATR untuk hitung jarak dinamis |
| `InpMinDistance` | `30` | Jarak minimum (points) |
| `InpMaxDistance` | `200` | Jarak maksimum (points) |

> 💡 **Tips:** Untuk pair volatile seperti XAUUSD saat NFP, naikkan `InpMaxDistance` ke 300-500.

---

### 💰 Risk Management

| Parameter | Default | Keterangan |
|-----------|---------|-----------|
| `InpRiskPercent` | `1.0` | % risiko per trade dari balance |
| `InpMaxSpread` | `50` | Spread maksimum yang diizinkan (points) |
| `InpMaxSlippage` | `10` | Slippage maksimum (points) |
| `InpMaxDrawdownPercent` | `15.0` | Batas maksimum drawdown (%) |
| `InpMaxDailyLossPercent` | `5.0` | Batas loss harian (%) |
| `InpMaxDailyProfitPercent` | `10.0` | Target profit harian — trading berhenti bila tercapai (%) |
| `InpMaxTradesPerDay` | `5` | Maksimum trade per hari |
| `InpMaxOpenPositions` | `3` | Maksimum posisi terbuka bersamaan |
| `InpUseFixedLots` | `false` | Gunakan lot tetap (disable auto lot sizing) |
| `InpFixedLots` | `0.01` | Ukuran lot tetap (aktif jika `InpUseFixedLots = true`) |
| `InpMaxLots` | `10.0` | Batas maksimum lot per trade |

---

### 🎯 Stop Loss & Take Profit

| Parameter | Default | Keterangan |
|-----------|---------|-----------|
| `InpUseATR_SL` | `true` | Gunakan ATR untuk hitung Stop Loss |
| `InpSL_ATR_Multiplier` | `2.0` | SL = ATR × multiplier ini |
| `InpSL_FixedPoints` | `100` | SL dalam points (aktif jika ATR_SL = false) |
| `InpUseATR_TP` | `true` | Gunakan ATR untuk hitung Take Profit |
| `InpTP_ATR_Multiplier` | `3.0` | TP = ATR × multiplier ini |
| `InpTP_FixedPoints` | `200` | TP dalam points (aktif jika ATR_TP = false) |

> 💡 **Rekomendasi:** Pertahankan rasio TP:SL minimal 1.5:1 (default sudah 3:2 = 1.5:1)

---

### 🔄 Breakeven & Trailing

| Parameter | Default | Keterangan |
|-----------|---------|-----------|
| `InpUseBreakeven` | `true` | Aktifkan auto breakeven |
| `InpBE_TriggerPoints` | `50` | Profit (points) untuk trigger breakeven |
| `InpBE_OffsetPoints` | `10` | Offset dari entry untuk SL breakeven |
| `InpUseTrailing` | `true` | Aktifkan trailing stop |
| `InpUseATRTrailing` | `true` | Gunakan ATR untuk trailing (lebih adaptif) |
| `InpTrailATRMult` | `0.8` | ATR multiplier untuk trailing distance |
| `InpTrailStartPoints` | `80` | Profit (points) sebelum trailing mulai aktif |
| `InpTrailDistancePoints` | `30` | Jarak trailing stop (fixed, jika non-ATR) |
| `InpTrailStepPoints` | `10` | Minimum pergerakan sebelum trailing diupdate |
| `InpMaxTradeMinutes` | `120` | Maksimum durasi trade (menit) — auto close setelahnya |

---

### ⏰ Session Filter

| Parameter | Default | Keterangan |
|-----------|---------|-----------|
| `InpUseSessionFilter` | `false` | Aktifkan filter sesi trading |
| `InpSession1Start/End` | `08:00-12:00` | Sesi 1 (London Open) |
| `InpSession2Start/End` | `13:00-17:00` | Sesi 2 (New York Open) |
| `InpSession3Start/End` | `19:00-23:00` | Sesi 3 (Asia/Pacific) |
| `InpAvoidFriday` | `true` | Hindari trading di hari Jumat setelah jam tertentu |
| `InpFridayStopHour` | `20` | Jam berhenti trading di hari Jumat (server time) |

> 💡 **Catatan:** Session filter opsional. Karena EA berbasis berita, event akan tetap di-trade selama newsnya masuk filter currency/impact.

---

### 📊 Indicators

| Parameter | Default | Keterangan |
|-----------|---------|-----------|
| `InpATRPeriod` | `14` | Period ATR (standar industri) |
| `InpATRTimeframe` | `H1` | Timeframe ATR (H1 direkomendasikan) |
| `InpMinATRPoints` | `30` | ATR minimum untuk mengizinkan trade |
| `InpMaxATRPoints` | `500` | ATR maksimum (hindari pasar terlalu volatile) |

---

### 🔔 Alerts & Notifications

| Parameter | Default | Keterangan |
|-----------|---------|-----------|
| `InpUseAlerts` | `true` | Master switch semua alert |
| `InpAlertOnNews` | `true` | Alert saat berita terdeteksi |
| `InpAlertOnOrderPlace` | `true` | Alert saat pending order dipasang |
| `InpAlertOnOrderFill` | `true` | Alert saat order ter-fill |
| `InpAlertOnSLTP` | `true` | Alert saat SL/TP tercapai |
| `InpPushNotification` | `false` | Kirim push ke MT5 mobile app |
| `InpEmailNotification` | `false` | Kirim email (perlu konfigurasi email di MT5) |
| `InpPlaySound` | `true` | Putar suara saat alert |

---

### 🎨 Display Settings

| Parameter | Default | Keterangan |
|-----------|---------|-----------|
| `InpShowPanel` | `true` | Tampilkan dashboard panel |
| `InpPanelX` | `10` | Posisi horizontal panel (pixels dari kiri) |
| `InpPanelY` | `30` | Posisi vertikal panel (pixels dari atas) |
| `InpPanelWidth` | `420` | Lebar panel (pixels) |
| `InpColorBg` | Dark Navy | Warna background panel |
| `InpColorBorder` | Dark Red | Warna border panel |
| `InpColorGold` | Gold | Warna teks highlight |
| `InpColorProfit` | Green | Warna teks profit |
| `InpColorLoss` | Crimson | Warna teks loss |

---

### 🔧 EA Settings

| Parameter | Default | Keterangan |
|-----------|---------|-----------|
| `InpMagicNumber` | `20250310` | Magic number unik EA (jangan sama dengan EA lain) |
| `InpTradeComment` | `M4DI-News` | Komentar pada setiap order/posisi |
| `InpDebugMode` | `false` | Aktifkan logging detail di Experts tab |

---

## 📊 Dashboard Guide

Dashboard EA menampilkan informasi real-time dalam satu panel terintegrasi:

```
╔══════════════════════════════════════════════╗
║  ⚡ M4DI NEWS REAPER PRO V2.6               ║
╠══════════════════════════════════════════════╣
║  NEXT EVENT  │ CPI USD - 21:30              ║
║  COUNTDOWN   │ 00:04:32  [████████░░] 80%   ║
║  IMPACT      │ 🔴 HIGH                      ║
╠══════════════════════════════════════════════╣
║  POSITIONS   │ Open: 0  │ Pending: 2        ║
║  FLOATING P/L│ $0.00    │ Daily: +$23.50    ║
║  EQUITY      │ $1,023.50│ Drawdown: 0.20%   ║
║  TRADES      │ 2/5 today│ Lots: 0.02        ║
╠══════════════════════════════════════════════╣
║  STATISTICS                                  ║
║  Total: 45  │ Win: 28  │ Loss: 17           ║
║  Win Rate: 62.2%  │ PF: 1.84               ║
║  Net Profit: +$156.40                        ║
╠══════════════════════════════════════════════╣
║  STATUS                                      ║
║  ● Spread: OK   ● ATR: OK   ● Session: ON   ║
║  ● Auto: ON     ● Trading: ON  ● Friday: OK  ║
╠══════════════════════════════════════════════╣
║  [BUY MKT] [SELL MKT] [BUY STOP] [SELL STOP]║
║  [CLOSE ALL] [CANCEL PEND] [SET BE]          ║
║  [CLOSE BUY] [CLOSE SELL]                   ║
║  [CLOSE PROFIT] [CLOSE LOSS]                ║
║  [AUTO: ON] [TRADE: ON] [REFRESH] [RESET]   ║
╚══════════════════════════════════════════════╝
```

### Tombol Kontrol Manual

| Tombol | Fungsi |
|--------|--------|
| `BUY MKT` | Buka posisi Buy Market sekarang |
| `SELL MKT` | Buka posisi Sell Market sekarang |
| `BUY STOP` | Pasang Buy Stop manual |
| `SELL STOP` | Pasang Sell Stop manual |
| `CLOSE ALL` | Tutup semua posisi + cancel semua pending |
| `CANCEL PEND` | Cancel semua pending orders |
| `CLOSE BUY` | Tutup semua posisi BUY |
| `CLOSE SELL` | Tutup semua posisi SELL |
| `CLOSE PROFIT` | Tutup semua posisi yang profit |
| `CLOSE LOSS` | Tutup semua posisi yang loss |
| `SET BE` | Set breakeven pada semua posisi |
| `AUTO: ON/OFF` | Toggle auto trading on/off |
| `TRADE: ON/OFF` | Toggle trading enable/disable |
| `REFRESH` | Refresh data kalender + market |
| `RESET STATS` | Reset statistik trading |

---

## 🧠 Trading Logic

### Kondisi Entry (semua harus terpenuhi)
- ✅ Auto Trading aktif
- ✅ Event berita ditemukan sesuai filter
- ✅ Waktu = T-`InpNewsMinutesBefore` menit sebelum event
- ✅ Spread ≤ `InpMaxSpread`
- ✅ ATR dalam range `InpMinATRPoints` - `InpMaxATRPoints`
- ✅ Jumlah posisi terbuka < `InpMaxOpenPositions`
- ✅ Jumlah trade hari ini < `InpMaxTradesPerDay`
- ✅ Daily loss belum melebihi limit
- ✅ Drawdown belum melebihi limit
- ✅ Session valid (jika session filter aktif)

### Perhitungan Distance
```
Jika InpUseDynamicDistance = true:
    distance = ATR × InpDistanceATRMult
    distance = max(InpMinDistance, min(distance, InpMaxDistance))
Lainnya:
    distance = InpBaseDistance
```

### OCO Logic (One Cancels Other)
Saat salah satu dari Buy Stop atau Sell Stop ter-fill, EA secara otomatis mengcancel order sisi sebaliknya melalui `OnTradeTransaction` event.

### Equity Protection
```
Drawdown%  = (HighestEquity - CurrentEquity) / HighestEquity × 100

STOP trading jika:
├── Drawdown% > InpMaxDrawdownPercent
├── DailyLoss% > InpMaxDailyLossPercent  
└── DailyProfit% > InpMaxDailyProfitPercent
```

---

## ⚠️ Risk Warning

> **PERINGATAN RISIKO TRADING FOREX**

Trading valuta asing (Forex) dan instrumen derivatif mengandung **risiko kerugian yang signifikan** dan tidak cocok untuk semua investor. Harap pertimbangkan hal berikut:

- 📌 **High Risk:** Leverage tinggi dapat memperbesar kerugian maupun keuntungan
- 📌 **No Guarantee:** Past performance tidak menjamin hasil di masa depan  
- 📌 **News Trading Risk:** Volatilitas ekstrem saat rilis berita dapat menyebabkan slippage besar
- 📌 **Test First:** Selalu uji di **Demo Account** sebelum live trading
- 📌 **Risk Only What You Can Afford to Lose**

**Gunakan fitur risk management bawaan EA:**
- Set `InpRiskPercent` ke nilai konservatif (0.5% - 2%)
- Aktifkan `InpMaxDrawdownPercent` dan `InpMaxDailyLossPercent`
- Mulai dengan lot kecil dan pantau performanya

---

## 📝 Changelog

### v2.6 (Current)
- ✨ ATR-based dynamic trailing stop
- ✨ Daily profit target (auto stop trading saat target tercapai)
- ✨ Improved OCO logic via `OnTradeTransaction`
- ✨ Minimize/expand panel toggle
- 🔧 Better spread validation
- 🐛 Fix breakeven duplicate processing

### v2.5
- ✨ Multi-session filter
- ✨ Friday restriction
- ✨ Push & Email notifications
- 🔧 Improved lot calculation

### v2.0
- ✨ Full dashboard panel redesign
- ✨ Statistics tracking (Win Rate, Profit Factor)
- ✨ Manual trading buttons
- ✨ Equity protection system

---

## 👨‍💻 Author

<div align="center">

**M4DI~UciH4**

[![GitHub](https://img.shields.io/badge/GitHub-RizkyEvory-black?style=for-the-badge&logo=github)](https://github.com/RizkyEvory)

*"Trade smarter, not harder."*

</div>

---

## 📄 License

```
MIT License

Copyright (c) 2026 M4DI~UciH4

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
```

---

<div align="center">

⭐ **Jika EA ini bermanfaat, jangan lupa beri star di repository ini!** ⭐

Made with ❤️ by **M4DI~UciH4**

</div>
