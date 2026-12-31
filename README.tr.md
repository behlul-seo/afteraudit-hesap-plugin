# Claude Code için AfterAudit (hesaplı)

[English](README.md)

AfterAudit projeleriniz Claude Code'un içinde: bir görevi ve kanıtını okuyun, düzeltmeyi onayınızla kendi deponuzda uygulayın, sonucu
bir sonraki tarama ölçsün. Hesap istemeyen ücretsiz kontrol ayrı bir eklentide:
[behlul-seo/afteraudit-plugin](https://github.com/behlul-seo/afteraudit-plugin).

## Gerekenler

Ücretli planda ([Radar ya da Pro](https://afteraudit.com/tr/fiyatlar)) bir AfterAudit hesabı, en az bir proje ve Claude Code.

Düzeltme görevleri ve tarama kanıtı bitmiş bir site taramasından gelir. Taramayı AfterAudit'te siz başlatırsınız. Radar'da
her site için bir kez, en fazla 25 sayfalık küçük bir tarama var; tam ve yinelenen tarama Pro planında.

## Kurulum

```bash
claude plugin install afteraudit-hesap --marketplace behlul-seo/afteraudit-hesap-plugin
```

`--marketplace` için Claude Code 2.1.292 ya da daha yenisi gerekir. Claude Code içinden kurmak isterseniz önce
`/plugin marketplace add behlul-seo/afteraudit-hesap-plugin`, sonra `/plugin install afteraudit-hesap@afteraudit-hesap` yazın.

Ardından hesabınıza bağlayın:

1. Claude Code'u sitenizin dosyalarının olduğu klasörde açın (açıksa kapatıp yeniden açın), `/mcp` yazın, `afteraudit-hesap` satırını seçip
   giriş yapın
2. Açılan AfterAudit sayfasında projeleri ve izinleri seçip izin verin
3. Claude Code'a dönüp `/afteraudit-hesap:gunaydin` yazın: günün özetini gösterir, hiçbir şeyi değiştirmez

Yalnız bağlantıyı isterseniz: `claude mcp add --transport http --scope user afteraudit-hesap https://mcp.afteraudit.com/hesap`

Bu bağlantıyı daha önce tek başına eklediyseniz önce `claude mcp remove afteraudit-hesap` ile kaldırın. Dururken Claude Code eklentinin kendi
bağlantısı yerine onu kullanır.

AfterAudit, Claude hesabınızı istemez ve görmez. Bağlantıyı https://app.afteraudit.com/projects/connections sayfasından istediğiniz an
kesebilirsiniz.

## Beceriler

| Beceri                                            | Ne yapar                                                                                         |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `/afteraudit-hesap:projeyi-devral`                | Asistanınızın hiç görmediği projeyi devralır: bilinenler, plan, sonra tek tek işler              |
| `/afteraudit-hesap:gunaydin`                      | Günün özeti: en çok üç düzeltme ve eski düzeltmelerin durumu                                     |
| `/afteraudit-hesap:gorev-uygula <görev anahtarı>` | Tek görev: kanıt, plan, onayınız, düzenleme, kontrol ve isterseniz taslak pull request           |
| `/afteraudit-hesap:kart-uygula <kart no>`         | Tek kart: aynı güvenli adımlar; araştırma isteyen kartta hiçbir şey değiştirmez, bulduğunu yazar |
| `/afteraudit-hesap:dogrula <görev anahtarı>`      | Yayına aldığınız düzeltme son taramada tutmuş mu                                                 |
| `/afteraudit-hesap:yayin-sonrasi`                 | Yayından sonra son taramada ne değişti, ne bozuldu; karşılaştıracak tarama yoksa bunu söyler     |
| `/afteraudit-hesap:yonetici-ozeti`                | Yöneticiniz için kısa durum özeti                                                                |

AfterAudit'in Flu ekranında hazırladığınız paketin ayrı becerisi yok: "Flu paketimi uygula" yazın, `gorev-uygula` paketi izler.

## Araçlar

| Araç                     | İzin           |                                                                                                         |
| ------------------------ | -------------- | ------------------------------------------------------------------------------------------------------- |
| `projeler`               | `proje:oku`    | bağlantının projeleri                                                                                   |
| `bu_hafta`               | `gorev:oku`    | bütün projelerinizin son yedi günü, en acili önce                                                       |
| `proje_devri`            | `proje:oku`    | projenin tamamı tek cevapta; her bölüm kendi izniyle gelir                                              |
| `gunluk_ozet`            | `gorev:oku`    | günün özeti                                                                                             |
| `islerim`                | `gorev:oku`    | düzeltme görevleri ve durumları                                                                         |
| `gorev`                  | `gorev:oku`    | bir görevin kanıt dosyası                                                                               |
| `url_kaniti`             | `kanit:oku`    | taramanın bir adres için sakladıkları                                                                   |
| `sinyaller`              | `kanit:oku`    | fırsat sinyalleri                                                                                       |
| `kanit_ara`              | `kanit:oku`    | taramadaki adreslerde ve bulgularda arama                                                               |
| `tarama_degisiklikleri`  | `kanit:oku`    | son taramada bir öncekine göre ne değişti                                                               |
| `dizin_durumu`           | `kanit:oku`    | dizine giremeyen adresler ve nedeni; Google'ın cevabı yalnız `gsc:oku` ile                              |
| `site_haritalari`        | `kanit:oku`    | site haritaları ve robots.txt; Google'ın cevabı yalnız `gsc:oku` ile                                    |
| `sayfa_listeleri`        | `kanit:oku`    | taramanın listeleri: başlık, H1, görsel, bağlantı, yönlendirme, yapılandırılmış veri, JavaScript        |
| `site_mimarisi`          | `kanit:oku`    | bölümler, derinlik, en az bağlantı alan sayfalar; yetim adaylar yalnız tam taramada                     |
| `site_hizi`              | `kanit:oku`    | gerçek ziyaretçilerle hız (Core Web Vitals); sayfa sayfa yalnız `gsc:oku` ile                           |
| `yapay_zeka_gorunurlugu` | `kanit:oku`    | robots.txt'nin kapattığı yapay zeka robotları; Google'ın yapay zeka tıklamaları yalnız `gsc:oku` ile    |
| `kartlar`                | `kanit:oku`    | açık kartlar: ne bulundu, ne yapılacak (yalnız proje sahibi)                                            |
| `kart`                   | `kanit:oku`    | tek kart iş olarak: adresler, bugün ve öneri, aynı kalacaklar, bilinmeyenler, kanıt                     |
| `is_sonuclari`           | `gorev:oku`    | yapılan işlerin sonucu; tıklama kısmı yalnız `gsc:oku` ile                                              |
| `flu_paketi`             | `gorev:oku`    | Flu paketiniz: Radar'da sayfa sayfa, Pro'da bütün site için de (yalnız proje sahibi)                    |
| `arama_verisi`           | `gsc:oku`      | görev başına Search Console kanıtımız ve ona dayanan sinyaller                                          |
| `baglanti_plani`         | `gsc:oku`      | eklenmeye hazır iç bağlantılar ve onayladığınız listeler                                                |
| `yenileme_plani`         | `gsc:oku`      | Google'da ikinci sayfada çıkan sayfalarınız ve dört yenileme adımı                                      |
| `beyan_et`               | `gorev:beyan`  | bir görevi düzeltildi diye işaretlemek (yalnız proje sahibi)                                            |
| `yeniden_kontrol_iste`   | `kontrol:iste` | düzeltmeyi son taramayla karşılaştırmak (yalnız proje sahibi)                                           |
| `not_birak`              | `is:bildir`    | bir göreve ya da karta not bırakmak (yalnız proje sahibi)                                               |
| `kart_karari`            | `is:bildir`    | karttaki kararınızı iletmek: sonraya bırak, bize uymuyor; ya da uygulandı işareti (yalnız proje sahibi) |

`null` bilinmiyor demektir, sıfır demek değildir.

## Veriniz

Seçtiğiniz projelerin görev ve tarama verisi, bağladığınız uygulamaya ve onu sunan şirkete gider (Claude Code için Anthropic). O şirket
veriyi kendi koşullarına göre işler.

Search Console verisi AfterAudit'ten yalnız `gsc:oku` izniyle çıkar: kendi araçlarında, ona dayanan kartlarda ve Flu adımlarında, yapılan işlerin
tıklama sonucunda ve yukarıda "yalnız `gsc:oku` ile" yazan yerlerde. İzin kutusu işaretsiz gelir; veri yalnız sahibi olduğunuz, Google hesabını da kendiniz bağladığınız projede gelir.

Başka bir Search Console aracı kullanıyorsanız bırakmayın: ham sayıları ona, görevi, kanıtını ve düzeltmeden sonra ne olduğunu AfterAudit'e
sorun. Aynı sayfa için iki araç farklı sayı gösterebilir, çünkü bizimkiler belirli bir dönem için saklanmış sayılardır; yalnız aynı tarihleri
karşılaştırın. İki aracın sayılarını toplamayın.

Not ve kart kararı yalnız `is:bildir` izniyle yazılır; onun kutusu da işaretsiz gelir. Tarihi ve uygulamanın adıyla AfterAudit projenizde
durur, projeye erişimi olan herkes görür. Notu silebilir, işareti geri alabilirsiniz.

Ayrıntı [gizlilik politikasında](https://afteraudit.com/tr/yasal/gizlilik-politikasi).

## Sınırlar

Günlük çağrı sayısı Radar'da 300, Pro'da 1.000; sayaç UTC gece yarısı sıfırlanır. AfterAudit sitenize hiçbir şey yazmaz. Düzenlemeyi Claude
Code kendi deponuzda, siz onayladıktan sonra yapar.

Lisans MIT.
