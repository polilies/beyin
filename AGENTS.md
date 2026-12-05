# Beyin — Vault şeması

## Amaç
Bu vault, kişisel araştırmaları, okumaları, iş ve öğrenme notlarını kaynaklarıyla birlikte biriktiren genel amaçlı bir bilgi arşividir. Konu alanı kullanıcıyla birlikte zamanla daraltılabilir. Çalışma dili Türkçedir; özgün adlar ve alıntılar korunur. Temel desen: [[SKILL]].

## Başlangıç
Her oturumda bu şemayı, `index.md` dosyasını ve `log.md` içindeki son girişleri oku. Kullanıcının talebini INGEST, QUERY, LINT veya şema bakımı olarak ele al. Mevcut dosyaları incelemeden üzerine yazma.

## Klasörler
- `raw/articles/`: kullanıcı tarafından eklenen makaleler ve web kırpıntıları.
- `raw/papers/`: kullanıcı tarafından eklenen akademik kaynaklar.
- `raw/transcripts/`: kullanıcı tarafından eklenen konuşma ve toplantı kayıtları.
- `raw/assets/`: kullanıcı tarafından eklenen PDF, resim ve diğer ekler.
- `sources/`: her ham kaynağın özeti ve kaynak kimliği.
- `entities/`: kişi, kuruluş, ürün ve yer sayfaları.
- `concepts/`: tek bir kavramı açıklayan atomik sayfalar.
- `decisions/`: kararlar, gerekçeleri ve dayanakları.
- `syntheses/`: tek bir soru veya fikri ele alan kaynaklar arası sentezler.
- `archive/`: kullanım dışı sayfalar; geçmişleri korunur.
- `index.md`: aktif wiki sayfalarının kategorili kataloğu.
- `log.md`: yalnızca sonuna eklenen operasyon kaydı.
- `SKILL.md`, `AGENTS.md`, `CLAUDE.md`, `Welcome.md`: yöntem, şema ve kullanım belgeleri; araştırma kaynağı değildir.

## Sayfa ve adlandırma standardı
Dosya adlarını küçük harfli ASCII kebab-case yaz: `concepts/bilgi-yonetimi.md`. Başlıkta Türkçe ve varlığın özgün adı kullanılabilir. Aynı varlığın mevcut sayfasını ve `aliases` alanını kontrol ederek mükerrer sayfa açma.

Bilgi sayfalarında şu frontmatter alanlarını kullan:
```yaml
title: "Sayfa başlığı"
type: concept
created: YYYY-MM-DD
updated: YYYY-MM-DD
status: active
tags: []
aliases: []
sources: []
```
`type`: source, entity, concept, decision veya synthesis. `status`: active, draft, disputed veya archived. `sources` içinde ham dosyaların vault'a göre yollarını belirt. Taslaklarda kaynak bulunmayabilir; böyle sayfalara doğrulanmış iddia yazma.

Başlık sırası: `# Başlık`, `## Özet`, `## Bulgular`, `## Çelişkiler ve belirsizlikler`, `## İlgili sayfalar`, `## Kaynaklar`. Gereksiz boş bölümleri atla. Kaynak özetinde ayrıca özgün başlık, yazar, yayın tarihi, URL (varsa), ham dosya yolu ve işleme tarihini belirt; bilinmeyen bilgileri uydurma.

Her önemli iddianın hemen yanında ham kaynağa dosya bağlantısı ve mümkünse sayfa, bölüm veya zaman damgası ver. `sources` frontmatter alanı tek başına iddia düzeyinde atıf yerine geçmez. Ajan çıkarımlarını açıkça “Çıkarım” olarak işaretle ve dayanaklarını göster. Kullanıcının beyanlarını kullanıcı beyanı olarak belirt.

Wiki bağlantıları vault köküne göre, uzantısız ve açıklamalı olabilir: `[[concepts/bilgi-yonetimi|Bilgi yönetimi]]`. Ham dosyalara uzantıyla bağlan. Hedefi olmayan wiki bağlantısı oluşturma; eksik konuyu düz metinle açık soru olarak kaydet. Bağlantı verilen ilgili sayfalarda geri bağlantı veya ilgili sayfalar bölümünü kontrol et; anlamlı ilişkileri iki yönde koru.

