# Servisler ve izinler

Garanti BBVA'da her API ayrı bir izindir: Developer Portal'da uygulamanıza o API için **Access** açılır ve çoğu için bankada ayrıca bir **ürün / sözleşme** tanımlanır (enrollment, product, üye işyeri kodu, DBS sözleşmesi…). Modül bu yüzden servis servis çalışır.

| Servis | Sabit | Portal API'si | Bankadan alınacak |
|---|---|---|---|
| Hesap özeti | `GARANTIAPI_SVC_STATEMENT` (varsayılan açık) | Account Information, Account Transactions | Kurumsal İnternet EHO başvurusu → **consent_id** |
| Toplu ödeme | `GARANTIAPI_SVC_BT` | Bulk Transfer API | **Enrollment ID**, **Product ID**, (TPP kodu), ödeme tipi, durum kodları |
| Sanal hesap | `GARANTIAPI_SVC_VA` | Virtual Account API | **Enrollment ID**, **Product ID**, ana hesap |
| Ödeme İste | `GARANTIAPI_SVC_RTP` | Corporate Payment Request | **Üye işyeri kodu**, imza anahtarının bankaya tanıtılması, akış tipi / ödeme amacı / MCC |
| DBS | `GARANTIAPI_SVC_DBS` | Direct Collection API | **Enrollment ID**, **Product ID**, domain kodu, bayi sözleşme numaraları, hash kuralı |

## Açma

Kurulum → Modüller → Garanti BBVA API → ⚙ → **Servisler** tablosunda izin aldığınız servisleri işaretleyin → **Kaydet**. Açık her servis için ayar sayfasında bir sekme belirir; ürün bilgilerini oraya girin ve **Erişim testi**ni çalıştırın:

- token alınır, sonra servise zararsız bir çağrı yapılır (IBAN doğrulama, sanal hesap listesi, var olmayan bir Ödeme İste sorgusu, var olmayan bir DBS sözleşmesi);
- **401/403** → o API için izin yok (portalda Access ya da banka ürün tanımı eksik);
- 200 ya da iş kuralı hatası (400/404) → izin var.

Kapalı servisin menüsü, cari/fatura sekmesi, zamanlanmış görevi ve MCP aracı görünmez; sayfaları doğrudan açılmaya çalışılırsa "servis kapalı" hatası verir. Servisi kapatmak verileri silmez.

## Kimlik bilgileri

API Key / Shared Secret tüm servislerde ortaktır. Banka bir servis için ayrı uygulama anahtarı verdiyse o servisin **Gelişmiş** bölümüne ayrı API Key / Shared Secret girilir; API yolu da buradan değiştirilebilir. Hepsi şifreli saklanır.

## Yetkiler

| Yetki | Kod |
|---|---|
| Hesap özeti: görüntüle / bankadan çek / eşleştir ve işle | `read` / `sync` / `write` |
| Garanti hesap eşlemelerini yönet | `setup` |
| Toplu ödeme: görüntüle / hazırla ve doğrula / onayla / gönder ve iptal et | `transfer->read` / `write` / `approve` / `send` |
| Sanal hesap: görüntüle / yönet | `vaccount->read` / `write` |
| Ödeme İste: görüntüle / gönder ve iptal et | `rtp->read` / `write` |
| DBS: görüntüle / sözleşme ve gönderim | `dbs->read` / `write` |
| Denetim günlüğünü görüntüle | `audit->read` |

Ödeme kaydı yapan işlemler ayrıca Dolibarr'ın kendi fatura ödeme / banka yetkilerini de kontrol eder.

## Hesaplar

Toplu ödeme (gönderen), sanal hesap (ana hesap), Ödeme İste (alacaklı) ve DBS (tahsilat) birer **Garanti hesabı** seçer. Hesaplar **Banka → Garanti BBVA → Hesaplar ve bakiyeler** ekranında IBAN ile eklenir (hesap özeti açıksa otomatik bulunur) ve ödemelerin kaydı için bir Dolibarr banka hesabına eşlenir.
