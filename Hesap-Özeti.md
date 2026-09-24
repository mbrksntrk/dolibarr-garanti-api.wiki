# Kullanım

## Günlük akış

1. Banka → **Garanti BBVA → Hesap hareketleri** (varsayılan filtre: *Bekliyor*).
2. **Şimdi çek** ile yeni hareketleri alın (ya da zamanlanmış görev çeker).
3. Her hareketi işleyin — satırdaki göz simgesi hareket kartını açar.
4. Hesaplar ekranında **Fark** sütunu 0 ise Dolibarr bakiyesi bankayla eşittir.

## Hareket kartı

Üstte bankadan gelen tüm bilgiler: tarih, valör, tutar ve yön, işlem sonrası bakiye, açıklama, EFT açıklaması / dekont / DTS metinleri, işlem ve sınıflandırma kodu, karşı taraf adı, VKN/TCKN, IBAN; altta zenginleştirme tablosu ve ham veri.

Altında dört seçenek, önerilerle:

### 1. Dolibarr'daki banka satırına bağla
Aynı hesapta, **aynı tutarda** ve ± *tolerans* gün içinde, henüz başka harekete bağlanmamış satırlar. Hareket Dolibarr'a daha önce elle girildiyse (ör. fatura ödemesi kasıtlı olarak Dolibarr'dan kaydedildiyse) **bağlayın** — ikinci bir kayıt oluşmaz. Eşleşen satır varken diğer seçenekler için uyarı gösterilir.

### 2. Tahsilat / ödeme kaydet
- Gelen para → açık **müşteri faturaları**; giden para → açık **tedarikçi faturaları**.
- Bulunma yolları: karşı tarafın VKN/TCKN'si (cari Prof ID 1/2 ya da KDV no), IBAN'ı (cari banka bilgileri), açıklamadaki **fatura no** (Dolibarr ref ya da müşteri/tedarikçi ref), ya da **tam tutar**.
- *Kalan* hareket tutarına eşitse ✔ işareti. Kısmi ödeme desteklenir; hareket tutarı kalan tutardan büyükse kayıt reddedilir.
- Listede yoksa **Başka bir fatura (no)** alanına fatura numarasını yazın.
- Sonuç: Dolibarr ödemesi + banka satırı (valör tarihiyle), fatura tamamen ödendiyse kapanır.

Cari bulunamadıysa kartın sağındaki **Cari** alanından elle seçin; o carinin faturaları önerilere gelir.

### 3. Çeşitli ödeme
Masraf, komisyon, BSMV, faiz, vergi, kendi hesaplar arası virman gibi faturasız hareketler. Etiket (varsayılan: banka açıklaması), **muhasebe hesabı** (muhasebe modülü açıksa listeden), alt hesap, banka işlem kategorisi. Dolibarr'ın *Çeşitli ödemeler* kaydı ve banka satırı oluşur.

### 4. Yoksay
Dolibarr'a işlenmeyecek hareketler için, isteğe bağlı gerekçeyle.

İşlenmiş ya da yoksayılmış hareketi **Yeniden aç** ile *Bekliyor*'a alabilirsiniz; oluşturulan Dolibarr kaydı silinmez — yanlışsa Dolibarr'dan silin.

## Toplu işlemler

Listede hareketleri seçin:
- **Otomatik eşleştir:** her hareket için yalnız kesin durumda işlem yapılır — tek ve aynı gün banka satırı varsa bağlanır; yoksa VKN/TCKN ile tek cari ve kalan tutarı hareket tutarına eşit tek açık fatura varsa ödeme kaydedilir. Diğerleri *Bekliyor* kalır.
- **Yoksay.**

## Otomatik kayıt

Ayarlarda *Otomatik bağla* ve/veya *Otomatik tahsilat/ödeme* açıksa aynı kurallar her senkronizasyonda yeni hareketlere uygulanır. Eşleşen bir banka satırı varken hiçbir zaman ödeme oluşturulmaz.

## Banka uzlaştırması

*Banka uzlaştırması yap* açıksa (varsayılan), bağlanan ya da oluşturulan her banka satırı **uzlaştırıldı** işaretlenir ve hesap özeti no verilir (varsayılan `Ym` → `202609`). Dolibarr'ın *Banka → Hesap özetleri* ekranında aylık özet olarak görünür.

## Bakiyeler

- **Hesaplar ve bakiyeler:** banka bakiyesi, kullanılabilir bakiye, bloke tutar, kredi limiti, Dolibarr bakiyesi, fark, bekleyen hareket sayısı.
- Dolibarr banka hesabı kartı → **Garanti BBVA** sekmesi: aynı karşılaştırma ve son 20 hareket.
- Fark 0 değilse: bekleyen hareketler, yoksayılan hareketler, Dolibarr'a elle girilip bankaya düşmemiş kayıtlar ya da açılış bakiyesi farkı olabilir.
