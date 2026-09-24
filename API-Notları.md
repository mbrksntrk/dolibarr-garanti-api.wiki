# Garanti BBVA Elektronik Hesap Özeti API notları

Kaynak: Garanti BBVA API Store tanımları *Account Information v1.0.0* ve *Account Transactions v1.0.0* (OpenAPI 3.0) ve bankanın "Elektronik Hesap Özeti Başvuru Süreci" dokümanı.

## Kimlik doğrulama

- OAuth 2.0 **client credentials**, scope `oob`.
- `POST https://apis.garantibbva.com.tr/auth/oauth/v2/token` — `client_id`, `client_secret`, `grant_type=client_credentials`, `redirect_uri` (bankanın örneğinde query string; modül form gövdesi gönderir, ikisi de kabul edilir).
- Yanıt gövdesi: `{"access_token":"…","token_type":"Bearer","expires_in":3600,"scope":"oob"}`. Doküman "token callback adresine yönlendirilir" dese de token doğrudan yanıtta gelir; `redirect_uri` yalnız portaldaki Callback URL ile **birebir** eşleşmelidir.
- **Token tek kullanımlıktır**: her API isteğinden önce yenisi alınır (sayfalama dahil).
- Anahtar onay beklerken: `HTTP 401`, `x-ca-err: 3003201`, `{"error":"invalid_client","error_description":"The given client credentials were not valid"}`.
- API çağrıları: `Authorization: Bearer <token>`, `Content-Type: application/json`, `POST`.

## Account Information

`POST /balancesandmovements/accountinformation/account/v1/`

İstek (hepsi zorunlu): `consentId`, `unitNum` (şube), `accountNum`, `IBAN`. Hesap listesi servisi yoktur; modül IBAN'dan şube/hesap no çıkarır:

```
TR kk 00062 0 | 0 UUUU AAAAAAAAAAA
          banka   şube  hesap (11 hane)
TR62 0006 2000 2950 0006 2912 96 → unitNum 295, accountNum 6291296
```

Yanıt: `result` + `accounts[]`: `balances[]` (`type`: Balance, BlockedAmount, AvailableBalance, CreditLimit, AvailableBalanceWithCredit; `Amount` string), `customerNum`, `productName`, `accountType`, `accountMainType`, `accountSubType`, `unitNum`, `accountNum`, `IBAN`, `currencyCode` (`"TL "` — boşluklu), `accountInstanceId`, `lastActivityDate`, `status`.

## Account Transactions

`POST /balancesandmovements/accountinformation/transaction/v1/gettransactions`

İstek: `consentId` (zorunlu), `startDate`, `endDate` (`YYYY-MM-DDTHH:mm:ss.fff`), isteğe bağlı `unitNum`+`accountNum`+`IBAN` (verilmezse consent'teki **tüm hesaplar**), `transactionId` (kategori filtresi, boş), `pageIndex` (1'den), `pageSize` (≤ 500).

- Aralık **en çok 30 gün** (hata 18). Modül 30 günlük dilimlere böler.
- Toplam sayfa bilgisi yok: dönen kayıt sayısı `pageSize`'dan azsa son sayfa.
- Saat dilimi belirtilmemiş; modül Türkiye saatiyle gönderir.

Hareket alanları: `customerNum`, `customerName`, `VKN`, `TCKN`, `productId`, `unitNum`, `accountNum`, `currencyCode`, `IBAN`, `activityDate` (muhasebe tarihi), `valueDate`, `txnCreditDebitIndicator` (`A` alacak/giriş, `B` borç/çıkış), `amount` (pozitif), `balanceAfterTransaction`, `explanation`, `transactionId` (**kategori kodu, benzersiz değil**, ör. `WPDT`), `clasificationCode` (ör. `NDTS`, `NMSC`), `corrVKN`, `corrTCKN`, `corrCustomerNum`, `transactionReferenceId`, `transactionInstanceId`, `enrichmentInformation[]`.

### Zenginleştirme (`enrichmentInformation[] = {enrichmentCode, enrichmentValue}`)

| Kod | Alanlar | Modülde |
|---|---|---|
| CORRACNT | productType, corrAccountNum, corrUnitNum, corrIBAN | karşı IBAN |
| MUS | nameSurnameText, corrNameSurnameText | karşı taraf adı |
| HES | accountMainType (M mevduat, K kredi, H hazine), accSubType, productCode, subProductCode | gösterim |
| DTS | firmOriginalText, relatedInvText1 | açıklama detayı (fatura no araması) |
| DEK | detailText | açıklama detayı |
| MAAS / THE / DIM | firmOriginalText1, txnId, ustrId | açıklama detayı |
| DOV | processRate | gösterim |
| EFT | corrBankNum, corrUnitNum, referenceNum, valueDate, msgType (KRED, NORM, KRED-KART, IADE), senderIBANEFT, receiverIBANEFT, senderName, receiverName, remark, senderVKN, rejectedDate, rejectedCode… | karşı taraf adı/IBAN/VKN, açıklama |

