# 🌍 Bem-vindo ao Projeto Gaia

Este é o Wiki oficial do **Projeto Gaia**, uma solução completa de monitoramento meteorológico desenvolvida pela equipe **Ctrl+Alt+Del** para a **Tecsus**.

Nosso objetivo é duplo:
1.  **Tecnológico:** Criar um sistema IoT de baixo custo para coleta e análise de dados ambientais.
2.  **Educacional:** Transformar esses dados em uma ferramenta pedagógica para alunos do ensino médio, conscientizando sobre prevenção de desastres.

Este Wiki centraliza toda a documentação essencial do projeto, desde a arquitetura técnica até nossos processos de trabalho.

---

## 🧭 Navegação Rápida

Acesse rapidamente as seções principais da nossa documentação:

* **[📦 Produto](#o-produto-gaia):** O que estamos construindo, a arquitetura do sistema e a visão geral do produto.
* **[📋 Processo](#nosso-processo-de-trabalho):** Como trabalhamos, nossas metodologias, rituais e definições de qualidade (DoD/DoR).
* **[🚀 DevOps](#nossas-praticas-devops):** Como gerenciamos, versionamos e entregamos nosso código (Branches, CI/CD).

---

## 1. O Desafio (A Dor do Cliente)

A **Tecsus** nos procurou com a necessidade estratégica de expandir seu portfólio para o **monitoramento ambiental**. O desafio era criar uma solução completa (hardware e software) que fosse:

* **Econômica:** De baixo custo para ser escalável.
* **Completa:** Um desenvolvimento de ponta a ponta.
* **Pedagógica:** Servir como ferramenta de ensino para alunos.
* **Validada:** Implementada em locais reais (escolas e faculdades).

Em resumo, a Tecsus precisava de um produto inovador, acessível e com forte apelo social.

## 2. A Solução (O Ecossistema Gaia)

Nossa proposta é um ecossistema integrado que se divide em três pilares:

1.  **Hardware:** Estações meteorológicas de baixo custo (vento, chuva, umidade, temperatura, pressão).
2.  **Infraestrutura de Dados:** Um fluxo robusto usando Broker MQTT para coletar, tratar e armazenar os dados de forma segura.
3.  **Software (Portal Educacional):** Uma plataforma web que oferece dashboards técnicos para a Tecsus e, ao mesmo tempo, apresenta os dados de forma didática para a comunidade.

## 3. Nossos Diferenciais

* **Custo-Benefício:** Atingimos o baixo custo usando componentes acessíveis e software open-source.
* **Abordagem Holística:** Entregamos uma solução *end-to-end*, do sensor físico à interface web.
* **Foco no Engajamento:** O portal educacional transforma um produto técnico em uma ferramenta de Aprendizagem Baseada em Problemas (PBL).
* **Validação em Campo:** Os protótipos em ambientes reais garantem a eficácia e usabilidade do produto.

## 4. Informações Gerais do Produto

* **Nome do Projeto:** Gaia
* **Equipe Responsável:** Ctrl+Alt+Del
* **Público-Alvo:** Tecsus, alunos e professores do ensino médio, comunidades locais.
* **Tecnologias Envolvidas:**
    * **Hardware:** Sensores meteorológicos, microcontroladores.
    * **Comunicação:** Protocolos IoT (HiveMQ).
    * **Backend:** NestJS, Node.js.
    * **Frontend:** Remix, Tailwind CSS.
    * **Banco de Dados:** MongoDB, PostgreSQL, Prisma.
    * **Infraestrutura:** Docker, Terraform.