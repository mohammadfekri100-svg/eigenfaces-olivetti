====================================================================
راهنمای دسترسی به کدها، نوت‌بوک و گزارش نهایی پروژه Eigenfaces
====================================================================
نام و نام خانوادگی: محمدرضا فکری
شماره دانشجویی: 810805040

با سلام خدمت حل تمرین گرامی،
تمامی کدها، خروجی‌ها، نمودارها و فایل لاتکس گزارش نهایی این تکلیف
در مخزن گیت‌هاب زیر به‌صورت کامل و قابل بازتولید قرار داده شده‌اند:

1. لینک مخزن اصلی گیت‌هاب (کدها، نمودارها و مستندات):
https://github.com/mohammadfekri100-svg/eigenfaces-olivetti

2. لینک مشاهده و اجرای مستقیم نوت‌بوک در Google Colab:
https://colab.research.google.com/github/mohammadfekri100-svg/eigenfaces-olivetti/blob/main/notebooks/eigenfaces_project.ipynb

3. لینک مستقیم فایل PDF گزارش نهایی (فارسی - XeLaTeX):
https://github.com/mohammadfekri100-svg/eigenfaces-olivetti/blob/main/report/report_fa.pdf

--------------------------------------------------------------------
ساختار فایل‌های مخزن:
- notebooks/eigenfaces_project.ipynb : کد کامل پیاده‌سازی و آزمایش‌ها
- report/report_fa.tex               : سورس لاتکس گزارش (XB Zar + xepersian)
- report/report_fa.pdf               : نسخه کامپایل‌شده گزارش نهایی (۱۱ صفحه)
- report/figures/                    : تمامی نمودارها و تصاویر باکیفیت
- README.md                          : خلاصه کامل نتایج، جداول و دیاگرام پروژه

--------------------------------------------------------------------
خلاصه نتایج کلیدی (Nested 5-Fold Stratified CV):
- Standard PCA (1-NN):                93.75% ± 1.98%
- Regularized Whitened PCA (1-NN):    95.50% ± 1.90%
- Fisherfaces (PCA + Reg. LDA, 1-NN): 99.25% ± 1.12%
- زمان اجرای Small-Matrix Trick:      41.81 ms (در برابر 23.16 ثانیه روش مستقیم)
- سیستم سه‌حالته Open-Set:            Test DIFS AUROC = 0.9000 | رد نویز مصنوعی = 100%

با احترام
محمدرضا فکری
