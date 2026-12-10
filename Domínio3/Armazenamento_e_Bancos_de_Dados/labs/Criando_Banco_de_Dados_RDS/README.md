
# AWS — Criação de um banco de dados com Amazon RDS

![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900)
![RDS](https://img.shields.io/badge/Amazon-RDS-527FFF)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql)
![EC2](https://img.shields.io/badge/Amazon-EC2-FF9900)
![VPC](https://img.shields.io/badge/Amazon-VPC-8C4FFF)

## 1. Sobre o laboratório

Este laboratório faz parte dos meus estudos para a
certificação AWS Certified Cloud Practitioner (CLF-C02),
realizados durante minha formação na Escola da Nuvem.

A atividade consiste na implantação de um banco de dados
relacional gerenciado utilizando Amazon RDS com MySQL,
configurado para alta disponibilidade através de Multi-AZ
e integrado a uma aplicação web executada no Amazon EC2.

- **Domínio:** 3 — Tecnologia e Serviços de Nuvem
- **Tópico:** Armazenamento e Bancos de Dados
- **Duração estimada:** 45 minutos

## 2. Objetivos

- Criar um Security Group para o banco de dados.
- Configurar um DB Subnet Group.
- Implantar uma instância Amazon RDS com MySQL.
- Configurar uma implantação Multi-AZ.
- Restringir o acesso ao banco de dados.
- Conectar uma aplicação web ao RDS.
- Validar operações de persistência de dados.

## 3. Revisão teórica

Antes de iniciar o laboratório:

- [X] Amazon RDS
- [X] Bancos de dados relacionais
- [X] Multi-AZ
- [X] Read Replicas
- [X] Replicação síncrona
- [X] Failover
- [X] DB Subnet Group
- [X] VPC e sub-redes privadas
- [X] Security Groups
- [X] Endpoint do RDS
- [X] Porta 3306

### Materiais de estudo

- [Armazenamento e Bancos de Dados](../../README.md)
- [Redes na AWS](../../../Redes_na_AWS/README.md)
- [Serviços de Computação](../../../Serviços_de_Computação/README.md)
- [Segurança e Conformidade](../../../../Domínio2/Segurança_e_conformidade/README.md)

## 4. Serviços e recursos utilizados

| Recurso | Finalidade |
|---|---|
| Amazon RDS | Banco de dados relacional gerenciado |
| MySQL | Mecanismo de banco de dados |
| Amazon EC2 | Hospedagem da aplicação web |
| Amazon VPC | Isolamento lógico da rede |
| Subnets | Segmentação da rede |
| Security Groups | Controle de tráfego |
| DB Subnet Group | Definição das sub-redes do RDS |
| Multi-AZ | Alta disponibilidade do banco |
| Amazon EBS gp3 | Armazenamento SSD do banco |

## 5. Arquitetura inicial

O laboratório disponibiliza uma infraestrutura de rede
previamente configurada, contendo uma VPC, sub-redes
públicas e privadas e uma instância EC2 executando
uma aplicação web.

![diagrama inicial](/Domínio3/Armazenamento_e_Bancos_de_Dados/labs/Criando_Banco_de_Dados_RDS/images/diagrama_inicial.PNG)

## 6. Desenvolvimento do laboratório

### 6.1. Task 1 — Criação do Security Group

O primeiro passo consiste em configurar um Security Group
para controlar as conexões recebidas pelo banco de dados.

| Configuração | Valor |
|---|---|
| Nome | DB Security Group |
| Descrição | Permit access from Web Security Group |
| VPC | Lab VPC |

#### Regra de entrada

| Tipo | Protocolo | Porta | Origem |
|---|---|---|---|
| MySQL/Aurora | TCP | 3306 | Web Security Group |

A regra permite que recursos associados ao Web Security
Group estabeleçam conexões com o banco de dados.

Dessa forma, não é necessário liberar a porta 3306
para todos os endereços da internet.

![DB Security Group](/Domínio3/Armazenamento_e_Bancos_de_Dados/labs/Criando_Banco_de_Dados_RDS/images/db_security_group.PNG)

### 6.2. Task 2 — Criação do DB Subnet Group

O DB Subnet Group determina quais sub-redes poderão
ser utilizadas pelo Amazon RDS.

| Configuração | Valor |
|---|---|
| Nome | DB Subnet Group |
| VPC | Lab VPC |
| Zonas de disponibilidade | 2 |

#### Sub-redes selecionadas

| Sub-rede | CIDR |
|---|---|
| Private Subnet 1 | 10.0.1.0/24 |
| Private Subnet 2 | 10.0.3.0/24 |

A utilização de sub-redes em diferentes zonas de
disponibilidade permite a implantação Multi-AZ.


![DB Subnet Group](/Domínio3/Armazenamento_e_Bancos_de_Dados/labs/Criando_Banco_de_Dados_RDS/images/DB_Subnet_Group.PNG)

### 6.3. Task 3 — Criação da instância RDS

Nesta etapa, será configurado um banco de dados MySQL
gerenciado pelo Amazon RDS.

#### Configurações do banco

| Configuração | Valor |
|---|---|
| DB Instance Identifier | lab-db |
| Engine | MySQL |
| Template | Dev/Test |
| Deployment | Multi-AZ DB instance (2 instances) |
| Instance Class | db.t3.medium |
| Storage Type | General Purpose SSD (gp3) |
| Allocated Storage | 20 GiB |
| Initial Database Name | lab |

#### Configurações de conectividade

| Configuração | Valor |
|---|---|
| VPC | Lab VPC |
| DB Subnet Group | DB Subnet Group |
| Public Access | No |
| Security Group | DB Security Group |
| Porta | 3306 |

#### Configurações adicionais

| Configuração | Valor |
|---|---|
| Enhanced Monitoring | Desabilitado |
| Performance Insights | Desabilitado |
| Automated Backups | Desabilitado |

Os backups automatizados foram definidos como
desabilitados nas instruções do laboratório para
agilizar a implantação.

Essa configuração não representa uma boa prática
para ambientes de produção.

As credenciais utilizadas no laboratório não serão
armazenadas neste repositório.

![configurações do RDS](/Domínio3/Armazenamento_e_Bancos_de_Dados/labs/Criando_Banco_de_Dados_RDS/images/Config_RDS.PNG)

![RDS criado](/Domínio3/Armazenamento_e_Bancos_de_Dados/labs/Criando_Banco_de_Dados_RDS/images/rds_criado.PNG)

### 6.4. Alta disponibilidade com Multi-AZ

A implantação Multi-AZ utilizada neste laboratório
mantém uma instância principal e uma instância standby
em diferentes zonas de disponibilidade.

Os dados são replicados de forma síncrona.

Em caso de falha da instância principal, o Amazon RDS
pode realizar o failover automaticamente.

A instância standby dessa modalidade não é utilizada
para distribuir consultas de leitura.

### 6.5. Task 4 — Integração com a aplicação web

Após a disponibilização do banco de dados, será
necessário obter o endpoint do RDS.

O endpoint representa o endereço DNS utilizado pela
aplicação para estabelecer uma conexão com o banco.

A aplicação web hospedada na EC2 será configurada
com os seguintes parâmetros:

- Endpoint do RDS
- Nome do banco de dados
- Usuário
- Senha

Após estabelecer a conexão, a aplicação disponibilizará
uma agenda de contatos (Address Book).

![app1](/Domínio3/Armazenamento_e_Bancos_de_Dados/labs/Criando_Banco_de_Dados_RDS/images/aplicacao1.PNG)

## 7. Validação da aplicação

A integração será validada através de operações CRUD.

| Operação | Descrição | Status |
|---|---|---|
| Create | Adicionar um contato | Pendente |
| Read | Consultar contatos | Pendente |
| Update | Editar um contato | Pendente |
| Delete | Excluir um contato | Pendente |

As operações permitem validar a comunicação entre
a aplicação web e o banco de dados relacional.

![app1](/Domínio3/Armazenamento_e_Bancos_de_Dados/labs/Criando_Banco_de_Dados_RDS/images/app2.PNG)

## 8. Arquitetura final

A arquitetura prevista é composta por:

- Amazon VPC
- Sub-redes públicas e privadas
- Duas zonas de disponibilidade
- Instância Amazon EC2
- Web Security Group
- DB Security Group
- DB Subnet Group
- Amazon RDS MySQL Multi-AZ
- Instância principal
- Instância standby

![diagrama final](/Domínio3/Armazenamento_e_Bancos_de_Dados/labs/Criando_Banco_de_Dados_RDS/images/diagrama_final.PNG)

## 9. Checklist de validação

- [X] DB Security Group criado
- [X] Porta 3306 configurada
- [X] DB Subnet Group criado
- [X] Sub-redes privadas selecionadas
- [X] Instância RDS criada
- [X] Multi-AZ configurado
- [X] Acesso público desabilitado
- [X] Endpoint identificado
- [X] Aplicação conectada ao banco
- [X] Inclusão de contatos validada
- [X] Consulta de contatos validada
- [X] Edição de contatos validada
- [X] Exclusão de contatos validada
- [X] Laboratório finalizado

## 10. Conhecimentos desenvolvidos

- Bancos de dados relacionais gerenciados.
- Integração entre Amazon EC2 e Amazon RDS.
- Alta disponibilidade com Multi-AZ.
- Replicação síncrona.
- Segmentação e isolamento de rede.
- Controle de acesso através de Security Groups.
- Persistência de dados.
- Operações CRUD.

## 11. Possíveis melhorias

Em um ambiente de produção, a arquitetura poderia
ser aprimorada com:

- Backups automatizados.
- AWS Secrets Manager para gerenciamento de credenciais.
- Criptografia em trânsito e em repouso.
- Monitoramento com Amazon CloudWatch.
- Read Replicas, caso exista demanda de leitura.
- Alta disponibilidade também na camada da aplicação.

Essas melhorias não fazem parte da execução original
do laboratório.

## 12. Conclusão

Este laboratório demonstra como o Amazon RDS pode
ser utilizado para disponibilizar um banco de dados
relacional gerenciado, integrado a uma aplicação web.

A atividade permite consolidar conceitos de segurança,
conectividade, persistência de dados e alta
disponibilidade na AWS.

## 13. Referências

- [Amazon RDS](https://aws.amazon.com/rds/)
- [Documentação do Amazon RDS](https://docs.aws.amazon.com/rds/)
- [Amazon RDS Multi-AZ](https://aws.amazon.com/rds/features/multi-az/)
- AWS Training and Certification — Build Your DB Server
  and Interact With Your DB Using an App.

---