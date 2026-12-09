#include <stdio.h>
#include <string.h>

int main(void) {
    const char *loglar[] = {
        "12-09-2026 09:00:01 [INFO] sistem: test ortami baslatildi.",
        "12-09-2026 09:00:02 [INFO] giris: kullanici giris yapti.",
        "12-09-2026 09:00:03 [WARN] giris:hatali sifre denemesi.",
        "12-09-2026 09:00:04 [INFO] sistem:gece yedeği tamamlandı.",
        "12-09-2026 09:00:05 [WARN] bellek:ram kullanımı %85 seviyesine çikti.",
        "12-09-2026 09:00:06 [ERROR] veritabani:bağlanti zaman aşimina uğradi.",
        "12-09-2026 09:00:07 [ERROR] uygulama:kayit i̇şlemi durduruldu.",
        "12-09-2026 09:00:08 [INFO] sistem:test bitti."
    };

    int satir_sayisi = sizeof(loglar) / sizeof(loglar[0]);
    int INFO_sayisi = 0, WARN_sayisi = 0, ERROR_sayisi = 0;

    printf("-----HATALAR-----\n");

    for (int i = 0; i < satir_sayisi; i++) {
        if (strstr(loglar[i], "[INFO]") != NULL) {
            INFO_sayisi++;
        } else if (strstr(loglar[i], "[WARN]") != NULL) {
            WARN_sayisi++;
        } else if (strstr(loglar[i], "[ERROR]") != NULL) {
            ERROR_sayisi++;
            printf("%s\n", loglar[i]);
        }
    }

    printf("\nINFO=%d | WARN=%d | ERROR=%d\n", INFO_sayisi, WARN_sayisi, ERROR_sayisi);
    return 0;
}