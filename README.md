# Trabalhos de Modelação de Dados em Engenharia

Repositório com os trabalhos práticos da unidade curricular de **Modelação de Dados em Engenharia (MDE)**, dedicada ao projeto e à utilização de bases de dados relacionais com **MySQL**.

## Objetivos da unidade curricular

- Modelar um sistema real através de um modelo entidade-relação e traduzi-lo para um esquema relacional.
- Criar e manter bases de dados em MySQL (tabelas, chaves, restrições de integridade).
- Escrever consultas SQL, desde seleções simples até junções e funções de agregação.
- Implementar lógica no servidor com procedimentos (`PROCEDURE`) e funções (`FUNCTION`).
- Integrar uma aplicação externa com a base de dados, neste caso em Java via JDBC, e receber dados de dispositivos através de MQTT.

## Estrutura do repositório

```
.
├── sqlScripts/
│   ├── Examples/              Exercícios das primeiras aulas
│   │   ├── class 0/           Primeiro contacto com MySQL (criar tabela, insert, select, update)
│   │   └── class 1/           Exercício da 1.ª aula (restrições com CHECK) e script da aula
│   ├── Reverse Engeneering/   Modelos do MySQL Workbench (.mwb) e versão do script do trabalho
│   ├── ScriptFinalTrab1.sql   Script do trabalho final
│   └── ScriptFinalTrab1P.sql  Script do trabalho final com procedimentos e funções
└── JavaDataGen/               Aplicação Java para gerar dados e interrogar a base de dados
    ├── Main.java
    ├── RandomDataGen.java
    ├── MySQL_Integration.java
    ├── MQTTLibrary.java
    └── Data/                  Ficheiros de texto usados na geração de dados aleatórios
```

## O que foi feito

### Trabalho prático: base de dados de edifícios inteligentes

O trabalho final modela uma empresa que instala e gere sistemas de automação em edifícios (base de dados `smart_buildingsdb`). O modelo inclui clientes, instalações, dispositivos de entrada e de saída, contratos, descrição dos serviços e faturas. O modelo foi desenhado no MySQL Workbench e os ficheiros `.mwb` estão em `sqlScripts/Reverse Engeneering/`.

Os requisitos funcionais foram implementados como procedimentos e funções em `ScriptFinalTrab1P.sql`:

| Requisito | Descrição | Implementação |
|-----------|-----------|---------------|
| RF4 | Clientes cujas instalações são de uma dada tipologia | `clients_by_installation_type` |
| RF5 | Clientes que contrataram um dado pacote de serviço | `clients_by_package_type` |
| RF6 | Dispositivos de uma instalação num intervalo de tempo | `installation_devices` |
| RF7 | Valor médio de faturação de um cliente num intervalo de tempo | `client_invoice_average` |
| RF8 | Instalações com automações num intervalo de tempo | `installations_with_automations` |
| RF10 | Requisito proposto: clientes por estado da fatura | `total_clients_InvoiceState` |
| RF11 | Requisito proposto com agregação: total faturado por cliente | `total_Invoice_value_all_clients` |
| RF12 | Requisito proposto com função: número de instalações de um cliente | `get_num_client_installations` |

### Aplicação Java (`JavaDataGen`)

- `RandomDataGen` gera dados aleatórios (nomes, moradas, emails, NIF, datas e tipos de serviço) a partir dos ficheiros de `Data/`.
- `Main` liga-se à base de dados, povoa as tabelas com clientes, instalações, dispositivos e contratos, e chama os procedimentos do MySQL através de JDBC.
- `MySQL_Integration` agrupa as operações de ligação, consulta e atualização.
- `MQTTLibrary` contém um subscritor e um emissor MQTT (Eclipse Paho) para receber mensagens de dispositivos reais.

### Exercícios das aulas

Em `sqlScripts/Examples/` estão os exercícios introdutórios, como a criação de tabelas, inserção e atualização de registos e restrições de integridade com `CHECK`.

## Como executar

1. Criar a base de dados `smart_buildingsdb` no MySQL, a partir do modelo em `sqlScripts/Reverse Engeneering/` (exportar o SQL com o MySQL Workbench).
2. Executar `sqlScripts/ScriptFinalTrab1P.sql` para criar os procedimentos e funções. A secção que os cria está comentada e deve ser descomentada na primeira execução.
3. Abrir `JavaDataGen` num IDE Java (por exemplo IntelliJ IDEA) com as bibliotecas **MySQL Connector/J** e **Eclipse Paho MQTT**.
4. Ajustar em `Main.java` o URL, o utilizador e a palavra-passe da ligação, e os caminhos dos ficheiros de `Data/`, que estão definidos para um caminho local do Windows.
5. Executar `Main`. Para gerar dados, descomentar a chamada a `CreateData`.

## Notas

Este repositório é um fork de [Julecas/MDE_2-Sem_3-ano](https://github.com/Julecas/MDE_2-Sem_3-ano).