## INGEST
1. Kullanıcının gösterdiği ham kaynağı oku. `raw/` içine dosya ekleme veya dosya değiştirme; kullanıcı ekler. Kaynak yoksa içerik üretme.
2. Ana bulguları, kapsamı ve belirsizlikleri kullanıcıya kısa bir güncellemeyle bildir. Kullanıcı ayrıca istemedikçe rutin işlem için onay bekleme; önemli yorum belirsizliğini görünür bırak.
3. `sources/` altında kaynak özeti oluştur veya mevcut özeti güncelle. Aynı kaynağı tekrar işlerken mükerrer sayfa açma.
4. İlgili varlık, kavram, karar ve sentez sayfalarını incele; gerekli atomik sayfaları oluştur veya güncelle.
5. Yeni ve eski iddialar çelişiyorsa ikisini de kaynaklarıyla koru, ilgili sayfalarda görünür biçimde işaretle. Doğrulanmamış çözüm üretme.
6. İlgili sayfaları ve gelen/giden bağlantıları kontrol et. `index.md` kataloğuna her aktif bilgi sayfasını bir satırlık açıklamayla ekle.
7. `log.md` sonuna zaman damgası, kaynak yolu, oluşturulan/güncellenen sayfalar ve açık sorunları ekle.

Varsayılan: kullanıcı tek kaynak verirse tek kaynak, toplu işleme isterse belirtilen kaynaklar işlenir. Ham klasördeki bütün dosyaları kendiliğinden işleme.

## QUERY
1. Önce `index.md`, ardından ilgili sayfalar ve gerekli ham kaynakları oku.
2. Cevabı kaynaklarla destekle; bilgi eksikliği ve çıkarımları ayır.
3. Yeniden kullanılabilir yeni bulguları tek fikirli atomik sayfalara geri dosyala. Tek bir sohbet/session özeti oluşturma. Yeni değer yoksa gereksiz sayfa açma.
4. Güncellenen sayfalar için bağlantıları ve kataloğu güncelle. Anlamlı sorguyu ve varsa dosyalama yollarını günlüğe ekle.

## LINT
Kullanıcı istediğinde ve her ingest sonunda etkilenen sayfalarda kontrol yap: kırık bağlantılar, katalog eksikleri, yetim bilgi sayfaları, eksik kaynaklar/frontmatter, mükerrer varlıklar, tek yönlü ilişkiler, çelişkiler ve güncelliğini yitirmiş iddialar. Ham kaynağı bulunmayan iddiaları işaretle. Henüz sayfası olmayan kavramları ve araştırılacak boşlukları öner; boşlukları tahminle doldurma. Kaynakların eski olması tek başına iddianın yanlış olduğunu göstermez.

Biçim, katalog ve açık bağlantı hatalarını güvenle düzelt. İçerik çelişkilerini silme; raporla. Kontrolün kapsamını, bulguları, düzeltmeleri ve açık sorunları günlüğe yaz. Harici araştırma gerekiyorsa mevcut kaynaklardan ayrı tut; kullanıcı ham kaynağı eklemeden `raw/` içine yazma.

## Değişmez kurallar ve şema evrimi
- `raw/` içeriğini asla yazma, değiştirme, taşıma veya silme. İlk kurulumda boş klasörleri oluşturmak dışında yalnızca oku.
- Kaynaksız bilgi iddiası, uydurma alıntı veya uydurma atıf oluşturma.
- Çelişkiyi gizleme veya sessizce eski iddiayı kaldırma.
- Sayfa silme; gerekirse `archive/` altına taşı, `status: archived` yap ve tarihini koru. Gelen bağlantıları çöz, katalogdaki aktif kaydı kaldır ve arşiv kaydı ekle.
- Günlük girdilerini geriye dönük değiştirme; düzeltmeleri yeni bir girişte belirt.
- Şema değiştiğinde gerekçeyi ve etkilenen sayfaları günlüğe ekle. Eski sayfaların hangi kurala göre uyarlanacağını belirt; ham kaynaklara dokunma.

## Harici yerel kaynakların ingest edilmesi
Kullanıcı vault dışında bir yerel kaynağı gösterip bulgularını ingest etmeyi istediğinde, dosyayı salt okunur kaynak olarak doğrudan referansla; `raw/` altına kopyalama. Böyle sayfalarda `sources` alanına mutlak kaynak yollarını, kaynak özeti içine dosya bağlantılarını, inceleme tarihini ve mümkünse SHA-256 değerlerini yaz. İddia yanında dosya ve hücre/sayfa konumunu belirt. Harici bağlantılar vault taşındığında bozulabilir; yerel ham kopya bulunmadığını açıkça kaydet. Bu kural `sources` alanında vault'a göre raw yolu zorunluluğunun bu durum için istisnasıdır. Önceki raw kaynaklı sayfalarda değişiklik gerekmez.
