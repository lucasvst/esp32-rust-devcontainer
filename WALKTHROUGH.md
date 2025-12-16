# Walkthrough: Getting Started with your Rust ESP32 Environment

We've set up a state-of-the-art development environment using the official `espressif/idf-rust` Docker image. This ensures you have a reproducible build environment compatible with VS Code.

## 1. Initialize the Environment

1.  Open the Command Palette (`Cmd+Shift+P`).
2.  Run **"Dev Containers: Reopen in Container"**.
3.  Wait for the container to build and initialize. This might take a few minutes the first time as it downloads the image.

## 2. Verify the Installation (Inside Container)

Once the terminal in VS Code says "Dev Container: Rust ESP32", verify the tools are available:

```bash
rustc --version
cargo espflash --version
```

## 3. Build and Flash

### Connectivity Check
Plug in your ESP32.
- **Linux**: It should appear as `/dev/ttyUSB0` (or similar).
- **MacOS**: Docker for Mac often **cannot** pass USB devices to the container easily.

### Option A: Flash from Inside Container (Linux / Native Docker)
If you are on Linux or have valid USB passthrough:
```bash
cargo run
```
This command will compile the project and automatically use `espflash` to flash and monitor.

### Option B: Build in Container, Flash from Host (MacOS Recommended)
If the container cannot see your ESP32:

1.  **Build inside the container**:
    ```bash
    cargo build
    ```
2.  **Flash from your MacOS Terminal**:
    Open a terminal on your host machine (outside VS Code or a new local terminal), navigate to the project folder, and run:
    ```zsh
    # Install espflash on your Mac if you haven't already
    # cargo install cargo-espflash 
    
    # Flash the ELF file built by the container
    cargo espflash flash --monitor target/xtensa-esp32-espidf/debug/rust-esp32-app
    ```

## Project Structure
- `.devcontainer/`: Docker configuration using the official Espressif Rust image.
- `.cargo/config.toml`: Configures the runner (`espflash`) and linker (`ldproxy`).
- `src/main.rs`: A simple Hello World that logs to the serial port.
- `rust-toolchain.toml`: Pins the toolchain to the `esp` channel.
