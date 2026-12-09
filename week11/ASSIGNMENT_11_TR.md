# 11. Hafta Ödevi: Mağaza Ön İncelemesi

> **Uygulaman bu hafta dondu.** 5 Aralık'ta mağazaya gönderdiğin build, videonda göstereceğin ve yayımlanacak
> sürümdür.
>
> - Bu haftanın ön incelemesi bir ret riski bulmadıkça `mobile/` klasöründe değişiklik yapmamalı ve yeni bir build
>   almamalısın. Uzaktan güncelleme (EAS Update) de göndermemelisin.
> - Sunucunun adresi değişmemelidir. Host değiştirirsen mağazadaki uygulaman sunucuna ulaşamaz.
> - Ön inceleme ya da mağaza bir ret nedeni bulursa uygulamanı düzeltip yeni bir build gönderebilirsin. Bunu bir
>   issue ile bildirmeli ve yeni sürümün iki ekran görüntüsünü eklemelisin (§5.1).
> - Uygulamanı henüz bir mağazaya göndermediysen şimdi göndermelisin. Gönderdiğin günden itibaren bu kutu senin
>   uygulaman için de geçerlidir.
> - Ret riski olmayan bir iyileştirme yapmak istersen önce bir issue ile izin almalısın. Orada onaylarsam yeni
>   build'in kuralları geçerlidir (§5.1) ve yeni incelemenin süresi senin sorumluluğundadır.

## 1. Kurallar ve notlandırma

### 1.1 Kurallar

- **Paylaşılmayan tek bir bilgisayar ve paylaşılmayan tek bir GitHub hesabı kullan.** Derste `student.json`
  içinde listelediğin bir bilgisayarda, dersten sonra da aynı bilgisayarda çalışmalısın. `student.json` içinde
  listelenmemiş bir bilgisayarda ya da başka bir kişinin Git kimliğiyle yaptığın ders çalışması ders için puan
  getirmeyecek. Derse geç gelirsen ve ders işinin önemli bir kısmı sen gelmeden önce yapılmış olursa ders çalışman
  0 puan alacak.

- **Uygulaman mağazandan kurulur.** Ön inceleme, video ve yayın, uygulamanı mağazanın verdiği haliyle kullanır:
  yayında değilse mağazanın test kanalından.

- **Uygulaman mağazada olmalı.** Yalnız dört mağaza sayılır: Google Play, Apple App Store, Huawei AppGallery ve
  Samsung Galaxy Store. Firebase App Distribution gibi mağaza olmayan araçlar, paylaşılan bir APK ve Expo Go ile
  çalışan bir uygulama kabul edilmez. **Uygulaman bir mağazaya yüklenmezse sunum puanın sıfır olacak; diğer ilgili
  notlarında da kesinti yapılabilir.** Makul bir not için uygulaman, herhangi bir son kullanıcının indirebileceği
  biçimde bir mağazaya başarıyla yüklenmiş olmalıdır.

- **Her commit'te ait olduğu işleri listele ve asla 'force push' yapma.** Commit mesajının ilk satırından sonra
  her commit, ait olduğu işleri her biri ayrı satırda ve `- ` ile başlayarak listelemeli (§5.5). Bu listesi olmayan
  bir commit sana haftanın commit puanını kaybettirecek. Bir force push da sana commit puanını kaybettirecek.

