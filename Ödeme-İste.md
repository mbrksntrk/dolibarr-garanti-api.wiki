# Ödeme İste (Corporate Payment Request)

TCMB FAST altyapısındaki "Ödeme İste": şirket, müşteri faturası için müşterinin bankasına bir ödeme talebi gönderir; müşteri kendi bankasının uygulamasında talebi görür ve onaylar. Karşı tarafın bankası fark etmez; yalnız TRY.

## Ayarlar

- **Üye işyeri kodu** (`isyeriKodu` / `X-Merchant-ID`), alacaklı müşteri tipi (K kurumsal / B bireysel), **işyeri tabela adı**, kimlik tipi ve numarası (şirket VKN'si), **alacaklı hesap** (paranın geleceği Garanti hesabı).
- Akış tipi (01–05), ödeme amacı, MCC — bankanın bildirdiği değerler.
- Geçerlilik (gün), kısmi ödeme, erken ödeme.
- **İmza:** istekler `X-JWS-Signature` başlığıyla imzalanır (gövdenin SHA-256'sı özel anahtarla). Algoritma RS256 (RSA 2048) ya da ES256 (EC P-256); ayrık (başlık..imza) ya da tam JWS; isteğe bağlı `kid`.
  - **Anahtar çifti üret** düğmesi özel anahtarı oluşturup şifreli saklar ve **açık anahtarı** gösterir → bankaya iletin.
  - Ya da bankanın verdiği / kendi özel anahtarınızı PEM olarak yapıştırın.
  - Anahtar varken yenisini üretmek onay ister (bankadaki açık anahtar geçersiz kalır).

## Kullanım

Müşteri faturası → **Garanti BBVA** sekmesi → Ödeme İste:
- tutar (varsayılan kalan tutar), borçlu adı, **borçlu IBAN'ı** (carinin varsayılan IBAN'ı gelir) **ya da kolay adres** (telefon, e-posta, VKN, TCKN, yabancı kimlik, pasaport), geçerlilik, açıklama → **Ödeme İste gönder**.
- Aynı fatura için açık bir talep varken yenisi gönderilemez.

Durumlar: **B** bekliyor, **K** kabul edildi, **G** ödeme sistemine gönderildi, **O** ödendi, **I** iptal; yerel **E** banka reddetti (hata metniyle; düzeltip *yeniden gönder*).

- **Durumu sorgula** (`GET /odeme-iste/{ref}`) ya da zamanlanmış görev *GarantiApiCronRequestToPay*.
- **O** gelince *Ödenince tahsilat işle* açıksa faturaya alacaklı hesabın Dolibarr banka hesabında tahsilat + banka satırı oluşur (kısmi ödemede bankanın bildirdiği tutar).
- **İptal** (`PUT /odeme-iste/{ref}/iptal`, imzalı, iptal detay kodu ayardan).

Banka → Garanti BBVA → **Ödeme İste talepleri**: tüm talepler, durum filtresi, toplu durum sorgusu.
