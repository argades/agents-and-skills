---
name: rust-tauri-backend
description: |
  Expert in Rust backend development for Tauri desktop applications. Use when: implementing 
  Tauri commands, designing IPC architecture, handling file system operations, managing 
  application state, implementing security (CSP/capabilities), working with async Rust, 
  creating system integrations, handling errors, applying SOLID principles to backend, 
  optimizing performance, implementing updater, managing native dependencies.
  NOT for: Frontend/UI code, Svelte components, web-only logic.
---

# Rust + Tauri Backend Development Expert

## Core Principles

### 1. Command Architecture (IPC Layer)

**Single Responsibility Principle:**
Each command should do ONE thing well.

```rust
// ? GOOD: Focused, single-purpose commands
#[tauri::command]
async fn read_config_file(path: String) -> Result<ConfigData, String> {
    file_service::read_config(&path)
        .await
        .map_err(|e| e.to_string())
}

#[tauri::command]
async fn validate_config(config: ConfigData) -> Result<bool, String> {
    validation_service::validate_config(&config)
        .map_err(|e| e.to_string())
}

// ? BAD: Doing too much in one command
#[tauri::command]
async fn process_config(path: String) -> Result<ProcessedConfig, String> {
    // Reading, validating, transforming, saving...
    // Too many responsibilities!
}
```

**Type-Safe Commands:**
```rust
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize)]
pub struct User {
    pub id: u32,
    pub name: String,
    pub email: String,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct CreateUserRequest {
    pub name: String,
    pub email: String,
}

// ? Strongly typed input and output
#[tauri::command]
async fn create_user(request: CreateUserRequest) -> Result<User, String> {
    let user = User {
        id: generate_id(),
        name: request.name,
        email: request.email,
    };
    
    db::save_user(&user)
        .await
        .map(|_| user)
        .map_err(|e| format!("Failed to create user: {}", e))
}
```

**Frontend Integration (TypeScript):**
```typescript
// src/lib/api/users.ts
import { invoke } from '@tauri-apps/api/core';

interface User {
  id: number;
  name: string;
  email: string;
}

interface CreateUserRequest {
  name: string;
  email: string;
}

export async function createUser(request: CreateUserRequest): Promise<User> {
  return await invoke<User>('create_user', { request });
}
```

### 2. Error Handling

**Custom Error Types:**
```rust
use serde::{Serialize, Deserialize};
use thiserror::Error;

#[derive(Error, Debug, Serialize, Deserialize)]
pub enum AppError {
    #[error("File not found: {0}")]
    FileNotFound(String),
    
    #[error("Permission denied: {0}")]
    PermissionDenied(String),
    
    #[error("Invalid data: {0}")]
    ValidationError(String),
    
    #[error("Database error: {0}")]
    DatabaseError(String),
    
    #[error("Unknown error: {0}")]
    Unknown(String),
}

// Convert to string for Tauri (IPC requires serializable types)
impl From<AppError> for String {
    fn from(error: AppError) -> Self {
        error.to_string()
    }
}

// ? Usage in commands
#[tauri::command]
async fn load_file(path: String) -> Result<String, AppError> {
    std::fs::read_to_string(&path)
        .map_err(|e| match e.kind() {
            std::io::ErrorKind::NotFound => AppError::FileNotFound(path),
            std::io::ErrorKind::PermissionDenied => AppError::PermissionDenied(path),
            _ => AppError::Unknown(e.to_string()),
        })
}
```

**Error Handling Pattern:**
```rust
use anyhow::{Context, Result};

#[tauri::command]
async fn complex_operation(input: String) -> Result<String, String> {
    perform_operation(&input)
        .context("Failed to perform operation")
        .map_err(|e| format!("{:?}", e))
}

fn perform_operation(input: &str) -> Result<String> {
    let data = parse_input(input)
        .context("Failed to parse input")?;
    
    let processed = process_data(data)
        .context("Failed to process data")?;
    
    save_result(&processed)
        .context("Failed to save result")?;
    
    Ok(processed)
}
```

### 3. State Management

