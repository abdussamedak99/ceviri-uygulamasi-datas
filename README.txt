Bu klasör Cloudflare Pages / GitHub Pages gibi statik hosting'e yüklenecek herkese açık JSON verileri içindir.

Nasıl kullanılır:
1) Proje klasöründe PUBLIC_DATA_JSON_OLUSTUR.bat dosyasını çalıştır.
2) Oluşan public-data klasörünü Cloudflare Pages'e yükle.
3) nexus-config.js içindeki PUBLIC_DATA_BASE_URL alanını şu tarz yap:
   https://senin-projen.pages.dev/public-data
4) USE_PUBLIC_DATA değerini true yap.

Gizli bilgi koyma. Bu dosyalar herkese açık olur.
