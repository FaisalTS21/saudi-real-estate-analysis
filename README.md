# 🏠 تحليل سوق العقارات في المملكة العربية السعودية
# Saudi Arabia Real Estate Market Analysis (2020 vs 2025)

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Pandas](https://img.shields.io/badge/Pandas-2.2-green)
![SQL](https://img.shields.io/badge/SQL-SQLite-orange)
![Transactions](https://img.shields.io/badge/Transactions-477%2C805-purple)
![License](https://img.shields.io/badge/License-MIT-red)

> **🔗 [View the Interactive Dashboard — عرض الداشبورد التفاعلي](https://FaisalTS21.github.io/saudi-real-estate-analysis/)**

---

## 🇸🇦 بالعربية

### نبذة عن المشروع
تحليل شامل لـ **477,805 صفقة عقارية حقيقية** في المملكة العربية السعودية، مقارنة بين عامي **2020** و **2025**، باستخدام بيانات رسمية من البوابة الوطنية للبيانات المفتوحة (وزارة العدل).

### أبرز النتائج

| المؤشر | 2020 | 2025 | التغيير (خلال 5 سنوات) |
|--------|------|------|------------------------|
| عدد الصفقات | 276,567 | 201,238 | **−27.2%** |
| وسيط السعر | 230,000 ر.س | 445,625 ر.س | **+93.8%** |
| وسيط سعر المتر | 378 ر.س/م² | 1,048 ر.س/م² | **+177.2%** |
| إجمالي القيمة | 156.7 مليار | 204.2 مليار | **+30.3%** |

### رؤى تحليلية
- وسيط سعر العقار **تضاعف تقريباً** خلال 5 سنوات (+93.8%، أي ~18.8% سنوياً)
- سعر المتر المربع **قفز 177.2%** — من 378 إلى 1,048 ر.س/م²
- عدد الصفقات **انخفض 27.2%** بينما ارتفعت القيمة الإجمالية **30.3%** — مؤشر على ارتفاع الأسعار مع تراجع القدرة الشرائية
- أغلى حي في الرياض من حيث سعر الصفقة: **العليا** (3.5 مليون ريال)
- أغلى حي من حيث سعر المتر: **حطين** (11,397 ر.س/م²)
- **88%** من الصفقات سكنية
- تأثير جائحة كورونا واضح في Q3-2020 (انخفاض الوسيط إلى ~183K)

### الأدوات
Python · Pandas · NumPy · SQL (SQLite) · SciPy · Plotly · Chart.js · Power BI

---

## 🇬🇧 In English

### About
A comprehensive analysis of **477,805 real estate transactions** in Saudi Arabia, comparing **2020 vs 2025**, using official open data from the Ministry of Justice (od.data.gov.sa).

### Key Findings

| Metric | 2020 | 2025 | Change (over 5 years) |
|--------|------|------|------------------------|
| Transactions | 276,567 | 201,238 | **−27.2%** |
| Median price | 230,000 SAR | 445,625 SAR | **+93.8%** |
| Median price/sqm | 378 SAR/m² | 1,048 SAR/m² | **+177.2%** |
| Total value | 156.7B SAR | 204.2B SAR | **+30.3%** |

### Insights
- Median property price **nearly doubled** in 5 years (+93.8%, ~18.8%/year)
- Price per square meter **jumped 177.2%**
- Transaction count **fell 27.2%** while total value **rose 30.3%** — prices climbing as purchasing power declines
- Most expensive Riyadh district by deal price: **Al Olaya** (3.5M SAR)
- Most expensive by price/sqm: **Hittin** (11,397 SAR/m²)
- **88%** of transactions are residential
- COVID-19 impact visible in Q3-2020

### Tools
Python · Pandas · NumPy · SQL (SQLite) · SciPy · Plotly · Chart.js · Power BI

---

## 🧹 منهجية تنظيف البيانات | Data Cleaning Methodology

تم تطبيق خطوات تنظيف صارمة لضمان دقة النتائج، أبرزها **إزالة 562 صفقة شاذة (0.12% من البيانات)**.

A rigorous cleaning pipeline was applied. Most notably, **562 outlier transactions (0.12%) were removed.**

### خطوات التنظيف | Cleaning Steps

1. **تحويل الأنواع | Type conversion** — تحويل السعر والمساحة من نص (مع فواصل) إلى أرقام، والتاريخ إلى `datetime`.
2. **حذف التكرارات | Deduplication** — على أساس الرقم المرجعي الفريد للصفقة.
3. **حذف القيم الصفرية | Zero removal** — إزالة الصفقات بسعر = 0 أو مساحة = 0.
4. **إزالة القيم الشاذة | Outlier removal** — إزالة الصفقات بسعر > 500 مليون ر.س، أو مساحة < 10 م²، أو مساحة > 1,000,000 م².

### ⚠️ لماذا كانت إزالة القيم الشاذة حاسمة؟ | Why outlier removal mattered

احتوت بيانات الربع الثاني 2020 على **10 صفقات بقيمة 118 مليار ريال** — من بينها صفقة واحدة بقيمة **13 مليار ريال** مسجّلة على شقة! هذه الأخطاء كانت تضخّم إجمالي قيمة 2020 بنحو **188 مليار ريال**.

Q2-2020 contained **10 transactions worth 118 billion SAR** — including a single **13 billion SAR** deal recorded on an apartment. These errors inflated the 2020 total value by roughly **188 billion SAR**.

**الأثر | The impact:** قبل التنظيف كان إجمالي القيمة يبدو **منخفضاً بنسبة −36.6%**. بعد إزالة القيم الشاذة، ظهرت الحقيقة: إجمالي القيمة **ارتفع بنسبة +30.3%**.

Before cleaning, total value appeared to **drop −36.6%**. After removing the outliers, the truth emerged: total value **rose +30.3%** — the headline flipped from negative to positive.

> ملاحظة: استُخدم **الوسيط (Median)** بدلاً من المتوسط (Mean) في كل التحليل لمقاومته للقيم المتطرفة. The **median** was used throughout (not the mean) for its resistance to outliers.

---

## 📁 هيكل المشروع | Project Structure

```
saudi-real-estate-analysis/
├── index.html          # الداشبورد التفاعلي | Interactive dashboard
├── analysis.ipynb      # دفتر التحليل الكامل | Full analysis notebook
├── data/
│   └── cleaned/        # البيانات النظيفة | Cleaned dataset
├── README.md
└── requirements.txt
```

## 📥 مصدر البيانات | Data Source

**البوابة الوطنية للبيانات المفتوحة — وزارة العدل** | National Open Data Platform — Ministry of Justice
- [od.data.gov.sa](https://od.data.gov.sa)
- الملفات: الصفقات العقارية 2020 (4 أرباع) + 2025 (4 أرباع) — 8 ملفات CSV

## ▶️ كيفية التشغيل | How to Run

```bash
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```

> حمّل ملفات CSV الثمانية من المصدر وضعها في `data/raw/`، ثم حدّث متغير `PATH` في الـ Notebook.
> Download the 8 CSV files from the source into `data/raw/`, then update the `PATH` variable in the notebook.

## 👤 المحلل | Analyst

**فيصل العليان | Faisal Al-Olayan** — Data Analyst
- GitHub: [@FaisalTS21](https://github.com/FaisalTS21)

---

## 📄 License
MIT License — free to use with attribution.
