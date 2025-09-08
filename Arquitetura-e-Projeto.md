
## 🔧 Arquitetura Geral

O sistema foi dividido em dois projetos:

- **Backend (Spring Boot):**
  - Controller → Service → Repository → PostgreSQL
  - APIs RESTful com autenticação JWT
- **Frontend (React):**
  - Componentes com Axios para comunicação com a API

---

## 📦 Principais Componentes

### Backend

- `ClienteController.java`
- `ClienteService.java`
- `ClientRepository.java`
- `Client.java` (Entity)

### Frontend

- `Login.tsx`
- `Home.tsx`
- `Financeiro.tsx`
- `Header.tsx`

---

## 🧩 Princípios de Projeto Utilizados

- **Responsabilidade única (SRP)** nas camadas
- **Desacoplamento** entre frontend/backend
- **Reutilização de componentes** no React

