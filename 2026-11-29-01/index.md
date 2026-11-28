---
title: "Learn Rust in 30 days: the free folder-tree plan"
---

# Learn Rust in 30 days: the free folder-tree plan

For CS students who know one language (Python, JS, C, Java) and want Rust without paying for a course. One folder a week. Every resource below is free.

## Install (10 minutes)
- **rustup** (https://www.rust-lang.org/tools/install). Linux/macOS/WSL: `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`. Windows: run `rustup-init.exe` from the same page (it may ask for the Visual Studio C++ Build Tools).
- Check with `cargo new hello && cd hello && cargo run`.
- The Rust Book works offline too: `rustup doc --book`.

## week-01-ownership/
- **The Rust Programming Language** (https://doc.rust-lang.org/book/): the official book, free online. The current version assumes Rust 1.98.0+ and the 2024 edition. Read chapters 1–4 (Getting Started, Guessing Game, Common Concepts, Understanding Ownership).
- **Rustlings** (https://rustlings.rust-lang.org/): small exercises that pair with the book. `cargo install rustlings`, then `rustlings init`. MIT licensed.
- Done when: you can explain why the borrow checker rejects your code.

## week-02-types/
- Book chapters 5, 6, 9, 10: structs, enums + pattern matching, error handling (`Result`, `?`), generics and traits.
- **Rust by Example** (https://doc.rust-lang.org/rust-by-example/): runnable examples for each idea. Keep it open next to the book.
- Done when: you handle errors without `.unwrap()` everywhere.

## week-03-tooling/
- Book chapters 7, 8, 11, 13: modules and crates, collections (`Vec`, `String`, `HashMap`), tests, iterators and closures.
- Finish Rustlings. Then try the **Exercism Rust track** (https://exercism.org/tracks/rust): 99 exercises, 100% free.
- Done when: `cargo test` is part of how you work.

## week-04-ship/
- Book chapter 12 builds a small command-line program. Then build your own CLI with **clap** (https://docs.rs/clap/latest/clap/), the Rust command-line argument parser (v4.6.10 when checked): `cargo add clap --features derive`.
- Project idea: a log or CSV summariser: `mytool stats access.log --top 10` that counts lines, groups by a field and prints the top N. Add tests and a README.
- Optional, the "rewrite the 5%" idea from **fast-anything** (https://github.com/EL4CTEO/fast-anything, MIT): profile a slow Python script, find the hot function and port only that to Rust with **PyO3** + **maturin** (https://pyo3.rs/): `pip install maturin`, `maturin init --bindings pyo3`, `maturin develop --release`, then import it from Python.

## Going further (free)
- **Comprehensive Rust** (https://google.github.io/comprehensive-rust/): Google's free Rust course (built by the Android team). Rust Fundamentals covers the first four course days.
- **100 Exercises to Learn Rust** (https://rust-exercises.com/100-exercises/) by Mainmatter: about 100 hands-on exercises, readable in the browser; a paperback is sold separately.

## Sources (checked 28 Nov 2026)
- https://www.rust-lang.org/tools/install
- https://doc.rust-lang.org/book/
- https://rustlings.rust-lang.org/
- https://doc.rust-lang.org/rust-by-example/
- https://exercism.org/tracks/rust
- https://docs.rs/clap/latest/clap/
- https://pyo3.rs/
- https://github.com/EL4CTEO/fast-anything
- https://google.github.io/comprehensive-rust/
- https://rust-exercises.com/100-exercises/

---

Found this useful? Follow [@souradip.sh](https://www.instagram.com/souradip.sh/) for one builder tool a day.
