---
name: clean-architecture-rust
description: Guia de implementação de Clean Architecture, Repository Pattern e Service Layer em Rust com SQLite.
---

# Clean Architecture em Rust - Guia de Padrões

Esta skill define os padrões arquiteturais para a estruturação do código em Rust do projeto **Meu Dojo**, seguindo os princípios de Clean Architecture e separação de conceitos.

```mermaid
graph TD
    Domain[Camada de Domínio: Entidades e Modelos]
    Repositories[Camada de Repositórios: Persistência SQLite]
    Services[Camada de Serviços: Casos de Uso]
    Commands[Tauri Commands: Controladores IPC]

    Commands --> Services
    Services --> Repositories
    Repositories --> Domain
```

## 1. Camada de Domínio (`Domain`)
Contém as regras de negócio puras e as estruturas de dados fundamentais (Entidades). Não deve ter dependências de frameworks, drivers de banco ou de Tauri.

```rust
// src-tauri/src/domain/student.rs
pub struct Student {
    pub id: Option<i64>,
    pub name: String,
    pub cpf: String,
    pub email: String,
    pub status: StudentStatus,
}

pub enum StudentStatus {
    Active,
    Inactive,
    Suspended,
}
```

## 2. Camada de Repositórios (`Repositories`)
Define e implementa o acesso ao banco de dados SQLite. 
- Usamos **Traits** para desacoplar a interface da implementação física da infraestrutura de banco de dados.

```rust
// src-tauri/src/repositories/student_repo.rs
use async_trait::async_trait;
use crate::domain::student::Student;

#[async_trait]
pub trait StudentRepository: Send + Sync {
    async fn find_by_id(&self, id: i64) -> Result<Option<Student>, crate::errors::AppError>;
    async fn save(&self, student: &mut Student) -> Result<(), crate::errors::AppError>;
}
```

## 3. Camada de Serviços / Casos de Uso (`Services`)
Contém a orquestração do negócio. Esta camada consome os Repositórios via polimorfismo (usando traits) e expõe as regras de negócio para os Tauri Commands.

```rust
// src-tauri/src/services/student_service.rs
use std::sync::Arc;
use crate::repositories::student_repo::StudentRepository;
use crate::domain::student::Student;

pub struct StudentService {
    repo: Arc<dyn StudentRepository>,
}

impl StudentService {
    pub fn new(repo: Arc<dyn StudentRepository>) -> Self {
        Self { repo }
    }

    pub async fn register_student(&self, mut student: Student) -> Result<Student, String> {
        // Regra de negócio: verificar se CPF já está cadastrado
        // ...
        self.repo.save(&mut student).await.map_err(|e| e.to_string())?;
        Ok(student)
    }
}
```

## 4. Inversão de Controle e Injeção de Dependências
Para manter a Clean Architecture testável:
- Defina todas as conexões do SQLite e instancie as implementações dos Repositórios no bootstrap inicial do aplicativo.
- Empacote os serviços em estruturas de estado gerenciado (`Arc` ou `State` do Tauri) e injete-os nas funções de entrada (Tauri Commands).
- Evite criar instâncias de banco de dados ou arquivos diretamente dentro de structs de negócio.
