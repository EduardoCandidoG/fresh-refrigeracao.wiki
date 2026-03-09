## Projeto Arquitetural

O sistema foi desenvolvido utilizando uma arquitetura em camadas baseada no padrão Model-View-Controller (MVC).

A arquitetura é composta por:
* Frontend (interface do usuário)
* Backend (API REST)
* Banco de dados

Tecnologias utilizadas:
* Spring Boot
* Java
* H2 Database

Fluxo da arquitetura:
```mermaid
flowchart LR

A[Usuário] --> B[Frontend HTML CSS JavaScript]

B -->|Requisições HTTP| C[Spring Boot Backend API]

C --> D[Controller]

D --> E[Service]

E --> F[Repository]

F --> G[(H2 Database)]

G --> F
F --> E
E --> D
D --> B
```


## Projeto de Componentes

O sistema foi organizado em componentes principais:

**Model**

Contém as entidades do sistema:
* Cliente
* Servico
* Agendamento

**Repository**

Responsável pelo acesso ao banco de dados:
* ClienteRepository
* ServicoRepository
* AgendamentoRepository

**Service**

Contém a lógica de negócio do sistema:
* ClienteService
* ServicoService
* AgendamentoService

**Controller**

Responsável por expor os endpoints da API REST:
* ClienteController
* ServicoController
* AgendamentoController

```mermaid
flowchart LR

subgraph Frontend
A[HTML]
B[CSS]
C[JavaScript]
end

subgraph Backend Spring Boot
D[ClienteController]
E[ServicoController]
F[AgendamentoController]

G[ClienteService]
H[ServicoService]
I[AgendamentoService]

J[ClienteRepository]
K[ServicoRepository]
L[AgendamentoRepository]
end

subgraph Banco de Dados
M[(H2 Database)]
end

A --> D
C --> D
C --> E
C --> F

D --> G
E --> H
F --> I

G --> J
H --> K
I --> L

J --> M
K --> M
L --> M
```

### Diagrama de Classes

Principais classes do sistema:

* Cliente
* Servico
* Agendamento

Relacionamentos:

* Um cliente pode ter vários agendamentos
* Um serviço pode ser associado a vários agendamentos

```mermaid
classDiagram

class Cliente {
    Long id
    String nome
    String telefone
    String email
    String endereco

    +cadastrarCliente()
    +listarClientes()
    +editarCliente()
}

class Servico {
    Long id
    String nome
    String descricao
    Double valor

    +cadastrarServico()
    +listarServicos()
}

class Agendamento {
    Long id
    LocalDate data
    String status

    +agendarServico()
    +buscarAgendamentosPorData()
    +cancelarAgendamento()
    +concluirServico()
}

Cliente "1" --> "muitos" Agendamento
Servico "1" --> "muitos" Agendamento
```

### Diagrama de implantação
```mermaid
flowchart TD

A[Usuário]

B[Browser]

C[Servidor de Aplicação\nSpring Boot]

D[(H2 Database)]

A --> B

B -->|HTTP Request| C

C -->|JDBC Connection| D
```

### Princípios de Projeto Utilizados

O sistema foi desenvolvido seguindo princípios de programação orientada a objetos, como:

**Encapsulamento**

* Os atributos das classes são privados e acessados por métodos.
<img width="450" height="435" alt="image" src="https://github.com/user-attachments/assets/a9a5d849-b45d-444a-9189-babfce4d1cc4" />


**Separação de responsabilidades**

* Cada camada possui uma função específica:

* Controller → recebe requisições

* Service → aplica regras de negócio

* Repository → acessa banco de dados

<img width="345" height="267" alt="image" src="https://github.com/user-attachments/assets/42971fb5-9e45-4654-905b-8519637af75a" />


**Reutilização de código**

* O uso do framework Spring Boot permite reutilizar funcionalidades através de componentes como repositórios e serviços.
<img width="444" height="33" alt="image" src="https://github.com/user-attachments/assets/c3e351f5-38f5-42da-8568-fd1a6b27e257" />

Graças ao JpaRepository, o sistema já possui automaticamente métodos como:

clienteRepository.save(cliente);

clienteRepository.findAll();

clienteRepository.findById(id);

clienteRepository.deleteById(id);



