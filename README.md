<img src="./assets/banner.svg" width="100%" alt="MiniOS: a tiny operating system written in C"/>

<p align="center">
  <img src="https://img.shields.io/badge/C-a78bfa?style=flat-square&logo=c&logoColor=white&labelColor=0d0a16" alt="C"/>
  <img src="https://img.shields.io/badge/x86%20Assembly-NASM-a78bfa?style=flat-square&labelColor=0d0a16" alt="x86 Assembly"/>
  <img src="https://img.shields.io/badge/build-make-f472b6?style=flat-square&labelColor=0d0a16" alt="make"/>
  <img src="https://img.shields.io/badge/runs%20on-Linux-f472b6?style=flat-square&logo=linux&logoColor=white&labelColor=0d0a16" alt="Linux"/>
</p>

MiniOS is a small operating system written in C. It runs as a normal Linux program and models the parts every OS has to get right: a memory manager, a process table, a file system and a shell. The `boot/` folder goes a step further, with a real 16-bit x86 boot sector that a BIOS can load.

## How it fits together

```mermaid
flowchart LR
    main["main.c<br/>boot sequence"] --> mm["Memory manager<br/>64 KB heap"]
    main --> proc["Process manager<br/>process table"]
    main --> fs["File system<br/>./disk"]
    main --> sh["Shell process"]
    sh --> fs
    sh --> proc
    sh --> mm
```

On start-up `main.c` initialises the memory manager, the process manager and the file system, registers the shell as process 1, and hands control to the scheduler.

## What's inside

**Memory manager** (`src/mm`)
- A 64 KB static heap managed with a first-fit free list
- Blocks are split on allocation and 4-byte aligned
- Freed blocks merge with free neighbours, and double frees are detected and reported
- Status and dump views show how the heap is laid out

**Process manager** (`src/proc`)
- A process table for up to 10 processes, each with a PID, name and state (`READY`, `RUNNING`, `WAITING`, `TERMINATED`)
- A resource-allocation graph (10 processes × 10 resources) with request, assign and release
- Deadlock detection: a depth-first search looks for a cycle in the graph

**File system** (`src/fs`)
- Files live in memory and are mirrored to the `disk/` folder, so they survive a restart
- Create, read, edit, delete, rename, copy, move, search inside files, file info, and export
- Directories: `mkdir`, `rmdir`, `cd`

**Shell** (`src/shell`)
- A command loop with command history. Type `help` inside MiniOS to see every command.

**Boot sector** (`boot/`, experimental)
- `bootloader.asm` sets up the segment registers, prints a boot message through BIOS `int 0x10`, loads the next 20 sectors from disk with `int 0x13`, and jumps to them
- The `boot/Makefile` builds the C modules freestanding (`-ffreestanding -m32 -nostdlib`) and links them at `0x1000` with a custom linker script
- This part is still a work in progress

## Build and run

You need `gcc` and `make` on Linux (or WSL on Windows). `libnotify` is optional and only adds desktop pop-ups.

```bash
git clone https://github.com/nandani-9/MiniOS.git
cd MiniOS
make            # builds ./MiniOS and a standalone ./shell
./MiniOS
```

Files you create inside MiniOS are stored in `disk/`.

## Project layout

```
MiniOS/
├── src/
│   ├── main.c          boot sequence
│   ├── mm/             memory manager
│   ├── proc/           processes and deadlock detection
│   ├── fs/             file system
│   ├── shell/          shell and command history
│   └── utils/
├── boot/               x86 boot sector and freestanding build (experimental)
├── disk/               MiniOS's virtual disk
└── Makefile
```

## What's next

- Process scheduling: FCFS and Round Robin
- Threads
- Finish the bare-metal boot path so MiniOS boots in QEMU

## Team

This was a team project.
<!-- Add your teammates here, e.g.  - [Name](https://github.com/username): memory manager -->
