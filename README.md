# DockerGen — Generator de Dockerfile distribuit

> Proiect la disciplina **Programare Concurentă și Distribuită (PCD)** — Universitatea de Vest Timișoara

DockerGen este un sistem distribuit de tip **multi-client / server** scris în C care automatizează
generarea fișierelor `Dockerfile`. Utilizatorul cere, printr-un client CLI, dependențele software,
variabilele de mediu și fișierele pe care le dorește în container, iar serverul **validează în timp
real** existența și versiunea fiecărui pachet interogând servicii web externe (Repology și, ca
rezervă, Homebrew), după care asamblează un `Dockerfile` optimizat conform bunelor practici.

Pe lângă generarea fișierelor, sistemul oferă transfer bidirecțional de fișiere (upload / download /
list / delete), monitorizare în timp real a directorului de stocare prin `inotify` și un panou de
administrare cu interfață text (TUI) care comunică cu serverul prin UDP.

---

## Cuprins

- [Caracteristici](#caracteristici)
- [Arhitectură](#arhitectură)
- [Concepte PCD demonstrate](#concepte-pcd-demonstrate)
- [Componente](#componente)
- [Tehnologii și dependențe](#tehnologii-și-dependențe)
- [Compilare](#compilare)
- [Configurare](#configurare)
- [Rulare](#rulare)
- [Protocolul de rețea](#protocolul-de-rețea)
- [Exemple de utilizare](#exemple-de-utilizare)
- [Jurnalizare](#jurnalizare)
- [Securitate](#securitate)
- [Structura proiectului](#structura-proiectului)
- [Documentație](#documentație)
- [Autori](#autori)

---

## Caracteristici

- **Generare automată de `Dockerfile`** din argumente CLI simple (`--dep`, `--env`, `--copy`).
- **Validare online a dependențelor** cu sursă primară (Repology) și mecanism de *fallback*
  (Homebrew); pachetele negăsite sunt marcate ca avertismente comentate, fără a opri generarea.
- **Server multi-client concurent** bazat pe multiplexare I/O cu `poll()` (până la 64 de clienți
  simultan).
- **Transfer bidirecțional de fișiere** pe același canal TCP: `--upload`, `--get`, `--list`,
  `--delete`, cu streaming în bucăți (chunked), fără a încărca fișierul întreg în memorie.
- **Monitorizare în timp real** a directorului `uploads/` prin `inotify`.
- **Panou de administrare TUI** (ncurses) cu sesiune exclusivă 1:1 și timeout de inactivitate.
- **Consolă interactivă pe server** (`stdin`): `help`, `status`, `clients`, `shutdown`.
- **Jurnalizare thread-safe** pe trei niveluri (`INFO`, `WARN`, `ERROR`), simultan pe `stdout` și
  în `server.log`.
- **Client alternativ în Python** (`client_py.py`) cu aceeași interfață ca și clientul C.
- **Configurare fără recompilare** prin `.env` (port) și `demo.cfg` (imagine de bază, maintainer,
  workdir).
- **Oprire elegantă** (graceful shutdown) la `SIGINT`/`SIGTERM` sau comanda `shutdown`.

---

## Arhitectură

Sistemul folosește o arhitectură distribuită Multi-Client Server cu **două fluxuri distincte**: un
flux de date **TCP** (client ↔ server) pentru generarea Dockerfile-urilor și transferul de fișiere,
și un flux de control **UDP** (admin ↔ server) pentru monitorizare și administrare.

```mermaid
flowchart LR
    subgraph Clienti["Clienți"]
        C1["client.c<br/>(CLI C)"]
        C2["client_py.py<br/>(CLI Python)"]
    end

    subgraph Admin["Administrare"]
        A1["admin.c<br/>(TUI ncurses)"]
    end

    subgraph Server["server.c"]
        POLL["Bucla poll()<br/>(I/O multiplexing, TCP 8080)"]
        PIPE(("pipe anonim<br/>coadă FIFO"))
        PROC["processing_thread_fn<br/>(asamblare Dockerfile / fișiere)"]
        UDP["admin_udp_thread<br/>(UDP 8081)"]
        INOTIFY["inotify_thread_fn<br/>(watch uploads/)"]
        STDIN["stdin_thread_fn<br/>(consolă locală)"]
        DEP["dep_thread_fn<br/>(1 thread / pachet)"]
    end

    subgraph Web["API-uri externe (HTTPS 443)"]
        REPO["Repology API"]
        BREW["Homebrew API"]
    end

    C1 -- "TCP 8080" --> POLL
    C2 -- "TCP 8080" --> POLL
    A1 -- "UDP 8081" --> UDP
    POLL --> PIPE --> PROC
    PROC --> DEP
    DEP -- "GET" --> REPO
    DEP -- "fallback GET" --> BREW
    INOTIFY -. "watch" .-> POLL
```

### Fluxul de date pentru generarea unui Dockerfile

1. Thread-ul principal primește cererea TCP în bucla `poll()`.
2. Cererile de tip Dockerfile/`LIST`/`DOWNLOAD`/`DELETE` sunt împachetate într-un `WorkItem` și
   scrise în **pipe-ul anonim** (coadă FIFO cu scriere atomică, `sizeof(WorkItem) < PIPE_BUF`).
3. `processing_thread_fn` citește din pipe și apelează `process_request_and_send()` sau handlerul
   corespunzător.
4. Pentru fiecare dependență se lansează un **thread dedicat** (`dep_thread_fn`) care interoghează
   Repology și, la eșec, Homebrew, scriind rezultatul direct în socket-ul clientului.
5. La final se trimite marcajul `===EOF===`, iar clientul închide fișierul local.

Cererile de tip `UPLOAD` sunt tratate **inline** în thread-ul de I/O (streaming binar).

---

## Concepte PCD demonstrate

| Concept | Mecanism | Unde |
|---|---|---|
| Procese și fire de execuție | `pthread_create`, `pthread_detach`, `pthread_join` | `server.c` (4 thread-uri de serviciu + thread/pachet) |
| Sincronizare | Mutex-uri POSIX (`pthread_mutex_t`) | log, listă clienți, sesiune admin |
| Comunicare inter-thread | Pipe anonim ca **coadă FIFO** cu scriere atomică | `g_work_pipe`, `WorkItem` |
| Multiplexare I/O | `poll()` cu timeout 500 ms | bucla principală din server |
| Sockets TCP | `socket`, `bind`, `listen`, `accept`, `send`, `recv` | client ↔ server (port 8080) |
| Sockets UDP | `sendto`, `recvfrom`, `SO_RCVTIMEO` | admin ↔ server (port 8081) |
| Monitorizare sistem de fișiere | `inotify` (`IN_CREATE`, `IN_MODIFY`, `IN_DELETE`, ...) | `inotify_thread_fn` |
| Comunicare de rețea externă | HTTP/HTTPS cu `libcurl` | validare pachete |
| Gestionarea semnalelor | `SIGINT`/`SIGTERM` → `volatile sig_atomic_t` | oprire elegantă |
| Client poliglot | Aceeași interfață în C și Python | `client.c` / `client_py.py` |

---

## Componente

| Fișier | Rol | Biblioteci |
|---|---|---|
| `server.c` | Serverul central: multiplexare TCP, thread-uri de procesare, validare online, gestiune fișiere, admin UDP | `pthread`, `libcurl`, `libconfig` |
| `client.c` | Client CLI în C: shell interactiv care traduce argumentele în protocolul intern | — |
| `client_py.py` | Client CLI alternativ în Python (aceleași comenzi ca `client.c`) | stdlib |
| `admin.c` | Panou de administrare cu interfață text (TUI) prin UDP | `ncurses` |
| `demo.cfg` | Configurare imagine de bază / maintainer / workdir | citit cu `libconfig` |
| `.env` | Variabile de mediu (`SERVER_HOST`, `SERVER_PORT`) — *opțional* | — |

---

## Tehnologii și dependențe

- **Limbaj:** C (server, client, admin) + Python 3 (client alternativ)
- **Sistem de build:** CMake (`>= 3.23`)
- **Manager de pachete:** Conan 2
- **Biblioteci externe:**
  - [`libcurl`](https://curl.se/libcurl/) `8.2.1` — cereri HTTP/HTTPS către API-urile web (doar server)
  - [`libconfig`](https://hyperrealm.github.io/libconfig/) `1.7.3` — citirea `demo.cfg` (doar server)
  - `ncurses` — interfața TUI a panoului de administrare (doar admin)
  - `pthread` — mecanismele de concurență (fire de execuție, mutex-uri)
- **Sistem de operare:** platforme **POSIX** (Linux / Unix-like). Serverul folosește `inotify`,
  specific Linux.
- **Conexiune la internet:** necesară pentru validarea online a pachetelor (HTTPS, port 443).

> Notă: `libcurl` și `libconfig` sunt aduse prin Conan; `ncurses` trebuie să fie disponibil în sistem
> (ex.: `sudo apt install libncurses-dev`).

---

## Compilare

Proiectul folosește Conan pentru dependențe și CMake pentru build.

```bash
# 1. Instalează dependențele și generează fișierele de build (mod Release)
conan install . --output-folder=build --build=missing -s build_type=Release

# 2. Configurează proiectul cu preset-ul generat de Conan
cmake --preset conan-release

# 3. Compilează toate executabilele (server, client, admin)
cmake --build build/Release
```

În urma compilării obții executabilele `server`, `client` și `admin`.

> Clientul Python nu necesită compilare — se rulează direct cu `python3 client_py.py`.

---

## Configurare

### `.env` (opțional)

Portul și adresa serverului pot fi setate fără recompilare. Dacă fișierul lipsește, se folosesc
valorile implicite.

```ini
SERVER_HOST=127.0.0.1
SERVER_PORT=8080
```

- `SERVER_PORT` — portul TCP de ascultare al serverului / conectare al clientului (implicit `8080`).
- `SERVER_HOST` — adresa serverului folosită de clienți (implicit `127.0.0.1`).

### `demo.cfg`

Setările de bază ale imaginii generate (citite de server cu `libconfig`):

```cfg
container:
{
  base_image = "ubuntu:22.04";
  maintainer = "Vlad Lunculescu";
  workdir = "/app";
};
```

### Porturi

| Port | Protocol | Utilizare |
|---|---|---|
| `8080` | TCP | Client ↔ Server (generare Dockerfile, transfer fișiere) |
| `8081` | UDP | Admin ↔ Server (comenzi de control) |
| `443`  | HTTPS | Server → Repology / Homebrew (validare pachete) |

---

## Rulare

Deschide câte un terminal pentru fiecare componentă.

**1. Serverul**

```bash
./build/Release/server
```

Serverul creează automat directorul `uploads/`, pornește cele 4 thread-uri de serviciu și afișează
un prompt local `server>`. Comenzi disponibile în consola serverului: `help`, `status`, `clients`,
`shutdown`.

**2. Clientul (C)**

```bash
./build/Release/client
```

**3. Clientul (Python)** — alternativă echivalentă

```bash
python3 client_py.py
```

**4. Panoul de administrare**

```bash
./build/Release/admin
```

Navighează prin meniu cu **săgețile** și confirmă cu **Enter**.

---

## Protocolul de rețea

### Flux TCP (client → server, port 8080)

Argumentele clientului sunt serializate cu prefixe simple, separate prin spațiu:

| Prefix | Tip | Descriere |
|---|---|---|
| `D:` | dependență | Pachet de validat și instalat |
| `E:` | variabilă de mediu | Pereche `cheie=valoare` |
| `C:` | fișier de copiat | Cale sursă + destinație |
| `UPLOAD:basename:size` | upload | Header urmat imediat de `size` bytes binari |
| `DOWNLOAD:basename` | download | Cerere fișier de pe server |
| `LIST` | listare | Cerere listă fișiere din `uploads/` |
| `DELETE:basename` | ștergere | Cerere ștergere fișier |

Finalul **oricărui** răspuns de la server este marcat cu șablonul unic `===EOF===`, pe care clientul
îl detectează pentru a ști când să închidă fișierul local sau să revină la prompt.

### Flux UDP (admin → server, port 8081)

| Comandă | Efect |
|---|---|
| `CMD:STATUS`  | Raport status: port TCP, număr clienți, uptime |
| `CMD:CLIENTS` | Lista clienților TCP conectați (IP + fd) |
| `CMD:KICK`    | Deconectează primul client TCP activ |
| `CMD:LOGOUT`  | Eliberează sesiunea de admin și închide panoul |
| `CMD:VERSION` | Versiunea serverului |
| `CMD:PING`    | Test de conectivitate (răspuns `PONG!`) |
| `CMD:CLEAN`   | Șterge toate fișierele din `uploads/` |

**Sesiune exclusivă:** un singur administrator poate deține sesiunea activă la un moment dat; aceasta
expiră automat după **60 de secunde** de inactivitate sau la `CMD:LOGOUT`.

### Ordinea instrucțiunilor în Dockerfile-ul generat

```
FROM → LABEL → WORKDIR → ENV → COPY → RUN (apt-get install + clean) → CMD
```

---

## Exemple de utilizare

La promptul `comanda:>` al clientului:

```text
# Generează un Dockerfile cu 2 dependențe și o variabilă de mediu
--dep curl --dep git --env PORT=8080

# Copiază un fișier în container și salvează sub alt nume
--copy app.py /app/app.py --out MyDockerfile

# Încarcă un fișier local pe server
--upload ./config.json

# Listează fișierele de pe server
--list

# Descarcă un fișier de pe server
--get config.json

# Șterge un fișier de pe server
--delete config.json

# Închide clientul
exit
```

Exemplu de `Dockerfile` generat pentru `--dep curl --env PORT=8080`:

```dockerfile
FROM ubuntu:22.04
LABEL maintainer="Vlad Lunculescu"
WORKDIR /app

ENV PORT=8080

RUN apt-get update && apt-get install -y \
    curl \  # v8.5.0 (repology)
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

CMD ["/bin/bash"]
```

Un pachet inexistent apare marcat ca avertisment, fără a bloca restul generării:

```dockerfile
    # ESUAT: pachetinexistent (Lipseste de pe sursele verificate)
```

---

## Jurnalizare

Serverul menține un sistem de jurnalizare **thread-safe** (protejat de `g_log_mutex`) care scrie
simultan pe `stdout` și în fișierul `server.log`, cu trei niveluri de severitate:

- `LOG_INFO` — evenimente normale (conectări, cereri, uploads).
- `LOG_WARN` — situații anormale nefatale (format invalid, acces admin respins).
- `LOG_ERROR` — erori.

Fiecare linie are formatul: `[AAAA-LL-ZZ HH:MM:SS] [NIVEL] mesaj`.

---

## Securitate

- **Path traversal:** toate numele de fișiere primite prin `UPLOAD`, `DOWNLOAD` și `DELETE` sunt
  validate, respingând secvențele `..`, `/` și `\`.
- **Buffer overflow:** răspunsurile de la API-urile web sunt trunchiate inteligent la
  `CURL_BUFFER_SIZE = 8192` bytes.
- **Timeout de rețea:** interogările externe au timeout de 8 secunde (`CURLOPT_TIMEOUT`), iar
  panoul admin folosește `SO_RCVTIMEO` de 2 secunde pentru a nu îngheța interfața.
- **Rate limiting:** pauză de 1 secundă între interogări Repology consecutive (evitare HTTP 429).
- **Reutilizare adresă:** socket-urile folosesc `SO_REUSEADDR` pentru repornire rapidă.

---

## Structura proiectului

```
.
├── server.c              # Serverul central (multi-thread, TCP + UDP + inotify)
├── client.c              # Client CLI în C
├── client_py.py          # Client CLI alternativ în Python
├── admin.c               # Panou de administrare TUI (ncurses, UDP)
├── demo.cfg              # Configurare imagine de bază / maintainer / workdir
├── CMakeLists.txt        # Definiții de build (server, client, admin)
├── CMakeUserPresets.json # Preset-uri CMake generate de Conan
├── conanfile.py          # Dependențe Conan (libcurl, libconfig)
├── .clang-tidy           # Reguli de analiză statică
├── SRS.tex               # Software Requirements Specification (LaTeX)
├── SDD.tex               # Software Design Document (LaTeX)
└── uploads/              # Director de stocare (creat la rulare, monitorizat cu inotify)
```

---

## Documentație

Documentația completă a proiectului este disponibilă în format LaTeX:

- **`SRS.tex`** — *Software Requirements Specification* (cerințe funcționale REQ-1 … REQ-25, cerințe
  non-funcționale, interfețe externe).
- **`SDD.tex`** — *Software Design Document* (arhitectură, design detaliat per modul, structuri de
  date, algoritmi).

Pentru a genera PDF-urile:

```bash
pdflatex SRS.tex
pdflatex SDD.tex
```

---

## Autori

Proiect realizat de:

- Apostol Andrei
- Stan Alexandru
- Lunculescu Gheorghe
- Bolea Alexandra
- Cîrlugea Alexandru

**Universitatea de Vest Timișoara** — disciplina Programare Concurentă și Distribuită.
