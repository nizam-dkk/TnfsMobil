\# ZX Vault (TnfsMobil) — Tasarım ve Geliştirme Promptları



\## 1. Lovable (Web / İlk Tasarım Süreci)

&#x20;Eklediğim iki arayüz tasarımını (mockup) referans alarak, görsellere en az %80-90 oranında sadık kalan, tarayıcıda çalışan, modern ve tam etkileşimli bir web uygulaması (HTML, CSS, JavaScript) kodla. 



&#x20; 



1\. GÖRSEL TASARIM VE TEMA GEREKSİNİMLERİ 



\- Arka Plan ve Atmosfer: Her iki ekranda da tam ekran koyu gece mavisi (#0F172A) arka plan, low-poly/geometrik dağ ve nehir manzarası, gökyüzünde retro ZX Spectrum gökkuşağı ışık huzmesi (#EF4444, #F59E0B, #10B981, #06B6D4) ve sağ tarafta veri kapsülü/kaset taşıyan stilize geometrik posta güvercini illüstrasyonu (CSS/SVG ile) yer almalıdır. 



\- Tipografi: Başlıklarda Space Grotesk, arayüz metinlerinde Inter, terminal komutları ve dosya adlarında JetBrains Mono fontlarını kullan. 



\- Cam Efekti (Glassmorphism): Ön plandaki yüzen paneller yarı saydam koyu cam görünümünde (backdrop-filter: blur), ince neon kenarlıklı ve modern gölgeli olmalıdır. 



&#x20; 



2\. SAYFALAR VE KULLANICI AKIŞI (SAYFA GEÇİŞLERİ) 



Uygulama iki ana görünüm arasında geçiş yapabilmelidir: 



&#x20; 



A. Giriş / Server Ekranı (Görsel 1): 



\- Üst barda sol tarafta ZX.TR ZX Network logosu, sağ tarafta Help \& FAQ açılır bilgisi ve yeşil noktalı Status: Online göstergesi bulunsun. 



\- Sol taraftaki dikey transfer kartında; marka başlığı, güvercin ikonu, "Sign in with Google to Access Vault" butonu (tıklandığında giriş simülasyonu yaparak kullanıcıyı ZX Vault ekranına geçirsin) ve alt kısımda donanım kullanıcıları için Connect to zx.tr komutunu tek tıkla kopyalayan (Copy butonlu) kompakt bilgi kutusu yer alsın. 



\- Sol alt köşede açılıp kapanabilen (collapsible) "Design Notes \& Specs" bilgi paneli bulunsun. 



&#x20; 



B. ZX Vault Ekranı (Görsel 2): 



\- Üst barda Server (giriş ekranına döner), Sign out (oturumu kapatıp giriş ekranına döner) ve kullanıcı profil ikonu yer alsın. 



\- Merkezdeki geniş transfer kartında: 



&#x20; \* Sürükle-bırak (Drag \& Drop) ve dosya seçme (Choose File) alanı bulunsun. Sadece .tap ve .sna uzantılı (maksimum 128KB) dosyalar kabul edilsin; farklı bir uzantı seçilirse kullanıcıya şık bir uyarı mesajı gösterilsin. 



&#x20; \* "Upload File" butonuna tıklandığında yükleme animasyonu çalışsın (sağdaki posta güvercini kısa bir uçuş/kanat çırpma animasyonu yapsın) ve seçilen dosya aşağıdaki tabloya otomatik eklensin. 



\- "Your Active Files" tablosunda dosya adı, renk kodlu kalan gün rozeti (Removed In - örneğin 36 days turuncu, 38-46 days camgöbeği, 57 days yeşil) ve sağda İndirme ile Silme aksiyon ikonları yer alsın. Silme ikonuna basıldığında dosya listeden kaldırılsın ve alttaki "Total active: X files" sayacı dinamik güncellensin. 



&#x20; 



3\. TEKNİK MİMARİ VE MOCK DATA KURALLARI (ÇOK ÖNEMLİ) 



\- Veriler HTML İçine Sabit Yazılmamalıdır: Ekranda görünen aktif dosya sayısı (170 files active today), sunucu durumu ve ZX Vault'taki başlangıç dosya listesi (agony-04Asmp48-128Kc.tap, HILTSWALSolitaire.tap, CursedCastle1.tap, MCODER3.TAP, ay\_lut\_compare.tap) kesinlikle HTML içine statik olarak gömülmemelidir. 



\- Ayrıştırılmış Veri Servis Katmanı (Mock API): Tüm veriler ayrı bir JavaScript modülü/katmanı (örneğin dataService.js veya kodun içinde açıkça ayrılmış bir DataService nesnesi) üzerinden async/await fonksiyonlarıyla (getServerStats(), loginUser(), getVaultFiles(), uploadVaultFile(), deleteVaultFile()) sağlanmalıdır. 



\- Gelecek Entegrasyona Hazırlık: Arayüz (UI) kodları yalnızca bu servis fonksiyonlarını çağırmalıdır; böylece ileride sadece bu fonksiyonların içi değiştirilerek gerçek sunucu API'sine bağlanabilmelidir. 



&#x20; 



4\. TESLİM FORMATI 



Kodları ayrı dosyalar halinde (index.html, style.css, dataService.js, app.js) düzenli, yorum satırlarıyla açıklanmış ve doğrudan tarayıcıda açıldığında hatasız çalışacak şekilde ver. 





\## 2. Mobil Uygulama Uyarlaması ve Revizyon Promptları

1\. "peki bu tasarım mobil uygulama için olsa nasıl gözükürdü aynı stilde olsun ama mobil uygulama şeklinde"

2\. "bilgi kutucuğunu kaldır ve uygulamanın tüm sayfalarını tasarla ayrıca ayıt etmesi kolay olması açısından arka plan boş olsun sadece telefon içindeki uygulama görselini istiyorum"

3\. "alt menüdeki stats kısmını kaldır ona gerek yok ayrıca home ekranında bulunan güvercin web sayfasındaki güvercin tasarımı ile aynı olsun"

4\. "bu daha çok tablet için olmuş telefonu yan yatırdığımız zaman oluşucak görüntüyü kast etmiştim"

5\. "3 resim bir arada olunca resimler çok küçük gözüküyor bunları 3 farklı resimde göster lütfen"

