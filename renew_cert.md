## Renovação Certificados Cluster com Kubeadm

### Checar Expiração dos Certificados
O comando deve ser executado de dentro de um `control-plane`:
```bash
kubeadm certs check-expiration
```

### Renovar os Certificados
Quando a versão do Kubernetes é atualizada, os certificados são atualizados automaticamente, caso contrário executar manualmente a renovação

O comando deve ser executado em todos os `control-plane`:
```bash
kubeadm certs renew all
```

> #### ⚠️ **Atenção**
> **Os procedimentos abaixo devem ser executados em 1 nó por vez.**

Derrubar os PODs estáticos:
```bash
mkdir /root/bkp
mv /etc/kubernetes/manifests/* /root/bkp/
```

Verificar se o `kube-apiserver` e os demais pararam de rodar:
```bash
watch -d 'crictl ps'
```
Esse comando serve para clusters utilizando o `containerd` como `container runtime`.<br>
Se não retornar com os containers, utilizar o comando abaixo para configurar o `crictl`:
```bash
crictl config --set runtime-endpoint=unix:///var/run/containerd/containerd.sock --set image-endpoint=unix:///var/run/containerd/containerd.sock
```

Subir novamente os PODs estáticos:
```bash
mv /root/bkp/* /etc/kubernetes/manifests/
```

Verificar se o `kube-apiserver` e os demais subiram:
```bash
watch -d 'crictl ps'
```

Depois de executar o comando, você deve reiniciar os pods do `control-plane`.<br> 
Isso é necessário, pois o reload dinâmico de certificados não é compatível com todos os componentes e certificados.<br>
Os pods estáticos são gerenciados pelo `kubelet` local e não pelo servidor da API, portanto, o `kubectl` não pode ser usado para excluí-los e reiniciá-los.<br>
Para reiniciar um pod estático, você pode remover temporariamente seu arquivo de manifesto de `/etc/kubernetes/manifests/` e aguardar 20 segundos (consulte o valor fileCheckFrequency em KubeletConfiguration struct).<br>
O `kubelet` encerrará o pod se ele não estiver mais no diretório de manifesto.<br>
Você pode mover o arquivo de volta e, após outro período de fileCheckFrequency, o `kubelet` recriará o pod e a renovação do certificado para o componente poderá ser concluída.

### Referências
https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/