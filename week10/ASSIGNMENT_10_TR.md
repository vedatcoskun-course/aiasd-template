# 10. Hafta Ödevi: UAT ve Mağazaya Gönderim

## 1. Kurallar ve notlandırma

### 1.1 Kurallar

- **Paylaşılmayan tek bir bilgisayar ve paylaşılmayan tek bir GitHub hesabı kullan.** Derste `student.json`
  içinde listelediğin bir bilgisayarda, dersten sonra da aynı bilgisayarda çalışmalısın. `student.json` içinde
  listelenmemiş bir bilgisayarda ya da başka bir kişinin Git kimliğiyle yaptığın ders çalışması ders için puan
  getirmeyecek. Derse geç gelirsen ve ders işinin önemli bir kısmı sen gelmeden önce yapılmış olursa ders çalışman
  0 puan alacak.

- **Bu haftadan itibaren uygulaman mağazandan kurulur.** UAT, mağazaya gönderim ve savunma, uygulamanı mağazanın
  verdiği haliyle kullanır. Expo Go ya da bir APK yalnız 9. haftanın beta testi için ve yalnız mağaza test
  kanalını senin değiştiremeyeceğin bir nedenle reddettiyse kabul edildi.

- **Her commit'te ait olduğu işleri listele ve asla 'force push' yapma.** Commit mesajının ilk satırından sonra
  her commit, ait olduğu işleri her biri ayrı satırda ve `- ` ile başlayarak listelemeli (§5.7). Bu haftadan
  itibaren bu listesi olmayan bir commit sana haftanın commit puanını kaybettirecek. Bir force push da, neyi
  değiştirmiş olursa olsun, sana commit puanını kaybettirecek.

