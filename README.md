# Redis-Inspired In-Memory Database (Go)

A Redis-compatible in-memory key-value database built from scratch in Go, focused on understanding database internals — data storage, retrieval, serialization, and persistence.

## Status

🚧 **Work in progress** — core server, RESP protocol, and command handling are being built out; AOF persistence is in progress.

## Overview

This project is a learning-focused implementation of a Redis-like server. It aims to cover:

- A custom RESP (Redis Serialization Protocol) parser and serializer
- A TCP server with command routing
- Core commands: PING, SET, GET, HSET, HGET
- Thread-safe in-memory data structures using Go maps and `sync.RWMutex`
- Append-Only File (AOF) persistence with command replay on startup

Any Redis client can connect to the server, since it speaks the same protocol.

## Tech Stack

Go · TCP Networking · RESP Protocol · Concurrency (`sync.RWMutex`) · File I/O · Data Structures

## Notes

This is an educational project — the goal is clarity and understanding of database internals, not production readiness.