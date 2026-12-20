# Aarav Singh

B.Tech in Computer Science and Engineering at VIT Chennai · [aaravsingh.online ↗](https://aaravsingh.online)

I like working on problems where a mathematical model meets real hardware. I also run a Linux server for containerised applications and local language models.

## Selected work

### ELSA-X · Motion control

I built ESP32-based systems for thrust vectoring and motion control, including experiments with Stewart platforms. ELSA-X took **first place at both the district and regional DST competitions**.

<details>
<summary>How the control loop works</summary>

```text
Target ──▶ PID controller ──▶ Actuators ──▶ Motion
                 ▲                            │
                 └──── Kalman filter ◀── IMU ◀┘
```

A Kalman filter estimates motion from noisy IMU readings. The PID controller compares that estimate with the target and adjusts the actuator commands. I wrote the control software and graphical interfaces in Java and Python.

</details>

### QSecure 2.0 · Key establishment

I built a benchmark for X25519, ML-KEM-768 and a software simulation of BB84. I measured how long each took to establish a shared key and how many bytes the two parties exchanged.

<details>
<summary>What the benchmark compares</summary>

| Approach | Implementation |
| --- | --- |
| Classical | X25519 key agreement |
| Post-quantum | ML-KEM-768 key encapsulation |
| Quantum simulation | BB84 with Cascade error reconciliation and Toeplitz privacy amplification |

BB84 runs entirely in software. The framework also supports authenticated encryption with AES-256-GCM.

</details>

### EdgeFusion · Distributed computing

I used Mars terrain datasets to study distributed computing for autonomous systems. I monitored resource usage alongside real-time telemetry. The system used WebSockets and UDP.

## Currently building

I’m building **ProofPass** so students can store and share credentials signed by their institutions. Verifiers will be able to check the signature and use a blockchain registry to confirm the issuer and credential status.

## Toolkit

| Area | Tools |
| --- | --- |
| Languages | Python, C, C++, Java, JavaScript, MATLAB, SQL |
| Web | Flask, React, Next.js, REST APIs, WebSockets |
| Embedded systems | ESP32, Raspberry Pi, IMUs |
| Self-hosting | Linux, Docker, Nginx, Caddy, Tailscale, systemd, Ollama |

I’m currently learning Rust and R.
