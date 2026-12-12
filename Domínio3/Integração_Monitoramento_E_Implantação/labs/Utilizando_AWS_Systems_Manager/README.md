
# AWS — Utilizando o AWS Systems Manager

![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900)
![SSM](https://img.shields.io/badge/AWS-Systems_Manager-DD344C)
![EC2](https://img.shields.io/badge/Amazon-EC2-FF9900)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux)
![CLI](https://img.shields.io/badge/AWS-CLI-blue)

## 1. Sobre o laboratório

Este laboratório faz parte dos meus estudos para a
certificação AWS Certified Cloud Practitioner (CLF-C02),
realizados durante minha formação na Escola da Nuvem.

A atividade consiste em utilizar o AWS Systems Manager
para centralizar o gerenciamento de recursos, automatizar
tarefas operacionais, gerenciar configurações de aplicações
e acessar instâncias EC2 de forma segura.

- **Domínio:** 3 — Tecnologia e Serviços de Nuvem
- **Tópico:** Integração, Monitoramento e Implantação
- **Duração estimada:** 30 minutos
- **Status:** Em desenvolvimento

## 2. Objetivos

- Consultar informações de instâncias gerenciadas.
- Coletar inventários de software.
- Executar comandos remotamente.
- Automatizar a instalação de aplicações.
- Gerenciar parâmetros de configuração.
- Acessar instâncias sem utilizar SSH.
- Compreender o gerenciamento centralizado de recursos.

## 3. Revisão teórica

Antes de iniciar o laboratório:

- [ ] AWS Systems Manager
- [ ] SSM Agent
- [ ] Managed Nodes
- [ ] Fleet Manager
- [ ] Inventory
- [ ] Run Command
- [ ] SSM Documents
- [ ] Parameter Store
- [ ] Session Manager
- [ ] IAM Roles e Policies
- [ ] Security Groups
- [ ] AWS CLI
- [ ] AWS CloudTrail

### Materiais de estudo

- [Integração, Monitoramento e Implantação](../../README.md)
- [Serviços de Computação](../../../Serviços_de_Computação/README.md)
- [Redes na AWS](../../../Redes_na_AWS/README.md)

## 4. Serviços e recursos utilizados

| Recurso | Finalidade |
|---|---|
| AWS Systems Manager | Gerenciamento operacional centralizado |
| Amazon EC2 | Hospedagem da aplicação |
| SSM Agent | Comunicação entre a instância e o Systems Manager |
| Fleet Manager | Gerenciamento de instâncias |
| Inventory | Coleta de informações de software |
| Run Command | Execução remota de comandos |
| SSM Documents | Definição das ações executadas |
| Parameter Store | Armazenamento de configurações |
| Session Manager | Acesso seguro ao terminal |
| AWS IAM | Controle de identidades e permissões |
| AWS CLI | Interação com serviços AWS por linha de comando |

## 5. Arquitetura inicial

O ambiente disponibiliza uma instância Amazon EC2
previamente configurada como uma instância gerenciada
pelo AWS Systems Manager.

O SSM Agent está instalado e registrado no serviço,
permitindo a execução das atividades propostas.

<!-- Adicionar captura da infraestrutura inicial -->

## 6. Desenvolvimento do laboratório

### 6.1. Task 1 — Coleta de inventário

O primeiro passo consiste em utilizar Fleet Manager
e Inventory para coletar informações sobre os softwares
e as configurações da instância gerenciada.

Caminho no console:

Systems Manager > Fleet Manager > Setup Inventory

#### Configurações

| Configuração | Valor |
|---|---|
| Nome | Inventory-Association |
| Seleção de destino | Manually selecting instances |
| Instância | Managed Instance |
| Demais configurações | Padrão |

Após a criação da associação, será possível consultar
informações sobre os aplicativos instalados na instância.

<!-- Adicionar captura da associação de inventário -->

<!-- Adicionar captura dos softwares instalados -->

#### Conceito aplicado

O Systems Manager Inventory permite coletar informações
operacionais sem precisar acessar individualmente cada
servidor por meio de SSH.

Essa funcionalidade facilita a identificação de softwares
instalados e configurações que precisam ser atualizadas.

### 6.2. Task 2 — Instalação de aplicação com Run Command

Nesta etapa, será utilizada a funcionalidade Run Command
para instalar uma aplicação web denominada
Widget Manufacturing Dashboard.

Caminho no console:

Systems Manager > Run Command > Run command

#### Configurações

| Configuração | Valor |
|---|---|
| Owner | Owned by me |
| Descrição do documento | Install Dashboard App |
| Document version | 1 (Default) |
| Target selection | Choose instances manually |
| Instância | Managed Instance |
| Saída para bucket S3 | Desabilitada |

O documento SSM executa um script responsável por:

- Instalar o servidor web Apache.
- Instalar PHP.
- Instalar o AWS SDK.
- Instalar a aplicação web.
- Inicializar o servidor web.

<!-- Adicionar captura do documento SSM -->

<!-- Adicionar captura da execução do Run Command -->

#### Validação

Após a execução, o status esperado do comando é Success.

A aplicação deverá estar disponível por meio do endereço
IP público da instância EC2.

<!-- Adicionar captura do status Success -->

<!-- Adicionar captura da aplicação instalada -->

#### Conceito aplicado

Run Command permite executar comandos remotamente
em instâncias gerenciadas.

Em ambientes com múltiplas instâncias, é possível
selecionar recursos por meio de tags e executar
uma mesma tarefa em escala.

### 6.3. Task 3 — Gerenciamento de configurações

Nesta etapa, será utilizado o Parameter Store para
armazenar uma configuração consumida pela aplicação.

Caminho no console:

Systems Manager > Parameter Store > Create parameter

#### Configurações

| Configuração | Valor |
|---|---|
| Name | /dashboard/show-beta-features |
| Description | Display beta features |
| Tier | Standard |
| Type | String |
| Value | True |

<!-- Adicionar captura da criação do parâmetro -->

A aplicação consulta o Parameter Store para verificar
se a funcionalidade beta deve ser disponibilizada.

#### Resultado esperado

Antes da criação do parâmetro:

- Aplicação exibindo dois gráficos.

Após a criação do parâmetro:

- Aplicação exibindo três gráficos.

<!-- Adicionar captura da aplicação antes -->

<!-- Adicionar captura da aplicação depois -->

#### Conceito aplicado

O Parameter Store permite separar configurações
do código-fonte da aplicação.

Essa abordagem facilita a alteração de comportamentos
da aplicação sem a necessidade de uma nova implantação,
desde que a aplicação consulte os parâmetros.

A técnica utilizada neste laboratório é um exemplo
de Feature Flag, que permite ativar ou desativar
funcionalidades de uma aplicação.

### 6.4. Task 4 — Acesso à instância com Session Manager

Nesta etapa, será utilizado o Session Manager para
estabelecer uma sessão interativa com a instância EC2.

Caminho no console:

Systems Manager > Session Manager > Start session

Selecionar a instância Managed Instance e iniciar
uma sessão pelo navegador.

<!-- Adicionar captura da seleção da instância -->

<!-- Adicionar captura do terminal -->

#### Consultar arquivos da aplicação

```bash
ls /var/www/html
```

Esse comando lista os arquivos da aplicação web
instalada na instância.

<!-- Adicionar captura dos arquivos -->

#### Consultar informações da instância

Após configurar a região utilizada pelo laboratório,
executar:

```bash
aws ec2 describe-instances
```

O comando retorna informações das instâncias EC2
em formato JSON, conforme as permissões disponíveis.

<!-- Adicionar captura da saída JSON -->

#### Conceito aplicado

O Session Manager permite acessar instâncias
gerenciadas sem precisar:

- Abrir portas de entrada para SSH.
- Gerenciar chaves SSH.
- Manter um Bastion Host.

O acesso pode ser controlado por políticas IAM,
e as chamadas de API podem ser auditadas por
meio do AWS CloudTrail.

## 7. Arquitetura final

```mermaid
flowchart TD
    U[Administrador] --> SSM[AWS Systems Manager]

    SSM --> FM[Fleet Manager e Inventory]
    SSM --> RC[Run Command]
    SSM --> PS[Parameter Store]
    SSM --> SM[Session Manager]

    FM --> EC2
    RC --> EC2
    SM --> EC2

    subgraph VPC
        EC2[Amazon EC2 - SSM Agent]
        EC2 --> APP[Widget Manufacturing Dashboard]
    end

    APP --> PS
    CLIENT[Cliente] --> APP
```

A arquitetura representa o gerenciamento centralizado
da instância EC2 e a integração da aplicação com
o Parameter Store.

## 8. Validação dos resultados

| Teste | Resultado esperado | Status |
|---|---|---|
| Coleta de inventário | Softwares identificados | Pendente |
| Run Command | Execução com status Success | Pendente |
| Instalação da aplicação | Dashboard disponível | Pendente |
| Parameter Store | Parâmetro criado | Pendente |
| Feature Flag | Terceiro gráfico exibido | Pendente |
| Session Manager | Sessão estabelecida | Pendente |
| Comando Linux | Arquivos listados | Pendente |
| AWS CLI | Informações EC2 em JSON | Pendente |

## 9. Checklist de execução

- [ ] Instância gerenciada identificada.
- [ ] Associação de inventário criada.
- [ ] Softwares instalados consultados.
- [ ] Documento SSM identificado.
- [ ] Run Command executado.
- [ ] Aplicação web validada.
- [ ] Parâmetro criado no Parameter Store.
- [ ] Funcionalidade beta ativada.
- [ ] Sessão iniciada pelo Session Manager.
- [ ] Arquivos da aplicação consultados.
- [ ] Comando AWS CLI executado.
- [ ] Laboratório finalizado.

## 10. Conhecimentos desenvolvidos

- Gerenciamento centralizado de infraestrutura.
- Automação de tarefas operacionais.
- Execução remota de comandos.
- Gerenciamento de configurações.
- Inventário de software.
- Feature Flags.
- Acesso seguro a instâncias.
- Controle de permissões.
- Auditoria de atividades.
- Utilização da AWS CLI.

## 11. Aplicação em Engenharia de Dados

O AWS Systems Manager pode auxiliar na administração
de ambientes de processamento de dados hospedados
em instâncias EC2.

Exemplos de utilização:

- Instalar dependências de pipelines de dados.
- Atualizar bibliotecas Python.
- Verificar versões de softwares.
- Armazenar parâmetros de configuração de pipelines.
- Executar scripts em instâncias gerenciadas.
- Investigar falhas de processamento.
- Acessar servidores sem expor a porta SSH.

Esses exemplos representam aplicações complementares
dos conceitos estudados no laboratório.

## 12. Boas práticas

- Aplicar o princípio do menor privilégio.
- Priorizar o Session Manager quando aplicável.
- Evitar a exposição desnecessária da porta 22.
- Utilizar IAM Roles e credenciais temporárias.
- Manter o SSM Agent atualizado.
- Utilizar tags para organizar recursos.
- Proteger parâmetros sensíveis com SecureString.
- Utilizar AWS Secrets Manager quando houver
  necessidade de gerenciamento e rotação de segredos.
- Configurar registros e auditoria de atividades.

## 13. Conclusão

Este laboratório demonstra como o AWS Systems Manager
pode simplificar o gerenciamento operacional de recursos
na AWS.

A utilização de Inventory, Run Command, Parameter Store
e Session Manager permite centralizar atividades
administrativas, automatizar tarefas e reduzir
a necessidade de acesso direto aos servidores.

Esses conceitos são importantes para a construção
de ambientes seguros, automatizados e escaláveis.

## 14. Referências

- [AWS Systems Manager](https://aws.amazon.com/systems-manager/)
- [Documentação do Systems Manager](https://docs.aws.amazon.com/systems-manager/)
- [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- AWS Training and Certification — Using AWS Systems Manager.

---

