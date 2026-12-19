# Kurulum — Lablar için Ubuntu Makinesinin Hazırlanması

> **Not:** Bu adım, bu repodaki tüm senaryoların ön koşuludur. Lablar sizin kendi
> ortamınızda çalışır: Bulut Bilisimciler (BB) platformu talimatları gösterir, ancak
> Cilium'un ihtiyaç duyduğu ayrıcalıklı (privileged) ortamı sağlamaz.

Lab ortamını kurmak için bir yol seçin:

| Elinizde olan | Kullanın |
| --- | --- |
| Windows, macOS veya Ubuntu olmayan bir Linux | **[Vagrant + VirtualBox VM](vagrant/instructions-vagrant-tr.md)** (önerilen). Bir Ubuntu VM'i oluşturur ve bu sayfanın script'ini sizin için içinde çalıştırır. |
| Lablar için ayırabileceğiniz bir Ubuntu 22.04 / 24.04 makinesi veya VM'i | Bu sayfa. |

Lab araçlarını bir Ubuntu makinesine kurmak için bu sayfayı izleyin: Docker,
[kind](https://kind.sigs.k8s.io/), kubectl, Helm ve Cilium/Hubble CLI'ları.

Bu sayfa bir cluster **oluşturmaz**. Her senaryo farklı bir küme yapısına ihtiyaç duyar, bu
yüzden her senaryo klasörü kendi kind yapılandırmasını içerir ve kümesini başlangıçta
kendisi oluşturur.

**Test edilen ortam:** Ubuntu 22.04 LTS ve 24.04 LTS (`amd64` ve `arm64`).

**Önerilen kaynaklar:** 4 vCPU, 8 GiB RAM, 20 GiB boş disk. Bu kaynakların altında kalan ortamlar, senaryoların Cilium, Envoy ve
Hubble çalıştıran çok düğümlü kind clustler ı altında zorlanabilir.

---

## Seçenek A — Otomatik (önerilen)

Script tüm CLI'ları kurar. Idempotent'tir: tekrar çalıştırıldığında zaten kurulu olanları
atlar.

```bash
git clone https://github.com/<your-org>/cilium-course-bb.git
cd cilium-course-bb/setup-ubuntu
./setup-ubuntu.sh
```

Script kullanıcınızı `docker` grubuna ekler; bu yalnızca yeni bir oturumda geçerli olur.
kind'ı kullanmadan önce oturumu yenileyin:

```bash
newgrp docker           # ya da oturumu kapatıp tekrar açın
```

Ardından [Ortamı Doğrulayın](#ortamı-doğrulayın) bölümüne geçin.

---

## Seçenek B — Manuel, adım adım

Her bileşeni anlamak istiyorsanız veya script dağıtımınızda başarısız olursa bu bölümü
izleyin.

### 1. Docker Engine'i Kurun

kind her Kubernetes düğümünü bir Docker konteyneri olarak çalıştırır, bu yüzden tek
zorunlu bağımlılık Docker'dır.

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg

sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin
```

Docker'ı `sudo` olmadan çalıştırın:

```bash
sudo usermod -aG docker "$USER"
newgrp docker            # ya da oturumu kapatıp tekrar açın
docker run --rm hello-world
```

> **Not:** Ubuntu arşivindeki `docker.io` paketini veya Snap paketini **kullanmayın**.
> İkisi de daha eskidir ve Snap kısıtlamaları (confinement) kind'ın bind mount'larını
> sıklıkla bozar.

### 2. kubectl'i Kurun

```bash
KUBECTL_VERSION=$(curl -fsSL https://dl.k8s.io/release/stable.txt)
ARCH=$(dpkg --print-architecture)

curl -fsSLO "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/${ARCH}/kubectl"
curl -fsSLO "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/${ARCH}/kubectl.sha256"
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check

sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl kubectl.sha256

kubectl version --client
```

### 3. kind'ı Kurun

```bash
KIND_VERSION=$(curl -fsSL https://api.github.com/repos/kubernetes-sigs/kind/releases/latest \
  | grep -m1 '"tag_name"' | cut -d'"' -f4)
ARCH=$(dpkg --print-architecture)

curl -fsSLo ./kind "https://kind.sigs.k8s.io/dl/${KIND_VERSION}/kind-linux-${ARCH}"
sudo install -o root -g root -m 0755 ./kind /usr/local/bin/kind
rm ./kind

kind --version
```

### 4. Helm'i Kurun

Cilium, Senaryo 1'de Helm ile kurulur.

```bash
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version --short
```

### 5. Cilium CLI'ı Kurun

```bash
CILIUM_CLI_VERSION=$(curl -fsSL https://raw.githubusercontent.com/cilium/cilium-cli/main/stable.txt)
CLI_ARCH=$(dpkg --print-architecture)

curl -fsSL --remote-name-all \
  "https://github.com/cilium/cilium-cli/releases/download/${CILIUM_CLI_VERSION}/cilium-linux-${CLI_ARCH}.tar.gz{,.sha256sum}"
sha256sum --check "cilium-linux-${CLI_ARCH}.tar.gz.sha256sum"

sudo tar -C /usr/local/bin -xzf "cilium-linux-${CLI_ARCH}.tar.gz"
rm "cilium-linux-${CLI_ARCH}.tar.gz"{,.sha256sum}

cilium version --client
```

### 6. Hubble CLI'ı Kurun

Senaryo 6'da (Gözlemlenebilirlik) gereklidir. Sürüm, labların kurduğu Cilium minor
sürümüne (1.18) sabitlenmiştir: daha yeni bir CLI, Cilium 1.18'e karşı `invalid fieldmask`
hatasıyla başarısız olur.

```bash
HUBBLE_VERSION=v1.18.6
HUBBLE_ARCH=$(dpkg --print-architecture)

curl -fsSL --remote-name-all \
  "https://github.com/cilium/hubble/releases/download/${HUBBLE_VERSION}/hubble-linux-${HUBBLE_ARCH}.tar.gz{,.sha256sum}"
sha256sum --check "hubble-linux-${HUBBLE_ARCH}.tar.gz.sha256sum"

sudo tar -C /usr/local/bin -xzf "hubble-linux-${HUBBLE_ARCH}.tar.gz"
rm "hubble-linux-${HUBBLE_ARCH}.tar.gz"{,.sha256sum}

hubble version
```

### 7. Host inotify Limitlerini Yükseltin

Her kind düğümü kendi kubelet'i ve containerd'si olan bir konteynerdir ve her biri host
üzerindeki inotify watch'larını tüketir. Ubuntu'nun varsayılan değerleri çok düğümlü bir
küme için fazla düşüktür; belirtileri, belirgin bir neden olmadan `ContainerCreating`
durumunda takılan podlar veya `CrashLoopBackOff` durumundaki agent'lardır.

```bash
sudo tee /etc/sysctl.d/99-kind.conf > /dev/null <<'SYSCTL'
fs.inotify.max_user_watches = 524288
fs.inotify.max_user_instances = 512
SYSCTL

sudo sysctl --system
```

---

## Ortamı Doğrulayın

```bash
docker --version
kubectl version --client
kind --version
helm version --short
cilium version --client
hubble version
```

Docker'ın `sudo` olmadan çalıştığını doğrulayın; kind'ın küme oluşturabilmesi için bu
gereklidir:

```bash
docker run --rm hello-world
```

---

## Temizlik ve Sıfırlama

Her senaryo kendi kümesini oluşturur. İşiniz bittiğinde bir kümeyi kaldırmak için:

```bash
# Kümeleri listeleyin, ardından birini adıyla silin
kind get clusters
kind delete cluster --name kind

# Önbelleğe alınmış düğüm imajlarının kullandığı diski geri kazanın
docker system prune -a
```

---

## Sorun Giderme

| Belirti | Neden / Çözüm |
| --- | --- |
| `permission denied while trying to connect to the Docker daemon socket` | Grup üyeliği yenilenmemiş. `newgrp docker` çalıştırın ya da oturumu kapatıp tekrar açın. |
| `ERROR: failed to create cluster: node(s) already exist` | Bu ada sahip bir küme var. Önce `kind delete cluster --name kind` çalıştırın. |
| Cilium kurulduktan **sonra** düğümler `NotReady` durumunda kalıyor | Agent'ı kontrol edin: `kubectl -n kube-system get pods -l k8s-app=cilium` ve `kubectl -n kube-system logs ds/cilium`. |
| Podlar `ContainerCreating` durumunda takılı, agent'lar yeniden başlıyor | inotify limitleri — bkz. [7. adım](#7-host-inotify-limitlerini-yükseltin). |
| kubelet veya containerd loglarında `too many open files` | Yukarıdakiyle aynı inotify nedeni. |
| Küme oluşturma imaj çekerken zaman aşımına uğruyor | Düğüm imajını önceden çekin: `docker pull kindest/node:<tag>`, ardından tekrar çalıştırın. |
| Ubuntu bir VM içinde çalışıyor | VM'e 4 vCPU / 8 GiB verin ve cgroup v2'nin etkin olduğunu doğrulayın: `stat -fc %T /sys/fs/cgroup` komutu `cgroup2fs` yazdırmalıdır. |

---

## Sonraki Adım

**[Senaryo 1 — Cilium Kurulumu](../scenario-1-installation-cilium/instructions-scenario-1.md)**
ile devam edin.
