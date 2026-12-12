# YB STORE — Backend حقيقي (Kick OAuth + نقاط + طلبات)

هاد المشروع كيحول "ديمو" YB STORE لموقع حقيقي:
- تسجيل دخول حقيقي بحساب Kick (OAuth 2.1 + PKCE)
- نقاط كتتزاد تلقائيًا للمستخدمين المسجلين **ما دام البث ديالك live**
- قاعدة بيانات حقيقية (Netlify Blobs) — ماشي محاكاة
- Admin API باش تشوف الطلبات الحقيقية

⚠️ **قبل ما تبدا**: المعلومات على Kick API فهاد المشروع جايا من مكتبات غير رسمية
(Rust/Python) كتستعمل الـ API، ماشي من توثيق Kick الرسمي اللي ما قدرتش نوصل ليه
مباشرة. جرب كل endpoint ب Postman أو curl قبل النشر، وقارن مع
https://docs.kick.com إلا تبدلت حاجة.

## الهيكلة

```
netlify.toml
package.json
public/index.html          ← واجهة بسيطة للاختبار (login / points / redeem)
netlify/functions/
  auth-login.js             ← يبدا OAuth، يوجه لـ Kick
  auth-callback.js          ← يستقبل الـ code، يبدلو بـ token، يسجل المستخدم
  me.js                     ← يرجع معلومات المستخدم الحالي + نقاطو
  live-status.js            ← يتأكد واش البث live دابا
  heartbeat.js              ← يزيد نقاط المستخدم ما دام live + الصفحة محلولة
  redeem.js                 ← يستبدل نقاط بمكافأة (طلب)
  admin-orders.js           ← (محمي بكلمة سر) يرجع كل الطلبات
lib/
  kick.js                   ← دوال التواصل مع Kick API
  session.js                ← تسجيل الدخول بكوكي موقّع (بلا مكتبات خارجية)
  store.js                  ← قراءة/كتابة فـ Netlify Blobs (مستخدمين + طلبات)
```

## 1. المتغيرات البيئية (Environment Variables) فـ Netlify

فـ Site settings → Environment variables، زيد:

| المتغير | القيمة |
|---|---|
| `KICK_CLIENT_ID` | الـ Client ID ديالك (اللي فالصورة) |
| `KICK_CLIENT_SECRET` | الـ Client Secret ديالك — **سري، ما تحطوش فالكود أبدا** |
| `KICK_REDIRECT_URI` | `https://ybstorema.netlify.app/.netlify/functions/auth-callback` |
| `KICK_CHANNEL_SLUG` | اسم القناة ديالك فـ Kick (مثلا `tmsah`) — باش نتأكدو واش انت live |
| `SESSION_SECRET` | سلسلة طويلة عشوائية (باش توقع الكوكي) — دير `openssl rand -hex 32` |
| `ADMIN_PASSWORD` | كلمة سر للوصول لـ admin-orders |

⚠️ خاصك تبدل الـ **Redirect URL** فـ Kick Developer App باش يكون بالضبط:
`https://ybstorema.netlify.app/.netlify/functions/auth-callback`

## 2. التثبيت والنشر محليًا

```bash
npm install
npx netlify dev        # يجرب محليًا
npx netlify deploy --prod   # ينشر
```

## 3. كيفاش خدام

1. الزائر كيدوس "دخول بـ Kick" → `auth-login` → Kick → `auth-callback`.
2. `auth-callback` كيبدل الـ code بـ access token، كيجيب معلومات المستخدم، كيسجلو
   فـ Blobs (`users/<id>.json`)، وكيدير كوكي جلسة موقّع.
3. الصفحة كل 20 ثانية كتدير `fetch('/.netlify/functions/heartbeat')`.
4. `heartbeat` كيتأكد واش البث live (`live-status`، مخزن فـ cache لـ30 ثانية)،
   وإلا كان، كيزيد نقطة للمستخدم (بحد أقصى نقطة كل 20 ثانية باش ما يتزادش بزاف).
5. `redeem` كيتحقق من النقاط، كينقصها، كيسجل الطلب فـ `orders/<id>.json` وفـ
   لائحة عامة `orders/_index.json` باش يشوفها الـ admin.
6. `admin-orders` (مع header `x-admin-key`) كيرجع كل الطلبات.

## 4. اللي خاصك تزيد بعد (ماشي داخل هاد المشروع)

- التصميم الكامل (الأزرق/الكروت/التذاكر) اللي بنيناه فـ Claude.ai Artifact —
  خاصك تدمجو مع هاد الـ backend (بدّل fetch المحلي بـ fetch لهاد الـ functions).
- تحقق إضافي ضد الغش (مثلا rate-limit على IP، أو تأكيد عبر Kick webhook
  `channel.reward.redemption.updated` إلا بغيتي تستعمل نظام Kick الأصلي لاحقا).
- صفحة admin UI كاملة (دابا عندك غير API، لازم واجهة).
