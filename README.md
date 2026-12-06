# vps-bench

A small Bash script that benchmarks a Linux VPS the same way every time and prints the result as one JSON object.

It is the harness behind the benchmark data on [vpsgauge.com](https://vpsgauge.com/vps-benchmark). It lives in its own repository so you can read every line before you run it.

## What it measures

| Test | Tool | Settings | Output field |
|---|---|---|---|
| CPU, single core | sysbench | 1 thread, 30 s, `--cpu-max-prime=20000` | `sysbenchCpu1T` (events/s) |
| CPU, all cores | sysbench | 1 thread per vCPU, 30 s | `sysbenchCpuMT` (events/s) |
| CPU steal | `/proc/stat` | steal ticks / total ticks during the all-core run | `cpuStealPct` (%) |
| Memory bandwidth | sysbench | 1 MiB blocks, 10 GiB total, 1 thread | `sysbenchMemMiBs` (MiB/s) |
| Disk, 4K random read | fio | `direct=1`, `iodepth=64`, 1 GiB file, 30 s | `fio4kRandReadIops` |
| Disk, 4K random write | fio | same | `fio4kRandWriteIops` |
| Disk, 4K 70/30 mix | fio | same, `rwmixread=70` | `fio4kMixedIops` |
| Network up/down | iperf3 | 4 streams, 10 s each way | `networkUpMbps`, `networkDownMbps` |

It also records the CPU model, vCPU count, RAM, virtualization type (`systemd-detect-virt`, `none` on bare metal), kernel version, the filesystem the disk test ran on and the fio engine used.

The network test only runs if you pass `--iperf-host`. Without it, both network fields are `null` (not measured). Versions 1.0.0 and 1.1.0 wrote `0` there; treat a `0` from those versions as not measured.

## What it does to your machine

- **Run time:** about 3 to 4 minutes (about 1 minute with `--quick`).
- **Load:** 100 % on every core for about 60 seconds, plus heavy disk I/O for 90 seconds. Use a fresh or idle instance, not a busy production server.
- **Disk:** writes a temporary 1 GiB file in a `mktemp -d` directory under `$TMPDIR` (default `/var/tmp`). It is deleted at the end, including when the script fails or you press Ctrl+C. If that directory is on a tmpfs (as `/tmp` is on Fedora and Arch), the script stops, because fio would measure RAM instead of the disk; point `TMPDIR` at a directory on the real disk.
- **Installs nothing by default.** If a tool is missing, it stops and tells you what to install. With `--install-deps` (root only) it installs `sysbench fio iperf3 jq` through apt, dnf or apk.
- **Sends nothing anywhere.** The result is printed to stdout and, with `--output`, written to a file. The only network traffic is the optional iperf3 test against the host you choose. Sharing a result is a manual step (see below).

Requirements: Bash, `sysbench`, `fio`, `jq`, `awk`, and `iperf3` for the network test. Works on Debian, Ubuntu and Fedora; other distributions should work if the tools are installed.

## Run it

Read it first, then run it:

```bash
git clone https://github.com/Cheelax/vps-bench.git
cd vps-bench
less vps-bench.sh
sudo apt install -y sysbench fio jq iperf3    # Debian / Ubuntu
sudo dnf install -y sysbench fio jq iperf3    # Fedora
./vps-bench.sh --plan-id hetzner-cx22 --provider hetzner --region eu-fsn1 --output result.json
```

Or in one line, straight from this repository:

```bash
curl -fsSL https://raw.githubusercontent.com/Cheelax/vps-bench/main/vps-bench.sh | bash -s -- \
  --plan-id hetzner-cx22 --provider hetzner --region eu-fsn1
```

To pin a specific version, replace `main` in the URL with a commit hash.

### Options

```
--plan-id <id>        Plan identifier (e.g. hetzner-cx22, do-basic-4gb)
--provider <slug>     Provider slug (e.g. hetzner, digitalocean, vultr)
--region <code>       Datacenter region code (e.g. eu-fsn1, us-nyc1)
--iperf-host <host>   iperf3 server for the network test (optional)
--iperf-port <port>   iperf3 port (default: 5201)
--output <path>       Also write the JSON result to this file
--install-deps        Install sysbench, fio, iperf3, jq via apt/dnf/apk (needs root)
--quick               10 s CPU and disk tests, 512 MiB file (sanity check only)
-h, --help            Show help
```

Progress messages go to stderr, so `./vps-bench.sh > result.json` gives you a clean JSON file.

## Output

One JSON object per run. The format is described by [`schema/benchmark-result.schema.json`](schema/benchmark-result.schema.json) (JSON Schema 2020-12). A collection of runs, as used by vpsgauge.com, follows [`schema/benchmarks.schema.json`](schema/benchmarks.schema.json).

```json
{
  "planId": "hetzner-cx22",
  "provider": "hetzner",
  "region": "eu-fsn1",
  "runDateUtc": "2026-12-06T10:00:00Z",
  "harnessVersion": "1.2.0",
  "hostInfo": { "cpuModel": "...", "vcpuDetected": 2, "ramMbDetected": 3820, "virtualization": "kvm", "kernel": "...", "testFilesystem": "ext4", "fioEngine": "libaio" },
  "metrics": {
    "sysbenchCpu1T": 0, "sysbenchCpuMT": 0, "sysbenchMemMiBs": 0,
    "fio4kRandReadIops": 0, "fio4kRandWriteIops": 0, "fio4kMixedIops": 0,
    "networkDownMbps": null, "networkUpMbps": null, "cpuStealPct": 0
  }
}
```

(Shape only; the numbers above are placeholders.)

## Submit a result

Results from real machines are welcome, especially for plans that have none yet.

- **Issue (easiest):** open a [Submit a benchmark result](https://github.com/Cheelax/vps-bench/issues/new?template=submit-benchmark.yml) issue and paste the JSON.
- **Pull request:** add your file as `results/<provider>/<plan-id>-<YYYY-MM-DD>.json`.

Please run without `--quick`, on an otherwise idle instance, and say whether the vCPUs are shared or dedicated. Submitted results may be published on vpsgauge.com.

## Limits

- One run is a snapshot. Shared-vCPU plans can vary a lot by host and time of day; several runs tell you more than one.
- fio falls back to the `psync` engine when `libaio` is not available, which gives lower IOPS. Check `hostInfo.fioEngine` before comparing disk numbers.
- sysbench versions differ between distributions, so CPU scores are best compared between runs on the same OS release.

## License

[MIT](LICENSE)
