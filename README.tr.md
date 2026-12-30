<img src="assets/yokla.svg" width="96" alt="">

# Yokla

[English](README.md) · **Türkçe**

HTTP API'lerini denemek için küçük bir Windows programı. OpenAPI ya da Swagger tanımını okuyup doldurulacak alanlarıyla birlikte bir istek klasörüne çevirir, giriş yaptığında token'ı kendisi alır, birkaç isteği kısa bir komutla art arda çalıştırır. [iyi](https://iyi.dev) diliyle, [kilim](https://github.com/Tuntii/kilim) kullanılarak yazıldı. İngilizce açılır, ayarlardan Türkçe seçilir.

![Bir API isteği ve yanıtı](docs/main.tr.jpg)

## İndirme

`Yokla.exe` [sürümler sayfasında](https://github.com/hakansen/iyi-yokla/releases/latest). Kurulumu yok. Kod imzası olmadığı için SmartScreen ilk açılışta uyarabilir: **Ek bilgi > Yine de çalıştır**.

## API açmak

**API aç** düğmesine basıp sunucunun adresini, tanımın adresini ya da bir dosyayı ver. OpenAPI 3 ve Swagger 2, JSON veya YAML olarak okunur. Yalnızca sunucunun adresini verirsen Yokla tanımı bilinen yerlerde (`/openapi.json`, `/swagger/v1/swagger.json`, `/v3/api-docs` ve birkaç yer daha) ve Swagger sayfasının içinde arar.

- Her yol, tanımdaki başlığının altında bir istek olur.
- Yol, sorgu, başlık ve gövde parçaları alan olur. Gövde örnek bir içerikle gelir.
- **Yeniden oku**, API'deki değişiklikleri alır ve doldurduklarını korur. API'den kalkmış istekler silinir.

Adresi kendin yazıp Enter'a da basabilirsin. İçindeki `{ad}` yazımları alana dönüşür.

Açtığın her istek, kendi yanıtıyla ayrı bir sekmede durur. Orta tuş, çarpı ya da Ctrl+W kapatır. Kaydetmeden kapattığını durum çubuğundan geri alabilirsin.

## Klasörler

Klasörü fareyle tutup listede istediğin yere taşıyabilirsin. Sağ tık adını değiştirir, taşır ya da siler.

Bir klasöre tıklayınca isteklerinin ortak ayarları üç sekmede açılır.

**Değişkenler** sekmesinde her satırda bir ad ve bir değer vardır. Adreste, başlıkta, alanda ya da gövdede `{{base}}` yazdığın yere `base` değeri gelir.

![Bir klasörün kimlik ayarları](docs/auth.tr.jpg)

**Kimlik** sekmesinde her yöntem ayrı bir karttır: Bearer token ya da JWT, kullanıcı adı ve parola, başlıkta ya da adreste giden API anahtarı. Klasörün her isteğine eklenir, yalnızca `base` sunucusuna gider. Boş bırakılan gönderilmez.

Token kendiliğinden dolar. O sunucudan gelen yanıtta `access_token`, `token`, `jwt` ya da `bearer` gibi bir alan varsa alınır, `refresh_token` da aynı adlı değişkene yazılır. JWT ise ne kadar daha geçerli olduğu kartta görünür. İstemezsen kutucuğun işaretini kaldır.

![Bir klasörün komutları](docs/commands.tr.jpg)

**Komutlar** birkaç isteği art arda çalıştırır. Birini açınca adımları görünür:

| Adım | Ne yapar |
| --- | --- |
| İstek gönder | klasördeki bir isteği gönderir; yolundaki `{ad}` bu adıma özel doldurulabilir |
| Değişkene yaz | son yanıttan `$.id` ya da `$.data[0].id` gibi bir değeri, ya da bir metni yazar |
| Bekle | verilen milisaniye kadar bekler |

Komut, iyi gitmeyen ilk istekte durur. Komutlar soldaki listede de görünür, tıklayınca çalışır.

## Kod ve yanıt

![Bir isteğin kodu](docs/code.tr.jpg)

Yanıtın yanındaki `</>` isteği kod olarak açar: cURL, JavaScript fetch ve axios, XMLHttpRequest, jQuery, Python, PowerShell, PHP, C#, Go ya da wget. **Çalıştır** kodu bu bilgisayarda çalıştırıp çıktısını gösterir. Bu cURL, fetch, Python, PowerShell, PHP ve Go için, programı kuruluysa olur; ötekiler kopyalanır. Kodda gerçek değerler, token'ın da yazar, paylaşmadan önce bak.

Yanıtta bir değeri seçip **Değişkene ata** düğmesine ya da Ctrl+D'ye bas, sağ tık da olur. Ad, değerin anahtarından gelir.

JSON ve XML gövdede de yanıtta da renklidir. **Biçimlendir** gövdeyi düzenler. Eşi olmayan ayracın ya da etiketin altı çizilir, üstteki satır yerini ve orada ne beklendiğini söyler. İmleç bir JSON ayracının yanındayken eşi de vurgulanır.

## Kurallar

Yanıtın nasıl olması gerektiği, isteğin **Kurallar** sekmesinde seçilir: durum kodu (`200`, ya da 200 ile 299 arası için `2xx`), en uzun süre ya da yanıtta geçmesi gereken bir metin. Metinde boşluk ve satır sonları sayılmaz. Kural yoksa 100 ile 399 arasındaki her durum iyi sayılır.

## Yokla sayfası

![Yoklanan istekler](docs/checks.tr.jpg)

**Yokla** düğmesi kayıtlı isteği **Yokla** sayfasına ekler, orada belirli aralıklarla gönderilir. Her çubuk bir yoklamadır: yükseldikçe yavaş, kural tutmadıysa kırmızı. Bir adres bozulunca ve düzelince haber verilir. Yalnızca GET, HEAD ve OPTIONS istekleri yoklanabilir, çünkü ötekiler sunucuda bir şeyi değiştirebilir.

## Yardım ve ayarlar

Sağ üstteki soru işareti her bölümün ne işe yaradığını kısaca anlatır.

Sağ üstteki dişli ya da Ctrl+virgül ayarları açar. Dil, sen Türkçe seçene kadar İngilizcedir. Tema Windows'a uyar ya da hep açık veya koyu kalır. Yazı boyutu büyük monitörler için %100 ile %200 arasında seçilir, düğmeler ve satırlar da birlikte büyür. Seçim hemen geçerli olur, açık sekmeler durur. Pencere, kapattığın yerde ve boyutta açılır.

## Tuşlar

F1 bulunduğun sayfanın yardımını açar. Ctrl+O API açar, Ctrl+N yeni istek başlatır, Ctrl+Enter gönderir, Ctrl+S kaydeder, Ctrl+W sekmeyi kapatır, Ctrl+L adrese, Ctrl+P istek listesine, Ctrl+F yanıtta aramaya gider, F3 sonraki eşleşmeyi bulur, Ctrl+D seçimi değişkene atar.

## Derleme

Windows 10 ya da 11, iyi 0.22.0 ve Visual C++ derleme araçları gerekir.

```powershell
iyi build --release yokla.iyi -o Yokla.exe
```

Testler: `iyi test test`

## Sınırlar

- Klasörler `%LOCALAPPDATA%\Yokla\folders.dat` dosyasında, Windows kullanıcına göre şifrelenmiş olarak durur. Dosyanın kopyası başka bilgisayarda okunamaz. Ayarlar yanındaki `settings.json` dosyasındadır.
- Tanımın başka dosyalara verdiği başvurular izlenmez.
- Dosya yükleme ve tarayıcıdan OAuth girişi yok; öyle bir token'ı değişkenlere yapıştır.
- Yoklama yalnızca pencere açıkken çalışır, çubuklar kapanınca silinir.
- Yanıt en çok 5 MB, API tanımı en çok 40 MB olabilir.
- TLS 1.3 bilmeyen sunucuya Windows'un kendi kitaplığıyla bağlanılır. Orada iptal edilen istek, sunucu yanıt verene ya da 30 saniye dolana kadar sonrakini bekletir.

## Geliştirici

[hakan.sen.com.tr](https://hakan.sen.com.tr) · [github.com/hakansen](https://github.com/hakansen)

## Lisans

[MIT](LICENSE). Başkalarına ait parçalar [THIRD-PARTY.txt](THIRD-PARTY.txt) dosyasında.
