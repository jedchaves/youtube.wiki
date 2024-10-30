## Como Instalar e Configurar CSI NFS

### Instalação do CSI Driver com HELM

> [!IMPORTANT]
> Para que a comunicação com o **NFS Server** funcione, é preciso que todos os nós tenham o **nfs client** instalado.
> - Distribuições Like Debian o pacote se chama: `nfs-common`.
> - Distribuições Like Red Hat o pacote se chama: `nfs-utils`.

> [!NOTE]
> É recomendado olhar as referências para entender os parâmetros e mudar o que for preciso.

Instalar o repositório no HELM:
```bash
helm repo add csi-driver-nfs https://raw.githubusercontent.com/kubernetes-csi/csi-driver-nfs/master/charts
```

Instalar o **CSI Driver** no **Kubernetes**:

> [!NOTE]
> Verificar no **Github** qual a última versão estável

```bash
helm install csi-driver-nfs csi-driver-nfs/csi-driver-nfs --namespace kube-system \
--set externalSnapshotter.enabled=true \
--set controller.runOnControlPlane=true \
--set controller.replicas=1
```

Configurar `mountOptions` para `DeleteVolume`:

> [!NOTE]
> Como o `DeleteVolumeRequest` não fornece `mountOptions`, a seguir está a solução alternativa para fornecer `mountOptions` para o `DeleteVolume`. Mais detalhes [aqui](https://github.com/kubernetes-csi/csi-driver-nfs/issues/260).

```bash
kubectl create secret generic mount-options --from-literal mountOptions="nfsvers=3,hard" -n kube-system
```

## Storage Class
Agora podemos criar um `StorageClass` onde iremos apontar nosso servidor de `NFS`:
```yaml
cat <<EOF>> storage-csi-nfs.yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nfs-csi
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"  
provisioner: nfs.csi.k8s.io
parameters:
  server: <ip servidor nfs>
  share: <path do nfs>
  csi.storage.k8s.io/provisioner-secret-name: "mount-options"
  csi.storage.k8s.io/provisioner-secret-namespace: "kube-system"  
reclaimPolicy: Delete
volumeBindingMode: Immediate
allowVolumeExpansion: true
mountOptions:
  - nfsvers=4.1
EOF
```

Instalar o objeto `StorageClass` no **cluster**.
```bash
kubectl apply -f storage-csi-nfs.yaml
```

### Testar Storage Class
[Teste StorageClass](https://github.com/jedchaves/youtube/wiki/teste_storageclass)

## Referência
https://kubernetes.io/docs/concepts/storage/storage-classes/<br>
https://github.com/kubernetes-csi/csi-driver-nfs#readme<br>
https://github.com/kubernetes-csi/csi-driver-nfs/tree/master/charts<br>
https://github.com/kubernetes-csi/csi-driver-nfs/blob/master/docs/driver-parameters.md<br>
https://github.com/kubernetes-csi/csi-driver-nfs/blob/master/deploy/example/storageclass-nfs.yaml<br>
https://github.com/kubernetes-csi/csi-driver-nfs/blob/master/deploy/example/pvc-nfs-csi-dynamic.yaml<br>
