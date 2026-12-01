---
title: "Build your own X: 5 projects that impress interviewers"
---

# Build your own X: 5 projects that impress interviewers

To-do, weather and clone apps all look the same on a resume. Rebuilding a tool you already use (a shell, Git, Redis, an HTTP server, a language) shows you understand how software actually works, and it gives you something real to talk about in OS, networking and data-structure rounds. Every guide below is free to read online (checked 1 Dec 2026).

## 1. Your own shell (C)
**Tutorial - Write a Shell in C**: https://brennan.io/2015/01/16/write-a-shell-in-c/
- Builds `lsh`, a tiny Unix shell: read a line, split it, run it with `fork()`, `execvp()` and `waitpid()`.
- Builtins `cd`, `help`, `exit`, and why `cd` must run inside the shell itself.
- Interview link: processes, fork/exec, parent and child.
- Next steps after it: add pipes and `>` redirection (the tutorial leaves them out on purpose). The article is CC BY-SA 4.0; write your own code, don't submit it as coursework.

## 2. Your own Git (Python)
**Write yourself a Git (wyag)**: https://wyag.thb.lt/
- Python 3.10+, standard library only, 983 lines.
- 15 commands: init, hash-object, cat-file, log, ls-tree, checkout, show-ref, tag, rev-parse, ls-files, check-ignore, status, rm, add, commit.
- Interview link: hashing, content-addressed storage, trees and graphs (commits form a graph).
- Licence: article CC BY-NC-SA 4.0, code GPL-3.0.

## 3. Your own Redis (C/C++)
**Build Your Own Redis with C/C++**: https://build-your-own.org/redis/
- "The full book is free in web version" (ebook/paperback optional and paid).
- 14 chapters: socket programming, TCP server and client, event loop, hashtables, sorted set, cache expiration with TTL, and more.
- Interview link: hash maps under the hood, non-blocking I/O, caching.

## 4. Your own HTTP server (C)
**Beej's Guide to Network Programming**: https://beej.us/guide/bgnet/
- Free to read online (HTML and PDF); print edition is optional.
- Covers `getaddrinfo()`, `socket()`, `bind()`, `listen()`, `accept()`, `send()/recv()`, stream (TCP) vs datagram (UDP) sockets and `poll()`.
- How to turn it into a project: start from the guide's simple stream server, then parse a `GET / HTTP/1.0` request yourself and serve files from a folder.
- Interview link: TCP vs UDP, ports, "what happens when you type a URL".

## 5. Your own interpreter (Java, then C)
**Crafting Interpreters**: https://craftinginterpreters.com/
- "Read the whole book for free. Really." Print (640 pages) and ebooks are paid.
- You build the Lox language twice: jlox (a tree-walk interpreter in Java), then clox (a bytecode VM in C).
- Interview link: parsing, recursion, trees, hash tables, memory management.

## Find more: the index
**build-your-own-x**: https://github.com/codecrafters-io/build-your-own-x
- About 566K stars, CC0 licence. Tutorials to rebuild Git, shells, web servers, databases, programming languages and more, in many languages.
- The repo is run by CodeCrafters, whose own guided challenges are a separate product; everything above is free.

## How to make it count
1. One project at a time, in a language you already know (or the one the guide uses).
2. Type the code, don't paste it. Then add one feature the guide doesn't have.
3. Push it to GitHub with a README: what you built, one diagram, one bug you hit and how you fixed it.
4. Practise a 2-minute explanation: "I rebuilt X. Here's how Y works inside."

## Sources (checked 1 Dec 2026)
- https://brennan.io/2015/01/16/write-a-shell-in-c/
- https://wyag.thb.lt/
- https://build-your-own.org/redis/
- https://beej.us/guide/bgnet/
- https://craftinginterpreters.com/
- https://craftinginterpreters.com/introduction.html
- https://github.com/codecrafters-io/build-your-own-x

---

Found this useful? Follow [@souradip.sh](https://www.instagram.com/souradip.sh/) for one builder tool a day.
