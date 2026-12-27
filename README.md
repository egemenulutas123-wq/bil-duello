<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.bilduello.app&amp;hl=tr&amp;gl=TR"><img src="play-store-assets/bil-duello-feature-1024x500.png" width="100%" alt="Bil Düello — Bilgi Yarışması"></a>
</p>

<h2 align="center">İkiniz de doğru bildiniz. Peki kim daha hızlıydı?</h2>

<p align="center">
  Bil Düello, arkadaşlarınla aynı sorularda zamana karşı yarıştığın bir Android oyunu.<br>
  Takma adını seç, bir oda kur ve rakibine kodu gönder.
</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.bilduello.app&amp;hl=tr&amp;gl=TR"><img src="play-store-assets/oyna.svg" width="252" alt="Google Play’de oyna"></a>
</p>

<p align="center">
  <strong>6 kategori</strong>　 ·　 <strong>13 başarım</strong>　 ·　 <strong>Haftalık ligler</strong>
</p>

## Bir soru, iki doğru, tek galip

> **Genel Kültür**　 /　 Satrançta her oyuncu oyuna kaç taşla başlar?

| A　·　14 | B　·　12 | C　·　16 | D　·　18 |
| :---: | :---: | :---: | :---: |

<details>
<summary><strong>Cevabı göster</strong></summary>

**C · 16 taş.** Sekiz piyon, iki kale, iki at, iki fil, bir vezir ve bir şah. İki oyuncu toplam 32 taşla başlar.

</details>

Diyelim ki ikiniz de doğru şıkkı işaretlediniz. Senin sayacında yedi saniye, rakibininkinde iki saniye kaldı.

![Klasik düello skoru. Sen 7 saniye kala 24 puan, rakibin 2 saniye kala 14 puan aldın.](play-store-assets/skor.svg)

Klasik düelloda doğru cevap **10 puan**, kalan her saniye **2 puan** kazandırır. Beş saniyelik farkla on puan öne geçtin. Sıradaki soruda da bu kadar hızlı davranır mısın?

## Arenanı seç

<p align="center">
  <a href="play-store-assets/01-ana-ekran.png"><img width="23%" src="play-store-assets/01-ana-ekran.png" alt="Ana ekran ve kategoriler"></a>
  <a href="play-store-assets/02-oyun.png"><img width="23%" src="play-store-assets/02-oyun.png" alt="Süreli düello ve emoji tepkileri"></a>
  <a href="play-store-assets/03-boss-secimi.png"><img width="23%" src="play-store-assets/03-boss-secimi.png" alt="Boss seçimi ve ödüller"></a>
  <a href="play-store-assets/04-turnuva.png"><img width="23%" src="play-store-assets/04-turnuva.png" alt="Sekiz kişilik turnuva"></a>
</p>

| Mod | Nasıl oynanır? |
| :--- | :--- |
| **⚡ Hızlı maç** | Bir rakiple eşleş. Süre azalırken doğru cevabı bul, rakibine bir emoji gönder. |
| **🤝 Özel oda** | Oda kodunu paylaş. Bire bir kapış veya arkadaşlarınla iki kişilik takımlar kur. |
| **🐉 Boss savaşı** | Çırak Goblin’den Ejderha Kral’a kadar rakiplerini seç. Doğru cevapları art arda vererek daha fazla hasar ver. |
| **🏆 Turnuva** | Sekiz kişiyle başla. Çeyrek finali, yarı finali ve finali kazanarak kupayı al. |

> [!TIP]
> **Hız Canavarı** rozetini açmak için 20 soruya ilk üç saniyede doğru cevap ver. Maçtan sonra profilindeki kategori istatistiklerine bakarak hangi konuda hızlanabileceğini görebilirsin.

## Oyunu nasıl geliştirdik?

**JavaScript · React Native · Expo SDK 58 · Firebase · Zustand**

Maç ekranında oyuncunun dokunuşunu ve süreyi yönetiyoruz. Soruları seçme, profili eşleştirme ve ödül verme işlerini ayrı servislere böldük. Böylece bir sorunun kaynağı değiştiğinde puanlama koduna dokunmuyoruz.

<details>
<summary><strong>01　/　Profil</strong>　 Giriş ekranı olmadan oyuncuyu nasıl tanıyoruz?</summary>

Firebase Authentication arka planda anonim oturum açıyor. Oyuncunun cihazdaki profil kimliğini AsyncStorage’da tutuyoruz. Profil ve oturum kimliklerini ayrı tuttuğumuz için önceki sürümlerden gelen oyuncuların kayıtlarını yeni oturumla eşleştirebiliyoruz.

React Navigation ekran geçişlerini, Zustand ise ekranlar arasında paylaşılan oyuncu ve tema bilgilerini yönetiyor.

</details>

<details>
<summary><strong>02　/　Soru motoru</strong>　 On soruluk bir maç için neden 35 aday seçiyoruz?</summary>

Bir oyuncunun dün gördüğü soruyu bugünkü rakibi de görmüş olabilir. Her iki geçmişi hesaba kattığımızda on adaydan geriye bazen sadece birkaç soru kalıyor.

