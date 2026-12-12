# 🎙️ Uygulamalı Eğitimler Sesli Asistanı

Atatürk Üniversitesi **Uygulamalı Eğitimler Yönergesi** (14.01.2022) hakkındaki soruları sesli olarak yanıtlayan bir yapay zeka danışmanı. Öğrenciler staj süresi, devamsızlık, haftalık rapor ve ücret hakları gibi konuları yönergeyi okumadan, konuşarak sorabiliyor.

**▶ [Canlı demo](https://semihkytz.github.io/Yapay-Zeka-Sesli-Asistan-/)**: sağ alttaki "Start a call" butonuna basıp mikrofona izin verin.

![Asistan sayfası](docs/ekran.png)

## Nasıl çalışıyor?

- Sesli görüşme [ElevenLabs Conversational AI](https://elevenlabs.io/conversational-ai) ajanıyla yapılıyor. Ajanın bilgi tabanına yönerge metni yüklendi ve sistem talimatı yalnızca bu yönergeye dayanarak cevap verecek şekilde yazıldı.
- Sayfa tek bir `index.html` dosyası: sık sorulan dört konuyu özetleyen kartlar ve ElevenLabs widget'ı. Sunucu ya da API anahtarı gerekmiyor; ajan kimliği herkese açık bir kimlik.
- GitHub Pages üzerinde yayınlanıyor.

## Yerelde açmak

```bash
git clone https://github.com/Semihkytz/Yapay-Zeka-Sesli-Asistan-.git
cd Yapay-Zeka-Sesli-Asistan-
python -m http.server 8000   # sonra http://localhost:8000
```

Mikrofon izni için sayfanın `localhost` ya da `https` üzerinden açılması gerekir.

## Not

Bu proje bir öğrenci çalışmasıdır, üniversitenin resmî bir hizmeti değildir. Kesin bilgi için yönergenin kendisine ve bölüm staj komisyonuna başvurun.

## Lisans

[MIT](LICENSE)
