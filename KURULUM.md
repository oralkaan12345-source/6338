# 6338 Kurulum

Bu sayfayı paylaşabilirsin. Depoyu klonlamak gerekmez. Bir bağlantıyı açmak bilgisayarına yazılım kurmaz; aşağıda istediğin skill'in komutunu kendin çalıştırırsın.

- [Caveman, Find Skills ve Ponytail](#caveman-find-skills-ve-ponytail)
- [Impeccable](#impeccable)
- [Graphify](#graphify)
- [Diğer araçlar](#diger-araclar)

## Başlamadan önce

Codex'i aç. Windows'ta PowerShell'i, macOS/Linux'ta terminali kullan. Komutları, skill'leri kullanmak istediğin **kendi proje klasöründe** çalıştır. İlk dört skill için [Node.js 22.20 veya üzeri](https://nodejs.org/), GitHub kaynaklarını indirmek için [Git](https://git-scm.com/downloads), Graphify için [uv](https://docs.astral.sh/uv/getting-started/installation/) gerekir. Yalnız kullanacağın araçların önkoşullarını kur. Kaynakları incele ve yalnızca güvendiğin komutları çalıştır.

## Caveman, Find Skills ve Ponytail

İstediğin satırı kopyalayıp çalıştır veya üçü için bloğun tamamını kopyala. Kurulum onayı çıkarsa seçimi kontrol et.

```powershell
npx skills@1.9.0 add JuliusBrussee/caveman --skill caveman -a codex
npx skills@1.9.0 add vercel-labs/skills --skill find-skills -a codex
npx skills@1.9.0 add DietrichGebert/ponytail --skill ponytail -a codex
```

Varsayılan kapsam bu projedir. Bu üç skill'i tüm yerel Codex projelerin için kurmayı tercih edersen, istediğin satıra `-g` ekle. [Vercel Skills kurulum belgeleri](https://github.com/vercel-labs/skills#install-a-skill).

## Impeccable

```powershell
npx impeccable install --no-hooks
```

Kurulum menüsünde Codex'i ve istediğin kapsamı seç. Bu komut otomatik tasarım kontrollerini kurmadan skill'i ekler. [Impeccable kurulum rehberi](https://impeccable.style/tutorials/getting-started/).

## Graphify

```powershell
uv tool install graphifyy
graphify install --project --platform codex
```

İlk satır komut satırı aracını kullanıcı hesabına, ikinci satır Codex entegrasyonunu açık proje klasörüne kurar. `graphify` bulunamazsa üreticinin [kurulum ve PATH rehberine](https://github.com/Graphify-Labs/graphify#install) bak. Bu adım mevcut projeye dosyalar ekleyebilir; kurulumdan sonra değişiklikleri gözden geçir.

## Kurulumdan sonra

Codex'te projeyi yeniden aç. Yeni sohbette `$` yazıp kurduğun skill'i seç. Örneğin `$find-skills` veya `$impeccable`. Bu adımlar hesap bağlamaz ve bu depoya erişim anahtarı eklemeni gerektirmez.

<a id="diger-araclar"></a>

## Diğer araçlar

- [MoneyPrinterTurbo ve FFmpeg ile video üretimi](video/README.md)
- [Creator Stack: LangGraph, RTK ve YouTube Studio için yerel taslak](creator-stack/README.md)
- [Kurulu araçların ve kaynaklarının dökümü](README.md#github-kurulum-envanteri)
