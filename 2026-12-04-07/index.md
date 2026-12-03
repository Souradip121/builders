---
title: "6 interview concepts explained like you're 5"
---

# 6 interview concepts explained like you're 5

Analogy first, exact definition second. For each: the ELI5, the 2-sentence answer to say in an interview, and a free official reference.

## 1. Process vs thread
- **Say it:** "A process is a running program with its own address space. Threads live inside a process and share its memory, but each has its own stack and registers, so switching threads is cheaper and they must synchronise shared data."
- **Read:** OSTEP ch. 4 Processes (https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-intro.pdf), ch. 26 Concurrency (https://pages.cs.wisc.edu/~remzi/OSTEP/threads-intro.pdf).

## 2. Deadlock
- **Say it:** "A deadlock is when threads each hold a resource and wait for one held by another, in a cycle, so none progress. It needs mutual exclusion, hold-and-wait, no preemption and circular wait; break any one, e.g. by always taking locks in a fixed order."
- **Read:** OSTEP ch. 32 Common Concurrency Problems (https://pages.cs.wisc.edu/~remzi/OSTEP/threads-bugs.pdf).

## 3. Database index
- **Say it:** "An index is a separate data structure that lets the database find rows without scanning the whole table; PostgreSQL's default is a B-tree. It speeds up reads but costs storage and slows writes, since every insert or update must update the index too."
- **Read:** https://www.postgresql.org/docs/current/indexes-intro.html

## 4. ACID
- **Say it:** "ACID is Atomicity, Consistency, Isolation and Durability: a transaction happens fully or not at all, keeps the data valid, isn't disturbed by concurrent transactions, and survives a crash once committed. A bank transfer is the classic example."
- **Read:** https://www.postgresql.org/docs/current/tutorial-transactions.html and the glossary (https://www.postgresql.org/docs/current/glossary.html).

## 5. TCP vs UDP
- **Say it:** "TCP sets up a connection and gives reliable, ordered delivery with retransmission and flow control. UDP is connectionless with no delivery guarantee, so it's lighter and suits real-time traffic like calls, games and most DNS queries."
- **Read:** RFC 9293 TCP (https://www.rfc-editor.org/rfc/rfc9293), RFC 768 UDP (https://www.rfc-editor.org/rfc/rfc768).

## 6. Typing a URL
- **Say it:** "The browser resolves the domain to an IP through DNS, opens a TCP connection (plus TLS for HTTPS) and sends an HTTP request. The server responds with HTML, and the browser fetches the other resources and renders the page."
- **Read:** MDN, How the web works (https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Web_standards/How_the_web_works).

## Practice questions
1. Why is a thread switch cheaper than a process switch?
2. Give a real deadlock in code and two ways to prevent it.
3. When would an index make a query slower overall?
4. Which ACID property does a write-ahead log help guarantee?
5. Why does a video call often use UDP?
6. What changes in the URL flow when the DNS answer is cached?

## Sources (checked 3 Dec 2026)
- https://pages.cs.wisc.edu/~remzi/OSTEP/
- https://www.postgresql.org/docs/current/indexes-intro.html
- https://www.postgresql.org/docs/current/sql-createindex.html
- https://www.postgresql.org/docs/current/glossary.html
- https://www.rfc-editor.org/rfc/rfc9293
- https://www.rfc-editor.org/rfc/rfc768
- https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Web_standards/How_the_web_works

---

Found this useful? Follow [@souradip.sh](https://www.instagram.com/souradip.sh/) for one builder tool a day.
