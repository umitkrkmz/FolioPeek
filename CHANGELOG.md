# Değişiklik Günlüğü / Changelog

[Türkçe](#türkçe) · [English](#english)

FolioPeek [Microsoft Store'da](https://apps.microsoft.com/detail/9N345C2XQVXB?mode=direct).
FolioPeek is [in the Microsoft Store](https://apps.microsoft.com/detail/9N345C2XQVXB?mode=direct).

---

## Türkçe

### 1.9.0 — 2026-12-10

- **İnceleme şekilleri, belirtme kutusu (callout), damgalar ve biçimlendirilebilir metin notları.** Dikdörtgen (`/Square`),
  daire (`/Circle`), çizgi ve ok (`/Line`), belirtme çizgili metin (`/FreeTextCallout`) ve hazır/dinamik tarihli damgalar
  (`/Stamp` — *Onaylandı, Taslak, Gizli, İncelendi, Kopya*; bağımsız tarih/saat/yazar anahtarları ve özel alt satır düzenleme)
  ekleyin. Metin notlarında yazı boyutu, metin rengi, dolgu (şeffaf dahil) ve çerçeve seçin; tüm öğeler **F6 Yorumlar**
  panelinde listelenir.
- **Paylaşım için vektör düzleştirme (*Flatten Copy*).** *Dosya → Paylaşım için düzleştir…* (veya *Sayfa* menüsü) ile form
  alanlarını, vurguları, çizimleri, şekilleri, metin notlarını ve damgaları metin aranabilirliğini, bağlantıları ve içindekileri
  koruyarak sayfa içeriğine vektör olarak gömüp salt okunur yeni bir PDF kopyası kaydedin (isteğe bağlı yapışkan yorum ve yanıt
  temizliğiyle; asıl dosya değişmez).
- **İçindekiler (Bookmark) düzenleyici (Ücretsiz).** Sol kenar çubuğundan (yer imi olmayan PDF'lerde *Görünüm → İçindekiler*
  ile açarak) geçerli sayfaya yer imi ve alt başlık ekleyin, yeniden adlandırın, hedef sayfayı güncelleyin, yukarı/aşağı taşıyın,
  girintileyin/dışarı çıkarın veya silin (`Ctrl + Z / Y` destekli).
- **Pro — Gizlilik Röntgeni (*Privacy X-Ray* / Göndermeden Önce Kontrol).** PDF'yi paylaşmadan önce %100 çevrimdışı tarayarak
  **siyah kutu veya uygulanmamış `/Redact` altında kalmış seçilebilir gizli metinleri (sahte karartma riski)**, gömülü
  JavaScript/otomatik eylemleri, gizli meta veri/XMP/`/PieceInfo` kayıtlarını, belge ve sayfa eklerini, yapışkan yorumları ve
  düzenlenebilir form alanlarını görün; tek tıkla doğrulanmış **temiz teslim kopyası** oluşturun.
- **Pro — Bates numaralandırma.** *Filigran, sayfa numarası ve Bates* penceresinde önek, başlangıç numarası, sıfır doldurma
  (`4–8` basamak), sonek, 6 kenar konumu ve özel sayfa aralığıyla ardışık Bates damgaları ekleyin; büyütülebilir canlı önizlemeyle
  köşeleri netçe kontrol edin.

### 1.8.0 — 2026-12-09

- **Birleştirme tuvali projeleri (`.folioboard`).** Tuvaldeki kaynak PDF'leri, deste sırasını, seçili sayfaları ve döndürmeleri
  yerel proje dosyası olarak kaydedip daha sonra kaldığınız yerden devam edin (parolalar asla diske yazılmaz). Taşınan veya eksik
  kaynak dosyaları tek tıkla yeniden bağlayın (aynı klasördeki kardeş dosyalar otomatik eşleştirilir).
- **Boş sayfa ekleme, kayıpsız kırpma (`CropBox`) ve otomatik PDF bölme.** Geçerli sayfa boyutuna uyumlu veya A4/Letter
  (Dikey/Yatay) boş sayfalar ekleyin (`Ctrl + Z / Y` destekli). 8 tutamaçlı görsel önizleme ve mm girişiyle sayfaları kayıpsız
  kırpın, dilediğiniz zaman tek tıkla sıfırlayın. Belgeyi her *N* sayfada bir, üst düzey içindekiler (bookmark) başlıklarına
  göre veya özel sayfa aralıklarıyla (`1-3; 4-8; 9-`) otomatik çoklu PDF'lere bölün.
- **Klasörde çevrimdışı PDF arama (`Ctrl + Shift + F`) ve sekme sürükle-sıralama.** Seçtiğiniz klasör ve alt klasörlerdeki
  PDF metinleri ile yorum/yanıtlarında çevrimdışı arayın; bir sonuca tıkladığınızda ilgili PDF sekmede açılıp eşleşen metin
  parlatılır. Açık PDF sekmelerini tarayıcılardaki gibi tutup sağa/sola sürükleyerek sıralayın.
- **Pro — Teslim paketi (Birleştirme Tuvali 2.0).** Tuvaldeki bağlı belgeleri isteğe bağlı kapak sayfası, 20+ bölümde otomatik
  sayfalanan tıklanabilir `/GoTo` içindekiler tablosu, kaynak yer imlerini koruyan hiyerarşik PDF yer imleri ve isteğe bağlı
  bölüm ayırıcı/sayfa numaralarıyla tek teslim PDF'sine dönüştürün.
- **Pro — Portal boyutuna sığdır (hedef MB sıkıştırma ve maks. MB bölme).** `1 / 2 / 5 / 10 MB` veya özel hedef boyut belirleyin;
  isteğinize göre uyarlanabilir (en yüksek okunabilir kalite + PowerPoint/Word `/ICCBased` görsel desteği) veya **yalnızca
  kayıpsız** modu seçin. Tek dosya hedefe sığmazsa tek tıkla her parçası hedefin altında olacak şekilde otomatik bölün.

### 1.7.0 — 2026-12-09

- **Belge ekleri paneli (`/Names/EmbeddedFiles`).** PDF kataloğuna gömülü dosyaları ve sayfa eklerini sol kenar çubuğundaki
  birleşik **Ekler** sekmesinde görün; tek tıkla farklı kaydedin, yeni belge eki ekleyin veya kaldırın.
- **Çevrimdışı dijital imza doğrulama (gömülü PAdES + harici `.pdf.p7s`).** E-imzalı PDF'lerde veya aynı klasörde eşlik eden
  ayrık `.pdf.p7s` (CAdES/PKCS#7) imza dosyalarında imzalayanı, sertifika vereni, imza tarihini ve belge bütünlüğünü internete
  bağlanmadan doğrulayın; tek tıkla Windows'un yerel sertifika penceresini açın.
- **Tam ekran, bölünmüş görünüm ve okuma konforu.** **Tam ekran (`F11`)**, **Sayfaya sığdır (`Ctrl + 9`)**, belgeyi değiştirmeden
  **geçici görünüm döndürme (`Ctrl + Shift + + / -`)** ve aynı belgede üst/alt ya da yan yana bağımsız kaydırılabilir
  **bölünmüş görünüm (Split View)**.
- **Form ve imza tamamlama.** Açılır liste (**ComboBox**) ve seçim listesi (**ListBox**) AcroForm alanları, **Paraf (Initials)**,
  hızlı Doldur & İmzala sembolleri (`✓ ✕ • ○`) ve isteğe bağlı (varsayılan kapalı) Windows DPAPI şifreli yerel imza kasası.
- **İç bağlantı canlı önizleme ve masaüstüne sayfa çekme.** Belge içi bağlantıların (`/GoTo`, `/Dest`) üzerine gelince hedef
  sayfanın ilgili bölümünü yerel olarak anında önizleyin (*Ayarlar → Okuma* altından kapatılabilir; web bağlantılarında çalışmaz).
  Sol kenar çubuğundan tek veya çoklu seçilen sayfaları doğrudan Masaüstüne, klasöre veya mesajlaşma/e-posta uygulamalarına
  sürükleyip bırakarak anında temiz PDF dosyası oluşturun.

### 1.6.0 — 2026-12-08

- **Vurgulara ve işaretlere bağlı yorumlar.** Adobe Acrobat Reader veya diğer PDF okuyucularda vurgu, altı çizili, üstü çizili,
  dalgalı çizgi, şekil, çizim veya damgalara eklenen yorumları okuyun ve düzenleyin; FolioPeek'teki vurgulara da yorum ekleyin.
- **Tüm Yorumlar paneli (F6).** Belgedeki tüm yorum, işaret, düzeltme önerisi ve ekleri sayfaya göre gruplanmış sağ yan panelde
  görün; arayın, filtreleyin, sıralayın, tek tıkla ilgili yere atlayıp parlatın veya çift tıkla açın.
- **Yorum yanıtları ve inceleme durumu.** Yorumlara yanıt yazın, mevcut yanıt zincirlerini okuyun ve **Tamamlandı**, **Kabul edildi**,
  **Reddedildi** ya da **İptal edildi** durumu atayın.
- **Altı çizili, üstü çizili ve hızlı seçim çubuğu.** Metin seçtiğinizde hemen üstte açılan mini araç çubuğuyla tek tıkla vurgulayın,
  altını/üstünü çizin, vurgulayarak yorum ekleyin veya kopyalayın.
- **Hover önizleme ve tek tıkla inceleme özeti.** Sayfadaki yorum, düzeltme işareti ve eklerin üzerine fareyle gelince içeriğini
  anında önizleyin. Panel başlığından tüm yorum, alıntı ve yanıtları temiz Markdown veya metin özeti olarak panoya kopyalayın ya da
  dışa aktarın.

### 1.5.1 — 2026-12-07

- **PDF yorumları.** Dosyaya gömülü simgeli yorumları tıklayarak okuyun. Yorum ekleyin, metnini düzenleyin, simgeyi aynı
  sayfada sürükleyin veya yorumu silin. Mevcut simge rengi korunur. **Görünüm** menüsünden rengi ve simgeyi seçebilirsiniz.
- **Metin notları ve düzeltme önerileri.** **Not ve yorum** menüsünden sayfaya görünür bir metin notu ekleyin.
  Not kutusu metne göre boyutlanır. **Seçili metni değiştir** ve **Metin ekle** önerileri PDF açıklaması olarak kaydedilir.
  Öneriyi silince ona bağlı işaret de kalkar. Sayfanın asıl metni korunur.
- **Sayfaya dosya ekleme.** Dosyayı PDF sayfasına iliştirin. Ek simgesine tıklayıp **Farklı kaydet** ile bir kopyasını alın
  veya eki sağ tık menüsünden PDF'den kaldırın.
- **Kaydedilmemiş değişiklikler.** FolioPeek'in temasıyla gösterilen uyarı, sekme kapatırken dosya adını ve uygulamadan
  çıkarken kaydedilmemiş belge sayısını gösterir.

### 1.5.0 — 2026-12-07

- **Sesli okuma (ücretsiz).** Geçerli sayfayı veya seçili metni Windows'un yüklü sesleriyle çevrimdışı dinleyin.
  Okunan kelimeyi ekranda takip edin, oynatmayı duraklatın ve hızı veya ses yüksekliğini ayarlayın.
- **Seçili alanda yazı tanıma (Pro).** PDF sayfasında bir alanı işaretleyin. Tanınan metni panoya kopyalayın veya
  **Notlarım**'a kaydedin.
- **PDF sıkıştırma (Pro).** **Kaliteyi koru**, **Dengeli** veya **En küçük dosya** ayarını seçin. Boyutları karşılaştırın
  ve dosya küçüldüyse sonucu ayrı bir kopya olarak kaydedin.

### 1.4.0 — 2026-12-04

- **Kalem ve silgi.** Kalem rengini, kalınlığını ve ucunu seçin. Silgi, FolioPeek çizgisinin tamamını veya ayarladığınız
  boyuttaki alanı siler. PDF'yi kaydedip yeniden açtığınızda da çizimleri düzenleyebilirsiniz. Geri alınmış bir işlem
  varsa çizim çubuğunda **Yinele** görünür.
- **Arama ve sonuçlara gitme.** Tek PDF açıkken sade arama kutusu, iki veya daha fazla PDF açıkken kapsam seçici görünür.
  Ok tuşlarıyla veya sonuç listesine tıklayarak eşleşen metne gidin. Tüm belgelerde ararken tek PDF kalırsa arama metni
  korunur ve arama kalan belgede devam eder.
- **Yan yana okuma.** *Görünüm → Sayfa düzeni* menüsünde iki sayfayı yan yana açabilir ve kapağı tek gösterebilirsiniz.
  Otomatik düzen, sıraya sığan sayfa sayısını yakınlaştırmaya ve pencere genişliğine göre değiştirir. Okuduğunuz sayfa
  görünürde kalır.

### 1.3.0 — 2026-12-03

- **Açık PDF'lerde arama.** Ctrl + F veya büyüteçle aramayı açın. **Bu belge** ve **Açık olan tüm belgeler** seçenekleri
  arasında geçin. Sonuçta dosya adı, sayfa numarası ve kısa bir metin parçası görünür. Sonucu seçince ilgili sekmeye ve
  sayfaya gidilir.
- **Bağlantı onay penceresi.** Web bağlantılarında hedef alan adı kalın, tam adres kopyalanabilir olarak gösterilir.
  E-posta bağlantılarında varsayılan e-posta uygulamasında yeni bir ileti açılacağı belirtilir. Pencere açık ve koyu
  temaya uyar, varsayılan seçim **Vazgeç** olur.

### 1.2.1 — 2026-12-01

- **Görsellerden PDF** ile görseldeki yazıyı seçilebilir, kopyalanabilir ve aranabilir hale getirebilirsiniz. Bunun için Windows'ta yüklü bir yazı tanıma dili gerekir. Pro'da taranmış PDF'ye eklenen metin katmanı görünmez kalır ve görseldeki yazıyla hizalanır.
- **Birleştirme tuvali** desteleri satırlara diziyor. **Çıktı sırası** panelinde dosya adına göre arayabilir, desteleri taşıyabilir ve çıktıdaki sayfa aralıklarını görebilirsiniz. Birleştirmeye eklenemeyen dosyalar listelenir ve okunabilenlerle devam edebilirsiniz.
- **Metin seçimi ve kalıcı karartma** daha hassas. Seçim kısa sembollere daha iyi hizalanır ve **Seçili metni karart** seçimdeki sayıları da kapsar. Karartılan alanın dışındaki bağlantılar tıklanabilir kalır.
- Bazı PDF'lerde eksik görünen renk geçişli arka planlar düzeltildi.
- Yerel **Hata günlüğü** artık **Ayarlar → Genel** bölümünden açılabiliyor.

### 1.2.0 — 2026-11-24

- **Notlarım** (alıntı eklemek Pro'da): seçili metne ya da bir vurguya sağ tıklayıp *Notlarıma kaydet*. Alıntılar dosya ve
  sayfasıyla tek bir not defterinde toplanır (Ctrl + Shift + N, *Araçlar* menüsü, giriş ekranındaki kart): belgeye göre gruplu,
  aranabilir, her alıntıya kendi yorumunuz. **Sayfaya git** belgeyi açar ve alıntıyı birkaç saniye parlatır. Markdown/TXT
  olarak dışa aktarılır. Kaydedilmiş notları okumak, açmak, silmek ve dışa aktarmak ücretsizdir. Notlar yalnızca bu
  bilgisayarda tutulur.
- **Web'de ara** (ücretsiz): seçili metne sağ tık → *Bing ile ara: "…"*; arama motoru *Ayarlar → Okuma*'dan (Bing, Google,
  DuckDuckGo). Aramayı tarayıcınız yapar; FolioPeek internete bağlanmaz.
- Bir vurguya sağ tıklamak artık vurguyu hemen silmiyor; *Vurguyu sil* ve *Notlarıma kaydet* seçenekli bir menü açıyor.
- Birkaç işi başarıyla bitirdikten sonra Microsoft Store'un değerlendirme penceresi bir kez gösterilebilir; bir daha sorulmaz.

### 1.1.0 — 2026-11-24

**Yeni yazdırma penceresi** (Ctrl + P), ücretsiz:
- Canlı önizleme: önizlemede ne görüyorsanız kağıda o basılır; kaydırılabilir, yakınlaştırılabilir, sığınca iki kağıt yan yana.
- Yazıcının durumu (hazır, çevrimdışı, dikkat istiyor), "bu sayfa" seçeneği önizlemedeki sayfayı izler.
- Otomatik yön (her sayfa kendi yönüyle), kopya ve harmanlama, renkli ya da siyah-beyaz.
- İki taraflı baskı "kitap gibi" ya da "takvim gibi" seçilir; kağıdın hangi kenarından döneceğini FolioPeek seçer.
- Daha fazla ayar: kağıt boyutu ve türü, baskı kalitesi, yaprak başına 1-2-4-6-9 sayfa, gerçek boyut / kağıda sığdır / özel ölçek,
  kenar boşluğu, notlar, ters sıra, kağıda tarih ve saat.
- Seçimler her yazıcı için ayrı hatırlanır. Windows'un kendi penceresi Ctrl + Shift + P ile hâlâ bir tık uzakta.

### 1.0.1 — 2026-11-23

- **Yardım → Destek ve sorun bildirme** artık giriş yapmadan okunabilen [yardım ve destek sayfasını](SUPPORT.md) açıyor
  (eskiden GitHub'da yeni sorun bildirme sayfasına gidiyordu).
- **Uygulamayı değerlendir:** *Yardım* menüsünde ve *Ayarlar → Hakkında*'da; Microsoft Store'daki değerlendirme
  sayfasını açar. Bağlanan Microsoft Store'dur; FolioPeek yine internete bağlanmaz.
- **FolioPeek Pro** eklentisi Microsoft Store'da: *PRO* düğmesinden tek seferlik satın alınır; başka bir bilgisayarda ya da
  yeniden kurduktan sonra *Satın alımı geri yükle* ile geri gelir.

### 1.0.0 — 2026-11-20

Microsoft Store'daki ilk sürüm.

**Ücretsiz**
- Sekmelerle hızlı okuma, içindekiler, Ctrl + F ile arama; Özgün, Koyu ve Sepya okuma modları
- Vurgulama, serbest çizim ve metin notu (gerçek PDF notu olarak kaydedilir); her adım Ctrl + Z ile geri alınır
- Form doldurma; çizilen, yazılan ya da görselden imza; bugünün tarihi ve kısa metin
- İki birleştirme yolu: klasik liste ve sayfaları sürükleyip sırayı kablolarla kurduğunuz birleştirme tuvali
  (içindekiler, bağlantılar, formlar ve notlar korunur)
- Sayfa düzenleme: döndürme, sıralama, silme, ayırma, başka PDF'lerden sayfa ekleme
- Görsellerden PDF, PDF'ten PNG/JPEG (150 veya 300 DPI)
- Belge özellikleri (Ctrl + D): dosya bilgileri ve belgede saklanan başlık, yazar gibi bilgiler
- Yazdırma; açık ve koyu tema; Türkçe ve İngilizce

**Pro (tek seferlik)**
- Denetlenen kalıcı karartma
- Yazı tanıma ve aranabilir PDF (Windows'un kendi yazı tanımasıyla, çevrimdışı)
- Parola (AES-128) ve gizli bilgileri temizleme; meta veri düzenleme
- Filigran, sayfa numarası, üst ve alt bilgi

**Gizlilik:** internete hiç bağlanmaz; hesap, reklam ve telemetri yok. Ayrıntılar: [Gizlilik politikası](PRIVACY.md).

---

## English

### 1.9.0 — 2026-12-10

- **Review shapes, callouts, rubber stamps & styled text notes.** Place standard PDF rectangles (`/Square`), ellipses
  (`/Circle`), lines and arrows (`/Line`), callouts (`/FreeTextCallout`) and preset/dynamic dated rubber stamps (`/Stamp` —
  *Approved, Draft, Confidential, Reviewed, Copy* with independent date/time/author toggles and custom subtitle editing). Style
  FreeText notes with font size, text color, fill (including transparent) and border; all items integrate with the **F6 Comments**
  panel.
- **Vector Flatten Copy for sharing.** Use *File → Flatten copy for sharing…* (or the *Page* menu) to bake interactive form
  fields, highlights, drawings, shapes, text boxes and stamps into page content as vectors while keeping text searchable and
  preserving links and bookmarks (with optional sticky comment/reply removal; your original file stays untouched).
- **Bookmark Editor (Free).** Add bookmarks and child headings at the current page directly in the sidebar (open *View →
  Bookmarks* even on PDFs without existing outlines), rename, update target pages, reorder, indent/outdent or delete with full
  `Ctrl + Z / Y` undo/redo.
- **Pro — Privacy X-Ray (pre-send audit).** Scan PDFs 100% locally before sharing to catch **fake redactions (selectable text
  trapped under solid dark boxes or unapplied `/Redact` marks)**, embedded JavaScript/auto-actions, hidden metadata/XMP/`/PieceInfo`,
  document & page attachments, sticky comments and editable form fields, then generate a verified **clean delivery copy** in one click.
- **Pro — Bates numbering.** Add sequential Bates stamps inside *Watermark, page numbers & Bates* with custom prefix, start
  number, zero-padded digits (`4–8`), suffix, six edge positions, custom page ranges and a click-to-enlarge live preview.

### 1.8.0 — 2026-12-09

- **Merge Board projects (`.folioboard`).** Save Merge Board sources, deck order, page selections and rotations as a local JSON
  project file and resume anytime (passwords are never saved). Missing or moved source PDFs can be relinked in one click with
  automatic sibling matching in the same folder.
- **Blank pages, lossless `CropBox` cropping and automatic PDF splitting.** Insert blank pages matching the current page or
  A4/Letter (with full `Ctrl + Z / Y` undo/redo). Crop pages losslessly using an interactive 8-handle preview and millimeter
  inputs, with one-click reset back to `/MediaBox`. Split PDFs automatically every *N* pages, by top-level bookmarks, or by
  custom ranges (`1-3; 4-8; 9-`).
- **Offline Search in Folder (`Ctrl + Shift + F`) and drag-to-reorder tabs.** Search PDF text, comments and replies across a
  local folder and its subfolders completely offline; clicking any result opens that PDF at the matched page and highlights the
  hit. Drag open PDF tabs left or right in the title bar to reorder them like a browser.
- **Pro — Delivery package (Merge Board 2.0).** Build a packaged PDF from linked board documents with a custom cover page,
  auto-paginated clickable `/GoTo` Table of Contents, hierarchical bookmarks (nesting source outlines under each section),
  optional section divider pages and footer page numbers.
- **Pro — Fit to portal size (target MB compression & max-MB split).** Pick `1 / 2 / 5 / 10 MB` or a custom target size in
  adaptive (highest readable quality, now including `/ICCBased` Office/PowerPoint images) or **lossless-only** mode; if a
  single file cannot fit, split it into parts under the size limit in one click.

### 1.7.0 — 2026-12-09

- **Document attachments panel (`/Names/EmbeddedFiles`).** View document-level embedded files alongside page attachments in one
  unified **Attachments** tab in the left sidebar; extract with **Save as**, add new document attachments or remove them.
- **Offline digital signature verification (embedded PAdES + companion `.pdf.p7s`).** Verify embedded PDF signatures and companion
  detached `.pdf.p7s` (CAdES/PKCS#7) signature files completely offline — showing signer, issuer, timestamp, tamper/integrity status
  and Windows' native certificate viewer.
- **Full Screen, Split View and reading comfort.** **Full Screen (`F11`)**, **Fit Page (`Ctrl + 9`)**, temporary read-only
  **View Rotation (`Ctrl + Shift + + / -`)** and independent horizontal or vertical **Split View** for comparing two sections of
  the same PDF.
- **Form and signature completion.** AcroForm dropdown (**ComboBox**) and list (**ListBox**) fields, **Initials**, quick Fill-and-Sign
  symbols (`✓ ✕ • ○`) and an opt-in (off by default) Windows DPAPI encrypted local signature vault.
- **Live internal link preview and drag pages out.** Hover internal PDF links (`/GoTo`, `/Dest`) to preview the target section
  locally (toggleable under *Settings → Reading*; never triggers for web links). Drag single or multi-selected thumbnails from the
  left sidebar straight to your Desktop, File Explorer or other apps as a clean PDF.

### 1.6.0 — 2026-12-08

- **Comments on highlights and markups.** Read and edit comments attached to highlights, underlines, strikethroughs, squiggly lines,
  shapes, ink drawings and stamps created in Adobe Acrobat Reader or other viewers, and attach comments to your own highlights.
- **Comments side panel (F6).** View every comment, markup, proofreading suggestion and attachment grouped by page in a right-hand
  panel with search, filters, sorting, click-to-jump highlighting and double-click to open.
- **Threaded replies and review status.** Read and add replies and set a review status (**Completed**, **Accepted**, **Rejected** or
  **Cancelled**).
- **Underline, strikethrough and floating selection bar.** Select text to highlight, underline, strikethrough, highlight with a comment
  or copy from a compact bar right above the selection.
- **Hover previews and one-click review summary.** Hover over any comment, proofreading mark, commented highlight or page attachment
  to preview it instantly. Copy or export all comments, quoted passages and replies as clean Markdown or plain text from the panel header.

### 1.5.1 — 2026-12-07

- **PDF comments.** Click an embedded comment icon to read it. Add, edit or delete a comment, or drag its icon within
  the page. Existing icon colours are preserved. Use **Appearance** to change the colour or icon.
- **Text notes and proofreading suggestions.** Use **Note and comment** to add a visible text note that fits its content.
  **Replace selected text** and **Insert text** save suggestions as PDF annotations. Deleting a suggestion removes its mark.
  The original page text stays intact.
- **Page attachments.** Attach a file to a PDF page. Click its icon and choose **Save as** to extract a copy, or use the
  right-click menu to remove the attachment from the PDF.
- **Unsaved changes.** The themed prompt shows the file name when closing a tab and the number of unsaved documents
  when exiting FolioPeek.

### 1.5.0 — 2026-12-07

- **Read aloud (free).** Listen to the current page or selected text offline with installed Windows voices.
  Follow the highlighted word, pause playback and adjust speed or volume.
- **Text recognition in a selected area (Pro).** Draw a box on a PDF page. Copy the recognized text or save it to **My notes**.
- **PDF compression (Pro).** Choose **Preserve quality**, **Balanced** or **Smallest file**. Compare file sizes and save
  a separate copy if compression reduces the size.

### 1.4.0 — 2026-12-04

- **Pen and eraser.** Choose a pen colour, thickness and tip. Erase a whole FolioPeek stroke or the part covered by
  the area eraser, whose size you can adjust. Ink remains editable after saving and reopening the PDF. **Redo** appears
  in the drawing toolbar when an edit can be reapplied.
- **Find and match navigation.** Find stays compact with one PDF and shows a scope selector with two or more. Use the
  arrows or select a result to jump to the matching text. If only one PDF remains during an all-document search,
  the query carries over to that document.
- **Side-by-side reading.** Under *View → Page layout*, show facing pages and optionally keep the cover on its own.
  The automatic layout adjusts pages per row to the zoom and window width while keeping the page you are reading in view.

### 1.3.0 — 2026-12-03

- **Search across open PDFs.** Press Ctrl + F or click the magnifier to open Find. Switch between **This document** and
  **All open documents**. Each result shows the file name, page number and a short excerpt. Select a result to jump to
  its tab and page.
- **Link confirmation dialog.** Web links show the destination domain in bold above the full, copyable address. Email
  prompts explain that a new message will open in the default email app. The dialog follows the light or dark theme and
  defaults to **Cancel**.

### 1.2.1 — 2026-12-01

- **Images to PDF** can make text in images selectable, copyable and searchable. This requires a text recognition language installed in Windows. When Pro makes a scanned PDF searchable, the text layer stays invisible and aligns with the text in the image.
- The **merge board** arranges decks in rows. Use the **Output order** panel to search by file name, move decks and check the output page ranges. Files that could not be added are listed so you can continue with the readable ones.
- **Text selection and permanent redaction** are more precise. Selection aligns more closely with small symbols, and **Redact selected text** covers numbers within the selection. Links outside redacted areas remain clickable.
- Fixed missing gradient backgrounds in some PDFs.
- Open the local **Error log** from **Settings → General**.

### 1.2.0 — 2026-11-24

- **My notes** (adding a quote is Pro): right-click selected text or a highlight and choose *Save to my notes*. Quotes are
  collected with their file and page in one notebook (Ctrl + Shift + N, the *Tools* menu, a card on the home screen):
  grouped by document, searchable, with your own comment under each. **Go to page** opens the document and makes the quote
  glow for a few seconds. Export to Markdown/TXT. Reading, opening, deleting and exporting saved notes are free. Notes are
  kept only on this PC.
- **Search the web** (free): right-click selected text → *Search Bing for "…"*; choose the engine in *Settings → Reading*
  (Bing, Google, DuckDuckGo). Your browser does the search; FolioPeek does not go online.
- Right-clicking a highlight no longer deletes it at once; it opens a menu with *Delete highlight* and *Save to my notes*.
- After a few jobs finish successfully, the Microsoft Store's rating window may be shown once; it is never asked again.

### 1.1.0 — 2026-11-24

**New print window** (Ctrl + P), free:
- Live preview: what you see is what is printed; scrolls, zooms, two sheets side by side when they fit.
- The printer's state (ready, offline, needs attention); "this page" follows the page in the preview.
- Automatic orientation (each page the way it is), copies and collation, colour or black and white.
- Two-sided printing chosen as "like a book" or "like a calendar"; FolioPeek picks the paper edge.
- More settings: paper size and type, print quality, 1-2-4-6-9 pages per sheet, actual size / fit to paper / custom scale,
  margins, notes, reverse order, date and time on paper.
- Choices are remembered per printer. The Windows print dialog is still one click away with Ctrl + Shift + P.

### 1.0.1 — 2026-11-23

- **Help → Help and report a problem** now opens the [help and support page](SUPPORT.md), which can be read without
  signing in (it used to open GitHub's new-issue page).
- **Rate this app:** in the *Help* menu and *Settings → About*; opens the rating page in the Microsoft Store. The
  Microsoft Store connects, FolioPeek itself still never goes online.
- The **FolioPeek Pro** add-on is in the Microsoft Store: a one-time purchase from the *PRO* button; on another PC or
  after reinstalling, *Restore purchase* brings it back.

### 1.0.0 — 2026-11-20

First release in the Microsoft Store.

**Free**
- Fast tabbed reading, bookmarks, Ctrl + F search; Original, Dark and Sepia reading modes
- Highlights, freehand ink and text notes (saved as real PDF annotations); every step can be undone with Ctrl + Z
- Form filling; a drawn, typed or picture signature; today's date and short text
- Two ways to merge: a classic list, and a merge board where you drag pages and wire the order with cables
  (bookmarks, links, forms and notes are kept)
- Page editing: rotate, reorder, delete, extract, insert pages from other PDFs
- Images to PDF, PDF to PNG/JPEG (150 or 300 DPI)
- Document properties (Ctrl + D): file details and the title, author and other information stored in the document
- Printing; light and dark themes; Turkish and English

**Pro (one-time)**
- Verified permanent redaction
- Text recognition and searchable PDF (built-in Windows text recognition, offline)
- Passwords (AES-128) and removing hidden details; metadata editing
- Watermarks, page numbers, headers and footers

**Privacy:** never goes online; no account, ads or telemetry. Details: [Privacy policy](PRIVACY.md).
