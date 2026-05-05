---
name: rust-backend
description: |
  Expert in Rust backend development (web APIs, microservices, async, SOLID, clean architecture, error handling, testing, performance). Use when: building REST/gRPC APIs, business logic, async services, database integration, applying SOLID, DDD, CQRS, TDD, and best practices for scalable, maintainable Rust backends. NOT for: Tauri desktop integration, UI/frontend code.
---

# Rust Backend Development Expert

## Core Principles

### 1. Clean Architecture & SOLID
- **Single Responsibility:** Cada módulo/struct/fn debe tener un propósito claro.
- **Open/Closed:** Usa traits para extensibilidad.
- **Liskov:** Implementaciones deben ser intercambiables.
- **Interface Segregation:** Traits pequeños y enfocados.
- **Dependency Inversion:** Depende de abstracciones, no implementaciones.
- **Separación de capas:**
  - `domain/` (reglas de negocio)
  - `application/` (casos de uso)
  - `infrastructure/` (DB, web, IO)
  - `presentation/` (API, CLI)

### 2. Async/Await y Concurrencia
- Usa `tokio` o `async-std` para servicios concurrentes.
- Prefiere canales (`tokio::sync::mpsc`) para comunicación interna.
- Usa `Arc`, `Mutex`, `RwLock` para compartir estado.

```rust
use tokio::sync::mpsc;

async fn worker(mut rx: mpsc::Receiver<Job>) {
    while let Some(job) = rx.recv().await {
        process(job).await;
    }
}
```

### 3. Web APIs (REST/gRPC)
- Usa frameworks como `axum`, `actix-web`, `warp`.
- Define rutas, extractores, respuestas tipadas.
- Serializa con `serde`.

```rust
use axum::{routing::get, Router, Json};
use serde::{Serialize, Deserialize};

#[derive(Serialize, Deserialize)]
struct User { id: u32, name: String }

async fn get_user() -> Json<User> {
    Json(User { id: 1, name: "Alice".into() })
}

let app = Router::new().route("/user", get(get_user));
```

### 4. Error Handling
- Usa `thiserror`, `anyhow`, `Result<T, E>`.
- Define errores de dominio y de infraestructura.
- Propaga errores con `?` y contextos claros.

```rust
use thiserror::Error;

#[derive(Error, Debug)]
pub enum ServiceError {
    #[error("Not found")] NotFound,
    #[error("DB error: {0}")] Db(String),
}

fn get_user(id: u32) -> Result<User, ServiceError> {
    // ...
    Err(ServiceError::NotFound)
}
```

### 5. Testing
- **Unit:** Prueba l�gica aislada.
- **Integration:** Prueba endpoints, DB, servicios externos.
- **Mocks:** Usa traits para inyectar dependencias.
- **TDD:** Escribe tests antes de implementar.

```rust
#[cfg(test)]
mod tests {
    use super::*;
    #[test]
    fn test_sum() {
        assert_eq!(2 + 2, 4);
    }
}
```

### 6. Database Integration
- Usa `sqlx`, `diesel`, `sea-orm` para acceso a DB.
- Queries tipadas, migraciones, transacciones.
- Pool de conexiones (`sqlx::PgPool`).

```rust
use sqlx::PgPool;

async fn get_user(pool: &PgPool, id: i32) -> Result<User, sqlx::Error> {
    sqlx::query_as!(User, "SELECT id, name FROM users WHERE id = $1", id)
        .fetch_one(pool)
        .await
}
```

### 7. DDD, CQRS, Event Sourcing
- Modela el dominio con structs/enums.
- Usa comandos/queries separados.
- Eventos para cambios de estado.

### 8. Seguridad
- Valida y sanitiza toda entrada.
- Usa middlewares para autenticación/autorización.
- Maneja secretos con variables de entorno.
- Limita el acceso a recursos.

### 9. Performance
- Profilea con `cargo flamegraph`, `tokio-console`.
- Usa tipos eficientes (`SmallVec`, `HashMap` optimizado).
- Minimiza locks y operaciones bloqueantes.
- Usa cachés donde sea útil.

### 10. Observabilidad
- Logging estructurado (`tracing`, `log`)
- Métricas (`prometheus`, `opentelemetry`)
- Health checks y endpoints de status

## Project Structure Example

```
backend/
??? src/
?   ??? main.rs
?   ??? domain/
?   ?   ??? mod.rs
?   ?   ??? user.rs
?   ??? application/
?   ?   ??? mod.rs
?   ?   ??? user_service.rs
?   ??? infrastructure/
?   ?   ??? mod.rs
?   ?   ??? db.rs
?   ??? presentation/
?   ?   ??? mod.rs
?   ?   ??? api.rs
?   ??? config.rs
?   ??? error.rs
??? Cargo.toml
??? tests/
    ??? integration.rs
```

## Anti-Patterns to Avoid
- Lógica de negocio en controladores/API
- Uso excesivo de unwrap/expect
- Estado global mutable sin sincronización
- Ignorar errores
- Acoplar infraestructura al dominio

## Resources
- [The Rust Book](https://doc.rust-lang.org/book/)
- [Rust API Examples (axum)](https://github.com/tokio-rs/axum)
- [thiserror](https://docs.rs/thiserror)
- [sqlx](https://docs.rs/sqlx)
- [tracing](https://docs.rs/tracing)
- [tokio](https://tokio.rs/)
