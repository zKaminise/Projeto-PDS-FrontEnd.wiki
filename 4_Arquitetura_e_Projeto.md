Esta seção descreve a arquitetura do sistema, os principais componentes (com diagramas), princípios de projeto utilizados (com trechos **reais** de código) e como coletar métricas de qualidade do código.  
> **Obs.:** Todos os diagramas abaixo usam **Mermaid**

---

## 🗺️ 4.1 Diagrama de Arquitetura

> Fluxo alto nível entre usuário, frontend, API e banco, incluindo segurança e qualidade.

```mermaid
flowchart LR
  user["User / Browser"]
  fe["Frontend: React + Vite + TS"]
  api["API REST: Spring Boot"]
  sec["Security: JWT + Filters"]
  svc["Services"]
  repo["Repositories: Spring Data JPA"]
  db[("PostgreSQL")]
  act["Metrics: Spring Actuator"]
  qa["Quality: JaCoCo / Sonar"]

  user --> fe --> api
  api --> sec --> svc --> repo --> db
  api --> act
  qa -.-> api
```

**Descrição:** O **React** consome a **API REST** do **Spring Boot**. A API aplica camadas **Controller → Service → Repository** e persiste no **PostgreSQL**. **JWT** protege rotas privadas. **Actuator** expõe métricas operacionais. **JaCoCo/Sonar** apoiam análise de qualidade e manutenibilidade.

---

## 🧩 4.2 UML de Componentes (Back-End)

> Visão simplificada dos principais componentes de back-end e suas dependências.

```mermaid
classDiagram
  class AuthController
  class ClientController
  class ClientService
  class ClientRepository
  class FinanceiroRepository
  class Client

  AuthController --> ClientService
  ClientController --> ClientService
  ClientService --> ClientRepository
  ClientService --> FinanceiroRepository
  ClientRepository --> Client
  FinanceiroRepository --> Client
```

- **Controllers**: expõem endpoints REST (`AuthController`, `ClienteController`).
- **Services**: concentram regras de negócio (`ClientService`).
- **Repositories**: acesso a dados com Spring Data JPA (`ClientRepository`, `FinanceiroRepository`).
- **Entities/Modelos**: representam dados persistidos (`Client`, demais entidades correlatas).
- **Security**: autenticação/autorização via **JWT** + filtros.

---

## 🗃️ 4.3 Modelo de Domínio (Entidades) – visão ER simples

> Diagrama lógico das entidades principais relacionadas a cliente e financeiro.  
> *(Ajuste atributos conforme o schema real, se necessário.)*

```mermaid
classDiagram
  class Client {
    Long id
    String nome
    LocalDate dataNascimento
    GeneroEnum generoEnum
    String endereco
    EstadosEnum estadosEnum
    String cpf
    String email
    String telefone
    String religiao
    String medicamentos
    String tratamento
    String queixaPrincipal
    EscolaridadeEnum escolaridadeEnum
    LocalDate dataInicioTratamento
    LocalDate dataFimTratamento
  }

  class Financeiro {
    Long id
    Client client
    BigDecimal valorPago
    LocalDate diaDoPagamento
    String referencia
    MetodoPagamentoEnum metodoPagamentoEnum
    String endereco
  }

  Client o--* Financeiro : clientId
```

**Notas:** `Financeiro` referencia `Client` via `clientId`.

---

## 🔄 4.4 Fluxo (Sequência) – excluir cliente por CPF

> Exemplo de sequência desde o Controller até o banco para a exclusão por CPF com limpeza do financeiro.

```mermaid
sequenceDiagram
  participant UI as Frontend
  participant API as SpringBootAPI
  participant CTR as ClienteController
  participant SRV as ClientService
  participant CREPO as ClientRepository
  participant FREPO as FinanceiroRepository
  participant DB as PostgreSQL

  UI->>API: DELETE /clientes/cpf/{cpf}
  API->>CTR: route
  CTR->>SRV: deleteClientByCpf(cpf)
  SRV->>CREPO: findByCpf(cpf)
  CREPO-->>SRV: Optional<Client>
  alt found
    SRV->>FREPO: deleteByClientId(client.id)
    FREPO->>DB: delete financeiro
    SRV->>CREPO: delete(client)
    CREPO->>DB: delete cliente
    CTR-->>UI: 204 No Content
  else not found
    SRV-->>CTR: throw ClientNotFoundException
    CTR-->>UI: 404 Not Found
  end
```

