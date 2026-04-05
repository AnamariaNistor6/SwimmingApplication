# Swimming Competition Manager

A desktop application for managing a swimming competition — built in **.NET 10** with Windows Forms.

## What it does

- Volunteers log in and see all registered participants and races
- They can register a participant for a race
- All connected clients update in real-time when a new registration is made

## Tech Stack

- **C# / .NET 10** — Windows Forms desktop UI
- **SQLite** — local database via ADO.NET
- **TCP Sockets** — custom client-server communication using JSON over raw sockets
- **Repository Pattern** — clean separation between database and business logic
- **Observer Pattern** — live updates pushed from server to all connected clients

## Project Structure

```
SwimmingApplication/
├── model/          # Data classes (User, Race, Participant)
├── persistence/    # Database repositories (ADO.NET + SQLite)
├── services/       # Business logic interfaces
├── networking/     # TCP socket server/client + JSON protocol
├── server/         # Server entry point
└── client/         # WinForms desktop UI
```
