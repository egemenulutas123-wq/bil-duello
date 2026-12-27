<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.bilduello.app&amp;hl=tr&amp;gl=TR">
    <img src="play-store-assets/bil-duello-feature-1024x500.png" width="820" alt="Bil Düello — Bilgi Yarışması">
  </a>
</p>

<h1 align="center">Bil Düello</h1>
<p align="center"><strong>Aynı doğru cevap. Farklı puan. Aradaki fark kaç saniye?</strong></p>
<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.bilduello.app&amp;hl=tr&amp;gl=TR"><img alt="Google Play’de oyna" src="https://img.shields.io/badge/Google_Play-Oyna-16764A?style=for-the-badge&amp;logo=googleplay&amp;logoColor=white"></a>
  <img alt="Android 1.0.3" src="https://img.shields.io/badge/Android-1.0.3-E63946?style=for-the-badge">
  <img alt="Expo SDK 58" src="https://img.shields.io/badge/Expo-SDK_58-232640?style=for-the-badge&amp;logo=expo">
</p>

Bir soruyu sen de rakibin de doğru bildiniz. Senin sayacında **7 saniye**, rakibininkinde **2 saniye** kaldı. Klasik düelloda sen 24, rakibin 14 puan alır. Bir sonraki soruda risk alıp hemen cevap mı verirsin, yoksa iki şık arasında biraz daha düşünür müsün?

Bil Düello’yu arkadaşlar arasında sıkça geçen “Hadi bakalım, kim daha iyi biliyor?” sorusunu kısa maçlarla cevaplamak için geliştirdik. Takma adını seç, bir kategoriye gir ve ilk düellona başla. Arkadaşınla oynamak için özel oda kodunu paylaşabilirsin.

## Oyundan dört kare

| Ana ekran | Düello | Boss savaşı | Turnuva |
| :---: | :---: | :---: | :---: |
| ![Hızlı maç ve kategori seçimi](play-store-assets/01-ana-ekran.png) | ![Süreli soru, dört şık ve tepkiler](play-store-assets/02-oyun.png) | ![Çırak Goblin, Tarih Muhafızı ve Ejderha Kral](play-store-assets/03-boss-secimi.png) | ![Sekiz kişilik eleme tablosu](play-store-assets/04-turnuva.png) |

**Tek başına** Çırak Goblin’den Ejderha Kral’a kadar farklı zorluklarda rakiplere karşı serini koru. **Arkadaşlarınla** 1v1 düelloya gir, 2v2 takım kur veya sekiz kişilik turnuvada finale çık. Maç bittiğinde kategori istatistiklerinden hangi konuda zorlandığını görebilirsin.

> **İlk hedefin Hız Canavarı olsun.** 20 soruyu ilk üç saniyede doğru cevapla. Oyundaki 13 başarımdan birini açmış olacaksın.

## Bir maçın arkasındaki kod

Uygulamayı **JavaScript**, **React Native** ve **Expo SDK 58** ile geliştirdik. Ekran geçişlerini React Navigation, ekranlar arasında paylaşılan oyuncu ve tema bilgilerini Zustand yönetiyor. Maç ekranı cevapları ve süreyi işlerken soru seçimi, kimlik ve ödül işlemleri ayrı servislerde çalışıyor.

### 1 · Giriş ekranı olmadan oyuncuyu tanımak

Firebase Authentication arka planda anonim oturum açıyor. Cihazda AsyncStorage ile saklanan profil kimliğini oturum kimliğinden ayrı tutuyoruz. Böylece eski bir oyuncu güncelleme yaptığında mevcut profili yeni oturumla eşleştirebiliyoruz. Arkadaşların ve sıralama ekranının kullandığı herkese açık profil bilgilerini özel hesap verilerinden ayrı saklıyoruz.

### 2 · On soru için neden 35 aday seçiyoruz?

Oyuncunun son gördüğü soruları eleyince on soruluk bir deste yarım kalabilir. Bu yüzden soru motoru Firestore’da seçilen kategori için rastgele bir noktadan başlayıp **35 adaya kadar** okuyor. Listenin sonuna gelirse başa dönüyor.

- Boş metinleri, eksik veya aynı olan şıkları ve geçersiz doğru cevapları eliyoruz.
- Oyuncunun ve varsa odadaki rakibin gördüğü sorulara öncelik vermiyoruz. Havuz daralırsa geçmişin en eski yarısını serbest bırakıyoruz.
- Şıkları karıştırırken doğru cevabın yeni konumunu da hesaplıyoruz. Örneğin Ankara B’den D’ye taşındığında puanı D kazandırıyor.

