<div dir="rtl">

# Ollama Orchestrix

[![CI](https://github.com/Alqudimi/Ollama-Orchestrix/actions/workflows/ci.yml/badge.svg)](https://github.com/Alqudimi/Ollama-Orchestrix/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/Alqudimi/Ollama-Orchestrix/blob/main/LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/Alqudimi/Ollama-Orchestrix?style=social)](https://github.com/Alqudimi/Ollama-Orchestrix/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/Alqudimi/Ollama-Orchestrix)](https://github.com/Alqudimi/Ollama-Orchestrix/issues)

**منصة احترافية لتنظيم والتحكم الكامل بأنظمة Ollama**

A professional platform for organizing and fully controlling Ollama systems

> بناء وصيانة [Abdulaziz Mohammed Alqudimi](https://github.com/Alqudimi) — Alqudimi Technology · abodx1234freey@gmail.com

---

## جدول المحتويات

- [نظرة عامة](#نظرة-عامة)
- [الميزات الرئيسية](#الميزات-الرئيسية)
- [كيف يعمل](#كيف-يعمل)
- [البدء السريع](#البدء-السريع)
  - [المتطلبات](#المتطلبات)
  - [التثبيت](#التثبيت)
  - [الاستخدام](#الاستخدام)
- [بنية المشروع](#بنية-المشروع)
- [التوثيق](#التوثيق)
- [المساهمة](#المساهمة)
- [الأمان](#الأمان)
- [الترخيص](#الترخيص)
- [الدعم](#الدعم)

## نظرة عامة

A full-stack platform for organizing and fully controlling Ollama systems: model inventory, lifecycle control, and monitoring over a Python management layer with a modern web UI.

**Ollama Orchestrix** أحد مشاريع مجموعة [Alqudimi](https://github.com/Alqudimi?tab=repositories) — ذكاء اصطناعي، معالجة لغة عربية، أدوات مطورين، وهندسة قائمة على الأدلة. هذا المستودع يخدم مجال **agent-infra** وهو من نوع **webapp**.

**التقنيات المستخدمة:** Python · Ollama · JavaScript

## الميزات الرئيسية

- تنظيم كامل لأنظمة Ollama: النماذج والتشغيلات والإعدادات في مكان واحد
- تحكم بدورة الحياة: سحب وتشغيل وإيقاف وحذف النماذج من لوحة واحدة
- طبقة إدارة بايثون فوق واجهة Ollama
- واجهة ويب حديثة للمراقبة والتحكم

## كيف يعمل

The management layer wraps Ollama endpoints with inventory and lifecycle operations; the web UI exposes them with live status. Works against local or remote Ollama hosts.

## البدء السريع

### المتطلبات

- طرفية لينكس/ماك (bash)
- أدوات coreutils الأساسية

### التثبيت

```bash
pip install -r requirements.txt
npm install  # if using the bundled frontend
```

### الاستخدام

```bash
python app.py
```

## بنية المشروع

| المسار | الغرض |
|---|---|
| `frontend/ or client/` | Web dashboard |
| `backend/ or server/` | Management API over Ollama |
| `docs/` | Documentation |

## التوثيق

| المستند | اللغة | الغرض |
|---|---|---|
| [README_AR.md](README_AR.md) | العربية | هذا الملف — الدليل العربي الشامل |
| [README.md](README.md) | English | Project overview in English |
| [docs/GUIDE_AR.md](docs/GUIDE_AR.md) | العربية | الدليل الكامل خطوة بخطوة |
| [docs/GUIDE.md](docs/GUIDE.md) | English | Complete step-by-step guide |
| [docs/FAQ.md](docs/FAQ.md) | عربي + English | الأسئلة الشائعة |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | عربي + English | حل المشاكل الشائعة |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | English | تصميم النظام |
| [docs/SETUP.md](docs/SETUP.md) | English | التهيئة التفصيلية |
| [CONTRIBUTING.md](CONTRIBUTING.md) | English | دليل المساهمة |
| [SECURITY.md](SECURITY.md) | English | سياسة الأمان |

## المساهمة

المساهمات مرحب بها! اقرأ [CONTRIBUTING.md](CONTRIBUTING.md) لمعرفة سير العمل والمعايير. نُقدّر بشكل خاص مساهمات التوثيق بالعربية والإنجليزية معاً.

1. اعمل Fork للمستودع
2. أنشئ فرعاً (`git checkout -b feature/amazing`)
3. ارفع تغييراتك (`git commit -m "إضافة: ميزة رائعة"`)
4. ادفع الفرع (`git push origin feature/amazing`)
5. افتح Pull Request

## الأمان

وجدت مشكلة أمنية؟ اقرأ [SECURITY.md](SECURITY.md) — أبلغ عنها بشكل خاص فقط، وليس عبر المشاكل العامة.

## الترخيص

مرخص بموجب **رخصة MIT** — راجع [LICENSE](LICENSE) للنص الكامل.

```
MIT License — Copyright (c) 2026 Abdulaziz Mohammed Alqudimi
```

## الدعم

- 📖 راجع [التوثيق](#التوثيق) و[الأسئلة الشائعة](docs/FAQ.md) أولاً
- 🐛 [افتح مشكلة](../../issues/new/choose) للأخطاء أو طلبات الميزات
- 📧 راسل المشرف: abodx1234freey@gmail.com
- ⭐ امنح المستودع نجمة إذا ساعدك

---

**[⬆ العودة للأعلى](#readme)**

صُنع بـ ❤️ بواسطة [Abdulaziz Mohammed Alqudimi](https://github.com/Alqudimi) · [Alqudimi Technology](https://github.com/Alqudimi)

</div>