### Benzersizlik

API benzersiz hareket kimliği vermez. Modül: `sha1(IBAN | transactionReferenceId | transactionInstanceId | activityDate | yön | tutar | transactionId)`; referans ve zaman damgası ikisi de boşsa `balanceAfterTransaction` ve `explanation` da eklenir.

## Tanımlardaki tutarsızlıklar (modül hepsini tolere eder)

| Tanım | Gerçek / diğer |
|---|---|
| `endtDate` (şema) | `endDate` (örnek ve bankanın SoapUI ekranı) — modül `endDate` gönderir |
| `returnCcode` | `returnCode` |
| `ReasonCode` / `reasonCode` | ikisi |
| `txtnCreditDebitIndicator` | `txnCreditDebitIndicator` |
| `amount` | `Amount` (bakiye listesinde) |
| sunucu `"[https://apis…:443"`, yol `//balances…` | `https://apis.garantibbva.com.tr` + `/balances…` |
| `unitNum`/`accountNum` string (Account Info örneği) / integer (Transactions) | modül ikisine göre gönderir |

## Hata kodları (HTTP 400, `reasonCode`)

| Kod | Anlam |
|---|---|
| 2, 3 | Consent id zorunlu |
| 4 | clientId–consentId eşleşmiyor |
| 5 | Şube ve hesap no birlikte gönderilmeli |
| 6 | Hesap bilgisi hatalı |
| 13 | Hesap ile IBAN uyumsuz |
| 15 | transactionId hatalı |
| 18 | Tarih aralığı 30 günden fazla |
| 19 | Tarih hatalı |
| 21 | Tarih biçimi hatalı |
| 30 | pageSize 500'den büyük |

Diğer: 401 geçersiz kimlik, 405 yöntem, 429 plan limiti (modül bekleyip yeniden dener), 500 sunucu hatası.

---

# Open banking API'leri (2.0)

Kaynak: Garanti BBVA API Store tanımları *Bulk Transfer API v0.0.1*, *Virtual Accounts API v0.0.1*, *Corporate Payment Request (Request to Pay) v1.0.0*, *Direct Collection API v0.0.1*. Kimlik doğrulama aynı (client credentials, tek kullanımlık token).

## Ortak yanıt biçimi

`result: {guid, path, timestamp, httpCode, returnCode, returnMessage, fieldErrors[]}` — başarıda `httpCode` "200" ve `returnCode` boş; hatada `returnCode` metin kodudur (`SCHEMA`, `CREDENTIALS`, `NOTALLOWED`, `LIMITEXCEEDED`, `ERROR`…). DBS'de başarı `returnCode` "1" / `messageText` "Success", hata `FC000000004` gibi kodlar. Modül üç biçimi de (hesap özeti, open banking, Ödeme İste) tek yerde değerlendirir.

## Bulk Transfer — `/openbanking/bulktransfer/v0`

Başlıklar: `x-enrollment-id`, `x-request-id`, isteğe bağlı `x-tpp-code`.

| Uç nokta | Gövde | Yanıt |
|---|---|---|
| `POST /paymentTransfer` | `institutionInfo{productId, senderIban}`, `transferInfoList[{trfUniqueId (6-24), paymentType (I/A), amount "1234.50", currencyCode (TRY, USD, EUR, GBP, ALT, CHF, CAD, GMS), dueDate YYYYMMDD, paymentGoal (01-12, 21), trfExplanation (≤60), receiptExplanation, issuing{name, surname}, receiver{personalInfo{name ≤30, surname ≤30, mernis, email}, accountInfo{type I/A/K, iban | basicInfo{bankId, branchId, accountId} | kolas{type T/V/K/E/Y, info}}}}]` | `transferResults[{trfUniqueId, paymentTs, productId, eftFastReferenceNum, trfStatusCode, trfStatusExplanation}]` |
| `POST /transferStatus` | `{transferUniqueId, productId}` (örnekte `trfUniqueId`) | `transferResults[…]` |
| `POST /cancelPaymentTransfers` | `{productId, transferInfoList[{transferUniqueId}]}` | `resultList[…]` |
| `POST /verifyiban` | `{productId, iban, identityNumber}` (örnekte `identitiyNumber`) | `{isValid}` |

Belgelenmiş tek durum kodu `0500` = Ödendi. Modül `transferStatus`'u şemadaki `transferUniqueId` ile gönderir, `SCHEMA` hatası alırsa örnekteki `trfUniqueId` ile tekrar dener. Ödeme amacı ve ödeme tipi kodlarının anlamı tanımda yok.

## Virtual Account — `/openbanking/virtualaccount/v0`

