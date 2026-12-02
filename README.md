

# Pagani

**Pagani** is the release line for the OnePlus 13T family. It ships in two variants that share one codebase and differ only in target device and region.

## Builds

| Build | Devices | Region | Relationship |
| --- | --- | --- | --- |
| `pagani` | OnePlus 13T / 13Ts | Global | Base release |
| `paganic` | OnePlus 13T | China (CN) | CN release of `pagani` |

`pagani` covers the full 13T family (13T and 13Ts). `paganic` is the China-only release and targets the 13T alone.

## Variant naming

pagani   -> OnePlus 13T / 13Ts   (global, base line)
paganic  -> OnePlus 13T          (CN release of pagani)


The trailing `c` in `paganic` stands for **China**. `paganic` is the CN release of `pagani`.

## Choosing a build

| Your device | Region | Build |
| --- | --- | --- |
| OnePlus 13T | China | `paganic` |
| OnePlus 13T | Any other region | `pagani` |
| OnePlus 13Ts | Any region | `pagani` |

## Notes

- Both variants come from the same source tree; `paganic` only carries the China-specific configuration and device target.
- Flash a build only on the devices it lists. `paganic` is 13T only, even though it is derived from `pagani`.

## 中文速览

- `pagani`：OnePlus 13T / 13Ts 的发布线。
- `paganic`：`pagani` 的 CN（中国）发布版，仅对应 OnePlus 13T；后缀 `c` 即 China。
- 两者同源，区别只在目标机型和区域配置。
