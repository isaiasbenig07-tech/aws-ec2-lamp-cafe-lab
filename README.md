# Implantação e Troubleshooting de Stack LAMP na AWS EC2

Documentação prática da implantação de uma aplicação web de cafeteria (`/cafe`) sobre uma instância Amazon Linux 2023 com **Apache (`httpd`)**, **PHP** e **MariaDB** na AWS, utilizando AWS CLI, `cloud-init` e diagnóstico de rede.

## Arquitetura e Recursos

* **Região:** `us-west-2` (Oregon)
* **Instância EC2:** `cafeserver` (`i-039b98ff2853b75a9`)
* **Endereço IPv4 público:** `18.236.209.33`
* **Security Group:** `cafeSG` (`sg-08d55f4dd78e5cd46`)
* **Stack:** Linux, Apache (`httpd`), MariaDB, PHP

## Sequência Executada e Validação

1. **Correção do script e provisionamento:** Ajuste de `--region $region` na linha 160 do script, remoção do grupo de segurança antigo e criação da instância `cafeserver` em `us-west-2`.
2. **Validação da inicialização (`cloud-init`):** Ligação à instância via EC2 Instance Connect e verificação de `/var/log/cloud-init-output.log`, confirmando `Set Root Password script completed.` e `Create Database script completed.`.
3. **Resolução do bloqueio HTTP:** Identificação de `ERR_CONNECTION_TIMED_OUT` em `http://18.236.209.33` e adição da regra de entrada **HTTP (TCP 80)** para `0.0.0.0/0` no security group `cafeSG`.
4. **Teste funcional e persistência de dados:** Acesso à página inicial do Apache (`Hello From Your Web Server!`), abertura de `/cafe/menu.php`, envio de dois pedidos processados em `processOrder.php` (Pedido #1 de `$ 10,50` e Pedido #2 de `$ 9,00`) e confirmação da leitura de ambos os registos em `orderHistory.php`.

## Documentação Complementar

* [Registro de Troubleshooting](docs/troubleshooting.md)

## Ferramentas e Tecnologias Utilizadas

* **Computação em nuvem e rede:** Amazon EC2, Security Groups, VPC e EC2 Instance Connect na região `us-west-2`
* **Automação e linha de comandos:** AWS CLI, scripts Bash e inicialização via `cloud-init`
* **Sistema operativo e edição:** Amazon Linux 2023 e editor `vi`
* **Stack da aplicação web:** Apache (`httpd`), PHP e MariaDB
* **Diagnóstico:** Navegador web e logs do sistema (`/var/log/cloud-init-output.log`)
