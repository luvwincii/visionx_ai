# VisionX: münsiflər üçün sual-cavab (60 sual)

Qısa cavab verin: 1–3 cümlə. Bilmədiyiniz şeyi uydurmayın. "Bunu pilotda ölçəcəyik" demək zəiflik deyil, dürüstlükdür.

**[ƏMİN OLUN]** işarəsi olan yerləri təqdimatdan əvvəl komandada dəqiqləşdirin.

---

## A. Problem və bazar

**1. Bu problem həqiqətən varmı? Fermerlər bunu sizə deyib?**
Qarabağda yeni sahələr salınır, aqronom isə azdır. Problem kiçik bir yerdə başlayır, onu gec görürlər və bütün sahəni dərmanlayırlar. [ƏMİN OLUN: danışdığınız fermer və ya aqroparkın sayını deyin, məsələn "N fermerlə danışdıq".]

**2. Niyə Qarabağdan başlayırsınız?**
Orada 215 min hektar əkin var və kənd təsərrüfatı sıfırdan qurulur. Yeni təsərrüfatlar köhnə vərdişlərlə bağlı deyil, texnologiyanı ilk gündən qəbul edir. Dövlət də ağıllı texnologiyalar üçün dəstək hazırlayır.

**3. Bazarınız nə qədərdir?**
Azərbaycanda 1,5 milyon hektar əkin var. Hektar başına 5 manat abunə ilə bu, ildə ~7,5 milyon manatlıq bazardır, Qarabağda isə ~1,1 milyon. Dron paketi və xidmət bundan əlavədir.

**4. Bu bazar kiçik deyilmi?**
Yalnız abunəni sayanda kiçikdir. Dron paketi, xidmət və gələcəkdə sığorta, bank hesabatları əlavə gəlir verir. Azərbaycandan sonra oxşar kiçik təsərrüfatlı ölkələrə çıxmaq mümkündür.

**5. Rəqəmləri haradan götürmüsünüz?**
Sahə rəqəmləri Dövlət Statistika Komitəsinindir (2024 nəşri, 2023 məlumatı). Bazar həcmi bizim hesablamamızdır: sahə × 5 ₼/ha.

**6. Fermer pul ödəməyə hazırdırmı?**
Bunu pilotda yoxlayacağıq. Ona görə ilk mövsüm analiz pulsuzdur. 100 ha-lıq təsərrüfat üçün abunə ildə cəmi 500 manatdır, bu da bir dəfəlik artıq dərmanlamadan ucuzdur.

**7. Sizin ilk müştəriniz kimdir?**
Aqroparklar və orta təsərrüfatlar (50+ ha). Onların texnologiyaya büdcəsi var, itkisi də böyükdür. Kiçik fermerlərə dron xidməti təklif edirik.

**8. Fermerlər texnologiyadan istifadə edə biləcəkmi?**
Tətbiq azərbaycancadır, heç nə yükləmək lazım deyil, nəticə rəng ilə göstərilir: yaşıl, sarı, qırmızı. Dron paketinə 1 günlük təlim daxildir. Dron almaq istəməyən fermer üçün uçuşu biz edirik.

## B. Məhsul və texnologiya

**9. VisionX tam olaraq nə edir?**
Dron və ya telefon şəklini sağlamlıq xəritəsinə çevirir, problemli zonanı göstərir və səbəbini deyir: quruma, alaq, su, qida çatışmazlığı, əkin boşluğu. Telefonla çəkilmiş yarpaqda isə xəstəliyi tanıyır.

**10. Hansı dron lazımdır?**
Adi, ucuz RGB dron, DJI Mini sinfi. Multispektral kamera lazım deyil.

**11. Multispektral olmadan adi kamera kifayət edirmi?**
Problemin yerini tapmaq və səbəbini müəyyən etmək üçün AI adi rəngli şəkildən istifadə edir. Multispektral daha erkən stressi görə bilər, amma 4–5 dəfə bahadır və səbəbi demir. Biz qiymətə görə RGB-ni seçdik.

