# Oyun Kutum — Yasal Web & Destek Sitesi (`Xessp.github.io`)

Bu klasör, Google Play Console, Apple App Store Connect ve AdMob doğrulamaları için gereken tüm statik HTML dosyalarını içerir.

## Yayınlama Adımları (`Xessp.github.io`)
1. GitHub'da **`Xessp.github.io`** adında boş bir **public** repo oluşturun.
2. Bu klasörün içindeki tüm dosyaları (`index.html`, `privacy.html`, `support.html`, `delete-account.html`, `app-ads.txt`) o reponun ana dizinine (`main` dalı) yükleyin/push edin.
3. GitHub Repo **Settings → Pages** altında yayının `https://xessp.github.io/` adresinde aktif olduğunu doğrulayın:
   - Gizlilik Politikası: `https://xessp.github.io/privacy.html`
   - Destek URL'i: `https://xessp.github.io/support.html`
   - Hesap / Veri Silme URL'i: `https://xessp.github.io/delete-account.html`
   - AdMob Doğrulama: `https://xessp.github.io/app-ads.txt`

## `yalmangames.com` Alan Adını Bağlama (İsteğe Bağlı)
1. Bu dosyaların yanına içeriği yalnızca `yalmangames.com` olan bir `CNAME` dosyası ekleyin.
2. Domain DNS panelinde `@` için GitHub Pages `A` kayıtlarını ve `www` için `Xessp.github.io` `CNAME` kaydını tanımlayın.
3. Oyun kodundaki linkleri `Assets/_Project/Core/Runtime/Config/LegalConfig.cs` içinden güncelleyin.
