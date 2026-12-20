# TrainerList

Spor yapmak isteyenleri kişisel antrenörlerle buluşturan bir web platformu. Dokuz Eylül Üniversitesi YBS3023 Bilişim Sistemleri Analizi ve Tasarımı dersi için **Rekk Sporcu Ürünleri** adına geliştirdik.

**▶ Sunumu izle:** [berenarda.github.io/TrainerList-Proje](https://berenarda.github.io/TrainerList-Proje/)

**Canlı site:** [trainer-list.vercel.app](https://trainer-list.vercel.app)

![TrainerList ana sayfa](ekran-goruntuleri/ana-sayfa.png)

## Proje hakkında

Fikir firmadan geldi. Firma Kuzey Amerika'da da faaliyet gösterdiği için uygulama Kanada pazarına göre hazırlandı: ana dil İngilizce (ikinci dil Türkçe), Kanada eyaletleri, saat dilimleri ve CAD fiyatlar.

Firma bu uygulamayı daha önce kendisi geliştirmeyi denemiş ve karşılaştığı sorunları raporlamıştı. Bu rapordaki iki ana sorunu çözerek başladık:

- **Konum eşleşmesi:** Toronto'daki eğitmen Vancouver aramasında çıkıyordu. Artık eyalet zorunlu, şehir eyaletin listesinden seçiliyor.
- **Filtreler:** Doğru sonuç vermiyordu. Artık her değer sunucuda doğrulanıyor, arama doğrudan veritabanında yapılıyor.

## Neler yapılabiliyor?

- **Öğrenci:** eğitmen arar, ders isteği gönderir, favoriye ekler, yorum yazar
- **Eğitmen:** belgeyle başvurur, ders ve seans açar, istekleri kabul ya da reddeder
- **Yönetici:** başvuruları ve belgeleri onaylar, yorumları yönetir, raporları görür

Bunların yanında hesap silme, çevrimiçi ders bağlantısı ve çakışan derslere karşı kontrol de var.

| Eğitmen arama | Eğitmen profili | Yönetici paneli |
|---|---|---|
| ![](ekran-goruntuleri/egitmen-arama.png) | ![](ekran-goruntuleri/egitmen-profili.png) | ![](ekran-goruntuleri/yonetici-paneli.png) |

## Teknolojiler

Next.js 15 · React 19 · TypeScript · Tailwind CSS · Recharts · Supabase (PostgreSQL, Auth, Storage) · Vercel · GitHub Actions

Bazı rakamlar: 19 tablo (hepsinde satır düzeyinde güvenlik), 22 migration, 65 geliştirme fazı, 1.600+ otomatik test. Veritabanı şeması: [veritabani-semasi.png](ekran-goruntuleri/veritabani-semasi.png)

## Belgeler

- [Detaylı proje raporu](belgeler/TrainerList_Detayli_Proje_Raporu.pdf)
- [Sunum (PDF)](belgeler/TrainerList_Sunum.pdf)
- [Animasyonlu sunum](https://berenarda.github.io/TrainerList-Proje/): tarayıcıda açılır

Firma, değerlendirme raporunda uygulamanın beklentilerini **karşıladığını** belirtti.

## Ekip

- **Beren Arda Mavituna**: takım lideri, veritabanı ve backend
- **Mehmet Tunahan Kandaz**: frontend, backend ve test
- **Eren Utaş**: arayüz tasarımı ve backend

Öğretim üyesi: Prof. Dr. Yılmaz Gökşen

> Uygulamadaki eğitmenler ve içerikler test amaçlı demo verileridir. Kaynak kod ayrı ve gizli bir repoda tutuluyor.
