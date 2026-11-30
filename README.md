JAVA_ANDROID_APK_BUILD.md

بناء تطبيق Android APK باستخدام Java وGitHub Actions

1. المهمة

أنت مهندس Android متخصص في Java وAndroid SDK وGradle وGitHub Actions.

لدي مشروع موجود بالفعل على GitHub، تم تطويره باستخدام Google AI Studio، وأريد تحويله إلى تطبيق Android APK حقيقي باستخدام Java.

مهمتك فحص المشروع الحالي وتحديد بنيته ثم إعداد عملية البناء السحابي.

2. تحليل المشروع أولاً

قبل إجراء أي تعديل:

1. افحص جميع ملفات GitHub.
2. اكتشف هل المشروع Java Android أصلي أم مشروع ويب.
3. تحقق من وجود AndroidManifest.xml.
4. تحقق من وجود ملفات Gradle.
5. افحص ملفات Java ومجلدات resources.
6. افحص المكتبات والاعتماديات.
7. حدد نقطة تشغيل التطبيق.
8. حدد المشاكل التي تمنع بناء APK.

ممنوع افتراض أن المشروع Java Android لمجرد أن المستخدم ذكر Java.

إذا كان المشروع HTML أو React أو JavaScript، وضح ذلك وحدد طريقة دمجه مع Android باستخدام Java عند الحاجة.

3. البنية المطلوبة لمشروع Android Java

project/
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── java/
│   │       │   └── com/
│   │       │       └── aistudio/
│   │       │           └── app/
│   │       │               └── MainActivity.java
│   │       ├── res/
│   │       │   ├── layout/
│   │       │   ├── drawable/
│   │       │   ├── mipmap-hdpi/
│   │       │   └── values/
│   │       └── AndroidManifest.xml
│   └── build.gradle
├── gradle/
│   └── wrapper/
├── build.gradle
├── settings.gradle
├── gradle.properties
├── .github/
│   └── workflows/
│       └── build-apk.yml
└── JAVA_ANDROID_APK_BUILD.md

هذه بنية مستهدفة، ويجب تعديلها لتناسب المشروع الموجود بدلاً من تكرار الملفات الموجودة.

4. إعداد Java وAndroid

- استخدام Java بإصدار متوافق مع Android Gradle Plugin.
- استخدام Android SDK.
- استخدام Gradle Wrapper الموجود بالمشروع أو إنشاء واحد إذا كان مفقوداً.
- إعداد compileSdk وtargetSdk وminSdk وفق توافق المشروع.
- ضبط applicationId.
- ضبط versionCode وversionName.
- الحفاظ على جميع الاعتماديات المطلوبة.

اسم التطبيق: AI Studio

Application ID:
com.aistudio.mobile

لغة التطوير:
Java

منصة التشغيل:
Android

5. إعداد GitHub Actions

إنشاء الملف:

.github/workflows/build-apk.yml

يجب أن ينفذ:

1. Checkout للمستودع.
2. إعداد JDK المتوافق مع Gradle.
3. إعداد Android SDK.
4. تثبيت الاعتماديات.
5. تشغيل اختبارات المشروع.
6. تنفيذ Gradle Build.
7. إنشاء APK.
8. رفع APK إلى GitHub Actions Artifacts.

أوامر البناء:

chmod +x gradlew
./gradlew clean
./gradlew assembleDebug

المسار المتوقع للملف:

app/build/outputs/apk/debug/app-debug.apk

اسم الملف النهائي:

AI-Studio.apk

6. بناء نسخة Release

عند تجهيز نسخة النشر:

./gradlew assembleRelease

يجب إعداد توقيع Release بصورة آمنة باستخدام GitHub Secrets.

لا تضع كلمات مرور التوقيع أو مفاتيح Keystore داخل المستودع.

7. الاختبارات

تحقق من:

- نجاح Gradle Build.
- سلامة AndroidManifest.xml.
- صحة Application ID.
- وجود جميع الموارد.
- سلامة الاعتماديات.
- عدم وجود أخطاء Java.
- إمكانية تثبيت APK.
- عدم ظهور شاشة بيضاء.
- عمل الوظائف الأساسية.

8. قواعد إلزامية

- لا تحذف الكود الأصلي.
- لا تعِد إنشاء المشروع من الصفر.
- لا تستبدل الواجهة بواجهة تجريبية.
- لا تحذف الوظائف الموجودة.
- لا تستخدم مكتبات غير متوافقة.
- لا تخفِ أخطاء البناء.
- لا تدّعِ نجاح الاختبارات دون تنفيذها.
- لا ترفع مفاتيح التوقيع إلى GitHub.

9. النتيجة النهائية

أريد:

1. مشروع Java Android جاهزاً للبناء.
2. ملفات Gradle صحيحة.
3. AndroidManifest.xml صحيحاً.
4. GitHub Actions Workflow يعمل.
5. APK قابل للتنزيل.
6. تقرير بالأخطاء والإصلاحات.
7. تعليمات إعادة بناء APK من GitHub.

ابدأ بفحص المشروع الموجود، ثم نفذ التعديلات الضرورية دون الإضرار بالكود الأصلي.
