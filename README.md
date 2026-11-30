<a id="readme-top"></a>

# CSE233 Lab 5: Process Management, Linker and Loader

Operating Systems (CSE233), Alamein International University.
Assignment 2: *Basic forks and C Style Development*.

<details>
<summary>Table of Contents</summary>

1. [About The Project](#about-the-project)
2. [Built With](#built-with)
3. [Getting Started](#getting-started)
4. [Usage](#usage)
5. [Project Structure](#project-structure)
6. [License](#license)
7. [Contact](#contact)

</details>

## About The Project

This repository contains the code examples from Lab 5 together with written
explanations of what each one does, and of the roles of the **linker** and the
**loader**. It covers:

* Creating processes with `fork()` (`process_creation.c`)
* Starting, stopping, pausing and resuming processes from the shell
  (`process_commands.sh`)
* Linking two C files into one program (`file1.c`, `file2.c`)
* Inspecting dynamic libraries with `ldd` (`simple_program.c`)

All written answers are in [`answers.txt`](answers.txt).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Built With

* C (GCC)
* GNU Make
* Bash

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Getting Started

### Prerequisites

A Linux environment (native, VM or WSL) with GCC and Make:

```sh
sudo apt install gcc make
```

### Installation

```sh
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
cd YOUR_REPO
make
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Usage

| Command | What it does |
|---|---|
| `make` | Compiles all three programs |
| `make run` | Compiles and runs everything, including `ldd simple_program` |
| `make clean` | Removes the compiled binaries |
| `./process_commands.sh` | Demo of `&`, `jobs`, `ps`, `kill`, `kill -STOP`, `kill -CONT` |

Example output of `./process_creation`:

```
This is the parent process. PID: 120
This is the child process. PID: 121
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Project Structure

```
.
├── process_creation.c    # Exercise 1: fork()
├── process_commands.sh   # Exercises 2-4: background / kill / STOP / CONT
├── file1.c, file2.c      # Exercise 5: linker demo
├── simple_program.c      # Exercise 6: loader demo (ldd)
├── Makefile
├── answers.txt           # written answers (linker, loader, code explanations)
├── LICENSE
└── README.md
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## License

Distributed under the MIT License. See `LICENSE` for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contact

Saja Ayman - sajaaymaan@gmail.com

Project Link: https://github.com/YOUR_USERNAME/YOUR_REPO

<p align="right">(<a href="#readme-top">back to top</a>)</p>
