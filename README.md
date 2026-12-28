# Receiver Updates

مستودع عام لملفات تحديث الرسيفر (APK / Firmware) اللي التطبيق بيسحب منها التحديثات.

## إزاي ترفع نسخة جديدة

الملفات بتترفع كـ Release assets، مش ملفات عادية في الشجرة، عشان كل نسخة تاخد رابط تحميل ثابت ما بيتغيرش:

1. من صفحة المستودع: Releases ← Draft a new release.
2. اعمل tag جديد، مثلاً `v1.2.0` (نفس رقم النسخة اللي في `version`).
3. ارفع ملف الـ APK (والفيرموير لو موجود) في خانة الـ assets.
4. انشر الـ release.

## شكل رابط ملف النسخة

```
https://github.com/bint1070-mt/receiver-updates/releases/download/<tag>/<file-name>
```

مثال:

```
https://github.com/bint1070-mt/receiver-updates/releases/download/v1.2.0/receiver-updates-1.2.0.apk
```

`<tag>` هو اسم الـ tag زي ما كتبته، و`<file-name>` هو اسم الملف زي ما اترفع بالظبط. الرابط ده ثابت ومش بيتغير لما ترفع نسخة جديدة.

## latest.json

ملف `latest.json` في جذر المستودع هو القالب اللي التطبيق بيقراه عشان يعرف آخر نسخة. عدّل قيمه مع كل إصدار:

| الحقل | النوع | معناه |
| --- | --- | --- |
| `version` | string | رقم النسخة اللي هيظهر للمستخدم، مثلاً `1.2.0` |
| `versionCode` | integer | رقم يزيد كل نسخة، التطبيق بيقارن بيه |
| `url` | string | رابط تحميل ملف النسخة، بنفس شكل الرابط فوق |
| `notes` | string | ملاحظات التحديث اللي تظهر للمستخدم |
| `published_at` | string | تاريخ النشر بصيغة ISO 8601 UTC |

رابط القراءة المباشر للقالب:

```
https://raw.githubusercontent.com/bint1070-mt/receiver-updates/main/latest.json
```

## ملاحظات

الشجرة فيها `README.md` و`latest.json` بس. الـ APK والفيرموير بيترفعوا في الـ releases، مش في الشجرة.
