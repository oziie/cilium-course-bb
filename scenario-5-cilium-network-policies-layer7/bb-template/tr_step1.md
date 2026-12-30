### Ağ Politikaları (Layer 7)

#### Adım 1 — Kümeyi Oluşturun ve Cilium'u Kurun

Bu senaryoda IP ve portların ötesine geçeceksiniz: bir API'ye yalnızca belirli **HTTP
metot ve yollarına** izin verecek, hassas bir çağrı için bir **header** zorunlu kılacak
ve bir podun internet erişimini tek bir **alan adıyla** sınırlayacaksınız.

```
 ns: frontend           ns: backend                       ns: database
┌─────────────┐  8080  ┌───────────────────────────┐ 6379 ┌─────────────┐
│ web         │──────▶ │ api (nginx)               │────▶ │ redis       │
│ (netshoot)  │  HTTP  │  GET    /api/products     │      │  :6379      │
└─────┬───────┘        │  GET    /api/orders       │      └─────────────┘
      │ 443            │  POST   /api/orders       │
      ▼                │  DELETE /api/orders/{id}  │
 api.github.com        │  GET    /admin            │
 (yalnızca bu ad)      └───────────────────────────┘
 ns: default
┌─────────────┐
│ intruder    │   her yerde engellenmeli
│ (netshoot)  │
└─────────────┘
```

Önce lab kümesini kurun: 1 control-plane ve 2 worker düğümü, ağ eklentisi (CNI)
olarak Cilium.

Bu senaryo için bir çalışma klasörü oluşturun ve klasöre geçin. Senaryonun tüm
komutlarını bu klasörden çalıştırın:

```bash
mkdir -p ~/sc5 && cd ~/sc5
```

Yeni bir terminal açarsanız `cd ~/sc5` ile klasöre geri dönün.

> **Not: Mevcut kümenizi kullanabilirsiniz.** Bu senaryo, Senaryo 1–4 ile aynı küme
> ve Cilium ayarlarını kullanır. O küme hâlâ çalışıyorsa silmeyin: aşağıdaki kind ve
> Cilium kurulum komutlarını atlayın ve `cilium status --wait` komutundan devam edin.
> Kümeniz yoksa tüm komutları çalıştırın.
>
> Sonraki bazı senaryolar yeni bir küme gerektirir. Eski kümeyi ne zaman silmeniz
> gerektiği o senaryolarda açıkça belirtilir.

Senaryo 4'teki kümeyi kullanıyorsanız önce o senaryonun uygulamalarını ve politikalarını
silin, çünkü bu senaryoyla çakışırlar:

```bash
kubectl delete namespace frontend backend database --ignore-not-found
```
```bash
kubectl delete pod intruder -n default --ignore-not-found
```

kind yapılandırma dosyasını yazın ve kümeyi oluşturun. `disableDefaultCNI: true`,
kind'ın varsayılan ağ eklentisini kapatır; böylece pod ağını Cilium yönetebilir:

```bash
cat > light-lab.yaml <<EOF
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
- role: worker
networking:
  disableDefaultCNI: true
EOF
```
```bash
kind create cluster --config light-lab.yaml
```

Cilium'u Helm ile kurun:

```bash
helm repo add cilium https://helm.cilium.io/
```
```bash
helm install cilium cilium/cilium -n kube-system \
  --version 1.18.4 \
  --set cluster.name=kind-kind \
  --set ipam.mode=kubernetes \
  --set operator.replicas=1 \
  --set routingMode=tunnel \
  --set tunnelProtocol=vxlan
```

Cilium hazır olana kadar bekleyin:

```bash
cilium status --wait
```
```bash
kubectl get nodes
```

Katman 7 (L7) politikaları **Envoy** proxy tarafından uygulanır. Cilium bunu zaten her
düğümde `cilium-envoy` DaemonSet'i olarak çalıştırır; ek bir şey etkinleştirmeniz
gerekmez:

```bash
kubectl get -n kube-system daemonset cilium-envoy
```

DaemonSet, her düğümde bir tane olmak üzere `3` hazır pod gösterir.
