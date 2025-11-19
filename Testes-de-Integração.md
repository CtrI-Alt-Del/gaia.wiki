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

5. Exemplo Prático

```typescript
describe("CreateStationAfterCreateParameter", () => {
    let stationsRepository: MockProxy<StationsRepository>
    let parametersRepository: MockProxy<ParametersRepository>
    let createStationUseCase: CreateStationUseCase
    let createParameterUseCase: CreateParameterUseCase

    beforeEach(() => {
        stationsRepository = mock<StationsRepository>()
        parametersRepository = mock<ParametersRepository>()
        createStationUseCase = new CreateStationUseCase(stationsRepository, parametersRepository)
        createParameterUseCase = new CreateParameterUseCase(parametersRepository)
    })

    it("It should create a station with a newly created parameter", async() => {
        const mockStation = {dto: {id: 'station-test-123'}} as Station
        const mockParameter = {dto: {id: 'parameter-test-321'}} as Parameter

        const createParameterRequest = {
            name: "wind-speed",
            code: "123456789",
            unitOfMeasure: "m/s",
            factor: 0.01,
            offset: 2,
        }

        const createStationRequest = {
            name: 'Station Test',
            uid: 'STATION-001-002',
            address: '123 Test St',
            latitude: -23.1791,
            longitude: -45.8872,
        }

        vi.mocked(Parameter.create).mockResolvedValue(mockParameter)
        parametersRepository.add.mockResolvedValue()

        const resultCreateParameter = await createParameterUseCase.execute(createParameterRequest)
        const createdParameterId = [resultCreateParameter.id as string] 

        vi.mocked(Station.create).mockResolvedValue(mockStation)
        stationsRepository.add.mockResolvedValue()

        const resultCreateStation = await createStationUseCase.execute({
            stationDto: createStationRequest,
            parameterIds: createdParameterId,
        })

        expect(parametersRepository.findManyByIds).toHaveBeenCalledWith(
            [Id.create(resultCreateParameter.id)],
        )
        expect(Parameter.create).toHaveBeenCalledWith({
            name: resultCreateParameter.name,
            code: resultCreateParameter.code,
            unitOfMeasure: resultCreateParameter.unitOfMeasure,
            factor: resultCreateParameter.factor,
            offset: resultCreateParameter.offset,
        })
        expect(Station.create).toHaveBeenCalledWith({
            name: createStationRequest.name,
            uid: createStationRequest.uid,
            address: createStationRequest.address,
            latitude: createStationRequest.latitude,
            longitude: createStationRequest.longitude,
            quantityOfParameters: 1,
            lastReadAt: null,
        })
        expect(stationsRepository.add).toHaveBeenCalledWith(mockStation, [Id.create(resultCreateParameter.id)])
        expect(parametersRepository.add).toHaveBeenCalledWith(mockParameter)
        expect(resultCreateStation).toEqual(mockStation.dto)
        expect(resultCreateParameter).toEqual(mockParameter.dto)
    })
})

```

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