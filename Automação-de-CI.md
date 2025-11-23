# Automação do Ciclo de Desenvolvimento (CI/CD)

O Projeto **Gaia** utiliza **GitHub Actions** para automatizar o ciclo de desenvolvimento, garantindo que o código enviado para o repositório esteja funcional, padronizado e pronto para entrega contínua (**Continuous Delivery**).  

Esse fluxo automatizado tem como objetivo **validar erros antes mesmo da revisão de código (code review)**, assegurando que apenas alterações estáveis e de qualidade avancem para a branch principal.

*(Este fluxo está ilustrado no diagrama da página [[Gestão do Processo]])*

---

## Workflow de Integração Contínua (CI)

O workflow de **Integração Contínua (Continuous Integration)** é executado automaticamente a cada **push** ou **pull request** realizado na branch principal do repositório.  

Ele garante que o código passe por todas as validações técnicas necessárias antes de ser revisado ou integrado, mantendo o repositório principal sempre em estado “deployável”.

---

### Etapas do Workflow

1. **Instalação das Dependências**  
   O ambiente é configurado a partir do zero, instalando todas as dependências do projeto.  
   *Objetivo:* garantir um ambiente limpo e reprodutível para execução das próximas etapas.

2. **Build do Projeto**  
   O código é compilado e empacotado para verificar se o projeto está em condições de ser implantado.  
   *Objetivo:* assegurar que o código em `main` esteja sempre pronto para deploy.

3. **Verificação de Tipos (Typecheck)**  
   O verificador de tipos (ex: TypeScript) é executado para identificar inconsistências de interface ou erros de estrutura.  
   *Objetivo:* detectar falhas antes mesmo da execução dos testes.

4. **Execução dos Testes Unitários**  
   São executados todos os testes unitários para validar o comportamento individual dos componentes do sistema.  
   *Objetivo:* evitar regressões e garantir que alterações não afetem funcionalidades existentes.

5. **Execução dos Testes de Integração**  
   Após os testes unitários, são executados os testes de integração para verificar se os módulos funcionam corretamente em conjunto.  
   *Objetivo:* validar fluxos reais e interações entre diferentes partes do sistema.

---

### Benefícios

- **Entrega contínua e confiável** do código;  
- **Detecção antecipada de erros**, antes da revisão;  
- **Redução de retrabalho** e falhas em produção;  
- **Repositório principal estável** e pronto para deploy;  
- **Integração mais fluida entre desenvolvedores**, com feedback rápido e automatizado.
