## Hello, I'm Jakub

Third-year Computer Science student at **AGH University of Krakow**, focused on modern **C++** (C++17, C++20), **systems programming** and **performance**.
I'm interested in how software interacts with the operating system: event-driven I/O, concurrency, networking and Linux kernel interfaces.

### Tech stack

**Languages & OS**

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

**Tooling**

![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)
![GCC](https://img.shields.io/badge/GCC-A42E2B?style=flat-square&logo=gnu&logoColor=white)
![Clang](https://img.shields.io/badge/Clang-262D3A?style=flat-square&logo=llvm&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Qt](https://img.shields.io/badge/Qt-41CD52?style=flat-square&logo=qt&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

### Featured project

**[high-performance-http-server](https://github.com/jakubstanisz/high-performance-http-server)** · C++20, epoll, CMake

A cross-platform HTTP/1.1 server (epoll on Linux, kqueue via epoll-shim on macOS) with one event loop per worker thread and lock-free, single-thread ownership of each connection.

- Zero-copy incremental request parser (`std::span`, `std::string_view`) with early size limits and scatter-gather I/O via `writev` with backpressure
- ~241,000 requests/s on a single worker with p99 latency below 0.5 ms (wrk, loopback)
- 100 GoogleTest unit and end-to-end tests running under ASan, UBSan and TSan in GitHub Actions CI, plus libFuzzer fuzzing of the parser and a multi-stage Docker build

### Other projects

- **[MenadzerZadanQt](https://github.com/jakubstanisz/MenadzerZadanQt)**: Linux task manager in C++ and Qt 6 that reads `/proc` and `/sys` directly to monitor CPU, RAM, disk usage and CPU temperature in real time
- **[SnakeGame](https://github.com/jakubstanisz/SnakeGame)** and **[Pong](https://github.com/jakubstanisz/Pong)**: real-time games in C++ with raylib, built around a game loop with collision detection and input handling

### Contact

- Email: [jakubstanisz1@wp.pl](mailto:jakubstanisz1@wp.pl)
- LinkedIn: [linkedin.com/in/jakub-staniszewski-87a7473b8](https://www.linkedin.com/in/jakub-staniszewski-87a7473b8/)
