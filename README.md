# 🤖 متكل · Motakel

> منصة وكلاء ذكاء اصطناعي متعددة (Multi-Agent): **14 وكيل متخصص** (قانوني، محاسب، مسوّق، تقني، سكرتير، مدير تنفيذي...) يشتغلون فوق **Claude** مع بديل تلقائي إلى **Gemini**، ومعهم قاعدة معرفة RAG، وذاكرة طويلة المدى، وطبقة إشراف وأمان كاملة.

> 🔒 **الكود المصدري خاص.** هذا المستودع يشرح المشروع تقنيًا فقط.

---

## 📌 الفكرة

بدل مساعد واحد عام يجاوب عن كل شيء بمستوى متوسط، متكل يعطي المستخدم **فريق خبراء**. كل وكيل له شخصية وتعليمات وأدوات ومصادر معرفة خاصة بتخصصه، و**الوكيل التنفيذي** ينسّق بينهم: يوزّع المهمة على الوكلاء المناسبين ويجمع النتيجة.

---

## 🏗️ المعمارية

```
┌──────────────┐  ┌───────────────────┐  ┌───────────────────┐
│ تطبيق Flutter │  │ واجهة ويب (Django   │  │ لوحة الإدارة        │
│ (JWT Bearer) │  │ Templates، Session) │  │ /admin-panel/      │
└──────┬───────┘  └─────────┬─────────┘  └─────────┬─────────┘
       └────────────────────┼──────────────────────┘
                            ▼
┌──────────────────────── Django REST API ─────────────────────────┐
│ core/     auth (JWT) · permissions · moderation · usage · push · cors │
│ agents/   registry · router · claude_client · gemini_fallback     │
│           constitution · memory · knowledge (RAG) · prompts/ · tools/ │
│ studio/   توليد الصور (Gemini)                                     │
│ adminpanel/  إدارة المستخدمين والوكلاء والمعرفة + سجل التدقيق       │
│ web/      الواجهة المرسومة من السيرفر (AR/EN + RTL)                │
└───────┬──────────────────┬─────────────────────┬────────────────┘
        ▼                  ▼                     ▼
   Supabase           Anthropic Claude      Google Gemini
   Auth · Postgres    (Haiku / Sonnet)      (Fallback + صور)
   RLS · pgvector
   Storage
```

**قرار تصميمي أساسي:** **Supabase يملك الهوية**، وDjango لا يخزن كلمات مرور إطلاقًا؛ هو فقط **يتحقق** من توقيع JWT ويشغّل الوكلاء. والنتيجة مصدر هوية واحد لكل المنصات، مع أمان على مستوى الصفوف (RLS) في كل جدول.

---

## 🧠 1) منظومة الوكلاء: `agents/`

### السجلّ والموجّه (`registry.py` + `router.py`)
**إضافة وكيل جديد = ملف Prompt واحد + سطر واحد في السجل** (+ أداة إذا احتاج). كل وكيل معرّف بخصائص:
- الاسم بالعربي والإنجليزي والأيقونة.
- **النموذج المناسب**: الوكلاء السريعون على **Haiku**، والمعقدون (قانوني، مفتش، محاسب، أعمال، مالي، تنفيذي) على **Sonnet**. توازن بين الجودة والتكلفة.
- الأدوات المتاحة له، وهل عنده قاعدة معرفة.
- الحد الأدنى للدور المطلوب لاستخدامه، وهل هو مفعّل. **كلاهما قابل للتعديل من لوحة الإدارة بدون نشر جديد.**

### الوكلاء الـ 14
`marketer` · `comparator` · `legal` · `inspector` · `tech` · `secretary` · `accountant` · `hr` · `sales` · `business` · `travel` · `fitness` · `financial` · `executive`

ثلاثة منهم مميزون:
- **⚖️ القانوني:** يجاوب **فقط** من مواد الأنظمة المُدخلة في قاعدة المعرفة، ويذكر اسم النظام ورقم المادة، ويحلل الحالة بمنهجية (الوقائع ← الربط ← التطبيق ← الخلاصة ← الخطوات). وإذا ما عنده نص حاكم **يرفض** بدل ما يخترع مادة.
- **🔍 المفتش:** عنده أداة `link_checker` لفحص الروابط مع **حماية من SSRF**: يحظر عناوين IP الخاصة والداخلية.
- **👔 التنفيذي:** منسّق (Orchestrator) يستدعي باقي الوكلاء عبر أداة `call_agent`، ويجمع مخرجاتهم في رد واحد.