**12. İnternet olmayan sahədə işləyirmi?**
Bəli. AI modelləri telefonun özündə işləyir, şəkil serverə göndərilmir. Model ilk dəfə yükləndikdən sonra internet lazım deyil.

**13. Analiz nə qədər çəkir?**
Bir şəkil telefonda təxminən 5 saniyəyə analiz olunur.

**14. Hansı bitkiləri tanıyır?**
Yarpaq modeli 15 bitki üzrə 48 diaqnozu tanıyır, pambıq və üzüm də daxildir. Növbəti addım buğda modelidir.

**15. Hansı AI modellərindən istifadə edirsiniz?**
Yarpaq üçün DINOv2 əsaslı model, dron şəkli üçün SegFormer seqmentasiya modeli. Hər ikisini özümüz öyrətdik və telefonda işləyəcək qədər kiçiltdik.

**16. Modeli özünüz yaratmısınız, yoxsa hazır modeldir?**
Açıq əsas modellərdən başladıq və onları öz datamızla öyrətdik. Hazır açıq modellər eyni sahə şəkillərində 39%-ə qədər nəticə verdi, buna görə öz modelimizi qurduq.

**17. AI köməkçi nədir?**
Nəticə ekranında fermer sual verir, məsələn "hansı zonaya birinci gedim?", köməkçi isə azərbaycanca cavab verir. Gemini modeli üzərində işləyir.

**18. Məlumat təhlükəsizliyi necədir? Fermerin şəkilləri hara gedir?**
Şəkil telefondan çıxmır, analiz cihazda aparılır. AI köməkçiyə yalnız yazılan sual və nəticənin qısa təsviri gedir.

## C. Dəqiqlik və sübut (ən çətin hissə)

**19. 85% dəqiqlik nə deməkdir?**
Yarpaq modeli real sahə şəkillərində 100 haldan 85-də düzgün diaqnoz qoyur. Test PlantDoc dəsti ilə aparılıb: fermerlərin sahədə çəkdiyi 637 şəkil.

**20. 0,68 IoU nə deməkdir?**
Modelin işarələdiyi problem zonasının həqiqi zona ilə nə qədər üst-üstə düşdüyünü göstərir. 1,0 tam üst-üstə düşmə deməkdir. Bu tip tapşırıqda 0,6-dan yuxarı yaxşı nəticə sayılır.

**21. Yeni modeli niyə canlı göstərmirsiniz?**
Yeni modelin nəticəsini ölçmüşük, amma hələ tətbiqə yükləməmişik. Saytdakı demo əvvəlki versiya ilə işləyir. [ƏMİN OLUN: niyə yükləmədiyinizi bir cümlə ilə necə deyəcəyinizi komandada razılaşdırın.]

**22. Bu rəqəmləri kim yoxlayıb? Müstəqil test varmı?**
Test şəkilləri öyrətmədə istifadə olunmayıb, açıq test dəstləridir, hər kəs təkrarlaya bilər. Müstəqil yoxlama pilotda olacaq. Pilotdan sonra modeli Azərbaycan sahələrində ölçüb nəticəni açıqlayacağıq.

**23. Azərbaycan sahələrində yoxlamısınız?**
Hələ yox. Bu, bizim əsas növbəti addımımızdır. Aqrar İnnovasiya Mərkəzi Azərbaycan datasını bizimlə paylaşmağa razılaşıb. [ƏMİN OLUN: rəsmi adı.]

**24. Model ABŞ şəkillərində öyrədilib, burada işləyəcəkmi?**
Bu ən böyük riskimizdir və onu açıq deyirik. Bitkilərin xəstəlik və stress əlamətləri ölkədən asılı olmayaraq oxşardır, amma torpaq, işıq və sortlar fərqlidir. Yerli şəkillərlə yenidən öyrətmək pilotun əsas məqsədidir.

**25. Model səhv etsə nə olur?**
Model əmin olmayanda bunu göstərir və alternativ diaqnozlar verir. Qırmızı zona "burada problem var, yerində baxın" deməkdir, avtomatik dərmanlama qərarı deyil. Son qərarı fermer verir.

