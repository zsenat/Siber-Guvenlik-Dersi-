# Ders Notları: TLS, Wireshark ve Python Zlib

Bu notlarda TLS protokolü, Wireshark ile ağ paketi inceleme ve Python
Zlib kütüphanesiyle güvenli veri açma konuları yer alır.

## 1. TLS ve Wireshark

TLS (Transport Layer Security), internet üzerinden gerçekleşen
iletişimin güvenliğini sağlayan bir protokoldür. HTTPS bağlantılarında
kullanılır.

-   **TLS 1.2:** Güvenli iletişim protokolü.
-   **TCP 443:** HTTPS bağlantılarında kullanılan port.
-   **Application Data:** TLS üzerinden taşınan uygulama verileri.
-   **Wireshark:** Ağ paketlerini yakalamak ve incelemek için kullanılan
    araç.

TLS şifrelemesi sayesinde ağ trafiği ele geçirilse bile uygulama
verileri doğrudan okunamaz.

## 2. Python Zlib ve Güvenli Veri Açma

Zlib, Python'da veri sıkıştırma ve sıkıştırılmış verileri geri açmak
için kullanılan bir kütüphanedir.

-   `zlib.compress()`: Veriyi sıkıştırır.
-   `zlib.decompress()`: Sıkıştırılmış veriyi açar.
-   `zlib.decompressobj()`: Kontrollü veri açma işlemi sağlar.
-   `MAX_OUTPUT`: Açılabilecek maksimum veri boyutunu belirler.
-   `unconsumed_tail`: Henüz işlenmemiş veriyi ifade eder.
-   `eof`: Veri açma işleminin tamamlanıp tamamlanmadığını belirtir.
-   `unused_data`: Sıkıştırılmış veriden sonra kalan ek veriyi ifade
    eder.

**Güvenlik açısından:** Sıkıştırılmış veriler açılırken boyut sınırı
koymak önemlidir. Decompression Bomb saldırıları, küçük boyutlu
sıkıştırılmış verilerin açıldığında çok büyük boyutlara ulaşmasıyla
sistem kaynaklarını tüketebilir.
