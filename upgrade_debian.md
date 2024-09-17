## Upgrade de Versão do Debian 7 para o Debian 11

O upgrade deve ser feito pulando no máximo 1 versão.<br>
Exemplo: do Debian 7 para o Debian 9 e do Debian 9 para o Debian 11.

> #### 🚨 **Nota Importante**
> **Esse procedimento pode corromper o sistema operacional, não deixe de salvar um backup e se possível salvar um snap do servidor antes de executar qualquer passo.**

### Debian 7 para o Debian 9

Devemos editar o arquivo `/etc/apt/sources.list` e alterar onde existir `wheezy` para `strech`, pois é a distribuição que desejamos atualizar o Debian 7.<br>
Abaixo podemos ver um exemplo de como o arquivo ficará depois de alterado.

```bash
deb http://ftp.br.debian.org/debian stretch main contrib non-free
deb http://ftp.br.debian.org/debian-security/ stretch-security main contrib non-free
deb http://ftp.br.debian.org/debian stretch-updates main contrib non-free
```

Depois de alter o arquivo, devemos baixar as informações do novo repositório que configuramos.

```bash
sudo apt-get clean && sudo apt-get update 
```

Podem aparecer alguns erros referente a chave GPG ter expirado, podemos ignorar e seguir.

Em seguida podemos executar o comando para atualizar a distribuição da versão 7 para a 9.

```bash
sudo apt-get dist-upgrade
```

Depois que finalizar devemos reiniciar o servidor antes de darmos continuidade.

```bash
sudo reboot
```

### Debian 9 para o Debian 11

Os passos são os mesmos, só alterando o codinome da destruição que desejamos alcançar.

Abaixo podemos ver um exemplo de como o arquivo ficará depois de alterado para o codinome do Debian 11.

```bash
deb http://ftp.br.debian.org/debian bullseye main contrib non-free
deb http://ftp.br.debian.org/debian-security/ bullseye-security main contrib non-free
deb http://ftp.br.debian.org/debian bullseye-updates main contrib non-free
```

Baixar as informações do novo repositório que configuramos.

```bash
sudo apt clean && apt update 
```

Atualizar a distribuição da versão 9 para a 11.

```bash
sudo apt dist-upgrade
```

Depois que finalizar devemos reiniciar o servidor antes de darmos continuidade.

```bash
sudo reboot
```

### Atualizar e Ajustar Possíveis Erros

Agora que chegamos na versão desejada devemos terminar de atualizar os pacotes e corrigir os erros que possam aparecer devido a alguma dependência quebrada.

Atualizar as informações do repositório.

```bash
sudo apt clean && sudo apt update 
```

Depois atualizar os pacotes do sistema.

```bash
sudo apt upgrade
```

Caso tenha algum problema na hora de atualizar o sistema, uma forma de resolver algumas dependências quebradas é o comando abaixo:

```bash
sudo apt --fix-broken install
sudo dpkg -i --force-overwrite <file>
```

> #### ⚠️ **Atenção**
> **Esse passo deve ser seguido até que todas as dependências tenham sido corrigidas.**

Por último pode ser que alguns pacotes precisem ser atualizados usando o comando abaixo:

```bash
sudo apt dist-upgrade
```

### Verificando versão do Debian

Para verificar qual versão está rodando, podemos usar o comando abaixo:

```bash
lsb_release -a
```

### Distribuições Debian e seus Codinomes

Nome das distribuições do Debian:

- Debian 7 wheezy
- Debian 8 jessie
- Debian 9 stretch
- Debian 10 buster
- Debian 11 bullseye
