# 🛡️ Mrsamak - تطبيق ويب محمي

تطبيق Flutter متقدم مع نظام حماية شامل من لقطات الشاشة وتسجيل الشاشة، مصمم لتوفير تجربة آمنة ومحمية للمستخدمين.

## 📱 نظرة عامة

Mrsamak هو تطبيق ويب يعمل على منصة Flutter ويوفر:
- 🌐 تصفح آمن للمواقع الإلكترونية
- 🛡️ حماية متعددة الطبقات من لقطات الشاشة
- 🔒 حماية من تسجيل الشاشة
- 🚫 منع استخراج البيانات
- 🔐 حماية من أدوات المطورين

## 🚀 المميزات

### 🔒 الحماية والأمان
- **حماية من لقطات الشاشة**: منع التقاط أي لقطات للتطبيق
- **حماية من تسجيل الشاشة**: منع تسجيل فيديو للتطبيق
- **حماية متعددة الطبقات**: نظام حماية يعمل على 5 طبقات مختلفة
- **مراقبة دورة الحياة**: إعادة تفعيل الحماية تلقائياً
- **حماية JavaScript**: منع أدوات المطورين والوصول غير المصرح به

### 🌐 تصفح آمن
- **WebView متقدم**: تصفح سريع وآمن
- **منع النوافذ المنبثقة**: حماية من النوافذ غير المرغوب فيها
- **منع القوائم السياقية**: حماية من النقر بالزر الأيمن
- **منع تحديد النص**: حماية المحتوى من النسخ
- **منع السحب والإفلات**: حماية إضافية للمحتوى

### 📱 تجربة المستخدم
- **واجهة بسيطة**: تصميم نظيف وسهل الاستخدام
- **تحميل سريع**: مؤشر تقدم واضح
- **دعم السحب للتحديث**: تحديث المحتوى بسهولة
- **معالجة الأخطاء**: رسائل خطأ واضحة ومفيدة

## 🛠️ التقنيات المستخدمة

### المكتبات الأساسية
- **Flutter**: إطار العمل الأساسي
- **flutter_inappwebview**: WebView متقدم مع إعدادات أمان
- **screen_protector**: حماية من لقطات الشاشة وتسجيل الشاشة
- **url_launcher**: فتح الروابط الخارجية

### إصدارات المكتبات
```yaml
dependencies:
  flutter: sdk: flutter
  cupertino_icons: ^1.0.8
  flutter_inappwebview: ^6.0.0
  screen_protector: ^1.4.3
  url_launcher: ^6.2.0
```

## 🏗️ نظام الحماية

### الطبقة الأولى: حماية مستوى النظام (Android)
```xml
<!-- منع النسخ الاحتياطي -->
android:allowBackup="false"

<!-- منع ظهور التطبيق في قائمة التطبيقات الحديثة -->
android:excludeFromRecents="true"

<!-- منع عرض التطبيق عند قفل الشاشة -->
android:showWhenLocked="false"
```

### الطبقة الثانية: حماية مستوى النظام (iOS)
```xml
<!-- منع إغلاق التطبيق عند الإيقاف المؤقت -->
<key>UIApplicationExitsOnSuspend</key>
<false/>

<!-- تفعيل المعالجة في الخلفية -->
<key>UIBackgroundModes</key>
<array>
    <string>background-processing</string>
</array>
```

### الطبقة الثالثة: حماية مستوى التطبيق (Flutter)
- مراقبة دورة حياة التطبيق
- إعادة تفعيل الحماية تلقائياً
- حماية متعددة الطبقات لـ Android
- معالجة الأخطاء وإعادة المحاولة

### الطبقة الرابعة: حماية WebView
- منع الوصول للملفات المحلية
- منع النوافذ المنبثقة
- منع القوائم السياقية
- حماية من المواقع الاحتيالية

### الطبقة الخامسة: حماية JavaScript
```javascript
// منع القائمة السياقية
document.addEventListener('contextmenu', function(e) {
  e.preventDefault();
  return false;
});

// منع مفاتيح المطورين
document.addEventListener('keydown', function(e) {
  if (e.key === 'F12' || 
      (e.ctrlKey && e.shiftKey && (e.key === 'I' || e.key === 'J')) ||
      (e.ctrlKey && e.key === 'U')) {
    e.preventDefault();
    return false;
  }
});
```

