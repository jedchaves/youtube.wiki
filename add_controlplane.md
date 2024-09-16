## COMO ADICIONAR UM NOVO CONTROL PLANE A UM CLUSTER EXISTENTE

Depois que o primeiro **Control Plane** é criado o `certificate-key` fica disponível por 2h, depois disso ele é removido e o `token` fica disponível por 24h.<br>
Dessa forma se for necessário adicionar outro **Control Plane** ao cluster, o comando vai dar erro, pois ele precisa da key e o token.

Para gerar novamente o `certificate-key` e o `token` podemos executar os comandos abaixo.

**Obs.:** todos os comandos devem ser executados de dentro do primeiro Control Plane.

Gerar novo token:
```
kubeadm token create --print-join-command
```

Listar o token gerado:
```
kubeadm token list
```

Gerar novamente o certificate-key:
```
sudo kubeadm init phase upload-certs --upload-certs
```

Agora com o certificate-key e o token podemos ajustar o comando para adicionar o novo **Control Plane** ao cluster.
```
sudo kubeadm join <ip e porta do cluster> --token <token gerado> \
    --discovery-token-ca-cert-hash <hash mostrado no token create> \
    --control-plane --certificate-key <certificate-key gerando novamente>
```