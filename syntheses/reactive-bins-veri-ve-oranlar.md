---
title: "Reactive_Bins — veri şeması ve aylık oranlar"
type: synthesis
created: 2026-10-12
updated: 2026-10-12
status: active
tags: [reaktif-kompanzasyon, notebook-inceleme]
aliases: []
sources: ["/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb", "/Users/ak/Envs/python_ws/reactive_optimiser/README.md", "/Users/ak/Envs/python_ws/reactive_optimiser/bins_ham.xlsx", "/Users/ak/Envs/python_ws/reactive_optimiser/bins_ham.xls"]
---

# Reactive_Bins — veri şeması ve aylık oranlar

## Özet
Notebook'un seçtiği XLS veri kaynağı ile yardımcı XLSX dosyası aynı şema varsayımıyla kullanılamaz. Eksik aylar için oran üretimi de hata verir. Kaynak: [Reactive_Bins.ipynb](/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb), 7–14. hücreler; [bins_ham.xlsx](/Users/ak/Envs/python_ws/reactive_optimiser/bins_ham.xlsx), çalışma kitabı ve iki sayfanın başlıkları.

## Bulgular
- Notebook `adiyaman` sayfasını XLS dosyasından okur; kayıtlı örneğin sütunları `date`, `Yil`, `Ay`, `act`, `end`, `cap` şeklindedir. XLS içeriği bağımsız doğrulanmadı. Kaynak: [Reactive_Bins.ipynb](/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb), 7–8. hücreler.
- XLSX içindeki `afsin_a` ve `afsin_b` sayfalarının ikisinde de başlıklar `date`, `Yil`, `Ay`, `afsin_a_end`, `afsin_a_cap` şeklindedir. Aktif ölçüm sütunu yoktur. Çıkarım: bu dosya tek başına reaktif/aktif oranını hesaplamaya yetmez. Kaynak: [bins_ham.xlsx](/Users/ak/Envs/python_ws/reactive_optimiser/bins_ham.xlsx), her iki sayfanın ilk satırı; XML üzerinden doğrudan okundu.
- `start_month = "ocak"` için ay döngüsü 0'dan başlar; `ay[x-1]` ilk adımda aralık etiketini ay 0 toplamıyla eşleştirir. Kaynak: [Reactive_Bins.ipynb](/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb), 4 ve 9–11. hücreler.
- Kayıtlı toplamlar 2022 için Ocak–Mart dışında sıfır aktif toplam gösterir; iki aylık oran hücresinde `ZeroDivisionError` kayıtlıdır. Eksik veri ile gerçek sıfır tüketim ayrımı yapılamaz. Kaynak: [Reactive_Bins.ipynb](/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb), 9 ve 13–14. hücreler.
- `df2` için aktif/end/kap sütunlarını dolduran satırlar yorumdadır; sonraki oran hücresinde `ValueError: cannot convert float NaN to integer` kayıtlıdır. Kaynak: [Reactive_Bins.ipynb](/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb), 31 ve 34. hücreler.

## Çelişkiler ve belirsizlikler
XLSX verisinde kısmi aylar vardır; eksik kayıtların nedeni ve ölçümlerin birimleri doğrulanmadı. Kaynak: [bins_ham.xlsx](/Users/ak/Envs/python_ws/reactive_optimiser/bins_ham.xlsx), `Yil`/`Ay` kayıt sayımları. Çıkarım: hesap öncesinde zaman sırası, tekrarlar, boşluklar, aralık süreleri, sıfır aktif ölçümler ve ortak sütun şeması doğrulanmalıdır. Bu kontrollerin tümü henüz yürütülmedi.

## İlgili sayfalar
- [[sources/reactive-bins|Kaynak ve inceleme kapsamı]].
- [[syntheses/reactive-bins-kapasitor-mantigi|Kapasitör karar mantığı]].

## Kaynaklar
- [Reactive_Bins.ipynb](/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb), 4, 7–14, 31 ve 34. hücreler.
- [bins_ham.xlsx](/Users/ak/Envs/python_ws/reactive_optimiser/bins_ham.xlsx), `afsin_a` ve `afsin_b` sayfaları.