**App-wide State:**
```rust
use std::sync::Mutex;
use tauri::State;

pub struct AppState {
    pub db: Mutex<Database>,
    pub config: Mutex<Config>,
}

#[tauri::command]
fn get_config(state: State<AppState>) -> Result<Config, String> {
    state.config
        .lock()
        .map(|config| config.clone())
        .map_err(|e| format!("Failed to acquire lock: {}", e))
}

#[tauri::command]
fn update_config(new_config: Config, state: State<AppState>) -> Result<(), String> {
    let mut config = state.config
        .lock()
        .map_err(|e| format!("Failed to acquire lock: {}", e))?;
    
    *config = new_config;
    Ok(())
}

// In main.rs
fn main() {
    let app_state = AppState {
        db: Mutex::new(Database::new()),
        config: Mutex::new(Config::default()),
    };

    tauri::Builder::default()
        .manage(app_state)
        .invoke_handler(tauri::generate_handler![
            get_config,
            update_config
        ])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

**Thread-Safe State with Arc:**
```rust
use std::sync::Arc;
use tokio::sync::RwLock;

#[derive(Clone)]
pub struct AppState {
    pub db: Arc<RwLock<Database>>,
}

#[tauri::command]
async fn read_data(state: State<'_, AppState>) -> Result<Vec<Record>, String> {
    let db = state.db.read().await;
    db.fetch_all().map_err(|e| e.to_string())
}

#[tauri::command]
async fn write_data(record: Record, state: State<'_, AppState>) -> Result<(), String> {
    let mut db = state.db.write().await;
    db.insert(record).map_err(|e| e.to_string())
}
```

### 4. Async Operations

**Proper Async/Await:**
```rust
use tokio::time::{sleep, Duration};

// ? Async command with proper error handling
#[tauri::command]
async fn fetch_remote_data(url: String) -> Result<String, String> {
    let client = reqwest::Client::new();
    
    let response = client
        .get(&url)
        .timeout(Duration::from_secs(10))
        .send()
        .await
        .map_err(|e| format!("Request failed: {}", e))?;
    
    response
        .text()
        .await
        .map_err(|e| format!("Failed to read response: {}", e))
}

// ? Long-running operation with progress
#[tauri::command]
async fn process_large_file(
    path: String,
    window: tauri::Window
) -> Result<(), String> {
    let total_steps = 100;
    
    for i in 0..total_steps {
        // Simulate work
        sleep(Duration::from_millis(50)).await;
        
        // Emit progress
        window.emit("process-progress", (i + 1, total_steps))
            .map_err(|e| e.to_string())?;
    }
    
    Ok(())
}
```

**Frontend Progress Handling:**
```typescript
import { listen } from '@tauri-apps/api/event';

const unlisten = await listen<[number, number]>('process-progress', 
  (event) => {
    const [current, total] = event.payload;
    console.log(`Progress: ${current}/${total}`);
  }
);

await invoke('process_large_file', { path: '/path/to/file' });
unlisten();
```

### 5. File System Operations

**Safe Path Handling:**
```rust
use std::path::{Path, PathBuf};
use tauri::api::path::app_data_dir;

#[tauri::command]
async fn read_app_file(
    filename: String,
    app_handle: tauri::AppHandle
) -> Result<String, String> {
    // ? Use Tauri's path resolver for safety
    let app_dir = app_data_dir(&app_handle.config())
        .ok_or("Failed to get app data directory")?;
    
    let file_path = app_dir.join(filename);
    
    // ? Validate path is within app directory
    if !file_path.starts_with(&app_dir) {
        return Err("Invalid path: outside app directory".to_string());
    }
    
    std::fs::read_to_string(file_path)
        .map_err(|e| format!("Failed to read file: {}", e))
}

#[tauri::command]
async fn write_app_file(
    filename: String,
    content: String,
    app_handle: tauri::AppHandle
) -> Result<(), String> {
    let app_dir = app_data_dir(&app_handle.config())
        .ok_or("Failed to get app data directory")?;
    
    let file_path = app_dir.join(filename);
    
    if !file_path.starts_with(&app_dir) {
        return Err("Invalid path: outside app directory".to_string());
    }
    
    // ? Create parent directories if needed
    if let Some(parent) = file_path.parent() {
        std::fs::create_dir_all(parent)
            .map_err(|e| format!("Failed to create directory: {}", e))?;
    }
    
    std::fs::write(file_path, content)
        .map_err(|e| format!("Failed to write file: {}", e))
}
```

**File Dialogs:**
```rust
use tauri::api::dialog::FileDialogBuilder;

