# Toplu ödeme (Bulk Transfer API)

Banka → Garanti BBVA → **Ödeme emirleri**.

## Ödeme emri

1. **Yeni ödeme emri:** etiket, gönderen Garanti hesabı (varsayılan ayardan), ödeme tarihi (boş = bugün; ileri tarih = bankada o gün gerçekleşir, o güne kadar iptal edilebilir).
2. **Satır ekle:**
   - *Ödenmemiş tedarikçi faturaları* — kalan tutar, carinin varsayılan IBAN'ı (cari → Banka hesapları), VKN, açıklama = tedarikçi fatura no;
   - *Ödenmemiş maaşlar* ve *onaylı masraf raporları* — çalışanın banka hesabı (kullanıcı → Banka hesapları);
   - *Serbest satır* — IBAN ya da **kolay adres** (telefon, e-posta, TCKN, VKN, yabancı kimlik), tutar, ödeme amacı.
   IBAN'ı olmayan kaynak seçilemez; aynı kaynak açık başka bir ödeme emrinde olamaz; satır limiti uygulanır.
3. **Doğrula** → toplam limiti kontrol edilir, emir kilitlenir.
4. **Onayla** → *çift onay* açıkken (varsayılan) doğrulayan kullanıcı onaylayamaz.
5. **Bankaya gönder** (onay penceresiyle):
   - *IBAN doğrula* açıksa (varsayılan) VKN/TCKN'si olan her satır `verifyiban` ile kontrol edilir; bir satır eşleşmezse **hiçbir şey gönderilmez**;
   - `paymentTransfer` en çok 100 satırlık parçalarla gönderilir; her satırın `trfUniqueId`'si (6-24 karakter) saklanır;
   - banka isteği reddederse (4xx) satırlar *bekliyor*'a döner, emir *onaylandı*'da kalır — düzeltip yeniden gönderin;
   - bağlantı koparsa / 5xx gelirse satırlar *gönderildi* sayılır, durum sorgusu gerçeği gösterir (çift gönderimi önlemek için para çıkaran çağrılar otomatik tekrarlanmaz).
6. **Durumu sorgula** (ya da zamanlanmış görev *GarantiApiCronTransferStatus*): `transferStatus`.
   - *Ödendi kodları* (varsayılan `0500`) → satır ödendi; *Ödenince Dolibarr'a işle* açıksa kaynak (tedarikçi faturası / maaş / masraf raporu) için gönderen hesabın Dolibarr banka hesabında **ödeme + banka satırı** oluşur, fatura kapanır. Hesap özetinden gelen banka hareketi bu satıra bağlanır.
   - *Başarısız kodları* (bankanın verdiği) → satır başarısız; kaynak yeniden ödenebilir.
   - Diğer kodlar → gönderildi (işlemde).
7. **Gönderileni iptal et:** `cancelPaymentTransfers` (henüz gerçekleşmemiş satırlar).

Emir durumu satırlardan türetilir: tümü ödendi → *Tamamlandı*; başarısız varsa → *Hatalarla tamamlandı*; hepsi iptal → *İptal*.

## Ödeme amacı kodları

`paymentGoal` alanı FAST/EFT ödeme amacı kodudur (01–12, 21). Varsayılanlar: tedarikçi 06, maaş ve masraf 05, diğer 12. Kodların anlamını ve bankanızın beklentisini canlıya geçmeden teyit edin; ayarlardan değiştirilebilir. `paymentType` (I / A) bankanın verdiği değerdir.

## IBAN doğrulama

Cari kartı → Garanti BBVA sekmesi → **IBAN doğrulama**: carinin kayıtlı IBAN'larının VKN/TCKN'ye ait olup olmadığı bankaya sorulur (ödeme yapılmaz). MCP: `garanti_verify_iban`.

## Denetim

Oluşturma, satır ekleme/silme, doğrulama, onay (reddedilen denemeler dahil), gönderim, durum, iptal, IBAN doğrulama ve ödeme kaydı denetim günlüğüne yazılır; ödeme emri kartının altında görünür.
