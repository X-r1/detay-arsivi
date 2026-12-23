# Detay arşivi

**Canlı site:** https://x-r1.github.io/detay-arsivi/

Mimari detay kütüphanesi: duvar, çatı, döşeme, bodrum, kapı, pencere, merdiven, balkon ve çelik birleşim detaylarını tarama işaretli kesit çizimleri, numaralı katman/parça listeleri, toplam kalınlıklar ve yaklaşık U değerleriyle gösteren tek sayfalık bir web sitesi.

## Özellikler

- 84 detay: katman kesitleri ve birleşim detayları (denizlik, lento, parapet, süzgeç, eşik, merdiven mesnedi, bulonlu çelik birleşimler vb.)
- Arama, kategori, ölçek ve tür süzgeçleri; kalınlık ve U değerine göre sıralama
- Detay penceresinde katman vurgulama, katman listesini ve çizimin SVG kodunu kopyalama
- Favoriler (tarayıcıda saklanır)
- Bölge seçimi: taramalar seçilen ülkenin standardına göre çizilir. Türkiye (TS 5319), Birleşik Krallık (BS 1192-3), Rusya/BDT (ГОСТ 2.306-68), Çin (GB/T 50001-2017), Güney Kore (KS F 1501), Japonya (JIS A 0150), Uluslararası (ISO 128-3 genel tarama) ve ABD (yaygın gösterim)
- Dil seçimi: Türkçe ve İngilizce, tüm içerik dahil (`en.js`)
- Lejantta her malzemenin seçili bölgedeki standart kodu ve λ değeri

## Kullanım

Derleme gerekmez; `index.html` dosyasını tarayıcıda açmak yeterli. GitHub Pages ile `main` dalının kökünden yayınlanır.

## Kaynaklar

- TSE (1997), TS 5319 Teknik resim – Taramalar – Kesit yüzeyinin ve malzemenin gösterilişi
- BSI (1987), BS 1192-3 Construction drawing practice – Symbols and other graphic conventions
- Durum (Aralık 2026): TS 5319:1997 TSE'de yürürlükte. BS 1192-3:1987 yürürlükten kalktı; yalnız TS 5319'da olmayan malzemeler için kullanıldı. Güncel uluslararası karşılık ISO 7519:2025 (Ek B).
- Taramalar, İTÜ MIM 244 “Mimari Teknik Çizim İlkeleri” ders notunda (Dr. Ecem Edis) yeniden basılan şekillerden okunmuştur.

- ГОСТ 2.306-68: https://meganorm.ru/Data2/1/4294852/4294852121.htm
- GB/T 50001-2017 表9.2.1: https://gf.cabr-fire.com/article-45654.htm
- KS F 1501:2010 부표 4: https://www.standard.go.kr/KSCI/standardIntro/getStandardSearchView.do?ksNo=KSF1501
- JIS A 0150 tabanlı 材料構造表示記号 (佐賀県 別記6): https://www.pref.saga.lg.jp/kiji00369014/3_69014_389507_up_y6tvgkpv.pdf
- ABD için resmî tablolar (NCS, Architectural Graphic Standards) ücretli olduğundan doğrulanamadı; yaygın gösterim kullanıldı. Avustralya (AS 1100.301) ve Almanya (DIN 1356-1) ücretli olduğu için eklenmedi.

## Not

Katman kalınlıkları, λ değerleri ve uygulama notları tipik örnek değerlerdir. Uygulamada proje hesabı, üretici verisi ve yürürlükteki yönetmeliklere (ör. TS 825) göre doğrulanmalıdır. Çizimler şematiktir ve ekranda ölçeksizdir.

## Pafta araçları

- **İlgili detaylar:** Her paftanın altında etiket ve başlık benzerliğine göre ilgili detaylar listelenir.
- **Sade görünüm (1:20):** Bulon, vida, conta, donatı ve çok ince parçalar gizlenir; ayar tarayıcıda hatırlanır.
- **Malzeme listesi (yaklaşık):** Parça çizimlerinde 1 m boy için kesit alanı ve hacim, katman kesitlerinde 1 m² için hacim; CSV olarak indirilebilir.
- **Yazdır / PDF:** Antetli A4 yatay çıktı (başlık, pafta no, ölçek, standart, tarih). Tarayıcının "PDF olarak kaydet" seçeneğiyle PDF alınır.
- **DXF indir:** Çizim, her malzeme ayrı katmanda ve mm biriminde DXF (R12) olarak iner; AutoCAD, BricsCAD, LibreCAD ve QCAD ile açılır. Ölçü zincirleri ve taramalar aktarılmaz.

## Kategoriler

Duvar, Çatı, Döşeme, Bodrum, Pencere, Kapı, Merdiven, Balkon, Çelik, Ahşap, Yangın, Engelsiz erişim, Islak hacim, Peyzaj, Derz ve deprem, Betonarme, Akustik, Havuz, Asansör ve şaft, İç mekân — toplam 166 detay.
