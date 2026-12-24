# asksal_varmisinyokmusun
🧡 Var Mısın Yok Musun? – Aşksal Hediye Kutuları 🎁

Sevdiğin kişiyle eğlenceli ve sürprizlerle dolu bir oyun oynamaya hazır mısın?

Var Mısın Yok Musun?, klasik kutu açma yarışmasından ilham alan, romantik sürprizler ve eğlenceli hediye teklifleriyle tasarlanmış interaktif bir web oyunudur.

🎮 Oyun Nasıl Oynanır?

1. Oyuncu ismini girerek oyuna başlar.
2. Toplam 16 kutu arasından kendi kutusunu seçer.
3. Diğer kutuları belirlenen turlarda açarak içlerindeki hediyeleri ortaya çıkarır.
4. Belirli turlarda bankacı oyuncuya bonus hediye teklifinde bulunur.
5. Oyuncu teklifi kabul ederek oyunu bitirebilir veya reddederek devam edebilir.
6. Finalde kendi kutusunu koruyabilir ya da son kalan kutuyla değiştirebilir.

Amaç: En güzel hediyeyi kazanmak! 🎉

🔄 Oyun Akışı

flowchart TD
    A["🎁 Oyuna Başla"] --> B["16 Kutudan Birini Seç"]
    B --> C["Diğer Kutuları Aç"]
    C --> D["☎️ Bankacı Teklifi"]
    D --> E{"Teklif Kabul mü?"}
    E -->|Evet| F["🏆 Teklifi Kazan"]
    E -->|Hayır| G{"Son Tura Gelindi mi?"}
    G -->|Hayır| C
    G -->|Evet| H["🔄 Kutunu Koru veya Değiştir"]
    H --> I["🎉 Kazandığın Hediyeyi Gör"]
    F --> I

✨ Özellikler

* 🎀 16 farklı hediye kutusu
* ☎️ Sürpriz bankacı teklifleri
* 🎁 Rastgele kutu ve hediye dağılımı
* 🔄 Son turda kutu değiştirme seçeneği
* 🧡 Romantik ve eğlenceli oyun konsepti
* ❄️ Kış temalı görsel tasarım
* 📱 Mobil cihazlarla uyumlu arayüz
* 💾 LocalStorage ile oyun durumunu saklama

🛠️ Kullanılan Teknolojiler

Teknoloji	Kullanım Alanı
HTML5	Sayfa yapısı
CSS3	Tasarım ve animasyonlar
JavaScript	Oyun mantığı ve etkileşimler
LocalStorage	Tarayıcıda veri saklama

Proje, HTML, CSS ve JavaScript kodlarının tek bir HTML dosyasında birleştirilmesiyle geliştirilmiştir.

🚀 Nasıl Çalıştırılır?

1. Bu GitHub deposunu bilgisayarına indir.
2. index.html dosyasını bir tarayıcıda aç.
3. Oyuna başla ve sürprizlerin tadını çıkar!

💻 Proje

Geliştirici: Simanur Taşlıoğlu

GitHub: asksal_varmisinyokmusun

⸻

Bir kutu, bir sürpriz, bolca heyecan… Peki, var mısın yok musun? 🧡
