### Lab Ortamınızı Hazırlayın

Lablar **kendi ortamınızda** çalışır: bu platform talimatları gösterir, ancak Cilium'un
ihtiyaç duyduğu ayrıcalıklı (privileged) ortamı sağlamaz. Ortamı Senaryo 1'den önce bir
kez hazırlayın ve tüm kurs boyunca kullanın.

**Bir** seçenek belirleyin:

| Elinizde olan | Kullanın |
| --- | --- |
| Lablar için ayırabileceğiniz bir Ubuntu 22.04 / 24.04 makinesi veya VM'i | **Seçenek A:** üzerinde `setup-ubuntu.sh` script'ini çalıştırın. Vagrant veya VirtualBox'a ihtiyacınız **yoktur**. |
| Ubuntu ortamınız yok (Windows, macOS veya başka bir Linux kullanıyorsunuz) | **Seçenek B:** Vagrant ve VirtualBox ile bir Ubuntu VM'i oluşturun. Aynı script'i VM içinde sizin için çalıştırır. |

İki seçenek de aynı araçları kurar: Docker, kind, kubectl, Helm ve Cilium/Hubble CLI'ları.
Hiçbiri bir Kubernetes kümesi oluşturmaz: her senaryo ihtiyaç duyduğu kind kümesini
kendisi oluşturur.

#### Seçenek A — Zaten Bir Ubuntu Ortamınız Var

Kursun script'ini kullanın:
**[GitHub'da setup-ubuntu.sh](https://github.com/oziie/cilium-course-bb/blob/main/setup-ubuntu/setup-ubuntu.sh)**

**Önerilen kaynaklar:** 4 vCPU, 8 GiB RAM, 20 GiB boş disk.

Script'i Ubuntu makinenizde root olarak değil, normal bir kullanıcıyla çalıştırın (gereken
yerlerde `sudo` komutunu kendisi çağırır). Tekrar çalıştırmak güvenlidir: zaten kurulu
olanları atlar.

```bash
git clone https://github.com/oziie/cilium-course-bb.git
cd cilium-course-bb/setup-ubuntu
./setup-ubuntu.sh
```

Script kullanıcınızı `docker` grubuna ekler; bu yalnızca yeni bir oturumda geçerli olur.
kind'ı kullanmadan önce oturumu yenileyin:

```bash
newgrp docker           # ya da oturumu kapatıp tekrar açın
```

Araçları kontrol edin:

```bash
docker --version
kubectl version --client
kind --version
helm version --short
cilium version --client
hubble version
docker run --rm hello-world
```

