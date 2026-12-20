# Doc ile rota
https://mehmetdoqan.github.io/Doc_robot_similasyonu/

Clementoni Doc robotuyla yapılan kodlama dersleri için akıllı tahta simülasyonu (6-8 yaş).
Öğretmen kartları tahtada sorar, sınıf Doc'un tuşlarıyla rotayı yazar, robot matta adım adım yürür.

- **Simülasyon:** `index.html` (tek dosya, internetsiz çalışır, Chrome veya Edge önerilir)
- **Basılı matlar:** `matlar/` klasöründe 16 matın 15x15 cm kareli PDF'leri

## Açmak

- **İnternetsiz:** `index.html` dosyasını indir, çift tıkla.
- **İnternetle:** GitHub Pages açıksa sayfanın linkinden.

## Mat seçmek

Sol alttaki **Mat** düğmesinden boyutu ve konuyu seç. Mat ve kartlar birlikte değişir.

| Boyut | Matlar |
| --- | --- |
| 4x4 | Taşıtlar, Sayılar, Duygular, Hava ve doğa |
| 4x5 | Meslekler, Hayvanlar, Giysiler, Okul eşyaları |
| 4x6 | Meyve ve renkler, Yiyecekler, Deniz ve plaj, Spor, Müzik ve oyuncaklar |
| 5x5 | Alfabe, Renkler ve şekiller, Evimiz, Bahçe |

## Doc'u başlangıç karesine koymak

- Doc'u fareyle veya parmakla tut, istediğin kareye sürükle. Görev o kareden başlar.
- Doc'a bir kez dokunursan 90 derece döner. Kırmızı üçgen Doc'un baktığı yönü gösterir.
- **Baştan** ya da **Başa dön** Doc'u görevin başladığı kareye ve yöne geri koyar, ilerlemeyi sıfırlar.

## Program yazmak

Tuşlar gerçek Doc'taki gibidir:

- **Yukarı ok:** bir kare ileri. **Aşağı ok:** bir kare geri.
- **Mor ve mavi kıvrık oklar:** yerinde sola ve sağa 90 derece dön.
- **OK:** programı çalıştır. Doc adım adım yürür, geçtiği yol kırmızı çizgiyle görünür.
- **X:** programı sil. **Son adımı sil** düğmesi yalnızca son adımı siler.
- **Dişli:** ayarlar.

Doc matın dışına çıkacaksa sallanıp durur ve hangi adımda hata olduğunu söyler.

## Kartlar

Üstteki desteyi seç, sonra renkli düğmelerden kartı seç.

- **Bilmece:** Doc cevabın karesinde durunca kutlama çıkar.
- **Renk rotası / Rota:** kareleri sırayla gez. Geçilen kareler yeşil numarayla işaretlenir. Yeni matlarda **Yeni rotalar** rotaları değiştirir.
- **Hızlı av:** istenen bütün kareleri bul. Bulunanlar her çalıştırmada birikir.

Kart düğmeleri: **Sesli oku**, **Cevabı göster**, **Baştan**, **Tam ekran** (kartı bütün ekranda gösterir).
Mattaki bir kareye dokununca o kelimenin İngilizcesi okunur.

## Takım puanları

- Sırası gelen takımın adına dokun. Doğru cevapta çıkan **+1 puan** sıradaki takıma puan verir.
- **+** ve **−** ile puanı elle değiştirebilirsin. Puanlar o bilgisayarın tarayıcısında saklanır.

## Ayarlar (dişli)

- Doc'un hızı, takım sayısı ve adları.
- **İngilizce ses:** varsayılan, sayfaya gömülü kayıtlı ses (internet gerekmez).
- **Türkçe ses:** tarayıcının sesi (Windows'ta Tolga).
- Seslendirme ve ses efektlerini açma/kapatma, puanları sıfırlama.

## Kısayollar

Ok tuşları = Doc'un tuşları, Enter = OK, Esc = X, Backspace = son adımı sil.

## Basılı matlar

Her mat için iki PDF var:

- `*_tek-parca.pdf`: Matın tamamı gerçek boyutta tek sayfa (matbaa, branda baskı).
- `*_A4-kareler.pdf`: Her kare ayrı A4 sayfada. Kes, sıra ve sütun numarasına göre diz, bantla.

Yazıcıda **gerçek boyut / %100** seç. "Sayfaya sığdır" seçilirse kareler küçülür.
Karelerin sırası simülasyondaki matlarla aynıdır.

## Kaynaklar ve lisanslar

- Yeni matlardaki çizimler: [Twemoji](https://github.com/jdecked/twemoji), CC-BY 4.0.
- İngilizce kelime sesleri: [Piper](https://github.com/rhasspy/piper) ile üretildi, Lessac sesi. Ses verisinin lisansı ticari olmayan kullanım içindir; bu sesleri satılan bir üründe kullanma.
- Doc, Clementoni'nin ürünüdür. Bu simülasyon Clementoni ile bağlantılı değildir.
