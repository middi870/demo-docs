---
title: "My code with Rust Day 1 with ChatGPT"
date: "2024-01-15"
author: "You"
tags: ["meta", "guide"]
description: "A Starting Day for Project_Learn/ Day 1. Learning with ChatGPT"
---


===== PROJECT TREE =====
../../Project_Learn/rust/01_day/
├── 1.rs
├── 2.rs
├── 3.rs
├── 4.rs
├── 5.rs
├── 6
└── 6.rs

1 directory, 7 files

===== FILE CONTENTS =====

>>> ../../Project_Learn/rust/01_day/1.rs
-------------------------
fn main(){

let x  = 5;// immutable by default
let mut y = 0; // mutable variable
// NOTE y++ doesn't exist in rust. 
y += 1;    // i guess so
y = y + 1;
// I have never written rust in my life so this is my best assumption of how it works.
println!("{}", x);
println!("{}", y);
// I also dont know what a macro is.
}

>>> ../../Project_Learn/rust/01_day/2.rs
-------------------------
fn main(){
    let x = 5;
    let mut y = x ;
    y += 5;
    println!("{}", x);
    println!("{}", y);
}

>>> ../../Project_Learn/rust/01_day/3.rs
-------------------------
fn main() {
    let s1 = String::from("hello");
    let s2 = s1; //transfers the ownership.

    println!("{}", s2); // as s1 becomes invalid.
}

>>> ../../Project_Learn/rust/01_day/4.rs
-------------------------
fn main() {
    let s = String::from("Hello, World");
    let length = length(&s);
    println!("{}", length);
}

fn length(s: &String) -> usize {
    s.len()
}
/*
1️⃣ Explicit return (like C)
return s.len();

2️⃣ Implicit return (preferred style)
s.len()


Semicolon controls this behavior.

Semicolon = statement
No semicolon = expression returned

This is fundamental.

## What is usize?

usize = unsigned size integer.

It is:

Unsigned (no negative)

Platform dependent size

64-bit machine → 64 bits

32-bit machine → 32 bits

Used for:

Indexing

Lengths

Memory sizes

Why not i32?

Because sizes cannot be negative.

Is .len() default in Rust?

Yes.

It is a method defined on:

String

Vec

Slices

Arrays

It returns usize.

Now we evaluate your borrowing answers.What is usize?

usize = unsigned size integer.

It is:

Unsigned (no negative)

Platform dependent size

64-bit machine → 64 bits

32-bit machine → 32 bits

Used for:

Indexing

Lengths

Memory sizes

Why not i32?

Because sizes cannot be negative.

Is .len() default in Rust?

Yes.

It is a method defined on:

String

Vec

Slices

Arrays

It returns usize.

Now we evaluate your borrowing answers.
 */

>>> ../../Project_Learn/rust/01_day/5.rs
-------------------------
fn main() {
    let mut s = String::from("Hello");
    append_exclamation(& mut s);
    println!{"{}", s}; 
}
fn append_exclamation(s: &mut String) {
    s.push('!');
    // I dont know how to appen ! to a string
}

>>> ../../Project_Learn/rust/01_day/6.rs
-------------------------
fn main() {
    let mut s = String::from("Hello");
    add_suffix(&mut s);

    println!("{}", s);
}

fn add_suffix(s: & mut String) {
    s.push_str(" World");
}












---------------------
Day 1:
Here is how you should operate today to extract **maximum cognitive return per hour**.

---

# 🔎 Critical Adjustment: Don’t “Do” — Understand

You are not here to finish tasks.
You are here to build mental models.

So while executing Day 1, apply this strict protocol:

---

# 🦀 RUST — How To Study It Properly (4h)

## Phase 1 — Toolchain Verification (10 min)

Do NOT just run commands.

Understand:

* `rustc` = compiler
* `cargo` = build system + dependency manager + project orchestrator

You must know:

* Why Rust separates compiler from build system.
* Why Cargo exists at all.

If you cannot explain this tonight → gap.

---

## Phase 2 — Variables & Functions (Before Coding)

When you see:

```rust
let x = 5;
let mut y = 10;
```

You must ask:

* Why is immutability default?
* What problem does this prevent?
* What happens at compile time vs runtime?

When you write:

```rust
fn add(a: i32, b: i32) -> i32
```

You must understand:

* Why types are mandatory.
* Why return type is explicit.
* Why no implicit return via keyword (last expression rule).

---

## Phase 3 — Ownership (Most Important)

Do NOT rush this.

When you see:

```rust
let s2 = s1;
```

You must think:

* What is stored on stack?
* What is stored on heap?
* What exactly moves?
* Why does Rust invalidate `s1`?

When you fix with borrowing:

```rust
fn print_string(s: &String)
```

You must understand:

* What is `&` at memory level?
* What is being passed?
* Why no copy occurs?
* Why double free is impossible?

If ownership is fuzzy → Day 1 failed.

---

# 🐍 PYTHON ML — How To Do It Correctly (2h)

You are not learning NumPy syntax.
You are learning vectorized computation.

When you do:

```python
a + b
```

You must know:

* Is this Python loop?
* Is this C under the hood?
* Why faster than for-loop?
* What is broadcasting rule mathematically?

When you do:

```python
np.dot(m1, m2)
```

You must know:

* Matrix multiplication rule (row × column)
* Shape compatibility
* Time complexity

If you cannot predict shapes before running → weak.

---

# 🛠 CLI Calculator — Don’t Treat As Toy

This is about:

* Parsing
* Type conversion
* Pattern matching
* Control flow safety

You must understand:

```rust
let args: Vec<String> = env::args().collect();
```

Questions you should be able to answer:

* What is an iterator?
* What does `.collect()` do?
* Why `Vec<String>`?
* What does `.parse().unwrap()` do?
* Why is `unwrap()` dangerous?

If you copy this blindly → useless.

---

# 🔬 What I Expect Tonight

Not just hours.

I expect conceptual answers to:

1. Why Rust prevents double free.
2. Difference between move and borrow.
3. Why vectorization is faster.
4. What broadcasting rule is.
5. Why `unwrap()` is unsafe in production.

If you report hours but cannot explain these → redo Day 1.

---

You execute.

Tonight, report with:

* Hours
* What confused you
* Where ownership broke your intuition
* One thing you understood deeply

No fluff.

Proceed.
