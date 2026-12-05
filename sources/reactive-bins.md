---
title: "Reactive_Bins — kaynak ve inceleme kapsamı"
type: source
created: 2026-10-12
updated: 2026-10-12
status: active
tags: [reaktif-kompanzasyon, notebook-inceleme]
aliases: []
sources: ["/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb", "/Users/ak/Envs/python_ws/reactive_optimiser/README.md", "/Users/ak/Envs/python_ws/reactive_optimiser/bins_ham.xlsx", "/Users/ak/Envs/python_ws/reactive_optimiser/bins_ham.xls"]
---

# Reactive_Bins — kaynak ve inceleme kapsamı

## Özet
Kullanıcı beyanı (12 Ekim 2026): çalışma, geçmiş reaktif veriye dayanarak büyüklüğü verilen kapasitörlerin endüktif reaktif oranını %20 altında tutacak aç/kapa davranışını grafikle incelemek için hazırlanmıştır. Kodda çalıştırılmış örnek ise reaktör üzerinedir; bu amaç–uygulama ayrımı korunmalıdır. Kaynak: [Reactive_Bins.ipynb](/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb), 31–33. hücreler. Hücre numaraları 1 tabanlıdır.

## Kaynak kimliği
- Özgün başlık: `Reactive_Bins.ipynb`.
- Yazar ve yayın tarihi: doğrulanmadı; dosya zamanları yayın tarihi sayılmadı.
- İşleme tarihi: 2026-10-12.
- Konum: harici yerel kaynak; `raw/` altında kopyası yok.
- Notebook: [Reactive_Bins.ipynb](/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb).
- Proje açıklaması: [README.md](/Users/ak/Envs/python_ws/reactive_optimiser/README.md).
- Okunabilen yardımcı veri: [bins_ham.xlsx](/Users/ak/Envs/python_ws/reactive_optimiser/bins_ham.xlsx).
- Notebook'un seçtiği veri: [bins_ham.xls](/Users/ak/Envs/python_ws/reactive_optimiser/bins_ham.xls); dosya varlığı ve türü kontrol edildi, tablo içeriği bağımsız okunamadı.

## Bulgular
Notebook, `bins_ham.xls` dosyasındaki `adiyaman` sayfasını seçer; `_year = 2022` ve örnek reaktör çağrısında ay 3, güç 2000, tolerans 5 kullanılır. Kaynak: [Reactive_Bins.ipynb](/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb), 5, 7 ve 31. hücreler.

Kaydedilmiş anahtarlamalı reaktör çıktısı: 744 kayıt, 8 anahtarlama, %0,73 endüktif, %3,42 kapasitif oran; başlangıç endüktif oranı %0,0. Sürekli devrede reaktör için kayıtlı oranlar %0,83 ve %3,34'tür. Bunlar yeniden çalıştırılmış sonuçlar değildir; anahtarlama sayacındaki hata nedeniyle 8 değeri doğrulanmış geçiş sayısı sayılmaz. Kaynak: [Reactive_Bins.ipynb](/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb), 31 ve 33. hücre çıktıları.

## Çelişkiler ve belirsizlikler
Kod hücreleri sözdizimi açısından kontrol edildi. Sayaç fonksiyonu ayrı yürütülerek hata yeniden üretildi. Notebook bütünüyle yürütülmedi: ortamda pandas, numpy, matplotlib ve xlrd yoktu; xlrd kurulumu ağ erişimi nedeniyle başarısız oldu. Grafiklerin görsel incelemesi yapılmadı. %20 ve %15 kod sabitlerinin mevzuata uygunluğu doğrulanmadı. Kaynak: 2026-10-12 inceleme yürütmesi ve [Reactive_Bins.ipynb](/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb).

## İlgili sayfalar
- [[syntheses/reactive-bins-kapasitor-mantigi|Kapasitör hesabındaki sorunlar]].
- [[syntheses/reactive-bins-anahtarlama-sayaci|Anahtarlama sayacı ve takvim]].
- [[syntheses/reactive-bins-veri-ve-oranlar|Veri şeması ve oran hesapları]].

## Kaynaklar
- [Reactive_Bins.ipynb](/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb) — SHA-256: `50e1656346032cc0a2d774b8c563c2b8572f25676e7d3d611df112c832c5a0f2`.
- [README.md](/Users/ak/Envs/python_ws/reactive_optimiser/README.md) — SHA-256: `486b7b4f276dac9b3135f94b910ede5f25772ce06e87e0e5a21639029895699a`.
- [bins_ham.xlsx](/Users/ak/Envs/python_ws/reactive_optimiser/bins_ham.xlsx) — SHA-256: `cac010e7784e18f6c6f7cd7b3a2345bd81a54be0d787e1235a40d69299e3deb8`.
- [bins_ham.xls](/Users/ak/Envs/python_ws/reactive_optimiser/bins_ham.xls) — SHA-256: `8375cce3a0b671ecbad25c48ecd5fd2672c5daeb6a64c049b71c3d8e8921f757`.
