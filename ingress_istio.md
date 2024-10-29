## Instalação Ingress Istio

Esse documento explica como fazer a instalação do **Istio** em um ambiente `bare-metal`.

> [!WARNING]
> Verificar a matriz de compatibilidade do **Istio** com o **Kubernetes**.

### Configuração Repositório HELM

Adicionar o repositório do **Istio** no HELM.
```bash
helm repo add istio https://istio-release.storage.googleapis.com/charts
```

Atualizar os repositórios do HELM.
```bash
helm repo update
```

### Instalação Istio

Podemos fazer a instalação padrão do **Istio** ou podemos personalizar a instalação alterando alguns valores no `values`.

> [!WARNING]
> Essa instalação vai funcionar quando o ambiente `bare-metal` tiver o `metallb` instalado e configurado.

#### Istio Base
Instale o chart base do `Istio`, que contém as *Custom Resource Definitions* (CRDs) de todo o cluster e que devem ser instaladas antes da implantação do *control plane* do `Istio`:
```bash
helm install istio-base istio/base -n istio-system --create-namespace
```

#### Istio Discovery
Instale o chart de discovery do `Istio`, que implanta o serviço **istiod**:
```bash
helm install istiod istio/istiod -n istio-system
```

#### Istio Gateway
Instale a controladora do `Istio` para que possamos criar as entradas.
```bash
helm install istio-ingress istio/gateway -n istio-ingress --create-namespace
```

O Gateway descreve um balanceador de carga operando na borda do mesh, recebendo conexões HTTP/TCP de entrada ou saída. A especificação descreve um conjunto de portas que devem ser expostas, o tipo de protocolo a ser utilizado, a configuração de SNI para o balanceador de carga, etc.

#### Verificar Pods
Verificar se os pods subiram sem problema.
```bash
kubectl get pod -n istio-system
```
```bash
kubectl get pod -n istio-ingress
```

### Configuração Gateway HTTP
Abaixo temos uma entrada padrão com **HTTP**.
Podemos fazer os ajustes e salvar em um arquivo YAML.

Deve ficar parecido com exemplo abaixo:
```yaml
cat <<EOF>> gw-http.yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: gw-http
  namespace: istio-ingress
spec:
  selector:
    istio: ingress
  servers:
  - hosts:
    - "*.lab.lan"
    port:
      name: http
      number: 80
      protocol: HTTP
EOF
```

Aplicar o **Gateway** no cluster.
```bash
kubectl apply -f gw-http.yaml
```

O `selector istio` pode ser obtido com o seguinte comando:
```bash
kubectl get deploy -n istio-ingress -o wide
```

### Configuração Virtual Service
Agora que temos o **Gateway** criado, devemos criar um **Virtual Service** para cada aplicação que queremos acessar.

Podemos fazer os ajustes e salvar em um arquivo YAML.

Deve ficar parecido com exemplo abaixo:
```yaml
cat <<EOF>> vs-sitea.yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: site-a
  namespace: site-a
spec:
  gateways:
  - istio-ingress/gw-http
  hosts:
  - site-a.lab.lan
  http:
  - match:
    - uri:
        prefix: /
    route:
    - destination:
        host: site-a
        port:
          number: 8080
EOF
```

Aplicar o **Virtual Service** no cluster.
```bash
kubectl apply -f vs-sitea.yaml
```

### Configuração Gateway HTTPS
Para que o site seja acessado via **HTTPS** é preciso ter um certificado **SSL**.<br>
No `Kubernetes` devemos criar um **secret** com o type **TLS** para que o `Istio` possa ter acesso ao certificado.

O **secret** pode ser criado usando `kubectl create` ou usando o `YAML`, abaixo temos o exemplo das duas formas.

O YAML ficará parecido com o exemplo abaixo:
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: lab.lan-ssl
  namespace: istio-ingress
data:
  tls.crt: base64 encoded cert
  tls.key: base64 encoded key
