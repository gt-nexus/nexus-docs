# Account Administration

See the {doc}`../quickstart` for instructions on creating an ACCESS ID and getting started on Nexus.

## ACCESS allocations on Nexus

You can exchange **1,000 ACCESS Credits for 10 Nexus service units (SUs)**. To estimate your Nexus allocation, divide the number of credits you plan to exchange by 100.

### Convert Nexus SUs to GPU-hours

| Nexus GPU configuration | GPU-hours per Nexus SU |
| --- | ---: |
| NVIDIA RTX PRO 6000 Blackwell, 1 TB node (1 GPU, 16 CPU cores, 128 GB system memory) | 1.2 |
| NVIDIA RTX PRO 6000 Blackwell, 2 TB node (1 GPU, 16 CPU cores, 256 GB system memory) | 1 |
| NVIDIA DGX B200 | 0.4 (2.5 SUs per GPU-hour) |

One GPU-hour is one GPU allocated for one hour. See {doc}`../overview/hardware` for details on the GPU nodes.

### GPU-hours by ACCESS project type

Each GPU-hour column assumes you exchange the full credit limit for Nexus SUs and use all those SUs on that column's GPU configuration.

| ACCESS project type | ACCESS Credit limit | Nexus SUs | RTX 1 TB GPU-hours | RTX 2 TB GPU-hours | DGX B200 GPU-hours |
| --- | ---: | ---: | ---: | ---: | ---: |
| Explore | 400,000 | 4,000 | 4,800 | 4,000 | 1,600 |
| Discover | 1,500,000 | 15,000 | 18,000 | 15,000 | 6,000 |
| Accelerate | 3,000,000 | 30,000 | 36,000 | 30,000 | 12,000 |

ACCESS releases half of the credits at approval and the other half after you submit a progress report. The first release therefore provides half of the GPU-hours shown. Maximize awards are made directly in resource units. Use the approved Nexus SU amount to calculate GPU-hours for a Maximize award on Nexus.

See [ACCESS Project Types](https://allocations.access-ci.org/project-types) for the credit limits and [Credit Exchange and Calculator](https://allocations.access-ci.org/exchange_calculator) for instructions on exchanging credits.
