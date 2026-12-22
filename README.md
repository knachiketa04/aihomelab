# AIHomeLab

I set out to show that storage is the bottleneck in AI pipelines. On this bench, at this scale, it mostly was not: the constraint kept turning up in another layer. This lab is the measured record of where it did and did not matter, taken from the real I/O of AI workloads (data prep, fine-tuning, vLLM serving) on physical DGX hardware.

The measurements here were taken from May to July 2026 and are kept as published. The current work continues in the Memory Wall series on the [StorageBites](https://www.youtube.com/@StorageBites) YouTube channel, starting with [KV Cache 101](https://youtu.be/HUyG5yFG52Y).

I am Kumar Nachiketa, and I have been privileged to work in data storage and watch the field transition over the last 20 years: on-prem, cloud, and now AI infrastructure. This lab is the bench where I test ideas and fundamentals, sometimes just out of curiosity, sometimes to establish a pattern worth testing at small scale and applying at any scale.

![AIHomeLab cluster topology — two DGX Spark nodes connected by management LAN and QSFP RoCE fabric](assets/topology.svg)

*Two DGX Spark nodes share a management LAN for control and a direct 200 Gbps QSFP RoCE fabric for high-bandwidth data movement. Each node has a dedicated 4 TB local NVMe.*

<details>
<summary>Diagram source (Mermaid)</summary>

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TB
    classDef compute    fill:#7C5CFF,stroke:#5B3DD9,color:#F1F5F9,stroke-width:1px
    classDef hot        fill:#00C2A8,stroke:#008F7E,color:#0B1020,stroke-width:1px
    classDef fabric     fill:#1E293B,stroke:#64748B,color:#F1F5F9,stroke-width:1px,stroke-dasharray:4 3

    subgraph NODES[" "]
      direction LR
      subgraph S2["spark02"]
        direction TB
        G2["NVIDIA GB10 GPU<br/>UMA architecture"]:::compute
        N2["Local NVMe<br/>4 TB"]:::hot
        G2 -- "read / write" --- N2
      end

      subgraph S1["spark01"]
        direction TB
        G1["NVIDIA GB10 GPU<br/>UMA architecture"]:::compute
        N1["Local NVMe<br/>4 TB"]:::hot
        G1 -- "read / write" --- N1
      end
    end

    MGMT["Management LAN<br/>SSH / control"]:::fabric
    QSFP["QSFP RoCE fabric<br/>200 Gbps · data path"]:::fabric

    S1 <-- "control" --> MGMT
    S2 <== "data path" ==> QSFP
    S2 <-- "control" --> MGMT
    S1 <== "data path" ==> QSFP

    style NODES fill:transparent,stroke:transparent

    linkStyle 0,1 stroke:#94A3B8,stroke-width:1.5px
    linkStyle 2,4 stroke:#38BDF8,stroke-width:2px,stroke-dasharray:6 4
    linkStyle 3,5 stroke:#F59E0B,stroke-width:3px
```

To re-render after editing: `npx -y @mermaid-js/mermaid-cli -i <input.mmd> -o assets/topology.svg -t dark -b transparent`

</details>

## Headline numbers

- **6× difference in checkpoint write wall-clock based on page cache state alone**: same workload, same hardware, page cache state dominates. → [storage touch points](artifacts/training/full-sft-storage-touchpoints/full-sft-storage-touchpoints.md)
- **Mid-training checkpoints are doubly expensive on UMA**: the sync block plus a sustained training-slowdown tail that drop_caches cannot mitigate, because the workload pins the cache. → [storage touch points](artifacts/training/full-sft-storage-touchpoints/full-sft-storage-touchpoints.md)
- **NVMe spec-to-ML-effective gap is 22×, with SLC fall-off as the dominant component.** Three stacked gaps: 1.13× spec-to-burst, 6× burst-to-sustained (SLC fall-off), 3.3× sustained-to-ML-effective (loader pattern). Drive choice or smaller writes fix the SLC gap; loader tweaks fix the loader gap. → [Spark NVMe FIO baseline](artifacts/data-prep/spark-nvme-fio-baseline/spark-nvme-fio-baseline.md)
- **NFS-over-TCP writes 13% faster than NFS-over-RDMA in sync-export regime**: per-op fsync rate dominates throughput, not transport bandwidth; RDMA's wins concentrate in NFS reads (5×) and non-NFS workloads. Don't generalize to "RDMA is slower for writes." Strip any one factor (async export, larger blocks, mature NFSoRDMA stack) and RDMA wins. → [multi-node training storage](artifacts/training/multi-node-training-storage/multi-node-training-storage.md)
- **Three persistent ZFS+Lustre knobs (`primarycache=metadata`, `atime=off`, `obdfilter.brw_size=4`) decide whether file-backed-zpool Lustre on UMA is usable**: recover ~85% of the single-node loopback ceiling on bulk IO; without them, default config delivers 32× less on 64 KiB writes and 400× less on 4 KiB random IOPS. `primarycache=metadata` on the OST dataset is the single load-bearing knob. → [Lustre on UMA workstations](artifacts/training/lustre-on-uma-workstations/lustre-on-uma-workstations.md)
- **vLLM cold model load is loader-bound, not storage-bound: a one-line loader swap cuts it 18–36×.** Default safetensors loader ~106 s with one CPU core pinned and the NVMe near-idle (~1% of link bandwidth); fastsafetensors ~6 s; RunAI streamer ~3 s; all serve byte-identical output. → [vLLM cold load](artifacts/inference/vllm-cold-load-loader-bound/vllm-cold-load-loader-bound.md)
- **Checkpoint I/O on Lustre was client-bound at every point measured, write and read.** One writer 0.78 GB/s with the disk under 55% busy; two writers 1.32 GB/s (1.69×), landing on the independently measured concurrent ceiling with the disk still idle. %util and w_await alone cannot adjudicate client-vs-storage on ZFS-backed Lustre; the ZFS txg kstat plus per-thread CPU can. → [Lustre checkpoint storage](artifacts/training/lustre-checkpoint-storage/lustre-checkpoint-storage.md)
- **At workstation scale on default settings, storage is not the LLM-pipeline bottleneck at any stage**: across data prep, distillation, fine-tuning, eval, and serving the constraint lives in another layer (application, GPU memory bandwidth, single-thread CPU, or write concurrency), and at proof-of-concept scale the defaults are good enough that storage never enters the conversation. It flips to the bottleneck by misconfiguration or at scale. → [LLM pipeline on a workstation](artifacts/concepts/llm-pipeline-on-a-workstation/llm-pipeline-on-a-workstation.md)

## What's measured

- [Spark NVMe FIO baseline](artifacts/data-prep/spark-nvme-fio-baseline/spark-nvme-fio-baseline.md). How to baseline NVMe for AI infrastructure, with the SLC fall-off as the dominant write gap. 8-job FIO sweep + reproduce kit any practitioner can run.
- [Storage touch points in AI training](artifacts/training/full-sft-storage-touchpoints/full-sft-storage-touchpoints.md). Seven touch points characterized end-to-end on one DGX Spark + Qwen3-8B; the 6× page-cache pattern in checkpoint consolidation; small-system measurements transfer to large-scale infrastructure planning.
- [Multi-node training storage](artifacts/training/multi-node-training-storage/multi-node-training-storage.md). How to choose distributed-training storage by measuring read-vs-write dominance over your specific fabric, with NFSoRDMA on a 2-host UMA cluster as the worked example. Three-way comparison (single-node / multinode + rsync / multinode + shared-FS) showing shared FS pays a 5× per-checkpoint tax to eliminate the post-training sync layer entirely, and wins on total cost.
- [Lustre on UMA workstations](artifacts/training/lustre-on-uma-workstations/lustre-on-uma-workstations.md). How to stand up minimum-viable distributed Lustre on 2 UMA workstations with stock single-NVMe layouts (no destructive partitioning), and which configuration knobs are load-bearing. Three-knob trio recovers ~85% of loopback ceiling; default is unusable. Cross-node Lustre is architecturally ~6× slower than NFSoRDMA on cached reads (RPC framing + LDLM + osd-zfs + ko2iblnd stack depth); distributed Lustre's win is concurrent multi-client where aggregate hits 60–85% of loopback. Six-obstacle build cascade documented; reproduce time compresses 5× with the recipe encoded.
- [Lustre checkpoint storage](artifacts/training/lustre-checkpoint-storage/lustre-checkpoint-storage.md). Single-node vs 2-node FSDP2 full-SFT checkpoint A/B on Lustre. Writes and restore reads are client-bound, not substrate-bound; a second writer scales aggregate 1.69× with the disk still idle. Ships the attribution method (ZFS txg kstat + per-thread CPU) for when %util is misleading.
- [vLLM cold load is loader-bound](artifacts/inference/vllm-cold-load-loader-bound/vllm-cold-load-loader-bound.md). Loader A/B/C on a fine-tuned Qwen3-8B: default ~106 s (single-threaded tensor materialization) vs 3–6 s streaming loaders, byte-identical output. Plus eval-traffic serving measurements (prefix cache 83% hit, KV cache peak 5.5% of budget, audit log 4 KB/s): no serving touch point is storage-constrained.

Full catalog with stage breakdown: [artifacts/](artifacts/).

## Where to start

- **New to AI infrastructure storage and want the map first** → [artifacts/concepts/storage-touchpoints-map/storage-touchpoints-map.md](artifacts/concepts/storage-touchpoints-map/storage-touchpoints-map.md): a storage practitioner's first-principles map of the LLM development pipeline (data prep → training → inference), with per-stage touch-point tables and anchors to MLPerf Storage, NVIDIA DGX SuperPOD, and NVIDIA GPU Direct Storage.
- **Want the whole pipeline walked end to end, with the real per-stage numbers** → [artifacts/concepts/llm-pipeline-on-a-workstation/llm-pipeline-on-a-workstation.md](artifacts/concepts/llm-pipeline-on-a-workstation/llm-pipeline-on-a-workstation.md): one end-to-end build (data prep → distillation → fine-tune → eval → serve) on the two-node lab, each stage with its real storage I/O and the layer the bottleneck actually lived in. The functional companion to the theory map above.
- **Storage architect / capacity planner** → the results above, then [artifacts/scope-and-caveats.md](artifacts/scope-and-caveats.md) for what bounds the numbers.
- **Have any single NVMe and want to baseline it** → [artifacts/data-prep/spark-nvme-fio-baseline/reproduce/](artifacts/data-prep/spark-nvme-fio-baseline/reproduce/): 8 FIO jobs + orchestrator, ~30 min wall clock + 2.2 TB free disk.
- **Have similar training hardware (DGX Spark, Grace, UMA platform) and want to try a finding** → [artifacts/training/full-sft-storage-touchpoints/reproduce/](artifacts/training/full-sft-storage-touchpoints/reproduce/): 4 bash scripts (smoke / c25 / c100 / restore) plus an iostat-timeline analyzer; ~35 min wall clock + ~450 GB free disk.
- **Have a 2-host UMA pair and want to stand up Lustre** → [artifacts/training/lustre-on-uma-workstations/reproduce/](artifacts/training/lustre-on-uma-workstations/reproduce/): 11 setup/run scripts encoding the six-obstacle build cascade, the load-bearing knob trio, and the three-pillar measurement battery; ~3 hours wall clock + ~650 GB per host (file-backed zpools).

## Lab

Workloads: NeMo AutoModel fine-tuning, vLLM serving. Full hardware and network details: [environment/cluster-env.md](environment/cluster-env.md).

## Counter-evidence welcome

Findings here are measured on a specific platform; data that contradicts a claim is more useful to me than data that confirms it. Open a thread in [GitHub Discussions](../../discussions).

## How to cite

> Nachiketa, K. (2026). *AIHomeLab: storage measurements for AI infrastructure on DGX Spark.* Retrieved from https://github.com/knachiketa04/aihomelab

## License and disclaimer

Documentation is licensed under [CC-BY-4.0](LICENSE); code (the infra scripts, the benchmark harness, and the reproduce kits) under [Apache-2.0](LICENSE-CODE). AIHomeLab is a personal project; the findings and opinions are my own.
