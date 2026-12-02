# 07 Bağlam ve konum

[Prompt, bağlam ve dikkat eksikliği](https://mfurkan.dev/yazilar/prompt-baglam-dikkat/) yazısının verisi.

Uzun bir belgeye eklenen cümlelerin yeri, belgenin uzunluğu ve sorunun yeri ile dili değiştirildiğinde
modellerin aranan bilgiyi ne kadar bulduğu ölçüldü. İki ölçüm var.

| Klasör | Ölçüm |
| --- | --- |
| `kolay` | Aranan cümle sorunun kelimelerini ve şirket adını taşır. Beş model. |
| `zor` | Aranan cümle sorunun kelimelerini taşımaz, şirket yalnız rolüyle anılır, 25 yanıltıcı kayıt vardır. |

Her klasörde aynı dosyalar bulunur.

| Dosya | İçerik |
| --- | --- |
| `nasil-olculdu.md` | Yöntem |
| `ozet.json` | Bütün tablolar ve belirsizlik aralıkları |
| `sonuclar.jsonl` | Her soru için bir satır. Metin ve model cevabı yoktur. |
| `sablonlar.json` | Eklenen cümlelerin ve soruların kalıpları |
| `kos.py` | Belgeyi kuran, soruyu soran ve puanlayan betik |

## Puanlama kuralı

Dosyalar 30 Kasım 2026'da benimsenen hüküm kuralıyla üretildi. Birden çok değer anan bir cevap, başı (ilk satır
ya da ilk parantezden önceki kısım) yalnız doğru değeri taşıyor ve "metinde yok" demiyorsa doğru sayılır.
İlk kuralda bu cevaplar yanlış sayılıyordu. Bütün tabloların ilk kuralla ve değer anma kuralıyla hesaplanmış
hali `ozet.json` içinde `kati_kural` ve `esnek_kural` alanlarında, her sorunun öbür iki kuraldaki sınıfı
`sonuclar.jsonl` içinde `sinif_kati` ve `sinif_esnek` alanlarında durur. Kural değişikliği yalnız `zor`
ölçümünü etkiler. Fark en çok Claude Opus 5.5 ve iki GLM satırında görülür.

Karar metinleri paylaşılmıyor. Şirket adları uydurmadır.
