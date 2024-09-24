## Instalação Ingress Nginx

Esse documento explica como fazer a instalação do **Ingress Nginx** em um ambiente `bare-metal`.

> [!WARNING]
> Verificar a matriz de compatibilidade do **Ingress Nginx** com o **Kubernetes**.

### Configuração Repositório HELM

Adicionar o repositório do **Ingress Nginx** no HELM.
```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
```

Atualizar os repositórios do HELM.
```bash
helm repo update
```

### Instalação Ingress Nginx

Podemos fazer a instalação padrão do **Ingress Nginx** ou podemos personalizar a instalação alterando alguns valores no `values`.

#### Instalação Padrão

> [!WARNING]
> Essa instalação vai funcionar quando o ambiente `bare-metal` tiver o `metallb` instalado e configurado, caso contrário devemos instalar usando `DaemonSet` e `hostNetwork`.

Para fazer a instalação padrão basta executar o comando abaixo:
```bash
helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx --namespace ingress-nginx --create-namespace
```

Verificar se os pods subiram sem problema.
```bash
kubectl get pod -n ingress-nginx
```

#### Instalação Personalizada [DaemonSet e hostNetwork]

Para ambientes `bare-metal` sem o `metallb` podemos configurar o **Ingress Nginx** para responder as requisições pelo IP dos nós do cluster.

Para isso vamos obter o `values` para podermos fazer as edições necessárias e depois instalar ou atualizar o **Ingress Nginx**.
```bash
helm show values ingress-nginx/ingress-nginx > values.yaml
```

Agora que temos os valores que podem ser editados, iremos alterar o `kind` e o `hostNetwork`.
```bash
vim values.yaml
```

Depois que editarmos, ele deve ficar parecendo com o conteúdo abaixo:
```yaml
controller:
  kind: DaemonSet
  hostNetwork: true
```

Podemos criar um novo arquivo de **values.yaml** somente com esses dados, pois serão os únicos que serão alterados, ou manter o original com todos os dados, isso é opcional.

Agora vamos fazer a instalação ou upgrade de uma instalação já existente com o comando abaixo:
```bash
helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx --namespace ingress-nginx --create-namespace -f values.yaml
```

Só muda que agora passamos os valores que serão alterados, o restante permanece igual.

Verificar se os pods subiram sem problema.
```bash
kubectl get pod -n ingress-nginx
```

> [!IMPORTANT]
> O `DaemonSet` vai criar uma réplica do pod em cada `worker`, dependendo de como o cluster estiver configurado, réplicas poderão ser criadas no `control plane` também.
> Sendo assim, os apontamentos devem ser feitos somente para os IPs dos nós que receberam uma réplica, pois as requisições serão atendidas somente pelos nós onde tem alguma replica do **Ingress Nginx** rodando.

### Configuração básica do Ingress

Abaixo temos uma entrada padrão com **HTTP**.
Podemos fazer os ajustes e salvar em um arquivo YAML.
```bash
vim ingress-apache.yaml
```

Deve ficar parecido com exemplo abaixo:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: apache
spec:
  rules:
  - host: teste.lab.lan
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: apache
            port:
              number: 80
  ingressClassName: nginx
  ```

Aplicar o **Ingress** no cluster.
```bash
kubectl apply -f ingress-apache.yaml
```

Podemos fazer um teste usando o `cURL`.
```bash
curl http://teste.lab.lan
```

### Referências
https://kubernetes.github.io/ingress-nginx/<br>
https://kubernetes.github.io/ingress-nginx/deploy/#quick-start<br>
https://github.com/kubernetes/ingress-nginx<br>
https://kubernetes.github.io/ingress-nginx/user-guide/basic-usage/<br>
