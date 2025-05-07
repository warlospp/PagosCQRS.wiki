🧾 Proyecto CQRS - Documentación del Proyecto
📌 Descripción General
Este proyecto es una implementación simplificada del patrón CQRS (Command Query Responsibility Segregation) usando ASP.NET Core y SQL Server. Tiene como objetivo mostrar cómo separar las operaciones de escritura (Commands) de las de lectura (Queries) en un sistema de pagos básico.

🏗️ Arquitectura
El proyecto se organiza en una estructura básica de carpetas:

CQRS
├── Commands
│   └── CrearPagoCommand.cs
│   └── Handlers
├── Queries
│   └── ObtenerPagosQuery.cs
│   └── ObtenerPagoPorIdQuery.cs
├── Controllers
├── Models
├── Data
├── Program.cs