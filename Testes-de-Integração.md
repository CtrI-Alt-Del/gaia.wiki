# Diretrizes de Testes de Integração (Gaia-Server)

## Testes de Dependências

### 1. O Alvo do Teste: Várias Caso de Usos

Testes de vários casos de usos.

-   **O que testar:** É testado as interações entre vários casos de usos.
-   **Cobertura Essencial:**
    1.  Interação correta entre os vários casos de usos.
    2.  Cada fluxo de exceção ou erro (ex: validação falha, permissão negada, recurso não encontrado).

### 2. A Regra de Dependências.

-   **Mocks são OBRIGATÓRIOS** para dados no banco de dados.

### 3. Ferramentas e Estrutura de Arquivos

-   **Framework:** `Vitest`
-   **Localização:** Os testes ficam no diretório `tests` na raiz do projeto

### 4. Processo e Responsabilidade

1.  **Quem?** Serão designados dois integrantes da equipe baseado em disponibilidade e conhecimento para criar os testes.
2.  **Quando?** Os testes devem ser submetidos a partir da segunda metade da sprint.
3.  **CI/CD Falhou?** O autor do PR deve corrigir o teste ou a implementação antes do merge.
4.  **Refatoração?** O desenvolvedor que altera o comportamento é responsável por atualizar os testes correspondentes.
5.  **Quebra Massiva (>10 testes)?** Ao alterar algo central:
    1.  **Pause** a implementação.
    2.  **Alerte** a equipe sobre o impacto.
    3.  **Valide** se a nova abordagem está correta antes de prosseguir com a correção dos testes.

# Diretrizes de Testes de Integração (Gaia-Panel)

### 1. O Alvo do Teste

1.  Várias **Model (`.model.ts`):**.
2.  Várias **View (`.view.tsx`):**.

### 2. A Regra de Dependências.

1.  **Ao testar o Model:**
    * Usar Cliente HTTP.

2.  **Ao testar a View:**
    * Usar o **Model** da funcionalidade.
    * **Wrapper OBRIGATÓRIO:** Envolva a View em `<BrowserRouter>` para lidar com `useNavigate` ou `Link`.

### 3. Ferramentas e Estrutura de Arquivos

-   **Framework:** `Vitest` + `React Testing Library (RTL)`
-   **Localização:** Os testes ficam no diretório `tests` na raiz do projeto

### 4. Processo e Responsabilidade

1.  **Quem?** Serão designados dois integrantes da equipe baseado em disponibilidade e conhecimento para criar os testes.
2.  **Quando?** Os testes devem ser submetidos a partir da segunda metade da sprint.
3.  **CI/CD Falhou?** O autor do PR deve corrigir o teste ou a implementação antes do merge.
4.  **Refatoração?** O desenvolvedor que altera o comportamento é responsável por atualizar os testes correspondentes.
5.  **Quebra Massiva (>10 testes)?** Ao alterar algo central:
    1.  **Pause** a implementação.
    2.  **Alerte** a equipe sobre o impacto.
    3.  **Valide** se a nova abordagem está correta antes de prosseguir com a correção dos testes.