- **Her commit'i kendi bilgisayarının terminalinden sen yapmalısın.** Bir asistan kod yazabilir, ama senin yerine
  commit ya da push yapmamalı. Bir araçla (bir kodlama ajanıyla ya da GitHub'ın sitesinden) yapılan bir commit sana
  haftanın commit puanını kaybettirecek. `student.json` dosyandaki bilgisayarlardan başka bir bilgisayardan yapılan
  bir commit sayılmaz (§5.7).

- **Derste Cumartesi işine geçmeden önce bir issue aç.** Ders işini dersin bitiminden önce tamamlarsan, önce kendi
  repona ders işini tamamladığını söyleyen bir issue açmalısın. Cumartesi işine ancak bundan sonra
  başlayabilirsin; böylece ders işini ve Cumartesi işini birbirinden ayırabilirim.

- **Projenle ilgili her soruyu bir issue ile sor.** Her cevabın ikimizin de sonradan bulabileceği bir kaydı olsun
  diye, projenle ilgili her soru kendi repondaki bir issue ile sorulmalı; cevabını da orada vereceğim. Derste de
  sorunu bir issue olarak yaz ve sonra issue yazdığını bana söyle, böylece onu okuyayım. Projenle ilgili bir talebin,
  derste sözlü olarak kabul etmiş olsam bile, onu bir issue ile istemediysen ve orada cevap almadıysan geçerli
  değildir.

- **AI log'u hiçbir yapay zeka yardımı olmadan doldur. Bir asistan AI log'da sana herhangi bir şekilde yardım
  ederse AI log'un 0 alacak.** Log'u yazmak, geliştirmek, çevirmek ya da dilini düzeltmek için bir asistan
  kullanma.

**Bu hafta asistanın yardım edebileceği ve edemeyeceği yerler:**

Bu haftadan itibaren kural şu. Bir asistan, gerçek bir kişinin ne yaptığını ya da ne söylediğini bildiren hiçbir
şeyi üretmemeli: testçilerinin, kullanıcılarının, UAT katılımcılarının, pitch'indeki kişilerin ya da mağazanın
cevaplarını. AI log'unu da yazmamalı. Diğer her işte yardım edebilir; verdiğini kontrol etmeli ve yardımını AI
log'una yazmalısın. Bir karar, örneğin kullanıcılarının bir gereksinimi kabul edip etmediği, her zaman senindir:
bir asistan onu ifade etmene yardım edebilir, ama kararı vermemeli.

UAT kullanıcılarının haftasıdır. Kullanıcılarının ne yaptığı ve ürününü kabul edip etmedikleri bir asistandan
değil, onlardan ve senden gelmeli.

**Gerçek bir kişinin ne yaptığını ya da söylediğini bildiren bir kaydı bir asistan yazarsa, o kaydın maddesi 0 puan alacak.**

| İş | Asistan |
|---|---|
| UAT'nin bulduğu bir hatayı ve mağaza build'inin kodunu düzelt. | Asistan yardım edebilir. Her değişikliği commit etmeden önce kontrol etmelisin. |
| Dağıtım (deployment) diyagramını çiz. | Asistan yardım edebilir. Her düğümün sisteminde gerçekten var olduğunu kontrol etmelisin. |
| Mağaza sayfası için uygulamanın açıklamasının taslağını yaz. | Asistan yardım edebilir. Son metne sen karar vermelisin. |
| UAT senaryolarının taslağını kabul kriterlerinden hazırla. | Asistan bir taslak önerebilir. Her senaryoyu kendin seçmeli ve yeniden yazmalısın; AI log'una neyi aldığını, neyi değiştirdiğini ve neyi reddettiğini yazmalısın. |
| UAT'yi yap ve `uat_runs.json` ile `uat_participated.json` dosyalarını yaz. | Asistan yardım edemez. |
| `uat_report_10.md` dosyasını yaz. | Sonuçlar ve kullanıcıların sözleri yalnız senin çalıştırmalarından gelir ve her gereksinim için karar senindir. Asistan kendi cümlelerini ifade etmene yardım edebilir. |
| Mağaza sayfasının ekran görüntülerini hazırla. | Asistan yardım edemez. Uygulamanın gerçek ekran görüntüleri olmalı; yapay zekanın ürettiği bir ekran resmi kabul edilmez. |
| `week04/store.json` içinde S5'i doldur. | Asistan yardım edemez. |
| `ai_log_10.md` dosyasını yaz. | Asistan hiçbir şekilde yardım edemez. Bir asistan sana yardım ederse AI log'un 0 alacak. |

### 1.2 Performansın nasıl notlandırılacak

Dersteki performansın 5 puan üzerinden notlandırılacak. Dersin sonuna kadar push ettiğin son commit'i okuyacağım ve
şunları kontrol edeceğim:

- `week10/uat_scenarios.json`, UAT senaryolarını kategorileriyle içermeli: tam bir `core`, en az birer `account`,
  `chatbot` ve `error`, ve her fonksiyonel `must` gereksinimi bir senaryo tarafından kontrol edilmeli (§4.2). Bu
  madde sana 2 puan kazandıracak.
- Bir sınıf arkadaşın UAT'nin provasını mağazandan kurulmuş uygulamanda yapmış olmalı: `UAT-01` ve kendi iki
  senaryosu, bu ikisinin her biri `week10/uat/` içinde ekran görüntüsüyle. Sen de her çalıştırmayı
  `week10/uat_runs.json` dosyasına yazmış olmalısın (§4.3). Bu madde sana 1 puan kazandıracak.
- Bir sınıf arkadaşının UAT provasına katılmış ve bunu `week10/uat_participated.json` dosyasına yazmış olmalısın
  (§4.4). Bu madde sana 1 puan kazandıracak.
- `week10/review_account.json`, uygulamanın inceleme hesabını ve yeni build'inin linkini, mağazanın gerektirdiği
  biçimde içermeli (§4.5). Bu madde sana 1 puan kazandıracak.

Cumartesi 23:59'a kadarki performansın 5 puan üzerinden notlandırılacak. 23:59'a kadar GitHub'a ulaşan son
commit'i okuyacağım; 23:59'dan sonraki bir dakika içinde GitHub'a ulaşan bir push da sayılacak. Commit'in
üzerindeki saat değil, GitHub'ın push saati sayılacak.

- Yeşil kontroller sana 2 puan kazandıracak. Dağıtım diyagramı da bunların içinde (§5.8).
- AI log, bütün haftadaki gerçek kullanımını anlatıyorsa, commit'lerinle uyuşuyorsa, cevapları nasıl kontrol
  ettiğini gösteriyorsa ve commit'leri anıyorsa sana 2 puan kazandıracak. Çok genel kalırsa ya da cevapları nasıl
  kontrol ettiğini göstermezse 1 puan kazandıracak. Bir asistan yazdıysa, commit'lerin onunla çelişiyorsa ya da
  boşsa 0 puan alacak.
- Commit disiplini sana 1 puan kazandıracak (§5.7).

Bir biçim hatası için önce bir uyarı vereceğim. Aynı hatayı sonraki bir haftada tekrarlarsan 1 puan
kaybedeceksin.

---

## 2. Döneme genel bakış

<table>
<tr><th width="10%" align="center">Hafta</th><th width="15%" align="center">Tarih</th><th width="70%" align="left">Ne yapıyoruz</th></tr>
<tr><td align="center">1</td><td align="center">22–23 Eylül</td><td>Araçları kurdun, Git ve GitHub'ı öğrendin ve LLM'lere ilk kez baktın.</td></tr>
<tr><td align="center">2</td><td align="center">29–30 Eylül</td><td>Proposal Part A'yı, gereksinimleri ve kullanım senaryolarıyla birlikte SRS'i yazdın.</td></tr>
<tr><td align="center">3</td><td align="center">6–7 Ekim</td><td>Projeni grubunda sundun (pitch), Proposal Part B'yi yazdın ve mağazanı seçtin (S0).</td></tr>
<tr><td align="center">4</td><td align="center">13–14 Ekim</td><td>Tıklanabilir prototipi yaptın ve test case'leri yazdın (S1).</td></tr>
<tr><td align="center">5</td><td align="center">20–21 Ekim</td><td>Tasarımı ve API sözleşmesini yazdın ve sunucuya başladın. Gereksinimlerin baseline'ın oldu.</td></tr>
<tr><td align="center">6</td><td align="center">27–28 Ekim</td><td>Özelliğin sunucuda ve web'de uçtan uca çalıştı (S2).</td></tr>
<tr><td align="center">7</td><td align="center">3–4 Kasım</td><td>Uygulaman telefonda çalıştı.</td></tr>
<tr><td align="center">–</td><td align="center">10–11 Kasım</td><td>Ders yoktu.</td></tr>
<tr><td align="center">8</td><td align="center">17–18 Kasım</td><td>Ürünün sohbet botuna kavuştu ve ilk build'in testçilerine gitti (S3).</td></tr>
<tr><td align="center">9</td><td align="center">24–25 Kasım</td><td>Testçilerin uygulamanı beta testte test etti ve sen hataları düzelttin (S4).</td></tr>
<tr><td align="center"><b>10</b></td><td align="center"><b>1–2 Aralık</b></td><td><b>Bu hafta kullanıcıların UAT'de ürününün ihtiyaçlarını karşılayıp karşılamadığına karar verecek. Dağıtım diyagramını çizeceksin ve uygulamanı mağazaya göndereceksin (S5).</b></td></tr>
<tr><td align="center">11</td><td align="center">8–9 Aralık</td><td>İncelemenin istediği düzeltmeleri yapacaksın, uygulamanı mağazada yayınlayacaksın (S6), sunucunu bir statik analiz aracıyla kontrol edeceksin ve son README'yi yazacaksın. <i>Erken başla: aşağıdaki listeye bak.</i></td></tr>
<tr><td align="center">12</td><td align="center">15–16 Aralık</td><td>Posteri hazırlayacaksın ve savunmanın provasını yapacaksın. <i>Erken başla: aşağıdaki listeye bak.</i></td></tr>
<tr><td align="center">13</td><td align="center">22–23 Aralık</td><td>Uygulaması mağazada yayında olan öğrenciler projelerini sunacak.</td></tr>
<tr><td align="center">14</td><td align="center">29 Aralık</td><td>Diğer öğrenciler projelerini sunacak.</td></tr>
</table>

**Erken başla.**

- **Bu hafta:** Mağazanın uygulamanı incelemesi birkaç gün sürebilir ve bu süre senin sorumluluğunda. 13. haftadaki
  sunumun kalan 3 puanı için uygulamanı **5 Aralık Cumartesi 23:59'a kadar** incelemeye göndermiş olman ve
  uygulamanın 22 Aralık'ta ders başlamadan önce mağazada yayında olması gerekiyor.
- **11. hafta:** Dersten önce ücretsiz VS Code eklentisi **SonarQube for IDE**'yi kur; onu sunucunda
  çalıştıracaksın.
- **12. hafta:** Posterin için uygulamanın ekran görüntülerine ve mimari diyagramına ihtiyacın olacak.

---

## 3. Bu hafta

### 3.1 Bu hafta bir bakışta

Testçilerin 9. haftada hataları buldu. Bu hafta kullanıcıların, ürününün ihtiyaçlarını karşılayıp karşılamadığına
karar verecek. Kullanıcı Kabul Testi (UAT) bir hata arama değildir: her kullanıcı kendi sözcükleriyle gerçek bir
görev alır, örneğin "yarın saat 10 için bir oda ayırt", ve bunu senin yardımın olmadan uygulamanla yapmaya
çalışır. Sonra her gereksinim için kullanıcılarının onu kabul edip etmediğine sen karar verirsin.

```text
kabul kriterlerin → UAT senaryoları (derste)
  ↓    bir sınıf arkadaşın UAT'nin provasını yapar; sen de bir sınıf arkadaşınınkini (derste)
  ↓    provanın anlaşılmaz gösterdiği senaryoları düzeltirsin
  ↓    pitch'indeki en az üç gerçek kullanıcı UAT'yi mağazandan kurulan uygulamada yapar (Cumartesi'ye kadar)
  ↓    uat_report_10.md: kullanıcıların hangi gereksinimleri kabul etti
  ↓    S5: uygulaman incelenmek üzere mağazaya gönderilir (Cumartesi'ye kadar)
```

**Derste ne yapıyorsun**

<table>
<tr><th width="15%" align="left">Saat</th><th width="75%" align="left">İşin</th><th width="10%" align="center">§</th></tr>
<tr><td>dersin başı</td><td>Checker'ı çalıştır: <code>week10/</code> klasörünü getirir. Ders dosyalarını commit et ve push et. Sonra inceleme hesabını ve Demo butonunu kur ve uygulamanın build'ini başlat.</td><td align="center">4.1, 4.5</td></tr>
<tr><td>yaklaşık 10:15'e kadar</td><td>UAT senaryolarını kabul kriterlerinden yaz.</td><td align="center">4.2</td></tr>
<tr><td>yaklaşık 11:15'e kadar</td><td>Prova: bir sınıf arkadaşın senin UAT'ni, sen de bir sınıf arkadaşınınkini yaparsın. Her turdan hemen sonra yazın: uygulamanın sahibi <code>uat_runs.json</code> dosyasına, katılımcı <code>uat_participated.json</code> dosyasına.</td><td align="center">4.3, 4.4</td></tr>
<tr><td>11:45'e kadar</td><td>Yeni build'inin linkiyle <code>week10/review_account.json</code> dosyasını yaz ve son kez push et.</td><td align="center">4.5</td></tr>
</table>

Dersteki performansın 5 puan, Cumartesi performansın 5 puan üzerinden notlandırılacak. Ayrıntılar §1.2'de.

### 3.2 Bu hafta neler öğreneceksin

Bu hafta şunları öğreneceksin:

- bir UAT'nin bir testten nasıl farklı olduğunu: kullanıcı senin adımlarını değil bir hedefi alır ve ürününün
  kabul edilebilir olup olmadığına karar verir;
- kabul kriterlerini gerçek bir kullanıcının anlayacağı görevlere nasıl çevireceğini;
- ürününün her parçasının nerede çalıştığını nasıl çizeceğini;
- bir mağaza sayfasını nasıl hazırlayacağını ve bir uygulamayı incelemeye nasıl göndereceğini.

Şu yeni terimleri de kullanacaksın:

| Terim | Anlamı |
|---|---|
| UAT | Kullanıcı Kabul Testi (User Acceptance Test), gerçek kullanıcıların ürünün ihtiyaçlarını karşılayıp karşılamadığına karar verdiği testtir. Sonucu her gereksinim için bir karardır: kabul edildi, bir değişiklikle kabul edildi ya da reddedildi. |
| UAT senaryosu | UAT senaryosu, kullanıcının sözcükleriyle yazılmış bir görev ve onu hangi koşulda tamamlanmış sayacağındır. Kabul kriterini kontrol ettiği gereksinimi anar. Kullanıcıya hangi butonlara basacağını söylemez. |
| Prova | Prova, UAT'nin gerçek kullanıcılarından önce bir sınıf arkadaşınla yapılmasıdır; böylece kimsenin izleyemediği senaryoları düzeltebilirsin. |
| Dağıtım diyagramı | Dağıtım (deployment) diyagramı, ürününün her parçasının nerede çalıştığını gösterir: uygulamanın olduğu telefon, onu veren mağaza, sunucunun barındırıldığı yer, veritabanı, LLM API'si, e-posta servisi. |
| Mağaza sayfası | Mağaza sayfası (store listing), uygulamanın mağazadaki sayfasıdır: adı, ikonu, ekran görüntüleri, açıklamaları ve gizlilik metninin adresi. |
| S5 | S5, mağazanın beşinci adımıdır. S5'te uygulaman incelenmek üzere mağazaya gönderilir. |

### 3.3 Checker bu hafta neler getiriyor

Dersin başında checker'ı çalıştırdığında (§4.1), checker repona yeni `week10/` klasörünü getirecek. Klasörde
şunlar var:

- `ASSIGNMENT_10_EN.md` ve `ASSIGNMENT_10_TR.md`: bu ödevin İngilizcesi ve Türkçesi;
- `uat_scenarios.json`: UAT senaryoların (§4.2);
- `uat_runs.json`: UAT'nin çalıştırmaları, prova ve gerçek UAT (§4.3, §5.1);
- `uat/`: çalıştırmaların ekran görüntüleri için boş klasör (§4.2);
- `uat_participated.json`: katıldığın prova (§4.4);
- `deployment_10.md`: dağıtım diyagramının formu (§5.8);
- `uat_report_10.md`: Cumartesi günü dolduracağın UAT raporunun formu (§5.2);
- `review_account.json`: uygulamanın inceleme hesabı ve Android build'inin linki (§4.5);
- `ai_log_10.md`: AI log'unun formu (§5.6).

Checker'ın kendisi de bu hafta yeni kontroller kazanıyor: senaryolar, çalıştırmalar, dağıtım diyagramı, UAT raporu
ve `week04/store.json` içindeki S5.

---

## 4. Dersteki işin

### 4.1 Ders dosyaları

Dersin başında checker'ı çalıştır. `week10/` klasörünü getirir. Sonra ders dosyalarını commit et ve push et:

```bash
python .github/check_deliverables.py
git add .
git commit -m "week10: course files"
git push
```

**Bu haftadan itibaren bu ilk push, commit puanının bir koşulu (§5.7).** Checker'ı çalıştırdıktan sonra 5 dakika
içinde ders dosyalarını commit etmeli ve push etmelisin. GitHub'ın push saati geçerlidir: push, checker ders
dosyalarını getirdikten sonraki 5 dakika içinde GitHub'a ulaşmalı. Derse geç gelirsen de aynısı geçerli: 5 dakikan
checker'ı çalıştırdığın anda başlar.

### 4.2 UAT senaryoları: `week10/uat_scenarios.json`

Senaryolarını `week02/requirements.json` içindeki kabul kriterlerinden yaz. Her senaryonun bir kategorisi var:

| Kategori | Kaç tane | Ne |
|---|---|---|
| `core` | tam 1 | Ürününün ana işi, girişten sonuca kadar. Her katılımcı bunu yapar. |
| `feature` | başka bir senaryonun kontrol etmediği her fonksiyonel `must` gereksinimi için en az 1 | Ürününün başka bir asıl özelliği. |
| `account` | en az 1 | Giriş, çıkış ya da kişinin kendi verisini görmesi. |
| `chatbot` | en az 1 | Sohbet botunla gerçek bir görev. |
| `error` | en az 1 | Bir şeyin ters gittiği durum, örneğin yanlış bir giriş kodu ya da boş bir form. |

```json
{ "id": "UAT-02", "category": "feature", "req": "REQ-004",
  "task": "You want to meet a friend in the library tomorrow at 10. Book a room for the two of you.",
  "done_when": "A room for two is booked for tomorrow at 10, and it appears in the user's bookings." }
```

- `id`, `UAT-` ve bir numaradır. `UAT-01` numarasını `core` senaryosuna ver.
- `req`, senaryonun kabul kriterini kontrol ettiği gereksinimdir. Her fonksiyonel `must` gereksinimi en az bir
  senaryo tarafından kontrol edilmeli.
- `task`, kullanıcının sözcükleriyle, bir hedef olarak yazılır. Bir ekranı, bir butonu ya da bir adımı anmamalı.
- `done_when`, kabul kriterinden alınan ve senaryonun tamamlanmış sayılacağı koşuldur.

**Kim neyi yapar.** Her katılımcı `UAT-01`'i (`core` senaryosu) ve iki senaryo daha yapar. Katılımcılarını UAT'ni
yaptıkları sırayla numaralandır: provadaki sınıf arkadaşın 1. katılımcı, gerçek kullanıcıların 2., 3., 4. katılımcı
ve böyle devam eder. Sonra diğer senaryolarını id sırasıyla listele. 1. katılımcı bu listenin ilk ikisini, 2.
katılımcı sonraki ikisini yapar ve böyle devam eder; liste bitince baştan başla. Böylece her katılımcı farklı bir
şeyi test eder ve hepsi birlikte bütün senaryolarını test eder.

**Ekran görüntüleri.** Katılımcı kendi iki senaryosunun her biri için (`UAT-01` için değil) kendi telefonunda sonucu
gösteren ekranın görüntüsünü alır: örneğin kaydedilen rezervasyonun, sohbet botunun cevabının ya da hata mesajının.
Görüntüyü sana gönderir, sen de `week10/uat/` klasörüne kaydedersin:

- adı katılımcı, bir alt çizgi ve senaryodur: bir sınıf arkadaşı için `123456789_UAT-03.png`, dersi almayan bir
  kullanıcı için `outside-ayse-y_UAT-03.png` (adı ve soyadının ilk harfi, küçük harflerle, Türkçe karakter olmadan,
  tirelerle birleştirilmiş);
- dosya `.png` ya da `.jpg` olur, en fazla 2 MB;
- kaydetmeden önce üzerindeki e-posta adresini ya da telefon numarasını kapat;
- adını o çalıştırmanın `evidence` alanına yaz, örneğin `"evidence": "uat/123456789_UAT-03.png"`.

### 4.3 UAT'nin provası: `week10/uat_runs.json`

Derste bulunan bir sınıf arkadaşın 1. katılımcındır. Uygulamanı mağazanın verdiği haliyle, kendi telefonunda kullanır
ve `UAT-01`'i ve kendi iki senaryosunu yapar (§4.2).

- Her senaryonun görevini kendi sözcüklerinle, birer birer ver. Ona ekranları gösterme ve yardım etme. Katılımcı
  ne yapacağını bilemiyorsa, bu bir bulgudur.
- Turdan hemen sonra iki ekran görüntüsünü `week10/uat/` içine kaydet ve her çalıştırmayı `week10/uat_runs.json`
  dosyasına elle yaz:

```json
{ "uat": "UAT-03", "participant": "123456789", "kind": "rehearsal", "device": "Samsung A52, Android 14",
  "version": "1.0.2 (4)", "result": "done", "minutes": 3,
  "note": "Found the booking screen only after opening the menu twice.", "evidence": "uat/123456789_UAT-03.png" }
```

- `participant`, sınıf arkadaşının 9 haneli öğrenci numarasıdır. `kind`, `rehearsal` olur.
- `version`, katılımcının telefonundaki uygulamanın, mağaza sayfasının ya da uygulamanın gösterdiği sürümüdür, örneğin
  `1.0.2 (4)`.
- `result`, `done`, `done with help` ya da `not done` olur. `note`, katılımcının ne yaptığını ya da ne söylediğini
  tam bir cümleyle söyler.
- `evidence`, ekran görüntüsünün adıdır (§4.2). Yalnız `UAT-01` için boş kalır.

**Bir çalıştırma ekran görüntüsüyle uyuşmalı.** Ekran görüntüsü çalıştırmanın söylediği sonucu göstermiyorsa ya da başka
bir şey gösteriyorsa, örneğin `done` olarak yazılmış bir çalıştırmanın altında bir hata, çalıştırma sayılmaz ve ikiniz
de provanın puanını kaybedersiniz: sen §4.3'ün puanını, sınıf arkadaşın §4.4'ün puanını.

Provadan sonra sınıf arkadaşının anlamadığı her görevi yeniden yaz. Gerçek UAT Cumartesi'ye kadar (§5.1).

### 4.4 Katıldığın prova: `week10/uat_participated.json`

Bir sınıf arkadaşının provasında §4.3'te anlatıldığı şekilde kullanıcı ol. Turdan hemen sonra bunu kendi
dosyana yaz:

```json
{ "owner": "234567891", "device": "Xiaomi Redmi Note 12, Android 14", "uats": ["UAT-01", "UAT-02", "UAT-03"],
  "note": "The task for the chatbot was clear, but I could not find where to see my bookings." }
```

Uygulama sahibinin `uat_runs.json` dosyası ile senin `uat_participated.json` dosyan aynı provayı anlatmalı.
İkisini ben karşılaştıracağım.

### 4.5 İnceleme hesabı ve Demo butonu: `week10/review_account.json`

Bu haftadan itibaren her uygulamayı dersin içinde ve dersten sonra, bulutta test cihazlarında ve kendi telefonumda kendim test ediyorum.
Mağazanın inceleyicisi de uygulamanın içine bakabilmeli. İkimiz de bir e-posta kodunu bekleyemeyiz, bu nedenle
uygulaman bir inceleme hesabı ve bir **Demo** butonu alıyor. Bunu dersin başında, ilk iş olarak yap, çünkü uygulamanın
build'i EAS'in sırasında bir süre bekleyebilir.

1. **Sunucunun çalıştığı yerde** iki ortam değişkeni tanımla: `AIASD_REVIEW_EMAIL`, örneğin `review@yourapp.example`
   gibi seçtiğin bir adres, ve `AIASD_REVIEW_CODE`, 4 rakam. Sunucun bir barındırma yerindeyse (Render, Railway vb.)
   değişkenleri orada tanımla ve sunucunu yeniden yayına al. Sunucun hala laptop'unda çalışıyorsa bugün bir tünel
   yeter: iki değişkeni laptop'unda tanımla, sunucunu başlat ve sabit adresli bir tünel aç, örneğin ngrok'un ücretsiz
   sabit alan adıyla (`ngrok http --url=<alan-adın>.ngrok-free.app 8000`). Dersin login'i (`server/course_login.py`,
   checker getirir) bundan sonra bu tek adresin bu kodla, e-posta gönderilmeden giriş yapmasına izin verir. Bu iki
   değeri asla kodunda ya da `.env.example` içinde yazma.

   Build'in barındırma yerinin ya da tünelin adresini kullanmalı, asla `192.168.…`, `10.0.2.2` ya da `localhost` gibi
   ağındaki bir adresi değil. Build'ini dersin içinde test edebilirim, bu nedenle laptop'unu, sunucunu ve tüneli dersin
   sonuna kadar açık tut. Cumartesi'ye kadar sunucun bir barındırma yerine taşınmalı (§5.1).
