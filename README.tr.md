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

**Yöntem:** Küçük bir Spring Boot projesinde dört görev. Her görev 2 kez skill olmadan, 2 kez skill ile ve her seferinde projenin temiz bir kopyasında çalıştırıldı. Sonuçlar, çalıştırmalardan önce yazılmış kontrol listeleriyle değerlendirildi.

| Görev | Kontrol | Skill'siz | Skill'li |
|---|---|---|---|
| REST API | Liste endpoint'inde sayfalama | 0/2 | 2/2 |
| REST API | Controller advice ile merkezi hata yönetimi | 0/2 | 2/2 |
| REST API | Validasyon hatalarının alan alan dönmesi | 0/2 | 2/2 |
| REST API | Kodu tekrar eden yorumlar | 1/2 | 0/2 |
| Kod inceleme | Bulunan yerleştirilmiş sorun (8 üzerinden) | 7 ve 7 | 8 ve 8 |
| Kod inceleme | Sorunların önem derecesiyle etiketlenmesi | 0/2 | 2/2 |
| Dockerfile | Multi-stage, önce bağımlılıklar, sabit versiyon, root olmayan kullanıcı, .dockerignore | 2/2 | 2/2 |
| Dockerfile | Çalıştırılabilir jar | 2/2 (Dockerfile'da yama ile) | 2/2 (pom.xml'de düzeltilerek) |
| Unit test | JUnit 5, AssertJ, Mockito, tüm uygulamayı ayağa kaldırmadan | 2/2 | 2/2 |
| Unit test | shouldX_whenY formatında test isimleri | 0/2 | 2/2 |

### Gerçek çıktı: hata yönetimi ve sayfalama

Skill olmadan:
```java
@ResponseStatus(HttpStatus.NOT_FOUND)
public class ProductNotFoundException extends RuntimeException {

    public ProductNotFoundException(Long id) {
        super("Product not found: " + id);
    }
}

@GetMapping
public List<ProductResponse> findAll() {
    return productService.findAll();
}
```

Skill ile:
```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ProductNotFoundException.class)
    public ProblemDetail handleProductNotFound(ProductNotFoundException exception) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, exception.getMessage());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail handleValidationFailure(MethodArgumentNotValidException exception) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "Request validation failed");
        problem.setProperty("errors", fieldErrors(exception));
        return problem;
    }
    // ...
}

@GetMapping
public PageResponse<ProductResponse> getAll(@PageableDefault(size = DEFAULT_PAGE_SIZE) Pageable pageable) {
    return PageResponse.from(productService.getAll(pageable));
}
```

### Gerçek çıktı: inceleme modu

Skill ile yapılan bir incelemeden iki satır:
```
[high] ProductController.java:25 — entity used as request body — any client can send id and viewCount. With an existing id, save() overwrites that product instead of creating a new one. Fix: accept a CreateProductRequest record (only name and price) and build the entity in the service.
[medium] ProductService.java:22 — boolean flag parameter — save(product, boolean applyDiscount) hides two behaviours, and the controller always passes true. Fix: create without the flag and move the discount into a named method, e.g. Product.applyBulkDiscount() or a PricingPolicy.
```

### Dürüst notlar

- Skill'siz kod da iyiydi. Constructor injection, record DTO'lar, `@Valid`, 201 Created, read-only transaction ve `orElseThrow` her API denemesinde vardı. Skill'siz incelemeler de bizim yerleştirmediğimiz gerçek hatalar buldu: eşzamanlı isteklerde kaybolan görüntülenme sayıları ve yuvarlanmayan indirimli fiyatlar gibi.
- Skill'in asıl değeri **tutarlılık**: her seferinde aynı şekilde uygulanmasını istediğin kararları garanti altına alıyor.
- Unit testler: Kalitede gerçek bir fark yok, sadece isimlendirme stili farklı. Skill olmadan yazılan Dockerfile'lar bazen skill'in istemediği ek build-cache teknikleri kullandı.
- Maliyet: Göreve göre yaklaşık aynıdan %25 fazlasına kadar.
- Küçük örneklem: Her durum için 2 deneme, tek model. Bu kapsamlı bir ölçüm değil, sonuçlar değişebilir.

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
