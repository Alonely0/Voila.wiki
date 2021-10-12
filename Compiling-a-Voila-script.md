Even though Voila scripts are interpreted, it's possible to compile them in a single binary, so you can quickly deploy them in multiple (virtual) machines, containers, etc. It's as easy as passing `--compile` to the CLI tool. After compiling your script, you'll find your binary in your local directory, named `compiled_voila`.

Note that you'll need these dependencies:
* [Git](https://git-scm.com/): Necessary to download the source.
* [Cargo nightly](https://www.rust-lang.org/tools/install): Rust compiler with nightly features enabled

***Disclaimer: It's not a real compiler, but the interpreter embedded with the AST (your code) in a separated binary, but for practical purposes it doesn't matter.***