2. **Login ekranına** bir **Demo** butonu ekle. Buton inceleme hesabıyla giriş yapar ve ana ekranını açar. Uygulaman bu
   iki değeri build ayarlarından okur: `mobile/eas.json` içinde, build aldığın her profilin `"env"` kısmına
   `EXPO_PUBLIC_REVIEW_EMAIL` ve `EXPO_PUBLIC_REVIEW_CODE` olarak ekle. Uygulaman Expo ile yapılmadıysa, iki değeri
   uygulamaya framework'ünün yoluyla ver. Uygulaman tek bir uygulama olarak kalır: mağaza build'inde de aynı Demo butonu
   vardır.

   6. haftadan beri giriş her projede aynıdır (`ASSIGNMENT_05`, `ASSIGNMENT_06`); bu yüzden **uygulamanın girişi yalnız
   e-posta ve 4 haneli kodla çalışmalı; şifre yok.** Bir kişiyi, mağazanın inceleyicisi de dahil, şifreyle giriş yaptıran bir
   uygulama bu hafta 2 puan kaybedecek.
3. **Uygulamanın build'ini yeniden al ve bana build'in linkini ver.** Android uygulamalarını, build'i linkinden kuran
   buluttaki test cihazlarında; Apple uygulamalarını TestFlight üzerinden kendi iPhone'umda test ediyorum:

   | Uygulaman | Ne yaparsın | `build` |
   |---|---|---|
   | Expo, mağaza Google Play, Huawei AppGallery ya da Samsung Galaxy Store | `mobile/` içinde `eas build -p android --profile preview` çalıştır. | EAS'in sonunda yazdığı link, `https://expo.dev/artifacts/eas/....apk` |
   | Expo değil (örneğin Flutter), aynı mağazalar | Bir APK al (Flutter için: `flutter build apk`) ve onu reponda `week10` adlı bir release'e ekle (GitHub'da: *Releases → Draft a new release*). | o release'in linki, `https://github.com/<sen>/<repon>/releases/tag/week10` |
   | Mağaza Apple App Store | Build'i TestFlight'a yükle, harici (external) bir test grubuna ekle ve grubun herkese açık linkini aç. | TestFlight'ın herkese açık linki, `https://testflight.apple.com/join/....` |

   Apple, harici bir grubun ilk build'ini testçiler kurmadan önce inceler. İnceleme dersin sonuna kadar bitmezse linki
   yine de yaz: Apple build'i onaylayınca çalışır.
