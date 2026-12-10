# Bitchat Windows

**Status: Working prototype** · [Repository](https://github.com/zakkeasterbrook/bitchat-windows) · C# / .NET 8 · MIT · Evidence: public repo

A lightweight, serverless chat client for Windows that runs over a local network using UDP broadcast: no accounts, no central server. Inspired by the open-source Bitchat project for iOS and macOS.

```mermaid
flowchart LR
  A[Client A] -- UDP broadcast --> LAN((Local network))
  B[Client B] -- UDP broadcast --> LAN
  C[Client C] -- UDP broadcast --> LAN
```

Scope: LAN only, no internet routing.
