## Instalação e Configuração MetalLB

### Por quê usar o MetalLB

O Kubernetes não oferece uma implementação de Load Balancer para clusters bare-metal. As implementações de Load Balancers de rede que o Kubernetes envia são todas *glue code* que chama várias plataformas IaaS (GCP, AWS, Azure…). Se você não estiver executando em uma plataforma IaaS compatível (GCP, AWS, Azure…), os Load Balancers permanecerão no estado `pending` indefinidamente quando criados.

Os operadores de cluster bare-metal ficam com duas ferramentas menores para trazer o tráfego do usuário para seus clusters, os serviços `NodePort` e `externalIPs`. Ambas as opções têm desvantagens significativas para uso em produção, o que torna os clusters bare-metal cidadãos de segunda classe no ecossistema Kubernetes.

O MetalLB visa corrigir esse desequilíbrio, oferecendo uma implementação de Load Balancer de rede que se integra ao equipamento de rede padrão, para que os serviços externos em clusters bare-metal também “simplesmente funcionem” tanto quanto possível.

### Preparação

Se você estiver usando o kube-proxy no modo IPVS, desde o Kubernetes v1.14.2, você deve habilitar o modo strict ARP.

> [!IMPORTANT]
> Você não precisa disso se estiver usando o kube-router como service-proxy, pois ele habilita o strict ARP por padrão.

Você pode conseguir isso editando a configuração do kube-proxy no cluster atual:

```bash
kubectl edit configmap -n kube-system kube-proxy
```
```yaml
apiVersion: kubeproxy.config.k8s.io/v1alpha1
kind: KubeProxyConfiguration
mode: "ipvs"
ipvs:
  strictARP: true
```

### Instalação via HELM

Adicionar o repositório.
```bash
helm repo add metallb https://metallb.github.io/metallb
helm repo update
```
Instalar o metallb.
```bash
helm install metallb metallb/metallb -n metallb-system --create-namespace
```

Verificar o status dos pods.
```bash
kubectl get pod -n metallb-system
```

Isso implantará o MetalLB em seu cluster, sob o namespace metallb-system. Os componentes do manifesto são:

- A implementação do controlador/sistema metallb. Este é o controlador de todo o cluster que manipula as atribuições de endereço IP.
- O daemonset metallb-system/speaker. Este é o componente que fala o(s) protocolo(s) de sua escolha para tornar os serviços acessíveis.
- As contas de serviço para o controller e o speaker, juntamente com as permissões RBAC de que os componentes precisam para funcionar.

### Definindo os IPs que serão atribuidos aos serviços de Load Balancer

Para atribuir um IP aos serviços, o MetalLB deve ser instruído a fazê-lo por meio do IPAddressPool CR.

Todos os IPs alocados via IPAddressPools contribuem para o pool de IPs que o MetalLB usa para atribuir IPs aos serviços.

Gerar o manifesto conforme descrito abaixo para que seja atribuido um IP range.

> [!IMPORTANT]
> Lembre-se de fazer os ajustes necessários para o IP roteavel dentro da rede. Não utilize os IPs do service network ou pod network, esses funcionam somente dentro do cluster.

```yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: ip-address-pool
  namespace: metallb-system
spec:
  addresses:
  - 192.168.10.0/24
  - 192.168.9.1-192.168.9.5
  - fc00:f853:0ccd:e799::/124
```

Várias instâncias de IPAddressPools podem coexistir e os endereços podem ser definidos por CIDR, por intervalo, e os endereços IPV4 e IPV6 podem ser atribuídos.

### Anunciar os IPs de serviço

Depois que os IPs são atribuídos a um serviço, eles devem ser anunciados.

A configuração específica depende do(s) protocolo(s) que você deseja usar para anunciar IPs de serviço.

Neste documento iremos tratar somente a configuração via L2.

### Configuração Layer 2

O modo Layer 2 é o mais simples de configurar: em muitos casos, você não precisa de nenhuma configuração específica de protocolo, apenas endereços IP.

O modo de camada 2 não requer que os IPs sejam vinculados às interfaces de rede dos workers node. Ele funciona respondendo diretamente a solicitações ARP em sua rede local, para fornecer o endereço MAC da máquina aos clientes.

Para anunciar o IP vindo de um IPAddressPool, uma instância L2Advertisement deve ser associada ao IPAddressPool.

Por exemplo, a configuração a seguir fornece controle do MetalLB sobre IPs de **192.168.56.240 a 192.168.56.250** e configura o modo Layer 2:
```yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: ip-address-pool
  namespace: metallb-system
spec:
  addresses:
  - 192.168.56.240-192.168.56.250
```
```yaml
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: l2-advertisement
  namespace: metallb-system
spec:
  ipAddressPools:
  - ip-address-pool
```

### Referências

https://metallb.universe.tf/installation/<br>
https://metallb.universe.tf/configuration/