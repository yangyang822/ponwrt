# PonWrt local fixes carried by this fork

This fork adds a small, self-contained patch stack on top of PonWrt
SNAPSHOT for the FiberHome HG5382A (Airoha AN7581). Keep this file in
sync whenever a patch is added or removed, so a future upgrade can be
rebased without guessing.

## Kernel (target/linux/airoha/patches-6.18)

| Patch | Purpose |
| --- | --- |
| `9995-net-airoha-Keep-UPDMEM-egress-MAC-in-sync-for-offloaded-IPv6.patch` | Refresh the shared PPE UPDMEM egress MAC when an IPv6 5-tuple flow is offloaded. Fixes IPv6 downloads stalling at a few hundred KB with `flow_offloading_hw=1`. Only valid for a single routed IPv6 egress MAC (current HG5382A topology). |
| `9996-i2c-mt7621-treat-missing-reset-control-as-optional.patch` | Do not log `I2C reset failed!` when the AN7581 i2c0 node has no reset control. |
| `9997-net-phy-mediatek-an7581-do-not-fail-without-gbe-led-pinctrl.patch` | Do not log `Failed to setup PHY LED pinctrl` for boards that leave the PHY LED pins unrouted. |

## Kernel config / device tree (an7581)

* `an7581/config-6.18`: `CONFIG_CPU_THERMAL=y` so `cpufreq-dt` registers a
  cpufreq cooling device.
* `dts/an7581.dtsi`: thermal zones now use `passive` trips at 85 C (and
  100 C on the CPU sensor zone) with 500 ms passive polling, plus a
  critical trip at 120 C on both the CPU and CPU-die sensors. `step_wise`
  ignores `hot` trips, so the previous 95 C `hot` trip never throttled.

## procd (package/system/procd/patches)

| Patch | Purpose |
| --- | --- |
| `100-watchdog-default-timeout-25s.patch` | Default watchdog timeout 30s -> 25s. The EN7581 watchdog is a 32-bit counter at 150 MHz (max ~28.6s), so 30s was rejected and the watchdog stayed disabled. |
