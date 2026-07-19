# Rased NDR — راصد

منصة مفتوحة المصدر لتحليل ملفات PCAP واكتشاف السلوك الشبكي المشبوه مع شرح واضح للأدلة.

![Version](https://img.shields.io/badge/version-0.1.0-34d399)
![Python](https://img.shields.io/badge/Python-3.11%2B-22d3ee)
![License](https://img.shields.io/badge/license-MIT-blue)

## نبذة عن المشروع

**Rased NDR** هو مشروع دفاعي لتحليل حركة الشبكة وملفات التقاط الحزم.

يقوم المشروع باستخراج معلومات عن الأجهزة والبروتوكولات والاتصالات، ثم يستخدم قواعد اكتشاف بسيطة لتحديد بعض الأنشطة الشبكية المشبوهة، مع توضيح سبب كل تنبيه ودرجة الثقة الخاصة به.

المشروع مناسب للطلاب والمهتمين بمجالات:

- أمن الشبكات
- تحليل الحزم
- Network Detection and Response
- Blue Team
- تحليل ملفات PCAP
- التحقيق في الحوادث الشبكية

## المميزات الحالية

- واجهة عربية متجاوبة.
- رفع وتحليل ملفات `.pcap` و`.pcapng` و`.cap`.
- إحصاءات الحزم والأجهزة والبروتوكولات.
- عرض أكثر الأجهزة نشاطًا.
- عرض أكثر الاتصالات الشبكية نشاطًا.
- اكتشاف فحص المنافذ المحتمل.
- اكتشاف الارتفاع غير المعتاد في استعلامات DNS.
- شرح سبب كل تنبيه باللغة العربية.
- عرض المصدر والوجهة ودرجة الثقة.
- رسم حركة الحزم عبر الزمن.
- عرض تجريبي يعمل بدون ملف PCAP.
- API مبني باستخدام FastAPI.
- دعم التشغيل باستخدام Docker.
- توثيق API تلقائي باستخدام Swagger.

## Screenshots

### Overview

![Rased NDR Overview](docs/screenshots/overview.png)

### Detection Alerts

![Rased NDR Alerts](docs/screenshots/alerts.png)

### Network Traffic

![Rased NDR Traffic](docs/screenshots/traffic.png)

## متطلبات التشغيل

- Python 3.11 أو أحدث
- pip
- متصفح حديث
- Docker اختياري

## تشغيل المشروع على Windows

افتح PowerShell داخل مجلد المشروع ثم أنشئ بيئة افتراضية:

```powershell
py -m venv .venv
```

فعّل البيئة الافتراضية:

```powershell
.\.venv\Scripts\Activate.ps1
```

ثبّت المكتبات المطلوبة:

```powershell
pip install -r requirements.txt
```

شغّل المشروع:

```powershell
uvicorn app.main:app --reload
```

بعد ظهور رسالة تشغيل السيرفر، افتح:

```text
http://127.0.0.1:8000
```

يمكن أيضًا تشغيل المشروع بدون تفعيل البيئة الافتراضية:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

ثم:

```powershell
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload
```

## تشغيل المشروع على Linux أو macOS

أنشئ البيئة الافتراضية:

```bash
python3 -m venv .venv
```

فعّل البيئة:

```bash
source .venv/bin/activate
```

ثبّت المكتبات:

```bash
pip install -r requirements.txt
```

شغّل المشروع:

```bash
uvicorn app.main:app --reload
```

ثم افتح:

```text
http://127.0.0.1:8000
```

## التشغيل باستخدام Docker

لبناء المشروع وتشغيله:

```bash
docker compose up --build
```

ثم افتح:

```text
http://127.0.0.1:8000
```

لإيقاف الحاوية:

```bash
docker compose down
```

## واجهات API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | فتح واجهة المشروع |
| GET | `/api/health` | فحص حالة الخدمة |
| POST | `/api/demo` | إرجاع بيانات تحليل تجريبية |
| POST | `/api/analyze` | رفع وتحليل ملف PCAP |

توثيق FastAPI التفاعلي متوفر على:

```text
http://127.0.0.1:8000/docs
```

وتوثيق ReDoc متوفر على:

```text
http://127.0.0.1:8000/redoc
```

## قواعد الاكتشاف الحالية

### RASED-NET-001 — Possible Port Scan

يظهر هذا التنبيه عندما يتصل عنوان مصدر بعدد 15 منفذًا مختلفًا أو أكثر على نفس الوجهة خلال 10 ثوانٍ.

مثال:

```text
Source: 192.168.1.20
Destination: 192.168.1.10
Unique Ports: 26
Time Window: 10 seconds
Severity: Medium
```

قد يظهر هذا السلوك أثناء:

- فحص المنافذ.
- أدوات مراقبة الشبكة.
- برامج الإدارة الآلية.
- بعض التطبيقات التي تنشئ اتصالات كثيرة.

### RASED-NET-002 — Unusual DNS Activity

يظهر هذا التنبيه عندما يرسل عنوان مصدر 25 استعلام DNS أو أكثر خلال 10 ثوانٍ.

مثال:

```text
Source: 192.168.1.20
DNS Queries: 28
Time Window: 10 seconds
Severity: Low
```

قد يظهر هذا النشاط بسبب:

- تطبيقات تستخدم عددًا كبيرًا من النطاقات.
- برامج تعمل في الخلفية.
- سوء إعداد DNS.
- نشاط آلي أو مشبوه.

هذه القواعد تعليمية وقابلة للتحسين، وقد تنتج عنها تنبيهات غير صحيحة في بعض البيئات.

## صيغ الملفات المدعومة

يدعم المشروع حاليًا:

```text
.pcap
.pcapng
.cap
```

الحد الأعلى لحجم الملف:

```text
100 MB
```

ويتم تحليل حد أقصى قدره:

```text
500,000 packets
```

في الإصدار الحالي.

## هيكل المشروع

```text
rased-ndr/
├── app/
│   ├── __init__.py
│   ├── main.py
│   └── services/
│       ├── __init__.py
│       ├── analyzer.py
│       └── demo.py
├── docs/
│   └── screenshots/
│       ├── overview.png
│       ├── alerts.png
│       └── traffic.png
├── frontend/
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── tests/
│   └── test_demo.py
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── LICENSE
├── README.md
├── requirements.txt
└── SECURITY.md
```

## تشغيل الاختبارات

بعد تثبيت المكتبات، شغّل:

```bash
pytest
```

أو على Windows باستخدام البيئة الافتراضية:

```powershell
.\.venv\Scripts\python.exe -m pytest
```

## خارطة الطريق

- [ ] إضافة نافذة تفاصيل لكل تنبيه.
- [ ] عرض الأدلة والمنافذ والاستعلامات المرتبطة بالتنبيه.
- [ ] تصدير تقرير HTML.
- [ ] تصدير النتائج بصيغة JSON.
- [ ] دعم قواعد اكتشاف بصيغة YAML.
- [ ] تحليل TLS وHTTP بصورة أعمق.
- [ ] استيراد سجلات Zeek.
- [ ] استيراد سجلات Suricata.
- [ ] رسم شبكة الأجهزة والاتصالات.
- [ ] حفظ نتائج التحليل في SQLite.
- [ ] إضافة الوضع الإنجليزي.
- [ ] إضافة الوضع الفاتح والداكن.
- [ ] إضافة تحليل مباشر لحركة الشبكة.
- [ ] إضافة اختبارات أكثر لمحرك التحليل.
- [ ] إضافة نظام Plugins لقواعد الاكتشاف.

## التقنيات المستخدمة

- Python
- FastAPI
- Scapy
- HTML
- CSS
- JavaScript
- Docker
- Pytest

## الاستخدام المسؤول

المشروع مخصص للتعلم والتحليل الدفاعي فقط.

حلّل فقط:

- ملفات الشبكة التي تملكها.
- الشبكات التي لديك تصريح واضح لمراقبتها.
- ملفات PCAP التعليمية أو التجريبية.
- بيئات المختبر الخاصة بك.

لا تستخدم المشروع لاعتراض أو تحليل بيانات أشخاص أو شبكات دون تصريح.

## حماية البيانات

قد تحتوي ملفات PCAP على معلومات حساسة مثل:

- عناوين IP.
- أسماء نطاقات.
- بيانات جلسات.
- بيانات HTTP غير المشفرة.
- أسماء أجهزة.
- معلومات داخلية عن الشبكة.

لا ترفع ملفات حساسة إلى خدمات غير موثوقة، ولا تنشر ملفات PCAP حقيقية داخل مستودع GitHub.

ملفات PCAP مستثناة من Git باستخدام `.gitignore`.

## المساهمة

المساهمات مرحب بها.

يمكنك المساهمة عن طريق:

1. عمل Fork للمشروع.
2. إنشاء Branch جديد.

```bash
git checkout -b feature/new-feature
```

3. تنفيذ التعديلات.
4. عمل Commit.

```bash
git commit -m "Add new detection feature"
```

5. رفع الفرع.

```bash
git push origin feature/new-feature
```

6. فتح Pull Request.

## الإبلاغ عن مشكلة أمنية

لا تنشر الثغرات الأمنية في Issues العامة.

استخدم GitHub Security Advisories أو تواصل مع مالك المشروع بشكل خاص.

راجع ملف:

```text
SECURITY.md
```

## الترخيص

هذا المشروع متاح تحت ترخيص MIT.

راجع ملف:

```text
LICENSE
```

## الحالة الحالية

```text
Version: 0.1.0
Status: Early Development
Focus: PCAP Analysis and Explainable Network Detection
```

---

Developed as an educational Network and Security project.