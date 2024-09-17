## Como Atualizar um Cluster Kubernetes Criado com Kubeadm

> A ordem de atualização deve ser a seguinte:
> 
> 1. Control Plane primário;
> 2. Demais Control Planes;
> 3. Workers.

> #### ⚠️ **Atenção**
> **Esse documento mostra como fazer a atualização da versão 1.25 para a 1.26.<br>**
> **Mais detalhes podem ser vistos na documentação oficial do Kubernetes.**

### Antes de começar

- Certifique-se de ler as **notas de lançamento** com atenção.<br>
- O cluster deve usar um **control plane** estático e pods etcd ou etcd externo.<br>
- Certifique-se de fazer **backup** de todos os componentes importantes, como o armazenado do banco de dados. A atualização do `kubeadm` não afeta os workloads, apenas os componentes internos do Kubernetes, mas os **backups** são sempre uma prática recomendada.

### Mudar o Repositório de Arquivos

Se estiver usando repositórios de pacotes da comunidade **(pkgs.k8s.io)**, você precisará habilitar o repositório de pacotes para a versão desejada do Kubernetes.

> #### ⚠️ **Atenção**
> **Os repositórios de pacotes legados **(apt.kubernetes.io e yum.kubernetes.io)** foram descontinuados e congelados a partir de 13 de setembro de 2023. O uso dos novos repositórios de pacotes hospedados em **pkgs.k8s.io** é altamente recomendado e obrigatório para instalar versões do Kubernetes lançadas após 13 de setembro de 2023. Os repositórios legados obsoletos e seu conteúdo podem ser removidos a qualquer momento no futuro e sem aviso prévio. Os novos repositórios de pacotes fornecem downloads para versões do Kubernetes a partir da v1.24.0.**

Caso ainda esteja usando o repositório legado, remover o antigo e configurar o novo.

```bash
cat << EOF | tee /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.26/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.26/rpm/repodata/repomd.xml.key
exclude=kubelet kubeadm kubectl cri-tools kubernetes-cni
EOF
```
## DETERMINAR PARA QUAL VERSÃO ATUALIZAR

```
yum list --showduplicates kubeadm --disableexcludes=kubernetes
```
> Encontre a versão 1.26 mais recente na lista.<br>
> Deve se parecer com 1.26.x-0, onde x é o patch mais recente.

### ATUALIZANDO OS CONTROL PLANES

O procedimento de atualização nos nós do Control Plane devem ser executados um nó por vez.<br>
O nó deve ter o arquivo `/etc/kubernetes/admin.conf`.

#### Control Plane Primário

- Atualizar o `kubeadm`.
> Substitua x em 1.26.x-0 pela versão mais recente do patch.
```bash
yum install -y kubeadm-1.26.x-0 --disableexcludes=kubernetes
```

- Verificar se o kubeadm foi para a versão desejada.
```bash
kubeadm version -o short
```

- Verificar o plano de atualização.
```bash
kubeadm upgrade plan
```

- Aplicar o plano de atualização.
```bash
kubeadm upgrade apply v1.26.x
```

Depois que o comando estiver finalizado, deve aparecer algo parecido com o conteúdo abaixo.
```bash
[upgrade/successful] SUCCESS! Your cluster was upgraded to "v1.26.x". Enjoy!
...
[upgrade/kubelet] Now that your control plane is upgraded, please proceed wi
```

#### Atualizar o plugin CNI manualmente

Atualizar o plugin Container Network Interface (CNI) caso exista alguma atualização disponível.<br>
Seu CNI pode ter suas próprias instruções de atualização a serem seguidas.

Esta etapa não será necessária em nós adicionais do `control plane` se o plugin CNI for executado como um `DaemonSet`.

> **Exemplo no caso do plugin CNI ser o Flannel.**

Verificar versão do Flannel rodando no cluster.
```bash
kubectl describe ds -n kube-flannel | grep -i image
```

Verificar versão mais recente do Flannel no github: 
- https://github.com/flannel-io/flannel/releases.

Descobrir o `pod-network-cidr` configurado no cluster.
```bash
kubectl cluster-info dump | grep -m 1 cluster-cidr
kubectl get cm -n kube-flannel kube-flannel-cfg -o jsonpath={'.data.net-conf\.json'}
```

Baixar o manifesto mais recente do Flannel.
```bash
curl -O https://raw.githubusercontent.com/flannel-io/flannel/master/Documentation/kube-flannel.yml
```

Editar o manifesto e alterar onde está a rede 10.244.0.0/16 para a mesma rede do `pod-network-cidr`.
```bash
vim kube-flannel.yml
```

Atualizar o Flannel.
```bash
kubectl apply -f kube-flannel.yml
```

#### Demais Control Planes.

- Conforme feito no Control Plane primário, devemos atualizar o `kubeadm`.
```bash
yum install -y kubeadm-1.26.x-0 --disableexcludes=kubernetes
```

- Atualizar o nó.
```bash
kubeadm upgrade node
```

#### Drenar o nó

- Drenar o nó antes de começar a atualização do mesmo. Lembrar de fazer 1 de cada vez.
```bash
kubectl drain <NODE-NAME> --ignore-daemonsets
```

#### Upgrade kubelet e kubectl

> Esse passo deve ser feito em todos os nós Control Plane, inclusive no primário.

- Instalar a versão mais nova dos binários.
```bash
yum install -y kubelet-1.26.x-0 kubectl-1.26.x-0 --disableexcludes=kubernetes
```

- Reiniciar o kubelet
```bash
systemctl daemon-reload
systemctl restart kubelet
```

#### Remover o SchedulingDisabled do nó
```bash
kubectl uncordon <NODE-NAME>
```

### ATUALIZANDO OS WORKERS

> O procedimento de atualização em Workers deve ser executado um nó por vez.

#### Atualizar os Workers

- Atualizar o `kubeadm`.
```bash
yum install -y kubeadm-1.26.x-0 --disableexcludes=kubernetes
```

- Atualizar o nó.
```bash
kubeadm upgrade node
```

#### Drenar o nó

A partir desse momento que a drenagem precisa ser feita.
```bash
kubectl drain <NODE-NAME> --ignore-daemonsets
```

#### Upgrade kubelet e kubectl

- Instalar a versão mais nova do binário.
```bash
yum install -y kubelet-1.26.x-0 kubectl-1.26.x-0 --disableexcludes=kubernetes
```

- Reiniciar o kubelet
```bash
systemctl daemon-reload
systemctl restart kubelet
```

#### Remover o SchedulingDisabled do nó
```bash
kubectl uncordon <NODE-NAME>
```

#### Verificar o estado do cluster.
```bash
kubectl get nodes
```

### Referências

https://v1-26.docs.kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/<br>
https://v1-26.docs.kubernetes.io/docs/tasks/administer-cluster/kubeadm/upgrading-linux-nodes/<br>
https://v1-26.docs.kubernetes.io/docs/tasks/administer-cluster/kubeadm/change-package-repository/<br>
https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.26.md<br>
https://kubernetes.io/docs/reference/using-api/deprecation-guide/#v1-26