4. **Dersin sonuna kadar `week10/review_account.json` dosyasını yaz** (repon gizli):

   ```json
   { "email": "review@yourapp.example", "code": "2468",
     "build": "https://expo.dev/artifacts/eas/....apk" }
   ```

İnceleme hesabı yalnız kendi verilerini görür, bu nedenle ona uygulamanı iyi gösteren birkaç örnek kayıt ver. Aynı
adresi ve kodu S5'te, mağazanın inceleyicinin nasıl giriş yapacağını sorduğu yere ver (Google Play'de: *App content →
App access*).

### 4.6 Push et ve sonucu GitHub'da kontrol et

Checker'ı çalıştır, commit et ve push et. Ders notu, dersin sonuna kadar push ettiğin son commit'i okur. Derste
kaçırdığın bir prova sonradan telafi edilemez.

---

## 5. Cumartesi 23:59'a kadarki işin

### 5.1 Gerçek UAT

**Sunucun bir barındırma yerinde.** Bundan sonra sunucun her zaman açık bir barındırma yerinde, örneğin Render ya da
Railway'de çalışmalı ve uygulaman ona HTTPS ile ulaşmalı. Kullanıcıların ve mağazanın inceleyicisi istedikleri saatte
giriş yapar: laptop'undaki bir sunucu ya da bir tünel bunu sağlayamaz. İnceleme hesabının iki değişkenini barındırma
yerinde tanımla (§4.5), uygulamanın build'ini barındırma yerinin adresiyle al ve sunucu yeniden başladıktan sonra
verilerinin hala orada olduğunu kontrol et: bazı ücretsiz planlarda sunucunun diski her yeniden başlatmada boşaltılır.
Bu build'in linkini `week10/review_account.json` dosyasına yaz. Cumartesi 23:59'dan sonra bu build'i test edeceğim:
**build sunucusuna ulaşamazsa ya da adresi bir tünel ya da kendi ağının bir adresi ise bu hafta 1 puan
kaybedeceksin.**

