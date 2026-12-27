![n8n kapak görseli](https://raw.githubusercontent.com/n8n-io/n8n/master/assets/readme-banner.jpg)

<div align="center" dir="ltr">

[English](../../README.md) · [فارسی](fa.md) · [Deutsch](de.md) · [العربية](ar.md) · [Español](es.md) · [Français](fr.md) · [日本語](ja.md) · [Português (Brasil)](pt-BR.md) · [Русский](ru.md) · **Türkçe** · [简体中文](zh-CN.md)

</div>

# n8n – Yapay zekâ ajanları ve iş akışı otomasyonu platformu

n8n, yapay zekâ ajanları ve iş akışları geliştirip kullanıma sunabileceğiniz bir fair-code platformudur. Görsel düzenleyiciyi kendi kodunuzla birleştirin, n8n’i kendi altyapınızda veya [bulutta](https://app.n8n.cloud/login) çalıştırın ve 1.500’ü aşkın entegrasyondan yararlanın. Prototipten üretim ortamına kadar her aşamada günlük işlerinizi güvenle yapay zekâya devredebilirsiniz.

![n8n.io arayüzünün ekran görüntüsü](https://raw.githubusercontent.com/n8n-io/n8n/master/assets/n8n-screenshot-readme.png)

## Temel özellikler

- **Yapay zekâ odaklı otomasyon** – Kendi verilerinizi, modellerinizi ve araçlarınızı kullanarak yapay zekâ destekli iş akışları ve çok adımlı ajanlar geliştirin ve devreye alın
- **Sağlayıcıdan bağımsız model seçimi** – OpenAI, Anthropic ve Google modellerini veya açık kaynaklı modelleri kullanın, sistem mimarinizi değiştirmeden sağlayıcılar arasında geçiş yapın
- **Prototipten üretim ortamına** – Karar mantığı, araç kullanımı ve insan onayı içeren, her adımını izleyebileceğiniz çok aşamalı yapay zekâ iş akışları tasarlayın
- **İhtiyacınız olduğunda kod yazın** – Gelişmiş yapay zekâ iş akışları için görsel düzenleyiciyi JavaScript, Python ve npm paketleriyle birlikte kullanın
- **Kurumsal kullanıma hazır yapay zekâ** – n8n’i kendi altyapınızda barındırın veya güvenli bir şekilde devreye alın. Rol tabanlı erişim, denetim kayıtları ve hassas verileri işleme desteğinden yararlanın
- **Mevcut sistemlerinizi kullanın** – 1.500’ü aşkın entegrasyon ve 9.000’den fazla iş akışı [şablonuyla](https://n8n.io/workflows) yapay zekâyı mevcut sistemlerinize bağlayın

## Hızlı başlangıç

Kurulum betiğimizle n8n’i hemen deneyebilirsiniz. Bunun için [Docker](https://www.docker.com/) gerekir.

```sh
curl -fsSL https://get.n8n.io | sh
```

Dilerseniz n8n’i [Docker](https://docs.n8n.io/hosting/installation/docker/) ile kendiniz de kurabilirsiniz.

```
docker volume create n8n_data
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

Düzenleyiciyi açmak için http://localhost:5678 adresine gidin.

## Kaynaklar

- 📚 [Belgeler](https://docs.n8n.io)
- 🔧 [1.500’ü aşkın entegrasyon](https://n8n.io/integrations)
- 💡 [Örnek iş akışları](https://n8n.io/workflows)
- 🤖 [Yapay zekâ ve LangChain kılavuzu](https://docs.n8n.io/advanced-ai/)
- 👥 [Topluluk forumu](https://community.n8n.io)
- 📖 [Topluluğun hazırladığı eğitimler](https://community.n8n.io/c/tutorials/28)

## Destek

Yardıma mı ihtiyacınız var? Topluluk forumumuzda destek alabilir ve diğer kullanıcılarla iletişim kurabilirsiniz.
[community.n8n.io](https://community.n8n.io)

## Lisans

n8n, [fair-code](https://faircode.io) modelini benimser ve [Sustainable Use License](https://github.com/n8n-io/n8n/blob/master/LICENSE.md) ile [n8n Enterprise License](https://github.com/n8n-io/n8n/blob/master/LICENSE_EE.md) kapsamında dağıtılır.

- **Erişilebilir kaynak kodu** – Kaynak kodunu dilediğiniz zaman inceleyebilirsiniz
- **Kendi altyapınızda barındırma** – n8n’i istediğiniz ortamda çalıştırabilirsiniz
- **Genişletilebilir yapı** – Kendi düğümlerinizi ve işlevlerinizi ekleyebilirsiniz

Ek özellikler ve destek için [Enterprise lisansları](mailto:license@n8n.io) sunuyoruz.

Lisans modeli hakkında daha fazla bilgiyi [belgelerde](https://docs.n8n.io/n8n-community-license/) bulabilirsiniz.

## Katkıda bulunma

Bir hata mı buldunuz 🐛 ya da yeni bir özellik fikriniz mi var ✨? Geliştirme ortamını nasıl kuracağınızı ve önerilen uygulamaları öğrenmek için [katkıda bulunma kılavuzumuza](https://github.com/n8n-io/n8n/blob/master/CONTRIBUTING.md) göz atın.

### Bu projeye pull request gönderme

1. [Bu depoyu çatallayın](https://github.com/mohamadkheiry/n8n/fork) veya mevcut çatalınızı kullanın.
2. `mohamadkheiry/n8n` deposunun `master` dalından yeni bir dal oluşturun. Değişikliklerinizi yapıp test edin, ardından dalı kendi çatalınıza gönderin.
3. [Karşılaştırma sayfasını açın](https://github.com/mohamadkheiry/n8n/compare/master...master?expand=1) ve gerekirse **compare across forks** seçeneğine tıklayın. **base repository** alanında `mohamadkheiry/n8n` deposunu, **base** alanında `master` dalını, **head repository** alanında kendi çatalınızı ve **compare** alanında kendi dalınızı seçin.
4. **Create pull request** düğmesine tıklayın, değişikliği ve nasıl test ettiğinizi açıklayın, ardından isteği gönderin.

[Bu projeye gönderilen pull request’leri görüntüleyin](https://github.com/mohamadkheiry/n8n/pulls)

## Ekibimize katılın

Otomasyonun geleceğine yön vermek ister misiniz? [İş ilanlarımıza](https://n8n.io/careers) göz atın ve ekibimize katılın!

## n8n ne anlama geliyor?

**Kısa yanıt** – n8n, “nodemation” sözcüğünün kısaltmasıdır ve “n-eight-n” diye okunur.

**Uzun yanıt** – Jan Oberhauser’ın açıklamasının Türkçe çevirisi

“Bu soruyla epey sık karşılaşıyorum (beklediğimden de sık). Ben de en iyisi burada yanıtlamak diye düşündüm. Proje için hem kulağa hoş gelen hem de alan adı henüz alınmamış bir isim ararken aklıma gelen bütün güzel isimlerin çoktan alındığını hemen fark ettim. Sonunda ‘nodemation’ adını seçtim. ‘node-’ kısmı, projenin hem düğümlerden oluşan bir görünüme sahip olmasından hem de Node.js kullanmasından geliyor. ‘-mation’ kısmı ise ‘automation’ sözcüğünden geliyor, çünkü projenin amacı otomasyona yardımcı olmak. Ama isim bana çok uzun geldi. Komut satırında her seferinde bu kadar uzun bir şey yazdığımı hayal bile edemiyordum. İşte böylece ‘n8n’ adında karar kıldım.” – **Jan Oberhauser, n8n.io Kurucusu ve CEO’su**