**26. 15% səhv çox deyilmi?**
Bu gün fermer çox vaxt problemi heç görmür və ya gec görür. 85% düzgün erkən xəbərdarlıq heç olmamasından xeyli yaxşıdır. Üstəlik doğru cavab ilk üç diaqnoz arasında daha yüksək faizlə olur.

**27. Model səhv diaqnoz qoysa, cavabdehlik kimdədir?**
Biz tövsiyə sistemiyik, aqronomu əvəz etmirik. Tətbiq hər dəfə "zonanı yerində yoxlayın" deyir. Gələcəkdə əminlik aşağı olanda "aqronoma göndər" funksiyası əlavə edəcəyik.

**28. Datanız kimindir? Lisenziya problemi yoxdurmu?**
Dron modeli Agriculture-Vision datası ilə öyrədilib. Onun lisenziyası qeyri-kommersiyadır, bu da bizim üçün tədqiqat mərhələsində uyğundur. Kommersiya mərhələsində modeli öz datamız və Azərbaycan datası ilə yenidən öyrədəcəyik. Bu da pilot planının bir hissəsidir.

## D. Rəqabət

**29. Rəqibləriniz kimlərdir?**
Peyk xidmətləri (məs. EOS Crop Monitoring), multispektral dron həlləri, xarici AI platformaları (Taranis, Plantix) və aqronom səfərləri.

**30. Plantix kimi pulsuz tətbiqlər var, siz niyə lazımsınız?**
Plantix yalnız yarpaq şəklinə baxır. Biz bütün sahəni dronla göstəririk, problemli zonanı tapırıq və azərbaycanca, internetsiz işləyirik.

**31. Peyk daha ucuz deyilmi?**
Peyk ucuzdur, amma günlərlə gecikir, buludlu havada işləmir və kiçik problemləri görmür. Dron santimetr səviyyəsində detal verir və istədiyiniz gün uçur.

**32. DJI və ya böyük şirkət bunu etsə nə olacaq?**
Böyük şirkətlər iri təsərrüfatlara və bahalı avadanlığa fokuslanır. Bizim üstünlüyümüz yerli dil, ucuz avadanlıq, Qarabağ şəraiti və fermerlə birbaşa əlaqədir.

**33. Rəqabət üstünlüyünüzü necə qoruyacaqsınız?**
Yerli data. Hər pilot mövsümü Azərbaycan sahələrindən etiketlənmiş şəkil toplayır. Bu data başqasında yoxdur və model zamanla daha da dəqiqləşir.

**34. Bunu başqası asanlıqla kopyalaya bilməzmi?**
Tətbiqi kopyalamaq olar. Yerli datanı, aqroparklarla əlaqəni və fermerlərin etibarını kopyalamaq çətindir.

## E. Biznes modeli və maliyyə

**35. Necə pul qazanırsınız?**
Üç yolla:
- dron paketi (2 500 ₼, birdəfəlik);
- mövsümlük abunə (5 ₼/ha, ikinci ildən);
- dron xidməti (15 ₼/ha, dron almayan fermerlər üçün).

**36. Dron paketində nə qədər qazanırsınız?**
Dron təxminən 2 000 manata başa gəlir, qalanı quraşdırma və təlimdir. [ƏMİN OLUN: dronun Azərbaycandakı real qiyməti (gömrük, ƏDV ilə). Qiymət dəyişsə, paket qiyməti də dəyişəcək.]

**37. Əsas gəliriniz hansıdır?**
Uzunmüddətli dövrdə abunə, çünki hər mövsüm təkrarlanır. Başlanğıcda dron paketi nağd pul gətirir.

**38. Niyə hektar başına cəmi 5 manat?**
Fermer üçün asan qərar olsun deyə. 100 ha-lıq təsərrüfat ildə 500 manat ödəyir. Bu, bir dəfəlik artıq dərmanlamadan azdır.

**39. Müştəri əldə etmə xərciniz nədir?**
Hələ dəqiq ölçməmişik. İlk müştəriləri aqroparklar və Aqrar İnnovasiya Mərkəzi vasitəsilə, birbaşa görüşlərlə qazanırıq. Pilotdan sonra real rəqəmimiz olacaq.

