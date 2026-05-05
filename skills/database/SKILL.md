---
name: database
description: |
  Expert in database design, modeling, migrations, SQL best practices, integration, and testing. Use when: designing schemas, writing queries, optimizing performance, handling migrations, ensuring data integrity, and integrating databases with applications. NOT for: general backend logic, UI, or non-database tasks.
---

# Database Skill

## Principios clave
- Modelado relacional y normalización
- Integridad referencial y constraints
- Nombres claros y consistentes para tablas/campos
- Uso de claves primarias y foráneas
- Migraciones versionadas (Flyway, Liquibase, Diesel, SQLx, Prisma)
- SQL seguro (evitar inyecciones, usar parámetros)
- Índices y optimización de consultas
- Backups y recuperación
- Testing de queries y migraciones
- Integración con ORM o acceso directo

## Ejemplo de checklist
- [ ] Todas las tablas tienen clave primaria
- [ ] Constraints de integridad definidos
- [ ] Queries usan parámetros, no concatenación
- [ ] Migraciones versionadas y probadas
- [ ] Índices en campos de búsqueda frecuente
- [ ] Pruebas de rendimiento para consultas críticas

## Recursos
- [SQL Style Guide](https://www.sqlstyle.guide/)
- [PostgreSQL Best Practices](https://wiki.postgresql.org/wiki/Best_Practices)
- [Database Testing](https://martinfowler.com/articles/mocksArentStubs.html#TestingWithDatabases)
