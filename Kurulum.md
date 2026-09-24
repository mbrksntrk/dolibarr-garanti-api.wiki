# Kurulum

## 1. Modülü yükleyin

- **ZIP ile:** [Releases](https://github.com/mbrksntrk/dolibarr-garanti-api/releases) sayfasından `module_garantiapi-x.y.z.zip` → Dolibarr: Kurulum → Modüller → **Harici modül yükle**.
- **Elle:** depo içeriğini `htdocs/custom/garantiapi/` altına kopyalayın.

Kurulum → Modüller → *Finansal modüller* → **Garanti BBVA API** → aktif edin. Bankalar modülü açık olmalı.

**Yetkiler** (Kullanıcılar → yetkiler → Garanti BBVA API): servis başına görüntüle / yaz; toplu ödemede hazırla, onayla, gönder ayrı; denetim günlüğü ayrı — tablo: `servisler.md`.

## 2. Garanti BBVA Developer Portal

1. [developers.garantibbva.com.tr](https://developers.garantibbva.com.tr) üzerinde kullanıcı oluşturun; e-postadaki aktivasyon bağlantısını açın.
2. **Manage → Applications → Add Application:** ad verin, **APIs** sekmesinde izin alacağınız API'ler için **Access**'i açın: *Account Information* ve *Account Transactions* (hesap özeti), *Bulk Transfer API* (toplu ödeme), *Virtual Account API* (sanal hesap), *Corporate Payment Request* (Ödeme İste), *Direct Collection API* (DBS).
3. **Key Overview → Add Key:**

   | Alan | Değer |
   |---|---|
   | Callback/Redirect URL(s) | `https://<dolibarr-adresiniz>/custom/garantiapi/callback.php` (modül ayar sayfasında gri yazılı değer) |
   | Scope | `oob` |
   | Type | Confidential |

4. Kaydedince **API Key (Client ID)** ve **Shared Secret (Client Secret)** görünür. Anahtar bir süre *Pending approval* durumunda kalabilir; bu sürede token isteği `401 invalid_client` döner.

> **Redirect URI neden gerekli?** Bu API'ler OAuth *client credentials* akışını kullanır: token, token isteğinin yanıtında gelir; bankanın bu adrese bir şey göndermesi gerekmez. Ancak token isteğindeki `redirect_uri` portaldakiyle **birebir** aynı olmalıdır. `callback.php` herkese açık, yalnız `OK` döndüren ve hiçbir şey saklamayan bir sayfadır. Portala başka bir adres yazdıysanız, ayarlardaki **Redirect URI** alanına aynısını girin.

## 3. Kurumsal İnternet — Elektronik Hesap Özeti başvurusu

1. Garanti BBVA Kurumsal İnternet'te **Elektronik Hesap Özeti** başvurusunu açın.
2. Developer Portal'daki **API Key**'i girin.
3. Hesapları seçin (tümü ya da belirli hesaplar) ve **tüm hareket tiplerini** işaretleyin (eksik tip seçilirse o hareketler gelmez).
4. Başvuru sonunda verilen **tanım numarası = consent_id**'dir (ör. `8768beb1-1100-50ce-8a6d-8c0d5fb17da3`).

## 4. Servisleri açın

Modül ayarlarında **Servisler** tablosundan bankadan izin aldığınız servisleri işaretleyin (hesap özeti varsayılan açık). Açılan her servisin sekmesine bankanın verdiği ürün bilgilerini girin ve **Erişim testi** yapın. Ayrıntı: `servisler.md`, `toplu-odeme.md`, `sanal-hesap.md`, `odeme-iste.md`, `dbs.md`.

## 4a. Hesap özeti ayarları

Kurulum → Modüller → Garanti BBVA API → ⚙:

1. Genel sekme: **API Key**, **Shared Secret** (şifreli saklanır, bir daha gösterilmez); portalda farklı bir adres kayıtlıysa **Redirect URI**. Hesap özeti sekmesi: **Consent ID**.
2. **Kaydet** → **Erişim testi**: token, son 24 saatin hareketleri ve kayıtlı hesapların bakiyesi denenir; her adımın sonucu gösterilir.
3. **Şimdi çek**: ilk çekim son 30 günü (ayarlanabilir) alır ve hesapları otomatik bulur. Daha eski dönem için sayfadaki **tarih aralığı** formunu kullanın.

## 5. Hesapları eşleyin

Banka → **Garanti BBVA → Hesaplar ve bakiyeler**:

- Her Garanti hesabını bir Dolibarr banka hesabıyla eşleyin (IBAN'ı aynı olan hesap otomatik eşlenir).
- Dolibarr'da hesap yoksa **Dolibarr banka hesabı oluştur**: IBAN, şube, BIC, para birimi doldurulur; açılış bakiyesi, kayıtlı ilk hareketten önceki bakiye olarak hesaplanır (hiç hareket yoksa güncel bakiye).
- İzlemek istemediğiniz hesabı **pasif** yapın; hareketleri saklanmaz.

## 6. Zamanlanmış görevler (isteğe bağlı)

Kurulum → Zamanlanmış görevler: **GarantiApiCronSync** (hesap özeti, saatlik), **GarantiApiCronTransferStatus** (toplu ödeme durumu, saatlik), **GarantiApiCronRequestToPay** (Ödeme İste durumu, saatlik), **GarantiApiCronDirectDebit** (DBS tahsilatı, günlük). Hepsi varsayılan kapalıdır ve servis kapalıyken hiçbir şey yapmaz. Otomatik kayıt kuralları açıksa, kayıtlar ayarlardaki *Otomatik kayıt kullanıcısı* adına oluşturulur. Dolibarr cron'unun sunucuda çalıştığından emin olun (`scripts/cron/cron_run_jobs.php` ya da web cron).

## Kaldırma

Modülü kapatmak tabloları silmez; hareketler ve eşlemeler korunur. Oluşturulan Dolibarr ödemeleri, çeşitli ödemeler ve banka satırları Dolibarr'ın kendi kayıtlarıdır, modül kapatılsa da kalır.
