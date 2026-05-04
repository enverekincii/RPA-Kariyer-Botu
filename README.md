🤖 Job Scraper RPA Bot (LinkedIn & Kariyer.net)
Bu proje, iş arama sürecini otomatize etmek amacıyla geliştirilmiş, LinkedIn ve Kariyer.net platformları üzerinde dinamik arama yapabilen bir RPA (Robotic Process Automation) robotudur. Kullanıcının belirlediği meslek ve anahtar kelimelere göre ilanları tarar, verileri temizler ve yapılandırılmış bir Excel raporu sunar.

🚀 Öne Çıkan Özellikler
Çoklu Platform Desteği: LinkedIn ve Kariyer.net üzerinde eş zamanlı tarama.

Dinamik Filtreleme: Kullanıcıdan alınan anahtar kelimelere göre anlık sorgu oluşturma.

Akıllı İçerik Analizi: İlan içerisindeki "Engelli Simgesi" gibi spesifik etiketleri algılayarak istenmeyen ilanları otomatik atlama (Logic: Continue).

Veri Normalizasyonu: Karmaşık web verilerini Regex (Regular Expressions) kullanarak temizleme (Boşlukları silme, şehir ayıklama vb.).

Excel Entegrasyonu: Çekilen tüm verilerin (Başlık, Şirket, Konum, Tarih, URL) düzenli bir tabloda depolanması.

🛠 Kullanılan Teknolojiler
RPA Tool: UiPath (Modern & Classic Design)

Programlama/Mantık: .NET (C# / VB.NET)

Veri İşleme: Regex, String Manipulation

Veri Depolama: Excel (DataTable)

📋 Otomasyon Akışı
Input: Robot kullanıcıdan "Meslek" ve "Anahtar Kelime" bilgilerini alır.

Navigation: İlgili web sitelerine giriş yapılarak arama kriterleri girilir.

Extraction: Find Children ve For Each UI Element yapılarıyla ilanlar tek tek taranır.

Cleaning: Çekilen ham metinler .Trim ve Regex fonksiyonları ile temizlenir.

Reporting: Elde edilen temiz veriler Append Range ile Excel dosyasına yazılır.

⚙️ Kurulum ve Çalıştırma
Projeyi bilgisayarınıza klonlayın.

UiPath Studio ile Main.xaml dosyasını açın.

Gerekli paketlerin (UIAutomation, Excel vb.) yüklü olduğundan emin olun.

Run butonuna basın ve robotun sizden istediği inputları girin.