Pitch'indeki kişilerden (`PITCH_03.md`, 3. slayt) ya da uygulamanın bu dersi almayan diğer gerçek
kullanıcılarından en az üçü UAT'ni Cumartesi 23:59'a kadar yapar. Beş kişi iyi bir hedeftir. Uygulamayı kendi
telefonlarına mağazandan kurarlar. Kullanıcıların, uygulamanı gerçekten kullanan ve tanıdığın ya da kendin ulaştığın
gerçek kişiler olmalı. Parayla bulunan kişiler sayılmaz.

- Her kullanıcı `UAT-01`'i ve kendi iki senaryosunu yapar (§4.2: kullanıcıların 2., 3., 4. katılımcı ve böyle devam
  eder). Görevleri ver ve yardım etmeden izle; yüz yüze ya da bir görüntülü görüşmede.
- Ekran görüntülerini §4.2'deki gibi `week10/uat/` içine kaydet ve her çalıştırmayı `week10/uat_runs.json`
  dosyasına `"kind": "uat"` ve kullanıcının telefonundaki uygulamanın `version` değeriyle yaz. Katılımcı için `"outside: "` ve ardından adını ve soyadının ilk harfini yaz,
  örneğin `"outside: Ayşe Y."`. Asla bir e-posta adresi yazma.
