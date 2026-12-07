<div align="center">

![Ümit Akın — Product Engineer and Infrastructure Builder](assets/profile-header.svg)

[Hikâyem](#ben-kimim) · [Ürünler](#seçili-ürünler) · [Açık kaynak](#açık-kaynak-katkıları) · [Teknoloji](#teknoloji-alanım) · [İletişim](#iletişim)

</div>

## Ben kimim?

Ben **Ümit Akın**. Teknoloji yolculuğuma 2015'te AkinHost ile oyun sunucuları barındırarak başladım. Düşük gecikme, kesintisiz erişim ve anlık müdahale isteyen sistemlerde edindiğim operasyon refleksini 2017'den itibaren kurumsal yazılım ve iş süreçleri otomasyonuna taşıdım. 2022'nin sonundan bu yana odağımda yapay zekâ destekli sistemler, güvenilir ürün altyapıları ve akıllı iş akışları var.

Bugün gerçek işletme ihtiyaçlarını; **çok kiracılı SaaS**, **self-hosted veri altyapısı**, **Windows masaüstü entegrasyonu** ve **güvenli dağıtım süreçleriyle** bir araya getiren ürünler geliştiriyorum.

![Ümit Akın — 2015'ten bugüne teknoloji yolculuğu](assets/journey.svg)

I build practical software around **product engineering, self-hosted infrastructure and automation**. My focus is not only getting a feature to run, but making it testable, recoverable and maintainable.

[AkinHost yolculuğunun tamamını oku →](https://akinhost.com/hakkimizda)

## Seçili ürünler

<table>
<tr>
<td width="50%" valign="top">
<img src="assets/product-aqenta.png" width="100%" alt="Aqenta çok kiracılı restoran ve işletme operasyon ekosistemi" />
<h3>Aqenta</h3>
<p>Restoran ve hizmet işletmeleri için operasyon, sipariş, QR menü, mutfak akışı ve müşteri iletişimini tek çok kiracılı platformda birleştiren ürün ekosistemi. Yerel yazıcı ve cihaz işlemleri Windows Connect ajanıyla web platformuna bağlanır.</p>
<p><strong>Odak:</strong> SaaS · AI destekli iletişim · yerel entegrasyon · güvenli dağıtım</p>
<p><a href="https://app.aqenta.com.tr">Ürünü aç ↗</a> · <a href="https://github.com/akin-umit/aqenta-connect-releases">Connect sürümleri ↗</a></p>
</td>
<td width="50%" valign="top">
<img src="assets/product-akinhost.png" width="100%" alt="AkinHost sunucu, hosting, yazılım, otomasyon ve yapay zekâ altyapısı" />
<h3>AkinHost</h3>
<p>2015'te oyun sunucularıyla başlayan; bugün hosting, alan adı, kurumsal yazılım ve süreç otomasyonu sunan teknoloji altyapısı.</p>
<p><strong>Odak:</strong> hosting · otomasyon · kurumsal yazılım · AI sistemleri</p>
<p><a href="https://akinhost.com">AkinHost ↗</a> · <a href="https://akinhost.com/hakkimizda">Hikâye ↗</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/product-restaurant.png" width="100%" alt="AkinHost Restaurant POS, mutfak, maliyet kontrolü ve güvenli güncelleme akışı" />
<h3>AkinHost Restaurant</h3>
<p>Masa ve sipariş yönetimi, POS, mutfak/yazıcı akışları ve çevrim içi platform operasyonlarını aynı çalışma yüzeyinde toplar. Profit Guard doğrulanmış maliyet ve kesintilerle fiyat kararını destekler; güncellemeler yedek ve geri dönüş zinciriyle uygulanır.</p>
<p><strong>Odak:</strong> POS · Profit Guard · Connect Bridge · güvenli güncelleme</p>
</td>
<td width="50%" valign="top">
<img src="assets/product-ai-gateway.png" width="100%" alt="Aqenta AI Gateway güvenli ve sağlayıcı bağımsız yapay zekâ yönlendirme katmanı" />
<h3>Aqenta AI Gateway</h3>
<p>Farklı AI sağlayıcılarını tek Aqenta API yüzeyinde birleştiren, sağlayıcı anahtarlarını ve yönlendirme ayrıntılarını istemciden ayıran geçit platformu. Chat, kullanım yönetimi, model erişimi ve geliştirici CLI deneyimini ortak ürün katmanında toplar.</p>
<p><strong>Odak:</strong> provider bağımsız gateway · API uyumluluğu · erişim planları · CLI</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/product-kepenk.png" width="100%" alt="Kepenk çok kiracılı mağaza, vitrin ve ticaret platformu" />
<h3>Kepenk</h3>
<p>Bağımsız mağazalar için vitrin, mağaza paneli ve platform yönetimini aynı çok kiracılı ticaret temelinde birleştiren yeni nesil ürün altyapısı. Kiracı yalıtımı ve yetki sınırları PostgreSQL/RLS katmanında tasarlanır.</p>
<p><strong>Odak:</strong> commerce · storefront · tenant isolation · güvenli platform çekirdeği</p>
</td>
<td width="50%" valign="top">
<img src="assets/product-supabase-tr.png" width="100%" alt="Supabase Türkiye dokümantasyon, self-host ve açık kaynak topluluk altyapısı" />
<h3>Supabase Türkiye</h3>
<p>Supabase ekosistemi için Türkçe dokümantasyon, self-host iyileştirmeleri, kurulum araçları ve açık kaynak topluluk çalışmaları.</p>
<p><a href="https://github.com/akin-umit/supabase-turkiye-community">Kaynak depoya git ↗</a></p>
</td>
</tr>
</table>

<sub>Özgün ürün konsept görselleri bu profil için üretildi. Özel ürünler problem alanlarını gösterecek düzeyde özetlenir; özel kod, müşteri verisi ve operasyon ayrıntıları paylaşılmaz.</sub>

## Aqenta sistem tasarımı

![Aqenta ürün ekosistemi — web paneli, POS, yerel ajan ve self-hosted altyapı](assets/aqenta-ecosystem.png)

<div align="center"><sub>İşletme ve POS → Web yönetimi → Yerel Connect ajanı → Güvenli self-hosted veri katmanı</sub></div>

## Açık kaynak katkıları

| Çalışma | Katkı | Bağlantı |
|---|---|---|
| **Antigravity TR** | Desktop 2.38.0 uyumluluğu, Windows kurulum/geri alma başlatıcıları ve dokümantasyon | [PR #2](https://github.com/foztrk/antigravity-tr/pull/2) |
| **Supabase Türkiye Community** | Türkçe kaynaklar ve self-host topluluk çalışmaları | [Repository](https://github.com/akin-umit/supabase-turkiye-community) |
| **Supabase** | Upstream kaynak takibi ve Supabase tabanlı araştırmalar | [Fork](https://github.com/akin-umit/supabase) |

## Teknoloji alanım

![TypeScript, JavaScript, React, Node.js, .NET, Supabase, PostgreSQL, Docker, PowerShell ve Windows](assets/tech-stack.svg)

## Teslim standardım

![Kaynaktan canlı doğrulamaya ve geri alma planına uzanan mühendislik akışı](assets/engineering-flow.svg)

Benim için “çalışıyor” demek yalnızca kodun derlenmesi değildir. Veri güvenliği, yeniden üretilebilir kurulum, gözlemlenebilirlik ve gerektiğinde güvenli geri dönüş de çözümün parçasıdır.

- Kaynak, test, paket ve canlı dağıtım durumlarını birbirinden ayırırım.
- Yedekleme ve geri alma yolunu değişiklikten önce tasarlarım.
- Başarıyı varsaymak yerine test, sürüm ve canlı doğrulama kanıtıyla gösteririm.

## İletişim

Açık kaynak çalışmaları, hata bildirimleri ve katkılar için ilgili projenin **Issues** bölümünü kullanabilirsiniz. Türkçe ve İngilizce iletişim kurabilirim.

<div align="center">

<sub>Build carefully. Verify honestly. Improve continuously.</sub>

</div>
