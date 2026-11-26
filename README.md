# GelidonyaCMS sürümleri

Bu depoda GelidonyaCMS'in kuruluma hazır sürüm paketleri ve imzalı sürüm akışı bulunur. Kaynak kod ayrı bir depodadır.

## Kurulum

1. [Son sürümü](https://github.com/setustu/gelidonyacms-releases/releases/latest) açın. Sunucunuza uyan arşivi indirin; Linux sunucular için `gelidonya-<sürüm>-linux-x64.tar.gz`.
2. Arşivi sunucuda açın: `tar -xzf gelidonya-<sürüm>-linux-x64.tar.gz`. İçinden `gelidonya/` klasörü çıkar.
3. PostgreSQL bağlantısını verin. Bunu ortam değişkeniyle ya da `gelidonya/.env` dosyasıyla yapabilirsiniz:

   ```
   DATABASE_URL=postgresql://kullanici:parola@sunucu:5432/veritabani
   ```

4. Sunucuyu başlatın: `node gelidonya.mjs`. Node.js 26.13.1 ya da yenisi gerekir. Hosting panelinde (cPanel ya da Plesk "Node.js App") başlangıç dosyası olarak `gelidonya.mjs` seçilir.
5. Tarayıcıda `alanadiniz.com/admin` adresini açın. Kurulum sihirbazı site adını, alan adını ve yönetici hesabını sorar.

Veritabanı tabloları ilk açılışta kendiliğinden kurulur. Yüklenen dosyalar `storage/` klasöründe, şifreleme anahtarları `.gelidonya/` klasöründe durur. İkisini de düzenli yedekleyin.

## Güncelleme

Güncelleme panelden yapılır: **Sistem → Güncelleme**. Bu ekranı yalnızca kurulum yöneticisi görür.

Panel yeni sürümü bulunca önce bir etki raporu gösterir. Onay verdiğinizde her sitenin yedeği alınır ve paket indirilip doğrulanır. Ardından sunucu yeni sürümle yeniden başlar. Yeni sürüm açılamazsa önceki sürüme kendiliğinden dönülür.

## Doğrulama

`feed.json` dosyası her sürümü, paketin adresini, boyutunu ve sha256 özetini listeler. `feed.json.sig` ise bu dosyanın Ed25519 imzasıdır. Kurulumlar imzayı, programla birlikte gelen açık anahtarla doğrular. İmzası tutmayan akış ya da özeti tutmayan paket kullanılmaz.
