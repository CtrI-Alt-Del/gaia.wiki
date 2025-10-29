# Entregáveis do Projeto Gaia (Ata de Requisitos)

Este documento detalha os entregáveis funcionais e não funcionais do Projeto Gaia. [cite_start]Ele é a nossa "fonte da verdade" para o que deve ser construído, com base na Ata de Requisitos formalmente acordada entre o Cliente (Diogo Branquinho) e a equipe de desenvolvimento (Ctrl Alt Del) em 23/09/2025[cite: 57, 58, 60, 61, 66, 67, 69].

Organizamos os entregáveis por áreas do projeto para facilitar a consulta.

---

## 🛰️ 1. Hardware e Coleta de Dados (A Estação)

Esta frente de trabalho envolve a criação do dispositivo físico de coleta.

* [cite_start]**Construção Física:** Devemos montar fisicamente uma estação meteorológica com todos os componentes necessários[cite: 23, 24].
* [cite_start]**Desenvolvimento do Datalogger:** Precisamos implementar o software (datalogger) que irá registrar os dados na estação[cite: 21, 22].
* [cite_start]**Funcionalidade do Datalogger:** O datalogger deve ser autônomo, eficiente e garantir que não haja perda de dados dos sensores[cite: 45, 46].

---

## 🖥️ 2. Plataforma Web e Visualização (O Portal)

Esta é a interface principal onde os usuários interagem com os dados.

### Gerenciamento de Entidades (CRUDs)
* [cite_start]**Estações:** A plataforma deve permitir o cadastro de estações, gerenciamento de seus sensores e localização[cite: 5, 6].
* [cite_start]**Parâmetros:** Deve ter funcionalidades completas de Criação, Leitura, Atualização e Exclusão (CRUD) para os parâmetros do sistema[cite: 7, 8].
* [cite_start]**Alarmes:** Deve ter funcionalidades completas de CRUD para as regras de alarme[cite: 9, 10].

### Dados e Visualização
* [cite_start]**Dashboards:** O sistema deve ter dashboards interativos para a visualização dos parâmetros meteorológicos[cite: 17, 18].
* [cite_start]**Relatórios:** Deve ser possível gerar relatórios baseados nos dados para análise de risco [cite: 19, 20][cite_start], com pelo menos três relatórios distintos[cite: 53, 54].
* [cite_start]**Análise Estatística:** Conceitos estatísticos devem ser aplicados nos dashboards e relatórios para enriquecer a análise[cite: 51, 52].
* [cite_start]**Geração de Alertas:** O sistema deve gerar alertas automaticamente com base nas condições climáticas definidas[cite: 11, 12].

### Usuários e Acesso
* [cite_start]**Gerenciamento de Usuários:** A plataforma deve permitir o cadastro, desativação, login e redefinição de senha[cite: 13, 14].
* [cite_start]**Controle de Acesso:** Deve haver controle de acesso para ações sensíveis (admin master) [cite: 13, 14] [cite_start]e, no mínimo, dois níveis de usuário (administrador e público)[cite: 49, 50].

---

## 🎓 3. Propósito Educacional e Social

Esta é a "alma" do projeto, focada no impacto além da tecnologia.

* [cite_start]**Landing Page Explicativa:** Devemos criar uma página que explique o funcionamento do sistema, o significado dos parâmetros e o impacto social do projeto[cite: 25, 26].
* [cite_start]**Engajamento Estudantil:** A solução deve ser uma ferramenta de Aprendizado Baseado em Problemas (PBL) para fomentar o interesse de alunos do ensino médio[cite: 32, 33, 34, 35].
* [cite_start]**Design e UX:** O design dos dashboards deve priorizar a usabilidade e a estética para garantir o engajamento[cite: 30, 31].

---

## ⚙️ 4. Backend, Infraestrutura e Qualidade

Estes são os pilares não funcionais que garantem que o sistema funcione de forma robusta, segura e confiável.

### Serviços e APIs
* [cite_start]**Recepção de Dados:** O backend deve ser capaz de processar e armazenar dados enviados de quaisquer sensores das estações[cite: 15, 16].
* [cite_start]**Robustez do Serviço:** O serviço de recepção de dados deve ser robusto e escalável[cite: 47, 48].
* [cite_start]**Documentação da API:** Todas as rotas da API devem ser detalhadamente documentadas, incluindo exemplos de uso[cite: 36, 37].

### Segurança e Confiabilidade
* [cite_start]**Segurança dos Dados:** O sistema deve obedecer à LGPD e aos princípios de CID (Confidencialidade, Integridade, Disponibilidade)[cite: 38, 39]. [cite_start]Usuários comuns não podem desativar dados sensíveis[cite: 39, 40].
* [cite_start]**Confiabilidade Operacional:** O sistema deve permanecer ativo "o tempo todo" para não perder nenhuma leitura de risco potencial[cite: 27, 28].

### DevOps e Documentação
* [cite_start]**Integração Contínua (IC):** Deve ser implementado um pipeline de IC para automação de testes e validações[cite: 41, 42].
* [cite_start]**Deploy Automático (CD):** Devemos configurar processos automáticos de deploy para garantir atualizações consistentes[cite: 43, 44].
* [cite_start]**Documentação Final:** Deve ser entregue um documento que explique todas as funcionalidades do sistema, servindo como manual de consulta e treinamento[cite: 3, 4].