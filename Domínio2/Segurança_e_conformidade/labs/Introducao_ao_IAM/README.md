
# AWS — Introdução ao Identity and Access Management (IAM)

![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?logo=amazonaws)
![IAM](https://img.shields.io/badge/AWS-IAM-DD344C)
![EC2](https://img.shields.io/badge/Amazon-EC2-FF9900)
![S3](https://img.shields.io/badge/Amazon-S3-569A31)
![Security](https://img.shields.io/badge/Cloud-Security-blue)

## 1. Sobre o laboratório

Este laboratório faz parte dos meus estudos para a certificação AWS Certified Cloud Practitioner (CLF-C02), realizados durante minha formação na Escola da Nuvem.

A atividade consiste em explorar o serviço AWS Identity and Access Management (IAM), compreendendo como gerenciar identidades, controlar permissões e restringir o acesso aos recursos da AWS.

Durante o laboratório, serão analisados usuários, grupos e políticas de acesso, simulando um cenário empresarial no qual diferentes profissionais possuem diferentes responsabilidades.

- **Certificação:** AWS Certified Cloud Practitioner (CLF-C02)
- **Domínio:** 2 — Segurança e Conformidade
- **Tópico:** Gerenciamento de Identidades e Acessos
- **Duração estimada:** 60 minutos

## 2. Objetivos

- Criar e aplicar uma política de senhas do IAM.
- Explorar usuários e grupos previamente criados.
- Analisar políticas de permissões.
- Compreender a diferença entre Managed Policies e Inline Policies.
- Associar usuários a grupos.
- Compreender a herança de permissões.
- Utilizar a URL de login do IAM.
- Validar permissões de acesso aos serviços AWS.
- Aplicar o princípio do menor privilégio.

## 3. Revisão teórica

Antes de iniciar o laboratório, revisar os seguintes conceitos:

- [X] AWS IAM.
- [X] IAM Users.
- [X] IAM Groups.
- [X] IAM Policies.
- [X] Managed Policies.
- [X] Inline Policies.
- [X] Autenticação e autorização.
- [X] Estrutura JSON das políticas IAM.
- [X] Princípio do menor privilégio.
- [X] Amazon S3 e Amazon EC2.

[Consultar resumo teórico de Segurança e Conformidade](../../README.md)

## 4. Serviços e recursos utilizados

| Serviço ou recurso | Finalidade |
|---|---|
| AWS IAM | Gerenciar identidades e permissões de acesso. |
| IAM Users | Representar identidades individuais. |
| IAM Groups | Organizar usuários com necessidades de acesso semelhantes. |
| IAM Policies | Definir ações permitidas ou negadas. |
| Password Policy | Estabelecer requisitos para senhas dos usuários IAM. |
| Amazon S3 | Validar permissões relacionadas ao armazenamento de objetos. |
| Amazon EC2 | Validar permissões de consulta e gerenciamento de instâncias. |
| AWS Management Console | Interface utilizada para configuração e testes. |

## 5. Cenário empresarial

Uma empresa está expandindo sua infraestrutura na AWS e utiliza serviços de armazenamento e computação, principalmente Amazon S3 e Amazon EC2.

Com a contratação de novos funcionários, é necessário configurar permissões de acordo com as responsabilidades de cada profissional.

| Usuário | Grupo | Responsabilidade |
|---|---|---|
| user-1 | S3-Support | Consultar recursos do Amazon S3. |
| user-2 | EC2-Support | Consultar recursos do Amazon EC2. |
| user-3 | EC2-Admin | Consultar, iniciar e parar instâncias EC2. |

O objetivo é garantir que cada funcionário tenha acesso apenas aos recursos necessários para desempenhar suas atividades.

![Imagem do cenário do laboratório](/Domínio2/Segurança_e_conformidade/labs/Introducao_ao_IAM/images/cenario_do_laboratorio.PNG)

## 6. Desenvolvimento do laboratório

### 6.1. Task 1 — Configuração da política de senhas

Inicialmente, será configurada uma política de senhas personalizada para fortalecer os requisitos de autenticação dos usuários IAM da conta AWS.

No console do IAM, acessar:

IAM > Account settings > Change password policy

As configurações propostas são:

| Requisito | Configuração |
|---|---|
| Comprimento mínimo | 10 caracteres |
| Letras maiúsculas | Obrigatório |
| Letras minúsculas | Obrigatório |
| Números | Obrigatório |
| Caracteres especiais | Obrigatório |
| Expiração de senha | 90 dias |
| Reutilização de senhas | Impedir reutilização das últimas 5 senhas |
| Usuários podem alterar suas senhas | Habilitado |
| Redefinição obrigatória pelo administrador após expiração | Desabilitado |

A política de senhas é configurada no nível da conta e se aplica às senhas dos usuários IAM.

Seu objetivo é estabelecer requisitos padronizados para a criação e manutenção das senhas.

<!-- Adicionar captura da política de senhas -->

### 6.2. Task 2 — Exploração de usuários e grupos

O ambiente do laboratório disponibiliza três usuários IAM previamente criados:

- user-1;
- user-2;
- user-3.

Também estão disponíveis três grupos:

- S3-Support;
- EC2-Support;
- EC2-Admin.

Nesta etapa, serão analisadas as permissões, credenciais e associações dos usuários.

Inicialmente, o user-1 possui uma senha de acesso ao console, mas não possui permissões atribuídas nem pertence a um grupo.

Isso demonstra a diferença entre autenticação e autorização:

- **Autenticação:** verifica a identidade do usuário.
- **Autorização:** determina quais recursos e ações o usuário pode acessar.

Um usuário pode conseguir entrar no console AWS sem possuir autorização para utilizar determinados serviços.

![Users](/Domínio2/Segurança_e_conformidade/labs/Introducao_ao_IAM/images/users.PNG)

![Groups](/Domínio2/Segurança_e_conformidade/labs/Introducao_ao_IAM/images/groups.PNG)

#### 6.2.1. Análise das políticas de permissões

Cada grupo possui uma política associada, de acordo com sua finalidade.

| Grupo | Política | Tipo |
|---|---|---|
| S3-Support | AmazonS3ReadOnlyAccess | AWS Managed Policy |
| EC2-Support | AmazonEC2ReadOnlyAccess | AWS Managed Policy |
| EC2-Admin | EC2-Admin-Policy | Inline Policy |

#### S3-Support

A política AmazonS3ReadOnlyAccess permite operações de leitura no Amazon S3.

Entre suas funcionalidades estão:

- Listar buckets.
- Consultar informações dos recursos.
- Acessar objetos conforme as permissões da política.

O usuário não recebe permissões de escrita por meio dessa política.

![s3](/Domínio2/Segurança_e_conformidade/labs/Introducao_ao_IAM/images/s3.PNG)

#### EC2-Support

A política AmazonEC2ReadOnlyAccess permite consultar informações relacionadas aos recursos de computação.

O usuário consegue visualizar instâncias EC2, mas não recebe permissões para iniciá-las, pará-las ou modificá-las por meio dessa política.

Esse tipo de acesso é adequado para profissionais responsáveis por atividades de suporte e consulta.

![Ec2 Suport](/Domínio2/Segurança_e_conformidade/labs/Introducao_ao_IAM/images/ec2.PNG)

#### EC2-Admin

O grupo EC2-Admin possui uma Inline Policy personalizada, denominada EC2-Admin-Policy.

Essa política permite:

- Consultar informações das instâncias EC2.
- Iniciar instâncias.
- Parar instâncias.

Diferentemente do grupo EC2-Support, esse grupo possui permissões para executar determinadas ações que alteram o estado das instâncias.

![Ec2 Admin](/Domínio2/Segurança_e_conformidade/labs/Introducao_ao_IAM/images/ec2admin.PNG)

#### 6.2.2. Managed Policies x Inline Policies

| Característica | Managed Policy | Inline Policy |
|---|---|---|
| Reutilização | Pode ser associada a múltiplas identidades. | Vinculada a uma única identidade. |
| Gerenciamento | Independente da identidade. | Integrada à identidade. |
| Atualização | Afeta as identidades associadas. | Afeta somente a identidade vinculada. |
| Exemplo | AmazonEC2ReadOnlyAccess | EC2-Admin-Policy |

#### 6.2.3. Estrutura de uma política IAM

As políticas IAM são representadas por documentos JSON que definem permissões.

Os principais elementos são:

| Elemento | Finalidade |
|---|---|
| Version | Versão da linguagem de políticas. |
| Statement | Conjunto de declarações de permissões. |
| Effect | Define se a ação é permitida ou negada. |
| Action | Define quais operações podem ser executadas. |
| Resource | Define os recursos aos quais a permissão se aplica. |

Exemplo didático de uma política que permite consultar instâncias EC2:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "ec2:DescribeInstances",
            "Resource": "*"
        }
    ]
}
```

Nesse exemplo:

- Allow: permite a execução da ação.
- ec2:DescribeInstances: permite consultar informações das instâncias EC2.
- Resource "*": aplica a declaração a todos os recursos abrangidos pela ação.

Esse exemplo é ilustrativo e não representa a política completa disponibilizada pelo laboratório.

### 6.3. Task 3 — Associação dos usuários aos grupos

Após analisar as políticas, os usuários serão adicionados aos grupos correspondentes às suas responsabilidades.

No console do IAM, acessar:

IAM > User groups > Selecionar grupo > Users > Add users

#### Associação de usuários

| Usuário | Grupo | Permissão |
|---|---|---|
| user-1 | S3-Support | Leitura no Amazon S3 |
| user-2 | EC2-Support | Leitura no Amazon EC2 |
| user-3 | EC2-Admin | Consulta, inicialização e parada de instâncias EC2 |

Ao adicionar um usuário a um grupo, ele recebe as permissões concedidas pelas políticas associadas ao grupo.

Essa abordagem facilita o gerenciamento de acessos, evitando a necessidade de configurar individualmente as mesmas permissões para vários usuários.

![S3 suport](/Domínio2/Segurança_e_conformidade/labs/Introducao_ao_IAM/images/s3_users_add.PNG)

![EC2 suport](/Domínio2/Segurança_e_conformidade/labs/Introducao_ao_IAM/images/add_ec2_user.PNG)

![EC2 Admin](/Domínio2/Segurança_e_conformidade/labs/Introducao_ao_IAM/images/add_ec2_user_admin.PNG)

Ao final dessa etapa, cada grupo deverá possuir um usuário associado.

### 6.4. Task 4 — Validação das permissões

Nesta etapa, serão realizados testes de acesso utilizando as credenciais de cada usuário.

O objetivo é verificar se as políticas configuradas permitem ou restringem corretamente as operações nos serviços AWS.

Para realizar os testes:

1. Acessar o Dashboard do IAM.
2. Localizar a URL de login dos usuários IAM.
3. Abrir uma janela anônima no navegador.
4. Autenticar-se com o usuário correspondente.
5. Testar as operações previstas.
6. Encerrar a sessão antes de acessar com outro usuário.

Por questões de segurança, as credenciais utilizadas no laboratório não serão armazenadas neste repositório.

#### 6.4.1. Teste do user-1 — S3-Support

O primeiro usuário representa um profissional responsável pelo suporte ao Amazon S3.

| Operação | Resultado esperado |
|---|---|
| Listar buckets S3 | Permitido |
| Consultar objetos S3 | Permitido |
| Visualizar instâncias EC2 | Negado |

O usuário deverá conseguir consultar os recursos do Amazon S3, mas não deverá conseguir visualizar instâncias EC2.

![user-1 — S3-Support](/Domínio2/Segurança_e_conformidade/labs/Introducao_ao_IAM/images/user1_s3.PNG)

![user-1 — EC2-Suport](/Domínio2/Segurança_e_conformidade/labs/Introducao_ao_IAM/images/user1_ec2.PNG) 

#### 6.4.2. Teste do user-2 — EC2-Support

O segundo usuário representa um profissional responsável pelo suporte ao Amazon EC2.

| Operação | Resultado esperado |
|---|---|
| Visualizar instâncias EC2 | Permitido |
| Parar instâncias EC2 | Negado |
| Listar buckets S3 | Negado |

Ao tentar parar uma instância, o usuário deverá receber uma mensagem informando que não possui autorização para executar a operação.

Esse comportamento demonstra a diferença entre permissões de leitura e permissões de gerenciamento.

![user-2 — EC2-Suport](/Domínio2/Segurança_e_conformidade/labs/Introducao_ao_IAM/images/user2_ec2.PNG)

![User 1 S3 Suport](/Domínio2/Segurança_e_conformidade/labs/Introducao_ao_IAM/images/user2_ec2_admin.PNG)

![User 1 S3 Suport](/Domínio2/Segurança_e_conformidade/labs/Introducao_ao_IAM/images/user2_s3.PNG)

#### 6.4.3. Teste do user-3 — EC2-Admin

O terceiro usuário representa um administrador responsável pelo gerenciamento das instâncias EC2.

| Operação | Resultado esperado |
|---|---|
| Visualizar instâncias EC2 | Permitido |
| Iniciar instâncias EC2 | Permitido pela política |
| Parar instâncias EC2 | Permitido |

Durante o teste proposto pelo laboratório, o usuário deverá conseguir parar a instância EC2.

A instância deverá apresentar o estado Stopping e, posteriormente, Stopped.

![](/Domínio2/Segurança_e_conformidade/labs/Introducao_ao_IAM/images/user3_ec2_admin.PNG)

## 7. Estrutura final de permissões

A configuração final prevista para o ambiente IAM pode ser representada da seguinte maneira:

```mermaid
flowchart TD
    IAM[AWS IAM]

    IAM --> U1[user-1]
    IAM --> U2[user-2]
    IAM --> U3[user-3]

    U1 --> G1[S3-Support]
    U2 --> G2[EC2-Support]
    U3 --> G3[EC2-Admin]

    G1 --> P1[AmazonS3ReadOnlyAccess]
    G2 --> P2[AmazonEC2ReadOnlyAccess]
    G3 --> P3[EC2-Admin-Policy]

    P1 --> S3[Amazon S3 - Leitura]
    P2 --> EC2[Amazon EC2 - Leitura]
    P3 --> ADM[Amazon EC2 - Consultar, iniciar e parar]
```

Os usuários recebem permissões de acordo com as políticas associadas aos seus respectivos grupos.

## 8. Matriz de permissões

A tabela abaixo representa as permissões esperadas considerando os grupos e políticas utilizados no laboratório.

| Operação | user-1 | user-2 | user-3 |
|---|:---:|:---:|:---:|
| Listar buckets S3 | Sim | Não | Não |
| Consultar objetos S3 | Sim | Não | Não |
| Visualizar instâncias EC2 | Não | Sim | Sim |
| Iniciar instâncias EC2 | Não | Não | Sim |
| Parar instâncias EC2 | Não | Não | Sim |

Nem todas as operações dessa matriz são executadas durante o laboratório. Algumas representam permissões previstas pelas políticas analisadas.

## 9. Checklist de validação

- [x] Política de senhas configurada.
- [x] Usuários IAM analisados.
- [x] Grupos IAM analisados.
- [x] Managed Policies identificadas.
- [x] Inline Policy identificada.
- [x] user-1 associado ao S3-Support.
- [x] user-2 associado ao EC2-Support.
- [x] user-3 associado ao EC2-Admin.
- [x] Login realizado com os três usuários.
- [x] Acesso do user-1 ao S3 validado.
- [x] Acesso do user-1 ao EC2 negado.
- [x] Acesso de leitura do user-2 ao EC2 validado.
- [x] Tentativa de parada da EC2 pelo user-2 negada.
- [x] Acesso do user-2 ao S3 negado.
- [x] Parada da EC2 pelo user-3 validada.
- [x] Laboratório finalizado.

## 10. Conhecimentos desenvolvidos

### Gerenciamento de identidades

O AWS IAM permite controlar quem pode acessar os recursos da AWS e quais operações cada identidade pode executar.

### Gerenciamento de permissões

As políticas IAM definem as ações permitidas ou negadas para determinados recursos.

### Herança de permissões

Os usuários podem receber permissões por meio dos grupos aos quais pertencem, facilitando o gerenciamento de acessos.

### Princípio do menor privilégio

Cada usuário deve receber somente as permissões necessárias para executar suas responsabilidades.

### Autenticação e autorização

Possuir credenciais válidas não significa possuir autorização para acessar todos os serviços da AWS.

### Negação implícita

Quando uma ação não possui uma permissão aplicável que a autorize, ela é negada por padrão.

Uma negação explícita também prevalece sobre uma permissão de acesso.

### Separação de responsabilidades

Diferentes profissionais podem possuir diferentes níveis de acesso ao mesmo serviço, de acordo com suas funções.

## 11. Aplicação em um cenário de Engenharia de Dados

Os conceitos estudados neste laboratório também podem ser aplicados em projetos de Engenharia de Dados.

Por exemplo, em um Data Lake na AWS:

- Analistas podem receber permissões de leitura em buckets S3.
- Engenheiros de dados podem receber permissões específicas de leitura e escrita.
- Administradores podem receber permissões para gerenciar determinados recursos.
- Serviços como AWS Glue e AWS Lambda podem utilizar IAM Roles para acessar os dados necessários ao processamento.

Essa separação permite controlar o acesso aos dados e reduzir o risco de alterações ou acessos não autorizados.

Esse cenário representa uma aplicação adicional dos conceitos estudados e não faz parte da execução original do laboratório.

## 12. Boas práticas de segurança

Em ambientes reais, algumas práticas recomendadas são:

- Aplicar o princípio do menor privilégio.
- Evitar o uso cotidiano do usuário root.
- Habilitar autenticação multifator (MFA).
- Utilizar grupos para organizar permissões de usuários IAM.
- Priorizar IAM Roles e credenciais temporárias.
- Utilizar federação de identidades para acessos humanos, quando aplicável.
- Revisar periodicamente as permissões concedidas.
- Não compartilhar credenciais.
- Não armazenar senhas ou chaves de acesso em repositórios Git.
- Utilizar o AWS IAM Access Analyzer para auxiliar na análise de acessos.

Essas recomendações complementam os conceitos do laboratório.

## 13. Conclusão

Este laboratório demonstra como o AWS IAM permite gerenciar identidades e controlar o acesso aos recursos da AWS.

A associação de usuários a grupos com diferentes políticas de permissões permite compreender, na prática, como aplicar a separação de responsabilidades e o princípio do menor privilégio.

Os testes de acesso permitem verificar a diferença entre autenticação e autorização, além de demonstrar como as políticas IAM influenciam as operações disponíveis para cada usuário.

Esses conhecimentos são fundamentais para a construção de ambientes seguros na AWS e para a preparação da certificação AWS Certified Cloud Practitioner.

## 14. Referências

- [AWS IAM](https://aws.amazon.com/iam/)
- [Documentação do AWS IAM](https://docs.aws.amazon.com/iam/)
- [Amazon S3](https://aws.amazon.com/s3/)
- [Amazon EC2](https://aws.amazon.com/ec2/)
- AWS Training and Certification — Introduction to AWS Identity and Access Management (IAM).

---