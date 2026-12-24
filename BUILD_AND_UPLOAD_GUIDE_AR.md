# Ghost Caffee 7.7.6 — حزمة البناء المصححة

## ما الذي تم تثبيته؟
- Android Gradle Plugin: 8.7.3
- Gradle: 8.9 (يُثبت داخل GitHub Actions)
- JDK: 17
- Kotlin Android: 2.0.21
- Kotlin Compose Compiler Plugin: 2.0.21
- namespace / applicationId: `com.ghostcaffee.app`
- minSdk 24 / compileSdk 35 / targetSdk 35
- Java وKotlin bytecode target: 11

## إصلاحات مهمة
1. تفعيل Kotlin صراحةً في وحدة `app` حتى لا يتم إنشاء APK من دون كلاس MainActivity.
2. تعريف Compose Compiler Plugin في جذر المشروع وتطبيقه في وحدة `app` لأن MainActivity تستخدم Jetpack Compose.
3. جعل GitHub Actions يرفض البناء إذا لم يجد ملفات المشروع في جذر المستودع.
4. إضافة فحص بعد البناء يبحث عن `com.ghostcaffee.app.MainActivity` داخل ملفات DEX، ولا ينشر APK إذا كان الكلاس مفقوداً.
5. استخدام `gradle :app:assembleDebug` مباشرة لأن هذا المشروع لا يتضمن `gradlew` وملف wrapper JAR.

## طريقة الرفع الصحيحة
- فك الضغط محلياً.
- ارفع **محتويات المجلد** إلى جذر المستودع، وليس المجلد الخارجي نفسه.
- يجب أن يظهر `settings.gradle` مباشرة في الصفحة الرئيسية للمستودع.
- وافق على استبدال الملفات ذات الأسماء نفسها، وبالأخص:
  - `build.gradle`
  - `app/build.gradle`
  - `.github/workflows/build-apk.yml`
- لا ترفع ZIP نفسه إلى المستودع على أنه بديل عن ملفات المشروع.
- بعد الرفع، افتح Actions وشغّل `Ghost Caffee Android Build`.

## حدود التحقق
تم فحص بنية ZIP، وتطابق package مع Manifest، ووجود إضافات Kotlin وCompose في ملفات Gradle، ووجود مصدر MainActivity.
لم يتم تنفيذ Gradle/Android SDK build في بيئة إعداد الملف؛ نجاح البناء وفحص DEX سيظهران داخل GitHub Actions.
لم تُعدّل ملفات Firebase أو قواعد Realtime Database أو بيانات المستخدمين.
