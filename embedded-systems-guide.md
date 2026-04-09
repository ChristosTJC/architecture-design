# Embedded & Real-Time Systems Architecture Guide

## Platform Selection

```
What are the constraints?
├─ Hard real-time (< 10μs jitter) + minimal footprint?
│   └─ Bare-metal or RTOS (FreeRTOS, Zephyr, RT-Thread)
├─ Soft real-time + rich OS features (networking, filesystem, UI)?
│   └─ Embedded Linux (Yocto/Buildroot) + RT_PREEMPT
├─ Heavy compute (vision, ML) + some real-time needs?
│   └─ Linux + real-time co-processor (e.g., Cortex-M alongside Cortex-A)
└─ No real-time needs, connectivity-focused?
    └─ Embedded Linux (Yocto/Buildroot) or lightweight RTOS with networking stack
```

| Platform | Latency | Memory | Ecosystem | Best For |
|----------|---------|--------|-----------|---------|
| Bare-metal | < 1μs deterministic | KB-range | Minimal | Safety-critical, ultra-low power |
| RTOS (FreeRTOS/Zephyr) | < 10μs deterministic | KB-MB range | Growing (Zephyr) | Motor control, sensor fusion, IoT |
| Linux + RT_PREEMPT | < 100μs soft RT | MB-GB range | Full | Robotics, edge AI, gateways |
| Linux + RTOS co-processor | Hybrid | Split | Complex | RoboMaster, autonomous systems |

## Hardware Abstraction Layer (HAL)

```
Application Layer    → Business logic, state machines, algorithms
├── Service Layer    → Sensor fusion, communication managers, logging
├── HAL Layer        → Unified API for peripherals (GPIO, SPI, I2C, UART, ADC)
└── BSP Layer        → Board-specific pin mapping, clock config, memory layout
```

**Design rules:**
- HAL exposes **functional interfaces** (e.g., `imu_read()`) not register-level access
- BSP is the **only layer** that knows physical pin numbers and clock trees
- Swap BSP → new board; HAL and above unchanged
- Test application layer with mock HAL on host machine

## Real-Time Scheduling

| Strategy | Use When | Key Constraint |
|----------|---------|---------------|
| Rate Monotonic (RM) | Periodic tasks, static priorities | Liu & Layland bound: U ≤ n(2^(1/n)−1), ~69% for large n but higher for few tasks (e.g., 83% for 2 tasks). Always verify per-system. |
| Earliest Deadline First (EDF) | Dynamic priorities, higher utilization | More complex, risk of deadline miss cascade |
| SCHED_FIFO (Linux) | Soft real-time on Linux | Must set CPU affinity, isolate cores |
| Cyclic executive | Ultra-simple, bare-metal | Fixed time slots, inflexible |

**Priority inversion prevention:** Use priority inheritance mutexes. Never use `pthread_mutex_t` without `PTHREAD_PRIO_INHERIT` in RT context.

## Communication Protocol Selection

| Protocol | Speed | Distance | Topology | Best For |
|----------|-------|----------|----------|---------|
| SPI | 10+ Mbps | < 1m (board-level) | Master-slave | High-speed sensor data, displays |
| I2C | 100-400 Kbps | < 1m | Multi-master bus | Config, slow sensors, EEPROMs |
| UART | Up to 3 Mbps | < 15m | Point-to-point | Debug, simple device comm |
| CAN | 1 Mbps | < 40m (bus) | Multi-master bus | Automotive, robotics, industrial |
| DDS/ROS2 | Network speed | LAN/WAN | Pub-sub | Robotics, distributed systems |
| MQTT | Network speed | WAN | Broker-based pub-sub | IoT cloud connectivity |

## ROS2 Architecture Considerations

When project type involves ROS2/DDS (robotics, autonomous systems):

- **Executor model:** `SingleThreadedExecutor` (simple) vs `MultiThreadedExecutor` (throughput) vs `CallbackGroup` isolation (real-time safety — use `MutuallyExclusiveCallbackGroup` for timer+subscription separation)
- **QoS profiles:** Publisher/subscriber QoS must be compatible or messages are silently dropped. Use `rclcpp::SensorDataQoS` for sensor streams, `rclcpp::ServicesQoS` for service calls. For reliable command delivery, set `rclcpp::QoS(depth).reliable()` explicitly — there is no predefined `ReliableQoS` class.
- **Zero-copy:** Use `UniquePtr<msg>` + `publish(std::move(msg))` for intra-process; inter-process requires shared memory transport (Iceoryx)
- **Clock & time sync:** Use ROS2 clock abstraction (`rclcpp::Clock`), never `std::chrono::system_clock`. Sensor timestamps must use hardware time source.
- **MCU bridge:** CAN/UART bridge between Linux host and MCU co-processor — define message protocol, CRC, and watchdog heartbeat
- **Lifecycle nodes:** Use managed lifecycle (`rclcpp_lifecycle`) for deterministic startup/shutdown ordering
- **HIL/SIL testing:** Sim-to-real gap must be addressed: mock sensor nodes for SIL, hardware-in-the-loop for integration
- **Failsafe & degradation:** Define safe state for each actuator. Watchdog timer → safe state if control loop dies.

## Power Management

| Strategy | Power Savings | Complexity | Use When |
|----------|-------------|-----------|---------|
| Sleep modes (deep/light) | 10-1000x | Low | Battery-powered, periodic sensing |
| Duty cycling | Proportional | Medium | Radio, sensors (sample then sleep) |
| Clock gating | 2-5x per peripheral | Low | Unused peripherals |
| Dynamic voltage scaling | Proportional to V² | High | Variable workload intensity |

**Power budget template:**
```
Component        Active (mW)   Sleep (μW)   Duty Cycle   Avg (mW)
MCU              50            10           20%          10.01
Radio            120           5            5%           6.0
Sensors          30            2            10%          3.0
Total                                                    19.01
Battery (500mAh @ 3.3V) → ~87 hours runtime
```

## Safety Certification

| Standard | Domain | Levels |
|----------|--------|--------|
| IEC 61508 (SIL) | General industrial | SIL 1-4 |
| ISO 26262 (ASIL) | Automotive | ASIL A-D |
| DO-178C (DAL) | Aviation | DAL A-E |
| IEC 62304 | Medical devices | Class A-C |

**Architectural implications:** Redundancy (dual-channel), watchdog timers, memory protection (MPU), safe state definition, FMEA analysis, coding standards (MISRA C).

## Memory Management (No-Heap Patterns)

- **Static allocation**: All buffers sized at compile time (`std::array`, fixed pools)
- **Memory pools**: Pre-allocated typed pools with O(1) alloc/free
- **Ring buffers**: Lock-free producer-consumer for sensor data pipelines
- **Stack-only locals**: No `malloc` in hot paths; use `alloca` sparingly
- **Compile-time checks**: `static_assert` for buffer sizes, alignment

## OTA Updates

| Strategy | Rollback | Storage Cost | Downtime |
|----------|---------|-------------|---------|
| A/B partition | Instant (boot other slot) | 2x firmware size | Minimal (reboot) |
| Delta updates | Depends on backup | Small patches | Medium |
| In-place + backup | Copy-back on failure | 1.5x firmware size | Longer |

**Safety requirements:** Cryptographic signature verification, power-loss resilience (atomic commit), version rollback limit, staged rollout (canary devices first).