### 3 · Aynı cevabı farklı modlarda puanlamak

| Mod | Doğru cevabın karşılığı | 7 saniye kaldığında |
| --- | --- | ---: |
| Klasik | 10 + kalan saniye × 2 | 24 puan |
| Bomba | 20 + kalan saniye × 3 | 41 puan |
| Boss | 20 + kalan saniye × 2 + seri bonusu | 44 hasar¹ |

¹ Önceki iki cevabın da doğru olduğu örnekte seri bonusu 10. Her adım 5 hasar ekliyor ve bonus 20’de duruyor. Bomba modunda yanlış cevap 15 puan götürüyor.

### 4 · Haftayı kapatmak

GitHub Actions iki Node.js görevini zamanlıyor. Saatlik görev [Open Trivia DB](https://opentdb.com/) sorularını Türkçeye çeviriyor, seçenekleri denetliyor ve aynı metnin tekrar eklenmesini önlemek için standartlaştırılmış metnin SHA-256 özetini belge kimliği olarak kullanıyor. Pazar günü Türkiye saatiyle **23.59** için planlanan görev ise ligleri haftalık kupalara göre sıralayıp ödülleri hazırlıyor.

Oyuncu ödülünü aldığında Firestore aynı işlem içinde hem bakiyeyi güncelliyor hem de o haftaya ait bir alım kaydı oluşturuyor. Aynı istek tekrar gelirse kayıt ikinci ödemeyi engelliyor.

## Yayında karşılaştığımız hatalar

### 1.0.2 açılışta neden çöktü?

Android paketi başarıyla derlenmişti. Ancak temiz kurulumda oyun ekranına ulaşamadan şu hatayı gördük.

```text
ReferenceError: Property 'useState' doesn't exist
at GameSync
```

Hata izindeki ilk uygulama bileşeni `GameSync` idi. Bu bileşen ilk çizimde `useState` çağırıyordu. `App.js` içindeki React içe aktarma listesinde ise `useState` eksikti. Paketleme tamamlanmış olsa da bileşen çalışınca bu eksik uygulamayı durduruyordu.

**Düzeltmeyi üç aşamada doğruladık.** Önce Android emülatöründe uygulama verilerini sıfırlayıp 1.0.3 ile karşılama ekranına ulaştık. Sonra Google Play dahili test kanalından gerçek telefona kurup açılışı kontrol ettik. Son olarak aynı paketi, sürüm kodu **5** ile üretime taşıdık.

Bu hatadan sonra yayın kontrolünde iki ayrı soruya bakıyoruz. Paket oluştu mu? Daha önce hiç profil oluşturmamış bir cihazda ilk ekran açılıyor mu?

### Maç sırasında yakaladığımız diğer sorunlar

| Oyuncu ne gördü? | Nasıl çözdük? |
| --- | --- |
| Bazı sorularda D şıkkı boştu. | Farklı biçimlerde gelen seçenekleri tek bir diziye dönüştürdük. Dört dolu ve benzersiz seçenek yoksa soruyu desteden çıkardık. |
| Zayıf bağlantıda soru ekranı beklemede kalıyordu. | İlk uzak sorgu için 1,35 saniyelik bekleme sınırı koyduk. Önbellek ve yerel sorular devreye girebiliyor. Varsayılan 2,6 saniyelik toplam süre dolarsa yerel deste hazırlanıyor. |
| Son saniyede cevap ve zaman aşımı çakışabiliyordu. | Dokunma anında bitiş zamanını tekrar kontrol ediyor, kesinleşen yanıtı ekran yenilenmeden kilitliyoruz. |
| Expo Go’da reklam modülü bulunamadığında uygulama açılmayabiliyordu. | Reklam çağrılarını tek bir katmanda topladık. Yerel modülün bulunmadığı ortamda oyunun açılabilmesini sağladık. |

---

**[Google Play’de Bil Düello’yu aç](https://play.google.com/store/apps/details?id=com.bilduello.app&hl=tr&gl=TR)** · NexusPlay Interactive

Bu depo oyunun ekran görüntülerini ve geliştirme notlarını içerir. Uygulamanın kaynak kodu özel tutuluyor.
