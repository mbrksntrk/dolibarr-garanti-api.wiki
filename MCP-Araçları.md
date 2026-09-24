# MCP Araçları

Dolibarr 24 **AI modülü** açıksa modül `addMcpTools` hook'u ile araç ekler. **Yalnız açık servislerin araçları listelenir**; araçlar çağıran kullanıcının Dolibarr yetkileriyle çalışır ve her çağrı denetim günlüğüne yazılır.

| Araç | Servis | Ne yapar |
|---|---|---|
| `garanti_services` | — | Hangi servisler açık, eksik ayarlar |
| `garanti_accounts` | hesap özeti | Hesaplar, banka / kullanılabilir / bloke bakiye, Dolibarr bakiyesi, fark, bekleyen hareket (`refresh` ile canlı) |
| `garanti_sync` | hesap özeti | Yeni hareketleri çek (`from`/`to` ile dönem); onay istenmeli |
| `garanti_transactions` | hesap özeti | Hareket listesi / arama; `with_suggestions` ile öneriler |
| `garanti_book` | hesap özeti | Bir hareketi işle: `link`, `pay`, `various`, `auto`, `ignore`, `reopen`; onay istenmeli |
| `garanti_verify_iban` | toplu ödeme | IBAN bu VKN/TCKN'ye ait mi |
| `garanti_transfers` | toplu ödeme | Ödeme emirleri ve satırları |
| `garanti_transfer_draft` | toplu ödeme | Tedarikçi faturası / maaş / masraf raporlarından **taslak** ödeme emri — doğrulama, onay (başka kullanıcı) ve gönderim yalnız Dolibarr ekranından |
| `garanti_virtual_accounts` | sanal hesap | Liste; cari için oluşturma (onay istenmeli) |
| `garanti_request_to_pay` | Ödeme İste | `list`, `create`, `status`, `cancel` (onay istenmeli) |
| `garanti_dbs` | DBS | `list`, `contract_status`, `send`, `withdraw`, `status` (onay istenmeli) |

## Örnek istemler

- "Hangi Garanti servisleri açık?"
- "Garanti hesabımızın bakiyesi ne, Dolibarr ile tutuyor mu?"
- "Vadesi bu hafta dolan tedarikçi faturalarından bir ödeme emri taslağı hazırla."
- "Bu IBAN 1234567890 vergi numarasına mı ait?"
- "ABC Ltd'ye bir sanal hesap aç."
- "FA2609-0012 faturası için müşteriye Ödeme İste gönder."
- "Bayi X'in DBS limiti ne kadar kaldı?"