**40. Nə vaxt mənfəətə çıxırsınız?**
Dəqiq rəqəm pilotdan sonra olacaq. Xərclərimiz azdır: server xərci minimaldır, çünki analiz telefonda gedir, avadanlıq isə ucuzdur.

**41. 3 ildə hədəfiniz nədir?**
75 min hektar, Azərbaycan əkin sahələrinin ~5%-i. Bu, yalnız abunədən ildə ~375 min manat deməkdir.

**42. Bu hədəf realdırmı?**
Ambisiyalıdır. Bir dron mövsümdə 600–1 000 ha əhatə edir, yəni təxminən 75–125 dron lazımdır. Hər aqropark özü bir neçə yüz hektardır.

## F. Təklif (investisiya)

**43. Nə istəyirsiniz?**
Bir pilot mövsümü: 8 000 manat, Qarabağda 300 hektar, 4 fermer və 1 aqropark. Bir də aqroparklar və Kənd Təsərrüfatı Nazirliyi ilə əlaqə.

**44. 8 000 manat nəyə xərclənəcək?**
Dron dəstləri, yerli şəkillərin toplanması və etiketlənməsi, sahə səfərləri, server. [ƏMİN OLUN: 8 000-in dəqiq bölgüsü. Əvvəlki 12 000-lik planda bölgü belə idi: dronlar ~4 000, data 3 000, səfərlər 3 000, server 2 000.]

**45. Pilotun uğurunu necə ölçəcəksiniz?**
Üç rəqəmlə:
- Azərbaycan sahələrində model dəqiqliyi;
- problemin nə qədər tez tapıldığı;
- fermerin dərmana nə qədər qənaət etdiyi.

Bir də fermerlərin pulsuz mövsümdən sonra ödəməyə razı olub-olmadığı.

**46. Pilot uğursuz olsa nə edəcəksiniz?**
Səbəbini öyrənəcəyik: model dəqiqliyi, istifadə rahatlığı və ya qiymət. Lazım olsa, fokusu dəyişəcəyik. Məsələn, yalnız yarpaq diaqnozu və ya yalnız aqroparklar.

**47. Niyə bu qədər az pul istəyirsiniz?**
Çünki əvvəl sübut etmək istəyirik. Kiçik, ölçülə bilən pilot riski azaldır. Nəticə olandan sonra böyük investisiya istəmək daha düzgündür.

**48. Növbəti raundda nə qədər lazım olacaq?**
Pilotun nəticələrindən asılıdır. [ƏMİN OLUN: istəsəniz təxmini rəqəm hazırlayın, yoxsa "pilotdan sonra dəqiqləşəcək" deyin.]

## G. Komanda

**49. Komandanız kimlərdir?**
Elxan AI tərəfinə, İnci layihənin idarəsinə, Əli biznesə baxır.

**50. Siz tələbəsiniz, bunu tam zamanlı edəcəksinizmi?**
[ƏMİN OLUN: dürüst cavab verin, məsələn "Pilot mövsümündə həftədə X saat ayırırıq".]

**51. Kənd təsərrüfatı təcrübəniz varmı? Aqronomunuz kimdir?**
Bu bizim zəif tərəfimizdir və onu bilirik. Ona görə Aqrar İnnovasiya Mərkəzi ilə işləyirik. Pilotda aqronom məsləhətçi cəlb edəcəyik. [ƏMİN OLUN: məsləhətçi varsa adını çəkin.]

**52. Komandada niyə hardware və ya dron mütəxəssisi yoxdur?**
Biz hazır, ucuz dron istifadə edirik, dron hazırlamırıq. Əsas iş proqram və AI-dadır. Dron xidməti genişlənəndə operator cəlb edəcəyik.

**53. Bu layihəyə nə qədər vaxt sərf etmisiniz?**
[ƏMİN OLUN: dəqiq müddəti deyin.] Bu müddətdə sayt, tətbiq, iki AI modeli və AI köməkçi hazırlamışıq.

