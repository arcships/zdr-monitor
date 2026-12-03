<!-- https://docs.digitalocean.com/products/droplets/details/gpu-availability/index.html.md -->
title: GPU Droplet Availability by Region
description: Current regional availability for DigitalOcean GPU Droplets and Bare Metal GPUs, including NVIDIA and AMD GPU models, by datacenter.
product: Droplets
url: https://docs.digitalocean.com/products/droplets/details/gpu-availability/
last_updated: "2026-08-10"
> **For AI agents:** The documentation index is at https://docs.digitalocean.com/llms.txt. Markdown versions of pages use the same URL with `index.html.md` in place of the HTML page (for example, append `index.html.md` to the directory path instead of opening the HTML document).
# GPU Droplet Availability by Region
Last verified 10 Aug 2026
DigitalOcean Droplets are Linux-based virtual machines (VMs) that run on top of virtualized hardware. Each Droplet you create is a new server you can use, either standalone or as part of a larger, cloud-based infrastructure.
DigitalOcean GPU Droplets, Spot GPU Droplets, and Bare Metal GPUs are available by GPU model and datacenter as listed below. For pricing, see GPU Droplet pricing. For hardware specifications and model comparisons, see the GPU product comparison.
## On-Demand GPU Droplets
DigitalOcean offers AMD Instinct MI300X, AMD Instinct MI325X, NVIDIA H100, NVIDIA H200, NVIDIA L40S, NVIDIA RTX 4000 Ada, and NVIDIA RTX 6000 Ada GPU Droplets across 5 datacenters.
### AMD Instinct MI300X
AMD Instinct MI300X GPU Droplets are available in Atlanta (ATL1).
### AMD Instinct MI325X
AMD Instinct MI325X GPU Droplets are available in New York (NYC2), San Francisco (SFO3), Toronto (TOR1), and Atlanta (ATL1).
### NVIDIA H100
NVIDIA H100 GPU Droplets are available in New York (NYC2), Amsterdam (AMS3), and Toronto (TOR1).
### NVIDIA H200
NVIDIA H200 GPU Droplets are available in New York (NYC2) and Atlanta (ATL1).
### NVIDIA L40S
NVIDIA L40S GPU Droplets are available in Toronto (TOR1).
### NVIDIA RTX 4000 Ada
NVIDIA RTX 4000 Ada GPU Droplets are available in Toronto (TOR1).
### NVIDIA RTX 6000 Ada
NVIDIA RTX 6000 Ada GPU Droplets are available in Toronto (TOR1).
The following matrix shows the same availability by datacenter:
| On-Demand Plans | NYC1 | NYC2 | NYC3 | AMS3 | SFO2 | SFO3 | SGP1 | LON1 | FRA1 | TOR1 | BLR1 | SYD1 | ATL1 | RIC1 | MKC1 | MEM1 |
| AMD Instinct MI300X | | | | | | | | | | | | | ✓ | | | |
| AMD Instinct MI325X | | ✓ | | | | ✓ | | | | ✓ | | | ✓ | | | |
| NVIDIA H100 | | ✓ | | ✓ | | | | | | ✓ | | | | | | |
| NVIDIA H200 | | ✓ | | | | | | | | | | | ✓ | | | |
| NVIDIA L40S | | | | | | | | | | ✓ | | | | | | |
| NVIDIA RTX 4000 Ada | | | | | | | | | | ✓ | | | | | | |
| NVIDIA RTX 6000 Ada | | | | | | | | | | ✓ | | | | | | |
## Spot GPU Droplets
DigitalOcean offers AMD Instinct MI350X; AMD Instinct MI355X; NVIDIA B300, air-cooled; and NVIDIA B300, liquid-cooled Spot GPU Droplets across 4 datacenters.
### AMD Instinct MI350X
AMD Instinct MI350X Spot GPU Droplets are available in Atlanta (ATL1) and Richmond (RIC1).
### AMD Instinct MI355X
AMD Instinct MI355X Spot GPU Droplets are available in Memphis (MEM1).
### NVIDIA B300, air-cooled
NVIDIA B300, air-cooled Spot GPU Droplets are available in Richmond (RIC1).
### NVIDIA B300, liquid-cooled
NVIDIA B300, liquid-cooled Spot GPU Droplets are available in Kansas City (MKC1).
| Spot Plans | NYC1 | NYC2 | NYC3 | AMS3 | SFO2 | SFO3 | SGP1 | LON1 | FRA1 | TOR1 | BLR1 | SYD1 | ATL1 | RIC1 | MKC1 | MEM1 |
| AMD Instinct MI350X | | | | | | | | | | | | | ✓ | ✓ | | |
| AMD Instinct MI355X | | | | | | | | | | | | | | | | ✓ |
| NVIDIA B300, air-cooled | | | | | | | | | | | | | | ✓ | | |
| NVIDIA B300, liquid-cooled | | | | | | | | | | | | | | | ✓ | |
## Contract GPU Droplets
DigitalOcean offers AMD Instinct MI300X, AMD Instinct MI325X, AMD Instinct MI350X, and NVIDIA B300 contract GPU Droplets across 6 datacenters.
### AMD Instinct MI300X
AMD Instinct MI300X contract GPU Droplets are available in Atlanta (ATL1).
### AMD Instinct MI325X
AMD Instinct MI325X contract GPU Droplets are available in New York (NYC2), San Francisco (SFO3), Toronto (TOR1), and Atlanta (ATL1).
### AMD Instinct MI350X
AMD Instinct MI350X contract GPU Droplets are available in Atlanta (ATL1) and Richmond (RIC1).
### NVIDIA B300
NVIDIA B300 contract GPU Droplets are available in Richmond (RIC1) and Kansas City (MKC1).
| Contract Plans | NYC1 | NYC2 | NYC3 | AMS3 | SFO2 | SFO3 | SGP1 | LON1 | FRA1 | TOR1 | BLR1 | SYD1 | ATL1 | RIC1 | MKC1 | MEM1 |
| NVIDIA B300 | | | | | | | | | | | | | | ✓ | ✓ | |
To provision contract GPU Droplets, contact sales. For configuration details, see contract GPU Droplet plans.
## Bare Metal GPUs
Bare Metal GPUs are available in New York (NYC3), Amsterdam (AMS3), and Atlanta (ATL1).
For available configurations, see the Bare Metal GPU documentation.
