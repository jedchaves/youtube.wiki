## Como Adicionar um Novo Worker a um Cluster Existente

Depois que o primeiro **Control Plane** é criado o `token` fica disponível por 24h.<br>
Dessa forma se for necessário adicionar outro **Worker** ao cluster, o comando vai dar erro, pois ele precisa de um token válido.

Para gerar novamente o `token` podemos executar o comando abaixo.

Gerar novo token:
```bash
kubeadm token create --print-join-command
```

Listar o token gerado:
```bash
kubeadm token list
```

O comando vai exibir algo semelhante a saída listada abaixo, com isso podemos ingressar um novo **Worker** ao cluster.
```bash
sudo kubeadm join 192.168.1.100:6443 --token lr0udm.896g2aq8ijy8usp3 \
    --discovery-token-ca-cert-hash sha256:6e4f3ee98bd3b0d5ce9dad86f4b53b817dcc89eedc4d0c93e89b1107f9b14b4d
```
