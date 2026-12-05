---
title: "Reactive_Bins — kapasitör karar mantığı"
type: synthesis
created: 2026-10-12
updated: 2026-10-12
status: active
tags: [reaktif-kompanzasyon, notebook-inceleme]
aliases: []
sources: ["/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb", "/Users/ak/Envs/python_ws/reactive_optimiser/README.md", "/Users/ak/Envs/python_ws/reactive_optimiser/bins_ham.xlsx", "/Users/ak/Envs/python_ws/reactive_optimiser/bins_ham.xls"]
---

# Reactive_Bins — kapasitör karar mantığı

## Özet
Çıkarım: mevcut kapasitör bölümü güvenilir bir kademe kontrol modeli olarak kullanılmadan önce düzeltilip veri üzerinde yürütülmelidir. Dayanak: [Reactive_Bins.ipynb](/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb), 35–37. hücreler; bu hücrelerin kayıtlı yürütme sayısı ve çıktıları yoktur.

## Bulgular
- Fonksiyon `afsin_a_cap`, `afsin_a_act`, `afsin_a_end` bekler; önceki veri örneği `cap`, `act`, `end` sütunlarını gösterir. Kaynak: [Reactive_Bins.ipynb](/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb), 8 ve 35. hücreler.
- `elif 0 < c <= capacitor` koşulu endüktif yük yerine kapasitif ölçümü sınar. Çıkarım: endüktif yükü azaltma amacı için bu koşulun gerekçesi yeniden kurulmalıdır. Kaynak: [Reactive_Bins.ipynb](/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb), 35. hücre.
- Kontrol `instant_cap = e + abs(e-capacitor)` kullanırken kapasitif toplam `c + abs(e-capacitor)` ile artırılır; kontrol ve birikim farklı tabanlara dayanır. Kaynak: [Reactive_Bins.ipynb](/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb), 35. hücre.
- Her kademede toplamlar sıfırlanır; sonraki kademeye yalnızca negatifleri sıfırlanmış `end` listesi aktarılır. Önceki kademenin yeni kapasitif profili aktarılmaz. Çıkarım: çok kademeli sonucun tutarlılığı garanti edilmez. Kaynak: [Reactive_Bins.ipynb](/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb), 35. hücre.
- Örnek fonksiyon çağrısı Şubat 2022'yi seçerken `df2` doldurma satırları Nisan 2021'i seçer. Kaynak: [Reactive_Bins.ipynb](/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb), 36. hücre.

## Çelişkiler ve belirsizlikler
Ölçümlerin güç mü enerji mi olduğu, cihaz gücünün birimi ve kayıt süreleri doğrulanmadı. Kod cihaz büyüklüğünü kayıttan doğrudan çıkarır; çıkarım: birimler ve süre dönüşümü doğrulanmadan fiziksel sonuç kabul edilmemelidir. Kaynak: [Reactive_Bins.ipynb](/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb), 35. hücre. Kodda %15 ve tolerans kullanılması mevzuat doğrulaması değildir.

## İlgili sayfalar
- [[sources/reactive-bins|Kaynak ve inceleme kapsamı]].
- [[syntheses/reactive-bins-anahtarlama-sayaci|Anahtarlama takvimi]].
- [[syntheses/reactive-bins-veri-ve-oranlar|Veri ve oranlar]].

## Kaynaklar
- [Reactive_Bins.ipynb](/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb), 8 ve 35–37. hücreler.