---

## 💡 4.5 Princípios e Propriedades de Projeto (com código real)

A seguir, trechos e observações sobre princípios aplicados.

### ✅ SRP (Responsabilidade Única), SoC (Separation of Concerns) e Transações

> **Trecho real do projeto (`ClientService`)** – demonstra validação de CPF único, exclusão em cascata (financeiro → cliente) e uso correto de transações.

```java
package com.example.ManagerProjectPDS.Service;

import com.example.ManagerProjectPDS.Entitys.Client;
import com.example.ManagerProjectPDS.Exceptions.ClientNotFoundException;
import com.example.ManagerProjectPDS.Repositorys.ClientRepository;
import com.example.ManagerProjectPDS.Repositorys.FinanceiroRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.Optional;

@Service
public class ClientService {

    @Autowired
    private ClientRepository clientRepository;

    @Autowired
    private FinanceiroRepository financeiroRepository;

    @Transactional
    public Client novoCliente (Client client) {
        if (clientRepository.existsByCpf(client.getCpf())) {
            throw new IllegalArgumentException("CPF já cadastrado");
        }
        return clientRepository.save(client);
    }

    public Optional<Client> buscarClientePorCpf(String cpf) {
        return clientRepository.findByCpf(cpf);
    }

    @Transactional
    public void deleteClientByCpf(String cpf) throws ClientNotFoundException {
        Client client = clientRepository.findByCpf(cpf)
                .orElseThrow(() -> new ClientNotFoundException("Cliente não encontrado com o CPF fornecido: " + cpf));

        financeiroRepository.deleteByClientId(client.getId());

        clientRepository.delete(client);
    }
}
```

**Boas práticas demonstradas:**
- **SRP/SoC**: regra de negócio fica no *Service*; *Controller* apenas orquestra HTTP.
- **Consistência**: `@Transactional` assegura exclusões atômicas.
- **Validação de invariante**: `existsByCpf` evita duplicidade de CPF.
- **Erros significativos**: `ClientNotFoundException` comunica claramente a causa.
- **Uso de `Optional`**: tratamento explícito do “não encontrado”.

### ✅ Camadas finas e contratos claros (exemplo de Controller)

*(Exemplo ilustrativo — ajuste aos seus pacotes/nomes, se necessário.)*
```java
@RestController
@RequestMapping("/clients")
@Tag(name = "Clientes", description = "Informações dos Clientes")
public class ClientController {

    @Autowired
    private ClientRepository clientRepository;

    @Autowired
    private ClientService clientService;

    @DeleteMapping("/{cpf}")
    @Operation(summary = "Deletar Clientes filtrados por CPF", description = "Essa função é responsável por excluir clientes com base no CPF")
    @ApiResponses({
            @ApiResponse(responseCode = "200", description = "Cliente deletado com sucesso!"),
            @ApiResponse(responseCode = "404", description = "Cliente não encontrado com o CPF fornecido!")
    })
    public ResponseEntity<String> deleteClient(@PathVariable String cpf) {
        try {
            clientService.deleteClientByCpf(cpf);
            return ResponseEntity.status(HttpStatus.OK).body("Cliente deletado com sucesso!");
        } catch (ClientNotFoundException e) {
            return ResponseEntity.status(HttpStatus.NOT_FOUND).body(e.getMessage());
        } catch (Exception e) {
            return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body("Erro interno ao tentar deletar o cliente: " + e.getMessage());
        }
    }
```

---

## 🧪 4.6 Testes e Qualidade (Opcional)

- **Testes manuais**: Postman/Swagger para endpoints principais.
- **Itens sensíveis**: autenticação/login, exclusão em cascata, validação de CPF.

---

## 🚀 4.7 Observações de Implantação (DevOps – Opcional)

- Execução local: **frontend (5173)** ↔ **backend (8080)**.
- CORS habilitado para `http://localhost:5173`.
- Produção: **Implementação Futura**
- CI/CD: **Implementação Futura**

---

**Conclusão:** A arquitetura em camadas, aliada à autenticação **JWT** e à separação entre frontend e backend, proporciona **baixo acoplamento**, **boa coesão** e **facilidade de manutenção**. Os diagramas em **Mermaid** permitem compreender a solução sem ferramentas externas, cumprindo as exigências de análise e projeto do trabalho.
