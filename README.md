# Implantação e Troubleshooting de Stack LAMP na AWS EC2

Documentação prática da implantação de uma aplicação web de cafeteria (`/cafe`) sobre uma instância Amazon Linux 2023 com **Apache (`httpd`)**, **PHP** e **MariaDB** na AWS, utilizando AWS CLI, `cloud-init`, diagnóstico de rede e validação funcional.

## Arquitetura e Recursos

* **Região:** `us-west-2` (Oregon)
* **Instância EC2:** `cafeserver` (`i-039b98ff2853b75a9`)
* **Endereço IPv4 público:** `18.236.209.33`
* **Security Group:** `cafeSG` (`sg-08d55f4dd78e5cd46`)
* **Stack:** Linux (Amazon Linux 2023), Apache (`httpd`), PHP e MariaDB

## Ferramentas e Tecnologias Utilizadas

* **Computação em nuvem e rede:** Amazon EC2, Security Groups, VPC e EC2 Instance Connect na região `us-west-2`
* **Automação e linha de comandos:** AWS CLI, scripts Bash e inicialização via `cloud-init`
* **Sistema operativo e edição:** Amazon Linux 2023 e editor `vi`
* **Stack da aplicação web:** Apache (`httpd`), PHP e MariaDB
* **Diagnóstico:** Navegador web e logs do sistema (`/var/log/cloud-init-output.log`)

## Sequência Executada e Validação

1. **Correção do script e provisionamento:** Ajuste da região para `us-west-2`, identificação de VPC, sub-rede, chave `vockey` e AMI, tratamento do security group existente e criação da instância `cafeserver` (`i-039b98ff2853b75a9`) com IP público `18.236.209.33`.
2. **Validação da inicialização (`cloud-init`):** Ligação à instância Amazon Linux 2023 e verificação de `/var/log/cloud-init-output.log`, confirmando `Set Root Password script completed.` e `Create Database script completed.`.
3. **Resolução do bloqueio HTTP:** Identificação de `ERR_CONNECTION_TIMED_OUT` em `18.236.209.33` e adição da regra de entrada **HTTP (TCP 80)** para `0.0.0.0/0` no security group `cafeSG`.
4. **Teste funcional e validação da aplicação:** Verificação da resposta inicial do servidor web (`Hello From Your Web Server!`) e confirmação do processamento de pedido em `/cafe/processOrder.php`.

## Evidências Visuais

### Provisionamento e Inicialização
* **Script rodando em `us-west-2` com recursos identificados e aviso de security group existente:**
  ![Script em us-west-2](evidence/01-script-us-west-2.png.png)
* **Criação da instância `cafeserver` (`i-039b98ff2853b75a9`) e atribuição do IP público `18.236.209.33`:**
  ![Instância cafeserver criada](evidence/02-ec2-cafeserver-ip.png.png)
* **Conclusão do `cloud-init` com configuração de senha root e banco de dados:**
  ![Log do cloud-init](evidence/03-cloud-init-log.png.png.png)

### Troubleshooting de Rede
* **Falha inicial (`ERR_CONNECTION_TIMED_OUT`) ao tentar aceder ao endereço público antes de abrir a porta 80:**
  ![Erro de timeout na porta 80](evidence/04-erro-timeout-80.png.png)
* **Adição da regra de entrada HTTP (TCP porta 80, origem `0.0.0.0/0`) no Security Group `cafeSG`:**
  ![Regra HTTP no cafeSG](evidence/05-cafesg-regra-http.png.png)

### Validação do Servidor e Aplicação LAMP (`/cafe`)
* **Página inicial do servidor web respondendo normalmente (`Hello From Your Web Server!`) após liberar a porta 80:**
  ![Servidor web ativo](evidence/06-apache-ok.png.png)
* **Processamento e confirmação de pedido na aplicação em `/cafe/processOrder.php`:**
  ![Confirmação do pedido](evidence/07-pedido-confirmado.png.png)

## Documentação Complementar

* [Registro de Troubleshooting](docs/troubleshooting.md)
