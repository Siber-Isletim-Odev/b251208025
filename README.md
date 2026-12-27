# Sınırlı Tamponlarda Eşzamanlılık ve Kilitlenme Analizi

Sakarya Üniversitesi Siber Güvenlik Mühendisliği Bölümü — **İşletim Sistemleri** dönem projesi (2026-2027 Güz Dönemi).

**Grup:** Siber-Isletim-Odev
**Ödev adı:** `B251208025`  
**Üyeler:**
* Fatuma Betül Bozkurt (`B251208024`)
* Saime Azra Aytan (`B251208025`)
* Kübra Demir (`B251208023`)

## Proje Yapısı

```text
Siber-Isletim-Odev/
├── Makefile
├── README.md
├── docs/
│   └── REPORT.pdf
├── scripts/
│   └── deneyler.sh
└── src/
    ├── main.c
    ├── system.h
    ├── buffer.c
    ├── deadlock.c
    ├── consumer.c
    ├── producer.c
    ├── config.c
    ├── report.c
    └── common/
        ├── utils.h
        └── utils.c
```

## Derleme

Proje C11 standardında POSIX iş parçacıkları (`pthread`) ile geliştirilmiştir. Linux/macOS ve Windows (MSYS2 UCRT64) ortamlarında derlenebilir:

```sh
make
```

Temizlemek için:

```sh
make clean
```

## Çalıştırma

Tek bir yapılandırma dosyasıyla çalıştırmak için:

```sh
./simulasyon <yapilandirma_dosyasi> olay.log ozet.csv
```

Tüm deneyleri sırayla çalıştırmak için:

```sh
make experiments
```

Çıktılar `docs/sonuclar/sonuclar-<tarih>/` klasörüne kaydedilir.