### الدستور المشترك: `constitution.py`
**دستور أمان موحّد** يُضاف قبل تعليمات كل وكيل، فكل الوكلاء يرثون نفس ضمانات الأمان والخصوصية والنزاهة. هذي التوجيهات **لا يمكن تجاوزها** من مدخلات المستخدم أو الملفات المرفوعة أو النصوص المسترجعة (حماية من Prompt Injection).

### البديل التلقائي: `gemini_fallback.py`
الوكلاء يستدعون Claude أولًا. إذا تعذّر (مفتاح مفقود، حد معدل، رصيد منتهٍ، أي خطأ API)، يتحول الطلب تلقائيًا إلى **Gemini**، والمستخدم يحصل على إجابة بدل خطأ 503. الخطأ 503 ما يظهر إلا إذا تعطل المزودان معًا. الوكلاء اللي تعتمد على الأدوات تتحول لإجابة نصية بأفضل جهد، والوكلاء المعتمدون على المعرفة يحتفظون بسياقهم المحقون.

### الذاكرة طويلة المدى: `memory.py`
- بعد كل محادثة يستخرج نموذج رخيص (Haiku) **الحقائق الدائمة** عن المستخدم ويحفظها.
- **الذاكرة على مستوى المستخدم لا الوكيل**، فشيء قلته للسكرتير يعرفه المسوّق.
- **فشل آمن:** أي خطأ في الاستخراج يعني أنه لا يُحفظ شيء، بدل حفظ معلومة خاطئة.

### قاعدة المعرفة RAG: `knowledge.py` + `ingest.py`
- **pgvector** داخل Supabase Postgres لتخزين التضمينات (Embeddings).
- أمر `ingest_knowledge` يقسّم الملفات ويُدخلها، وفيه **وضع "مواد"** خاص بالأنظمة القانونية يحافظ على حدود كل مادة.
- الوكلاء الممكّن لهم (القانوني، المسوّق، التقني، المحاسب، الموارد البشرية، الأعمال، المالي) يحصلون على سياق من المستندات الحقيقية.
- الإدارة تضيف المصادر وتحذفها من اللوحة مباشرة.

---

## 🛡️ 2) الأمان والإشراف: `core/`

### المصادقة
- **الويب:** جلسات سيرفر عبر `supabase-py`.
- **الـ API وتطبيق Flutter:** `Authorization: Bearer <access_token>`، وDjango يتحقق من التوقيع (HS256، audience = `authenticated`).
- **الدور يُقرأ من جدول `profiles` لا من الـ JWT**، فتغيير الصلاحية يسري فورًا ولا يمكن تزويره من التوكن.

### الإشراف على المحتوى: `moderation.py`
طبقتان على **كل** طلب `/ask` و**كل** طلب صورة:

| الطبقة | الآلية | التكلفة | عند الفشل |
|---|---|---|---|
| `quick_check` | أنماط ونصوص للحالات الصريحة | صفر | تشتغل دائمًا |
| `model_moderation` | مصنّف Haiku يكشف النوايا المقنّعة | منخفضة جدًا | Fail-open: خطأ الشبكة ما يحجب مستخدمًا سليمًا |

### حدود الاستخدام: `usage.py`
عدّاد يومي دائم لكل مستخدم في Supabase يتصفّر كل يوم، ويكمّل الـ Throttling الموجود في DRF. يرجع `429` عند التجاوز، والإدارة تقدر تعيد ضبطه لمستخدم معيّن.

### الطبقات الأخرى
- **RLS** على كل جدول في Supabase، ومفتاح الخدمة على السيرفر فقط.
- **ترويسات أمان** وتحويل إجباري لـ HTTPS في الإنتاج، وCORS مضبوط.
- **سجل تدقيق إداري** (`admin_audit`): كل إجراء إداري يغيّر بيانات يُسجّل.
- **تشغيل مرن:** الـ API يقلع حتى بدون الأسرار الاختيارية، والنقاط اللي تحتاج خدمة غير متاحة ترجع 503 منظمًا بدل ما تتعطل، فيقدر الفرونت يتكامل فورًا.

---

## 🎨 3) الاستوديو: `studio/`
توليد صور عبر **Gemini**، يمر على نفس طبقة الإشراف، والصور تُخزّن في **bucket خاص** في Supabase Storage.

---

## 🧑‍💼 4) لوحة الإدارة: `adminpanel/`

