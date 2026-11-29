# Registro de Troubleshooting — Laboratório LAMP na AWS EC2

## Incidente 1: Região fixa e referência inválida de AMI no script

* **Sintoma:** Falha na execução do script de criação da instância LAMP devido à região fixa (`us-east-1`) e à tentativa de usar AMI inválida no ambiente do laboratório.
* **Causa raiz:** O parâmetro `--region` estava fixado como `us-east-1` na linha 160 do script, divergindo da região ativa `us-west-2` (Oregon).
* **Solução:** Edição do script via `vi` para alterar `--region us-east-1` para `--region $region` na linha 160 e confirmação da remoção do security group anterior antes de recriar a instância.
* **Verificação:** Nova execução localizou a VPC, a sub-rede, a chave `vockey` e a AMI válida em `us-west-2`, criando a instância `cafeserver` (`i-039b98ff2853b75a9`) com IP público `18.236.209.33`.

---

## Incidente 2: Tempo limite esgotado (`ERR_CONNECTION_TIMED_OUT`) no acesso HTTP

* **Sintoma:** O navegador apresentou `ERR_CONNECTION_TIMED_OUT` ao aceder a `http://18.236.209.33`, apesar de a instância estar em execução e o `cloud-init` ter concluído sem erros (`Set Root Password script completed.` e `Create Database script completed.`).
* **Causa raiz:** O security group `cafeSG` (`sg-08d55f4dd78e5cd46`) permitia apenas tráfego de entrada nas portas TCP `8080` e `22` (SSH), bloqueando a porta `80` (HTTP).
* **Solução:** Adição de regra de entrada no `cafeSG` para **HTTP (TCP porta 80)** com origem `0.0.0.0/0` e gravação das alterações.
* **Verificação:** A página inicial do servidor web (`Hello From Your Web Server!`) abriu no navegador e a aplicação em `/cafe` passou a responder normalmente.
