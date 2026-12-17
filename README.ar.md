[English](README.md) · **العربية**

<div dir="rtl">

# Theme Switch

طريقة أكثر أماناً للتبديل بين ملفات تعريف كاملة لسطح مكتب Hyprland (تسمّى Rice).

## ما هو؟

Theme Switch أداة سطر أوامر بلغة Python لإدارة ملفات Rice. الملف الواحد قد يجمع إعدادات المُركِّب والتطبيقات وGTK والأيقونات وغيرها.

> **ملفات Rice ليست داخل هذا الريبو عمداً.** احتفظ بها خارج الكود، افتراضياً في `~/.local/share/dotfile-themes`.

## الميزات

- التبديل بين ملفات Rice المثبّتة، أو اختيار تفاعلي.
- معاينة التبديل وفحص السلامة قبل التطبيق أو بعده.
- استيراد ملفات Rice من مجلد محلي أو من مستودع Git.
- نسخ احتياطية، واسترجاع تغييرات معيّنة.
- الحفاظ على إعداداتك الخاصة (مثل Hyprland وKitty المختارة).
- `theme doctor` لفحص الأخطاء وجاهزية البيئة.

## المتطلبات

- Python 3.10 أو أحدث (الأداة تستخدم المكتبة القياسية فقط).
- Hyprland والبرامج التي يطلبها الـ Rice الذي تريد تطبيقه.

## التثبيت

```sh
mkdir -p ~/.local/src ~/.local/bin &&
git clone https://github.com/abdullah4xx/theme-switch.git ~/.local/src/theme-switch &&
ln -sfn ~/.local/src/theme-switch/theme-switcher ~/.local/bin/theme
```

إذا لم يكن `~/.local/bin` في الـ `PATH` أضفه في إعدادات الـ shell:

```sh
export PATH="$HOME/.local/bin:$PATH"
```

بقية الأوامر في [README الإنجليزي](README.md).

## الترخيص

هذا المشروع تحت [رخصة MIT](LICENSE).

</div>
