# spring-clean-code

[English](README.md)

Claude Code için, Java ve Spring Boot projelerine özel sade bir Clean Code skill'i.

## Neden bu skill?

- **Sade:** Yaklaşık 80 satır kural, uzun açıklama yok. Örnekler ayrı bir dosyada duruyor ve sadece gerektiğinde okunuyor.
- **Kapsamı belli:** Sadece Claude Java veya build dosyaları (`*.java`, `pom.xml`, `build.gradle`) üzerinde çalışırken devreye giriyor. Diğer projelerde araya girmiyor.
- **Gerekene kadar sıfır maliyet:** `paths` ayarı sayesinde skill, Claude eşleşen bir dosyayı okuyana kadar listede bile görünmüyor. Yani Java olmayan projelerde ve oturumlarda hiç token harcamıyor. Proje seviyesi kurulumla yapılan testte doğrulandı: Python projesinde skill hiç görünmedi, Java projesinde ise ilk `.java` dosyası okunur okunmaz devreye girdi.
- **Pratik:** Klasik Clean Code kurallarının yanında somut Java, Spring Boot ve Docker pratikleri.

## Neleri kapsıyor?

- İsimlendirme, fonksiyonlar, yorumlar, sınıflar ve nesneler
- Java: record, Optional, null yönetimi, exception'lar, loglama
- Spring Boot: constructor injection, DTO, validasyon, merkezi hata yönetimi, transaction, konfigürasyon
- Testler: JUnit 5, AssertJ, Mockito, slice testler
- Docker: bağımlılık katmanını önbellekleme, multi-stage build, root olmayan kullanıcı
- "Abartma" kuralları: gereksiz interface, pattern ve katman yok
- İnceleme modu: sorunlar önem derecesine göre `[high|medium|low] dosya:satır — kural — çözüm` formatında listelenir

## Kurulum

**Tüm projeler için (kullanıcı seviyesi, önerilen):**
```bash
git clone https://github.com/serdarumut/spring-clean-code.git
mkdir -p ~/.claude/skills
cp -r spring-clean-code/skills/spring-clean-code ~/.claude/skills/
```

**Tek bir proje için (proje seviyesi):**
```bash
git clone https://github.com/serdarumut/spring-clean-code.git
mkdir -p projen/.claude/skills
cp -r spring-clean-code/skills/spring-clean-code projen/.claude/skills/
```
Ekibinle paylaşmak için `.claude/skills` klasörünü commit'le. Not: Skill proje klasörünün içinde durduğunda, Claude kodu incelerken `SKILL.md` dosyasına normal bir dosya olarak da rastlayabilir. Bunun bir zararı yok, ama kullanıcı seviyesi kurulum daha temiz çalışır.

## Kullanım

- **Otomatik:** Java veya Spring Boot projende her zamanki gibi çalış. Claude eşleşen bir dosyayı okuduğu ya da düzenlediği anda skill kullanılabilir hale gelir ve iş uygun olduğunda Claude onu yükler.
- **Elle:** `/spring-clean-code` yazıp isteğini ekle:
  ```
  /spring-clean-code ProductController'a güncelleme endpoint'i ekle
  /spring-clean-code ProductService'i incele
  ```
  `paths` ayarı yüzünden bu komut, oturumun en başında Claude bir Java veya build dosyası okuyana kadar görünmez. Henüz yoksa "ProductService'i incele" gibi normal bir istekle başla.

### Sadece elle çalışsın

Skill'in sadece sen çağırdığında çalışmasını istiyorsan, `SKILL.md` dosyasının üst kısmındaki (frontmatter) `paths` bloğunu silip yerine `disable-model-invocation: true` yaz:
```yaml
---
name: spring-clean-code
description: ...
disable-model-invocation: true
---
```
Böylece komut her zaman kullanılabilir olur ve Claude skill'i kendiliğinden hiç yüklemez. Açıklaması da bağlama yüklenmediği için sen çağırana kadar yine hiç token harcamaz. `paths` ile `disable-model-invocation`'ı birlikte kullanma: komut, bir Java dosyası okunana kadar gizli kalır.

## Skill'li ve skill'siz

Küçük bir Spring Boot projesinde Claude'a aynı görevi iki kez verdik: *"Ürünler için REST API ekle: oluşturma, id ile getirme, listeleme ve güncelleme."*

Dürüst olmak gerekirse: Skill'siz kod da zaten iyiydi. Constructor injection, record DTO'lar, `@Valid`, 201 Created, read-only transaction ve `orElseThrow` her iki versiyonda da vardı. Güncel modeller temel Spring pratiklerini zaten biliyor. Skill'in asıl değeri **tutarlılık**: her seferinde aynı şekilde uygulanmasını istediğin kararları garanti altına alıyor.

Skill'in değiştirdikleri:
- **Sayfalama:** Skill olmadan liste endpoint'i tüm ürünleri tek seferde döndürüyordu. Skill ile `Pageable` ve bir `PageResponse` DTO'su kullanıldı.
- **Merkezi hata yönetimi:** Skill olmadan exception sınıfının üstünde `@ResponseStatus` vardı. Skill ile `@RestControllerAdvice` ve `ProblemDetail` kullanıldı, validasyon hataları da alan alan dönüyor.
- **Gereksiz yorum yok:** Kodu tekrar eden Javadoc yorumları kalktı.
- **İsimlendirilmiş sabitler:** Çıplak `20` yerine `DEFAULT_PAGE_SIZE`.

Bu tek bir denemenin sonucu, kapsamlı bir ölçüm değil. Sonuçlar denemeden denemeye ve modelden modele değişebilir.

## Yapı

```
skills/spring-clean-code/
├── SKILL.md                 # kurallar, skill devreye girince yüklenir
└── references/
    └── examples.md          # önce/sonra örnekleri, sadece gerektiğinde okunur
```

## Kaynak

Kurallar Robert C. Martin'in *Clean Code: A Handbook of Agile Software Craftsmanship* kitabına dayanıyor. Kendi cümlelerimizle özetlendi ve Java, Spring Boot ve Docker pratikleriyle genişletildi. Bu proje yazarla ya da yayıneviyle bağlantılı değildir ve onlar tarafından onaylanmamıştır.

Yazar: [@serdarumut](https://github.com/serdarumut)

## Lisans

[MIT](LICENSE)
