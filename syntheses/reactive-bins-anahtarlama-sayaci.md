---
title: "Reactive_Bins — anahtarlama sayacı ve takvim"
type: synthesis
created: 2026-10-12
updated: 2026-10-12
status: active
tags: [reaktif-kompanzasyon, notebook-inceleme]
aliases: []
sources: ["/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb", "/Users/ak/Envs/python_ws/reactive_optimiser/README.md", "/Users/ak/Envs/python_ws/reactive_optimiser/bins_ham.xlsx", "/Users/ak/Envs/python_ws/reactive_optimiser/bins_ham.xls"]
---

# Reactive_Bins — anahtarlama sayacı ve takvim

## Özet
Sayaç ilk durum ile son durumu karşılaştırarak ek bir çevrim sınırı geçişi sayar. Bu davranış, yalnızca gözlenen ardışık geçişler istendiğinde hatalıdır. Kaynak: [Reactive_Bins.ipynb](/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb), 29. hücre.

## Bulgular
`switchings[ind-1]` ilk iterasyonda `switchings[-1]` olur. Ayrı fonksiyon yürütmesinde `[0,1,1]` girdisi 2 döndürdü; gözlenen ardışık geçiş sayısı 1'dir. Bu doğrulama tam notebook yürütmesi değildir. Kaynak: [Reactive_Bins.ipynb](/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb), 29. hücre; 2026-10-12 yerel sayaç kontrolü.

Çıkarım: doğru sayaç önce ardışık durum çiftlerini karşılaştırmalı; dönem başlangıcındaki fiziksel açma işlemi sayılacaksa önceki cihaz durumu ayrı girdi olmalıdır. Kaynak: aynı fonksiyondaki sınır davranışı.

Kapasitör fonksiyonu kademe bazında durum vektörü döndürmez; reaktör fonksiyonu `switching` döndürür. Notebook'taki çizim kodu aylık oran ve histogram üretir; kapasitör aç/kapa zaman grafiği yoktur. Kaynak: [Reactive_Bins.ipynb](/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb), 13–14, 20, 28 ve 35. hücreler.

Çıkarım / geliştirme önerisi: her kademe için saatlik durum, devrede kalma süresi, geçiş sayısı ve kompanzasyon sonrası iki oran birlikte üretilmelidir. Minimum devrede kalma süresi veya anahtarlama sayısını minimize eden bir amaç mevcut fonksiyonlarda bulunmaz. Kaynak: [Reactive_Bins.ipynb](/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb), 28 ve 35. hücreler. Bu öneri uygulanmış bir değişiklik değildir.

## İlgili sayfalar
- [[sources/reactive-bins|Kaynak ve inceleme kapsamı]].
- [[syntheses/reactive-bins-kapasitor-mantigi|Kapasitör karar mantığı]].

## Kaynaklar
- [Reactive_Bins.ipynb](/Users/ak/Envs/python_ws/reactive_optimiser/Reactive_Bins.ipynb), 13–14, 20, 28–29 ve 35. hücreler.
