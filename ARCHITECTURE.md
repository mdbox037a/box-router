# box-router architecture planning

This document should only ever be human-written, but it will be used to maintain system design planning between both human and agent developers.

## quick project narrative

The box-router project is designed to be a linux networking, programming, and packaging learning project. However, the aim is to produce a toolset that can configure and ubuntu server node to operate core networking services in production.

## core networking services

- routing
- switching
- firewall
- DNS
- DHCP
- PXE booting connected clients

## rough principles

For the moment, we are not writing any fundamentally new tools. We will be using Linux kernel and userspace tools, packages, and datastructures to implement the networking here, but with various CLI, systemd service, and web UI wrappers that make using these elements easier. There will also be the side benefit of forcing Matt to engage more direclty with these primitives in order to learn them better.
