---
description: >-
  This section aims at explaining how you can get the LFHCal TB data if you
  didn't obtain it from a disk during the TB or from Fredi ;).
icon: floppy-disk
---

# Getting the data

## Step 1: Install eic-shell

In order to obtain the basic full eic-software stack please follow the instructions given in [https://eic.github.io/tutorial-setting-up-environment/](https://eic.github.io/tutorial-setting-up-environment/). This is the easiest way to get access to the data and provides you with a full ROOT installation, which you will need in any case.

## Step 2: Get the data on JLab ifarm

Log in to ifarm and enter the eic-shell environment:

```bash
./eic-shell
```

The updated JLab XRootD endpoint is:

```bash
root://dtn2304.jlab.org:8443
```

To list the available ePIC data directories:

```bash
xrdfs root://dtn2304.jlab.org:8443 ls /jlab-osdf-ro/eic/EPIC/
```

Expected output:

```text
/jlab-osdf-ro/eic/EPIC/cache
/jlab-osdf-ro/eic/EPIC/volatile
/jlab-osdf-ro/eic/EPIC/work
```

To enter the interactive XRootD environment:

```bash
xrdfs root://dtn2304.jlab.org:8443
```

The following examples assume that the previous LFHCal test-beam directory structure is preserved under the new work directory. These deeper paths still need to be verified on ifarm.

```bash
ls /jlab-osdf-ro/eic/EPIC/work/
ls /jlab-osdf-ro/eic/EPIC/work/TestBeam/LFHCAL/CERN/
```

For instance, the raw data files may be accessed using:

```bash
# 2023 raw data
ls /jlab-osdf-ro/eic/EPIC/work/TestBeam/LFHCAL/CERN/2023/2023_SPSH4/rawCAEN
ls /jlab-osdf-ro/eic/EPIC/work/TestBeam/LFHCAL/CERN/2023/2023_PST09/rawCAEN

# 2024 raw data
ls /jlab-osdf-ro/eic/EPIC/work/TestBeam/LFHCAL/CERN/2024/2024_PST09/rawCAEN
ls /jlab-osdf-ro/eic/EPIC/work/TestBeam/LFHCAL/CERN/2024/2024_PST09/rawHGCROC

# 2025 raw data
ls /jlab-osdf-ro/eic/EPIC/work/TestBeam/LFHCAL/CERN/2025/2025_PST09/raw

# 2026 raw data
ls /jlab-osdf-ro/eic/EPIC/work/TestBeam/LFHCAL/CERN/2026/2026_PST10/raw
ls /jlab-osdf-ro/eic/EPIC/work/TestBeam/LFHCAL/CERN/2026/2026_SPSH2/raw
```

## Step 3: Download individual data files

After verifying the remote file path, exit the interactive XRootD environment and use xrdcp to download individual files:

```bash
xrdcp root://dtn2304.jlab.org:8443//jlab-osdf-ro/eic/EPIC/work/TestBeam/LFHCAL/CERN/2025/2025_PST09/raw/Run181.h2g Run181.h2g
```