- **Kaydın ikinci tarafı:** her kullanıcı için, sana kendi sözcükleriyle neyi denediğini ve uygulamanı kullanıp
  kullanmayacağını söyleyen mesajının ekran görüntüsünü de `week10/uat/outside-ayse-y_message.png` adıyla kaydet.
  E-posta adresini ve telefon numarasını kapat.
- Cumartesi'ye kadar `week10/uat_scenarios.json` içindeki her senaryo, gerçek kullanıcılarından en az biri
  tarafından yapılmış olmalı.

### 5.2 UAT raporu: `week10/uat_report_10.md`

UAT raporunu kendin doldur:

1. **Katılımcılar.** Kimlerin katıldığı (adları) ve uygulamayı nasıl kurdukları.
2. **Sonuçlar.** Her senaryo için bir satırı olan bir tablo: kaç kullanıcı onu yaptı, yardımla yaptı ya da
   yapamadı.
3. **Her gereksinim için karar.** Her fonksiyonel `must` gereksinimi için: kabul edildi, bir değişiklikle kabul
   edildi ya da reddedildi ve neden; kullanıcılarının yaptıklarından ve söylediklerinden.
4. **Neleri değiştirdin.** UAT'nin yol açtığı her değişiklik, commit'iyle birlikte, ya da onu neden
   değiştirmediğin.
