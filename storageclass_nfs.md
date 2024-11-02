## Como Instalar e Configurar CSI NFS

### Instalação do CSI Driver com Helm

> [!IMPORTANT]
> Para que a comunicação com o **NFS Server** funcione, é preciso que todos os nós tenham o **nfs client** instalado.
> - Distribuições Like Debian o pacote se chama: `nfs-common`.
> - Distribuições Like Red Hat o pacote se chama: `nfs-utils`.

> [!NOTE]
> É recomendado olhar as referências para entender os parâmetros e mudar o que for preciso.

Adicionar o repositório no `CSI NFS` no Helm:
```bash
helm repo add csi-driver-nfs https://raw.githubusercontent.com/kubernetes-csi/csi-driver-nfs/master/charts
```

Atualizar o **chart** dos repositórios:
```bash
helm repo update
```

Instalar o **CSI Driver** no **Kubernetes**:
```bash
helm install csi-driver-nfs csi-driver-nfs/csi-driver-nfs --namespace kube-system \
--set externalSnapshotter.enabled=true \
--set controller.runOnControlPlane=true \
--set controller.replicas=1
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
reclaimPolicy: Delete
volumeBindingMode: Immediate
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
