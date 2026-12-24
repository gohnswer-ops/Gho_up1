# تقرير إصلاح Gradle — Ghost Caffee 7.7.6 Fix 5

## ما أظهرته صورة GitHub Actions
- مهمة تنزيل/تشغيل Gradle Wrapper بإصدار 9.3.1 نجحت.
- مهمة `assembleDebug` فشلت.
- تحذيرات Node.js 20 و`actions/setup-java@v4` تحذيرات ترحيل وليست بحد ذاتها سبب فشل `assembleDebug`.
- الصورة لا تعرض رسالة Gradle الحمراء الداخلية؛ لذلك لا تثبت السبب النهائي لخطأ الترجمة.

## القرار الفني
النسخة 7.7.5 كانت تبني بنجاح، لذلك أعدنا مجموعة أدوات البناء المعروفة منها بدل ترقية AGP وGradle وKotlin دفعة واحدة:
- Gradle 8.9
- Android Gradle Plugin 8.7.3
- Kotlin Android 2.0.21
- Kotlin Compose Compiler Plugin 2.0.21
- JDK 17 (كما في إعدادات بيئة البناء السابقة)
- compileSdk 35 / targetSdk 35

أبقينا تغييرات مصدر 7.7.6 وواجهة ComposeView وComponentActivity، وأبقينا versionCode 31 وversionName 7.7.6. أعدنا plugin Kotlin Android الذي كان موجودًا في 7.7.5، وأضفنا Compose plugin بنفس إصدار Kotlin 2.0.21 بدل الاعتماد على Kotlin المدمج في AGP 9.

## حدود التحقق
- تمت مراجعة ومقارنة إعدادات Gradle مع 7.7.5.
- تم فحص وجود plugin declarations واتساق الإصدارات وملف wrapper.
- لم يتم تشغيل Gradle أو `assembleDebug` في بيئة إعداد الحزمة؛ لذا لا يوجد ادعاء بأن APK بُني.
- إذا فشلت `assembleDebug` مجددًا، افتح سهم التفاصيل في مهمة `assembleDebug` وأرسل أول `What went wrong` أو أول `e:`. تحذيرات Node/setup-java ليست سجل الخطأ المطلوب.

## ما لم يتغير
لم يتم تعديل Firebase config أو قواعد/مخطط قاعدة البيانات أو applicationId. بقيت الاهتزازات معطلة.
