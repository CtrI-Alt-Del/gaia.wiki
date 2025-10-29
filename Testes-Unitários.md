# Diretrizes Testes Unitários (Gaia-Server)

### 1. O Alvo do Teste: O Caso de Uso

A unidade fundamental de teste é a classe do **Caso de Uso** (ex: `CreateUserUseCase`).

-   **O que testar:** Testamos os **cenários** (fluxos) dentro do caso de uso, não apenas o arquivo.
-   **Cobertura Essencial:**
    1.  O "caminho feliz" (sucesso da operação).
    2.  Cada fluxo de exceção ou erro (ex: validação falha, permissão negada, recurso não encontrado).

### 2. A Regra de Ouro: Isolamento Absoluto

Testes unitários validam **apenas** a lógica interna do caso de uso.

-   **Mocks são OBRIGATÓRIOS** para **TODAS** as dependências externas.
-   Isso inclui:
    -   Repositórios (Banco de Dados)
    -   Serviços de terceiros (APIs, gateways de pagamento)
    -   **Crucial: Outros Casos de Uso**

### 3. Ferramentas e Estrutura de Arquivos

-   **Framework:** `Vitest`
-   **Localização:** Os testes ficam em um subdiretório `tests` dentro da pasta do caso de uso.

```***/
└── use-cases/
    ├── tests/
    │   ├── create-user.spec.ts  <-- SEU TESTE
    │   └── list-users.spec.ts   <-- SEU TESTE
    ├── create-user.use-case.ts
    └── list-users.use-case.ts
```
### 4. Processo e Responsabilidade

1.  **Quem?** O desenvolvedor que implementa a feature é responsável por criar os testes.
2.  **Quando?** Os testes devem ser submetidos no **mesmo Pull Request** da funcionalidade.
3.  **CI/CD Falhou?** O autor do PR deve corrigir o teste ou a implementação antes do merge.
4.  **Refatoração?** O desenvolvedor que altera o comportamento é responsável por atualizar os testes correspondentes.
5.  **Quebra Massiva (>10 testes)?** Ao alterar algo central:
    1.  **Pause** a implementação.
    2.  **Alerte** a equipe sobre o impacto.
    3.  **Valide** se a nova abordagem está correta antes de prosseguir com a correção dos testes.

### 5. Exemplo Prático

```typescript
describe('ActivateParameterUseCase', () => {
  let repository: MockProxy<ParametersRepository>
  let useCase: ActivateParameterUseCase

  beforeEach(() => {
    // 1. MOCK: Substitui o repositório
    repository = mock<ParametersRepository>()
    // 2. INJECT: Cria o caso de uso com o mock
    useCase = new ActivateParameterUseCase(repository)
  })

  // Teste de cenário de erro: Não encontrado
  it('should throw an error if the parameter is not found', async () => {
    const parameter = ParameterFaker.fake({ isActive: false })
    // Configura o mock para retornar nulo
    repository.findById.mockResolvedValue(null)

  	await expect(useCase)

```

# Diretrizes de Testes Unitários (Gaia-Panel)

### 1. Alvos do Teste

1.  **Model (`.model.ts`):** Testa a lógica de acesso e formatação de dados.
2.  **View (`.view.tsx`):** Testa a interação do utilizador e a renderização (View + ViewModel).

### 2. Regras de Isolamento (Mocks)

1.  **Ao testar o Model:**
    * **MOCK OBRIGATÓRIO:** O cliente HTTP (ex: `api`, `axios`).

2.  **Ao testar a View:**
    * **MOCK OBRIGATÓRIO:** O **Model** da funcionalidade (ex: `login.model.ts`).
    * **Wrapper OBRIGATÓRIO:** Envolva a View em `<BrowserRouter>` para lidar com `useNavigate` ou `Link`.

### 3. Estrutura

* **Ferramentas:** `Vitest` + `React Testing Library (RTL)`
* **Localização:** `/pasta-do-view-model/tests/`
    * `nome-da-feature.model.spec.ts`
    * `nome-da-feature.view.spec.ts`
### 4. Responsabilidades

* **Autor da Feature:** Cria os testes unitários.
* **Pull Request:** A funcionalidade e os testes devem estar no mesmo PR.
* **CI/CD Falhou:** O autor do PR é responsável por corrigir a *build*.
* **Refatoração:** Quem altera o comportamento, atualiza os testes correspondentes.
* **Quebra Massiva (>10 testes):** Pause. Alerte a equipa. Valide a nova abordagem antes de corrigir os testes.
### 5. Exemplo Teste de Model

*Mockar o `axios` (`api`), testar a chamada.*

```typescript
import { api } from '@/services/api' 
import { loginModel } from '../login.model'
import { vi } from 'vitest'

// 1. MOCK do cliente HTTP
vi.mock('@/services/api')

describe('LoginModel', () => {
  const mockedApi = vi.mocked(api)

  beforeEach(() => { vi.clearAllMocks() })

  it('should call api.post with correct data', async () => {
    // 2. Setup (Opcional)
    mockedApi.post.mockResolvedValue({ data: { token: 'fake-token' } })

    // 3. Act
    await loginModel.login('user@test.com', '123')

    // 4. Assert
    expect(mockedApi.post).toHaveBeenCalledWith('/login', { 
      email: 'user@test.com', 
      password: '123' 
    })
  })
})
```
### 6. Exemplo Teste de View

```typescript
import { render, screen, fireEvent, waitFor } from '@testing-library/react'
import { LoginView } from '../login.view'
import { loginModel } from '../login.model' // O Model
import { vi } from 'vitest'
import { BrowserRouter } from 'react-router-dom' 

// 1. MOCK do Model
vi.mock('../login.model') 

describe('LoginView', () => {
  const mockedModel = vi.mocked(loginModel)

  beforeEach(() => { vi.clearAllMocks() })

  // 2. Wrapper Helper
  const renderView = () => {
    render(
      <BrowserRouter>
        <LoginView />
      </BrowserRouter>
    )
  }

  it('should display an error message on failed login', async () => {
    // 3. Setup do Mock
    const errorMessage = 'Credenciais inválidas'
    mockedModel.login.mockRejectedValue(new Error(errorMessage))

    renderView()

    // 4. Act (Simular utilizador)
    fireEvent.change(screen.getByLabelText(/email/i), { target: { value: 'user' } })
    fireEvent.change(screen.getByLabelText(/senha/i), { target: { value: 'wrong' } })
    fireEvent.click(screen.getByRole('button', { name: /entrar/i }))

    // 5. Assert (Verificar UI)
    await waitFor(() => {
      expect(screen.getByText(errorMessage)).toBeInTheDocument()
    })
    
    expect(mockedModel.login).toHaveBeenCalledWith('user', 'wrong')
  })
})
```