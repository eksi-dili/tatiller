# tatiller

Eksi dili için Türkiye resmî tatilleri, kamu idari izinleri ve iş günü hesabı.

Türkiye'de üç ayrı şey vardır; kütüphane bunları ayrı tutar:

1. **Resmî tatiller** (2429 sayılı Kanun): herkes için. Dinî bayram arefeleri ve 28 Ekim öğleden sonra
   yarım gündür (13.00'ten sonra).
2. **Dinî bayram tarihleri**: Diyanet takviminden, kütüphanedeki tabloda.
3. **İdari izin** (Cumhurbaşkanlığı genelgesi, ör. bayramı hafta sonuyla birleştirmek için): yalnızca
   kamu çalışanlarını kapsar. Resmî tatil değildir, yasal süreleri durdurmaz. Bu yüzden
   `iş_günü_ekle` idari izinleri iş günü sayar, `kamuda_iş_günü_ekle` saymaz.

Tablodaki yıllar: **2026, 2027**. Başka bir yıl sorulursa açıklamalı bir çalışma hatası verir.
Yeni bir idari izin açıklandığında ya da Diyanet yeni yılın takvimini yayımladığında kütüphanenin yeni
sürümü çıkar: `eksi al github.com/eksi-dili/tatiller`.

## Kurulum
```
eksi al github.com/eksi-dili/tatiller
```

## Kullanım
```eksi
"github.com/eksi-dili/tatiller" kullan

tatiller.adı("2026-05-27") yazdır                     # Kurban Bayramı 1. gün
tatiller.tatil_mi("2026-04-23") yazdır                # doğru
tatiller.yarım_gün_mü("2026-05-26") yazdır            # doğru
tatiller.idari_izin_mi("2026-05-25") yazdır           # doğru
tatiller.iş_günü_ekle("2026-05-22", 3) yazdır         # 2026-06-01
tatiller.kamuda_iş_günü_ekle("2026-05-22", 3) yazdır  # 2026-06-02
```

| İşlev | Ne yapar |
|---|---|
| `adı(t)` | tatilin ya da yarım günün adı; değilse `""` |
| `tatil_mi(t)` | tam gün resmî tatil mi (arefe yarım gün olduğu için `yanlış`) |
| `yarım_gün_mü(t)` | arefe ya da 28 Ekim mi |
| `idari_izin_mi(t)` | kamuda idari izin mi (tam ya da öğleye kadar) |
| `hafta_sonu_mu(t)`, `gün_adı(t)` | Cumartesi/Pazar mı; "Pazartesi" … "Pazar" |
| `iş_günü_mü(t)` | hafta sonu ve tam gün tatil değilse `doğru` (yarım gün iş günüdür) |
| `kamuda_iş_günü_mü(t)` | ayrıca tam gün idari izin de değilse `doğru` |
| `iş_günü_ekle(t, n)`, `kamuda_iş_günü_ekle(t, n)` | n iş günü sonraki tarih |
| `iş_günü_sayısı(baş, son)` | aradaki iş günleri (başlangıç hariç, bitiş dahil) |
| `yılın_tatilleri(yıl)` | `"2026-05-27 Çarşamba: Kurban Bayramı 1. gün"` biçiminde liste |

Tarihler `"YYYY-AA-GG"` metnidir.

Yasal sürelerde kesin sonuç için ilgili kanunun süre hükümlerine bakın; bu kütüphane yalnızca takvimi hesaplar.

## Testler
```
eksi test tatiller.eksi
```

## Lisans
MIT
