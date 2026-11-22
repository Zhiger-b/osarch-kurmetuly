# Lab 6 — Live processes and memory pressure

Pair: Zhiger            Driver first half: Zhiger
Machine: Laptop on Linux
Date: 22.11.26

## 1. One Process, Three Tools

### 1.1 Windows Task Manager

**Process:** `python.exe`

| Parameter    | Value  |
| ------------ | ------ |
| PID          | N/A    |
| Memory usage | 13.6MB |
| CPU usage    | 0.8%   |

### 1.2 Windows Process Explorer

**Process:** `python.exe`

| Parameter     | Value   |
| ------------- | ------- |
| PID           | 6480    |
| Parent PID    | 9056    |
| Private Bytes | 16.124K |
| Working Set   | 23.288K |
| CPU usage     | <0.01   |

### 1.3 Linux htop

**Process:** `python3`

| Parameter             | Value |
| --------------------- | ----- |
| PID                   | 2215  |
| PPID                  | N/A   |
| VIRT                  | 25792 |
| RES                   | 18388 |
| SHR                   | 8616  |
| Current process state | S     |

## Evidence

- [evidence/htop.png](evidence/htop.png) — htop on ubuntu
- [evidence/task-manager.png](evidence/task-manager.png) — task manager on win11
- [evidence/process-explorer.png](evidence/process-explorer.png) — process explorer on win11
- [evidence/memory-pressure.txt](evidence/memory-pressure.txt) — memory pressure on ubuntu
- [evidence/kernel-log-extract.txt](evidence/kernel-log-extract.txt) — kernel logs (out of memory kill) on ubuntu