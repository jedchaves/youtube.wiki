# Como Criar um Cluster Kubernetes com Alta Disponibilidade

## Pré-requisitos Debian 11

Aqui estão os pré-requisitos para o **Debian 11**.

Instalação dos pacotes necessários para a utilização do **Kubernetes**.

```bash
sudo apt install -y vim apt-transport-https ca-certificates curl gnupg lsb-release nfs-common chrony
```

Criar diretório para a instalação da chave publica.

```bash
sudo mkdir -p /etc/apt/keyrings
sudo chmod 755 -R /etc/apt/keyrings
```

Download da chave publica do Docker.

```bash
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```

Adicionar o repo Docker.

```bash
sudo echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
```

Instalar ultima versão do **Containerd**.

```bash
sudo apt install containerd.io
```

Marcar para não atualizar junto com o `apt upgrade`.

```bash
sudo apt-mark hold containerd.io
```

Download da chave publica do Kubernetes.

```bash
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.25/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

Instalar o repo do Kubernetes.

```bash
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.25/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
```

Listar as versões disponíveis.

```bash
sudo apt update
sudo apt list -a kubelet | awk '{ print $2 }' | head -n 20
```

Instalar o Kubernetes versão `1.25.16-1.1`.

```bash
sudo apt install -y kubelet=1.25.16-1.1 kubeadm=1.25.16-1.1 kubectl=1.25.16-1.1
```

Marcar para não atualizar junto com o `apt upgrade`.

```bash
sudo apt-mark hold kubelet kubeadm kubectl
```

## Pré-requisitos Rocky Linux 8

Aqui estão os pré-requisitos para o **Rocky Linux 8**.

Instalação dos pacotes necessários para a utilização do **Kubernetes**.

```bash
sudo yum install -y vim nfs-utils chrony
```

Adicionar o repo Docker.

```bash
sudo dnf config-manager --add-repo=https://download.docker.com/linux/rhel/docker-ce.repo
```

Editar o repo Docker para evitar que o Containerd atualize durante o yum upgrade.

```bash
sudo vim /etc/yum.repos.d/docker-ce.repo
```

No final do `docker-ce-stable` adicionar o conteúdo `exclude=containerd.io` ao final. Deve ficar semelhante ao mostrado abaixo:

```bash
[docker-ce-stable]
...
exclude=containerd.io
```

Instalar ultima versão do **Containerd**.

```bash
sudo yum install -y containerd.io --disableexcludes=docker-ce-stable
```

Instalar o repo do Kubernetes.

```bash
cat <<EOF | sudo tee /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.25/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.25/rpm/repodata/repomd.xml.key
exclude=kubelet kubeadm kubectl cri-tools kubernetes-cni
EOF
```

Listar as versões disponíveis.

```bash
sudo yum list kubelet --showduplicates --disableexcludes=kubernetes
```

Instalar o Kubernetes versão `1.25.16-1.1`.

```bash
sudo yum install -y kubelet-1.25.5-0 kubeadm-1.25.5-0 kubectl-1.25.5-0 --disableexcludes=kubernetes
```

Desativar o `firewalld`.

```bash
sudo systemctl disable firewalld.service
```

Desativar o `selinux`.

```bash
sudo sed -i 's|^SELINUX=enforcing$|SELINUX=disabled|' /etc/selinux/config
```

## Pré-requisitos Comuns ao Debian e Rocky Linux

Configurar os módulos de kernel necessários para o **K8S/Containerd**.

```bash
cat << EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
nf_nat
xt_REDIRECT
xt_owner
iptable_nat
iptable_mangle
iptable_filter
EOF
```

Configurar alguns parâmetros do sistema para **Containerd**.

```bash
cat << EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF
```

Criar o arquivo de configuração do Containerd.

```bash
containerd config default | sudo tee /etc/containerd/config.toml > /dev/null
```

Ajustar o `cgroupdrive` do Containerd.

```bash
sudo sed -i 's|SystemdCgroup = false|SystemdCgroup = true|g' /etc/containerd/config.toml
```

Verificar qual versão do `cgroup`.

```bash
stat -fc %T /sys/fs/cgroup/
```

Se mostrar `tmpfs` significa que é versão 1, se mostrar `cgroup2fs`, significa que é versão 2.

Habilitar o `containerd` e `kubelet`.

```bash
sudo systemctl enable --now kubelet
sudo systemctl enable --now containerd
```

Desativar o `swap`.

```bash
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
```

> #### 🚨 **Nota Importante**
> **Não esquecer de validar os itens abaixo:**

* Configurar o chrony.conf;
* Validar o timezone.

Reiniciar o servidor para ter certeza que todos os módulos subiram.

```bash
sudo reboot
```

Baixar as imagens do Kubernetes.

```bash
sudo kubeadm config images pull
```

## Configuração do Loadbalancer [keepalived]

[Configuração keepalived](conf_keepalived)

## Configuração do Primeiro Control Plane

Validar se as informações abaixo estão configuradas corretamente:

* Validar o hosts;
* Validar o hostname;

Os demais nodes (control-plane/worker) devem executar os comandos fornecido pela instalação do `kubeadm` no node primário.

> #### ⚠️ **Atenção**
> **O comando abaixo deve ser executado somente no primeiro node do Control Plane.**

```bash
sudo kubeadm init --control-plane-endpoint "<dns do cluster>:6443" \
--upload-certs \
--node-name `hostname -s` \
--pod-network-cidr=172.20.0.0/16 \
--service-cidr=172.19.0.0/16 \
--apiserver-cert-extra-sans=<ip do vrrp>
```

Criando `kubeconfig` para gerenciar o cluster Kubernetes.

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

## Configuração do CNI

Para que haja comunicação entre os `PODs`, é necessário instalar um plugin CNI (Container Network Interface), existem vários, mas nesse documento iremos utilizar o `flannel`.

```bash
curl -O https://raw.githubusercontent.com/flannel-io/flannel/master/Documentation/kube-flannel.yml
```

Editar o manifesto e alterar onde está a rede 10.244.0.0/16 para a mesma rede do `pod-network-cidr`.

```bash
vim kube-flannel.yml
```

Instalar o `flannel`.

```bash
kubectl apply -f kube-flannel.yml
```

## Verificação do Cluster

Verificando se o cluster está UP.

```bash
kubectl get nodes
```

## Configuração dos Demais Control Planes

Validar se as informações abaixo estão configuradas corretamente:

* Validar o hosts;
* Validar o hostname;

Executar o `kubeadm join` fornecido pelo `kubeadm init` executado anteriormente no primeiro node Control Plane.

```bash
sudo kubeadm join <IP VIP>:6443 \
--token <token> \
--node-name `hostname -s` \
--discovery-token-ca-cert-hash <hash> \
--control-plane \
--certificate-key <cert key>
```

## Configuração dos Worker

Validar se as informações abaixo estão configuradas corretamente:

* Validar o hosts;
* Validar o hostname;

Executar o `kubeadm join` fornecido pelo `kubeadm init` executado anteriormente no primeiro node Control Plane.

```bash
sudo kubeadm join <IP VIP>:6443 \
--token <token> \
--node-name `hostname -s` \
--discovery-token-ca-cert-hash <hash>
```

Editar a label do **Worker**.

```bash
kubectl label node <nome do worker> node-role.kubernetes.io/worker=
```

## Deploy de uma Aplicação de Teste

Agora para validarmos se o cluster está funcional, podemos fazer o deploy de uma aplicação de teste.

```bash
kubectl apply -f https://raw.githubusercontent.com/jedchaves/youtube/main/manifestos/nginx-deploy.yaml
```

Verificando se o `POD` já está em execução.

```bash
kubectl get pod
```

Depois que o `POD` estiver com o status `Running`, testar o acesso pelo navegador.
> http://[IP VIP]:30001

Remover o deploy de teste.

```bash
kubectl delete -f https://raw.githubusercontent.com/jedchaves/youtube/main/manifestos/nginx-deploy.yaml
```

## Referências

https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/<br>
https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/<br>
https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/high-availability/<br>
https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/<br>
https://kubernetes.io/docs/reference/setup-tools/kubeadm/<br>
https://kubernetes.io/docs/reference/setup-tools/kubeadm/kubeadm-init/<br>
https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/ha-topology/<br>
https://github.com/kubernetes/kubeadm/blob/main/docs/ha-considerations.md#options-for-software-load-balancing<br>