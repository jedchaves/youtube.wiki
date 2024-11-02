## Instalação Kubernetes Metrics Server

O `Metrics Server` é uma fonte escalável e eficiente de métricas de recursos de contêiner para pipelines de escalonamento automático incorporados ao **Kubernetes**.

O `Metrics Server` coleta métricas de recursos dos **Kubelets** e as expõe no apiserver do **Kubernetes** através da `Metrics API`, para uso pelo Horizontal Pod Autoscaler e Vertical Pod Autoscaler. A `Metrics API` também pode ser acessada pelo `kubectl top`, facilitando a depuração dos pipelines de escalonamento automático.

> [!CAUTION]
> O `Metrics Server` é destinado apenas para fins de escalonamento automático. Por exemplo, não o utilize para encaminhar métricas para soluções de monitoramento ou como fonte de métricas para essas soluções. Nesses casos, colete as métricas diretamente do endpoint `/metrics/resource` do **Kubelet**.

O Metrics Server oferece:

- Uma única implantação que funciona na maioria dos clusters (consulte os Requisitos);
- Escalonamento automático rápido, coletando métricas a cada 15 segundos;
- Eficiência de recursos, utilizando 1 milicore de CPU e 2 MB de memória para cada nó em um cluster;
- Suporte escalável para clusters de até 5.000 nós.

### Instalação via Helm

O `Metrics Server` pode ser instalado via manifesto ou **Helm**, aqui usaremos o **Helm**.

Adicionar o repositório:
```bash
helm repo add metrics-server https://kubernetes-sigs.github.io/metrics-server/
```

> [!NOTE]
> Existe um problema de validação do certificado auto-assinado, para resolver devemos editar o **values**.

Obter os valores do **chart**.
```bash
helm show values metrics-server/metrics-server > valores.yaml
```

Adicionar `--kubelet-insecure-tls` na parte de argumentos, o `valores.yaml`, depois de editado, deve ficar parecido com o conteúdo abaixo:
```yaml
defaultArgs:
  - --cert-dir=/tmp
  - --kubelet-preferred-address-types=InternalIP,ExternalIP,Hostname
  - --kubelet-use-node-status-port
  - --metric-resolution=15s
  - --kubelet-insecure-tls
```

Instalar o **chart** com **values** editados:
```bash
helm upgrade --install metrics-server metrics-server/metrics-server -n kube-system -f valores.yaml
```

### Obter as Métricas
Depois que o **pod** subir, podemos obter algumas métricas dos nós e **pods**.

Métrica do nó:
```bash
kubectl top node
```

Métrica do **pod**:
```bash
kubectl top pod
```

### Referências
https://github.com/kubernetes-sigs/metrics-server<br>
https://artifacthub.io/packages/helm/metrics-server/metrics-server
