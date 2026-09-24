# Geliştirme

## Dosya yapısı

```
garantiapi/
├── core/modules/modGarantiApi.class.php     modül tanımı: no 194094, servis sabitleri, sekmeler, menüler, cron, yetkiler (numero*100+n)
├── core/substitutions/functions_garantiapi.lib.php   __GARANTIAPI_VIRTUAL_IBAN__
├── class/
│   ├── garantiapiservices.class.php          servis kaydı: tanımlar, aç/kapa, ayarlar (raw/flag/conf), başlıklar, eksik ayar, erişim testi
│   ├── garantiapiclient.class.php            HTTP/OAuth istemcisi (servis başına), yanıt değerlendirme, denetim kaydı, JWS, test transport'u; hesap özeti çağrıları ve normalleştirme
│   ├── garantiapiaudit.class.php             denetim günlüğü: yazma, maskeleme, sorgu, temizlik
│   ├── garantiapibooking.class.php           ortak kayıt: müşteri/tedarikçi faturası, maaş, masraf raporu ödemesi, uzlaştırma, valör
│   ├── garantiapi.class.php                  hesap özeti servisi: hesaplar, senkronizasyon, bakiyeler, otomatik kayıt, cron
│   ├── garantiapitransaction.class.php       bir hesap hareketi: öneriler ve kayıt
│   ├── garantiapitransfer.class.php          toplu ödeme: ödeme emri (CommonObject) ve satırları, iş akışı, gönderim, durum, iptal, kayıt, cron
│   ├── garantiapivirtualaccount.class.php    sanal hesaplar
│   ├── garantiapirequesttopay.class.php      Ödeme İste talepleri, cron
│   ├── garantiapidirectdebit.class.php       DBS: sözleşmeler, paketler, kalemler, cron
│   ├── actions_garantiapi.class.php          hook 'aimcp'
│   └── mcp/toolgarantiapi.class.php          MCP araçları (yalnız açık servislerin)
├── lib/garantiapi.lib.php, lib/garantiapisetup.lib.php   ekran yardımcıları, ayar formları
├── admin/setup.php, admin/service.php, admin/about.php   genel ayar + servisler, servis ayarları/araçları, hakkında
├── index.php                                 genel bakış
├── transactions.php, card.php, accounts.php, bankaccount.php      hesap özeti
├── transfers.php, transfer_card.php          toplu ödeme
├── vaccounts.php                             sanal hesaplar
├── rtp.php                                   Ödeme İste
├── dbs.php                                   DBS
├── invoice.php, thirdparty.php               müşteri faturası ve cari sekmeleri
├── audit.php                                 denetim günlüğü
├── callback.php                              OAuth Callback URL (herkese açık, yalnız "OK")
├── tests/garantiapi_test.php                 test paketi (CLI)
├── sql/                                      llx_garantiapi_* (+ .key.sql)
└── langs/tr_TR, langs/en_US
```

## Katmanlar

1. **`GarantiApiServices`** — servis tanımları (`all()`): önek, varsayılan API yolu, portal API adları, ayar alanları (tip, varsayılan, zorunluluk). `enabled()`, `conf()`, `flag()`, `raw()` ayarları okur — `getDolGlobalString/Int` kayıtlı "0"ı varsayılana çevirdiği için modül kendi okuyucusunu kullanır. `headers()` servis başlıkları, `missing()` eksik zorunlu ayarlar, `probe()` erişim testi.
2. **`GarantiApiClient`** — `new GarantiApiClient($db, ['service' => …])`: servis yolunu, ayrı kimlik bilgisini ve başlıkları seçer. `request($method, $path, $body, ['action', 'headers', 'sign', 'noretry'])`: yeni token, `x-request-id`, JWS, 429/5xx'te yeniden deneme (para çıkaranlarda `noretry`), üç yanıt biçimini değerlendirme (hesap özeti `returnCode/reasonCode`, open banking `result.returnCode` + `fieldErrors`, Ödeme İste `errorCode/moreInformation`), **her çağrı için denetim satırı**. `setContext()` denetim satırına nesneyi bağlar. `$transport` test kancasıdır.
3. **Servis sınıfları** iş kurallarını, durumları ve kayıtları taşır; banka çağrılarını yalnız istemci üzerinden yapar; her işlemi `GarantiApiAudit` ile yazar; ödemeleri `GarantiApiBooking` ile kaydeder.
4. **Ekranlar ve MCP** servis sınıflarını çağırır; servis kapalıysa `garantiapi_require_service()` sayfayı durdurur.

## Yeni bir Garanti BBVA API'si eklemek

1. `GarantiApiServices::all()`'a servis: `prefix`, `base`, `apis`, `default` 0, `settings` (zorunlular `required`); gerekiyorsa `headers()` ve `probe()`'a dal.
2. `class/garantiapi<ad>.class.php`: istemciyi `GarantiApiServices::client($db, KEY)->setContext(...)` ile al, `request()` çağır, yanıtı `GarantiApiClient::pick()` ile oku; işlemleri `GarantiApiAudit` ile yaz; ödeme gerekiyorsa `GarantiApiBooking`.
3. Tablolar `sql/` altında (`.sql` + `.key.sql`); var olan tabloya kolon: `.key.sql`'e `ALTER TABLE … ADD COLUMN` (tekrarı zararsız).
4. Modül tanımı: servis sabiti `GARANTIAPI_SVC_<PREFIX>` (varsayılan '0'), menü/sekme/cron koşulu `getDolGlobalInt("GARANTIAPI_SVC_<PREFIX>") == 1`, yetkiler `numero*100 + n`.
5. Ekran(lar): `garantiapi_require_service()`, yetki kontrolü, `garantiapi_print_audit()`.
6. MCP: `serviceOf()`, `…Definitions()` ve `executeService()`.
7. Dil anahtarları (tr_TR + en_US): `GarantiApiSvc_<key>`, `GarantiApiSvcDesc_<key>`, `GarantiApiSvcHelp_<key>`, her ayar için `<SABIT>` ve `<SABIT>Help`.
8. Testler: `tests/garantiapi_test.php`'ye bölüm — `$bank->on(METHOD, yol-soneki, yanıtlar|callable)` ile sahte banka, istek gövdesi ve başlıkları `$bank->last()` ile doğrulanır.

## Test

`docs/test.md`. Söz dizimi: `php -l`. Canlı banka: servis sekmesinde **Erişim testi** ve *Hata ayıklama günlüğü* açıkken `dolibarr.log`.

## Kurallar

- Çekirdeğe dokunulmaz; yazma modül tabloları ve çekirdek sınıflarla.
- Kuruluma özgü değer yok (şirket, VKN, IP, anahtar); her davranış ayarda.
- Dolibarr'ın şifreli saklayabildiği alanlar (ör. `societe_rib.iban_prefix`) SQL'de karşılaştırılmaz; `GarantiApiClient::storedIban()` ile çözülür.
- Para çıkaran çağrılar otomatik tekrarlanmaz; 4xx red yerel durumu geri alır, belirsiz sonuç (5xx / bağlantı) durum sorgusuyla netleşir.
- Sürüm: `ChangeLog`, README, `$this->version` → commit/tag → ZIP (`module_garantiapi-x.y.z.zip`, kökte `garantiapi/`) → GitHub Release → DoliStore.
