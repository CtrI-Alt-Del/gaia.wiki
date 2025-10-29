# Modelo de Dados (PostgreSQL)

Este documento detalha o esquema do banco de dados relacional (PostgreSQL) utilizado pelo Projeto Gaia. Ele armazena os dados processados e estruturados, como informações das estações, parâmetros, medições e os alertas gerados.

## Diagrama (DER)

<img width="1498" height="792" alt="image" src="https://github.com/user-attachments/assets/051f74f9-9805-480a-982b-b8d499224c59" />

---

## Descrição das Tabelas

Abaixo está o detalhamento de cada tabela e seus respectivos campos e relacionamentos.

### `Station` (Estação)
Armazena as informações de localização e status de cada estação de monitoramento física.

* `id` (bigint): Identificador único da estação (Chave Primária).
* `uuid` (text): Identificador universal único, provavelmente usado para a comunicação IoT.
* `latitude` (float): Coordenada de latitude da estação.
* `longitude` (float): Coordenada de longitude da estação.
* `address` (text): Endereço físico ou descrição da localização.
* `inactive` (boolean): Flag que indica se a estação está ativa (`false`) ou inativa (`true`).
* `created_at` (timestamp): Data de criação do registro.
* `updated_at` (timestamp): Data da última atualização do registro.
* **Relacionamentos:**
    * `Station.id` é referenciada por `Parameter.id_station` (Uma Estação pode ter múltiplos Parâmetros).

### `Parameter_Type` (Tipo de Parâmetro)
Tabela de consulta (lookup table) que define os tipos de dados que podem ser medidos (ex: "Temperatura", "Umidade do Ar", "Velocidade do Vento").

* `id` (bigint): Identificador único do tipo de parâmetro (Chave Primária).
* `name` (varchar): Nome do tipo de parâmetro (ex: "Temperatura").
* `json` (json): Campo para armazenar metadados ou configurações extras em formato JSON.
* `offset` (float): Valor de offset para calibração ou ajuste da medição.
* **Relacionamentos:**
    * `Parameter_Type.id` é referenciada por `Parameter.id_type_parameter` (Um Tipo de Parâmetro pode ser usado em múltiplos Parâmetros).

### `Parameter` (Parâmetro)
Representa um sensor ou uma medição específica dentro de uma estação (ex: O sensor de "Temperatura" da "Estação A").

* `id` (bigint): Identificador único do parâmetro (Chave Primária).
* `id_station` (bigint): Chave estrangeira que referencia `Station.id`.
* `id_type_parameter` (bigint): Chave estrangeira que referencia `Parameter_Type.id`.
* `created_at` (timestamp): Data de criação do registro.
* `updated_at` (timestamp): Data da última atualização do registro.
* **Relacionamentos:**
    * `Parameter.id` é referenciada por `Measure.id_parameter` (Um Parâmetro pode ter múltiplas Medições).
    * `Parameter.id` é referenciada por `Alarm.id_parameter` (Um Parâmetro pode ter múltiplas regras de Alarme).

### `Measure` (Medição)
Armazena cada dado bruto (processado) recebido de um parâmetro/sensor. Esta é a tabela principal de "fatos" do sistema.

* `id` (bigint): Identificador único da medição (Chave Primária).
* `id_parameter` (bigint): Chave estrangeira que referencia `Parameter.id`.
* `unit` (varchar): Unidade de medida (ex: "°C", "%", "mm").
* `value` (float): O valor numérico da medição.
* `created_at` (timestamp): Data de criação (quando a medição foi registrada).
* `updated_at` (timestamp): Data da última atualização.
* **Relacionamentos:**
    * `Measure.id` é referenciada por `Alert.id_measure` (Uma Medição específica pode gerar um Alerta).

### `Alarm` (Alarme / Regra)
Define as regras e os limites que disparam um alerta (ex: "Temperatura > 30.0").

* `id` (bigint): Identificador único da regra de alarme (Chave Primária).
* `id_parameter` (bigint): Chave estrangeira que referencia `Parameter.id` (indica qual parâmetro esta regra monitora).
* `operation` (enum): A operação de comparação (ex: '>', '<', '=', '!=').
* `value` (float): O valor limite para a operação.
* `created_at` (timestamp): Data de criação da regra.
* `updated_at` (timestamp): Data da última atualização da regra.
* **Relacionamentos:**
    * `Alarm.id` é referenciada por `Alert.id_alarm_type` (Uma Regra de Alarme pode gerar múltiplos Alertas).

### `Alert` (Alerta / Evento)
Registra um evento que ocorreu quando uma `Measure` violou uma regra de `Alarm`.

* `id` (bigint): Identificador único do alerta gerado (Chave Primária).
* `id_alarm_type` (bigint): Chave estrangeira que referencia `Alarm.id` (indica qual regra foi violada).
* `id_measure` (bigint): Chave estrangeira que referencia `Measure.id` (indica qual medição disparou o alerta).
* `date_alarm` (timestamp): A data e hora exata em que o alerta ocorreu.
* `severeity` (enum): Nível de severidade do alerta (ex: 'low', 'medium', 'high').
* `created_at` (timestamp): Data de criação do registro.
* `updated_at` (timestamp): Data da última atualização.

### `Users` (Usuários)
Armazena as contas de usuários que podem acessar a plataforma web.

* `id` (bigint): Identificador único do usuário (Chave Primária).
* `name` (varchar): Nome do usuário.
* `email` (varchar): Endereço de e-mail (usado para login).
* `password` (text): A senha do usuário (armazenada como hash).
* `inactive` (boolean): Flag que indica se o usuário está ativo (`false`) ou inativo (`true`).
* `created_at` (timestamp): Data de criação da conta.
* `updated_at` (timestamp): Data da última atualização da conta.