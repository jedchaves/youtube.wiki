## Migração do Docker Engine para o Containerd

> #### ⚠️ **Atenção**
> 
> **Ordem de Atualização** 
> 
> - Primeiro atualizar os Control Planes;<br>
> - Por fim atualizar os Workers;<br>
> - Fazer 1 nó de cada vez.
> 
> **O dockershim para de ser suportado pelo Kubernetes na versão 1.24!!!** 

### Drenar o Nó

Drenar o nó que será atualizado.
```bash
kubectl drain <NODE-NAME> --ignore-daemonsets
```

### Parar o Docker e Kubelet

Parar o `kubelet` e desabilitar o `docker`.
```bash
systemctl stop kubelet
systemctl disable --now docker
```

### Remover Pacotes Antigos do Docker

Esse passo não é obrigatório, mas caso queira liberar espaço em disco podemos remover o Docker e deletar as imagens baixadas.
```bash
yum remove -y docker-ce docker-ce-cli
```
```bash
rm -rf /etc/docker
rm -rf /var/lib/docker
rm -rf /var/lib/dockershim
```

### Instalação Containerd

Caso tenha o repo do Docker instalado, fazer os ajustes necessários para que o `containerd` não atualize junto com o Sistema Operacional.

Se não tiver o repo do Docker, podemos instalar com o comando abaixo.
```bash
dnf config-manager --add-repo=https://download.docker.com/linux/centos/docker-ce.repo
```

Editar o repo Docker para evitar que o Containerd atualize durante o yum upgrade.
```bash
vim /etc/yum.repos.d/docker-ce.repo
```

No `docker-ce-stable` adicionar o conteúdo `exclude=containerd.io` ao final. Deve ficar semelhante ao mostrado abaixo:
```bash
[docker-ce-stable]
...
exclude=containerd.io
```

Instalar ultima versão do Containerd.
```bash
yum install -y containerd.io --disableexcludes=docker-ce-stable
```

Configurar os módulos de kernel necessários para o K8S/Containerd.
```bash
cat << EOF | tee /etc/modules-load.d/k8s.conf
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

Configurar alguns parâmetros do sistema para Containerd.
```bash
cat << EOF | tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF
```

Criar o arquivo de configuração do Containerd.
```bash
containerd config default | tee /etc/containerd/config.toml > /dev/null
```

Ajustar o `cgroupdrive` do Containerd.
```bash
sed -i 's|SystemdCgroup = false|SystemdCgroup = true|g' /etc/containerd/config.toml
```

Habilitar o `containerd`.
```bash
systemctl enable --now containerd
```

### Alterar Container Runtime do Kubelet

Editar o `kubeadm-flags.env` com a informação do novo container runtime.
```bash
sed -i 's|"$| --container-runtime=remote --container-runtime-endpoint=unix:\/\/\/run\/containerd\/containerd.sock"|g' /var/lib/kubelet/kubeadm-flags.env
```

Alterar a anotação do nó que acabou de ter o container runtime atualizado.
```bash
kubectl annotate node <NODE-NAME> --overwrite kubeadm.alpha.kubernetes.io/cri-socket=unix:///run/containerd/containerd.sock
```

### Reiniciar o Servidor

Reiniciar o servidor.
```bash
reboot
```

### Verificar Saúde do Nó

```bash
kubectl get nodes -o wide
```

### Uncordon do Nó

Remover o nó do **NoSchedule**.
```bash
kubectl uncordon <NODE-NAME>
```

### Referências

https://kubernetes.io/docs/tasks/administer-cluster/migrating-from-dockershim/change-runtime-containerd/<br>
https://kubesphere.io/blogs/part-2-how-to-migrate-to-containerd-and-cri-o-after-docker-deprecation-in-kubernetes/<br>
https://medium.com/analytics-vidhya/migrate-kubernetes-from-docker-to-containerd-2fba80779280<br>
https://devopstales.github.io/kubernetes/migrate-docker-to-containerd/<br>
https://kruyt.org/migrate-docker-containerd-kubernetes/<br>
https://kubernetes.io/blog/2020/12/02/dont-panic-kubernetes-and-docker/<br>
https://kubernetes.io/blog/2022/02/17/dockershim-faq/<br>

