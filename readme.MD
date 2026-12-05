# yo_netwatch

A small Rust connectivity watcher with an eframe/egui desktop example. It checks whether a TCP connection to Google Public DNS (`8.8.8.8:53`) succeeds and sends a boolean only when the result changes.

This project started as a Rust experiment inspired by Flutter’s `connectivity_plus`: how can a desktop app react when TCP connectivity changes?

![yo_netwatch desktop example](./image.png)

## What it does

- Checks TCP reachability to `8.8.8.8:53` with a two-second connection timeout.
- Checks again every five seconds and reports only online/offline transitions through a channel.
- Includes an eframe/egui example that displays the latest status.

This is a simple reachability signal for that one endpoint. It does not measure general network quality, identify the cause of a failed connection, or monitor a service you choose.

## Try the desktop example

Install Rust and Cargo, then run the example from a clone:

```sh
git clone https://github.com/yogithesymbian/yo_netwatch.git
cd yo_netwatch
cargo run
```

The desktop app attempts outbound TCP connections to `8.8.8.8:53` while it is running. Network policies or firewalls may block this endpoint.

## Use the library

Add the crate to your application:

```sh
cargo add yo_netwatch
```

Start the watcher and read status transitions:

```rust
use yo_netwatch::start_network_watcher;

fn main() {
    let status_rx = start_network_watcher();

    loop {
        match status_rx.recv() {
            Ok(true) => println!("TCP connectivity check succeeded"),
            Ok(false) => println!("TCP connectivity check failed"),
            Err(_) => break, // The watcher has stopped.
        }
    }
}
```

The first status is sent after the first check. The watcher runs on a background thread and checks again every five seconds. Dropping the receiver stops the thread when a later status change makes its send fail; if the status remains unchanged, the watcher may continue checking.

## Requirements

Rust 1.85 or newer is required for Cargo's Rust 2024 edition support. This is an edition tooling requirement; the project's minimum supported Rust version (MSRV) has not been tested.

## Contributing

Issues and pull requests are welcome for improvements to the watcher, examples, documentation, and supported use cases. Please describe the change and how you verified it. Keep network checks limited to systems and endpoints you are authorized to monitor.

## License

This project is licensed under the MIT License. See [LICENSE](./LICENSE) for the complete license text.
