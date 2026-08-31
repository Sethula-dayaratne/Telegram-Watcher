# Telegram Watcher

A lightweight Windows desktop application for monitoring selected Telegram users and receiving instant desktop notifications when they send a new private message.

## Features

- Monitor selected Telegram users
- Windows desktop notifications
- Notification history
- Pause / resume monitoring
- System tray operation
- Start with Windows option
- Telegram phone-number authentication
- Telegram OTP verification
- Telegram 2FA/password support
- API ID and API Hash configuration
- Modern Windows 11-inspired interface
- Lightweight native Windows application
- Self-contained Windows x64 release

## Screenshots

_Add screenshots here._

## Requirements

- Windows 10 version 19041 or later
- Windows 11 recommended
- Telegram account
- Telegram API ID
- Telegram API Hash

## Telegram API Credentials

Telegram Watcher does not provide API credentials.

Each user must create their own Telegram API credentials through Telegram's official developer portal.

Your API ID and API Hash are stored locally on your computer and are not included with the application source code or public installer.

## Installation

Download the latest:

`TelegramWatcher-Setup.exe`

Run the installer and launch Telegram Watcher.

On the first launch, the application will ask for:

1. Telegram API ID
2. Telegram API Hash
3. Phone number
4. Verification code
5. Two-factor authentication password, if enabled

After successful authentication, you can add Telegram users to your watchlist.

## Configuration

User configuration is stored locally at:

`%LOCALAPPDATA%\TelegramWatcher\config.json`

Private configuration files are intentionally excluded from this repository.

## Building From Source

Clone the repository:

```powershell
git clone https://github.com/YOUR_USERNAME/TelegramWatcher.git
cd TelegramWatcher