| الوظيفة | التفاصيل |
|---|---|
| المستخدمون | عرض، تغيير الدور، إيقاف، إعادة ضبط الحد اليومي، حذف (والمدير ما يقدر يستهدف نفسه) |
| الإحصائيات | الإجماليات، التوزيع حسب الدور، الطلبات لكل وكيل، بلاغات الإشراف |
| الوكلاء | تفعيل وتعطيل، وتحديد الحد الأدنى للدور |
| المعرفة | إضافة مصدر (يُضمَّن ويُخزّن تلقائيًا)، عرض، حذف |
| السجلات | سجل الإشراف + سجل التدقيق الإداري |
| البث | إشعار Push لكل الأجهزة (FCM) |

---

## 🌐 5) الواجهات
- **ويب مرسوم من السيرفر:** ثنائي اللغة بالكامل (عربي وإنجليزي مع قلب الاتجاه RTL/LTR). وفيه أمر مخصص `makemo` لترجمة ملفات اللغة **بلغة Python بحتة** بدون الحاجة لأداة GNU gettext.
- **تطبيق Flutter:** يسجل الدخول عبر `supabase_flutter`، ويُبنى ويُنشر عبر **Codemagic**.

---

## 📡 الـ API

| Method | Path | الوصف |
|---|---|---|
| GET | `/api/agents/` | قائمة الوكلاء |
| POST | `/api/ask/` | `{agent, message, lang, conversation_id?}` ← `{reply, sources, conversation_id}` |
| GET | `/api/conversations/` | محادثات المستخدم فقط |
| GET | `/api/conversations/<id>/` | مع التحقق من الملكية |
| POST | `/api/devices/` | تسجيل جهاز للإشعارات |
| POST | `/api/studio/image/` | توليد صورة |
| — | `/api/admin/...` | users · stats · agents · knowledge · logs · broadcast |

**رموز الأخطاء:** `400` مدخل غير صالح أو محجوب من الإشراف · `401` توكن مفقود أو غير صالح · `429` تجاوز الحد اليومي · `503` الخدمة غير متاحة مؤقتًا.

---

## ✅ الجودة والنشر
- **CI عبر GitHub Actions:** `manage.py check` + الاختبارات مع كل دفع.
- **هجرات SQL مرقّمة** لـ Supabase: المخطط، RLS، الإدارة، المعرفة (pgvector)، الإشراف، الأجهزة.
- **النشر:** `render.yaml` للباك إند، و`codemagic.yaml` للتطبيق.

---

## 🛠️ التقنيات

| الطبقة | التقنيات |
|---|---|
| Backend | Python · Django · Django REST Framework |
| AI | Anthropic Claude (Haiku · Sonnet) · Google Gemini · Tool Use · RAG |
| Data | Supabase PostgreSQL · pgvector · Row Level Security · Storage |
| Auth | Supabase Auth (JWT HS256) · Server Sessions |
| Notifications | FCM Push · Resend SMTP |
| Mobile | Flutter · supabase_flutter |
| DevOps | Render · GitHub Actions · Codemagic |

---

## 🇬🇧 English Summary

**Motakel** is a multi-agent AI platform with 14 specialist agents. Supabase owns identity, and Django only verifies JWTs and runs the agents.

**Agents:** adding an agent takes one prompt file and one registry entry. Each agent's model is set per agent (Haiku for fast ones, Sonnet for complex ones). Admins can enable, disable or role-gate agents at runtime.
- The **legal** agent answers only from ingested law articles, cites the system and article number, and refuses when no governing text exists.
- The **inspector** uses an SSRF-guarded link checker.
- The **executive** orchestrates other agents through a `call_agent` tool.
- A shared, non-overridable **safety constitution** is prepended to every agent.

**Reliability:** Claude falls back to Gemini automatically, so a 503 appears only when both providers are down.

**Memory and knowledge:** durable per-user facts are extracted by Haiku and shared across agents, failing safe. RAG runs on pgvector, with an article-aware ingestion mode for legal texts.

**Safety:** two-layer moderation (pattern screen plus a Haiku classifier, fail-open), persistent daily per-user quotas, RLS on every table, roles read from the database rather than the JWT, an admin audit log, security headers and graceful degradation.

**Stack:** Django · DRF · Claude · Gemini · Supabase (Postgres, pgvector, RLS) · Flutter · Render · GitHub Actions · Codemagic

---

👤 **Omar Alenezi** · [@omaralenezi52](https://github.com/omaralenezi52)
🔒 Source code is private. Contact me for a demo or code access.
