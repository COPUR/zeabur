**Türkçe** · [English](README.en.md) · [繁體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/cover-en-dark.avif">
  <img alt="Zeabur OSS: dağıtımı yapay zekâya bırakın, DevOps ekibine gerek kalmasın. Alt kısımda, panel bir servisin dağıtımlarını listeliyor ve her dağıtım için o sürüme geri dönme düğmesi gösteriyor." src="docs/images/cover-en-light.avif">
</picture>

# Zeabur OSS

**Dağıtımı yapay zekâya bırakın. DevOps ekibine gerek kalmasın.** Claude Code veya Codex ile kendi
sunucunuza dağıtım yapın ve her değişikliği Zeabur OSS panelinde görün. Bir servis hata verdiğinde
panel, sorunun nedenini ve çözümünü gösterir; daha önceki bir dağıtıma geri dönebilirsiniz. Tek bir
sunucuyla başlayın, Kubernetes deneyimi gerekmez.

## Yapay zekâ ile kurulum

Aşağıdaki istemi (prompt) Claude Code veya Codex'e yapıştırın. Yapay zekâ önce kurulum planını gösterir
ve onayınızı bekler.

```text
Read https://oss.zeabur.com/prompts/vps-cluster.md and install Zeabur OSS on my server.
If I don't have a server yet, follow https://oss.zeabur.com/prompts/create-hosts.md and quote me a price first. If the server already runs Kubernetes, follow https://oss.zeabur.com/docs/zeabur/install/existing-cluster.md instead.
Before each change, tell me what you will do and wait for my OK. Give me the link that creates the admin account, and don't open it yourself.
```

[Kurulumu bir ajan yapsın](https://oss.zeabur.com/docs/zeabur/install/agent/) sayfası, ajanın neler
yaptığını ve hangi işlemlerin size kaldığını açıklar.

## Kendiniz kurun

- Yeni bir Linux sunucuda: [Zeatend ile kurulum](https://oss.zeabur.com/docs/zeabur/install/one-command/)
- Hâlihazırda çalıştırdığınız bir Kubernetes kümesinde: [Zeabur OSS'i mevcut bir kümeye kurun](https://oss.zeabur.com/docs/zeabur/install/existing-cluster/)
- Kümeye hiçbir şey kurmadan, kendi bilgisayarınızda: [Zeabur Desktop](https://oss.zeabur.com/docs/zeabur/install/desktop/)

Sunucu sizindir: ücretini doğrudan sağlayıcısına ödersiniz; sunucuyu siz veya ekibiniz günceller ve
verilerinizi yedekler. Zeabur OSS, bir veya daha fazla sunucuda konteyner çalıştıran açık kaynaklı bir
yazılım olan Kubernetes üzerinde çalışır; Zeatend, Kubernetes'i yeni bir sunucuda kurar.

## Neler yapar

**Dağıtım**

- **Kodunuz nerede olursa olsun.** [GitHub'a gönderin](https://oss.zeabur.com/docs/zeabur/deploy/git/), [Docker Compose](https://oss.zeabur.com/docs/zeabur/deploy/compose/) içe aktarın, bir [imaj](https://oss.zeabur.com/docs/zeabur/deploy/image/) çalıştırın veya [bir klasör yükleyin](https://oss.zeabur.com/docs/zeabur/deploy/upload/).
- **Uygulamalar ve veritabanları.** n8n gibi uygulamaları bir [şablondan](https://oss.zeabur.com/docs/zeabur/deploy/templates/) dağıtın; PostgreSQL ve MySQL gibi [veritabanları](https://oss.zeabur.com/docs/zeabur/deploy/databases/) oluşturun.
- **HTTPS destekli alan adları.** Bir [alan adı](https://oss.zeabur.com/docs/zeabur/configure/domains/) ekleyin; Zeabur OSS bu alan adının sertifikasını oluşturur ve yeniler.

**İşletim**

- **Bir servisin neden hata verdiğini görün.** Servisin sayfası, [sorunun ne olduğunu ve nasıl düzeltileceğini](https://oss.zeabur.com/docs/zeabur/cluster/diagnosis/) açıklar. Daha fazla soru sormak için tanı bilgisini bir yapay zekâ sohbetine kopyalayın.
- **Daha yakından inceleyin.** [Günlükleri tarayıcıda okuyun ve bir terminal açın](https://oss.zeabur.com/docs/zeabur/configure/logs-terminal/); CPU ve bellek kullanımını belirlenen sınırlarla karşılaştırın.
- **Ekip olarak çalışın.** [Üyeleri bağlantı yoluyla davet edin](https://oss.zeabur.com/docs/zeabur/cluster/members/) ve her kişinin her projede neler yapabileceğini belirleyin.

**Kurtarma**

- **Hatalı bir sürümü geri alın.** [Önceki bir dağıtımı](https://oss.zeabur.com/docs/zeabur/configure/restart-rollback/) seçin ve uygulamadan önce nelerin değişeceğini görün.
- **Verilerinizi geri yükleyin.** [Veritabanlarını ve dosyaları](https://oss.zeabur.com/docs/zeabur/cluster/backups/) belirli aralıklarla S3'e yedekleyin.
- **Bir sunucu arızalansa da çalışmaya devam edin.** [Tek kümede üç sunucu](https://oss.zeabur.com/docs/zeabur/cluster/nodes/) kullandığınızda, arızalanan sunucunun diskinde veri tutmayan bir servis diğer iki sunucuya taşınır.

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/readme-home-dark.avif"><img src="docs/images/readme-home-light.avif" alt="Ana sayfa: küme genelinde ilgilenmeniz gereken sorunlar, kaynaklarına göre gruplandırılmış"></picture><br><b>İlgilenmeniz gerekenler</b>, tüm projeler genelinde, her sorunun kaynağına göre gruplandırılmış olarak gösterilir.</td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/readme-project-dark.avif"><img src="docs/images/readme-project-light.avif" alt="Servislerini, veritabanlarını ve aralarındaki bağlantıları gösteren bir harita olarak proje"></picture><br><b>Her proje için tek sayfa</b>: ilgilenilmesi gerekenleri ve son değişiklikleri gösteren bir harita veya liste.</td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/readme-diagnosis-dark.avif"><img src="docs/images/readme-diagnosis-light.avif" alt="Sürekli çöken bir servis: sade bir dille nedeni ve yapılması gerekenler"></picture><br><b>Sade bir dille tanılar</b>; yapılması gerekenler ve kanıtlarla birlikte.</td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/readme-rollout-dark.avif"><img src="docs/images/readme-rollout-light.avif" alt="Güncellenmekte olan bir servis, kaynak kullanımı ve tarayıcıdan erişilemeyen bir alan adı"></picture><br><b>Güncellemeler, kullanım ve alan adları</b>: güncellemenin ilerlemesi, sınırlara göre CPU ve bellek kullanımı ve her alan adının açılıp açılmadığı.</td>
</tr>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/readme-database-dark.avif"><img src="docs/images/readme-database-light.avif" alt="Bir PostgreSQL veritabanı: durumu, özel adresi, parolası, yedekleri, kullanılan alanı ve yakın geçmişi"></picture><br><b>Veritabanları</b> ve bağlantı bilgileri; devreye girecek bir yedek veritabanı olmadığında da bir uyarı.</td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/readme-cluster-dark.avif"><img src="docs/images/readme-cluster-light.avif" alt="Küme: destek süresi sona ermiş bir Kubernetes sürümü ile belleği ve diski tükenmek üzere olan düğümler"></picture><br><b>Küme</b>: Kubernetes destek tarihleri, belleği veya diski azalan sunucular, yedeklemeler, bildirimler ve bileşenler.</td>
</tr>
</table>

<sub>Yerleşik demo verilerinin (`cargo run -p zeabur-api --example demo`) `scripts/docs-shots.sh readme` ile alınmış ekran görüntüleri.</sub>

## Diğer kullanım yolları

`zeaburctl ui`, Zeabur OSS'i `kubectl` aracının bir kümeye erişmek için kullandığı kubeconfig
dosyasıyla tarayıcınızda açar. Bkz. [zeaburctl](https://oss.zeabur.com/docs/zeabur/reference/zeaburctl/).

Bir kodlama ajanının mevcut Zeabur OSS kurulumunuzu kullanmasını sağlamak için, bu depodaki tek
beceri (skill) olan `zeabur-oss` becerisini ekleyin:

```sh
npx skills add zeabur-oss/zeabur
```

[Sürümler](https://oss.zeabur.com/docs/zeabur/reference/releases/) sayfası, bir sürümün içeriğini ve
bu içeriğin nasıl doğrulanacağını açıklar.

## Kaynak koddan derleme

Aşağıdaki komutlar kaynak kodu indirir, gerekli tüm araçları içeren [Nix](https://nixos.org)
geliştirme ortamına girer, ardından Zeabur OSS'i derler ve başlatır:

```sh
git clone https://github.com/zeabur-oss/zeabur && cd zeabur
nix develop
./scripts/build-ui.sh
ZEABUR_UI_DIST="$PWD/web/dist" cargo build --release --locked -p zeaburctl
./target/release/zeaburctl ui                  # --context <name> for another context
```

`zeaburctl ui`, geri döngü (loopback) arayüzünde rastgele bir bağlantı noktasını dinler, tarayıcıyı
açar ve tüm istekleri mevcut kubeconfig bağlamınızla gönderir.

## Katkıda bulunma

- [Katkıda bulunma](CONTRIBUTING.md): ortam, kontroller, bağımlılık politikası, testler.
- [Geliştirici belgeleri](docs/internal/): crate'ler, testler, dil ve anlatım, sürüm yayımlama.
- [`docs/`](docs/) dizini, [oss.zeabur.com](https://oss.zeabur.com/docs/zeabur/) adresinde yayımlanan belgelerin kaynaklarını içerir.

## Lisans ve teşekkürler

Apache-2.0. Katkılar [Developer Certificate of Origin](DCO) kapsamında kabul edilir.

Bu depodaki üçüncü taraf içerikler:

- [Zeabur Catalog](https://github.com/zeabur-oss/catalog); `flake.lock` dosyasında belirtilen
  commit'e ait sürüm paketinden alınarak gömülmüştür (Apache-2.0).
- `crates/zeabur-catalog/src/versions.rs` içindeki Kubernetes sürüm takvimi;
  [kubernetes/website](https://github.com/kubernetes/website) deposundaki `data/releases`
  dizininden alınmıştır (CC BY 4.0, The Kubernetes Authors).
- `fixtures/charts` içindeki üst kaynak Helm chart'larının işlenmiş manifest dosyaları ve bunların
  bazılarına ait, `fixtures/crds` içindeki CRD'ler; yalnızca test girdisi olarak kullanılır ve her biri
  ilgili chart'ın lisansına tabidir (Apache-2.0 veya MIT; `fixtures/charts/README.md` ve
  `fixtures/crds/README.md` dosyalarında listelenmiştir).

Web arayüzü [@zeabur-oss/design-system](https://github.com/zeabur-oss/design-system) (Apache-2.0) ile
oluşturulmuştur. Bu paket, shadcn/ui bileşenlerini, temasını ve temel stillerini (MIT), Inter ve
JetBrains Mono yazı tiplerini (SIL Open Font License 1.1) ve Zeabur logosunu içerir; bunların
bildirimleri paketin README dosyasında listelenir. İkili dosyaya ve imaja gömülen derlenmiş arayüz,
bu yazı tiplerini ve logoyu içerir.

Konteyner imajı, nixpkgs tarafından paketlenen Mozilla CA sertifika paketini içerir (MPL-2.0).