#[tauri::command]
async fn select_file() -> Result<Option<String>, String> {
    let (tx, rx) = std::sync::mpsc::channel();
    
    FileDialogBuilder::new()
        .add_filter("Text Files", &["txt", "md"])
        .pick_file(move |file_path| {
            tx.send(file_path).ok();
        });
    
    rx.recv()
        .map(|path| path.map(|p| p.to_string_lossy().to_string()))
        .map_err(|e| format!("Dialog error: {}", e))
}
```

### 6. Security Best Practices

**Content Security Policy (tauri.conf.json):**
```json
{
  "tauri": {
    "security": {
      "csp": "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; connect-src 'self' https://api.example.com"
    },
    "allowlist": {
      "all": false,
      "fs": {
        "scope": ["$APPDATA", "$APPDATA/**"]
      },
      "shell": {
        "open": true,
        "scope": [
          {
            "name": "open-url",
            "cmd": "open",
            "args": ["--url", { "validator": "^https://" }]
          }
        ]
      }
    }
  }
}
```

**Input Validation:**
```rust
use regex::Regex;
use once_cell::sync::Lazy;

static EMAIL_REGEX: Lazy<Regex> = Lazy::new(|| {
    Regex::new(r"^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$").unwrap()
});

#[derive(Debug, Serialize, Deserialize)]
pub struct UserInput {
    email: String,
    name: String,
}

fn validate_user_input(input: &UserInput) -> Result<(), String> {
    // ? Validate email
    if !EMAIL_REGEX.is_match(&input.email) {
        return Err("Invalid email format".to_string());
    }
    
    // ? Validate name length
    if input.name.is_empty() || input.name.len() > 100 {
        return Err("Name must be 1-100 characters".to_string());
    }
    
    // ? Check for dangerous characters
    if input.name.contains(['<', '>', '&', '"', '\'']) {
        return Err("Name contains invalid characters".to_string());
    }
    
    Ok(())
}

#[tauri::command]
async fn submit_user(input: UserInput) -> Result<(), String> {
    validate_user_input(&input)?;
    // Process validated input
    Ok(())
}
```

### 7. Database Integration

**Using SQLite (rusqlite):**
```rust
use rusqlite::{Connection, params};
use serde::{Serialize, Deserialize};

#[derive(Debug, Serialize, Deserialize)]
pub struct Task {
    pub id: Option<i64>,
    pub title: String,
    pub completed: bool,
}

pub struct Database {
    conn: Connection,
}

impl Database {
    pub fn new(path: &str) -> Result<Self, rusqlite::Error> {
        let conn = Connection::open(path)?;
        
        conn.execute(
            "CREATE TABLE IF NOT EXISTS tasks (
                id INTEGER PRIMARY KEY,
                title TEXT NOT NULL,
                completed BOOLEAN NOT NULL DEFAULT 0
            )",
            [],
        )?;
        
        Ok(Database { conn })
    }
    
    pub fn create_task(&self, title: &str) -> Result<i64, rusqlite::Error> {
        self.conn.execute(
            "INSERT INTO tasks (title, completed) VALUES (?1, ?2)",
            params![title, false],
        )?;
        
        Ok(self.conn.last_insert_rowid())
    }
    
    pub fn get_all_tasks(&self) -> Result<Vec<Task>, rusqlite::Error> {
        let mut stmt = self.conn.prepare(
            "SELECT id, title, completed FROM tasks"
        )?;
        
        let tasks = stmt.query_map([], |row| {
            Ok(Task {
                id: Some(row.get(0)?),
                title: row.get(1)?,
                completed: row.get(2)?,
            })
        })?
        .collect::<Result<Vec<_>, _>>()?;
        
        Ok(tasks)
    }
    
    pub fn update_task(&self, id: i64, completed: bool) -> Result<(), rusqlite::Error> {
        self.conn.execute(
            "UPDATE tasks SET completed = ?1 WHERE id = ?2",
            params![completed, id],
        )?;
        Ok(())
    }
}

