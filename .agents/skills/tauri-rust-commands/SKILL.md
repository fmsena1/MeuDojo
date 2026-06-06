---
name: tauri-rust-commands
description: Boas práticas para criação de comandos Tauri v2 robustos em Rust, passagem de estado e IPC tipado.
---

# Tauri Rust Commands - Best Practices

Esta skill define as diretrizes para a criação de Tauri Commands (IPC) eficientes e seguros no backend em Rust para o projeto **Meu Dojo**.

## 1. Estrutura Básica de Comandos

Todos os comandos Tauri que realizam operações de I/O ou banco de dados devem ser assíncronos (`async`) para evitar o bloqueio da thread principal de UI do Tauri.

```rust
#[tauri::command]
pub async fn get_student_by_id(
    id: i64,
    state: tauri::State<'_, AppState>
) -> Result<Student, String> {
    state.student_service.find_by_id(id).await
        .map_err(|err| err.to_string())
}
```

## 2. Tratamento de Erros e Serialização

- **Não propague erros internos brutos (como erros de banco de dados diretamente)** para o frontend sem formatação.
- Crie um tipo de erro personalizado no Rust que implemente `serde::Serialize` para que o Tauri possa enviá-lo ao frontend de forma estruturada.

```rust
#[derive(Debug, serde::Serialize)]
#[serde(tag = "type", content = "message")]
pub enum AppError {
    DatabaseError(String),
    ValidationError(String),
    NotFound(String),
}

pub type AppResult<T> = Result<T, AppError>;
```

## 3. Gerenciamento de Estado (`tauri::State`)

Para injetar dependências (como conexões do banco de dados SQLite, repositórios ou serviços) nos comandos Tauri:

1. **Inicialize no `main.rs` ou `lib.rs`**:
   ```rust
   tauri::Builder::default()
       .manage(AppState {
           db_pool: db_connection_pool,
           student_service: StudentService::new(repo),
       })
       .invoke_handler(tauri::generate_handler![get_student_by_id])
       .run(tauri::generate_context!())
       .expect("error while running tauri application");
   ```

2. **Consuma no Comando**:
   Use `state: tauri::State<'_, AppState>` para acessar o estado compartilhado de forma thread-safe.

## 4. Segurança no IPC
- Valide todas as entradas no Rust usando validações fortes de tipos e estruturas de domínio antes de executar lógicas de negócio.
- Utilize prepared statements em todas as queries SQLite para evitar SQL Injection.