Script başarısız olursa veya her aracı elle kurmak isterseniz
[Ubuntu kurulum rehberini](https://github.com/oziie/cilium-course-bb/blob/main/setup-ubuntu/instructions-setup-ubuntu-tr.md) izleyin.

Ortamınız hazır: **Seçenek B'yi atlayın** ve Senaryo 1 ile devam edin.

#### Seçenek B — Ubuntu Ortamınız Yok

Lablar için ayırabileceğiniz bir Ubuntu makineniz **yoksa** bu seçeneği kullanın. Bu seçenek,
kendi bilgisayarınızda (Windows, macOS veya Linux) [VirtualBox](https://www.virtualbox.org/)
ve [Vagrant](https://developer.hashicorp.com/vagrant) ile bir Ubuntu 24.04 sanal makinesi
(VM) oluşturur ve tüm lab araçlarını içine kurar: Docker, kind, kubectl, Helm ve
Cilium/Hubble CLI'ları.

Neden VM: Cilium, eBPF programlarını gerçek bir Linux çekirdeğine yükler; kind ise
ayrıcalıklı (privileged) konteyner başlatabilen bir Docker daemon'una ihtiyaç duyar. VM,
bilgisayarınızın kendi kurulumuna dokunmadan ikisini de sağlar.

Bu seçenek bir Kubernetes kümesi **oluşturmaz**. Her senaryo ihtiyaç duyduğu kind kümesini
VM'in içinde kendisi oluşturur.

```
 Bilgisayarınız (Windows / macOS / Linux)
 └── VirtualBox VM "cilium-course-lab"  (Ubuntu 24.04, 4 vCPU, 8 GiB)
     ├── Docker, kind, kubectl, helm, cilium, hubble
     └── kind kümesi           ← her senaryo tarafından oluşturulur
         ├── kind-control-plane   (Docker konteyneri)
         ├── kind-worker          (Docker konteyneri)
         └── kind-worker2         (Docker konteyneri)
```

##### 1. Bilgisayarınızı Kontrol Edin

| | Minimum |
| --- | --- |
| CPU | 64-bit, BIOS/UEFI'de donanım sanallaştırması (Intel VT-x / AMD-V) açık, ya da Apple Silicon Mac |
| Bellek | 16 GiB (VM 8 GiB kullanır) |
| Boş disk | 30 GiB |
| Ağ | İnternet erişimi: ilk başlatma yaklaşık 1 GiB indirir, her senaryo konteyner imajları çeker |

VM yalnızca konteyner çalıştırır, bu yüzden iç içe sanallaştırmaya (nested virtualization)
**ihtiyaç duymaz**.

##### 2. VirtualBox ve Vagrant'ı Kurun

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
> çok yavaşsa aşağıdaki **Sorun Giderme** bölümüne bakın.

##### 3. Vagrantfile'ı Oluşturun

VM için boş bir klasör oluşturun ve içinde `Vagrantfile` adlı yeni bir dosya açın.

Linux / macOS:

```bash
mkdir cilium-lab
cd cilium-lab
nano Vagrantfile
```

Windows PowerShell:

```powershell
mkdir cilium-lab
cd cilium-lab
New-Item Vagrantfile -ItemType File
notepad Vagrantfile
```

Aşağıdaki içeriği yapıştırıp dosyayı kaydedin. Dosyanın adı, `.txt` gibi bir uzantı
olmadan tam olarak `Vagrantfile` olmalıdır:

```ruby
# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.require_version ">= 2.4.0"

LAB_CPUS   = Integer(ENV.fetch("LAB_CPUS",   "4"))
LAB_MEMORY = Integer(ENV.fetch("LAB_MEMORY", "8192"))   # MiB

Vagrant.configure("2") do |config|
  config.vm.box      = "bento/ubuntu-24.04"
  config.vm.hostname = "cilium-lab"

  config.vm.synced_folder ".", "/vagrant", disabled: true

  config.vm.provider "virtualbox" do |vb|
    vb.name   = "cilium-course-lab"
    vb.cpus   = LAB_CPUS
    vb.memory = LAB_MEMORY
    vb.gui    = false
  end

  # Docker, kubectl, kind, helm, cilium-cli, hubble-cli
  config.vm.provision "lab-tools", type: "shell",
    path: "https://raw.githubusercontent.com/oziie/cilium-course-bb/main/setup-ubuntu/setup-ubuntu.sh",
    privileged: false

  config.vm.post_up_message = "Cilium course lab VM is up. Open a shell with: vagrant ssh"
end
```

Kurs deposunu klonlamanız gerekmez: Vagrant kurulum script'ini GitHub'dan indirir, ihtiyaç
duyacağınız diğer her şey senaryo adımlarında yer alır.

##### 4. VM'i Oluşturun

```bash
vagrant up
```

İlk çalıştırma 5 ila 15 dakika sürer. Vagrant:

1. işlemcinize uygun `bento/ubuntu-24.04` box'ını (`amd64` veya `arm64`) indirir;
2. 4 vCPU ve 8 GiB belleğe sahip `cilium-course-lab` adlı VirtualBox VM'ini oluşturur;
3. lab araçlarını kurmak için VM içinde [`setup-ubuntu.sh`](https://github.com/oziie/cilium-course-bb/blob/main/setup-ubuntu/setup-ubuntu.sh) script'ini çalıştırır.

Çıktı `Tools installed. No cluster was created` ile, ardından da
`Cilium course lab VM is up.` mesajıyla biter. Fikir vermesi için: test edilen Mac'te box
indirmesi (yaklaşık 1 GiB) yaklaşık 3 dakika, araç kurulumu da yaklaşık 3 dakika sürdü.

`vagrant up` sırasında aşağıdaki mesajlar görünebilir. Bunlar beklenen mesajlardır ve
herhangi bir işlem gerektirmez:

| Mesaj | Neden zararsız |
| --- | --- |
| `Fixed port collision for 22 => 2222. Now on port 22xx.` | 2222 portu bilgisayarınızda zaten kullanımda, bu yüzden Vagrant SSH için başka bir port seçti. `vagrant ssh` bu portu otomatik kullanır. |
| `dpkg-preconfigure: unable to re-open stdin: No such file or directory` | Terminal olmadan çalışan bir paket kurulumu için normaldir. |
| `rehash: warning: skipping ca-certificates.crt,it does not contain exactly one certificate or CRL` | Ubuntu sertifika deposunu güncellerken normaldir. |
| `Run 'newgrp docker' (or log out and back in) before using kind.` | Burada gerekmez: her `vagrant ssh` yeni bir oturum açar, bu yüzden Docker hemen `sudo` olmadan çalışır. |

Vagrant, VM'in durumunu (VirtualBox kimliği ve SSH anahtarı) `Vagrantfile`'ın yanındaki
`.vagrant/` klasöründe tutar. VM var olduğu sürece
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

##### 5. VM'de Bir Shell Açın

Shell açmadan, bilgisayarınızdan hızlı bir kontrol için:

```bash
vagrant ssh -c "docker ps && kind version && cilium version --client"
```

Boş bir konteyner listesi (`permission denied` olmadan), kind sürümü ve cilium-cli
sürümü yazdırılır. Ardından bir shell açın:

```bash
vagrant ssh
```

Senaryoların tüm komutları bu shell den, **VM içinde** çalışır. Araçları kontrol edin:

```bash
docker --version
kubectl version --client
kind --version
helm version --short
cilium version --client
hubble version
docker run --rm hello-world
```

Daha fazla terminal açmak için (örneğin bir port-forward için), başka bir terminal
penceresinde `cilium-lab` klasöründen tekrar `vagrant ssh` çalıştırın.

##### 6. Temiz Bir Snapshot Alın (isteğe bağlı)

VM'de araçlar kuruluyken ama henüz küme yokken şimdi bir snapshot alın. Bir lab VM'i bozuk
bir durumda bırakırsa bu noktaya geri dönebilirsiniz:

```bash
vagrant snapshot save clean          # bilgisayarınızda, cilium-lab klasöründe
vagrant snapshot restore clean       # daha sonra, geri dönmek için
```

##### Günlük Kullanım Komutları

Bunları bilgisayarınızda, `cilium-lab` klasöründe çalıştırın.

| Komut | Ne yapar |
| --- | --- |
| `vagrant up` | VM'i başlatır (provisioning yalnızca ilk seferde çalışır). |
| `vagrant ssh` | VM'de bir shell açar. |
| `vagrant suspend` / `vagrant resume` | VM'i duraklatır ve belleğini, çalışan bir küme dahil, korur. |
| `vagrant halt` | VM'i kapatır. kind kümeleri yeniden başlatmadan her zaman sağ çıkmaz: kümeniz bozulduysa `kind delete cluster` çalıştırın ve senaryonun ilk adımını tekrarlayın. |
| `vagrant reload` | VM'i yeniden başlatır ve CPU/bellek değişikliklerini uygular. |
| `vagrant provision` | VM içinde `setup-ubuntu.sh` script'ini tekrar çalıştırır (zaten kurulu olanları atlar). |
| `vagrant status` | VM'in çalışıp çalışmadığını gösterir. |
| `vagrant destroy` | VM'i ve diskini siler. `Vagrantfile` kalır; `vagrant up` yeni bir VM oluşturur. |

##### Sorun Giderme

| Belirti | Neden / Çözüm |
| --- | --- |
| `VT-x is not available` / `AMD-V is disabled in the BIOS` | BIOS/UEFI ayarlarında Intel VT-x veya AMD-V'yi (bazen "SVM" veya "Virtualization Technology" olarak adlandırılır) açın. |
| Windows: VM çok yavaş, VirtualBox durum çubuğunda yeşil kaplumbağa simgesi var, ya da `vagrant up` `Booting VM...` adımında takılıyor | Hyper-V etkin. "Bellek bütünlüğü"nü (Windows Güvenliği → Cihaz güvenliği → Çekirdek yalıtımı) ve "Hyper-V", "Sanal Makine Platformu" ve "Windows Hiper Yönetici Platformu" Windows özelliklerini kapatıp bilgisayarı yeniden başlatın. Bu işlem WSL 2 ve Docker Desktop'ı da durdurur. |
| `The box 'bento/ubuntu-24.04' could not be found` veya mimariniz için box yok | Vagrant'ı, box'ı işlemci mimarisine göre seçen 2.4.3 veya üzeri bir sürüme güncelleyin. |
| Apple Silicon Mac: `vagrant up`, box indirildikten hemen sonra başarısız oluyor | VirtualBox 7.1 veya üzerini kullanın. Eski sürümler Apple Silicon'da çalışmaz. |
| `vagrant ssh` parola soruyor | Komutu `Vagrantfile`'ın bulunduğu `cilium-lab` klasöründen çalıştırın. |
| `Vagrant cannot forward the specified ports` veya `VirtualBox VM with the name 'cilium-course-lab' already exists` | Önceki bir denemeden kalan VM hâlâ var. `vagrant destroy` çalıştırın ya da VM'i VirtualBox penceresinden silin, ardından `vagrant up` çalıştırın. |
| VM içinde `permission denied while trying to connect to the Docker daemon socket` | VM'den çıkın (`exit`) ve tekrar `vagrant ssh` çalıştırın. |
| Podlar `ContainerCreating` durumunda takılı, `too many open files` | VM'in daha fazla kaynağa ihtiyacı var ya da inotify limitleri uygulanmamış: `vagrant provision`, ardından `vagrant reload` çalıştırın. |
| VM içindeki araçlarla ilgili diğer her şey | [instructions-setup-ubuntu-tr.md](https://github.com/oziie/cilium-course-bb/blob/main/setup-ubuntu/instructions-setup-ubuntu-tr.md#sorun-giderme) dosyasındaki sorun giderme tablosuna bakın. |

##### Sonraki Adım

Ortamınız hazır. **Senaryo 1 — Cilium Kurulumu** ile devam edin ve komutlarını VM içinde,
`vagrant ssh` ile açtığınız shell den çalıştırın.
