# CHANGELOG (sohbet sırasıyla; kullanıcı istekleri → yapılanlar)
1. **İlk sürüm**: 2D yandan uçuş, 5 preset, serbest uçuş (para yok), hücre tabanlı editör. Tek HTML artifact.
2. **Görsel/oynanış**: daha iyi preset çizimleri, gerçekçi çarpma (enkaz+duman), daha kolay kalkış, SFS tarzı cam butonlar.
3. **Liveri/yakıt/harita**: boya (2 renk), yakıt+ağırlık, kanat-gövde birleşme hatası düzeltildi, yoğunluk-irtifa, harita editörü, 3 pist, acil durumlar (yangın, kuş, yakıt sızıntısı, motor arızası, kanat hasarı, türbülans).
4. **Kontroller**: W/S gaz, A/D pitch, flap/spoiler/fren.
5. "Gerçekçi parametrik editör" yapıldı → **kullanıcı sildirdi**; blok editör geliştirildi.
6. **Mobil cockpit paneli** (SFS referans fotoğrafı), zoom (butonlar+pinch+tekerlek), geri çekilebilir iniş takımı, kapılar, parça kaybı (tüm uçak değil), uçak kamera ofseti (panelin üstü).
7. Resimli palet, **pervane + jet motor** (eski "roket" motor kaldırıldı), Beluga tarzı çift tekerlekli bogie, tekerlek dönüşü/süspansiyon/bogie eğimi, sonsuz yakıt butonu, "0 gazda yükselme" düzeltmesi (kaldırma azaltıldı).
8. Editör dikey/yatay düzen + zoom/pan.
9. **Wireframe** (3 pano) hazırlandı, kullanıcı onayladı; iniş takımı z-sırası düzeltildi.
10. **Büyük güncelleme**: sekmeli katalog + S/M/L varyantlar, 737/747/A380/Beluga gear, 4 kapı tipi (animasyonlu), 4 kokpit, metin etiketi, daha iyi stall, gear-arızası/kapı-açılması acil durumları, arazi uyarısı + sesli uyarı, pist mesafe çubuğu, AUTO-LAND, 5 pist, 747 + Beluga preset.
11. Kullanıcı "wireframe'ler farklıydı" dedi → editör üst çubuğu, canlı istatistik, CG çizgisi, seçili-parça kutusu (Play/renk/etiket), 3D view (CSS), HUD pist çubuğu + üst uyarı lambaları + büyük AUTO-LAND düzeni uygulandı. (Görsel doğrulama yapılmadı.)
12. **Devir hazırlığı sırasında**: smoke test yazıldı; iki hata bulundu/düzeltildi (yerde aşırı-hız gear kopması; pervane itkisi).
13. **Efekt güncellemesi** (yeni oturum): pist kutusu (`#rwb`) CSS çakışması düzeltildi (ekranı kaplıyordu; artık küçük, dokununca daralır); **Mouse pitch** modu (🖱 MOUSE düğmesi, burun imleci takip eder); parçacık sistemi (`P_`, `emitN`, `drawPt`): motor yangını (alev+duman), yakıt sızıntısı, motor arızası dumanı, büyük patlama (flaş, şok halkası, kıvılcım), gerçek kuş çarpması (kuş yaklaşır, tüyler), flap/spoiler çizimi (`GS.f`, `GS.s`), kuyruk çarpması + sürtünme kıvılcımı, iniş lastik dumanı. Playwright (headless Chromium) ile masaüstü ekran görüntüleri alındı; gerçek telefonda test edilmedi.
14. **Backlog düzeltmeleri**: dikey ekranda üst düğmeler/bilgi kutusu çakışması giderildi; auto-land yerde (kalkış koşusunda) artık frenlemiyor ve gazı kesmiyor (`sim.alAir`); Beluga 4 pervane + daha geniş kanat; kanat kaybı/hasarı burun-aşağı moment ekliyor (`wl`); sesler: siren, sesli uyarılar (konuşma: "Pull up", "Stall" vb.), patlama gürültüsü. Test: smoke.js'e auto-land yer ve kanat asimetrisi testleri eklendi. Gerçek telefonda test edilmedi.
15. **İniş takımı yenilendi**: gerçekçi oleo amortisör (dış silindir + krom piston), makas bağlantısı, yan destek (drag brace), lastik/jant/porsiyon çizimi, çok akslı bogie; gövde altına/kanada geri çekilir (kuyruk/burun tarafı komşu parçalara göre seçilir, `GS.bay`/`GS.d`), kapak (bay door) geçişte açılır. **G** tuşu tüm iniş takımını açar/kapatır (L de çalışır); flap azaltma **V** oldu. Uçuşta iniş takımına/kapıya **dokununca** açılır/kapanır; editörde Select ile gear/kapıya dokununca animasyon oynar. Gerçek telefonda test edilmedi.
16. **Yeni gövde/kokpit sanatı**: gövde gradyanlı, pencere sırası, cheat-line, panel çizgileri, burun radomu; 4 kokpit (airliner şeritli ön cam, savaş kubbesi, pervane kabini, jumbo üst kat) gövdeye oturur. **Aero sekmesi**: Winglet (indüklenmiş sürtünmeyi azaltır), Stabiliser (kuyruk kuvveti + denge), Canard (ek kaldırma, denge azalır), Fairing (sürtünme azaltır). **Boyutlar (S/M/L) çalışıyor**: kanat/motor/tank/kuyruk/aero parçaları görsel olarak ölçeklenir; editörde seçili parçanın boyutu S/M/L ile değiştirilebilir. İniş takımı eğimi (rake): burun takımı öne, ana takım geriye yatık; havada bogie burun-yukarı eğilir, yerde düzleşir. Presetler uygun kokpitleri ve (Airliner/747) stabiliser kullanıyor. Gerçek telefonda test edilmedi.
17. **Büyük güncelleme (v1.0.6)**: Aero sekmesi silindi (eski kayıtlı uçaklardaki bilinmeyen parçalar temizlenir). **Kanat/motor/kuyruk gövdenin üstüne yerleştirilebilir** (katman sistemi `LAY`; aynı katmandaki parça değişir, farklı katman üst üste biner; Select aynı hücredeki parçalar arasında döner). Yeni motorlar: Radial, Turboprop, Turbofan, Afterburner (+ Prop, Jet); kanadın altındaki motorlara pylon çizilir. Gövde 4 çeşit: düz, pencereli, aerodinamik, aerodinamik+pencereli (aero gövde sürtünmeyi biraz azaltır). Kokpitler yeniden çizildi (cam, çerçeve, pilot; gövdenin üstündeyse kubbe). **Fizik**: kontrol yüzeyi etkisi hava akışıyla orantılı (durgun uçak pitch yapmaz; pervane akışı hesaba katılır), motor spool gecikmesi, pervane verimi hızla düşer, motor konumu denge açısını kaydırır, yüksek hızda dalga sürüklemesi, flap stall açısını artırır, sürtünme gerçekçi (µ·g), kuyruk açısı sınırı (`tailMax`). **Acil durumlar**: motor yangını / motor arızası / iniş takımı arızası için **hangisi olacağını dokunarak seçersiniz** (sarı halkalar); yangın sadece o motoru yakar, sıkışan takım tek başına kalır. **Sonuç ekranı** (iniş/kaza/zorunlu iniş): yıldız puanı, dokunuş hızı/sink rate/pitch/G, sekme, rollout, pist, hasar, max irtifa/hız/G, süre, mesafe, yakıt — para yok. Gerçek telefonda test edilmedi.
18. **v1.0.7**: yeni sade iniş takımı varyantı **Simple** (`gear` v=4: tek amortisörlü bacak + tek tekerlek, yukarı/aşağı döner); eğim sistemi eskisi gibi sabit geriye yatık (`rk=-.2`), burun/ana takım ayrımı ve havada bogie eğilmesi kaldırıldı (titreme yapıyordu). Gerçek telefonda test edilmedi.
19. **v1.0.8**: motorlar kanadın ARKASINDA çizilir (PR 1.5 < kanat 2); kokpitler sade çizgi film stiliyle yeniden çizildi (4 çeşit, gövdenin ucunda ve üstünde); iniş takımı bacakları düz (eğim yok). **AUTO-LAND yeniden yazıldı** (`autoEl`): arazi farkında pist seçimi (yakıt menzili + tepe/uçurum kontrolü), flap 2 ile sabit yaklaşma hızı, süzülme çizgisini oransal takip, hız için gaz PI, flare (sink ≈ 1–2 m/s), spoiler/fren yalnızca yerdeyken, stall koruması (AoA), motorsuz süzülmede hızı eğimle tutar, yerdeyken basınca "AUTO-LAND WORKS IN THE AIR" der. smoke.js'e auto-land yumuşak iniş testi eklendi. Gerçek telefonda test edilmedi.
20. **v1.0.9**: sonuç ekranı otomatik açılmaz; iniş/kaza/zorunlu iniş sonrası **"Show stats"** düğmesi çıkar (`statsBtn`, `offerResults`), basınca kart açılır (Close ile kapanıp düğme geri gelir). Yeni satırlar: **Chance of survival** (sink/impact + hasara göre), **Parts broken** ve **Engines broken** (kazada hepsi; iniş hasarında kopan + yanan/arızalı/sıkışan parçalar) – eski "0" hatası düzeltildi. Yeni **Airliner** sekmesi: Airliner nose, Tail cone (yukarı kalkık), Upper deck (747 kamburu, bitişik hücrelerle sürekli), Winglet, Tail plane, Belly fairing; Airliner ve 747 presetleri bunları kullanır. **Kokpitler tamamen yeniden çizildi** (koyu cam, beyaz sütunlar, parıltı; 4 çeşit, burunda ve üstte). Gerçek telefonda test edilmedi.
21. **v1.0.10**: iniş takımları: **737** (eski Simple), **747**, **A380** (Beluga ve eski 737 silindi; eski kayıtlı uçaklar otomatik taşınır: v0→737, v3→A380). 747/A380 bogileri havada burun-yukarı eğilir, yere yaklaşırken (4 m altı) düzelir → yumuşak iniş. **Airliner sekmesi ve parçaları silindi**; Airliner/747 presetleri eski haline döndü. **Harita editörü yeniden yazıldı**: tam ekran, büyük tuval, zoom/kaydırma, ızgara + irtifa/km etiketleri; araçlar: Raise/Lower/Smooth/Flatten/Rough/Hill/Valley/Pan; fırça boyutu+gücü; pist ekle/taşı/uzunluk sürükle/sil, seçili pist paneli (isim, uzunluk, yükseklik, "Start here"); arazi şablonları (Flat/Hills/Mountains/Canyon/Island); Undo/Redo; Test fly; Back (kaydetmeden çık) / Save. Gerçek telefonda test edilmedi.
22. **v1.0.11**: **iniş takımı yerleştirme hatası**: takım artık uçağın altına bağlanmak zorunda (en fazla 2 hücre boşluk); daha aşağıya tıklanırsa uçağın hemen altına oturur, altında parça yoksa "Landing gear must be placed under the plane" uyarısı çıkar; eski kayıtlı uçaklardaki uçuşan takımlar otomatik yukarı alınır (`fixGearY`); bacak artık uzayıp uçağa "ışınlanmaz" (silme alanı = çizim yeri). **Kokpit** altında parça olsa da olmasa da aynı burun şeklini çizer (koyu geniş cam). Yeni gövde parçaları: **Passenger nose →** (sağa bakan yolcu aero burun) ve **← Passenger tail** (sola bakan), pencereli. Gerçek telefonda test edilmedi.
23. **v1.0.12**: yeni kanat çeşitleri (Wings sekmesi): **Fighter wing** (delta/ok kanat: az alan, yüksek stall açısı), **Long wing** (uzun/ince: 1.5× alan, düşük indüklenmiş sürtünme, daha ağır), **Short wing** (kısa/küt: 0.6× alan, az sürtünme). S/M/L boyutları hepsinde çalışır; flap/spoiler animasyonu hepsinde var; kanat hasarı/kaybı mantığı (`isWing`) hepsini kapsar. Gerçek telefonda test edilmedi.
24. **v1.0.13**: kanatlar yan yana yerleştirilince **birleşik tek kanat** gibi çizilir (aynı eğim, 0.02 bindirme, uç parlaması sadece öndeki/arkadaki uçta; `GS.wf/GS.wb`). **Fighter wing** düzeltildi: ters duran üçgen yerine güçlü geriye süpürülmüş ok kanat. Gerçek telefonda test edilmedi.
25. **v1.0.14 (hata düzeltmesi)**: v1.0.12'de kanat çizimini değiştirirken Turbofan / Turboprop / Afterburner / Radial motorların çizim kodu yanlışlıkla silinmişti → görünmez oluyorlardı; geri eklendi. Motor aynı hücrede kanatla çakışıyorsa (veya uzun kanadın altındaysa) artık kanadın önünde çizilir. smoke.js'e **"her parça tipi bir şey çiziyor"** testi eklendi (bu hatayı yakalar). Gerçek telefonda test edilmedi.
26. **v1.0.15**: kopan/düşen parçalar (enkaz) artık **kendi varyantını/boyutunu korur** (`deb.v`, `deb.txt`); önceden varyant kaybolup büyük iniş takımı (747/A380) düşerken küçük 737 takımına dönüşüyordu. Enkaz çizilirken geri çekilme/eğim durumu sıfırlanır. Gerçek telefonda test edilmedi.
27. **v1.0.16**: kısayollar: **T = spoiler** (Q kaldırıldı), **C = fare modu** aç/kapa, hava başlangıcı **Y** oldu (T yerine). Kısayol listesi: menüde kapalı gelen "⌨ Keyboard shortcuts" bölümü; uçuşta **H** ile açılıp kapanan küçük yarı saydam liste (dokunmatik cihazlarda gizli). Gerçek telefonda test edilmedi.
28. **v1.0.17**: menüdeki kısayol listesinde tuş ve açıklama yan yana (araya "–"); **hayatta kalma şansı** `survChance()` fonksiyonuna taşındı (sink hızı, G, hasar, yangın) ve sonuç kartında dayanağı küçük yazıyla gösteriliyor ("based on sink rate … · impact … G · damage …%"), smoke testlidir; **yerde burun havada kalma hatası**: pilot çekmiyorsa ana tekerlekler üzerinde burun kendiliğinden iner (düşük hızda 0'a, yüksek hızda kalkış açısına). Gerçek telefonda test edilmedi.
29. **v1.0.18**: yerde burun düşerken uçak artık **ana tekerlekler etrafında döner** (`snapWheels`): önceki sürümde burnu indirince tekerlekler yerden kalkıp tekrar iniyor, her iniş sekiyordu (smoke testi eski sürümde hop=1, yenide 0). **Frenler**: temas bir kare kopsa bile çalışır (`sim.gl`), güç yumuşak ve gerçekçi: 9 + 0.12·v m/s² (anlık durma yok). Havada yavaşken burun hafif kendiliğinden düşer (ağırlık momenti). Test: "kalkık burunla iniş: sıçrama yok, fren durduruyor". Gerçek telefonda test edilmedi.
30. **v1.0.19**: havada yavaşken burnun kendiliğinden düşmesi **silindi**. Burun düşmesi sadece **yerde yavaş/duruyorken** (hız < 8 m/s, pilot çekmiyorsa) kalır; daha hızlı yuvarlanırken ve havada eski davranış. Gerçek telefonda test edilmedi.
31. **v1.0.21** (v1.0.20 numarası atlandı; geri alınan iOS düzeltmesiyle karışmasın): motor kanatla aynı hücredeyse veya uzun kanadın altındaysa artık kanadın **önünde** çizilmez; kanadın arkasında kalır ve pilonla aşağı sarkarak görünür kalır (`GS.eoff`). Gerçek telefonda test edilmedi.
32. **v1.0.22 – yumuşak iniş ve iniş takımı dayanıklılığı** (geçmiş istekler: "butter landing", "burun yukarıda kalıyor, yerçekimi çekmiyor", "sekiyor", "fren tutmuyor", "iniş takımı saçma yerde kopmasın"):
   - **Kök neden 1**: yerdeki "otomatik burun kaldırma" (`v>16` iken pitch'i .07-.13'e iter) inişte de çalışıyordu → burun yukarıda kalıyor, kaldırma artıp sekmeye yol açıyordu. Artık sadece kalkış gücü varken (`ep>.35`) çalışır.
   - **Burun inişi**: yerdeyken pilot çekmiyorsa burun her hızda yerçekimiyle yumuşakça iner (`dt*2.5+dt*.1`), ani `th=0` kırılması yok.
   - **Süspansiyon**: temas anında dikey hız sönümlü yayla (`sus`, k=45, c=13.5) emilir; gövde ~10–25 cm çöker, iniş takımı aynı miktarda sıkışır, tekerlek yerde kalır. Düşük güçte yerde kaldırma %40'a düşer (süzülme/sekme yok).
   - **İniş takımı kopma kuralları**: havada takım açıkken **100 m/s (360 km/h) üstünde 1.5 sn** sürekli kalınırsa kopar (eskiden 55 m/s = 198 km/h anında → kalkışta kopuyordu); sert inişte sabit tekerlek 13 m/s, takım 16 m/s üstünde (çarpma sınırı 17). Makul inişlerde (≤5 m/s) parça kopmaz.
   - **Testler (smoke.js)**: 24 senaryo (4 uçak × 3 hız/batış × 2 burun açısı) sekmesiz, burun 3 sn içinde iniyor, süspansiyon sınırlı, makul inişte parça kopmuyor; takım 250 km/h'te kopmaz, 470 km/h'te kopar, 9 m/s inişte kopmaz. Gerçek telefonda test edilmedi.
33. **v1.0.23** – su, tahliye, atlama, yumuşak arazi, otomatik trim:
   - **Menü**: pist adlarının yanındaki metre bilgisi kaldırıldı; "Made for PC, and it works on mobile too." yazısı eklendi. **Klavye kısayolları** oyun sırasında da (PC'de) küçük listede görünür, `H` ile gizlenir; yeni tuşlar K / N / J.
   - **Su**: harita yüksekliği −100 m'ye kadar inebilir (`rawH`, `isWater`; `gh` = max(0, rawH)). Varsayılan haritada Hilltop–Coast arasında körfez var. Suya inişte uçak yüzer, hızla yavaşlar (spray + halka efekti), sert iniş (>8 m/s) veya >45 m/s çarpar; yaklaşık 110 sn yüzer (hasar ve açık kapılar süreyi kısaltır) sonra batar ("THE PLANE SANK"). Harita editörü: su gösterimi, −100 m'ye kadar kazma, "Lake" şablonu, Island çevresi deniz.
   - **Kapılar ayrı ayrı**: uçuşta bir kapıya dokunmak sadece o kapıyı açar; DOOR düğmesi/`O` hepsini. Açık + durmuş uçakta (yerde/suda) **tahliye kayağı** şişer, yolcular kayar. **EVACUATE** (🚨/`K`) tüm kapıları açıp kayakları çıkarır. **BOATS** (🛶/`N`) sudayken can botları indirir (botsuz suya tahliyede %40 kayıp). Yolcu sayısı gövde hücresi × 3; yangın veya batma tehlikesinde 90 sn sayacı; sonuç ekranında "Passengers safe".
   - **Fırlatma (eject)**: 🪂/`J` onay kartı ister ("Eject now?"); pilot koltukla fırlar, paraşüt açılır, uçak pilotsuz devam eder; çok alçakta paraşüt açılmaz. Sonuç: "EJECTED!".
   - **Otomatik trim**: eller bırakılınca uçak uçuş yolu açısını tutar ve yavaşça yatay uçuşa döner; kendi kendine yukarı tırmanma/loop kalktı (eski `kth` itki-trim kayması kaldırıldı). Testlerde `window.NOTRIM` kancası var.
   - **Yumuşak arazi**: yükseklik Catmull-Rom ile enterpole edilir (kırık eğim yok); tepe yamacında dikey sarsıntı 2387 → ~500 m/s². Gerçek telefonda test edilmedi.
34. **v1.0.24 – "uçak aşağı gidiyor" düzeltmesi** (v1.0.23 otomatik trim'i çok sert düzeltiyordu): önceki sürümde bırakınca yol açısı 3 sn içinde 0'a çekiliyor, hız koruması tek yönlüydü (sadece burun indiriyordu) → düşük gazda dalış, hafif inişte de 1 m/s sürekli sink vardı. Şimdi: bırakılan yol açısı **tutulur** (±2° içindeyse tam düz uçuşa oturtulur), tırmanış ~15 sn'de yumuşakça düzleşir, hız koruması **iki yönlü** (yavaşsa burun iner, hız yeterliyse hedefe döner), PI trim güçlendirildi (tam gazda dikey hız 0.0). Düşük gazda tam rölantide süzülme eskiden −39 m/s dalıştı, şimdi ≈ −10 m/s. Test: "eller bırakılınca" üçlü senaryo. Gerçek telefonda test edilmedi.
35. **v1.0.25 – burun açısı (pitch) tutma + tahliye düzeltmesi**: eller bırakılınca uçak artık **verdiğin burun açısını** tutar (uçuş yolunu değil); sadece stall/düşük hız koruması burnu indirir. Tahliye: herkes çıkınca kayaktaki yolcu animasyonu durur. Smoke testi güncellendi (pitch ±band). Gerçek telefonda test edilmedi.
36. **v1.0.26 – tahliye sayacı kaldırıldı + düz gövde yük uçağı**: 90 sn tahliye sayacı ve "zamanında çıkamayan ölür" kuralı silindi (sadece "EVACUATE!" uyarısı kalır). Normal ("Plain") gövde artık yolcusuz kargo gövdesi; yolcu sadece pencereli gövdelerden (Windows, Aero+windows, Passenger nose/tail) sayılır. Cargo Hauler hazır uçağı düz gövdeli → yolcu yok; yolcu yoksa sonuç ekranında yolcu satırı gizlenir. Gerçek telefonda test edilmedi.
37. **v1.0.27 – pitch her açıda (360°) kalır**: otomatik tutma artık ±45° ile sınırlı değil; dik, ters, takla açıları dahil bırakılan açı tutulur. Hız/stall koruması sadece yataya yakın açılarda (±63°) çalışır. Smoke testi eklendi (−69°…180°). Gerçek telefonda test edilmedi.
38. **v1.0.28 – iniş takımı sıkışma görseli**: gövde süspansiyonla aşağı inerken amortisör görseli sadece yarım sıkışmaya kadar kısalıyordu; artık tam sıkışmada da (sert inişler, >12 m/s) tekerlek yere gömülmez. Normal inişlerde (24 senaryo, 6 uçak) fiziksel gömülme 0, çıplak gözle görülen fark ≤0.1 m ölçüldü; kullanıcının gördüğü durum net yeniden üretilemedi. Gerçek telefonda test edilmedi.
39. **v1.0.29 – "EVACUATE!" yazıları kaldırıldı**: aktif acil durumda ekrandaki "EVACUATE!" mesajı ve "DANGER! GET EVERYONE OUT" bildirimi silindi. 🚨 düğmesi/`K` tuşu aynen çalışır. Gerçek telefonda test edilmedi.
40. **v1.0.30 – tepede pitch, uzun harita, slayt sayımı, ses duvarı, kanat mesajı**:
   - **Tepeye inişte pitch**: yerdeyken burun artık düz (0°) değil arazi eğimini izler (eğimli pistte/tepede pitch sıfırlanmıyor).
   - **Daha uzun harita**: 6 km → 12 km; 4 yeni pist (Ridge, Lake, Sea, Far Airport) ve ikinci bir göl. Eski kayıtlı haritalar silinmez, sağa doğru genişletilir. Otomatik iniş sadece en yakın 4 pisti dikkate alır.
   - **Slayt**: her kayan nokta = 1 yolcu; nokta slaydın sonuna ulaşınca +1 kurtulan sayılır (sayı artık zamana göre değil noktaya göre).
   - **Ses duvarı 615 knot (316 m/s)**: yaklaşırken sürükleme artar + buhar halkaları, geçince "SOUND BARRIER BROKEN! BOOM!", şok halkaları ve sarsıntı. NOT: şu anki uçaklar bu hıza normalde ulaşamıyor (dalışta ~130–250 m/s); efekt zorla verilen hızla test edildi.
   - **Kanat hasarı**: "WING DAMAGE" yazısı artık sürekli değil, sadece kanat parçası koptuğu anda kısa görünür.
   Gerçek telefonda test edilmedi.
41. **v1.0.31 – afterburner, harita kaydı, iPhone, tekneler, yerdeki yolcular**:
   - **Afterburner güçlendi**: tam gazda (%80+) afterburner itki ×7 olur, afterburner'lı uçak daha az sürükleme yapar. Yeni hazır uçak **Strike Fighter**. 10 km yükseklikte dalışta 615 knot (ses duvarı) geçilebiliyor; alçakta ~300 m/s'de duvara takılır (gerçekçi: ince havada daha kolay).
   - **Harita kaydı**: Map Editor panelinde "My maps": isim yaz → Save as; Load / Delete. Liste `ss2d_maps` anahtarında. Normal "Save" aktif haritayı yine `ss2d_map2`'ye kaydeder.
   - **iPhone**: pitch ▲/▼ ve diğer HUD düğmeleri artık seçilmiyor / kopyala menüsü açmıyor (`-webkit-user-select`, `-webkit-touch-callout`); tuvalde çift dokunuş yakınlaştırması engellendi (sadece tuval/HUD; viewport değişmedi). Gerçek iPhone'da test edilmedi.
   - **Tekneler**: tekneler kurtarılan yolcu sayısına göre dolar (kişi sayısı kadar küçük insan çizilir, tekne biraz batar).
   - **Yerdeki yolcular**: karada tahliyede kayaktan inen her yolcu yere iner, yürür ve durur (en fazla 140 kişi çizilir).
42. **v1.0.32 – kamera, ses duvarı görseli, savaş kanadı, editör boyutu, hazır uçak yenilemesi**:
   - **Kamera**: hızlı çıkışta/dalışta uçak ekrandan çıkmıyor (kamera gecikmesi uçağa en çok ~%20 ekran uzaklıkta sınırlandı).
   - **Ses duvarı görseli**: 615 knota yaklaşırken uçağın etrafında beyaz yoğuşma bulutu + halkalar belirir, geçince şok konisi gösterilir ve her şey sönüp kaybolur.
   - **Savaş uçağı kanadı**: kanat kopma limiti (G) wingjet oranına göre 5.5 → 12.5'e kadar çıkar.
   - **Editör hatası**: boyutlu kategoriye (Wings/Engines/Fuel/Tail) geçince "M" seçili görünüp "S" koyuyordu; artık geçişte seçili boyut ile gerçek boyut eşleşiyor.
   - **Hazır uçaklar yenilendi**: kanatlar gövdeyle aynı satırda ve gövde kesilmeden (gizli, kütlesiz gövde hücresi `nm`) alta oturuyor; motorlar kanat altında direkle asılı. Airliner (2 turbofan, alçak kanat), 747 (4 turbofan), Beluga artık yolcusuz kargo (düz gövde, yüksek kanat, burun kargo kapısı + alt kokpit), Cargo Hauler (yüksek kanat, 4 turboprop, arka rampa). Pylon kısaldı (kanadın üstünden taşmıyor).
   Gerçek telefonda test edilmedi.
43. **v1.0.33 – çok yüksek hızda kontroller**: pitch kontrol gücü hıza göre (v²) sınırsız büyüyordu; 330 m/s'de savaş uçağı saniyede 80 rad dönüp takla atıyordu. Şimdi dinamik basınç ~95 m/s üstünde çok az artar, sönümleme hızla artar, elevatör etkisi 150 m/s üstünde azalır. Sonuç: 90/200/330 m/s'de pitch dokunuşu benzer tepki verir, dönme yok, bırakınca açı tutulur. Smoke testi eklendi (3 uçak × 2 hız). Gerçek telefonda test edilmedi.
    (v1.0.33 testi: bazen rastgele kanat kopması testi bozuyordu; dokunuş 0.5 sn → 0.17 sn yapıldı, 60 denemede hata yok.)
44. **v1.0.34 – pitch artık basit "hız komutu"; otomatik düzeltmeler silindi; burun tekeri kırılır**:
   - **Pitch**: tuşa basılı tutunca burun sabit hızla döner (0.85 rad/s ≈ 49°/s), bırakınca olduğu açıda durur. Eskiden kısa bir dokunuş 2.5–5 rad/s ile 60–70° döndürüyordu. Tüm uçaklarda (küçük Airmini2, savaş uçakları, yolcu uçakları) aynı his; yüksek hızda (>110 m/s) azalır, düşük hızda (v² < 900) kademeli azalır, kuyruğu olmayan uçakta %40.
   - **Silindi**: bırakınca otomatik açı tutma/trim, otomatik stall koruması ("burnu indir"), stall'da otomatik burun düşürme, aerodinamik kendiliğinden düzelme (manuel uçuşta). Stall artık pilotun sorunu. Otomatik iniş, pilotsuz (eject) uçak ve hasar etkisi eski fizikle/etkiyle devam eder.
   - **Burun tekeri**: burun aşağı (> ~3.5°) ve hızlı inişte öndeki tekerlek/iniş takımı tüm yükü alır ve kırılır ("NOSE GEAR BROKE!").
   - Testler güncellendi (pitch hızı/yüksek hız, burun tekeri, normal iniş sağlam).
45. **v1.0.35 – kokpitten fırlatma + harita editörü tam harita**: pilot artık uçağın ortasından değil kokpitin (yoksa en öndeki parçanın) bulunduğu yerden, uçağın eğimine göre fırlar. Harita editörü yakınlaştırma ölçeği 6 km'ye göre sabitti; 12 km'lik haritanın tamamı artık başlangıçta görünüyor (zoom 1 = tüm harita). Gerçek telefonda test edilmedi.
46. **v1.0.37 – gerçekçi kaza değişiklikleri geri alındı** (kullanıcı isteği): v1.0.36'daki parça kırılması (kama şekilli kırıklar, yarım kırılan kanat/kuyruk/gövde) ve gecikmeli patlamalar/ateş silindi; kaza yine v1.0.35'teki gibi (tam hücre parçalar + tek patlama). Kod v1.0.35 ile aynı, sadece sürüm numarası yeni.
47. **v1.0.38 – burun önde çarpma**: burun aşağı yere çarpınca artık kırılıyor: (1) burun aşağı (>~17°) ve ≥7 m/s dikey, ≥15 m/s hızla çarpma = kaza ("Nosed into the ground"); (2) daha yumuşak burun-önde sürtünmede en öndeki parçalar sırayla ezilip kopar ve uçak yavaşlar. Eskiden sadece iniş takımı kopuyor, burun sağlam kalıyordu. Test eklendi. Gerçek telefonda test edilmedi.
48. **v1.0.39 – parça başına renk**: editörde Tools → Paint ile her parça ayrı boyanır (gövde/şerit rengi, sadece biri ya da ikisi). "Aynı türdeki tüm parçalar", "bu parçayı sıfırla", "hepsini sıfırla" düğmeleri var. Renk `q.c=[gövde,şerit]` olarak parçada saklanır (kayıt, uçuş ve kopan parçalarda geçerli). Boyanmayan parçalar uçağın normal renklerini kullanır.
49. **v1.0.40 – uygulama ikonu**: kırmızı uçak + mavi gökyüzü ikonu (SVG favicon + iOS/Android ana ekran PNG, tek dosyada data URI). Oyun kodu değişmedi.
50. **v1.0.41 – Noel paketi**: (1) Noel kaplaması: 7 gün x 3 görev (18–24 Aralık 2026, Çekya saati), 21 görevin hepsi bitince "Claim the wrap" ile kalıcı açılır; en geç 25.12.2026 00:00 Çekya saati. Görevler uçuşta sayılır (süre, irtifa, mesafe, iniş vb.); kaçan görevler bitişe kadar açık. Kaplama: kırmızı gövde, şeker çizgisi, ışıklar, kar, Noel Baba şapkası. (2) Menüde ⚙ Settings: Noel kaplaması aç/kapa, Noel menü görünümü, yağan kar. (3) Noel menü görünümü + hafif kar. (4) Yeni yeşil Noel uygulama ikonu. Yeni anahtarlar: ss2d_xmas, ss2d_xq, ss2d_seen, ss2d_festive. Not: görev sistemi kullanıcı isteğiyle eklendi; menü yazısı "No coins." oldu.
51. **v1.0.42 – Noel görevleri zorlaştırıldı**: günlük 3 görev toplamda yaklaşık 10–30 dk sürecek (gün 1 ≈10 dk … gün 7 ≈30 dk): daha uzun uçuş süresi/mesafe, daha yüksek irtifa, çoklu iniş, 5 loop vb.; "3 farklı uçak" için 1 dk/uçak. Süreler dk:sn gösterilir, "TODAY · about N min" etiketi eklendi. Depolama anahtarları ss2d_xmas2 / ss2d_xq2 (eski test ilerlemesi sıfırlanır).
52. **v1.0.43 – Switch (taraf değiştirme)**: uçuşta üst sıradaki ⟲ SWITCH düğmesi veya U tuşu: uçak 3B görünüme geçip 180° dönerek diğer tarafa bakar (~1.3 sn), dünya da aynalanır; kontroller aynı kalır. Dönüş sırasında alev/iniş takımı animasyonu çizilmez. Yeniden başlatınca (R) sağa bakar.
53. **v1.0.44 – 747 kamburu (2 kat)**: 747 Jumbo artık üst katlı: gövdenin önünde pencereli bir kambur (7 hücre), kendi kapısı ve önünde Jumbo kokpiti var; alt burun yuvarlak yolcu burnu. Üst kat yolcuları da sayılır (pax 102) ve üst kapıdan kayakla tahliye olur.

54. v1.0.45 — Harder Christmas quests + 4 quest planes (Candy Cane Glider day 3, Reindeer Hauler day 4, Santa's Jet day 5, Star Express day 7). Some quests only count in that plane. Quests reset (new keys ss2d_xmas3 / ss2d_xq3).

55. v1.0.46 — The 4 quest planes now have their own special looks: Candy Cane Glider (candy cane over the cockpit, striped wings), Reindeer Hauler (antlers, glowing red nose, bell belt), Santa's Jet (Santa hat and beard cockpit, gold belt), Star Express (glowing golden star on the cockpit, twinkling stars). "Copy & edit" drops these looks.

56. v1.0.47 — The 4 quest planes are now their own designs (no more copies of other presets): Candy Cane Glider (twin-wing glider), Reindeer Hauler (short 4-prop sleigh freighter), Santa's Jet (5 jet engines, still over 1000 km/h), Star Express (double-deck liner with 4 fans).

57. v1.0.48 — The 4 Christmas quest planes are hidden from the plane list until the event starts (18 Dec 2026, 00:00 Czechia time). Then they appear (locked ones show their unlock day).

58. v1.0.49 — Quest planes are back to the earlier designs (glider, Cargo Hauler, Strike Fighter, 747 Jumbo shapes) with their special looks. Still hidden until the event starts.

59. v1.0.50 — Big update: start modes (Air, Runway, Takeoff, Landing); replay with Save video (gallery); helicopters and helipads; get out of the plane and walk around outside (fuel truck, boarding, cargo); airports in the map editor (wide as the runway, up to 8 entrances, runway length shown); walk into airports with shops, café (order number), toilets, vending machine and free shopping cart; sensible NPC talk; check-in and security are optional; per-part rotation in the plane editor; switch button spins the plane without flipping the map; animated day/night cycle; sound effects. SOUND button still mutes all.

60. v1.0.51 — Phone fix: holding the walk arrows (◀ ▶) no longer selects the arrow like text or opens the long-press menu.

61. v1.0.52 — SWITCH is now a half turn (180 degrees) instead of a full 360 spin. The plane turns to face the other way and stops; the map and sky do not move or flip. Press SWITCH again to turn back.

62. v1.0.53 — After you eject there is no pilot any more: the throttle, pitch and system buttons are dimmed and switched off, and the flight keys stop working. The plane keeps flying as before.

63. v1.0.54 — The upcoming Christmas quests are hidden: only today and earlier days are shown, and a quest plane appears only after it unlocks (no more locked cards).

64. v1.0.55 — Quest fix: the quest list in the menu now updates right after a flight (it used to keep showing the old numbers, for example "Land and stop" stayed at 0 / 5), and your quest progress is saved when you press MENU.

65. v1.0.56 — Online play: create a room and share the 5-letter code; friends join and fly one plane together. The first person in the cockpit is the pilot, the second is the first officer. You can stand up and walk in the plane, sit in a passenger seat, and see friends. If nobody is in the cockpit in the air, the autopilot flies. Crashes and broken parts are shown to everyone. Boarding start now needs check-in and security. (Online play loads a free helper library only when you press the online button.)

66. v1.0.57 — Day 1 quest "Fly for 15 minutes in total" is now "Fly for 5 minutes in total" (the day 1 time estimate is now about 15 min).

67. Fixed quests that were already full but not ticked: when the progress reaches the target, the quest is now marked done automatically (for example the 5-minute flight quest after its target was lowered).

68. Fixed SWITCH: the plane is no longer drawn nose-down while climbing after a switch. Tapping, parts breaking off and debris now match the switched side. SWITCH only works in the air, and the plane turns back by itself below 30 m so you can land.

69. Fixed the SKY start mode: planes now really start in the air (450 m, safe speed) instead of on the runway.

70. Boarding start now begins inside the airport (check-in, security, then your gate). The RUNWAY button is now called RESTART. The day/night clock only shows in the flying screen, as part of the button group, so it no longer covers other buttons.

71. Menu plane pictures now always show the landing gear.
72. New mini map at the bottom right (tap to zoom).
73. Cabin windows no longer show grass when you are high up.
74. Planes with an upper deck (like the 747) or very tall bodies now have floors with stairs you can walk up and down (also works online).
75. Boarding start: a step-by-step guide with arrows (check-in, security, gate). The airport exit stays locked every time until you have boarded. Planes with no engine (gliders) skip the checklist after boarding.
76. New sounds: different engine types sound different (piston, radial, turboprop, jet, afterburner, fan), plus more realistic flap, spoiler and landing gear sounds.

77. Added an Updates log to the main menu (latest updates in detail, older ones short).

78. The mini map and the clock cannot be selected or long-pressed on phones any more.

79. Passengers who board, sit, can be talked to (seatbelt, window, chat, announcements), unboard calmly after landing and run to the nearest exit with bags left behind during an evacuation.
80. "Check for latest update" button in the main menu.
81. The plane editor has the Christmas look too.
82. All Christmas quests made easier.
83. "Teleport to gate" button in the airport after check-in and security.

84. Updates log text: changed the example quest in the v1.0.65 entry (text only, no game change).

85. Automatic updates: in the menu the game checks for a newer version by itself and reloads once to update (no button press needed).

86. The Show stats button was moved up so it does not cover the walking arrows.

87. More realistic crashes: parts break one by one (cockpit to tail), parts can be damaged to half and quarter, hard tail strikes snap the tail off, bigger explosions and smoke, burnt ground marks that reset next flight. Mini map plane now rotates fully (was limited to a few degrees).

88. Crashes now only break the parts near the impact point (more speed = bigger damaged area); the rest of the plane stays as a wreck with dark damage marks.

89. After a crash, if doors survive you can open them and evacuate, and if the cockpit survives you can eject. Passengers in the broken part are lost.

90. Player ID (UUID) in Settings, plus an admin panel (announcements, player commands, own powers, give admin with chosen powers) reachable from the menu, Settings and in flight.

91. Admin protection key is created automatically on the owner device; simpler wording and a Copy lock text button.

92. Owner admin ID changed to the new one (old one removed).

93. Announcement box is now a normal input so game keys do not react while typing.

94. Fixed the in-flight ADMIN button that stayed hidden.

95. Admin messages must now be signed with the owner key (public key added to the game).

96. Disabled text selection on the whole page (inputs and the ID code can still be selected).

97. Space: space map when flying above 8000 m (planets, star systems, galaxies, universes), warp animation, 14 worlds with their own gravity/air/ground/sky colours, plus an admin-only Space teleport section (new power "space").

98. Version label set to v1.0.74 on request; updates log entries above v1.0.73 removed and v1.0.73 now describes the Space update. Every planet has its own map (Map editor world picker), start-planet choice in the menu, real Zero-G, coloured mini map, walking-pad menu bug fixed.

99. Landing start for planes is now about 420 m from the runway (was 2800 m); helicopters hide plane-only alerts (stall, flaps, gear, brakes).

100. Surviving wreck after a crash keeps falling (gravity) and slides to a stop on the ground instead of freezing in mid-air.

101. Editor tool buttons (zoom, pan, undo, mirror, clear, 3D) moved below the build grid; Show stats button hidden outside flight.

102. Plane editor: the Select outline is only drawn while the Select tool is active.

103. Area select tool in the plane editor; engines thrust in the direction they point (rockets); admin up/down box in meters.

104. Admin up/down: separate Up and Down buttons (no minus needed) and the typed meters are remembered.

105. Space map: Solar System orbits tightened and Neptune moved so it is visible and tappable on phones.

106. Wreck rests on its lowest part instead of its centre (fixes tall/vertical wrecks floating) and tips over flat.

107. Menu plane thumbnails ignore leftover door state from flight (doors sometimes missing), same idea as the earlier landing gear fix.

108. Admin panel: Presets tab (owner only) to edit, make and delete preset planes; saved on this device (ss2d_presetov).

109. Version label set back to v1.0.83 on request and the v1.0.84 updates-log entry removed (Presets tab is still in the game).

110. Admin Presets tab removed on request. Version label kept at v1.0.83.

111. iOS: input font-size 16px and viewport maximum-scale=1 so focusing a text box does not zoom the page.

112. Terrain drawn with finer steps (about 2.5 px) so sharp peaks match the collision ground.

113. Updates log: v1.0.80 entry removed, v1.0.81-85 entries renumbered down by one, version label set to v1.0.84 on request.
