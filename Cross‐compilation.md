It is useful if you run Freedit on an ARM server (such as a router) with limited CPU and memory (less that ~3Gb) resources.

## Build with cross

[cross](https://crates.io/crates/cross) - is the simplest way to deploy an environment using its built-in containers:

``` bash
cargo install cross --git https://github.com/cross-rs/cross
```

Enter the project directory and reset the existing cache there:

``` bash
cd /path/to/freedit
cargo clean
```

Then, run compilation with the `cross` command instead of `cargo`:

```
cross build --release --target armv7-unknown-linux-gnueabihf
```
* replace `armv7-unknown-linux-gnueabihf` with your server arch
* copy `target/armv7-unknown-linux-gnueabihf/release/freedit` bin to server (it's usually `/usr/local/bin/freedit`, to run it with [systemd](systemd))
* give executive permission to the copied binary: `chmod +x /path/to/freedit`
