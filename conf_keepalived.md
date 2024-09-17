## Configuração do Keepalived

> #### ⚠️ **Atenção**
> **Para que o script funcione, é necessário que o `selinux` esteja setado como permissive ou disabled.**

O `keepalived` precisa ser instalado somente nos nodes do Control Plane.

Instalar o keepalived.
> Debian 11
```bash
sudo apt install -y keepalived
```

> Rocky Linux 8
```bash
sudo yum install -y keepalived
```

Editar o arquivo `/etc/keepalived/keepalived.conf` e deixar semelhante ao mostrado abaixo, lembrar de alterar as informações necessárias que estão entre `<>`.
```bash
! /etc/keepalived/keepalived.conf
! Configuration File for keepalived
global_defs {
    router_id LVS_DEVEL
}
vrrp_script check_apiserver {
  script "/etc/keepalived/check_apiserver.sh"
  interval 3
  weight -2
  fall 10
  rise 2
}

vrrp_instance VI_1 {
    state <MASTER ou BACKUP>
    interface <INTERFACE DE REDE>
    virtual_router_id 51
    priority <PRIORIDADE, QUANTO MAIOR, MAIS PRIORITÁRIO>
    authentication {
        auth_type PASS
        auth_pass <SENHA>
    }
    virtual_ipaddress {
        <IP VIP>
    }
    track_script {
        check_apiserver
    }
}
```

Criar o script para monitoramento da API `/etc/keepalived/check_apiserver.sh`. Não esquecer de alterar as informações necessárias que estão entre `<>`.
```bash
#!/bin/sh

errorExit() {
    echo "*** $*" 1>&2
    exit 1
}

curl --silent --max-time 2 --insecure https://localhost:<PORTA DO CLUSTER K8S - PADRAO 6443>/ -o /dev/null || errorExit "Error GET https://localhost:<PORTA DO CLUSTER K8S - PADRAO 6443>/"
if ip addr | grep -q <IP VIP>; then
    curl --silent --max-time 2 --insecure https://<IP VIP>:<PORTA DO CLUSTER K8S - PADRAO 6443>/ -o /dev/null || errorExit "Error GET https://<IP VIP>:<PORTA DO CLUSTER K8S - PADRAO 6443>/"
fi
```

Criar o usuário `keepalived_script` para execução do script.

> Debian 11
```bash
sudo adduser --system --no-create-home --disabled-password --disabled-login keepalived_script
```

> Rocky Linux 8
```bash
sudo adduser --system --no-create-home -s /sbin/nologin keepalived_script
```

Alterar dono do script.
```bash
sudo chown keepalived_script /etc/keepalived/check_apiserver.sh
```

Ajustar permissão para execução do script.
```bash
sudo chmod u+x /etc/keepalived/check_apiserver.sh
```

Habilitar e iniciar o serviço.
```bash
sudo systemctl enable --now keepalived
```
