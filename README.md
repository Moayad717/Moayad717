# Moayad (Aiko)

systems person. i like the layer where software meets the machine and the machine fights back.

mostly the Linux kernel, eBPF and Rust. half the time i'm figuring out how a system works, the other half how it breaks and how to stop that.

---

## what i do

**Systems & Security Engineer**
`Linux kernel` `memory management` `eBPF` `runtime security` `isolation` `Rust`

---

## research

### [Tell the Kernel, Don't Bypass It](https://github.com/Moayad717/tell-the-kernel)
my master's thesis, done with Yousef R. Younis. give an LLM a bit less memory than it needs and it doesn't slow down a little, it falls off a cliff. miss 16 to 19% and about 95% of the speed is gone, because Linux keeps throwing away exactly what the model needs next.

the fix isn't going around the kernel, it's talking to it. lock the right parts, say which layer is next and which one is done, and you get **2.7 to 3.1 times stock speed on six models** with the same output.

inside: an eBPF recorder in Rust, llama.cpp patches, a Rust kernel module, and the data, including the ideas that didn't work. paper submitted to the Journal of Systems Architecture.

### Compilers and constant-time crypto
what happens to carefully written crypto code after the compiler is done with it. repo coming soon.

<!-- PLACEHOLDER: copy this block for each new research repo, then move it out of the comment

### [Repo name](https://github.com/Moayad717/repo-name)
one or two lines: the question, then what you found.

-->

---

## stuff i've built

### BitBite
an IoT feeding platform for horse farms, piloted on a real farm. ESP32 firmware in C++, a Linux hub that keeps working offline, and a cloud side, both in Rust. updates are signed and checked on the device, so it doesn't have to trust the cloud. real animals, real hunger, zero room for "works on my desk." private code, so no link.

### [OpenWrt gateway](https://github.com/Moayad717/MY-Smart-Bridge-Router)
a custom OpenWrt build on a Raspberry Pi, turned into a pocket-sized VPN router with its own web UI. senior project, also with Yousef.

### [Nushell #17847](https://github.com/nushell/nushell/pull/17847)
merged fix for a silent data-loss bug in `rm`. shipped in v0.112.0.

---

## stack

`Rust` `C` `C++` `Python` `Go` `Linux` `eBPF` `QEMU` `ESP32` `FreeRTOS`

---

## find me

[LinkedIn](https://www.linkedin.com/in/moayad-salloum) | [ORCID](https://orcid.org/0009-0000-0800-512X)
