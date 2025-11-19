# Diretrizes de Testes de Integração (Gaia-Server)

### 1. O Alvo do Teste: Vários Casos de Usos

Testes de interação de vários casos de usos.

-   **O que testar:** É testado as interações entre vários casos de usos.
-   **Cobertura Essencial:**
    1.  Interação correta entre os vários casos de usos.
    2.  Cada fluxo de exceção ou erro (ex: validação falha, permissão negada, recurso não encontrado).

### 2. A Regra de Dependências.

-   **Mocks são OBRIGATÓRIOS** para dependências fora da aplicação.
-   Isso inclui:
    -   Repositórios (Banco de Dados)
    -   Serviços de terceiros (APIs, gateways de pagamento)

### 3. Ferramentas e Estrutura de Arquivos

-   **Framework:** `Vitest`
-   **Localização:** Os testes ficam no diretório `tests` na raiz do projeto

### 4. Processo e Responsabilidade

1.  **Quem?** Será designado um integrante da equipe para priorizar o teste de integração.
2.  **Quando?** Quando as outras tarefas na User Story relacionada estiverem concluída.
3.  **CI/CD Falhou?** O autor do PR deve corrigir o teste ou a implementação antes do merge.
4.  **Refatoração?** Após alteração no comportamento deve ser avisado o tester responsável para fazer a alteração nos testes.
5.  **Quebra Massiva (>10 testes)?** Ao alterar algo central:
    1.  **Pause** a implementação.
    2.  **Alerte** a equipe sobre o impacto.
    3.  **Valide** se a nova abordagem está correta antes de prosseguir com a correção dos testes.

# Diretrizes de Testes de Integração (Gaia-Panel)

### 1. O Alvo do Teste

1.  Várias **Model (`.model.ts`):**.
2.  Várias **View (`.view.tsx`):**.

-   **O que testar:** É testado a interação entra as unidades.
-   **Cobertura Essencial:**
    1.  Interação correta entre os models e entre as views.
    2.  Cada fluxo de exceção ou erro (ex: validação falha, permissão negada, recurso não encontrado).

### 2. A Regra de Dependências.

1.  **Ao testar o Model:**
    * **MOCK OBRIGATÓRIO:** O cliente HTTP (ex: `api`, `axios`).

2.  **Ao testar a View:**
    * Usar o **Model** da funcionalidade.
    * **Wrapper OBRIGATÓRIO:** Envolva a View em `<BrowserRouter>` para lidar com `useNavigate` ou `Link`.

### 3. Ferramentas e Estrutura de Arquivos

-   **Framework:** `Vitest` + `React Testing Library (RTL)`
-   **Localização:** Os testes ficam no diretório `tests` na raiz do projeto

### 4. Processo e Responsabilidade

1.  **Quem?** Serão designados um integrante da equipe para priorizar o teste de integração.
2.  **Quando?** Quando as outras tarefas na User Story relacionada estiverem concluída.
3.  **CI/CD Falhou?** O autor do PR deve corrigir o teste ou a implementação antes do merge.
4.  **Refatoração?** Após alteração no comportamento deve ser avisado o tester responsável para fazer a alteração nos testes.
5.  **Quebra Massiva (>10 testes)?** Ao alterar algo central:
    1.  **Pause** a implementação.
    2.  **Alerte** a equipe sobre o impacto.
    3.  **Valide** se a nova abordagem está correta antes de prosseguir com a correção dos testes.

# Diretrizes de Testes de Integração (Gaia-Collector)

### 1. O Alvo do Teste: Módulos

Testes dos módulos de processamento e recebimento de dados.

-   **O que testar:** É testado a interação dos módulos com o banco de dados e o broker MQTT.
-   **Cobertura Essencial:**
    1.  Interação correta entre módulo e dependências.
    2.  Cada fluxo de exceção ou erro (ex: validação falha, permissão negada, recurso não encontrado).

### 2. A Regra de Dependências.

-   **Mocks são OBRIGATÓRIOS** para funcionalidades das dependências.

### 3. Ferramentas e Estrutura de Arquivos

-   **Framework:** `Vitest`
-   **Localização:** Os testes ficam no diretório `tests` na raiz do projeto

### 4. Processo e Responsabilidade

1.  **Quem?** Será designado um integrante da equipe para priorizar o teste de integração.
2.  **Quando?** Quando as outras tarefas na User Story relacionada estiverem concluída.
3.  **CI/CD Falhou?** O autor do PR deve corrigir o teste ou a implementação antes do merge.
4.  **Refatoração?** Após alteração no comportamento deve ser avisado o tester responsável para fazer a alteração nos testes.
5.  **Quebra Massiva (>10 testes)?** Ao alterar algo central:
    1.  **Pause** a implementação.
    2.  **Alerte** a equipe sobre o impacto.
    3.  **Valide** se a nova abordagem está correta antes de prosseguir com a correção dos testes.