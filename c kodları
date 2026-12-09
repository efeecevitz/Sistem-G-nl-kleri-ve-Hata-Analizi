#include <stdio.h>
#include <string.h>

int main(void) {
    FILE *dosya = fopen("loglar.txt", "r");
    if (dosya == NULL) {
        printf("Hata: loglar.txt dosyasi acilamadi!\n");
        return 1;
    }

    char satir[512];
    int INFO_sayisi = 0, WARN_sayisi = 0, ERROR_sayisi = 0;

    printf("-----HATALAR-----\n");

    while (fgets(satir, sizeof(satir), dosya) != NULL) {
        if (strstr(satir, "[INFO]") != NULL) {
            INFO_sayisi++;
        } else if (strstr(satir, "[WARN]") != NULL) {
            WARN_sayisi++;
        } else if (strstr(satir, "[ERROR]") != NULL) {
            ERROR_sayisi++;
            printf("%s", satir);
        }
    }

    fclose(dosya);

    printf("\nINFO=%d | WARN=%d | ERROR=%d\n", INFO_sayisi, WARN_sayisi, ERROR_sayisi);
    return 0;
}