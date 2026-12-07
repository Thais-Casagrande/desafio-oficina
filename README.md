# Desafio Oficina — Esquema Conceitual de Banco de Dados

Desafio de projeto do bootcamp **Database Experience** (DIO): criação de um esquema conceitual de banco de dados para o controle e gerenciamento de execução de ordens de serviço em uma oficina mecânica.

## Narrativa do cenário

- Sistema de controle e gerenciamento de execução de ordens de serviço em uma oficina mecânica.
- Clientes levam veículos à oficina mecânica para serem consertados ou para passarem por revisões periódicas.
- Cada veículo é designado a uma equipe de mecânicos que identifica os serviços a serem executados e preenche uma OS com data de entrega.
- A partir da OS, calcula-se o valor de cada serviço, consultando-se uma tabela de referência de mão-de-obra.
- O valor de cada peça também irá compor a OS. O cliente autoriza a execução dos serviços.
- A mesma equipe avalia e executa os serviços.
- Os mecânicos possuem código, nome, endereço e especialidade.
- Cada OS possui: nº, data de emissão, um valor, status e uma data para conclusão dos trabalhos.

## Diagrama Entidade-Relacionamento (modelo conceitual)

```mermaid
erDiagram
    CLIENTE ||--o{ VEICULO : possui
    VEICULO ||--o{ OS : possui
    EQUIPE ||--o{ OS : executa
    MECANICO }o--o{ EQUIPE : compoe
    OS ||--o{ OS_SERVICO : inclui
    SERVICO ||--o{ OS_SERVICO : compoe
    OS ||--o{ OS_PECA : utiliza
    PECA ||--o{ OS_PECA : compoe
    SERVICO }o--|| TABELA_MAO_DE_OBRA : precificado_por
    CLIENTE {
        int idCliente PK
        string nome
        string endereco
        string contato
    }
    VEICULO {
        int idVeiculo PK
        int idCliente FK
        string placa UK
        string marca
        string modelo
        int ano
    }
    MECANICO {
        int idMecanico PK
        string nome
        string endereco
        string especialidade
    }
    EQUIPE {
        int idEquipe PK
        string nome
    }
    OS {
        int numero PK
        int idVeiculo FK
        int idEquipe FK
        date dataEmissao
        date dataConclusao
        string status
        float valorTotal
        string autorizadoCliente
    }
    SERVICO {
        int idServico PK
        string descricao
        float valor
    }
    PECA {
        int idPeca PK
        string descricao
        float valor
    }
    TABELA_MAO_DE_OBRA {
        int idTabela PK
        string descricao
        float valorHora
    }
    OS_SERVICO {
        int numeroOS FK
        int idServico FK
        float valor
    }
    OS_PECA {
        int numeroOS FK
        int idPeca FK
        int quantidade
        float valor
    }
```

## Entidades e relacionamentos

| Entidade | Atributos | Descrição |
| --- | --- | --- |
| Cliente | idCliente, nome, endereço, contato | Cliente que leva o veículo à oficina. |
| Veículo | idVeiculo, idCliente, placa, marca, modelo, ano | Veículo a ser consertado ou revisado. |
| Mecânico | idMecanico (código), nome, endereço, especialidade | Mecânico da oficina. |
| Equipe | idEquipe, nome | Equipe de mecânicos designada para um veículo. |
| OS (Ordem de Serviço) | número, idVeiculo, idEquipe, data de emissão, data de conclusão, status, valor total, autorização do cliente | Ordem de serviço preenchida pela equipe. |
| Serviço | idServico, descrição, valor | Serviço executado (valor calculado pela tabela de referência de mão-de-obra). |
| Peça | idPeca, descrição, valor | Peça utilizada em uma OS. |
| Tabela de Referência de Mão-de-Obra | idTabela, descrição, valor/hora | Tabela consultada para calcular o valor de cada serviço. |

Relacionamentos e cardinalidades:

- Cliente (1) — possui — (N) Veículo
- Veículo (1) — possui — (N) OS
- Equipe (1) — executa — (N) OS (a mesma equipe avalia e executa os serviços)
- Mecânico (N) — compõe — (N) Equipe
- OS (N) — inclui — (N) Serviço (entidade associativa OS_Serviço, com o valor do serviço)
- OS (N) — utiliza — (N) Peça (entidade associativa OS_Peça, com quantidade e valor)
- Serviço (N) — precificado por — (1) Tabela de Referência de Mão-de-Obra

## Decisões de modelagem (pontos não definidos na narrativa)

- **Equipe**: modelada como entidade própria, pois um veículo é designado a uma equipe e a mesma equipe avalia e executa os serviços. Um mecânico pode fazer parte de mais de uma equipe.
- **Tabela de Referência de Mão-de-Obra**: modelada como entidade própria; o valor de cada serviço é calculado a partir dela.
- **Autorização do cliente**: registrada como atributo da OS (autorizadoCliente: sim/não), pois o cliente autoriza a execução dos serviços antes da execução.
- **Valor total da OS**: somatório dos valores dos serviços (mão-de-obra) e das peças utilizadas.
- **Status da OS**: por exemplo: aberta, em execução, aguardando peças, aguardando autorização, concluída, cancelada. A data de conclusão é a data prevista para conclusão dos trabalhos.

## Ferramentas

- Modelo conceitual construído a partir das aulas do bootcamp (MySQL Workbench) e documentado neste README com diagrama Mermaid.
