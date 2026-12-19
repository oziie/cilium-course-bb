# Kurulum — Vagrant ve VirtualBox ile Lab VM'i

Lablar için ayırabileceğiniz bir Ubuntu makineniz **yoksa** bu sayfayı kullanın. Bu sayfa,
kendi bilgisayarınızda (Windows, macOS veya Linux) [VirtualBox](https://www.virtualbox.org/)
ve [Vagrant](https://developer.hashicorp.com/vagrant) ile bir Ubuntu 24.04 sanal makinesi
(VM) oluşturur ve tüm lab araçlarını içine kurar: Docker, kind, kubectl, Helm ve
Cilium/Hubble CLI'ları.

Neden VM: Cilium, eBPF programlarını gerçek bir Linux çekirdeğine yükler; kind ise
ayrıcalıklı (privileged) konteyner başlatabilen bir Docker daemon'una ihtiyaç duyar. VM,
bilgisayarınızın kendi kurulumuna dokunmadan ikisini de sağlar.

Bu sayfa bir Kubernetes kümesi **oluşturmaz**. Her senaryo ihtiyaç duyduğu kind kümesini
VM'in içinde kendisi oluşturur.

```
 Bilgisayarınız (Windows / macOS / Linux)
 └── VirtualBox VM "cilium-course-lab"  (Ubuntu 24.04, 4 vCPU, 8 GiB)
     ├── Docker, kind, kubectl, helm, cilium, hubble
     ├── ~/cilium-course-bb   ← bu depo, bilgisayarınızdan paylaşılır
     └── kind kümesi           ← her senaryo tarafından oluşturulur
         ├── kind-control-plane   (Docker konteyneri)
         ├── kind-worker          (Docker konteyneri)
         └── kind-worker2         (Docker konteyneri)
```

---

## 1. Bilgisayarınızı Kontrol Edin

| | Minimum |
| --- | --- |
| CPU | 64-bit, BIOS/UEFI'de donanım sanallaştırması (Intel VT-x / AMD-V) açık, ya da Apple Silicon Mac |
| Bellek | 16 GiB (VM 8 GiB kullanır) |
| Boş disk | 30 GiB |
| Ağ | İnternet erişimi: ilk başlatma yaklaşık 1 GiB indirir, her senaryo konteyner imajları çeker |

VM yalnızca konteyner çalıştırır, bu yüzden iç içe sanallaştırmaya (nested virtualization)
**ihtiyaç duymaz**.

---

## 2. VirtualBox ve Vagrant'ı Kurun

| Araç | Sürüm | İndirme |
| --- | --- | --- |
| VirtualBox | 7.1 veya üzeri (7.1, Apple Silicon Mac'ler için ilk sürümdür) | <https://www.virtualbox.org/wiki/Downloads> |
| Vagrant | 2.4.3 veya üzeri | <https://developer.hashicorp.com/vagrant/install> |

Önce VirtualBox'ı, sonra Vagrant'ı kurun. Ardından **yeni** bir terminal açın (Windows'ta
PowerShell) ve ikisini de kontrol edin:

```bash
VBoxManage --version
vagrant --version
```

> **Test edilen ortam:** Apple Silicon Mac (M4 Pro) üzerinde macOS, VirtualBox 7.2.24 ve
> Vagrant 2.4.9. Apple Silicon'da Vagrant, box'ın `arm64` sürümünü kendisi seçer:
> yapılandırmanız gereken bir şey yoktur.

> **Not (Windows):** Hyper-V kullanımdayken VirtualBox yavaş çalışır veya VM'i
> başlatamaz. Hyper-V; WSL 2, Docker Desktop, Windows Sandbox ve "Bellek bütünlüğü"
> (Memory integrity, Çekirdek yalıtımı) tarafından açılır. `vagrant up` takılırsa veya VM
> çok yavaşsa [Sorun Giderme](#sorun-giderme) bölümüne bakın.

---

## 3. Depoyu Klonlayın

Depoyu Unix satır sonlarıyla klonlayın. Lab script'leri Bash script'leridir ve Windows
satır sonları (CRLF), VM içinde `$'\r': command not found` gibi hatalarla bunları bozar.

```bash
git clone --config core.autocrlf=false https://github.com/<your-org>/cilium-course-bb.git
cd cilium-course-bb/setup-ubuntu/vagrant
```

Linux ve macOS'ta `--config` seçeneği hiçbir şeyi değiştirmez ve zararsızdır.

---

## 4. VM'i Oluşturun

```bash
vagrant up
```

İlk çalıştırma 5 ila 15 dakika sürer. Vagrant:

1. işlemcinize uygun `bento/ubuntu-24.04` box'ını (`amd64` veya `arm64`) indirir;
2. 4 vCPU ve 8 GiB belleğe sahip `cilium-course-lab` adlı VirtualBox VM'ini oluşturur;
3. deponun kök dizinini VM içinde `/home/vagrant/cilium-course-bb` yoluna paylaşır;
4. lab araçlarını kurmak için VM içinde [`../setup-ubuntu.sh`](../setup-ubuntu.sh) script'ini çalıştırır.

Çıktı `Tools installed. No cluster was created` ile, ardından da
`Cilium course lab VM is up.` mesajıyla biter. Fikir vermesi için: test edilen Mac'te box
indirmesi (yaklaşık 1 GiB) yaklaşık 3 dakika, araç kurulumu da yaklaşık 3 dakika sürdü.

`vagrant up` sırasında aşağıdaki mesajlar görünebilir. Bunlar beklenen mesajlardır ve
herhangi bir işlem gerektirmez:

| Mesaj | Neden zararsız |
| --- | --- |
| `Fixed port collision for 22 => 2222. Now on port 22xx.` | 2222 portu bilgisayarınızda zaten kullanımda, bu yüzden Vagrant SSH için başka bir port seçti. `vagrant ssh` bu portu otomatik kullanır. |
| `Vagrant is currently configured to create VirtualBox synced folders with the SharedFoldersEnableSymlinksCreate option enabled...` | Bilgilendirme amaçlıdır. Paylaşılan depo klasöründe sembolik bağlantılara (symlink) izin verir. |
| `dpkg-preconfigure: unable to re-open stdin: No such file or directory` | Terminal olmadan çalışan bir paket kurulumu için normaldir. |
| `rehash: warning: skipping ca-certificates.crt,it does not contain exactly one certificate or CRL` | Ubuntu sertifika deposunu güncellerken normaldir. |
| `Run 'newgrp docker' (or log out and back in) before using kind.` | Burada gerekmez: her `vagrant ssh` yeni bir oturum açar, bu yüzden Docker hemen `sudo` olmadan çalışır. |

Vagrant, VM'in durumunu (VirtualBox kimliği ve SSH anahtarı) `Vagrantfile`'ın yanındaki
`.vagrant/` klasöründe tutar. Bu klasör Git tarafından yok sayılır. VM var olduğu sürece
onu silmeyin, aksi halde Vagrant VM'in izini kaybeder.

VM'e daha fazla kaynak vermek için `vagrant up` öncesinde değişkenleri ayarlayın (bellek
MiB cinsinden):

```bash
LAB_CPUS=6 LAB_MEMORY=12288 vagrant up                     # Linux / macOS
```

```powershell
$env:LAB_CPUS=6; $env:LAB_MEMORY=12288; vagrant up         # Windows PowerShell
```

Var olan bir VM'in boyutunu değiştirmek için değişkenleri ayarlayıp `vagrant reload`
çalıştırın.

---

## 5. VM'de Bir Kabuk Açın

Kabuk açmadan, bilgisayarınızdan hızlı bir kontrol için:

```bash
vagrant ssh -c "docker ps && kind version && cilium version --client"
```

Boş bir konteyner listesi (`permission denied` olmadan), kind sürümü ve cilium-cli
sürümü yazdırılır. Ardından bir shell açın:

```bash
vagrant ssh
```

Senaryoların tüm komutları bu kabuktan, **VM içinde** çalışır. Araçları kontrol edin:

```bash
docker --version
kubectl version --client
kind --version
helm version --short
cilium version --client
hubble version
docker run --rm hello-world
```

Repository, home dizininizdedir:

```bash
cd ~/cilium-course-bb
ls
```

Dosyalar iki yönlü paylaşılır: dosyaları bilgisayarınızdaki bir editörle düzenleyip VM
içinde çalıştırabilirsiniz.

Daha fazla terminal açmak için (örneğin bir port-forward için), başka bir terminal
penceresinde `setup-ubuntu/vagrant` klasöründen tekrar `vagrant ssh` çalıştırın.

---

## 6. Temiz Bir Snapshot Alın (isteğe bağlı)

VM'de araçlar kuruluyken ama henüz küme yokken şimdi bir snapshot alın. Bir lab VM'i bozuk
bir durumda bırakırsa bu noktaya geri dönebilirsiniz:

```bash
vagrant snapshot save clean          # bilgisayarınızda, setup-ubuntu/vagrant içinde
vagrant snapshot restore clean       # daha sonra, geri dönmek için
```

---

## Günlük Kullanım Komutları

Bunları bilgisayarınızda, `setup-ubuntu/vagrant` klasöründe çalıştırın.

| Komut | Ne yapar |
| --- | --- |
| `vagrant up` | VM'i başlatır (provisioning yalnızca ilk seferde çalışır). |
| `vagrant ssh` | VM'de bir shell açar. |
| `vagrant suspend` / `vagrant resume` | VM'i duraklatır ve belleğini, çalışan bir küme dahil, korur. |
| `vagrant halt` | VM'i kapatır. kind kümeleri yeniden başlatmadan her zaman sağ çıkmaz: senaryonun `create-kind-cluster.sh --recreate` komutunu tekrar çalıştırın. |
| `vagrant reload` | VM'i yeniden başlatır ve CPU/bellek değişikliklerini uygular. |
| `vagrant provision` | VM içinde `setup-ubuntu.sh` script'ini tekrar çalıştırır (zaten kurulu olanları atlar). |
| `vagrant status` | VM'in çalışıp çalışmadığını gösterir. |
| `vagrant destroy` | VM'i ve diskini siler. Bilgisayarınızdaki depoya dokunulmaz. |

---

## Sonraki Adım

VM içinde
**[Senaryo 1 — Cilium Kurulumu](../../scenario-1-installation-cilium/instructions-scenario-1.md)**
ile devam edin:

```bash
cd ~/cilium-course-bb/scenario-1-installation-cilium
```

---

## Sorun Giderme

| Belirti | Neden / Çözüm |
| --- | --- |
| `VT-x is not available` / `AMD-V is disabled in the BIOS` | BIOS/UEFI ayarlarında Intel VT-x veya AMD-V'yi (bazen "SVM" veya "Virtualization Technology" olarak adlandırılır) açın. |
| Windows: VM çok yavaş, VirtualBox durum çubuğunda yeşil kaplumbağa simgesi var, ya da `vagrant up` `Booting VM...` adımında takılıyor | Hyper-V etkin. "Bellek bütünlüğü"nü (Windows Güvenliği → Cihaz güvenliği → Çekirdek yalıtımı) ve "Hyper-V", "Sanal Makine Platformu" ve "Windows Hiper Yönetici Platformu" Windows özelliklerini kapatıp bilgisayarı yeniden başlatın. Bu işlem WSL 2 ve Docker Desktop'ı da durdurur. |
| `The box 'bento/ubuntu-24.04' could not be found` veya mimariniz için box yok | Vagrant'ı, box'ı işlemci mimarisine göre seçen 2.4.3 veya üzeri bir sürüme güncelleyin. |
| Apple Silicon Mac: `vagrant up`, box indirildikten hemen sonra başarısız oluyor | VirtualBox 7.1 veya üzerini kullanın. Eski sürümler Apple Silicon'da çalışmaz. |
| VM içinde `$'\r': command not found` veya `bad interpreter: /bin/bash^M` | Depo Windows satır sonlarıyla klonlanmış. [3. adımdaki](#3-depoyu-klonlayın) gibi tekrar klonlayın. |
| `vagrant ssh` parola soruyor | Komutu `Vagrantfile`'ın bulunduğu `setup-ubuntu/vagrant` klasöründen çalıştırın. |
| `Vagrant cannot forward the specified ports` veya `VirtualBox VM with the name 'cilium-course-lab' already exists` | Önceki bir denemeden kalan VM hâlâ var. `vagrant destroy` çalıştırın ya da VM'i VirtualBox penceresinden silin, ardından `vagrant up` çalıştırın. |
| VM içinde `permission denied while trying to connect to the Docker daemon socket` | VM'den çıkın (`exit`) ve tekrar `vagrant ssh` çalıştırın. |
| Podlar `ContainerCreating` durumunda takılı, `too many open files` | VM'in daha fazla kaynağa ihtiyacı var ya da inotify limitleri uygulanmamış: `vagrant provision`, ardından `vagrant reload` çalıştırın. |
| VM içindeki araçlarla ilgili diğer her şey | [instructions-setup-ubuntu-tr.md](../instructions-setup-ubuntu-tr.md#sorun-giderme) dosyasındaki sorun giderme tablosuna bakın. |
