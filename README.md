# PyTorch Ninja Build Times

This repo looks at how long it takes to build PyTorch from source on a
powerful gaming desktop (not a server machine).

It specifically looks at file level compilation metrics to identify the biggest offenders

Artifacts:
- ninja_tasks_sorted.txt
- ninja_trace.json (load in chrome://tracing)
- ninja_build_logs.zip (.ninja_log + .ninja_deps + trace)


System info (from `neofetch`):
- OS: Pop!_OS 24.04 LTS x86_64
- Host: MS-7E51 1.0
- Kernel: 6.18.7-76061807-generic
- Uptime: 8 days, 17 hours, 24 mins
- Packages: 2784 (dpkg), 21 (flatpak)
- Shell: bash 5.2.21
- Resolution: 3840x2160
- DE: COSMIC
- Theme: adw-gtk3-dark [GTK3]
- Icons: Cosmic [GTK3]
- Terminal: node
- CPU: AMD Ryzen 7 9800X3D (16) @ 5.271GHz
- GPU: NVIDIA GeForce RTX 4090
- GPU: AMD ATI 71:00.0 Device 13c0
- Memory: 7580MiB / 61831MiB
