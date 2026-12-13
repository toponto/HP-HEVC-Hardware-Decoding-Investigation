# HEVC hardware decoding unavailable on HP ProDesk 4 SFF G1i

**Technical case report | 13 December 2026 | Single-system observation**

## Executive summary
An HP ProDesk 4 SFF G1i (9H7T4ET#UUG) with an Intel Core Ultra 5 235 fails to decode a valid HEVC Main 4K stream using FFmpeg Quick Sync Video (QSV) on two successive Intel driver versions, 32.0.101.9175 and 32.0.101.9261. Software decoding of the same sample succeeds. Intel lists hardware HEVC encoding and decoding as supported for this processor. An experimental debugger-assisted run provides evidence of hardware decoding capacity, but it is not a supported or maintainable fix. The cause of the stock-driver failure remains unconfirmed. We request an official explanation and a supported resolution.

## Test environment
- HP ProDesk 4 SFF G1i Desktop AI PC; SKU 9H7T4ET#UUG (owner-reported).
- Intel Core Ultra 5 235; integrated Intel Graphics; PCI ID 8086:7D67.
- Windows 11; FFmpeg build with libvpl and D3D11VA; oneVPL/MFX API 2.17.
- Test sample: HEVC Main, 8-bit 4:2:0, 3840 × 2160, 25 fps, 30 s, approximately 12.45 Mb/s; generated with libx265. Original video not included.
- Use case: Blue Iris video surveillance, direct-to-disk recording and substreams. The application-specific workload was not benchmarked in this report.

## Stock-driver reproduction
Use an equivalent local HEVC Main 4K sample and an FFmpeg build with oneVPL support. These are normal diagnostic commands, without a debugger or driver modification:

```powershell
ffmpeg -hide_banner -loglevel verbose -hwaccel qsv -hwaccel_output_format qsv -c:v hevc_qsv -i "test_hevc_4k.mp4" -an -frames:v 100 -f null NUL
ffmpeg -hide_banner -loglevel error -stats -hwaccel none -c:v hevc -i "test_hevc_4k.mp4" -an -frames:v 100 -f null NUL
```

Expected: 100 decoded frames. Actual QSV result: successful D3D11VA/MFX session initialization, followed by `Error querying IO surface: unsupported (-3)` (`MFX_ERR_UNSUPPORTED`, reported at the surface-requirements query). This is followed by additional errors and zero decoded frames.

| Observation | 9175 | 9261 |
|---|---:|---:|
| MFX API | 2.17 | 2.17 |
| QSV decoded frames | 0 | 0 |
| Reported decode errors | 25 | 25 |
| Input packets read | 750 | 750 |
| Exit code | 69 | 69 |
| Concurrent experimental workload | Yes | No |

Software control on the original driver: 100 frames in 0.51 s (7.82× real time). No error was displayed. The updated-driver run eliminates the earlier experimental workload as a necessary condition for reproducing the failure. It does not exclude every possible resource or configuration issue. Driver versions and installation sequence are owner-reported; logs do not themselves print the driver version. Authenticode checks of ten Intel modules before the update reported valid signatures; this verifies disk signatures, not process memory.

## Experimental workload (not a production solution)
A separate, debugger-assisted experiment on the earlier driver ran four nominal 4K HEVC streams at 25 fps each. The console excerpt showed 1.0× real-time speed and 567,920 frames on the reported reference stream at 6 h 18 min. The monitor recorded 762 rows, of which 761 contained both process IDs. The last sample was at elapsed second 22,839 (6 h 20 min 39 s). Both monitored process IDs remained unchanged throughout those samples. This is evidence consistent with successful hardware decode under experimental conditions, not proof of stock support, output correctness for every frame, or long-term reliability.

| Metric | Mean | Min–max | Linear trend (per hour) |
|---|---:|---:|---:|
| FFmpeg private memory (MB) | 1083.80 | 715.16–1519.22 | -51.68 |
| FFmpeg resident memory (MB) | 996.88 | 624.45–1443.15 | -56.52 |
| FFmpeg shared GPU memory (MB) | 882.77 | 796.82–971.69 | -0.57 |
| Debugger private memory (MB) | 22.55 | 22.48–22.94 | -0.01 |
| Video decode engine 1 (%) | 28.11 | 12–41 | +0.20 percentage points |
| Video decode engine 4 (%) | 27.37 | 9–42 | +0.32 percentage points |
| Total CPU (%) | 19.83 | 0–58 | -0.47 percentage points |

The observed memory metrics do not show positive global linear trends. This does not rule out all leaks. Utilization counters are sampled and not calibrated measurements of maximum decoder throughput. The experiment was stopped before the planned 48-hour endpoint; no 24- or 48-hour validation is claimed. No debugger scripts, binary modifications, proprietary DLLs, or firmware images are distributed. The evidence package intentionally supports stock-driver reproduction, not replication of the experimental intervention.

## Customer impact and open questions
The owner cannot use the tested QSV HEVC path for the intended application and does not consider a version-dependent intervention or an additional GPU an acceptable permanent solution. Other APIs were not exhaustively tested here. A single-machine result cannot establish that all units or all HP desktops are affected.

1. Is HEVC hardware decoding intentionally disabled on this SKU, or is this an Intel/HP software or firmware defect?
2. If intentional, where is the restriction disclosed for this model, and does it affect all configurations, regions and APIs?
3. Is there a supported BIOS, firmware, driver, licensing or configuration remedy that restores the advertised processor capability without a per-version intervention?
4. If there is no remedy, can HP provide an official statement and an appropriate customer resolution?

## Public references (checked 13 December 2026)
- Intel Core Ultra 5 235 specifications: https://www.intel.com/content/www/us/en/products/sku/241674/intel-core-ultra-5-processor-235-24m-cache-up-to-5-00-ghz/specifications.html — Intel lists hardware HEVC encode/decode support.
- HP exact base SKU specifications: https://www.hp.com/be-nl/products/desktops/product-details/product-specifications/2103223385 — lists Intel Graphics and the Core Ultra 5 235; no HEVC mention was found in the accessible page. Other disclosures and purchase-time documentation have not been exhaustively checked.
- Ars Technica, related laptop cases: https://arstechnica.com/gadgets/2025/11/hp-and-dell-disable-hevc-support-built-into-their-laptops-cpus/ — documented precedent, not proof of this desktop's root cause.
- Intel Community, related Dell case: https://community.intel.com/t/intel-arc-140v-hevc-hardware-decoding-not-working-in-browser/134732/24 — OEM configuration was identified as a likely cause for those laptops, not for this HP desktop.

## Evidence files and limitations
`stock_driver_9175.txt` and `stock_driver_9261.txt` are the supplied stock-driver console traces with memory addresses and local paths removed. `experimental_telemetry.csv` is the supplied experimental CSV with the initial pre-process row, absolute timestamps and process IDs removed; numerical samples otherwise retained and decimal notation normalized. `telemetry_summary.csv` contains descriptive statistics and ordinary least-squares slopes. The two SVG charts below were regenerated from the published CSV and show raw measurements and centered 20-sample moving averages. The experimental console excerpt and software-control result are owner-reported in the discussion; the full console recording and original test video are not included. No claim is made about licensing motives or a confirmed OEM policy for this SKU.

## Experimental telemetry charts

![Video decode utilization](decode_engines.svg)

![Memory utilization](memory.svg)

The CSV files are provided for independent analysis. The stock-driver traces reproduce the unsupported error without modification. Please report comparable observations with exact model/SKU, driver version and decoding API; avoid posting serial numbers or other private identifiers.