5. **Kullanıcıların ne dedi**, kendi sözcükleriyle: sana en çok şey öğreten tek cümle.

Kullanıcılarının reddettiği ya da yalnız bir değişiklikle kabul ettiği bir gereksinim, gereksinimlerini
değiştirebilir: onu değiştirirsen değişiklik isteğini (`PROPOSAL.md` Change log'unda bir `CR-` satırı) yaz.

### 5.3 Mağaza sayfası ve S5

Uygulamanın mağazandaki sayfasını hazırla: adı, ikonu, uygulamanın en az iki gerçek ekran görüntüsü, kısa ve uzun
açıklama ve gizlilik metninin adresi. Sonra uygulamanı incelemeye gönder.

`week04/store.json` içinde S5'i kendin doldur:

```json
  "S5": {
    "date": "2026-12-05",
    "version": "1.0.2 (4)",
    "status": "in review",
    "screenshots": 3,
    "privacy_url": "https://gist.github.com/your-name/...",
    "evidence": "store_s5.png"
  }
```

- `status`, `in review`, `approved` ya da `rejected` olur. Mağaza uygulamanı reddederse istediğini düzelt ve
  yeniden gönder; yeni tarihi ve reddin nedenini S5'e yaz.
- Google Play'de kişisel bir geliştirici hesabı önce Google'ın istediği kapalı testi bitirmeli (testçilerin 14
  gün boyunca kesintisiz kayıtlı) ve üretime erişim (production access) için başvurmalı. O zaman gönderimin bu
  başvurudur; Google erişimi verdiğinde üretim sürümünü (production release) incelemeye gönder ve tarihini S5'e
  yaz.
- `evidence`, konsolunun gönderimi gösteren bir ekran görüntüsüdür ve `week04/` içine kaydedilir.
- Sunumun kalan 3 puanı için S5'in 5 Aralık Cumartesi 23:59'a kadar mağazaya ulaşmış olması gerekiyor.

### 5.4 Düzeltmeler

UAT'nin ve beta testin bulduklarını 9. haftadaki gibi düzelt: her düzeltme, listesinde hatayı ya da UAT
senaryosunu anan bir commit'tir, örneğin `- UAT-03: the bookings screen is reachable from the home screen`.

### 5.5 Belgelerin: bir kontrol listesi

- `week05/DESIGN.md` ve `week10/deployment_10.md` aynı parçaları anlatıyor.
- Her UAT senaryosu var olan bir gereksinimi anıyor ve her fonksiyonel `must` gereksiniminin bir senaryosu var.
- `PROPOSAL.md` içindeki Change log'da haftanın her değişikliği için bir satır ve her değişiklik isteği için bir
  `CR-` satırı var.
- S5 `week04/store.json` içinde ve ekran görüntüsü `week04/` içinde.

### 5.6 AI log: `week10/ai_log_10.md`

Biçim 8. ve 9. haftalarla aynı. 2 puan için her satır, cevabı nasıl kontrol ettiğini somut olarak söylemeli ve
tutulan her sonuç kendi commit'ini anmalı. Her commit'i sen yaptığın için (§5.7), satır asistanın yazdığı kodu
senin hangi commit'inle kaydettiğini ve onu nasıl kontrol ettiğini söylemeli. **AI log'u hiçbir yapay zeka yardımı olmadan
yazmalısın. Bir asistan log'da sana herhangi bir şekilde yardım ederse AI log'un 0 alacak.**

### 5.7 Commit'ler ve yeşil kontroller

Haftanın commit puanı şunları istiyor:

- **Her commit ait olduğu işleri listeler.** Mesajın ilk satırından sonra bir boş satır bırak ve commit'in ait
  olduğu işleri her biri ayrı satırda ve `- ` ile başlayarak listele: hatayı, UAT senaryosunu, gereksinimi, test
  case'i ya da bu ödevin bölümünü an. `- fix` ya da `- update` gibi bir satır sayılmaz. **Bu haftadan itibaren
  bu listesi olmayan bir commit sana commit puanını kaybettirecek.** Tek istisna ders dosyalarının commit'idir.
- **Liste commit'le uyuşur.** Satırlar, commit'in değiştirdiği dosyaları anlatmalı.
- **Bir iş için tek bir commit yeterli.**
- **İlk push'unu dersin başında yapmalısın.** Checker'ı çalıştırdıktan sonra 5 dakika içinde ders dosyalarını commit
  etmeli ve push etmelisin (§4.1); derse geç gelirsen de. GitHub'a bundan sonra ulaşan bir ilk push sana commit
  puanını kaybettirecek.
- **Asla force push yapma.** Bir force push sana o haftanın commit puanını kaybettirecek.
- **Her commit'i kendi bilgisayarının terminalinden sen yapmalısın.** Bir asistan kod yazabilir, ama senin yerine
  commit ya da push yapmamalı. **Bir araçla (bir kodlama ajanıyla ya da GitHub'ın sitesinden) yapılan bir commit sana
  haftanın commit puanını kaybettirecek.** `student.json` dosyandaki bilgisayarlardan başka bir bilgisayardan
  yapılan bir commit sayılmaz.

**Öneri (puan kaybettirmez):** bir commit en fazla bir yeni ekran ve en fazla bir yeni route eklemeli.

On ders testi ve `"run": "server"` olan her test case'in testleri GitHub'da yeşil kalmalı.
`.github/workflows/check.yml` ya da `.github/check_deliverables.py` dosyasını asla değiştirme.

### 5.8 Dağıtım diyagramı: `week10/deployment_10.md`

Ürününün her parçasının nerede çalıştığını, her bağlantı için protokolüyle birlikte bir okla Mermaid'de çiz:

```mermaid
flowchart LR
  phone["Phone: the app<br/>(from Google Play)"] -->|HTTPS, JSON| server["Server: FastAPI<br/>(Render)"]
  server --> db[("Database: SQLite<br/>on the server's disk")]
  server -->|HTTPS| llm["LLM API: Gemini"]
  server -->|SMTP| mail["E-mail service: Brevo"]
  store["Google Play"] -.->|installs| phone
```

Kullandığın gerçek barındırma yerini (host), veritabanını, LLM API'sini ve e-posta servisini adlandır. Diyagramın
altına her düğüm için orada neyin çalıştığını bir cümleyle ve LLM API anahtarının nerede tutulduğunu yaz.

---

© 2026 Prof. Dr. Vedat COŞKUN. Tüm hakları saklıdır. Bu belge AIASD dersinin (İstanbul Atlas Üniversitesi, Güz 2026)
ders materyalidir ve derse kayıtlı öğrencilere yalnızca derste kullanılmak üzere verilmiştir. Yazılı izin olmadan
kopyalanamaz, paylaşılamaz ve yayımlanamaz. Bu belgeyi, bu derste yaptığın çalışma için yapay zeka asistanına verebilirsin. Bu not
belgenin kendisini kapsar, senin yaptığın çalışmayı kapsamaz.
