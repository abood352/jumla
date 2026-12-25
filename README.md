<div align="center">

# جملة · Jumla

**Grocery wholesale app: carton pricing, supplier minimums and credit limit**

[![Live demo](https://img.shields.io/badge/Live%20demo-Open-1f4d3a?style=for-the-badge)](https://abdulhadi.review/#demo/jumla) [![Portfolio](https://img.shields.io/badge/Portfolio-abdulhadi.review-b9a779?style=for-the-badge)](https://abdulhadi.review)

`React 19` · `TypeScript` · `Vite` · `CSS Modules` · `SVG`

<img src="docs/cover.webp" alt="Jumla screenshot" width="900" />

</div>

---

<div dir="rtl" align="right">

## عن المشروع

**طلبات الجملة للبقالات** · 2026

نموذج تطبيق لصاحب البقالة: يختار المورد، ويزيد الكراتين فيرى سعر الكرتون ينزل مع الكمية، ويتابع الحد الأدنى لكل مورد، ثم يحدد موعد التوصيل ويتابع فواتيره الآجلة.

**المشكلة:** يطلب صاحب البقالة بضاعته بالاتصال والرسائل، فلا يعرف متى ينزل السعر، ولا كم بقي للحد الأدنى، ولا ما يستحق عليه من فواتير.

**الحل:** أسعار الكمية ظاهرة بجانب عداد الكراتين، وشريط تقدم لكل مورد، ورصيد ائتماني وفواتير بحالة واضحة، وإعادة طلب من أي فاتورة سابقة.

### أبرز المزايا

- عداد كراتين يبرز شريحة السعر الحالية حسب الكمية
- حد أدنى لكل مورد مع شريط تقدم يمنع إرسال الطلب قبل اكتماله
- حد ائتماني وفواتير مستحقة ومتأخرة مع سداد تجريبي يعيد الرصيد وكشف حساب CSV
- إعادة طلب كميات فاتورة سابقة بأسعار اليوم ونسخ الطلب للواتساب
- اختيار يوم التوصيل وفترة الاستلام وطريقة الدفع مع تحقق من المدخلات

</div>

---

## Run locally

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # type-check and build to dist/
```

An interactive prototype from my portfolio. Demo data is generated in the browser and saved to localStorage only.


---

Designed and built by **Abdulhadi Almohammad** ([@abood352](https://github.com/abood352)) · [abdulhadi.review](https://abdulhadi.review)
