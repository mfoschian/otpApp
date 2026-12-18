# OTP Manager

OTP Manager is a Windows desktop application written in Rust that imports OTP tokens from Aegis backups and QR images, then displays them in a graphical interface with automatic updates.

The application is intended for local use on a single Windows installation.

## Features

- desktop graphical interface based on `egui`/`eframe`
- import of an encrypted Aegis JSON backup through a file-selection dialog
- import of an OTP code from a QR image containing an `otpauth://` URI
- direct import from the system clipboard using the QR icon button on the `Services` screen
- `Import` and `Password` buttons in the lower part of the `Services` screen
- deletion of the temporary file used for a QR read from the clipboard, whether import succeeds or fails
- Aegis master key decryption using `scrypt`
- Aegis database decryption using `AES-256-GCM`
- support for entries:
  - TOTP
  - HOTP
  - SHA1, SHA256, and SHA512
- display of name, issuer, and OTP code
- TOTP code updates every second
- circular indicator showing the remaining time before code rollover
- indicator color changes based on remaining time
- local encrypted vault storage
- application password storage in the Windows credential manager

## How it works

1. At startup, the application retrieves the password from the Windows credential manager.
2. If the password is not yet available, it asks the user to configure it.
3. It looks for the local vault at `~/.otp-vault`.
4. It decrypts the vault secrets and generates OTP codes.
5. From the `Services` panel, you can import an Aegis backup, select a QR OTP image, or read a QR directly from the clipboard using the QR icon button.

## Local vault

The local vault is stored in the user's home directory:

```text
<home>\.otp-vault
```

The file contains vault entries with individually encrypted secrets. Secret encryption uses `Argon2` to derive the key and `AES-256-GCM` to protect the token. The application password is saved in the Windows Credential Manager through `keyring`.

The `Password` button on the `Services` screen allows changing the application password.

## Import

- Once the application is running, the "Import" button lets you choose between an Aegis backup and a QR OTP image.
- On the `Services` screen, the first button at the bottom uses the QR icon to import an image directly from the system clipboard.
- Buttons are displayed horizontally at the bottom of the screen in the order `QR`, `Import`, `Password`.
- For Aegis, select the JSON file and enter the backup password.
- For a QR, select a PNG, JPEG, or BMP image containing a standard OTP URI (`otpauth://totp/...` or `otpauth://hotp/...`).
- To import from the clipboard, copy a QR image and use the QR icon button. The image is saved temporarily and removed after import or on error.
- Proprietary Microsoft Authenticator account-transfer QR codes that do not contain an `otpauth://` URI are not supported.
- Imported information is added to the currently loaded OTP services.
- The application vault is updated.

## Requirements

- Windows
- Rust toolchain with Cargo
- A recent Rust version compatible with the project dependencies
- An encrypted Aegis JSON backup or a standard OTP QR image

## Usage

1. Start OTP Manager.
2. Enter the application password on first launch.
3. On the `Services` screen, use the QR button to import directly from the clipboard, or use `Import` to choose `Aegis Backup` or `QR OTP Image`.
4. For an Aegis import, enter the password and select the JSON file. For a QR file import, select the image.
5. Consult the codes in the services list.
6. Use `Password` to change the application password.

## Security

- OTP keys are not transmitted over the network by this project.
- The local vault contains encrypted OTP secrets, but the application password is stored in the Windows Credential Manager.
- Protect the Windows system with a user account, password/PIN, and disk encryption.
- Do not share the original Aegis backup or the `.otp-vault` file.
- The project is intended for local and personal use and is not an independent security audit.
