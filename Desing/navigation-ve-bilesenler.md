&#x20;Ekran Geçiş (Navigation) Şeması ve Mobil Bileşenler



&#x20;1. User Flow (Kullanıcı Akışı)

`Uygulama Açılışı` → `Home / Server Ekranı` → (Sign in with Google) → `ZX Vault Ekranı` → (Tap to Upload / Browse Storage) → `Dosya Listeye Eklenir` → (İndir / Sil) → `Settings \& Profile Ekranı` → (Sign Out) → `Home / Server Ekranı`



&#x20;2. Ekranlar Arası Geçiş Haritası

| Kaynak Ekran | Tetikleyen Bileşen / Buton | Hedef Ekran / Aksiyon |

|---|---|---|

| Tüm Ekranlar | Alt Menü → `Home` | `Home / Server` |

| Tüm Ekranlar | Alt Menü → `Vault` | `ZX Vault` |

| Tüm Ekranlar | Alt Menü → `Settings` | `Settings \& Profile` |

| `Home / Server` | `Sign in with Google to Access Vault` | `ZX Vault` |

| `Home / Server` | `Copy` ikonu (`speccy connect zx.tr:80`) | Komutu panoya kopyalar |

| `ZX Vault` | `Tap to Upload File` / `Browse Storage` | Dosya seçici açılır, listeye ekler |

| `ZX Vault` | İndir / Sil ikonları | Dosyayı indirir veya listeden siler |

| `Settings \& Profile` | `Sign Out` | `Home / Server` |



&#x20;3. Kullanılan Temel Mobil Arayüz Bileşenleri

\- BottomNavigationView (3 Sekme): `Home`, `Vault`, `Settings` (yalınlaştırılmış gezinme; \*Stats\* sekmesi çıkarılmıştır)

\- TopAppBar: Logo, `Server: Online` durum rozeti ve profil ikonu

\- CardView (Glassmorphism Kartlar): Koyu gece mavisi yarı saydam bilgi ve istatistik kartları (`170 Files`, `128KB`, `Network Stats`)

\- RecyclerView: `Your Active Files` dinamik dosya listesi (dosya adı, renk kodlu gün rozeti ve aksiyon ikonları)

\- Switch / Toggle: `Auto-purge notifications` ve `Show download confirmations` ayar anahtarları

\- MaterialButton: Birincil çağrı butonları (`Sign in with Google`, `Tap to Upload File`, `Sign Out`)

