# Konvoy — canlı takip sayfası

Bu depo **tek bir HTML dosyası** barındırıyor: motosiklet uygulaması
[Konvoy](https://github.com/tarikcayan76/New-Projects)'un "canlı takip"
özelliğinin izleyici sayfası.

Sürücü uygulamadan süreli bir bağlantı üretir ve yakınına gönderir; o kişi
uygulama kurmadan, tarayıcıdan sürücünün anlık konumunu haritada görür.

    https://tarikcayan76.github.io/konvoy-takip/#<jeton>

## Neden ayrı ve neden public bir depo?

Sayfa önce Supabase'den sunuluyordu — hem Storage'dan hem Edge Function'dan
denendi, **ikisi de olmadı**. Supabase `*.supabase.co` üzerinden dönen her
yanıtın `Content-Type`'ını `text/plain`e çevirip
`Content-Security-Policy: default-src 'none'; sandbox` ekliyor (kendi alan
adları üzerinden oltalama/XSS sayfası yayınlanmasın diye). Sonuç: tarayıcı
HTML'i çalıştırmıyor, kaynak kodunu yazı olarak basıyor.

GitHub Pages gerçek bir statik sunucu olduğu için sayfa burada çalışıyor.
Pages ücretsiz plandaki depoların public olmasını gerektiriyor.

## Burada gizli bir şey YOK

Sayfanın içinde Supabase proje adresi ve **publishable** (yayınlanabilir)
anahtar gömülü. İkisi de zaten uygulamanın APK'sının içinde ve public
olmaları tasarım gereği: anahtar RLS'e (satır düzeyi güvenlik) tabi, yani
tek başına hiçbir veriye erişim vermiyor. Gizli (`service_role`) anahtar
buraya ASLA girmez.

Sayfa yalnızca `live_track` RPC'sini çağırıyor; tablolara doğrudan erişimi
yok. Jeton adresin `#` kısmında duruyor — `#` sonrası tarayıcıdan sunucuya
gönderilmez, yani jeton sunucu kayıtlarına düşmüyor.

## Bu dosya ELLE DÜZENLENMEZ

Kaynağı ana depodaki `web/takip.html`. Güncellemek için orada değiştir, sonra:

    npm run build:tracker      # dist/takip.html üretir
    npm run yayinla:takip      # bu depodaki index.html'i günceller
