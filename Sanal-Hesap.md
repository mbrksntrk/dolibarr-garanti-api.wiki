# Sanal hesap (Virtual Account API)

Her müşteriye ayrı bir IBAN verilir; bu IBAN'a gelen para ana hesaba geçer. Modül bu parayı **hangi müşterinin gönderdiğini açıklamaya ya da VKN'ye bakmadan kesin olarak bilir**.

## Ayarlar

Enrollment ID, Product ID (sanal hesap ürünü), **ana hesap** (sanal hesapların bağlı olduğu Garanti hesabı), ad şablonu (`{code} {name}`, `{id}`), isteğe bağlı üst hesap (aggregator) ID.

## Kullanım

- Banka → Garanti BBVA → **Sanal hesaplar**:
  - **Bankadan listeyi çek** (`listVirtualAccounts`, tüm sayfalar) — bankada olup Dolibarr'da olmayanlar eklenir, bankanın listesinde artık olmayanlar *kapalı* işaretlenir (üst hesap filtresi yoksa);
  - cari seçip **Oluştur** (`createVirtualAccount`), adı değiştir (`updateVirtualAccount`), **kapat** (`closeVirtualAccount`, onay penceresiyle), cariye ata / atamayı kaldır;
  - her sanal IBAN'a gelen para adedi ve tutarı.
- Cari kartı → Garanti BBVA sekmesi: carinin sanal IBAN'ı, oluştur / kapat.
- Servis ayarları → **Üst hesaplar**: listeleme ve oluşturma (`listFullAggregatorAccounts`, `createAggregatorAccount`).

Bir carinin aynı anda yalnız bir açık sanal hesabı olabilir.

## Hesap özeti ile birlikte

Hesap özeti servisi bir hareketin IBAN'ını sanal hesaplarda bulursa:
- hareketi ana hesabın hareketi olarak kaydeder, sanal IBAN'ı saklar (`virtual_iban`),
- sanal hesabın carisini harekete atar,
- eşleştirme önerilerinde bu cari **ilk sırada** ("sanal IBAN") gelir; otomatik eşleştirme onu VKN eşleşmesi gibi kesin sayar.

Sanal hesap sonradan cariye atanırsa, o IBAN'a daha önce gelmiş bekleyen hareketlere de cari atanır.

## Belgelerde sanal IBAN

Fatura, teklif, sipariş şablonlarında ve e-posta şablonlarında **`__GARANTIAPI_VIRTUAL_IBAN__`** anahtarı, belgenin carisinin açık sanal IBAN'ını (4'lü gruplar halinde) basar. ODT şablonlarında ve e-posta metinlerinde doğrudan kullanılabilir.
