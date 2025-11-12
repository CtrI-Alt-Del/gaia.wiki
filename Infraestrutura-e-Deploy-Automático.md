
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

A arquitetura começa com **Infra as Code**: o Terraform versiona e aplica toda a infraestrutura e mantém o estado remoto em um bucket **S3**, com **DynamoDB** fazendo o lock de state para evitar corridas. Isso dá rastreabilidade, rollback e colaboração segura entre ambientes.

Dentro da **VPC**, você segmenta a rede em duas zonas: a **sub-rede pública (10.0.1.0/24)**, voltada para tráfego de/para a internet, e a **sub-rede privada (10.0.2.0/24)**, isolada e usada para dados sensíveis. O **Internet Gateway** dá saída pública às instâncias/tarefas em sub-rede pública; não há NAT gateway no desenho, então apenas workloads na pública têm egress direto para a internet.

Os apps rodam no **ECS**. Na sub-rede pública, ficam os serviços **Gaia Panel** (frontend) e **Gaia Server** (backend), expostos ao mundo por um **Application Load Balancer** que recebe o tráfego dos usuários e encaminha para as tarefas certas por regras de listener/path. As imagens desses serviços vêm do **ECR** (um repositório por app), e a linha tracejada indica esse fluxo de pull na hora de subir as tasks.

Na sub-rede privada, você concentra os dados: **RDS PostgreSQL** para persistência relacional e **ElastiCache (Redis)** para cache/filas rápidas. O **Gaia Server** acessa esses serviços por rotas internas, sem exposição pública, reduzindo superfície de ataque. O **Gaia Collector** também roda como serviço ECS (no desenho, alocado no domínio privado), fazendo ingestão/integração; ele conversa com provedores externos como **HiveMQ** (MQTT) e **MongoDB Atlas**, o que exige egress controlado (quando o Collector estiver em privada, você precisará de NAT; se mantido em pública, o IGW já resolve).

A segurança e o segredo de configuração ficam centralizados: **IAM** define papéis e políticas mínimos necessários por tarefa (least privilege), enquanto o **Secrets Manager** armazena credenciais (DB, tokens de serviços externos) que são injetadas nas tasks em runtime. Assim, variáveis sensíveis não ficam em imagem nem em código.

Por fim, todo o ciclo fecha: você **planeja** no Terraform, **aplica** mudanças versionadas, sobe novas imagens no **ECR**, o **ECS** agenda tasks nas sub-redes corretas, o **ALB** recebe tráfego de usuários e distribui para Panel/Server, que por sua vez acessam **RDS/Redis** internamente. O **Collector** integra fontes externas (HiveMQ/Atlas). É uma topologia clássica de três camadas com fronteira clara entre “edge” (ALB + serviços públicos) e “dados” (privado), privilegiando isolamento de rede, segredos gerenciados e deploy reproduzível.


### Diagrama da infraestrutura

<img width="1449" height="779" alt="image" src="https://github.com/user-attachments/assets/5d2b273e-a71e-463e-a100-dadeae840967" />

---

## Gargalos

<img width="1557" height="912" alt="image" src="https://github.com/user-attachments/assets/53957ba4-e5cf-4432-83df-5e16a2e375af" />

Foi executado um teste de carga de 15 minutos, com aumento gradual até 320 usuários virtuais, que gerou 43.767 requisições (~48,8 req/s), ~0,51% de falhas (225 erros) e 2 thresholds violados. As requisições foram leves em payload e os checks falhos coincidiram com as falhas de requisição. Ao correlacionar com as métricas do ambiente, verificou-se que o gargalo principal foi o alto uso de CPU no serviço, elevando a latência e contribuindo para os erros no topo da rampa.

Com base nisso, sugere-se que ao chegar perto deste momento trocar a instância EC2 de t3.medium para t4g.large. Embora ambos tenham 2 vCPUs (ou 2048 CPU units, o que mantém a mesma capacidade de agendamento), o t4g.large oferece 8 GiB de RAM contra 4 GiB do t3.medium. Como seus 8 containers consumiriam cerca de 4 GiB sozinhos, no t3.medium você ficaria sem folga para o SO e para o agente do ECS, aumentando risco de OOM e instabilidade; no t4g.large sobra memória de verdade e o cluster “respira”. Além disso, os Graviton (ARM) costumam entregar melhor relação preço/desempenho e eficiência energética, o que tende a reduzir o custo por RPS e tornar o comportamento sob burst/unlimited mais previsível.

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