- **Her commit'i kendi bilgisayarının terminalinden sen yapmalısın.** Bir asistan kod yazabilir, ama senin yerine
  commit ya da push yapmamalı. Bir araçla (bir kodlama ajanıyla ya da GitHub'ın sitesinden) yapılan bir commit sana
  haftanın commit puanını kaybettirecek. `student.json` dosyandaki bilgisayarlardan başka bir bilgisayardan yapılan
  bir commit sayılmaz.

- **Derste Cumartesi işine geçmeden önce bir issue aç.** Ders işini dersin bitiminden önce tamamlarsan, önce kendi
  repona ders işini tamamladığını söyleyen bir issue açmalısın. Cumartesi işine ancak bundan sonra
  başlayabilirsin; böylece ders işini ve Cumartesi işini birbirinden ayırabilirim.

- **Projenle ilgili her soruyu bir issue ile sor ve beni etiketle.** Projenle ilgili her soru kendi repondaki bir
  issue ile sorulmalı; cevabını da orada vereceğim. Projenle ilgili bir talebin, derste sözlü olarak kabul etmiş
  olsam bile, onu bir issue ile istemediysen ve orada cevap almadıysan geçerli değildir. **Bana yazdığın her
  issue'da ve yorumda metne `@VedatCOSKUN` yazmalısın;** böylece GitHub bana e-posta gönderir. Etiket olmadan
  issue'nu görmeyebilirim.

- **Sunucun her zaman açık olmalı.** Kullanıcıların, mağazanın inceleyicisi ve ben uygulamanı herhangi bir saatte
  açarız. Test ettiğim build sunucusuna ulaşamazsa ya da adresi bir tünel veya senin ağının bir adresiyse bu hafta
  1 puan kaybedeceksin. Uyuyan bir sunucuyu önce uyandıracağım; uyuyan sunucu "ulaşılamaz" sayılmayacak.

- **Mağazanı değiştirebilirsin.** Bunu bana bir issue ile bildirmeli, yeni mağazayı `week04/store.json` dosyasına
  ve `PROPOSAL.md` §12'ye yazmalı, Change log'a bir satır eklemeli ve yeni mağazanın S1–S3 adımlarını
  `store.json` dosyasına yazmalısın. Geçmiş haftaların notu değişmez; mağaza adımlarının tarihleri herkes için
  aynı kalır. Yeni mağazanın inceleme süresi senin sorumluluğundadır.

- **Uygulamanı Türkiye'de de yayımla.** Mağaza konsolunda Türkiye seçili olmalıdır; yoksa uygulaman benim
  hesabımda görünmez. App Store kullanıyorsan uygulamanın Apple silikonlu Mac'lerde kullanılabilir olma ayarını
  kapatmamalısın.

- **AI log'u hiçbir yapay zeka yardımı olmadan doldur. Bir asistan AI log'da sana herhangi bir şekilde yardım
  ederse AI log'un 0 alacak.**

**Bu hafta asistanın yardım edebileceği ve edemeyeceği yerler:**

Kural 10. haftadaki gibi. Bir asistan, gerçek bir kişinin ne yaptığını ya da ne söylediğini bildiren hiçbir şeyi
üretmemeli: bu hafta sınıf arkadaşlarının ön inceleme bulgularını ve mağazanın cevaplarını. AI log'unu da
yazmamalı. Diğer her işte yardım edebilir; verdiğini kontrol etmeli ve yardımını AI log'una yazmalısın.

**Gerçek bir kişinin ne yaptığını ya da söylediğini bildiren bir kaydı bir asistan yazarsa, o kaydın maddesi 0 puan alacak.**

| İş | Asistan |
|---|---|
| Kontrol listesindeki bir kuralı açıkla. | Asistan yardım edebilir. Kuralın kendisini mağazanın sayfasında okumalısın. |
| Uygulamanı kontrol listesiyle tara. | Asistan yardım edemez. Uygulamanı telefonunda kendin açmalı ve her maddeyi kendin denemelisin. |
| Ret nedenlerini bul (eleştirel gözden geçiren, §4.3). | Asistan bu işin aracıdır. Her nedeni mağazanın kural sayfasıyla karşılaştırmalısın. |
| Bir sınıf arkadaşının uygulamasını incele ve issue'yu yaz (§4.4). | Asistan yardım edemez. |
| `prereview_given.json` ve `prereview_received.json` dosyalarını yaz. | Asistan yardım edemez. |
| Bir ret riskini düzelt (§5.1). | Asistan yardım edebilir. Her değişikliği commit etmeden önce kontrol etmelisin. |
| Hangi bulguyu düzelteceğine karar ver (§5.1). | Karar senindir. Asistan onu ifade etmene yardım edebilir. |
| Proje raporunu ve kullanıcı kılavuzunu yaz (§5.6). | Asistan kendi cümlelerini ifade etmene yardım edebilir. Raporun 7. ve 8. bölümlerini kendin yazmalısın; ekran görüntüleri gerçek olmalıdır. |
| `ai_log_11.md` dosyasını yaz. | Asistan hiçbir şekilde yardım edemez. Bir asistan sana yardım ederse AI log'un 0 alacak. |

### 1.2 Performansın nasıl notlandırılacak

Dersteki performansın 5 puan üzerinden notlandırılacak. Dersin sonuna kadar push ettiğin son commit'i okuyacağım ve
şunları kontrol edeceğim:

- `week11/store_check_11.md` içinde kontrol listesinin her maddesi kendi uygulamanda denenmiş ve sonucu yazılmış
  olmalı (§4.2). Eleştirel gözden geçirenin üç itirazı da yazılmış olmalı (§4.3). Bu madde sana 2 puan kazandıracak.
- İki sınıf arkadaşının uygulamasını incelemiş, her birinin reposunda bir issue açmış ve bunu
  `week11/prereview_given.json` dosyasına yazmış olmalısın (§4.4). Bu madde sana 1 puan kazandıracak.
- Bir sınıf arkadaşın senin uygulamanı incelemiş olmalı ve sen de onun issue'sunu
  `week11/prereview_received.json` dosyasına yazmış olmalısın (§4.4). Bu madde sana 1 puan kazandıracak.
- Uygulamanı mobil veriyle açıp Demo ile giriş yapmış ve ekran görüntüsünü `week11/server_check.png` olarak
  kaydetmiş olmalısın. `store_check_11.md` içindeki host bölümü de doldurulmuş olmalı (§4.5). Bu madde sana 1 puan
  kazandıracak.

Cumartesi 23:59'a kadarki performansın 5 puan üzerinden notlandırılacak. 23:59'a kadar GitHub'a ulaşan son
commit'i okuyacağım; 23:59'dan sonraki bir dakika içinde GitHub'a ulaşan bir push da sayılacak. Commit'in
üzerindeki saat değil, GitHub'ın push saati sayılacak.

- `store_check_11.md` içindeki kararlar tablosu her bulgu için bir karar içeriyorsa ve "düzelttim" denen her
  bulgu yeni build'in sürüm numarasını ve issue'sunu anıyorsa sana 2 puan kazandıracak (§5.1).
- AI log, bütün haftadaki gerçek kullanımını anlatıyorsa, commit'lerinle uyuşuyorsa, cevapları nasıl kontrol
  ettiğini gösteriyorsa ve commit'leri anıyorsa sana 2 puan kazandıracak. Çok genel kalırsa ya da cevapları nasıl
  kontrol ettiğini göstermezse 1 puan kazandıracak. Bir asistan yazdıysa, commit'lerin onunla çelişiyorsa ya da
  boşsa 0 puan alacak.
- Commit disiplini sana 1 puan kazandıracak (§5.5).

Son günü 23 Aralık Çarşamba olan proje raporu ve kullanıcı kılavuzu sana en çok 5 ek puan kazandıracak (§5.6).

Bir biçim hatası için önce bir uyarı vereceğim. Aynı hatayı sonraki bir haftada tekrarlarsan 1 puan
kaybedeceksin.

---

## 2. Döneme genel bakış

<table>
<tr><th width="10%" align="center">Hafta</th><th width="15%" align="center">Tarih</th><th width="70%" align="left">Ne yapıyoruz</th></tr>
<tr><td align="center">1–7</td><td align="center">22 Eylül – 4 Kasım</td><td>Araçları kurdun, SRS'i, prototipi, tasarımı ve API sözleşmesini yazdın; özelliğin sunucuda, web'de ve telefonda çalıştı (S0–S2).</td></tr>
<tr><td align="center">8</td><td align="center">17–18 Kasım</td><td>Ürünün sohbet botuna kavuştu ve ilk build'in testçilerine gitti (S3).</td></tr>
<tr><td align="center">9</td><td align="center">24–25 Kasım</td><td>Testçilerin uygulamanı beta testte test etti ve sen hataları düzelttin (S4).</td></tr>
<tr><td align="center">10</td><td align="center">1–2 Aralık</td><td>Kullanıcıların UAT'de ürününe karar verdi, dağıtım diyagramını çizdin ve uygulamanı mağazaya gönderdin (S5).</td></tr>
<tr><td align="center"><b>11</b></td><td align="center"><b>8–9 Aralık</b></td><td><b>Bu hafta mağazanın reddedebileceği şeyleri inceleyiciden önce bulacak ve düzelteceksin. Son fiziksel ders.</b></td></tr>
<tr><td align="center">12</td><td align="center">15–16 Aralık</td><td>Ders aynı saatte online. Final videosunun son günü 16 Aralık Çarşamba 23:59.</td></tr>
<tr><td align="center">13</td><td align="center">17–23 Aralık</td><td>Uygulaman yayına çıkacak (S6); proje raporunu ve kullanıcı kılavuzunu yazacaksın. İkisinin de son günü 23 Aralık Çarşamba 23:59. 22 ve 23 Aralık dersleri GitHub üzerinden yapılacak.</td></tr>
<tr><td align="center">–</td><td align="center">28 Aralık'tan itibaren</td><td>Final sınavı haftası.</td></tr>
</table>

### 2.1 Günlük takvim

<table>
<tr><th width="18%" align="left">Gün</th><th width="64%" align="left">Ne yapacaksın</th><th width="18%" align="center">Erken bonus</th></tr>
<tr><td>Salı 8 Aralık</td><td>Ders (EN şubesi): ön inceleme (§4).</td><td></td></tr>
<tr><td>Çarşamba 9 Aralık</td><td>Ders (TR şubesi): ön inceleme (§4).</td><td></td></tr>
<tr><td>Perşembe 10 Aralık</td><td>study: ret risklerini düzelt ve gerekirse yeni build gönder (§5.1).</td><td></td></tr>
<tr><td>Cuma 11 Aralık</td><td>study: kararlar tablosu, AI log.</td><td></td></tr>
<tr><td>Cumartesi 12 Aralık</td><td>Hafta 11'in son günü, 23:59.</td><td></td></tr>
<tr><td>Pazar 13 Aralık</td><td>study: Zoom'u kur ve 20 saniyelik bir deneme kaydı al (`VIDEO_TR.md`).</td><td></td></tr>
<tr><td>Pazartesi 14 Aralık</td><td>study: final videosunu çek, sürümün iki ekran görüntüsünü al.</td><td></td></tr>
<tr><td>Salı 15 Aralık</td><td>Online ders (EN şubesi). Duyuru issue'suna cevap yaz (yoklama).</td><td></td></tr>
<tr><td>Çarşamba 16 Aralık</td><td>Online ders (TR şubesi). Duyuru issue'suna cevap yaz (yoklama). <b>Final videosunun son günü, 23:59</b> (§5.2).</td><td></td></tr>
<tr><td>Perşembe 17 Aralık</td><td>Uygulaman indirilebilir olduğu gün "indirilebilir" issue'su aç (§5.3).</td><td align="center">3,0</td></tr>
<tr><td>Cuma 18 Aralık</td><td>〃</td><td align="center">2,5</td></tr>
<tr><td>Cumartesi 19 Aralık</td><td>〃</td><td align="center">2,0</td></tr>
<tr><td>Pazar 20 Aralık</td><td>〃</td><td align="center">1,5</td></tr>
<tr><td>Pazartesi 21 Aralık</td><td>〃</td><td align="center">1,0</td></tr>
<tr><td>Salı 22 Aralık</td><td>〃 · Ders (EN şubesi) GitHub üzerinden: duyuru issue'suna cevap yaz (yoklama).</td><td align="center">0,5</td></tr>
<tr><td>Çarşamba 23 Aralık</td><td>Ders (TR şubesi) GitHub üzerinden: duyuru issue'suna cevap yaz (yoklama). <b>S6'nın son günü, 23:59:</b> uygulamanın mağaza linki <code>week04/store.json</code> içinde (§5.3). <b>Proje raporu ve kullanıcı kılavuzunun son günü, 23:59</b> (§5.6).</td><td align="center">0</td></tr>
<tr><td>Perşembe 31 Aralık</td><td><b>Her koşulda son gün:</b> uygulaman dört mağazadan birinden indirilebilir olmalı ve final videonun linki <code>week11/video.json</code> içinde olmalıdır.</td><td></td></tr>
</table>

Erken bonus, uygulamanın mağazadan indirilebilir olduğu güne göre hesaplanacak. 17 Aralık'tan önce indirilebilir
olan bir uygulama da 3,0 puan alacak. Sunum satırı 12 puan video ve en fazla 3 puan erken bonustan oluşuyor. Proje raporu ve kullanıcı
kılavuzu en çok 5 ek puan kazandıracak (§5.6).

---

## 3. Bu hafta

### 3.1 Bu hafta bir bakışta

Uygulamanı 5 Aralık'ta mağazaya gönderdin. Mağazanın inceleyicisi onu yayımlamadan önce açacak, giriş yapacak ve
mağazanın kurallarıyla karşılaştıracak. Bir ret, düzeltme ve yeniden gönderme günler alır. Bu hafta inceleyicinin
bulabileceği sorunları ondan önce bulacaksın: önce kendin bir kontrol listesiyle, sonra bir asistanın itirazlarıyla,
sonra bir sınıf arkadaşının gözüyle.

```text
kontrol listesi: kendi uygulamanı tara (derste)
  ↓    eleştirel gözden geçiren: asistandan en güçlü üç ret nedenini iste ve kuralla karşılaştır (derste)
  ↓    akran ön incelemesi: iki sınıf arkadaşının uygulamasını incele; biri de seninkini (derste)
  ↓    sunucu kontrolü: mobil veriyle Demo girişi (derste)
  ↓    kararlar: her bulgu için "düzelttim" ya da "düzeltmedim, çünkü" (Cumartesi'ye kadar)
```

**Derste ne yapıyorsun**

<table>
<tr><th width="15%" align="left">Saat</th><th width="75%" align="left">İşin</th><th width="10%" align="center">§</th></tr>
<tr><td>dersin başı</td><td>Checker'ı çalıştır: <code>week11/</code> klasörünü getirir. Başka hiçbir şey yapmadan önce, beş dakika içinde ders dosyalarını commit et ve push et.</td><td align="center">4.1</td></tr>
<tr><td>yaklaşık 10:00'a kadar</td><td>Uygulamanı kontrol listesiyle tara ve sonuçları <code>store_check_11.md</code> dosyasına yaz.</td><td align="center">4.2</td></tr>
<tr><td>yaklaşık 10:30'a kadar</td><td>Eleştirel gözden geçiren: asistandan en güçlü üç ret nedenini iste ve her birini mağazanın kural sayfasıyla karşılaştır.</td><td align="center">4.3</td></tr>
<tr><td>yaklaşık 11:30'a kadar</td><td>Akran ön incelemesi: iki sınıf arkadaşının uygulamasını incele ve her birine bir issue yaz. Senin uygulamanı inceleyenin issue'sunu kaydet.</td><td align="center">4.4</td></tr>
<tr><td>11:45'e kadar</td><td>Sunucu kontrolü ve host bölümü. Son kez push et.</td><td align="center">4.5, 4.6</td></tr>
</table>

Dersteki performansın 5 puan, Cumartesi performansın 5 puan üzerinden notlandırılacak. Ayrıntılar §1.2'de.

### 3.2 Bu hafta neler öğreneceksin

Bu hafta şunları öğreneceksin:

- bir mağazanın bir uygulamayı hangi nedenlerle reddettiğini ve bu kuralları mağazanın kendi sayfasında nasıl
  bulacağını;
- bir asistanı bir eleştirmen olarak nasıl kullanacağını ve onun itirazlarını nasıl kontrol edeceğini;
- bir uygulamayı ilk kez açan birinin gözüyle nasıl inceleyeceğini;
- bir bulguyu düzeltmek ile beklemek arasında nasıl karar vereceğini.

Şu yeni terimleri de kullanacaksın:

| Terim | Anlamı |
|---|---|
| Ön inceleme | Ön inceleme, mağazanın incelemesinden önce uygulamanın mağazanın kurallarına göre kontrol edilmesidir. Amacı bir reddi beklemeden sorunu bulmaktır. |
| Eleştirel gözden geçiren | Eleştirel gözden geçiren (AI_Doc5 §3), asistana işi övmesi yerine işe itiraz etmesi için bir rol verilmesidir: bu hafta uygulamanı reddetmek isteyen mağaza inceleyicisi. Asistandan en güçlü üç itirazı numaralı olarak istersin; sonra birini yanıtlarsın ve kanıtla birinin yanlış olduğunu gösterirsin. |
| Hallucination | Hallucination, bir modelin doğru olmayan bir bilgiyi emin bir dille söylemesidir: var olmayan bir kural, yanlış bir tarih, uydurulmuş bir kaynak. Bu yüzden bir kuralı ya da bir planın bitiş tarihini asistandan almamalısın; kaynağın kendi sayfasını açmalı, linkini ve kontrol tarihini yazmalısın. |
| S6 | S6, mağazanın altıncı adımıdır. S6'da uygulaman mağazada yayına çıkar ve herkes onu indirebilir. |

### 3.3 Checker bu hafta neler getiriyor

Dersin başında checker'ı çalıştırdığında (§4.1), checker repona yeni `week11/` klasörünü getirecek. Klasörde
şunlar var:

- `ASSIGNMENT_11_EN.md` ve `ASSIGNMENT_11_TR.md`: bu ödevin İngilizcesi ve Türkçesi;
- `store_check_11.md`: kontrol listesi, eleştirel gözden geçiren, host ve kararlar formu (§4.2, §4.3, §4.5, §5.1);
- `prereview_given.json`: incelediğin iki uygulama (§4.4);
- `prereview_received.json`: senin uygulamanı inceleyen (§4.4);
- `VIDEO_EN.md` ve `VIDEO_TR.md`: final videosunun nasıl çekileceği ve yükleneceği (§5.2);
- `video.json`: videonun linki (§5.2);
- `ai_log_11.md`: AI log'unun formu (§5.4);
- `PROJECT_REPORT.md` ve `USER_MANUAL.md`: proje raporunun ve kullanıcı kılavuzunun formları (§5.6).

---

## 4. Dersteki işin

### 4.1 Ders dosyaları

Dersin başında checker'ı çalıştır. `week11/` klasörünü getirir. Sonra ders dosyalarını commit et ve push et:

```bash
python .github/check_deliverables.py
git add .
git commit -m "week11: course files"
git push
```

Checker'ı çalıştırdıktan sonra beş dakika içinde, başka hiçbir şey yapmadan önce ders dosyalarını commit etmeli ve push etmelisin.

### 4.2 Kontrol listesi: `week11/store_check_11.md` §A

Uygulamanı telefonunda, mağazanın test kanalından kurulmuş haliyle aç ve aşağıdaki her maddeyi kendin dene.
Her maddenin sonucunu `store_check_11.md` §A tablosuna yaz: `ok`, `problem` ya da `n/a` (madde senin uygulamana
ya da mağazana uymuyorsa) ve bir cümlelik not. Bir maddeyi anlamazsan kuralın kendisini mağazanın sayfasında oku.

| # | Madde | Mağazanın kuralı |
|---|---|---|
| 1 | **Açılış ve tamlık.** Uygulama temiz bir kurulumdan sonra çökmeden açılıyor. Her ekran çalışıyor; "yakında", boş ekran ya da yer tutucu metin yok. | App Store 2.1; Google Play, AppGallery ve Galaxy Store'un işlevsellik kuralları |
| 2 | **İnceleme hesabı.** Demo düğmesi temiz bir kurulumda giriş yapıyor. İnceleme hesabının bilgisi mağaza konsolunda inceleyici için yazılı. | App Store 2.1; Google Play "App access"; Galaxy Store test hesabı; AppGallery test hesabı |
| 3 | **Hesap silme.** Uygulama bir hesap oluşturuyorsa (dersin e-posta ve kod girişi oluşturuyor), kullanıcı hesabını silme işlemini uygulamanın içinden başlatabiliyor. Google Play ayrıca bir web linki istiyor; bu link Data safety formunda yazılı. | App Store 5.1.1(v); Google Play hesap silme şartı |
| 4 | **Gizlilik politikası.** Linki mağaza sayfasında ve uygulamanın içinde çalışıyor. Metin, uygulamanın gerçekten topladığı veriyi anlatıyor. | App Store 5.1.1(i); Google Play kullanıcı verisi kuralı; AppGallery |
| 5 | **Yapay zekaya giden veri.** Sohbet botu kullanıcının verisini bir LLM API'sine gönderiyorsa, uygulama hangi verinin kime gittiğini açıkça söylüyor ve göndermeden önce kullanıcıdan izin alıyor. | App Store 5.1.2(i) |
| 6 | **Yapay zeka içeriğini bildirme.** Kullanıcı, sohbet botunun saldırgan bir cevabını uygulamadan çıkmadan bildirebiliyor ya da işaretleyebiliyor. | Google Play yapay zeka içeriği kuralı |
| 7 | **Gizlilik formları.** Mağazanın gizlilik formu (Google Play Data safety, App Store App Privacy, AppGallery gizlilik etiketleri) uygulamanın topladığıyla uyuşuyor: e-posta, sohbet içeriği, LLM'e gönderilen veri. | Her dört mağaza |
| 8 | **Mağaza sayfası.** Ad, açıklama ve ekran görüntüleri uygulamanın gerçeğini gösteriyor. Başka bir markanın adı ya da logosu yok. Uygulama Türkiye'de de yayımlanacak. | Her dört mağaza |
| 9 | **İzinler.** Uygulama yalnız kullandığı izinleri istiyor (kamera, konum, bildirim…). | Her dört mağaza |
| 10 | **Teknik koşul.** Google Play: uygulama Android 16'yı (API seviyesi 36) hedefliyor. Galaxy Store: build bir APK (Galaxy Store App Bundle kabul etmiyor). | Google Play hedef API kuralı; Galaxy Store |

3, 5 ve 6. maddeler çoğu uygulamada uygulamanın kendisinde bir değişiklik gerektirir. Böyle bir sorun bulursan
onu §5.1'e göre düzelt.

### 4.3 Eleştirel gözden geçiren: `week11/store_check_11.md` §B

Bu haftanın tekniği eleştirel gözden geçirendir (AI_Doc5 §3). Asistana uygulamanı, mağaza sayfanı ve mağazanın
adını ver ve ona şu rolü ver: uygulamanı reddetmek isteyen mağaza inceleyicisi. Ondan en güçlü üç ret nedenini
numaralı olarak iste. Asistanın cevabını §B'ye kelimesi kelimesine yapıştır.

Sonra her nedeni mağazanın kendi kural sayfasıyla karşılaştır ve linkini yaz. Nedenlerden birini **yanıtla**
(sorunu nasıl düzelttiğini ya da neden sorun olmadığını yaz) ve kanıtla birinin **yanlış** olduğunu göster.
Asistan var olmayan bir kural ya da yanlış bir kural numarası söyleyebilir; bunu yakalamak bu tekniğin bir
parçasıdır.

### 4.4 Akran ön incelemesi: `week11/prereview_given.json` ve `prereview_received.json`

Seni testçi olarak ekleyen sınıf arkadaşlarından ikisinin uygulamasını, mağaza inceleyicisinin yapacağı gibi
incele:

1. Uygulamayı mağazanın test kanalından kur.
2. Demo ile giriş yap ve uygulamayı ilk kez kullanan biri gibi dolaş.
3. §4.2'deki kontrol listesini o uygulamada uygula.
4. Bulduklarını uygulamanın sahibinin reposunda bir issue olarak yaz. Başlık: `Ön inceleme: <uygulamanın adı>`.
   Her bulgu için listenin madde numarasını ve ne gördüğünü yaz. Bulgu yoksa bunu da yaz.
   Diğer yol da kabul edilir: gördüklerini uygulamanın sahibine anlatırsın ve sahibi, senin notlarından issue'yu
   kendi reposunda yazar; issue'da senin öğrenci numaran da yer alır.
5. İncelemeyi kendi `week11/prereview_given.json` dosyana yaz: uygulamanın sahibinin numarası, telefonun,
   uygulamanın sürümü, issue'nun numarası ve bulgu sayısı.

Uygulamanı inceleyen sınıf arkadaşının issue'sunu da kendi `week11/prereview_received.json` dosyana yaz:
inceleyenin numarası, issue'nun numarası ve bulgu sayısı. İki dosyayı karşılaştıracağım; diğer tarafın
doğrulamadığı bir kayıt sayılmayacak.

Issue'yu inceleyen ya da uygulamanın sahibi yazmalı, her biriniz kendi dosyasını derste, incelemeden hemen sonra kendisi yazmalıdır. Bir asistan bunları yazarsa o madde 0
puan alacak.

### 4.5 Sunucu kontrolü: `week11/server_check.png` ve `store_check_11.md` §C

Telefonunun Wi-Fi'ını kapat ve uygulamanı mobil veriyle aç. Demo ile giriş yap ve giriş yapılmış ekranın ekran
görüntüsünü `week11/server_check.png` olarak kaydet.

Sonra `store_check_11.md` §C'yi doldur: sunucunun ve veritabanının hostunu, kullandığın planı ve her ikisinin
bitiş tarihini. Bazı ücretsiz teklifler belirli bir gün sayısından sonra biter. Host ve veritabanı 23 Aralık'tan
önce bitmemelidir. **Bitiş tarihini bir asistandan alma.** Host'un kendi sayfasını aç, tarihi orada oku ve
sayfanın linkini ve kontrol ettiğin günü yaz.

Sunucunu hostta yeniden başlat ve verinin kaybolmadığını kontrol et. Veri yeniden başlatmada kayboluyorsa onu
sunucunun dosyasında değil bir veritabanı servisinde tutmalısın.

Bazı ücretsiz hostlar e-posta portlarını engeller; örneğin Render'ın ücretsiz planı 587 ve 465 portlarını engeller.
Böyle bir host'ta gerçek kullanıcıların giriş kodunu alabilmesi için e-posta servisinin 2525 portunu kullanmalısın
(örneğin Brevo ile `SMTP_HOST=smtp-relay.brevo.com` ve `SMTP_PORT=2525`). Bunu kendi e-posta adresine bir kod
isteyerek kontrol etmelisin.

### 4.6 Push et ve sonucu GitHub'da kontrol et

Checker'ı çalıştır, commit et ve push et. Ders notu, dersin sonuna kadar push ettiğin son commit'i okur. Derste
kaçırdığın bir akran ön incelemesi sonradan telafi edilemez.

---

## 5. Cumartesi 23:59'a kadarki işin

### 5.1 Kararlar ve düzeltmeler: `week11/store_check_11.md` §D

Kontrol listesinin, eleştirel gözden geçirenin ve sınıf arkadaşlarının her bulgusu için §D tablosuna bir karar
yaz:

- **düzelttim:** sorunu düzelttin, yeni bir build aldın ve mağazaya gönderdin. Yeni build'in sürüm numarasını ve
  bildirdiğin issue'nun numarasını yaz.
- **düzeltmedim:** neden düzeltmediğini bir cümleyle yaz.

Uygulamada bir değişiklik yaparsan şunları yapmalısın:

1. Değişikliği, listesinde bulguyu anan bir commit'le yap, örneğin `- store check 3: account deletion from the profile screen`.
2. Yeni bir build al ve mağazaya gönder. Yeni bir build incelemeyi yeniden başlatır; bu yüzden düzeltmeleri tek
   bir build'de topla.
3. Kendi repona bir issue aç: ne değişti ve yeni sürümün numarası. İki ekran görüntüsünü ekle: mağaza konsolunda
   yeni sürümün numarası ve uygulamanın içinde aynı numara. Metne `@VedatCOSKUN` yaz.
4. `week04/store.json` içindeki S5'e yeni tarihi ve sürümü yaz.

Mağaza uygulamanı reddederse de aynısını yap ve reddin nedenini issue'ya yaz.

### 5.2 Final videosu: son gün Çarşamba 16 Aralık 23:59

Final videosu savunmandır. Videonun nasıl çekileceği, ne söyleyeceğin ve nelere dikkat edeceğin
`week11/VIDEO_TR.md` dosyasında adım adım yazıyor. Video, mağazaya gönderdiğin son sürümle çekilir; uygulaman
henüz yayında değilse mağazanın test kanalından kurulur. Linki `week11/video.json` dosyasının `final_url` alanına
yazmalısın.

Videoyu bu haftanın işini bitirdikten sonra, 13–16 Aralık arasında çek. Yeni bir build gönderdiysen videoyu o
build ile çekmelisin.

### 5.3 Yayın (S6): son gün Çarşamba 23 Aralık 23:59

Uygulaman mağazada yayına çıkıp herkes tarafından indirilebilir olduğu gün kendi repona bir issue aç. Başlık:
`İndirilebilir: <uygulamanın adı>`. Issue'ya mağaza linkini yaz ve metne `@VedatCOSKUN` ekle. Erken bonus bu
issue'nun açıldığı güne göre hesaplanacak (§2.1).

**Issue açmadan önce linki gizli (incognito) bir tarayıcı penceresinde açmalı ve uygulamanın mağazada
göründüğünü kontrol etmelisin.** Yeni yayımlanan bir uygulamanın mağazada görünmesi birkaç saat sürebilir. Her
issue'da linki kontrol edeceğim. **Yayında olmayan bir uygulama için "indirilebilir" issue'su açarsan 5 puan
kaybedeceksin.**

23 Aralık 23:59'a kadar `week04/store.json` içinde S6'yı doldur: tarih, sürüm, mağaza linki ve `evidence` olarak
mağaza sayfasının bir ekran görüntüsü (`week04/` içinde).

### 5.4 AI log: `week11/ai_log_11.md`

Biçim 8.–10. haftalarla aynı. 2 puan için her satır, cevabı nasıl kontrol ettiğini somut olarak söylemeli ve
tutulan her sonuç kendi commit'ini anmalı. Eleştirel gözden geçireni (§4.3) bir satır olarak yazmalısın: asistan
ne itiraz etti, hangisini kuralla doğruladın, hangisi yanlış çıktı. **AI log'u hiçbir yapay zeka yardımı olmadan
yazmalısın. Bir asistan log'da sana herhangi bir şekilde yardım ederse AI log'un 0 alacak.**

### 5.5 Commit'ler

Haftanın commit puanı şunları istiyor:

- **Her commit ait olduğu işleri listeler.** Mesajın ilk satırından sonra bir boş satır bırak ve commit'in ait
  olduğu işleri her biri ayrı satırda ve `- ` ile başlayarak listele: kontrol listesinin maddesini, issue'yu ya da
  bu ödevin bölümünü an. `- fix` ya da `- update` gibi bir satır sayılmaz. Tek istisna ders dosyalarının
  commit'idir.
- **Liste commit'le uyuşur.** Satırlar, commit'in değiştirdiği dosyaları anlatmalı.
- **Asla force push yapma.** Bir force push sana o haftanın commit puanını kaybettirecek.
- **Her commit'i kendi bilgisayarının terminalinden sen yapmalısın.** Bir araçla yapılan bir commit sana haftanın
  commit puanını kaybettirecek.

On ders testi ve `"run": "server"` olan her test case'in testleri GitHub'da yeşil kalmalı.
`.github/workflows/check.yml` ya da `.github/check_deliverables.py` dosyasını asla değiştirme.

**Kendi paketlerin.** GitHub'da checker yalnız `week11/requirements.txt` dosyasını kurar. Sunucun bu dosyada olmayan bir paket kullanıyorsa, örneğin LLM API'nin paketini (`requests`, `httpx`, `google-genai`, `openai`), onu `week11/requirements.txt` dosyasına eklemelisin. Eklemezsen sunucun GitHub'da başlayamaz ve testler kendi bilgisayarında geçse bile orada kalır.


### 5.6 Proje raporu ve kullanıcı kılavuzu: son gün Çarşamba 23 Aralık 23:59

Projen hakkında iki belge yazmalısın. İkisi birlikte sana en çok 5 ek puan kazandıracak: proje raporu 3 puan,
kullanıcı kılavuzu 2 puan. Checker iki formu da `week11/` klasörüne getirir.

**Proje raporu: `week11/PROJECT_REPORT.md`.** Rapor, bu derste ne yaptığını ve nasıl yaptığını anlatır. Okuyucusu,
projeni izlememiş bir kişidir. Sekiz bölümü vardır ve çoğu, daha önce yazdığın belgeleri özetler:

| Bölüm | Ne yazmalısın | Kaynağı |
|---|---|---|
| 1. Ürün | Adı, çözdüğü sorun, kullanıcıları ve uygulamanın mağazadaki linki. | `PROPOSAL.md`, S6 |
| 2. Gereksinimler | Hangi gereksinimleri yaptın, hangilerini değiştirdin ve neden. | `week02/requirements.json`, Change log |
| 3. Mimari | Deployment diyagramın ve kullandığın host, veritabanı, LLM API ve e-posta servisi. | `week05/DESIGN.md`, `week10/deployment_10.md` |
| 4. Testler | Test senaryoların, beta testin bulduğu hatalar ve düzelttiklerin. | 4. ve 9. hafta |
| 5. Kullanıcı kabulü | UAT sonuçların ve her gereksinim için kararın. | `week10/uat_report_10.md` |
| 6. Mağaza | S0'dan S6'ya ne oldu: tarihler, retler ve gecikmeler. | `week04/store.json` |
| 7. Yapay zeka asistanlarını kullanımım | Asistan sana nerede yardım etti, cevaplarını nasıl kontrol ettin ve yanıldığı bir durum. | AI log'ların |
| 8. Öğrendiklerim | Baştan başlasan neyi farklı yapardın ve uygulaman hala neyi yapamıyor. | Sen |

Rapor 800 ile 1.500 kelime arasında olmalıdır (2–4 sayfa). İçindeki her sayı ve tarih repo'ndaki kayıtlarla
uyuşmalıdır.

**Kullanıcı kılavuzu: `week11/USER_MANUAL.md`.** Kılavuz, uygulamanı hiç görmemiş bir kullanıcı için yazılır.
Şunları anlatmalıdır:

- uygulamanın mağazadan nasıl kurulacağını;
- e-posta adresi ve kodla, ayrıca Demo butonuyla nasıl giriş yapılacağını;
- uygulamanın her ana özelliğini, kısa bir adım listesi ve bir gerçek ekran görüntüsüyle;
- chatbot'unun ne yapabildiğini ve ne yapamadığını;
- kullanıcının görebileceği hataları ve her biri için ne yapması gerektiğini.

Ekran görüntülerini `week11/manual/` klasörüne kaydetmelisin. Bunlar, uygulamanın mağazanın verdiği haliyle gerçek
ekran görüntüleri olmalıdır; yapay zekanın ürettiği bir ekran resmi kabul edilmez. Üzerlerindeki e-posta
adreslerini ve telefon numaralarını kapatmalısın.

**`README.md`.** Repo'nun kökündeki `README.md` kısa kalmalıdır: uygulamanın adı, onu anlatan bir paragraf,
uygulamanın mağazadaki linki ve `week11/PROJECT_REPORT.md` ile `week11/USER_MANUAL.md` linkleri.

**Asistan nerede yardım edebilir.** Asistan, raporun 1–6. bölümlerinde ve kılavuzda kendi cümlelerini ifade etmene
yardım edebilir; her bilgiyi kayıtlarınla karşılaştırmalısın. Raporun 7. ve 8. bölümlerini yapay zeka yardımı
olmadan kendin yazmalısın.

**Bu belgeler nasıl notlandırılacak.**

- Proje raporu, sekiz bölümün hepsi doluysa, bölümler repo'ndaki kayıtlarla uyuşuyorsa ve 7. ile 8. bölümler kendi
  somut cümlelerinse sana 3 puan kazandıracak. Bir bölüm eksikse ya da çok genel kalırsa daha az puan,
  kayıtlarınla çelişirse 0 puan kazandıracak.
- Kullanıcı kılavuzu, yeni bir kullanıcı yalnız onu izleyerek uygulamanı kurabiliyor, giriş yapabiliyor ve her ana
  özelliği kullanabiliyorsa, her özellik için bir gerçek ekran görüntüsüyle, sana 2 puan kazandıracak. Bir bölüm ya
  da ekran görüntüleri eksikse 1 puan kazandıracak.
- Uygulaman bir mağazada değilse iki belgeyi yine yazabilirsin; ancak kılavuz 2 puanını kazanamaz, çünkü ilk bölümü
  yazılamaz.

23 Aralık Çarşamba 23:59'a kadar GitHub'a ulaşan son commit'i okuyacağım.

---

© 2026 Prof. Dr. Vedat COŞKUN. Tüm hakları saklıdır. Bu belge AIASD dersinin (İstanbul Atlas Üniversitesi, Güz 2026)
ders materyalidir ve derse kayıtlı öğrencilere yalnızca derste kullanılmak üzere verilmiştir. Yazılı izin olmadan
kopyalanamaz, paylaşılamaz ve yayımlanamaz. Bu belgeyi, bu derste yaptığın çalışma için yapay zeka asistanına
verebilirsin. Bu not belgenin kendisini kapsar, senin yaptığın çalışmayı kapsamaz.
