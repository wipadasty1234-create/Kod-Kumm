# โค ตะ ระ คุ้ม · Kod-Kumm

> **"ซื้อแบบไหนคุ้มกว่ากัน?"** — เครื่องมือเปรียบเทียบความคุ้มค่าสินค้า พร้อมสร้างภาพสำหรับโพสต์ Facebook

---

## 🚀 Features

| ฟีเจอร์ | รายละเอียด |
|---|---|
| 📊 คำนวณอัตโนมัติ | ราคาต่อหน่วย, ส่วนต่าง, เปอร์เซ็นต์ความคุ้ม |
| 🪝 Hook Generator | สร้าง Hook 20 แบบ พร้อมคัดลอก 1 คลิก |
| ✍️ Caption Generator | 3 สไตล์ (คุ้มค่า / ประหยัดเงิน / โปรแรง) พร้อม Hashtag |
| 🎨 Image Generator | 5 Template, ขนาด 1080×1350 px |
| 📥 Export JPG | บันทึกภาพพร้อมโพสต์ |
| 📱 Mobile-first | ใช้งานได้ดีบนมือถือ |

---

## 📁 Folder Structure

```
kod-kumm/
├── index.html        # Single-file app (HTML + CSS + JS)
└── README.md         # Documentation
```

---

## 🎨 Templates

| # | ชื่อ | สไตล์ |
|---|---|---|
| 1 | สายมินิมอล | Indigo dark, gold accent |
| 2 | สายโปรแรง | Coral red, high contrast |
| 3 | สายเปรียบเทียบ | Gold/amber, dark text |
| 4 | 8-bit การ์ตูน | Black bg, neon green pixel |
| 5 | สาย Affiliate | Purple gradient |

---

## 🛠️ Component Structure (within index.html)

```
App
├── Header
│   └── LogoBadge + Title + CategoryChips
├── ProductInfoCard
│   ├── ProductNameInput
│   ├── CategorySelect
│   └── AffiliateLinkInput
├── ComparisonCard
│   ├── OptionPanel (A)
│   │   ├── ImageUpload
│   │   ├── PackNameInput
│   │   ├── QtyInput + UnitSelect
│   │   └── PriceInput
│   └── OptionPanel (B) [same structure]
├── ResultSection (shown after calculate)
│   ├── WinnerBadge
│   ├── CompareBoxes (A vs B)
│   ├── SavingsProgressBar
│   ├── StatsGrid (4 metrics)
│   ├── HooksCard (20 hooks, click to copy)
│   ├── CaptionCard (3 tabs + copy)
│   └── ImageGeneratorCard
│       ├── TemplatePicker (5 thumbs)
│       ├── Canvas (1080×1350)
│       └── ExportJPGButton
└── Toast (feedback notifications)
```

---

## ⚙️ Calculation Logic

```
Price Per Unit (A) = Price_A / Qty_A
Price Per Unit (B) = Price_B / Qty_B

Winner = lower Price Per Unit

Pct Difference = (loser_ppu - winner_ppu) / loser_ppu × 100
Abs Difference = loser_ppu - winner_ppu
Savings (approx) = Abs Difference × max(Qty_A, Qty_B)
Save per 100 units = Abs Difference × 100
Save per 1000 units = Abs Difference × 1000
```

---

## 🌐 Deploy to GitHub Pages

1. สร้าง repo ใหม่บน GitHub
2. อัปโหลดไฟล์ `index.html` เข้า repo
3. ไปที่ **Settings → Pages → Source: main branch / root**
4. เข้าใช้งานได้ทันทีที่ `https://username.github.io/repo-name`

---

## 📱 Browser Support

- Chrome / Edge 90+
- Safari iOS 14+
- Firefox 88+

---

## 📊 Target Audience

- Shopee Affiliate Creators
- TikTok Affiliate Creators  
- Facebook Page Owners
- Content Creators
- Price Comparison Enthusiasts

---

## 🎯 Tech Stack

- **Pure HTML/CSS/JS** — ไม่มี dependencies
- **Canvas API** — สร้างภาพ
- **Google Fonts** — Kanit + Sarabun (Thai-friendly)
- **FileReader API** — อัปโหลดรูปสินค้า
- **Clipboard API** — คัดลอก Hook/Caption

---

*Kod-Kumm © 2025 · เปรียบเทียบก่อน ซื้อทีหลัง*