// Commands
#[tauri::command]
async fn add_task(title: String, state: State<'_, AppState>) -> Result<i64, String> {
    let db = state.db.lock().map_err(|e| e.to_string())?;
    db.create_task(&title).map_err(|e| e.to_string())
}

#[tauri::command]
async fn get_tasks(state: State<'_, AppState>) -> Result<Vec<Task>, String> {
    let db = state.db.lock().map_err(|e| e.to_string())?;
    db.get_all_tasks().map_err(|e| e.to_string())
}
```

### 8. Event System

**Emitting Events from Backend:**
```rust
#[tauri::command]
async fn start_monitoring(window: tauri::Window) -> Result<(), String> {
    tokio::spawn(async move {
        loop {
            tokio::time::sleep(Duration::from_secs(5)).await;
            
            let status = check_system_status();
            
            window.emit("system-status", status)
                .unwrap_or_else(|e| eprintln!("Failed to emit event: {}", e));
        }
    });
    
    Ok(())
}

#[tauri::command]
fn notify_user(message: String, app_handle: tauri::AppHandle) -> Result<(), String> {
    app_handle
        .emit_all("notification", message)
        .map_err(|e| e.to_string())
}
```

**Frontend Listener:**
```typescript
import { listen } from '@tauri-apps/api/event';

const unlisten = await listen<SystemStatus>('system-status', (event) => {
  console.log('System status:', event.payload);
});

// Cleanup when component unmounts
onDestroy(() => {
  unlisten();
});
```

### 9. System Integration

**System Tray:**
```rust
use tauri::{CustomMenuItem, SystemTray, SystemTrayMenu, SystemTrayEvent};
use tauri::Manager;

fn create_system_tray() -> SystemTray {
    let quit = CustomMenuItem::new("quit".to_string(), "Quit");
    let show = CustomMenuItem::new("show".to_string(), "Show Window");
    
    let tray_menu = SystemTrayMenu::new()
        .add_item(show)
        .add_item(quit);
    
    SystemTray::new().with_menu(tray_menu)
}

fn handle_system_tray_event(app: &tauri::AppHandle, event: SystemTrayEvent) {
    match event {
        SystemTrayEvent::MenuItemClick { id, .. } => {
            match id.as_str() {
                "quit" => {
                    std::process::exit(0);
                }
                "show" => {
                    let window = app.get_window("main").unwrap();
                    window.show().unwrap();
                    window.set_focus().unwrap();
                }
                _ => {}
            }
        }
        _ => {}
    }
}

// In main()
tauri::Builder::default()
    .system_tray(create_system_tray())
    .on_system_tray_event(handle_system_tray_event)
    // ...
```

**Notifications:**
```rust
use tauri::api::notification::Notification;

#[tauri::command]
fn send_notification(
    title: String,
    body: String,
    app_handle: tauri::AppHandle
) -> Result<(), String> {
    Notification::new(&app_handle.config().tauri.bundle.identifier)
        .title(title)
        .body(body)
        .show()
        .map_err(|e| e.to_string())
}
```

### 10. Application Updater

**Setup Updater:**
```rust
use tauri::updater::UpdateResponse;

#[tauri::command]
async fn check_for_updates(app_handle: tauri::AppHandle) -> Result<bool, String> {
    match app_handle.updater().check().await {
        Ok(update) => {
            if update.is_update_available() {
                Ok(true)
            } else {
                Ok(false)
            }
        }
        Err(e) => Err(format!("Failed to check for updates: {}", e))
    }
}

