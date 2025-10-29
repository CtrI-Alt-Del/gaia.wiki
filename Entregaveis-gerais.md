# Entregáveis Gerais do Projeto Gaia

[cite_start]Este documento detalha os entregáveis funcionais e não funcionais do Projeto Gaia, conforme estabelecido na **Ata de Requisitos**[cite: 57].

[cite_start]Estes requisitos foram lidos, compreendidos e acordados entre o Cliente (Diogo Branquinho) [cite: 61] [cite_start]e a equipe de desenvolvimento (Ctrl Alt Del) [cite: 66, 67] [cite_start]em 23/09/2025 [cite: 63, 69][cite_start], servindo como a base para o desenvolvimento do projeto[cite: 58, 59].

## Requisitos Funcionais (O que o sistema fará)

* [cite_start]**RF1: Documentação da aplicação:** Documento que explica todas as funcionalidades do sistema para consulta e treinamento de usuários[cite: 3, 4].
* [cite_start]**RF2: Gerenciamento de Estações:** Cadastro de estações, gerenciamento de sensores, localização das áreas monitoradas[cite: 5, 6].
* [cite_start]**RF3: Gerenciamento de Parâmetros:** Funcionalidades completas de criação, leitura, atualização e exclusão[cite: 7, 8].
* [cite_start]**RF4: Gerenciamento de Alarmes:** Funcionalidades completas de criação, leitura, atualização e exclusão[cite: 9, 10].
* [cite_start]**RF5: Geração de Alertas:** Geração de alertas automaticamente com base em condições climáticas específicas[cite: 11, 12].
* [cite_start]**RF6: Gerenciamento de Usuários:** Cadastro de usuários, desativação, login, redefinição de senhas e controle de acesso para admin master[cite: 13, 14].
* [cite_start]**RF7: Recepção de Dados de Estações:** Processamento e armazenamento dos dados enviados pelas estações meteorológicas, suportando quaisquer dados de quaisquer sensores[cite: 15, 16].
* [cite_start]**RF8: Dashboards:** Visualização interativa dos parâmetros meteorológicos[cite: 17, 18].
* [cite_start]**RF9: Gerenciamento de Relatórios:** Relatórios baseados nos dados e parâmetros para análises de risco meteorológico[cite: 19, 20].
* [cite_start]**RF10: Desenvolvimento de Datalogger:** Implementação de um datalogger para registrar dados em uma estação meteorológica[cite: 21, 22].
* [cite_start]**RF11: Montagem de Estação Meteorológica:** Construção física de uma estação meteorológica com os componentes necessários[cite: 23, 24].
* [cite_start]**RF12: Landing Page explicativa:** Desenvolvimento de um guia sobre o funcionamento do sistema, o significado de cada parâmetro e o impacto social do monitoramento[cite: 25, 26].
* [cite_start]**RF13: Confiabilidade operacional:** Garantir que o sistema se mantenha ativo o tempo todo para não perder leituras de risco[cite: 27, 28].

## Requisitos Não Funcionais (Como o sistema deve ser)

* [cite_start]**RNF1: Experiência do Usuário (UX):** Design dos dashboards com prioridade para usabilidade e estética[cite: 30, 31].
* [cite_start]**RNF2/RNF3: Engajamento Estudantil:** Fomentar o interesse dos alunos do ensino médio pelo estudo através da aplicação prática de conceitos (Aprendizado Baseado em Problemas)[cite: 32, 33, 34, 35].
* [cite_start]**RNF4: Documentação de APIs:** Elaboração detalhada da documentação para todas as rotas da API, incluindo exemplos de uso[cite: 36, 37].
* **RNF5: Segurança dos dados:** Os dados devem obedecer a LGPD e CID. [cite_start]Dados sensíveis não podem ser desativados por usuários comuns[cite: 38, 39, 40].
* [cite_start]**RNF6: Pipeline de Integração Contínua (IC):** Implementação de um pipeline de IC para automação de testes e validações de código[cite: 41, 42].
* [cite_start]**RNF7: Deploy Automático:** Configuração de processos automáticos de deploy para atualizações consistentes[cite: 43, 44].
* [cite_start]**RNF8: Datalogger Funcional:** O datalogger deve ser capaz de coletar e registrar dados de forma autônoma e eficiente, evitando perda de dados[cite: 45, 46].
* [cite_start]**RNF9: Serviço de Recepção de Dados:** Criação de um serviço robusto e escalável para a recepção e processamento dos dados[cite: 47, 48].
* [cite_start]**RNF10: Controle de acesso:** Implementação de um sistema de controle de acesso com, no mínimo, dois níveis de usuário (administrador e público)[cite: 49, 50].
* [cite_start]**RNF11: Aplicação de Conceitos Estatísticos:** Integração de conceitos estatísticos nos dashboards e relatórios para enriquecer a análise[cite: 51, 52].
* [cite_start]**RNF12: Desenvolvimento de Relatórios:** Desenvolvimento de pelo menos três relatórios distintos que proporcionem insights sobre os dados coletados[cite: 53, 54].