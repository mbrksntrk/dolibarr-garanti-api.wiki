# Ayarlar

Kurulum → Modüller → Garanti BBVA API → ⚙. Tüm değerler `llx_const` içinde, şirket (entity) bazında. Secret'lar ve özel anahtar `dolEncrypt` ile şifreli; boş bırakılan secret alanı mevcut değeri korur, "Sil" ile temizlenir. Her değişiklik denetim günlüğüne ve Dolibarr güvenlik olaylarına yazılır (secret değerleri yazılmaz).

## Genel sekme

### Servisler

| Sabit | Varsayılan |
|---|---|
| `GARANTIAPI_SVC_STATEMENT` hesap özeti | 1 |
| `GARANTIAPI_SVC_BT` toplu ödeme | 0 |
| `GARANTIAPI_SVC_VA` sanal hesap | 0 |
| `GARANTIAPI_SVC_RTP` Ödeme İste | 0 |
| `GARANTIAPI_SVC_DBS` DBS | 0 |

Ayrıntı: `docs/servisler.md`.

### Bağlantı (tüm servislerde ortak)

| Ayar | Sabit | Varsayılan | Açıklama |
|---|---|---|---|
| API Key | `GARANTIAPI_CLIENT_ID` | — | Developer Portal → Key Overview → API Key (Client ID) |
| Shared Secret | `GARANTIAPI_CLIENT_SECRET` | — | şifreli |
| Redirect URI | `GARANTIAPI_REDIRECT_URI` | modülün `callback.php` adresi | Portaldaki Callback URL ile birebir aynı |
| Scope | `GARANTIAPI_SCOPE` | `oob` | |
| API sunucusu | `GARANTIAPI_BASE_URL` | `https://apis.garantibbva.com.tr` | yalnız https |
| HTTP zaman aşımı | `GARANTIAPI_TIMEOUT` | 60 sn | |
| Hata ayıklama günlüğü | `GARANTIAPI_DEBUG` | kapalı | istek/yanıt `dolibarr.log`'a (maskeli) |

### Eşleştirme ve kayıt (tüm servislerde ortak)

| Ayar | Sabit | Varsayılan |
|---|---|---|
| Ödeme türü | `GARANTIAPI_PAYMENT_MODE` | `VIR` |
| Banka uzlaştırması yap | `GARANTIAPI_RECONCILE` | açık |
| Hesap özeti no biçimi | `GARANTIAPI_STATEMENT_FORMAT` | `Ym` |
| Otomatik kayıt kullanıcısı | `GARANTIAPI_CRON_USER_ID` | 1 |

### Denetim ve günlükler

| Ayar | Sabit | Varsayılan |
|---|---|---|
| Denetim günlüğü saklama | `GARANTIAPI_AUDIT_KEEP_DAYS` | 3650 gün (0 = sınırsız) |
| Senkronizasyon çalışma günlüğü | `GARANTIAPI_LOG_KEEP_DAYS` | 90 gün |

## Servis sekmeleri

Her açık servisin sekmesinde kendi ayarları, **Gelişmiş** bölümü (`GARANTIAPI_<ÖNEK>_BASE_PATH`, `…_CLIENT_ID`, `…_CLIENT_SECRET`) ve **Erişim testi** vardır. Önekler: `STATEMENT`, `BT`, `VA`, `RTP`, `DBS`.

### Hesap özeti

| Ayar | Sabit | Varsayılan |
|---|---|---|
| Consent ID | `GARANTIAPI_CONSENT_ID` | — (zorunlu) |
| İlk senkronizasyon | `GARANTIAPI_INITIAL_DAYS` | 30 gün |
| Tekrar okuma payı | `GARANTIAPI_OVERLAP_HOURS` | 48 saat |
| Sayfa boyutu | `GARANTIAPI_PAGE_SIZE` | 500 |
| Bakiyeleri de güncelle | `GARANTIAPI_SYNC_BALANCES` | açık |
| Banka satırı tarih toleransı | `GARANTIAPI_MATCH_DAYS` | 3 gün |
| Otomatik bağla | `GARANTIAPI_AUTO_LINK` | kapalı |
| Otomatik tahsilat/ödeme | `GARANTIAPI_AUTO_PAY` | kapalı |

Araçlar: şimdi çek, tarih aralığı çek, imleci sıfırla (`GARANTIAPI_SYNC_CURSOR`), çalışma günlüğü.

### Diğer servisler

- Toplu ödeme — `docs/toplu-odeme.md` (`GARANTIAPI_BT_*`)
- Sanal hesap — `docs/sanal-hesap.md` (`GARANTIAPI_VA_*`)
- Ödeme İste — `docs/odeme-iste.md` (`GARANTIAPI_RTP_*`)
- DBS — `docs/dbs.md` (`GARANTIAPI_DBS_*`)

Her ayarın açıklaması ekranda alanın yanında yazar.