## 📋 متطلبات النظام

### Android
- Android 5.0 (API level 21) أو أحدث
- RAM: 2GB على الأقل
- مساحة تخزين: 50MB متاحة

### iOS
- iOS 11.0 أو أحدث
- iPhone 6s أو أحدث
- iPad Air 2 أو أحدث

## 🚀 التثبيت والتشغيل

### 1. تحضير البيئة
```bash
# تثبيت Flutter
flutter doctor

# التأكد من تثبيت Android Studio أو Xcode
```

### 2. تحميل المشروع
```bash
git clone [repository-url]
cd mrsamak
```

### 3. تثبيت المكتبات
```bash
flutter pub get
```

### 4. تشغيل التطبيق
```bash
# Android
flutter run

# iOS
flutter run -d ios

# Web
flutter run -d web
```

## 🔧 التكوين

### تغيير الرابط الافتراضي
```dart
// في ملف lib/main.dart
final String _initialUrl = 'https://your-website.com/';
```

### تخصيص إعدادات الحماية
```dart
// تفعيل/إلغاء تفعيل الحماية
await ScreenProtector.protectDataLeakageOn();  // Android
await ScreenProtector.preventScreenshotOn();   // iOS
```

## 📊 إحصائيات الحماية

| نوع الحماية | Android | iOS | WebView | JavaScript |
|-------------|---------|-----|---------|------------|
| لقطات الشاشة | ✅ | ✅ | ✅ | ✅ |
| تسجيل الشاشة | ✅ | ✅ | ✅ | ❌ |
| أدوات المطورين | ✅ | ✅ | ✅ | ✅ |
| استخراج البيانات | ✅ | ✅ | ✅ | ✅ |
| النوافذ المنبثقة | ❌ | ❌ | ✅ | ❌ |
| القوائم السياقية | ❌ | ❌ | ✅ | ✅ |

## 🐛 استكشاف الأخطاء

### مشاكل شائعة وحلولها

#### 1. الحماية لا تعمل على Android
```bash
# تأكد من تفعيل FLAG_SECURE
flutter clean
flutter pub get
flutter run
```

#### 2. مشاكل في iOS
```bash
# تأكد من إعدادات Info.plist
# تأكد من توقيع التطبيق
```

#### 3. مشاكل WebView
```bash
# تأكد من إعدادات الشبكة
# تأكد من صحة الرابط
```

## 📝 السجلات والتشخيص

التطبيق يوفر سجلات مفصلة لتشخيص المشاكل:
```
🛡️ Enabling Android screen protection...
✅ Android screen protection enabled
🔧 WebView created
🚀 Page started loading: https://mrsamak.com/
✅ Page finished loading: https://mrsamak.com/
```

## 🔄 التحديثات

### الإصدار الحالي: 1.0.0+1

#### التحديثات القادمة:
- [ ] دعم المزيد من إعدادات الحماية
- [ ] تحسين الأداء
- [ ] إضافة المزيد من خيارات التخصيص
- [ ] دعم المزيد من المنصات

## 🤝 المساهمة

نرحب بمساهماتكم! يرجى:
1. Fork المشروع
2. إنشاء فرع للميزة الجديدة
3. Commit التغييرات
4. Push للفرع
5. فتح Pull Request

## 📄 الترخيص

هذا المشروع مرخص تحت رخصة MIT - راجع ملف [LICENSE](LICENSE) للتفاصيل.

## 📞 الدعم

للحصول على الدعم:
- 📧 البريد الإلكتروني: support@mrsamak.com
- 🐛 تقرير الأخطاء: [GitHub Issues](https://github.com/your-repo/issues)
- 💬 المناقشات: [GitHub Discussions](https://github.com/your-repo/discussions)

## 🙏 شكر وتقدير

- فريق Flutter لتوفير إطار العمل الرائع
- مطوري مكتبة screen_protector
- مطوري مكتبة flutter_inappwebview
- جميع المساهمين في المشروع

---

**ملاحظة**: هذا التطبيق مصمم للأغراض التعليمية والتجارية المشروعة. يرجى استخدامه بمسؤولية ووفقاً للقوانين المحلية.

---

<div align="center">
  <p>صُنع بـ ❤️ باستخدام Flutter</p>
  <p>© 2024 Mrsamak. جميع الحقوق محفوظة.</p>
</div>