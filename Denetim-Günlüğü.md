# Denetim günlüğü

Banka → Garanti BBVA → **Denetim günlüğü** (yetki: *Denetim günlüğünü görüntüle*). Tablo: `llx_garantiapi_audit`; kayıtlar değiştirilmez, yalnız saklama süresi dolunca silinir.

## Ne yazılır

| Tür | İçerik |
|---|---|
| **API** (her HTTP çağrısı) | servis, yöntem, uç nokta, HTTP kodu, başarı, süre (ms), bankaya gönderilen `x-request-id`, **maskeli** istek ve yanıt gövdesi, hata metni, ilgili nesne (ödeme emri, talep, fatura…), tutar |
| **İşlem** | hesap özeti: bağlama / fatura ödemesi / çeşitli ödeme / yoksay / yeniden aç, hesap ekleme-eşleme-silme, Dolibarr banka hesabı oluşturma; toplu ödeme: oluşturma, satır ekleme/silme, doğrulama, onay (**reddedilen çift onay denemeleri dahil**), gönderim, durum, iptal, IBAN doğrulama, ödeme kaydı; sanal hesap: eşitleme, oluşturma, ad değişikliği, kapatma, atama; Ödeme İste: oluşturma, gönderim, durum değişimi, iptal, tahsilat; DBS: sözleşme, ADD/MOD/DEL, tahsilat, kayıt; ayar değişiklikleri (secret değerleri yazılmaz), erişim testleri, anahtar üretimi, dışa aktarma |

Her satırda tarih (saniye), kullanıcı ve IP (komut satırında `cli`) vardır. Başarısız token alma denemeleri de yazılır.

## Maskeleme

`client_secret`, `access_token`, `consentId`, `hashCode`, `X-JWS-Signature`, `Bearer …` ve modülün bildiği secret değerleri (Shared Secret, consent) günlüğe açık yazılmaz. IBAN, tutar ve alıcı adları denetim için açık kalır.

## Ekran

- Filtreler: tarih aralığı, kullanıcı, servis, tür (API / işlem), işlem adı, başarı, nesne tipi + no, serbest arama (uç nokta, referans, mesaj, istek kimliği).
- Satır detayı: tüm alanlar ve biçimlendirilmiş maskeli istek / yanıt.
- **CSV dışa aktarma** (filtreye göre; dışa aktarma da günlüğe yazılır).
- Ödeme emri, fatura ve cari kartlarının altında o nesnenin **işlem geçmişi**.

Ayar değişiklikleri ayrıca Dolibarr'ın güvenlik olayları günlüğüne (`GARANTIAPI_SETUP`) yazılır.

## Saklama

`GARANTIAPI_AUDIT_KEEP_DAYS` (varsayılan 3650 gün; 0 = sınırsız). Temizlik toplu ödeme zamanlanmış görevinde yapılır. Yasal saklama sürenize göre ayarlayın.