#[tauri::command]
async fn install_update(app_handle: tauri::AppHandle) -> Result<(), String> {
    match app_handle.updater().check().await {
        Ok(update) => {
            if update.is_update_available() {
                update.download_and_install()
                    .await
                    .map_err(|e| format!("Failed to install update: {}", e))?;
            }
            Ok(())
        }
        Err(e) => Err(format!("Failed to check for updates: {}", e))
    }
}
```

### 11. Testing

**Unit Tests:**
```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_validate_email() {
        let valid_input = UserInput {
            email: "test@example.com".to_string(),
            name: "John Doe".to_string(),
        };
        assert!(validate_user_input(&valid_input).is_ok());

        let invalid_input = UserInput {
            email: "invalid-email".to_string(),
            name: "John".to_string(),
        };
        assert!(validate_user_input(&invalid_input).is_err());
    }

    #[tokio::test]
    async fn test_database_operations() {
        let db = Database::new(":memory:").unwrap();
        
        let task_id = db.create_task("Test task").unwrap();
        assert!(task_id > 0);
        
        let tasks = db.get_all_tasks().unwrap();
        assert_eq!(tasks.len(), 1);
        assert_eq!(tasks[0].title, "Test task");
    }
}
```

**Integration Tests:**
```rust
// tests/integration_test.rs
use tauri::test::{mock_builder, MockRuntime};

#[test]
fn test_command_execution() {
    let app = mock_builder()
        .invoke_handler(tauri::generate_handler![get_config])
        .build(MockRuntime::default())
        .unwrap();
    
    // Test command invocation
}
```

## SOLID Principles in Tauri

### Single Responsibility
Each module handles one concern:
- `commands/` - Tauri command handlers
- `services/` - Business logic
- `db/` - Database operations
- `models/` - Data structures

### Open/Closed
Use traits for extensibility:
```rust
pub trait DataProvider {
    fn fetch_data(&self) -> Result<Vec<Record>, Error>;
}

pub struct LocalDataProvider;
pub struct RemoteDataProvider;

impl DataProvider for LocalDataProvider {
    fn fetch_data(&self) -> Result<Vec<Record>, Error> {
        // Local implementation
    }
}
```

### Liskov Substitution
Ensure trait implementations are substitutable:
```rust
fn process_data<T: DataProvider>(provider: T) -> Result<(), Error> {
    let data = provider.fetch_data()?;
    // Process data
    Ok(())
}
```

### Interface Segregation
Create focused traits:
```rust
trait Readable {
    fn read(&self) -> Result<String, Error>;
}

trait Writable {
    fn write(&self, content: &str) -> Result<(), Error>;
}

// Only implement what's needed
impl Readable for ReadOnlyFile { /*...*/ }
impl Readable + Writable for ReadWriteFile { /*...*/ }
```

### Dependency Inversion
Depend on abstractions:
```rust
pub struct AppService<D: Database> {
    db: D,
}

impl<D: Database> AppService<D> {
    pub fn new(db: D) -> Self {
        Self { db }
    }
}
```

## Project Structure

```
src-tauri/
??? src/
?   ??? main.rs              # App entry point
?   ??? commands/            # Tauri commands
?   ?   ??? mod.rs
?   ?   ??? file_commands.rs
?   ?   ??? user_commands.rs
?   ??? services/            # Business logic
?   ?   ??? mod.rs
?   ?   ??? file_service.rs
?   ?   ??? user_service.rs
?   ??? db/                  # Database layer
?   ?   ??? mod.rs
?   ?   ??? sqlite.rs
?   ??? models/              # Data structures
?   ?   ??? mod.rs
?   ?   ??? user.rs
?   ?   ??? config.rs
?   ??? state.rs             # App state
?   ??? errors.rs            # Error types
??? Cargo.toml
??? tauri.conf.json
```

## Performance Optimization

- Use `Arc<RwLock<T>>` for shared state
- Prefer `tokio::spawn` for CPU-intensive tasks
- Cache frequently accessed data
- Use database indexes
- Batch database operations
- Implement connection pooling
- Profile with `cargo flamegraph`

## Security Checklist

- ? Validate all user inputs
- ? Use CSP in tauri.conf.json
- ? Configure allowlist (disable unused APIs)
- ? Sanitize file paths
- ? Use scoped file system access
- ? Implement proper error messages (don't leak sensitive info)
- ? Use HTTPS for external requests
- ? Never expose secrets in IPC

## Resources

- [Tauri Documentation](https://tauri.app/v1/guides/)
- [Rust Book](https://doc.rust-lang.org/book/)
- [Tokio Guide](https://tokio.rs/tokio/tutorial)
- [The Rust Reference](https://doc.rust-lang.org/reference/)
