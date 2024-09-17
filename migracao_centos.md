# Migração do CentOS para o Oracle Linux ou Rocky Linux

> #### 🚨 **Nota Importante**
> **Esse procedimento pode corromper o sistema operacional, não deixe de salvar um backup e se possível salvar um snap do servidor antes de executar qualquer passo.**

## Pré-requisitos

Primeiro devemos nos certificar que o yum esteja instalado e funcionando.

Atualizando o sistema.

```bash
yum update
```

Pode ser que ocorra algum erro, já que boa parte das distribuições CentOS foram descontinuadas, para isso podemos editar os arquivos de repositório do CentOS e substituir mirror por vault.

Acessar o diretório onde ficam os repositórios do CentOS.

```bash
cd /etc/yum.repos.d
```

Criar uma pasta para fazer backup dos arquivos.

```bash
mkdir bkp
```

Fazer o backup de todos os arquivos .repo.

```bash
cp -dirp *.repo bkp
```

Alterar mirror por vault.

```bash
sed -i 's|mirror\.|vault\.|g' CentOS*.repo
```

Descomentar baseurl.

```bash
sed -i 's|^#baseurl|baseurl|g' CentOS*.repo
```

Comentar tudo que iniciar com mirrorlist.

```bash
sed -i 's|^mirrorlist|#mirrorlist|g' CentOS*.repo
```

Executar novamente o comando de atualização.

```bash
yum update
```

Caso o yum tenha atualizado algum pacote, principalmente o kernel, é interessante reiniciar o servidor antes de dar continuidade.

```bash
reboot
```

Agora devemos desativar todos os repositórios que não sejam do CentOS, depois podemos ativa-los novamente.

Listar todos os repositórios que estão ativos.

```bash
yum repolist
```

Para listar inclusive os repositórios que estejam desativados, podemos usar o comando abaixo.

```bash
yum repolist --disabled
```

Desativar todos os repositórios que não sejam do CentOS. Caso não tenha o comando `yum-config-manager`, basta instalar o pacote `yum-utils`.

```bash
yum-config-manager --disable <repository>
```

Para ativar novamente podemos usar o comando abaixo.

```bash
yum-config-manager --enable <repository>
```

## Procedimento para migração do CentOS para o Oracle Linux

Baixar o script de migração do github da Oracle.

```bash
curl -O https://raw.githubusercontent.com/oracle/centos2ol/main/centos2ol.sh
```

Agora basta executar e aguardar o fim do download e instalação dos novos pacotes e por fim reiniciar o servidor.

```bash
sudo bash centos2ol.sh -r
```

> #### ⚠️ **Atenção**
> **O -r informa para reinstalar tudo que for pacote do CentOS.**

## Procedimento para migração do CentOS para o Rocky Linux

Baixar o script de migração do github da Oracle.

```bash
curl -O https://raw.githubusercontent.com/rocky-linux/rocky-tools/main/migrate2rocky/migrate2rocky.sh
```

Agora basta executar e aguardar o fim do download e instalação dos novos pacotes e por fim reiniciar o servidor.

```bash
sudo bash migrate2rocky.sh -r
```

> #### ⚠️ **Atenção**
> **O -r informa para fazer a migração para o Rocky.**

## Referências

https://docs.oracle.com/pt-br/solutions/migrate-centos-ora-linux/switch-oracle-linux1.html#GUID-BE72B8BC-FCF1-444F-8002-96E38C20D496<br>
https://blogs.oracle.com/scoter/post/switching-from-centos-to-oracle-linux-a-hands-on-example<br>
https://docs.rockylinux.org/guides/migrate2rocky/<br>
https://www.oracle.com/a/ocom/docs/elsp-lifetime-069338.pdf<br>
https://www.oracle.com/us/support/library/enterprise-linux-support-policies-069172.pdf<br>
https://www.redhat.com/pt-br/topics/linux/what-is-centos-stream<br>
https://tecnoblog.net/noticias/2020/12/10/red-hat-mata-centos-linux-mantem-versao-rolling-release/<br>
https://www.linuxadictos.com/pt/centos-stream-que-es-debes-saber.html<br>
https://endoflife.date/centos<br>
https://endoflife.date/oraclelinux<br>
https://endoflife.date/rocky-linux<br>
