---
order: 5
icon: .assets/external-rust-is-a-multi-paradigm-system-1798800500207.png
cover: https://picsum.photos/seed/lzpmofgr/1800/1200
---
### 2 Methods to create -

1. using rustc

```rust
rustc hello.rs --edition 2024
```

2. using **cargo**

- commands

```rust
# build new cargo
cargo new hello_cargo

#check cargo before compiling
cargo check

# to run
cargo run
```

# Guessing Game

- use ***std::io -&gt; standard library for input and output***

### ***creating variables***

```rust
let mut guess = String::new();
```

- let =&gt;Used to declare a variable.
- mut =&gt; in rust variables are ***immutable*** by default i.e. once u assign them u cannot change it
- But u can make it mutable by using varable mut
- guess =&gt; variable name 
- String::new =&gt; this creates new empty string

### **Taking user input**

```rust
io::stdin()
    .read_line(&mut guess)
    .expect("Failed to read line");
```

-  `.read_line(&mut guess)` This reads the line entered by the user.
- &amp;mut guess -&gt; means we are allowing `read_line()` to modify our `guess` variable.
- `.expect("Failed to read line”)`-&gt;This handles a possible error.
-
