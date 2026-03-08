# E-Wallet System

A desktop digital wallet with an SFML graphical interface. Users can register, log in, send and request money, view balance and transaction history; admins can manage users and view system statistics.

## Features

- **User:** Register, login, send money, request money, view balance and transaction history, pending requests, change password, notifications, top recipients.
- **Admin:** List users, suspend/activate users, adjust balance, delete user, add user, edit username/password, view user transactions, all users’ balances, check if user is locked, unlock user, system bank balance.

Data is saved automatically to `wallet_data.dat` in the application’s working directory.

## Build

See **[BUILD.md](BUILD.md)** for step-by-step instructions (Linux, Windows with MinGW, and Visual Studio).

### Quick build with Make

**Requirements:** C++17 compiler, [SFML 2.5+](https://www.sfml-dev.org/) (graphics).

```bash
make
./WalletGUI    # or WalletGUI.exe on Windows
```

On Windows with a custom SFML path: `make SFML_DIR=C:/SFML`.

### Font

The GUI uses **Arial**. It loads `arial.ttf` from the current directory, then `C:/Windows/Fonts/arial.ttf` on Windows. Copy `arial.ttf` into the folder where you run the executable if needed.

### Run

Run the executable from the directory that contains (or should contain) `wallet_data.dat` and, if needed, `arial.ttf`.

## Project layout

| File                | Role |
|---------------------|------|
| `WalletGUI.cpp`     | Main entry point, SFML UI |
| `WalletSystem.cpp/h` | Core wallet logic, users, transactions, file I/O |
| `User.cpp/h`        | User account and auth |
| `Transaction.cpp/h` | Transaction model |
| `Utils.h`           | Validation and formatting |
| `HashUtils.h`       | Password hashing |

## License

Use and modify as you like.
