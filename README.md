## GİT VCS(Version Control System)

Normal şartlar altında lokalde çalışır.

.git klasörüne sahip bir projede yapılan güncelleme, aynı .git klasörüne sahip başka bir projeye YANSIMAZ.

Projenin lokalde kalması ekip çalışmasını kötü etkiler çünkü herkes yeni bir commit(sürüm) ekledikten sonra projenin .git klasörünü diğerleriyle paylaşmak zorunda kalır.

## GİTHUB Bulut Sistemi

Git projelerinin depolanması ve ekip halinde çalışılan projelerin daha sağlıklı güncellenebilmesi için uzun süre boyunca bir bulut sisteme ihtiyaç duyuldu. 

Github platformu ortaya çıktı.

Linus Torvarlds (Linux geliştiricisi) tarafından oluşturuldu.

Git ortak versiyon kontrol sistemi, Github bu versiyon kontrol sistemini kullanan projelrerşn saklandığı bir bulut ssitemi ve web sitesidir.

Git eşsizken Github'ın alternatifleri vardır:

>Gitlab
>BitBucket

## REMOTE vs LOCAL

Pcde "git init" ile oluşturulan projeler LOKALDİR.

lokaldaki Git ile internetteki Github arasında bir UZAK BAĞLANTI ihtiyacı duyarız. 

Uzak bağlantıları yöneten git komutu "git remote"

"origin" lakabıyla bir URL belirlememizi sağlayıp her seferinde linki kopyalayıp yapıştır yapmaktan bizi kurtaran komut:

buradaki "origin" sadece bu projedekidir. Şuan bulunduğumuz git 
projesinin hangi linke yükleneceğini temsil eder.

Her projenin ayrı bir origini(reposu) olduğu için proje başına bu komutu 1 kere çalıtırmak yeterli olur.

>git remote add origin <URL>

origini değiştirmek için, üstteki kodun "add" komutunu "set-url" olarak değiştirmek yeterlidir.

add => ilk kez eklemek için
set-url => sonradan update etmek için


push => yereldeki dosyaların ve versiyonların uzağa (buluta. remot'a) gönderilmesini temsil eder.

>git push -u origin main 