## H. Risklər və hüquqi məsələlər

**54. Azərbaycanda dron uçurmaq üçün icazə lazımdırmı?**
Bəli, dron uçuşları qaydalarla tənzimlənir. [ƏMİN OLUN: icazə proseduru haqqında məlumat alın.] Pilotdan əvvəl bütün icazələri alacağıq.

**55. Qarabağda mina təhlükəsi var, dron uçuşları necə olacaq?**
Yalnız minadan təmizlənmiş və əkin üçün istifadə olunan sahələrdə işləyəcəyik. Dronun üstünlüyü də budur: sahəyə piyada girmədən yuxarıdan baxmaq olur.

**56. Ən böyük riskiniz nədir?**
Modelin Azərbaycan şəraitində dəqiqliyi. Bunu yerli datayla və pilotla yoxlayırıq.

**57. Hava şəraiti (külək, yağış) problem deyilmi?**
Ucuz dronlar güclü küləkdə uça bilmir. Mövsümdə hər 2 həftədə bir uçuşu planlaşdırırıq. Hava pis olanda uçuşu bir-iki gün sürüşdürmək kifayətdir.

**58. Fermerin datası kimə məxsusdur?**
Fermerin. Analiz telefonda gedir. Modeli yaxşılaşdırmaq üçün şəkil yalnız fermerin razılığı ilə istifadə olunacaq.

## I. Gələcək

**59. 5 ildən sonra VisionX harada olacaq?**
Azərbaycanda aparıcı sahə monitorinqi platforması: dron, telefon və AI ilə. Sığorta və banklar üçün sahə hesabatları və qonşu ölkələrə çıxış.

**60. Növbəti funksiyalarınız hansılardır?**
- buğda modeli;
- iki uçuşu müqayisə edib "bu zona pisləşir" xəbərdarlığı;
- çiləyici dron üçün xəritə: yalnız problemli yerə dərman;
- WhatsApp ilə şəkil göndərmək.

## J. Çətin "tələ" suallar

**61. Niyə sizə inanmalıyıq? Heç bir müştəriniz yoxdur.**
Haqlısınız, hələ ödəyən müştərimiz yoxdur. Bizdə işləyən məhsul, ölçülmüş nəticələr, Aqrar İnnovasiya Mərkəzi ilə data razılaşması və aydın pilot planı var. Bizdən istədiyimiz də böyük pul yox, sübut etmək şansıdır. [ƏMİN OLUN: inkubasiya proqramına qəbulu da əlavə edin.]

**62. Bu sadəcə məktəb layihəsi deyilmi?**
Xeyr. Canlı sayt və tətbiq işləyir, iki öyrədilmiş AI modeli var, biznes modeli və pilot planı hazırdır. Növbəti addım real sahədə sınaqdır.

**63. Əgər sizə pul verməsək, nə edəcəksiniz?**
Davam edəcəyik. Qrantlara və inkubasiya proqramlarına müraciət edəcəyik, kiçik pilotu öz imkanımızla başlayacağıq. Sizin dəstəyiniz sadəcə yolu sürətləndirər.

**64. Bir cümlə ilə: niyə VisionX?**
Ucuz dron və telefonla fermerə problemin yerini və səbəbini göstəririk, azərbaycanca və internetsiz.

---

## Ümumi məsləhətlər
- **Bilmirsinizsə, uydurmayın:** "Yaxşı sualdır, bunu pilotda ölçəcəyik" deyin.
- **Rəqəmləri əzbər bilin:** 85%, 0,68, 76%, 215 min ha, 1,5 mln ha, 2 500 ₼, 5 ₼/ha, 15 ₼/ha, 8 000 ₼, 300 ha.
- **Bir nəfər cavab versin:** sualı kimin cavablandıracağını əvvəlcədən bölün. Məsələn, texniki sualları Elxan, biznes suallarını Əli, plan və pilot suallarını İnci cavablandırsın.
- **Mübahisə etməyin:** tənqidi qəbul edin və cavabı həll yolu ilə bitirin.
