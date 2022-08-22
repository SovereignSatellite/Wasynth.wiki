## Prelude

This page documents how to create a basic "Hello, World" program in Rust then run it as a Lua script. The example will cover the essentials for building more complex software too.

## Writing the Rust

To start, we navigate to our development directory and create a project named `hello-world`.

```sh
cargo new hello-world
```

The default template code should now be present in `src/main.rs`:

```rust
fn main() {
	println!("Hello, world!");
}
```

As we'll be compiling without WASI, built-in IO will not work, and it's up to the host to implement it. The easiest way to do this is declaring an external `print_char` function, as well as a helper `println` function.

```rust
extern "C" {
	fn print_char(c: u8);
}

fn println(data: &str) {
	for &c in data.as_bytes() {
		unsafe { print_char(c) }
	}

	unsafe { print_char(b'\n') }
}
```

We opt to print individual characters because they are passed by value to the host, as opposed to pointers or references which require the host to read the module's memory.

Now our `println!` call can be replaced with `println` (our new function) and we can get to compiling the code.

## Writing the Wasm

We now need to install the appropriate target to compile the Rust code. `wasm32-unknown-unknown` is the recommended target, as it is the most tested. 64-bit and WASI may work, but some tweaking and host setup might be necessary.

```sh
rustup target install wasm32-unknown-unknown
```

After installing our target, we can just call `cargo` to build the binary with it. As a rule for larger software, we should compile with optimizations on (`--release` or `-C opt-level=2`), as too many local variables can quickly make our Lua fail to compile.

```sh
cargo build --target wasm32-unknown-unknown
```

Looking in the `target/wasm32-unknown-unknown/debug` directory, we find `hello-world.wasm`, and we're now ready to generate some Lua.

## Running the Code

With the translation tool—either `wasm2luajit` or `wasm2luau`—it is now possible to get a Lua library out of our Wasm file. Note that for brevity `wasm2luajit` will be used in the examples.

```sh
# Note that Windows may pipe the output as UTF-16.
# In this case, you'll need to fix the encoding yourself.
wasm2luajit hello-world.wasm > hello-world.lua
```

Even though our program is a binary, the resulting code is a Lua module. To actually run it it needs to be required externally and called.

The last lines in the module reveal what Wasm expects to import and export. In this case, it's clear that a function called `main` is being exported, and that a function called `print_char` is being imported.

For the module to run, the imported function must be provided by the host.

```lua
-- We take a `u8` from Rust, which is just a number for Lua.
-- In this case, it's a UTF-8 byte, so we convert it to a char before writing it.
local function print_char(c)
	local what = string.char(c)

	io.write(what)
end
```

Now the module can be required with a simple environment and run by calling `main`.

```lua
local wasm = { env = { func_list = { print_char = print_char } } }
local hello_world = require('hello-world')(wasm)

-- The arguments here represent `argc` and `argv`.
hello_world.func_list.main(0, 0)
```
