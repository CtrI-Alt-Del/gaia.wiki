
# Requisitos do ambiente

## Provedor de nuvem

- O sistema deve rodar em ambiente de nuvem provisionado pela AWS, sendo que alguns componentes do sistema pode ser hospedado em algum serviço terceiro, visando redução de custos.

## Sistema operacional

Amazon Linux 2023, pois foi acordado que toda aplicação deve ser executada em um ambiente Linux, sendo que o sistema operacional deve ser a versão mais recente disponível e que tenha LTS de pelo menos 5 anos.

## Separação de ambientes

O sistema deve conter um ambiente de homologação, denominado como `staging`, focado para realização de testes de sistema e um ambiente de produção, denominado como `production`, que de fato será utilizado pelos clientes finais.

## Escalabilidade

- A escala inicial terá 100 estações meterologicas enviando dados a cada 10 minutos, com um máximo de 1000 usuários simultâneos. A quantidade de estações e usuários dobra a cada mês.
- O payload do dado enviado de cada estação é de no minumo 44 bytes para cada parâmetro associado à estação


## Armazenamento de dados

- Todo e qualquer dado armazenaado no sistema deve ser mantido para sempre
- Deverá ser realizado um backup de dados a cada mês

## Restrições de rede

- As instâncias das aplicações podem estar em uma subrede pública, contudo as instâncias de banco de dados devem estar em uma subrede privada obrigatoriamente
- Todo tráfego HTTP deve ser mediante HTTPS com certificado SSL

## Orçamento

- O custo médio mensal da infraestrutura considerando todos os ambientes o máximo de previsão de escala não deve exceder R$1000,00 por mês

## Implementação da infraestrutura

Componentes Principais

### 1. Provedor, Estado e Workspaces

* Uso do **provider AWS (~> 6)**.
* **Estado remoto no S3** com **lock no DynamoDB**, evitando conflitos entre usuários.
* **Workspaces por ambiente** (ex.: dev, staging, prod) para isolar estados.

---

### 2. Rede Base (VPC)

* VPC `/16` com:

  * **2 sub-redes públicas** (ALB e, hoje, ECS).
  * **2 sub-redes privadas** (RDS, ElastiCache).
* **Internet Gateway** ligado às sub-redes públicas.
* **Tabelas de rota** configuradas conforme público/privado.

---

### 3. Segurança

* **Security Groups segmentados por função**:

  * ALB: HTTP :80 aberto para a internet.
  * Panel/Server: só recebem tráfego do SG do ALB.
  * PostgreSQL/Redis: só aceitam conexões do SG do Server.
  * Collector: SG apenas de saída.
* **Secrets Manager** para segredos de cada serviço.
* **IAM** com políticas mínimas necessárias por tarefa.

---

### 4. Balanceamento e Aplicações

* **Application Load Balancer público**:

  * Rota padrão → frontend **Panel**.
  * Path `/server/*` → backend **Server**.
* Serviços **Panel, Server e Collector** no **ECS Fargate**, cada um com:

  * Task definition própria.
  * Imagem no **ECR**.
  * **CloudWatch Log Group** dedicado.
* **Collector** sem ALB, comunicando-se com o Server via **Cloud Map (namespace privado)**.

---

### 5. Armazenamento de Dados

* **RDS PostgreSQL**:

  * Sub-redes privadas.
  * Classe configurável, ~20 GiB, single-AZ por padrão.
  * Senha gerada via Terraform e armazenada no **Secrets Manager**.
* **ElastiCache Redis**:

  * Cluster de 1 nó em sub-redes privadas.
  * Criptografia em trânsito/repouso configurável por ambiente.

---

### 6. Contêiner Registry e Deploy

* **3 repositórios ECR**: Panel, Server, Collector, com **scan automático**.
* **GitHub Actions + OIDC**:

  * Pipelines assumem **roles específicas na AWS**.
  * Permissões restritas a ECR/ECS/IAM necessárias.
  * Sem uso de chaves de acesso estáticas.

---

### 7. Capacidade (EC2 + Fargate)

* **Launch Template ECS-optimized** + **Auto Scaling Group** em sub-redes públicas.
* Suporte a **Capacity Provider EC2**.
* Estratégia padrão do cluster ainda aponta para EC2, mas serviços atuais usam **launch type Fargate fixo**.

---

### 8. Observabilidade e Operações

* **CloudWatch Logs** para logs de contêineres.
* **IAM Role** das tasks habilita **ECS Exec via SSM**, permitindo troubleshooting seguro.

---

### 9. Custos e Alertas

* **SNS Topic** para notificações financeiras.
* **AWS Budget** mensal (US$ 100) dispara alerta ao atingir 100% do gasto real ou previsto.
* Mesmo tópico pode ser reutilizado para outros alertas futuros.


## Etapas da pipeline de deploy automático du uma aplicação

1. **Entrada e variáveis**

   * `workflow_call` recebe o `environment` (`dev`, `staging`, `prod` etc).
   * Monta nomes do ECR, cluster, service, task e container com base nesse ambiente.

2. **Checkout do código**

   * Baixa o repositório para o runner do GitHub Actions.

3. **Geração da tag da imagem**

   * Pega os 7 primeiros caracteres do `GITHUB_SHA` e guarda como `TAG` para versionar a imagem.

4. **Configuração das credenciais AWS**

   * Assume o role (`AWS_ROLE_ARN`) e define a região para poder usar AWS CLI com segurança.

5. **Login no ECR**

   * Autentica no registry do ECR para conseguir fazer `docker push`.

6. **Build e push da imagem Docker**

   * Build da imagem com tag `$TAG`.
   * Marca também como `latest`.
   * Faz push de todas as tags para o repositório ECR.
   * Salva a URI exata da imagem construída.

7. **Update da ECS Task Definition e Service**

   * Busca a task definition atual.
   * Atualiza somente a imagem do container certo para a nova `image_uri`.
   * Remove campos que não podem ser reenviados (`taskDefinitionArn`, `revision`, etc).
   * Registra uma nova revisão da task definition.
   * Atualiza o serviço ECS para usar essa nova revisão (acionando o deploy).

## Etapas da pipeline de deploy automático do código Terraform

1. **Entrada do ambiente**

   * Workflow é chamado por outro (`workflow_call`) informando `environment` (ex: `dev`, `staging`, `prod`).

2. **Checkout do código**

   * Baixa o repositório para o runner.

3. **Configuração das credenciais AWS**

   * Assume o role definido no `AWS_ROLE_ARN` e usa `AWS_REGION` para autorizar comandos AWS/Terraform.

4. **Setup do Terraform**

   * Instala a versão do Terraform definida em `TERRAFORM_VERSION`.

5. **Initialize Terraform**

   * Roda `terraform init` na pasta `./src` para baixar providers, configurar backend etc.

6. **Seleciona (ou cria) o workspace**

   * Usa `terraform workspace select <environment>`; se não existir, cria.
   * Isso separa o estado por ambiente.

7. **Aplica a infra (deploy)**

   * Roda `terraform apply` usando o arquivo `envs/<environment>.tfvars` com as variáveis específicas do ambiente, sem pedir confirmação (`-auto-approve`).
   * Resultado: provisiona/atualiza toda infra AWS daquele ambiente.