Başlıklar: `x-enrollment-id`, `x-product-id`, `x-request-id`. Tümü `POST`:
`listVirtualAccounts {mainUnitNum, mainAccountNum, aggregatorId?, pageable{page, size}}` → `virtualAccountInfos[{mainUnitNum, mainAccountNum, virtualUnitNum, virtualAccountNum, virtualAccountName, virtualAccountIban, virtualAccountOpendate, currencyCode "TL"}]`, `pageInfo{page, size, totalPage}` · `createVirtualAccount {mainUnitNum, mainAccountNum, virtualAccountName, count, aggregatorId?}` · `updateVirtualAccount {virtualUnitNum, virtualAccountNum, virtualAccountName}` · `closeVirtualAccount {virtualUnitNum, virtualAccountNum}` · `listFullAggregatorAccounts` · `createAggregatorAccount {mainUnitNum, mainAccountNum, aggregatorName, aggregatorCount, aggregatorId?, virtualAccountCounts[]}` · `updateAggregatorAccount` · `closeAggregatorAccount`.

## Corporate Payment Request (Ödeme İste) — `/openbanking/requesttopay/v0`

Başlıklar: `X-Request-ID`, `X-Merchant-ID` (= `isyeriKodu`), `X-JWS-Signature` (POST ve PUT; "gövde SHA-256 ile özetlenir, özet asimetrik anahtarla imzalanır"). Modül standart JWS üretir: `base64url({"alg":"RS256|ES256","typ":"JOSE","kid"?}) . base64url(gövde) . base64url(imza)`; ayrık modda ortadaki gövde boştur (RFC 7515 Ek F). Bankanın beklediği biçimi teyit edin.

| Uç nokta | Açıklama |
|---|---|
| `POST /odeme-iste` | `isyeriBilgi{isyeriOiRefNo ≤36, isyeriKodu}`, `alacakliBilgi{musteriTipi B/K, isYeriTabelaAdi, kimlik{kimlikTipi K/V/Y/P, kimlikDegeri}, hesap{hesapSahibi, hesapNo}}`, `borcluBilgi{hesap{…} | kolas{kolasTur T/E/K/V/Y/P, kolasDeger} | karekod}`, `tutarBilgi{tutar, paraBirimi TRY}`, `talepDetayi{akisTur 01-05, odemeAmaci, mccKodu, sonGecerlilikZamani ISO+03:00, talepEdilenOdemeZamani?, alacakliIslemAciklamasi ≤200, kismiOdeme E/H, erkenOdeme E/H, odemeErteleme E/H, vadePlani?}` → aynı yapı + `durumBilgi` |
| `GET /odeme-iste/{isyeriOiRefNo}` | durum: `durumBilgi{odemeIsteDurumu B/K/G/O/I, odemeIsteOlusturulmaZamani, kabulZamani, odemeSistemineGonderimZamani, odemeZamani, iptalZamani, odemeIsteIptalDetayKodu}` |
| `PUT /odeme-iste/{isyeriOiRefNo}/iptal` | `{isyeriBilgi, durumBilgi{odemeIsteDurumu "I", odemeIsteIptalDetayKodu, odemeIsteOlusturulmaZamani}}` |

Hata biçimi: `{id, path, timestamp, httpCode, httpMessage, moreInformation, moreInformationTr, errorCode}`.

## Direct Collection (DBS) — `/openbanking/directdebit/v0`

Başlıklar: `x-enrollment-id`, `x-domain-code` (SELF), `x-request-id`, isteğe bağlı `x-tpp-code`. Tümü `POST`:

| Uç nokta | Gövde |
|---|---|
| `/batchheader` | `{productId, batchId (int), processingFlag "1", packageCount, operationCode ADD/MOD/DEL}` — yanıt gövdesi boş olabilir |
| `/batchdetail` | `{productId, batchId, packageId, packageItemCount, invoiceContractDetailList[{contractInfo{regionCode, contractId}, invoiceInfo{transferUniqueId, transferType, invoiceType, invoiceNumber, invoiceDate YYYYMMDD, dueDate YYYYMMDD, amount (number), currencyCode, paymentCurrencyCode (TRY/USD/EUR), hashCode}}]}` |
| `/batchtrailer` | `{productId, batchId, batchItemCount, packageCount}` → `batchAmountTotal` |
| `/transferstatus` | `{instanceId, batchId, transferUniqueId, productId}` → `transferResults[{transferUniqueId, statusCode, statusExplanation}]` (örnek `0700` "Tamamı tahsil edildi") |
| `/contractstatus` | `{institutionInfo{productId, regionCode, contractId}}` → `contractStatus{statusCode, creditLimit, creditLimitCurrencyCode, availableCreditLimit, standingInvoiceList[{standingInvoiceAmount, standingInvoiceCount, currency}]}` |

Tanımın örneğinde `contractInfo` ve `invoiceInfo` listede ayrı öğeler olarak görünür, şemada ise tek öğenin iki alanıdır; modül şemayı izler. `hashCode`'un üretim kuralı tanımda yoktur (örnek değer 32 baytlık base64 → SHA-256 tahmini); ayarlanabilir.
