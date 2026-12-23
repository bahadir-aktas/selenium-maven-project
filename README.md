# selenium-maven-project

**İki aşamalı** bir **Selenium** test projesi: ikinci test yalnız birinci test geçerse çalışır. Birinci test geçmezse ikincisi hata vermez, **atlanır**.

Proje, testlerin birbirine nasıl bağlanabileceğini küçük bir örnekle gösterir. İki test de Google'ın ana sayfasını açıp sayfa başlığını kontrol eder.

> Bu, iki aşamalı test yapısının **temel hâlidir**. Aynı yapının gerçek bir dosya yükleme testinde kullanıldığı gelişmiş hâli: [selenium-file-upload](https://github.com/bahadir-aktas/selenium-file-upload)

## İki aşamalı test

```
1. AŞAMA: Ön kontrol                 2. AŞAMA: Asıl test

Başlık beklenen gibi mi?  -- evet -->  Test çalışır
          |
          +---------------- hayır -->  Test atlanır
```

**Neden iki aşama?** Ön kontrol geçmediyse asıl testi çalıştırmak bir şey öğretmez; arka arkaya gelen hatalar da sorunun nerede başladığını gizler. Atlanan test "denenmedi" demektir, böylece bakılacak yer bellidir: ön kontrol.

### 1. Aşama: Ön kontrol

1. Chrome arka planda açılır ve Google'ın ana sayfasına gidilir.
2. Sayfa başlığı, kodda yazan beklenen başlıkla karşılaştırılır; ikisi birebir aynı olmalıdır.
3. Aynıysa ön kontrol "geçti" olarak işaretlenir; ikinci aşama bu işarete bakar. Farklıysa test başarısız olur ve işaret konmaz.
4. Tarayıcı kapatılır.

### 2. Aşama: Asıl test

1. Tarayıcı açılmadan önce ön kontrolün işaretine bakılır. İşaret yoksa test burada atlanır.
2. İşaret varsa yeni bir tarayıcı açılır ve Google'ın ana sayfasına gidilir.
3. Sayfa başlığı ekrana yazılır ve içinde "Google" geçtiği doğrulanır.

### Aşamaların sırası

Test sınıfları alfabetik sırayla çalışacak şekilde ayarlanmıştır (`pom.xml`). `PreCheckTest` adı `RealTest`'ten önce geldiği için ön kontrol her zaman önce çalışır.

## Atlanma ve geçme durumu

Sonuç, ön kontrolün beklediği başlığa göre değişir. Repodaki kodda bu başlık, atlanma durumunu göstermek için **bilerek** `Googe` olarak yazılmıştır. Sayfanın gerçek başlığı "Google" olduğu için ön kontrol geçmez ve asıl test atlanır:

| Beklenen başlık | 1. aşama | 2. aşama |
|---|---|---|
| `Googe` (repodaki hâli) | Başarısız | Atlanır |
| `Google` | Geçer | Çalışır ve geçer |

## Temelden gelişmişe

Buradaki yapı, [selenium-file-upload](https://github.com/bahadir-aktas/selenium-file-upload) projesinde bir adım ileri taşındı. İkisinde de ön kontrol geçmezse ikinci aşama atlanır; değişen, ikinci aşamanın yaptığı iştir:

| | Bu proje (temel) | selenium-file-upload (gelişmiş) |
|---|---|---|
| **1. aşama** | Google'ın sayfa başlığını kontrol eder | Yükleme sitesinin sayfa başlığını kontrol eder |
| **2. aşama** | Aynı sayfanın başlığına yeniden bakar | Beş dosyayı kontrol eder, siteye yükler, sonucu doğrular |
| **Tarayıcı** | Her aşama kendi tarayıcısını açar | İki aşama aynı tarayıcıyı kullanır |

## Dosyalar

Kodun tamamı `src/test/java/com/example` klasöründedir:

| Dosya | Ne işe yarar? |
|---|---|
| `PreCheckTest.java` | 1. aşama: ön kontrol |
| `RealTest.java` | 2. aşama: asıl test |
| `TestStatus.java` | Ön kontrolün sonucunu tutar; iki aşama bu dosya üzerinden bağlanır |

## Teknolojiler

Java 17 · Selenium 4 · JUnit 4 · Maven

Proje Linux üzerinde geliştirildi; testler ChromeDriver'ı `/usr/local/bin/chromedriver` yolunda arar.