1. **Örnekle.** Firestore’da seçilen kategoride rastgele bir noktadan başla. Listenin sonuna gelirsen başa dönerek 35 adaya kadar oku.
2. **Ele.** Boş metinleri, eksik veya tekrarlı şıkları ve geçersiz cevapları çıkar. Odaya katılanların daha önce gördüğü soruları ayıkla.
3. **Tamamla.** Yeterli soru kalmazsa soru geçmişinin en eski yarısını serbest bırak. Gerektiğinde önbelleğe ve yerel soru havuzuna başvur.
4. **Karıştır.** Şıkların yerini değiştirirken doğru cevabın yeni konumunu da hesapla. Ankara B’den D’ye taşınırsa artık puanı D kazandırır.

</details>

<details>
<summary><strong>03　/　Puanlama</strong>　 Aynı cevap üç modda ne kazandırıyor?</summary>

| Mod | Hesap | 7 saniye kala |
| :--- | :--- | ---: |
| Klasik | 10 + 2 × kalan saniye | 24 puan |
| Bomba | 20 + 3 × kalan saniye | 41 puan |
| Boss | 20 + 2 × kalan saniye + seri bonusu | 44 hasar |

Boss örneğinde önceki iki cevap da doğru. Serideki her doğru cevap sonraki vuruşa 5 hasar ekliyor. Bonus 20’de duruyor. Bomba modunda ise yanlış bir tahmin 15 puan götürüyor.

</details>

<details>
<summary><strong>04　/　Otomasyon</strong>　 Sorular nasıl yenileniyor, ligler nasıl kapanıyor?</summary>

GitHub Actions üzerinden iki Node.js görevi çalıştırıyoruz.

- **Her saat** [Open Trivia DB](https://opentdb.com/) sorularını Türkçeye çevirip seçenekleri kontrol ediyoruz. Aynı soruyu tekrar eklememek için standartlaştırılmış soru metninin SHA-256 özetini belge kimliği olarak kullanıyoruz.
- **Pazar 23.59’da** (Türkiye saati) çalışacak şekilde planlanan görev, oyuncuları liglerinde haftalık kupalarına göre sıralıyor ve ödülleri hazırlıyor.

Oyuncu ödülünü aldığında Firestore aynı işlemde bakiyeyi güncelliyor ve o haftanın alım kaydını oluşturuyor. İkinci bir istek gelirse aynı ödül tekrar ödenmiyor.

</details>

## Yayın günlüğü　·　1.0.2 → 1.0.3

### Derleme başarılıydı. Oyun neden açılmadı?

Google Play’den temiz kurulum yaptığımızda karşılama ekranı yerine kırmızı bir hata ekranı gördük.

```text
ReferenceError: Property 'useState' doesn't exist
at GameSync
```

Hata izindeki ilk uygulama bileşeni `GameSync` idi. İlk çizimde profil bilgisini tutmak için `useState` çağırıyordu. Ancak `App.js` içinde React’ten aldığımız fonksiyonlar arasında `useState` yoktu. Paketleme aşamasında fark edilmeyen bu eksik, bileşen çalıştığı anda oyunu durduruyordu.

**1.0.3** için eksik içe aktarmayı ekledik ve yayın sürecini üç aşamada doğruladık.

| Aşama | Doğruladığımız sonuç |
| :--- | :--- |
| **01　Emülatör** | Uygulama verileri sıfırlandıktan sonra ilk açılışta “Hoş geldin” ekranı geldi. |
| **02　Gerçek telefon** | Google Play dahili test kanalından indirilen sürüm açıldı. |
| **03　Üretim** | Test edilen 5 kodlu paket tam dağıtıma geçti. Önceki 4 kodlu paket devre dışı kaldı. |

> [!IMPORTANT]
> Bu sürümden çıkardığımız ders basitti. Derlemeden sonra oyunu kayıtlı bir profil olmadan da aç ve oyuncunun göreceği ilk ekranı kontrol et.

<details>
<summary><strong>Diğer hata notları</strong>　 Kayıp D şıkkı, yavaş bağlantı ve son saniye dokunuşları</summary>

| Belirti | Çözüm |
| :--- | :--- |
| Bazı sorularda D şıkkı boştu. | Farklı biçimlerde gelen seçenekleri tek diziye dönüştürdük. Dört dolu ve benzersiz seçenek yoksa soruyu eledik. |
| Zayıf bağlantıda maç başlamıyordu. | İlk sorgu için 1,35 saniye bekliyoruz. Varsayılan toplam süre 2,6 saniyeyi aşarsa yerel sorularla deste hazırlıyoruz. |
| Son saniyede cevap ve zaman aşımı çakışabiliyordu. | Dokunma anında bitiş zamanını tekrar kontrol ediyor, kesinleşen yanıtı ekran yenilenmeden kilitliyoruz. |
| Expo Go reklam modülünü bulamadığında oyun açılmayabiliyordu. | Reklam çağrılarını tek yerde topladık. Yerel modül bulunmadığında oyun reklam yüklemeden açılabiliyor. |

</details>

---

<p align="center">
  <strong>NexusPlay Interactive</strong>　 ·　 <a href="https://play.google.com/store/apps/details?id=com.bilduello.app&amp;hl=tr&amp;gl=TR">Google Play’de Bil Düello</a><br>
  <sub>Bu depo oyunun görsellerini ve geliştirme notlarını içerir. Kaynak kodu özel tutuluyor.</sub>
</p>