type: kubernetes.io/tls
```

Agora por linha de comando podemos usar o comando abaixo:
```bash
kubectl create secret tls lab.lan-ssl --cert lab.lan.crt --key lab.lan.key -n istio-ingress
```

> [!IMPORTANT]
> O **secret** deve ficar no mesmo **namespace** que a **Controladora**.

Agora que temos o **secret** criado, podemos editar o **Gateway** existente ou criar um novo.

Deve ficar parecido com exemplo abaixo:
```yaml
cat <<EOF>> gw-https.yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: gw-https
  namespace: istio-ingress
spec:
  selector:
    istio: ingress
  servers:
  - hosts:
    - "*.lab.lan"
    port:
      name: https
      number: 443
      protocol: HTTPS
    tls:
      credentialName: lab.lan-ssl
      mode: SIMPLE
  - hosts:
    - "*.lab.lan"
    port:
      name: http
      number: 80
      protocol: HTTP
    tls:
      httpsRedirect: true
EOF
```

Aplicar o **Gateway** no cluster.
```bash
kubectl apply -f gw-https.yaml
```

### Ajustes SSL
Em alguns casos pode ser necessário ajustar a **versão do Protocolo TLS** ou as **cifras** suportadas.

Nesse caso devemos fazer os ajustes no objeto **Gateway** e deve ficar parecido com o exemplo abaixo:
```yaml
cat <<EOF>> gw-https-tlsv1.yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: gw-https-tlsv1
  namespace: istio-ingress
spec:
  selector:
    istio: ingress-tlsv1
  servers:
  - hosts:
    - "site-a.lab.lan"
    port:
      name: https
      number: 443
      protocol: HTTPS
    tls:
      cipherSuites:
      - ECDHE-RSA-AES128-GCM-SHA256
      - ECDHE-RSA-AES256-GCM-SHA384
      - AES128-SHA
      - AES256-SHA
      minProtocolVersion: TLSV1_1
      credentialName: lab.lan-ssl
      mode: SIMPLE
  - hosts:
    - "site-a.lab.lan"
    port:
      name: http
      number: 80
      protocol: HTTP
    tls:
      httpsRedirect: true
EOF
```      

Aplicar o **Gateway** no cluster.
```bash
kubectl apply -f gw-https-tlsv1.yaml
```

> [!CAUTION]
> Por motivos de segurança, o **TLSv1**, não deve ser utilizado!

> [!NOTE]
> Para que 2 `Gateways` usando o mesmo domínio funcionem, é preciso criar uma nova **controladora**, 1 para cada `Gateway`, caso contrário o `Istio` não saberá tratar as requisições.

### Criar Controladora Secundária
Caso a gente precise tratar o tráfego do mesmo dominio de forma distinta, criar 2 `Gateways` não é o suficiente, para que funcione precisamos criar 2 `Controladoras`.

Instalação da segunda `Controladora` com seletores únicos.
```bash
helm install istio-ingress-tlsv1 istio/gateway -n istio-ingress --set labels.app=istio-ingress-tlsv1 --set labels.istio=ingress-tlsv1
```

### Testar Protocolos e Cifras
Podemos usar o `testssl` ou o `nmap` para validarmos se o Protocolo TLS e as cifras foram aplicadas.
```bash
testssl --quiet -s -p -P https://site-a.lab.lan
```
```bash
nmap -Pn -p 443 --script ssl-enum-ciphers site-a.lab.lan
```

### Referências
https://istio.io/latest/docs/releases/supported-releases/<br>
https://istio.io/latest/docs/setup/install/helm/<br>
https://istio.io/latest/docs/tasks/traffic-management/ingress/ingress-control/<br>
https://istio.io/latest/docs/concepts/traffic-management/<br>
https://istio.io/latest/docs/reference/config/networking/gateway/<br>
https://wiki.mozilla.org/Security/Server_Side_TLS<br>
