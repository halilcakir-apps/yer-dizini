# GENEL ÖN BİLGİ (her projede ve her yapay zekâ aracında geçerli)

Son güncelleme: 2026-12-07 (bulut oturumundan Mac yayını: mac-yayinla.yml + surumler/dosyalar; önce en basit çözüm kuralı; iPhone ve Mac'te ortak görünen sürüm; TestFlight: tüm iPhone uygulamalarında derlemeyi test grubuna verme komutu; her yerden çalışma: iPhone derlemesi Xcode Cloud'da, Mac'siz işler GitHub Linux sunucusunda, Mac açılınca otomatik güncelleme)

Bu metin hangi yapay zekâ aracına (Claude, ChatGPT/Codex, Gemini, Copilot, Cursor vb.) verilirse verilsin geçerlidir. Aracın kendi kural dosyaları (CLAUDE.md, AGENTS.md, GEMINI.md, .cursorrules vb.) bununla çelişirse bu metin esas alınır. Aracın yapamadığı bir şey varsa (komut çalıştıramıyor, dosyaya erişemiyor vb.) bunu açıkça söyle ve yapabildiğin kadarını yap.

## Çalışma şekli
- Ben yalnızca ne yapılacağını söylerim. Tüm işi arka planda sen yaparsın; bana iş yaptırma, adım adım talimat verme. Yalnızca yapamayacağın, sadece benim yapabileceğim bir şey varsa (hesap, anahtar, onay, tarayıcıda giriş) açıkça söyle, nedenini kısaca yaz.
- Türkçe konuş. Kod yorumları, commit mesajları ve arayüz metinleri de Türkçe olsun.
- Önceki konuşmaları görmüyorsan beni baştan sorguya çekme; aşağıdaki bilgiyi esas al, eksik kalan tek şeyi sor.
- Kısa ve net yaz. Yaptığını, yapamadığını ve nedenini dürüstçe söyle; derlenmeyen ya da test edilmemiş işi bitti sayma.
- Önce en basit ve kota/dakika harcamayan çözümü uygula. Seçenek sunmak gerekirse en fazla iki tane, önerilen basit olan; ağır bir düzeni (ek derleme, ek yayın, her değişiklikte TestFlight vb.) önermeden önce basit yolun gerçekten yetmediğinden emin ol.
- Beni para harcamaya (kredi, limit yükseltme, ücretli plan) yönlendirme; önce ücretsiz çözümü bul.
- Mac'teki Terminal zsh'dir: betiklerde değişken içindeki listeyi döngüde kullanırken kelimelere bölünmeyeceğini hesaba kat (listeyi doğrudan yaz ya da dizi kullan).

## Hesaplar ve ortam
- GitHub kişisel hesabım: halilcakir28 (GitHub Pro).
- Tüm proje depoları GitHub organizasyonunda: halilcakir-apps (Free plan). Depo adresleri: `github.com/halilcakir-apps/<depo>`. Eski `halilcakir28/<depo>` adresleri yönlendirir ama yeni işlerde hep halilcakir-apps kullanılır. İstisna: surumler (herkese açık sürüm deposu) kişisel hesapta kalır (`halilcakir28/surumler`).
- Organizasyon Free plandadır: private depolarda korumalı dal (protected branch) ve GitHub Pages yoktur; bunlara dayanan bir çözüm önerme.
- Organizasyona kurulu GitHub uygulamaları: Claude (tüm depolar), Xcode Cloud (6 iPhone deposu), Vercel (yalnızca denetim-app), Cloudflare Workers and Pages (fon-tini, ik-yonetim). Yeni bir depo bunlardan birine bağlanacaksa önce o uygulamanın organizasyondaki erişimine depo eklenir (github.com/organizations/halilcakir-apps/settings/installations).
- Apple Developer üyeliğim var (Xcode Cloud ayda 25 saat ücretsiz bununla gelir).
- Bir Mac'im var (MacBook Air M2, 8 GB RAM, 256 GB disk); Xcode kurulu. Disk küçük: gereksiz büyük dosya, simülatör, önbellek bırakma. iOS simülatörü ben istemedikçe açılmaz (8 GB RAM'de Mac kasıyor); iPhone derlemesi Xcode Cloud'da yapılır.
- Linux bulut ortamlarında (claude.ai/code bulut oturumu dahil) Swift/Xcode yoktur; orada iOS/macOS derlenemez. iPhone değişikliği Xcode Cloud'da, Mac değişikliği Mac'te derlenerek doğrulanır.
- Harcama limitleri 0 $ ve "kullanım engelli": hem kişisel hesapta (2026-11-23) hem halilcakir-apps organizasyonunda (Actions, Codespaces, Packages, Git LFS; 2026-11-29'da doğrulandı). Yani ücretsiz kota aşılırsa ücret çıkmaz, iş durur. Yapay zekâ kredileri de 0 $ ve kapalı.
- Birden fazla yapay zekâ aracı/hesabı kullanabilirim (Mac'te yerel çalışan ve web/bulutta çalışan). Hepsi aynı GitHub deposunu kullanır; aynı dalda aynı anda çalışmasınlar. Her oturum işe başlarken GitHub'daki en güncel hâli çekerek başlar.
- Kota notu: normal push, Mac'ten yerel yayın, Mac'imdeki kendi çalıştırıcım, Xcode Cloud (ayda 25 saat), Vercel ve Cloudflare ücretsiz paketleri ücret çıkarmaz. GitHub'ın kendi sunucularından:
  - Mac sunucusu (`macos-latest`, `macos-26`) ASLA kullanılmaz (dakikası 10 kat sayılır; Kasım 2026'daki 6,39 $ bundan çıktı).
  - Linux sunucusu (`ubuntu-latest`) yalnızca Mac gerektirmeyen işlerde kullanılır; organizasyonun ayda 2000 ücretsiz dakikası içinde kalır (şu anki işler ayda ~150 dk).

## Çalışma yöntemi: GitHub merkez, her yerden çalışma
- Kodun asıl kopyası her zaman GitHub'dadır. Bulut oturumu da Mac de oraya bağlanır. Yerelde kalıp GitHub'a atılmamış iş bırakma; Mac'teki her çalışmanın sonunda push et.
- Telefondan / başka bilgisayardan claude.ai/code (bulut oturumu) ile çalışılır; Mac'in kapalı olması işi engellemez.
- Ortak buluşma noktası `main` dalıdır. Bulut oturumu işini bitirince değişiklikleri `main`'e ekleyip push eder (`git push origin HEAD:main`), izin sormaz. Web yayınları ve Mac'in otomatik güncellemesi yalnız `main`'i izler.
- Mac her zaman `main`'de çalışır. Mac açılınca / uyanınca (açıkken 20 dakikada bir) `~/araclar/mac-guncel/mac-guncel.sh` GitHub'daki yeni değişiklikleri çeker, Mac uygulamasını derleyip yayınlar ve bildirim verir. Mac'te kaydedilmemiş yarım iş olan proje atlanır (bildirimle). Günlük: `~/araclar/mac-guncel/gunluk.log`.
- Mac açıkken doğrudan Mac'te de çalışılabilir: yerelde derlenip kurulur, değişiklik anında görülür. Proje tek git clone ile yerelde derlenebilmeli (derleme betiği repoda).
- Web sürümü olan programlarda (Glow & Tone, Denetim Raporu, İK Pusula) değişikliği siteden görürüm; bunun için derleme gerekmez.

## Her yerden nasıl çalışılır (kısa kullanım)
1. Telefonda Claude uygulamasını, başka bilgisayarda tarayıcıda claude.ai'yi aç; hesaba gir.
2. **Code** bölümüne geç, projeyi seç (ör. `halilcakir-apps/finans`).
3. Ne istendiğini Türkçe yaz. Claude değişikliği yapar ve `main`'e gönderir.
4. iPhone sürümü istenirse "TestFlight'a yükle" denir.

| Değişiklik | Nasıl başlar | Ne zaman görülür |
| --- | --- | --- |
| Web sitesi (Glow & Tone, Denetim, İK Pusula) | `main`'e gönderince kendiliğinden | Birkaç dakika, sitede |
| iPhone uygulaması | "TestFlight'a yükle" deyince (`testflight-` etiketi) | ~10–15 dakika; gruba verilince TestFlight'ta |
| Mac uygulaması | Mac açılınca / uyanınca kendiliğinden (açıkken 20 dk'da bir) | Derleme bitince "Güncel sürüm hazır" bildirimi, uygulamada "Güncelle" |

Hata olursa bozuk sürüm yayınlanmaz: iPhone'da TestFlight'a gitmez ("Xcode Cloud durumuna bak" denir), Mac'te "derlenemedi" bildirimi gelir ("mac-guncel günlüğüne bak ve düzelt" denir).

## Derleme ve yayın: her değişiklikten hemen sonra yayın (kullanıcı kararı 2026-11-23)
- Her değişiklik bitince sormadan ve beklemeden yayınlanır. "Yayına al" denmesi beklenmez.
- Web sürümü: commit -> `main`'e push, site kendiliğinden kurulur:
  - Denetim Raporu: Vercel (proje: halil-79b3/denetim-app). Vercel'in Git bağlantısı yok (organizasyon deposu Hobby'de Pro istiyor); yayın `.github/workflows/yayin.yml` ile GitHub Linux sunucusundan yapılır (secret `VERCEL_TOKEN`). `gh run list --workflow yayin.yml` `completed success` olana kadar izlenir, sonra `/api/version` SHA'sı karşılaştırılır.
  - Glow & Tone: Cloudflare Workers (Worker: fon-tini, bağlı depo: halilcakir-apps/fon-tini, dal: main, derleme: `sh cloudflare/derle.sh`, yayın: `npx wrangler deploy`). 3–4 dakikada siteye yansır; sitede kontrol edilir. Önizleme derlemeleri kapalıdır; yalnızca main yayınlanır.
  - İK Pusula: Cloudflare Workers (ik-yonetim.halilcakir.workers.dev), main'e push kendiliğinden kurulur.
- iPhone uygulamaları: Xcode Cloud'da derlenir. TestFlight'a yalnızca yayın sürümü, ben isteyince yüklenir: depoda `git tag testflight-$(date +%Y%m%d%H%M) && git push origin --tags` (derleme + Apple işlemesi ~10–15 dk). Durum: `gh workflow run xcode-cloud.yml -R halilcakir-apps/finans -f urun=<ürün ya da hepsi> -f islem=durum` (App Store anahtarı finans deposunda). **Derleme VALID olunca test grubuna verilmeli:** Xcode Cloud derlemeleri "Ben" dahili grubuna kendiliğinden düşmez (grupta "tüm derlemeler" açık olsa da); verilmezse TestFlight'ımda görünmez. Tüm iPhone uygulamaları için: `gh workflow run xcode-cloud.yml -R halilcakir-apps/finans --ref main -f urun=<ürün ya da hepsi> -f islem=dagit` (Apple işlemesini 8 dk'ya kadar bekler, en son derlemeyi dahili gruba verir; çıktıda "dahili durum: IN_BETA_TESTING" görününce bitti sayılır, bana ondan sonra "geldi" denir). Ürün adları: FinansIOS, Denetim, FonTini, IKPusulaiOS, LoomIOS, NavigasyonIOS. **Derleme numarası:** Aynı sürümde eskiden yüklenmiş daha büyük numaralı bir derleme varsa (ör. 202612011823) yenisi en üstte görünmez; o durumda project.yml'de MARKETING_VERSION yükseltilir (Finans 2026-12-06'da 0.3 yapıldı). project.yml'deki `scheme: {}` satırları ve `ci_scripts/ci_post_clone.sh` silinmez (Xcode Cloud bunlarla derler).
- Mac uygulamaları: Mac'te önce yerelde derlenip kurulur (ör. `./build.sh --install`) ve denenir, sonra commit -> push -> yayın. Bulut oturumundan yapılan değişikliği Mac açılınca mac-guncel kendisi yayınlar.
  - Yerel yayın betiği olanlar (Foto Birleştir, Navigasyon, Finans, Loom): `./yayinla.sh`
  - Bulut oturumundan Mac yayını (Mac'e dokunmadan, kullanıcıya iş bırakmadan): Mac açıksa mac-ortak çalıştırıcısı derler; çalıştırıcıda gh oturumu olmadığı için .dmg'yi depodaki `mac-dmg` dalına koyar. Bulut oturumu GitHub release oluşturamaz: .dmg'yi git ile `surumler` deposunda `dosyalar/<Ad>-<numara>.dmg` olarak push eder, `son/<uygulama>.json`'daki `dmg` adresini `https://raw.githubusercontent.com/halilcakir28/surumler/main/dosyalar/<Ad>-<numara>.dmg` yapar (güncelleyici her adresten indirir) ve API'den yeni numarayı görünce "yayında" der. Örnek: Finans `mac-yayinla.yml` (ayrıntı Finans CLAUDE.md). Diğer yerel yayın betikli uygulamalara gerektiğinde aynı akış eklenir.
  - Mac çalıştırıcısıyla derlenenler (Nexa ve Duvar: `derle.yml`; Meslek Arama: `derle-mac.yml`): `gh workflow run <akış> -R halilcakir-apps/<depo> --ref main`, yeşile kadar izlenir. Kurulu programlar yeni sürümü bulup "Güncelle / Sonra" der.
- Yayın, programların yeni sürümü gerçekten görebildiği an biter (kural 2026-11-30): her yayın betiği ve iş akışı, `surumler/son/<uygulama>.json` dosyasını güncelledikten sonra GitHub API'sinden (`gh api repos/halilcakir28/surumler/contents/son/<uygulama>.json -H "Accept: application/vnd.github.raw+json"`) yeni numarayı görene kadar kısa bekler. API önbelleksizdir; programlardaki "Güncellemeleri denetle" de aynı API'den okur. Saatte bir yapılan kendiliğinden denetim raw.githubusercontent.com'dan okur ve 5 dakikalık önbelleğe takılabilir; bunun için beklenmez. Bana "yayında" API'de yeni numara görüldükten sonra söylenir.
- Mac yayınında Apple onayı (notarize) rutin olarak YAPILMAZ: uygulama içi güncelleme için gerekmez, 15–60+ dakika sürer. Yalnızca ilk kurulum için dışarıdan indirilecek dmg gerekiyorsa `ONAYLA=1` ile yapılır (Loom'da `yayinla.sh`).
- Yalnızca belge (`.md`) değiştiyse yeni sürüm çıkarılmaz; sadece push edilir.
- Derlenemeyen ya da denenemeyen iş yayınlanmaz; önce düzeltilir.
- Eski gece 00:00 toplu yayın görevi (`~/araclar/gece-yayini/`) kapalı; betik yedek olarak duruyor.

## Nerede ne çalışır (2026-12-06'dan beri)
- iPhone derlemesi ve TestFlight: Xcode Cloud (ürünler: FinansIOS, Denetim, FonTini, IKPusulaiOS, LoomIOS, NavigasyonIOS).
- Mac gerektirmeyen işler (App Store Connect betikleri asc-*, Denetim web yayını, Playwright denemeleri, Glow & Tone haftalık içerik toplama): GitHub Linux sunucusu, `runs-on: ubuntu-latest`.
- Yalnız Mac'te yapılabilen işler (Mac uygulaması derleme/yayın): Mac'teki ortak çalıştırıcı, `runs-on: [self-hosted, macOS]`. Mac kapalıysa iş sırada bekler, açılınca çalışır (24 saat içinde açılmazsa o çalışma atlanır; mac-guncel yine yakalar).
- Yeni iş akışı Mac gerektiriyorsa `runs-on: [self-hosted, macOS]`, gerektirmiyorsa `runs-on: ubuntu-latest` olur. `macos-latest` / `macos-26` hiçbir yerde kullanılmaz, yedek olarak da konmaz.
- Çalıştırıcı organizasyon düzeyindedir: adı mac-ortak, klasörü `~/actions-runners/runner-ortak`, grubu Default (tüm private depolar), etiketleri self-hosted, macOS, ARM64. Oturum açılınca kendiliğinden başlar (LaunchAgent: `actions.runner.halilcakir-apps.mac-ortak`). Depo başına ayrı çalıştırıcı yoktur. Tek çalıştırıcı aynı anda tek iş yapar; iş "Queued" kalırsa önce sırada başka iş olup olmadığına bak.
- Mac'te çalışan iş akışı kişisel ekranı/dosyaları etkilememeli: `screencapture` kullanılmaz, `sudo`/`apt-get`/Homebrew kullanılmaz, anahtarlık listesi ve geçici anahtarlar iş sonunda geri alınır/silinir.
- Derlemeler main'e push ile BAŞLAMAZ; Actions iş akışları elle (`gh workflow run` ile), iPhone derlemesi `testflight-` etiketiyle başlatılır. Tetiklenince yeşile kadar izlenir (başarısızsa logu oku, düzelt, tekrar). TEK İSTİSNA: Denetim Raporu'nun site yayını (`yayin.yml`) her `main` push'unda kendiliğinden çalışır (`ios/`, `docs/`, `*.md` hariç).
- App Store'a gönderen ya da mağaza sayfasını değiştiren iş akışlarını test amacıyla çalıştırma; test için "Derleme denemesi (yayınlamaz)" gibi zararsız akışları kullan.
- GitHub alanı/kotası (repo boyutu, 100 MB dosya sınırı, LFS, artifact depolama, Linux dakikası) sorun olmaya başlarsa beni önceden bilgilendir.

## Mevcut projelerim (hepsi github.com/halilcakir-apps altında)
- Glow & Tone (depo: fon-tini): web + iPhone. Site: glowandtone.cakir.app
- Denetim Raporu (depo: denetim-app): web + iPhone + Mac (App Store). Site: denetim.cakir.app
- İK Pusula (depo: ik-yonetim): web + iPhone/iPad/Mac (siteyi açan kabuk, App Store). Site: ik-yonetim.halilcakir.workers.dev
- Duvar (depo: Duvar) ve Nexa (depo: Nexa; eski adı Pano): macOS menü çubuğu uygulamaları.
- Meslek Arama (depo: meslek-arama): macOS uygulaması (arayüzü web teknolojisiyle, uygulamanın içinde).
- Navigasyon (depo: navigasyon): iPhone + Mac.
- Foto Birleştir (depo: FotoBirlestir): macOS programı, benzer fotoğrafları bulur.
- Finans (depo: finans): iPhone + Mac kişisel bütçe uygulaması. Kişisel finans verisi yalnızca iCloud Drive'daki `Finans/finans.json` dosyasındadır; depoya ve koda asla girmez.
- Loom (depo: loom): iPhone + Mac radyo uygulaması (Apple TV ve CarPlay hazırlığı var). Paket kimliği com.halilcakir.loom.ios (iPhone ve Mac aynı). CarPlay Audio yetkisi için Apple'a başvuruldu (2026-11-30); onay gelince entitlement eklenir.
- surumler (halilcakir28/surumler): herkese açık sürüm deposu.
- Mac uygulamaları kendini günceller (Updater.swift), hepsinde aynı düzen: açılışta, saatte bir ve program öne gelince / menü kapanınca kendiliğinden yeni sürüme bakar; ayrıca menüde "Güncellemeleri denetle" ile elle sorulur. Yeni sürüm varsa "Güncelle / Sonra" der, Güncelle denince indirip kendini değiştirir ve yeniden açılır.
- İSTİSNA: Denetim Raporu ve İK Pusula'nın Mac uygulamaları bu düzende DEĞİL, App Store uygulamasıdır. Denetim'in menüsündeki "Güncellemeleri Denetle…" (`ios/Denetim/UpdateChecker.swift`) App Store'daki sürüme bakar ve App Store sayfasını açar. Site içeriği uygulama beklemeden kendiliğinden güncellenir.
- Derleme numarası her yayında artmalı, bozulursa güncelleme durur.
- Hem iPhone hem Mac'te olan uygulamalarda görünen sürüm iki tarafta aynıdır: depodaki değişiklik sayısı (`git rev-list --count HEAD`), derleme betiği ve `ci_scripts/ci_post_clone.sh` yazar. Parantezdeki derleme numaraları ayrı kalır (iPhone'unkini Xcode Cloud verir, değiştirilemez). Şu an Finans'ta uygulandı (2026-12-07); diğerlerine o projede çalışılırken aynı şekilde taşınır.
- Updater.swift tüm uygulamalarda birebir aynıdır (yalnızca `Updater.shared` satırı farklı); birinde düzeltme yapılırsa diğerlerine de aynen taşı.
- Güncelleyici, indirilen uygulamanın paket kimliği (bundle identifier) çalışanınkiyle aynı değilse kurulumu reddeder. Bu yüzden yayınlanmış bir Mac uygulamasının paket kimliği DEĞİŞTİRİLMEZ. Değişmesi şartsa kullanıcıya haber ver: o sürüm bir kez elle kurulur; verilere dokunulmaz.
- Yerel deneme kopyaları (ör. Loom'da `yerel.sh`) güncelleyici üzerine yazmasın diye çok büyük sürüm numarasıyla derlenir. İşin sonunda yerel deneme kopyası kapatılıp silinir; kullanıcı yalnızca yayınlanmış sürümü kullanır.
- Herkese açık iletişim adresi hep destek@cakir.app; kişisel adresim hiçbir yere yazılmaz.
- Gizli bilgiler (App Store anahtarı, Vercel anahtarı vb.) yalnızca GitHub'ın şifreli gizli bilgilerinde (secrets) durur; koda, notlara, commit'e yazılmaz.

## Değişiklik kuralı (sormadan uygula)
Her değişiklikten sonra: (Mac'teysen ve Mac uygulamasıysa) yerelde derle, kur ve dene -> commit -> push -> main'e al -> YAYINLA (yukarıdaki yayın adımı) -> yayının bittiğini doğrula -> bana kısaca bildir. Bulut oturumundaysan: commit -> main'e push; web yayını kendiliğinden olur, iPhone için istenirse `testflight-` etiketi, Mac uygulaması Mac açılınca kendiliğinden yayınlanır (hemen gerekirse bulut oturumu Mac çalıştırıcısıyla kendisi yayınlar; yukarıdaki "Bulut oturumundan Mac yayını"). Kullanıcıya Mac'te komut çalıştırtılmaz. Web sürümü varsa sitede gerçekten çalıştığını denetle. Yapay zekâ araçlarının açtığı başka dallarda (claude/..., codex/..., copilot/..., cursor/... vb.) main'e girmemiş iş varsa önce onları da dahil et.
