# DBS — Doğrudan Borçlandırma Sistemi (Direct Collection API)

Bayi ağıyla çalışan şirketler için: bayinin bankasında tanımlı DBS limiti karşılığında şirket, bayiye kestiği faturaları bankaya bildirir; banka vadede tutarı bayiden tahsil edip şirkete aktarır.

## Ayarlar

Enrollment ID, Product ID, domain kodu (varsayılan `SELF`), (TPP kodu), **tahsilat hesabı** (DBS tahsilatlarının geldiği Garanti hesabı; Dolibarr banka hesabına eşli), varsayılan bölge kodu, transfer tipi (`A`), fatura tipi (`SATIS`), paket boyutu, **hash kuralı**, tahsil edildi / başarısız kodları.

**Hash kodu:** bankanın tanımında `hashCode` alanının nasıl üretileceği yazmıyor. Modül şablonla üretir: yer tutucular `{contractId} {regionCode} {invoiceNumber} {invoiceDate} {dueDate} {amount} {currency} {transferUniqueId}` → base64(SHA-256), anahtar girilmişse base64(HMAC-SHA256). `none` = hash gönderme. **Kuralı bankayla teyit edin.**

## Sözleşmeler

Cari kartı → Garanti BBVA sekmesi → **DBS sözleşmesi**: sözleşme no, bölge kodu, aktif. **Limitleri sorgula** (`contractstatus`) → limit, kullanılabilir limit, bekleyen faturalar. Banka → Garanti BBVA → DBS ekranında tüm sözleşmeler ve toplu limit sorgusu.

## Fatura gönderme

- Banka → Garanti BBVA → **DBS** → *Gönderilmeyi bekleyen faturalar*: aktif sözleşmesi olan carilerin açık faturaları → seçip **DBS'ye gönder**.
- Ya da müşteri faturası → Garanti BBVA sekmesi → **DBS'ye gönder**.

Gönderim bir **paket** (batch) olarak yapılır: `batchheader` (ADD) → her paket için `batchdetail` (sözleşme + fatura no, fatura tarihi, vade = faturanın son ödeme tarihi, kalan tutar, para birimi, hash) → `batchtrailer`. Paket kimliği Dolibarr'daki paket numarasıdır (DBS-n). Başlık reddedilirse paket *hata* olur, hiçbir fatura gönderilmiş sayılmaz.

Gönderilmiş bir fatura için:
- **Tutar/vadeyi güncelle (MOD)** — aynı transfer kimliğiyle yeni tutar ve vade;
- **DBS'den geri çek (DEL)** — onay penceresiyle.

## Tahsilat

**Durumu sorgula** (`transferstatus`) ya da zamanlanmış görev *GarantiApiCronDirectDebit* (günlük): *tahsil edildi kodu* (varsayılan `0700`) gelince fatura için tahsilat hesabının Dolibarr banka hesabında tahsilat + banka satırı oluşur, fatura kapanır. *Başarısız kodları* satırı başarısız yapar; fatura yeniden gönderilebilir.
