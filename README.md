# Sistem Günlükleri ve Hata Analizi (C)

Bu proje, test ortamında oluşturulan sistem log kayıtlarını **C** dili ile okuyup önem seviyelerine (`[INFO]`, `[WARN]`, `[ERROR]`) göre sınıflandırmak, hatalı satırları ekrana yazdırmak ve temel hata analizi/teşhis bulguları sunmak amacıyla hazırlanmıştır.

## Ne Yapar?
- Tanımlanan test log satırlarını sırayla tarar (`strstr` ile etiket kontrolü).
- `[INFO]`, `[WARN]` ve `[ERROR]` kayıtlarının sayısını hesaplar.
- `[ERROR]` seviyesindeki log satırlarını listeler ve genel özeti ekrana basar.

## Derleme ve Çalıştırma
Kodu standart bir C derleyicisi (`gcc`) veya çevrimiçi bir C derleyici üzerinden çalıştırabilirsiniz:

```bash
gcc main.c -o log_analiz
./log_analiz