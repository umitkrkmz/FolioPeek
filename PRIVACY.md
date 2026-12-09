# FolioPeek — Gizlilik Politikası / Privacy Policy

Son güncelleme / Last updated: 2026-12-09

[Türkçe](#türkçe) · [English](#english)

---

## Türkçe

### Kısaca

* Hesap veya oturum açma gerekmez.
* Reklam, izleme, analiz veya telemetri yoktur.
* Geliştiricinin işlettiği hiçbir sunucu yoktur.
* FolioPeek **internete hiç çıkmaz**; uygulama paketinde ağ erişim yetkisi (`internetClient`) bulunmaz.

### Belgeleriniz

* Açtığınız PDF'ler yalnızca bilgisayarınızda, Windows'un kendi PDF ve yazı tanıma bileşenleriyle ve uygulamanın içindeki kütüphanelerle işlenir. FolioPeek belgelerinizi sunucuya yüklemez.
* Siz kaydetmedikçe açık dosyada değişiklik yapılmaz. Kaydettiğiniz ya da dışa aktardığınız dosyalar yalnızca sizin seçtiğiniz yere yazılır. Kayıt sırasında veri kaybını önlemek için önce geçici bir dosya yazılır, doğrulandıktan sonra hedef dosyayla değiştirilir.
* **İmza ve isteğe bağlı imza kasası:** Varsayılan olarak oluşturduğunuz imza diske kaydedilmez; yalnızca uygulama açıkken bellekte tutulur ("Son imzayı kullan") ve uygulamayı kapatınca silinir. İsterseniz imza penceresindeki *"Bu bilgisayarda sakla (şifreli)"* kutusunu işaretleyerek imzalarınızı yalnızca bu bilgisayarda Windows Veri Koruma API'si (DPAPI) ile şifreli olarak saklayabilirsiniz (`signatures.dat`). Kayıtlı imzaları dilediğiniz zaman İmza penceresinden veya *Ayarlar → Notlar* bölümünden tek tıkla silebilirsiniz. İmza, siz bir belgeye yerleştirip kaydettiğinizde o belgenin parçası olur.
* **Not yazarı:** Ayarlar'a bir ad yazarsanız, eklediğiniz notlara ve PDF yorumlarına yazar olarak bu ad yazılır ve kaydettiğiniz belgeyle birlikte gider. Boş bırakabilirsiniz.
* **Kalem çizimleri** PDF'yi kaydettiğinizde o dosyaya düzenlenebilir açıklamalar olarak yazılır.
* **PDF yorumları ve düzeltme önerileri** kaydettiğiniz PDF'nin içine yazılır. Belgeyi paylaştığınızda bu açıklamalar da belgeyle birlikte gider.
* **Belge ve sayfa ekleri:** Sayfaya veya belgeye (`/EmbeddedFiles`) iliştirdiğiniz dosyalar kaydettiğiniz PDF'ye gömülür. Bir ekin kopyası yalnızca **Farklı kaydet** ile seçtiğiniz konuma yazılır.
* **Çevrimdışı dijital imza doğrulama:** Gömülü PAdES imzaları ve aynı klasördeki harici `.pdf.p7s` imza dosyaları tamamen bu bilgisayarda doğrulanır; sertifika iptal listesi (CRL/OCSP) için internete bağlanılmaz. İsteğinizle Windows'un yerel sertifika penceresi açılabilir.
* **İç bağlantı canlı önizleme:** Yalnızca aynı PDF içindeki dahili bağlantıların (`/GoTo`, `/Dest`) hedef sayfası yerel olarak önizlenir; web bağlantılarında önizleme veya ağ isteği asla yapılmaz. Bu özellik *Ayarlar → Okuma* altından kapatılabilir.
* **Masaüstüne sayfa çekme:** Sol panelden bir veya daha fazla sayfayı FolioPeek dışındaki bir uygulamaya veya klasöre sürüklediğinizde yalnızca hedef uygulama dosyayı istediğinde Windows geçici klasöründe (`%TEMP%\FolioPeek-DragOut`) geçici bir PDF oluşturulur ve uygulama kapanırken (veya en geç 1 saat sonra sonraki açılışta) temizlenir.
* **Belge özellikleri:** Başlık, yazar gibi bilgiler belgenin kendisinden okunur. Pro ile düzenlediğiniz ya da temizlediğiniz bilgiler yalnızca sizin kaydettiğiniz yeni dosyaya yazılır.
* **Pano:** "Kopyala" dediğinizde seçili metin ya da alan yalnızca Windows panosuna yazılır.
* **Yazı tanıma** bilgisayarınızda, Windows'ta yüklü dil paketleriyle çalışır. Görsellerden PDF oluştururken yazı tanımayı açtığınızda veya taranmış bir PDF'yi aranabilir yaptığınızda, tanınan yazı seçtiğiniz çıktı dosyasına görünmez bir metin katmanı olarak eklenir. Yüklü dilleri FolioPeek ayarlarından kontrol edebilir ve eksik dilleri Windows ayarlarından ekleyebilirsiniz.
* **Seçili alanda tanınan metin** uygulamadaki sonuç penceresinde gösterilir. Metni Windows panosuna kopyalayabilir veya bu bilgisayardaki Notlarım'a kaydedebilirsiniz.
* **Sesli okuma** sayfa metnini veya seçtiğiniz metni Windows'ta yüklü seslerle bu bilgisayarda işler. Metin ve üretilen ses oynatma için bellekte tutulur.
* **PDF sıkıştırma ve hedef MB bölme** sonucu boyut karşılaştırması için bellekte hazırlanır. **Kopyayı kaydet…** veya hedef MB'ye göre bölme seçildiğinde çıktı yalnızca seçtiğiniz konuma yeni dosya(lar) olarak yazılır; bölme sırasında kullanılan geçici sıkıştırma dosyası işlem sonunda silinir.
* **Birleştirme tuvali projeleri (`.folioboard`):** Kaydettiğiniz `.folioboard` proje dosyaları yalnızca seçtiğiniz konuma yazılır; kaynak PDF yollarını, deste düzenini ve döndürmeleri içerir, belge parolalarını asla kaydetmez.
* **PDF içinde ve klasörde arama.** `Ctrl + F` (açık PDF'ler) ve `Ctrl + Shift + F` (seçili klasör ve alt klasörlerdeki PDF metin ve yorumları) tamamen bu bilgisayarda, salt okunur ve çevrimdışı çalışır; arama metinleri ve sonuçlar yalnızca oturum boyunca bellekte tutulur.
* **Web'de ara:** Seçili metne sağ tıklayıp *Bing / Google / DuckDuckGo ile ara*'yı seçtiğinizde, seçili metnin başı (en fazla 200 karakter) arama adresine yazılıp varsayılan tarayıcınızda açılır. Aramayı tarayıcınız ve seçtiğiniz arama motoru yapar, yalnızca siz tıkladığınızda; FolioPeek'in kendisi yine internete bağlanmaz.
* **Notlarım:** "Notlarıma kaydet" ile kaydettiğiniz alıntılar, dosya yolu, sayfa numarası ve yorumlarınız yalnızca bu bilgisayarda tutulur. Dışa aktardığınızda yalnızca sizin seçtiğiniz dosyaya yazılır.

### Bilgisayarınızda tutulanlar

Hepsi `%LOCALAPPDATA%\FolioPeek` klasöründe, yalnızca bu bilgisayardadır:

* **settings.json — ayarlar.** Dil, tema ve vurgu rengi, okuma modu, yakınlaştırma, iç bağlantı önizleme tercihi, not renkleri ve not yazarı adı, arama motoru tercihi, kalem rengi, kalınlığı ve ucu ile silgi modu ve boyutu bu dosyada tutulur. Sesli okuma için seçtiğiniz Windows sesi, okuma hızı ve ses yüksekliği de burada saklanır. Son açılan belgelerin yolları, açılma zamanları ve uygulama kapanırken açık olan sekmelerin dosya yolları da burada saklanır. Sekmeleri yeniden açmayı ve kaldığınız sayfanın hatırlanmasını Ayarlar'dan yönetebilirsiniz. Mağaza değerlendirmesinin bir kez sorulabilmesi için başarılı işlem sayısını ve sorulup sorulmadığını tutan bir sayaç vardır.
* **license.dat — Pro lisans önbelleği:** Pro eklentisini satın aldıysanız, uygulamanın çevrimdışı da Pro olarak açılabilmesi için lisans durumu Windows Veri Koruma API'si (DPAPI) ile şifrelenerek saklanır.
* **signatures.dat — isteğe bağlı kayıtlı imzalar (varsayılan olarak yoktur):** Yalnızca imza penceresinde *"Bu bilgisayarda sakla (şifreli)"* seçeneğini işaretlerseniz oluşturulur; kayıtlı imza ve paraflarınız yalnızca mevcut Windows kullanıcınız için DPAPI ile şifrelenerek saklanır. İmza penceresinden veya *Ayarlar → Notlar* bölümünden tek tıkla sildiğinizde dosya kaldırılır.
* **notebook.json — Notlarım:** kaydettiğiniz alıntılar, yorumlarınız, alıntının geldiği dosyanın yolu ve sayfası. Notlarım penceresinden tek tek silebilirsiniz.
* **error.log — hata günlüğü** beklenmeyen hataların teknik ayrıntılarını tutar ve belge içeriğini kaydetmez. Günlüğü *Ayarlar → Genel* bölümünden açabilirsiniz.

Son açılanlar listesini Ayarlar'dan temizleyebilirsiniz. Microsoft Store sürümünde bu klasör uygulamaya özeldir ve uygulamayı kaldırdığınızda Windows tarafından silinir.

### Uygulama içi satın alma

Tek seferlik **Pro** eklentisinin satın alınması tamamen Microsoft Store üzerinden yapılır. Ödeme ve kart bilgileriniz geliştiriciyle paylaşılmaz. FolioPeek, Windows'un Store bileşeninden yalnızca Pro eklentisinin fiyatını ve sizde etkin olup olmadığını sorar.

### Bağlantılar

Birkaç işi başarıyla bitirdikten sonra FolioPeek, Microsoft Store'un kendi değerlendirme penceresini bir kez gösterebilir; bu pencereyi ve gönderdiğiniz puanı Microsoft Store yönetir. Uygulama içindeki gizlilik politikası ve hata bildirimi bağlantıları varsayılan tarayıcınızda, Windows ayarları bağlantıları Windows Ayarları'nda açılır. Bir PDF'in içindeki web bağlantısına tıkladığınızda (ayarınıza göre önce sorularak) tarayıcınızda açılır. Bir PDF'deki e-posta bağlantısını açarsanız bağlantı Windows'un varsayılan e-posta uygulamasına iletilir. Dış sayfalar ve hizmetler kendi gizlilik politikalarına tabidir.

### Paylaşım

FolioPeek, geliştiriciye belge içeriği veya kişisel veri göndermez. Yukarıda açıklanan web araması, bağlantılar ve Mağaza işlemleri, ilgili uygulama veya hizmet üzerinden gerçekleşir.

### Çocuklar

FolioPeek, 13 yaş altındaki çocuklar dahil kimseden kişisel veri toplamaz.

### Değişiklikler ve iletişim

Bu politika, yeni bir yetki ya da veri işleme eklendiğinde güncellenir ve en üstteki tarih yenilenir. Sorularınız için [zeynelumitkorkmaz@gmail.com](mailto:zeynelumitkorkmaz@gmail.com?subject=FolioPeek) adresine e-posta gönderebilir ya da [GitHub Issues](https://github.com/umitkrkmz/FolioPeek/issues) sayfasını kullanabilirsiniz. Yardım ve sık sorulanlar: [SUPPORT.md](SUPPORT.md).

---

## English

### In short

* No account or sign-in required.
* No ads, tracking, analytics or telemetry.
* No developer servers exist.
* FolioPeek **never connects to the internet**; the app package declares no network capability (`internetClient`).

### Your documents

* The PDFs you open are processed only on your PC, with Windows' own PDF and text recognition components and the libraries inside the app. FolioPeek does not upload your documents.
* The open file is not changed unless you save. Files you save or export are written only where you choose. To prevent data loss, a temporary file is written first and replaces the target only after it has been checked.
* **Signature and optional signature vault:** By default, a signature you create is not stored on disk; it is kept in memory only while the app is open ("Use last signature") and cleared when you close the app. If you opt in by checking *"Save on this PC (encrypted)"* in the Sign dialog, your signatures are encrypted locally on this PC with the Windows Data Protection API (DPAPI) in `signatures.dat`. You can delete saved signatures anytime from the Sign dialog or under *Settings → Notes*. Once placed in a document and saved, a signature becomes part of that document.
* **Note author:** If you enter a name in Settings, it is written as the author of the notes and PDF comments you add and travels with the document you save. You can leave it empty.
* **Pen strokes** are written as editable annotations in the PDF when you save it.
* **PDF comments and proofreading suggestions** are stored in the PDF you save. These annotations travel with the document when you share it.
* **Document and page attachments:** Files you attach to pages or embed at document level (`/EmbeddedFiles`) are stored in the PDF you save. An extracted copy is written only to the location you choose with **Save as**.
* **Offline digital signature verification:** Embedded PAdES signatures and companion `.pdf.p7s` signature files in the same folder are verified strictly on this PC; FolioPeek never contacts the internet for CRL/OCSP checks. At your request, Windows' native certificate dialog can be opened locally.
* **Internal link live preview:** Only internal links within the same PDF (`/GoTo`, `/Dest`) are previewed locally; web links never trigger previews or network requests. You can turn this off under *Settings → Reading*.
* **Dragging pages out:** When you drag one or more page thumbnails outside FolioPeek to a folder or another app, a temporary PDF is created in Windows' temp folder (`%TEMP%\FolioPeek-DragOut`) only when the target app requests the file, and is cleaned up automatically when FolioPeek closes (or on next launch after 1 hour).
* **Document properties:** Information such as title and author is read from the document itself. Values you edit or clear with Pro are written only to the new file you save.
* **Clipboard:** When you copy, the selected text or area goes only to the Windows clipboard.
* **Text recognition** runs on your PC using the language packs installed in Windows. When you enable text recognition for image-to-PDF conversion or make a scanned PDF searchable, recognized text is added as an invisible text layer in the output file you choose. Check installed languages in FolioPeek and add missing languages in Windows Settings.
* **Text recognition in a selected area** displays the result in the app. You can copy the text to the Windows clipboard or save it to My notes on this PC.
* **Read aloud** processes page text or selected text on this PC with installed Windows voices. The text and generated speech are held in memory for playback.
* **PDF compression & target-MB splitting** prepares results in memory to compare file sizes. When you choose **Save a copy…** or split to a target MB limit, output is written only as new file(s) to the location you choose; any temporary compressed file used during splitting is deleted when finished.
* **Merge Board projects (`.folioboard`):** Project files are written only where you choose; they store source PDF paths, deck layout and rotations and never store document passwords.
* **Find in PDFs and Search in Folder.** `Ctrl + F` (open PDFs) and `Ctrl + Shift + F` (PDF text and comments across a chosen folder and its subfolders) run strictly locally, read-only and offline; queries and results are kept in memory only for the session.
* **Search the web:** When you right-click selected text and choose *Search Bing / Google / DuckDuckGo for…*, the start of the selection (at most 200 characters) is put into the search address and opened in your default browser. Your browser and the search engine you chose do the search, only when you click; FolioPeek itself still never goes online.
* **My notes:** Quotes you save with "Save to my notes", with the file path, page number and your comments, are kept only on this PC. When you export them, they are written only to the file you choose.

### Data stored on your PC

All of it lives in `%LOCALAPPDATA%\FolioPeek`, on this PC only:

* **settings.json — settings.** This file stores language, theme and accent colour, reading mode, zoom, internal link preview preference, note colours and author name, search engine preference, pen colour, thickness and tip, and eraser mode and size. It also stores the Windows voice, reading speed and volume you choose for read aloud. Recent document paths and opening times are saved here, along with the paths of the tabs open when you close the app. Settings lets you choose whether to reopen those tabs and whether to remember the last page you read. A small counter records finished jobs and whether you have already been asked to rate the app.
* **license.dat — Pro license cache:** If you bought the Pro add-on, its status is encrypted with the Windows Data Protection API (DPAPI) so the app can open as Pro offline too.
* **signatures.dat — optional saved signatures (absent by default):** Created only if you explicitly check *"Save on this PC (encrypted)"* in the Sign dialog. Saved signatures and initials are encrypted with Windows DPAPI for the current Windows user only. Clearing them in the Sign dialog or under *Settings → Notes* deletes the file.
* **notebook.json — My notes:** the quotes you saved, your comments, and the path and page of the file each quote came from. You can delete them one by one in the My notes window.
* **error.log — error log** stores technical details about unexpected errors. You can open the log under *Settings → General*. Document content is excluded from the log.

You can clear the recent documents list in Settings. In the Microsoft Store version this folder belongs to the app and Windows removes it when you uninstall FolioPeek.

### In-app purchase

The one-time **Pro** add-on is bought entirely through the Microsoft Store. Payment and card details are never shared with the developer. FolioPeek only asks Windows' Store component for the add-on's price and whether it is active for you.

### Links

After a few jobs finish successfully, FolioPeek may show the Microsoft Store's own rating window once; that window and any rating you send are handled by the Microsoft Store. The privacy policy and issue links in the app open in your default browser; links to Windows settings open in Windows Settings. A web link inside a PDF opens in your browser when you click it (after asking first, depending on your setting). When you open an email link from a PDF, Windows passes the link to your default email app. External pages and services are governed by their own policies.

### Sharing

FolioPeek sends no document content or personal data to the developer. Web searches, external links and Store actions described above use the relevant app or service.

### Children

FolioPeek does not collect personal information from anyone, including children under 13.

### Changes and contact

This policy is updated whenever a new capability or data handling is added, and the date at the top is renewed. For questions, e-mail [zeynelumitkorkmaz@gmail.com](mailto:zeynelumitkorkmaz@gmail.com?subject=FolioPeek) or use the [GitHub Issues](https://github.com/umitkrkmz/FolioPeek/issues) page. Help and common questions: [SUPPORT.md](SUPPORT.md).
