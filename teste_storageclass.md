## Como Validar Persistencia de Dados com MariaDB

### Sem Persistência de Dados

Vamos criar um `Deploy` sem `PVC`:
```bash
kubectl create ns mariadb
```
```bash
kubectl apply -f https://raw.githubusercontent.com/jedchaves/youtube/refs/heads/main/manifestos/mariadb_sem-pvc-deploy.yaml
```

Criar uma base de dados, uma tabela e popular com alguns dados:
```bash
kubectl exec -it deploy/mariadb -n mariadb -- bash
```
```bash
mariadb -uroot -psenhasuperforte

CREATE DATABASE teste;
USE teste;

CREATE TABLE pets (nome VARCHAR(20), tutor VARCHAR(20), especie VARCHAR(20), sexo CHAR(1), nascimento DATE);

INSERT INTO pets VALUES ('Pipoca','Ruli','cachorro','f','2024-03-30');
INSERT INTO pets VALUES ('Salem','Jed','gato','m','2023-06-25');

SELECT * FROM pets;
+----------+-------+---------+------+------------+
| nome     | tutor | especie | sexo | nascimento |
+----------+-------+---------+------+------------+
| Pipoca   | Ruli  | cachorro| f    | 2024-03-30 |
| Salem    | Jed   | gato    | m    | 2023-06-25 |
+----------+-------+---------+------+------------+
2 row in set (0.00 sec)
```

Reiniciar o **pod**:
```bash
kubectl rollout restart deploy/mariadb -n mariadb
```

Verificar se os dados foram persistidos:
```bash
kubectl exec -it deploy/mariadb -n mariadb -- bash
```
```bash
mariadb -uroot -psenhasuperforte

USE teste;

SHOW databases;
```

Limpar a instalação sem `PVC`:
```bash
kubectl delete -f https://raw.githubusercontent.com/jedchaves/youtube/refs/heads/main/manifestos/mariadb_sem-pvc-deploy.yaml
```

### Com Persistência de Dados

Vamos criar um `StatefulSet` com `PVC`:
```bash
kubectl apply -f https://raw.githubusercontent.com/jedchaves/youtube/refs/heads/main/manifestos/mariadb_pvc-sts.yaml
```

Criar uma base de dados, uma tabela e popular com alguns dados:
```bash
kubectl exec -it sts/mariadb -n mariadb -- bash
```
```bash
mariadb -uroot -psenhasuperforte

CREATE DATABASE teste;
USE teste;

CREATE TABLE pets (nome VARCHAR(20), tutor VARCHAR(20), especie VARCHAR(20), sexo CHAR(1), nascimento DATE);

INSERT INTO pets VALUES ('Pipoca','Ruli','cachorro','f','2024-03-30');
INSERT INTO pets VALUES ('Salem','Jed','gato','m','2023-06-25');

SELECT * FROM pets;
+----------+-------+---------+------+------------+
| nome     | tutor | especie | sexo | nascimento |
+----------+-------+---------+------+------------+
| Pipoca   | Ruli  | cachorro| f    | 2024-03-30 |
| Salem    | Jed   | gato    | m    | 2023-06-25 |
+----------+-------+---------+------+------------+
2 row in set (0.00 sec)
```

Reiniciar o **pod**:
```bash
kubectl rollout restart sts/mariadb -n mariadb
```

Verificar se os dados foram persistidos:
```bash
kubectl exec -it sts/mariadb -n mariadb -- bash
```
```bash
mariadb -uroot -psenhasuperforte

SHOW databases;

USE teste;

SELECT * FROM pets;
+----------+-------+---------+------+------------+
| nome     | tutor | especie | sexo | nascimento |
+----------+-------+---------+------+------------+
| Pipoca   | Ruli  | cachorro| f    | 2024-03-30 |
| Salem    | Jed   | gato    | m    | 2023-06-25 |
+----------+-------+---------+------+------------+
2 row in set (0.00 sec)
```

Verificar o `PVC`:
```bash
kubectl get pvc -n mariadb
```

## Referências
https://www.nutanix.dev/2021/07/20/cloud-native-application-data-protection-using-kasten-k10-and-nutanix-karbon-a-practical-guide/
