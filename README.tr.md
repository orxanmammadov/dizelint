# DizeLint

[**Tarayıcıda dene**](https://orxanmammadov.github.io/dizelint/) · [Çevrimdışı uygulamayı indir](https://github.com/orxanmammadov/dizelint/raw/refs/heads/main/index.html) · [İngilizce kılavuz](README.md)

DizeLint, bir uygulamanın kaynak dil dosyasını (JSON, JavaScript, TypeScript, ARB, Android XML, PHP veya YAML) çevirileriyle karşılaştırır. Örneğin `{{city}}` değişkeni yanlışlıkla `{{şehir}}` olarak çevrildiyse bunu gösterir. Yüzde işaretinin Türkçede sayının önüne alınmasını hata saymaz.

## GitHub projesi denetleme

Sayfada **GitHub projesi** düğmesine bas ve `github.com/sahip/ad` gibi bir adres gir. Projenin bütün dilleri, tamamlanma yüzdeleri ve bozuk metinleri görünür. İndirme veya kurulum gerekmez. **GitHub’da göster** hatalı satırı açar. **Projeye rapor**, bozuk çevirileri satır bağlantılarıyla İngilizce bir metin olarak hazırlar. Göndermeden önce metni kontrol et ve projenin katkı rehberini oku.

Yalnızca herkese açık projeler açılır. Sayfanın interneti kullanan tek bölümü budur, kendi dosyaların gönderilmez. GitHub oturum açmadan saatte 60 isteğe izin verir.

## Kurulum gerektirmeyen deneme

1. `index.html` dosyasını bilgisayarına indirip tarayıcıda aç. Örnekteki Türkçe çeviride bilerek bırakılmış beş bulgu var.
2. **Öneriyi uygula** düğmesine bas. **Geri al** ile önceki hâle dönebilirsin.
3. **Klasör aç** düğmesine bas veya klasörü sayfaya bırak. Her dil için tamamlanma yüzdesi ve hata sayısı görünür. Bir dile tıklayıp düzeltmeye başla.
4. Yalnızca iki dosyayı karşılaştırmak için onları **Kaynak** ve **Çeviri** alanlarına bırak. Kalem simgesiyle metni doğrudan yapıştırabilirsin.
5. Bulguları gözden geçir. **Çeviriyi indir** değişikliklerini yeni bir dosyaya kaydeder. **Rapor** tüm bulguları JSON olarak indirir. Rapor önerilen metinleri de içerir.

Dosyalar cihazında kalır. Sekmeyi kapatmadan önce değişikliklerini indir. Tarayıcı sürümü dosya başına 5 MB kabul eder. Büyük dosyalar için komut satırını kullan.

## GitHub Actions ile çeviri kontrolü

[Örnek iş akışındaki](README.md#check-a-pull-request-with-github-actions) dosya yollarını projenle eşleştir. Çevirilerin henüz eksikse varsayılan ayarlarla başlayabilirsin. Kaynak metinle aynı kalan ICU dalları uyarı olarak gösterilir. Örneğin “all 5 koltuk” ifadesinde sayı doğru görünse de “all” çevrilmemiş olabilir. Uyarıyı değerlendirmeden otomatik düzeltme yapma.

Aynı denetimi bağımlılık kurmadan Node.js 20 veya üstü ile proje klasöründe çalıştırabilirsin. Dosya yolları bu klasöre göre yazılmalı.

```sh
node review.cjs examples/en.json examples/az.json
```

## Komut satırı

Node.js 20 veya daha yeni bir sürümle proje klasöründe çalıştır.

```sh
npm ci
npm test
node bin/dizelint.js examples/en.json examples/az.json
node bin/dizelint.js examples/en.json examples/tr.json --only placeholder,icu
node bin/dizelint.js examples
```

Klasör verirsen bütün diller bulunup İngilizce dosyalarla karşılaştırılır. `en.json`, `en/common.json` ve `messages.en.json` düzenleri tanınır. Kaynak dil İngilizce değilse `--source-language tr` gibi belirt. Dil başına klasör kullanılan projelerde hiç oluşturulmamış çeviri dosyaları da bildirilir. GitHub Actions için aynı iş `directory: locales` ayarıyla yapılır.

`dizelint locales --fix`, `{şehir}` yerine `{city}` yazmak gibi kesin değişken düzeltmelerini bütün dosya türlerine uygular. Yalnızca değişken değişir. Laravel dosyalarında bilinmeyen adın ekini ayırt edemez: `:adın`, `:name` olur ve eki yeniden yazman gerekir. Önce çalışmanı commit’le, sonra farkı gözden geçir. `--format table` her dilin tamamlanma yüzdesini gösterir. GitHub Actions aynı tabloyu çalışmanın özet sayfasına ekler.

`export default { … }` içeren `en.ts` ve `tr.js` gibi JavaScript ve TypeScript dosyaları da okunur, `enUS.ts` ve `trTR.ts` adları tanınır. Kod çalıştırılmaz. Fonksiyon gibi hesaplanan değerlerin yalnızca varlığına bakılır.

Aynı anahtar iki kez yazılmışsa ilk metin kaybolur. DizeLint bunu bildirir ve dosyanın kalanını denetlemeye devam eder.

Laravel gibi projelerin `return [ … ];` biçimindeki PHP dil dosyaları da okunur. PHP kodu çalıştırılmaz. `:name` değişkenleri denetlenir, `:nameın` gibi ek almış kullanımlar kabul edilir. Laravel’in JSON dosyaları için `--syntax laravel` kullan.

Flutter’ın `.arb` dosyaları komut satırında, GitHub Action’da ve tarayıcı sayfasında denetlenir. `@` ile başlayan açıklama anahtarları karşılaştırılmaz. Dosya adıyla uyuşmayan `@@locale` hata sayılır, çünkü Flutter bu durumda derlemeyi durdurur.

Android projelerinin `values/strings.xml` dosyaları `values-tr/strings.xml` gibi çevirileriyle karşılaştırılır. `%1$s` gibi değişkenler ve çoğul biçimleri denetlenir. Eksik çeviride Android İngilizce metni gösterir, bu yüzden önce `--only placeholder,type,blank,plural,tag` ile bozuk çevirileri aramak iyi bir başlangıçtır.

Rails, Symfony ve vue-i18n projelerinin `.yml` ve `.yaml` dosyaları da okunur. `%{name}` ve `%name%` değişkenleri denetlenir. Türkçe bir Rails dosyası yanlışlıkla `en:` ile başlıyorsa hata verilir. Bütün bu dosyalar tarayıcı sayfasında da açılır ve düzenlenir. Dosyanın düzeni, tırnakları ve yorumları korunur. Kod olan veya birkaç anahtarın paylaştığı değerler elle değiştirilmelidir. JSON ve ARB dışındaki dosyalarda anahtar silmek de elle yapılır.

Ayarları `dizelint.config.json` dosyasına yazarsan yalnızca `dizelint` komutu yeterli olur. `folders`, `sourceLanguage`, `ignore`, `only`, `syntax`, `baseline` ve `strict` ayarları kullanılabilir. Örnek [İngilizce kılavuzda](README.md#keep-settings-in-a-file).

İlk denetim başarılı olur. İkinci denetim iki değişken sorunu bulur. Çıkış kodu 0 başarılı denetimi, 1 bulguları, 2 dosya veya kullanım hatasını gösterir. Fazladan anahtarlar yalnızca `--strict` kullanılırsa denetimi başarısız kılar.

`--format github` ile GitHub Actions üzerinde satır açıklamaları oluşturabilirsin. Eski bulguları bir kez `--format json` ile kaydet. Sonraki denetimlerde `--baseline önceki.json` ile yalnızca yeni sorunları gör. Dosya yollarını değiştirme.

Basit modda `{ad}`, `{{ad}}`, `%s`, `%d`, Python’un `%(ad)s` biçimi ve `{0:N2}` gibi .NET yuvaları değişken sayılır. `<b>` veya `<0>` gibi etiketler kaybolursa uyarı verilir. Kaynakla aynı bırakılmış cümleler uyarı olarak gösterilir. “Email” gibi kısa etiketler ve özel adlar bildirilmez. `_one` ve `_other` gibi çoğul anahtarlar, dosya adından anlaşılan dile göre denetlenir; dil anlaşılamazsa `--locale` kullan. `%50si` gibi ek almış yüzdeler değişken sayılmaz.

Denetim çevirinin anlamını değerlendirmez. ICU çoğul kategorileri dillere göre değişebilir. Araç değişkenleri tüm ileti düzeyinde karşılaştırır. Her dalı ve sonucu uygulamada ayrıca dene.

[MIT lisansı](LICENSE) · [Katkı rehberi](CONTRIBUTING.md)
