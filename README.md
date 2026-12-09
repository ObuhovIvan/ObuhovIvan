<div align="center">

# Ivan Obuhov

**C++ Developer** · Systems & Network Programming · Qt 6

[![Telegram](https://img.shields.io/badge/Telegram-@M1CROmash-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/M1CROmash)
[![Email](https://img.shields.io/badge/Email-obuhov.i2007@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:obuhov.i2007@gmail.com)
[![Habr](https://img.shields.io/badge/Habr-Bananka123321-65A3BE?style=flat-square&logo=habr&logoColor=white)](https://habr.com/ru/users/Bananka123321/)

</div>

---

I write networked applications in **C++20**: custom TCP/TLS servers, binary protocols, PostgreSQL-backed services and cross-platform **Qt 6** clients. I care about understanding what happens under the hood, from memory allocations to bytes on the wire, and about shipping work with tests, CI and releases.

**Education** · Computer Science, Tomsk Polytechnic University, 3rd year.

---

## Stack

**Languages & Frameworks**

![C++20](https://img.shields.io/badge/C++20-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Qt 6](https://img.shields.io/badge/Qt_6-41CD52?style=flat-square&logo=qt&logoColor=white)
![QML](https://img.shields.io/badge/QML-41CD52?style=flat-square&logo=qt&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)

**Networking & Security**

![POSIX Sockets](https://img.shields.io/badge/POSIX_Sockets-30363D?style=flat-square&logo=linux&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket-010101?style=flat-square&logo=socketdotio&logoColor=white)
![OpenSSL](https://img.shields.io/badge/OpenSSL-721412?style=flat-square&logo=openssl&logoColor=white)
![Argon2](https://img.shields.io/badge/Argon2-30363D?style=flat-square)

**Data**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

**Tools**

![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![GoogleTest](https://img.shields.io/badge/GoogleTest-4285F4?style=flat-square&logo=google&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

---

## Projects

### [Fortal](https://github.com/Fortal-Chat/Fortal) · in development

A Discord-style messenger built by a two-person team: communities, channels, direct messages, later voice. Service-oriented from day one, with an API contract shared between server and clients.  
My part: the **real-time gateway** (Go, WebSocket) and the **desktop client** (C++, Qt 6 / QML).

`C++` `Qt 6` `QML` `Go` `WebSocket` `PostgreSQL` `Redis` `Docker Compose`

---

### [Ivan-Messenger](https://github.com/ObuhovIvan/Ivan-Messenger)

An encrypted messenger written from scratch: custom server on POSIX sockets with **OpenSSL TLS**, Argon2 password hashing, session restore without re-login, PostgreSQL via a connection pool, chunked file transfer with resume and an SQLite cache on the client. Qt 6 / QML client (MVVM) for Linux, Windows and Android; protocol contract tests and releases via GitHub Actions.

`C++20` `Qt 6` `OpenSSL` `PostgreSQL` `libpqxx` `SQLite` `GoogleTest` `GitHub Actions`

---

### [Sea Battle](https://github.com/ObuhovIvan/Sea_Battle)

Networked two-player Battleship: server with lobbies and room codes, game-state synchronisation over TCP, a shared protocol and validation for client and server. Runs on Windows (Winsock2) and Linux (POSIX). Built together with [pomidorchik03](https://github.com/pomidorchik03).

`C++` `Qt 6 Widgets` `Qt Multimedia` `TCP`

---

<details>
<summary>Earlier projects</summary>
<br>

| Project | Description |
|---|---|
| [Pacman](https://github.com/ObuhovIvan/Pacman) | Pac-Man style arcade game in C++ |
| [EduacationProject](https://github.com/ObuhovIvan/EduacationProject) | Educational C++ project |

</details>

---

<sub>Open to C++ Backend / Network internships, remote. Telegram is the fastest way to reach me.</sub>
