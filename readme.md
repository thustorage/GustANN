# Building a Billion-scale Graph-based Vector Index in 45 minutes with WeaveANN

Welcome to the artifact repository of FAST'27 paper: *Building a Billion-scale Graph-based Vector Index in 45 minutes with WeaveANN*

> [!NOTE]
> Due to some internal issues, we are not able to release the full artifact to the public currently. We are trying to resolve this and expect to open-source the code near the end of the AE period. We will notify the reviewers via HotCRP once we open-source the code. We are sorry for any inconvenience caused.

## Quick Start (for AE reviewers)

We have prepared the experiment environment for the AE reviewer. To access the environment, please follow the instructions on the HotCRP website. 

We prepared two machines for the experiments: one machine for GPU baselines and one machine (with better CPU) for CPU baselines.

The main repository is stored on the GPU machine. 
The scripts include SSH access to the CPU machine, run experiments on it, and copy all results to the GPU machine for further processing (evaluating index quality and parsing the log data).

For a quick startup (for "Artifact Functional"), please run the following scripts:

```
cd WeaveANN/scripts/builder
./run_sift50m.sh
```

The scripts will be finished in ~3min, and the results will be similar to:

``` text
     L   Beamwidth             QPS    Mean Latency    99.9 Latency        Mean IOs    Mean IO (us)         CPU (s)       Recall@10
===================================================================================================================================
    10           2         8938.35         1472.25         2412.00           26.02          971.12          426.11           60.96
    20           2         6655.51         2075.46         3715.00           35.41         1322.56          648.80           78.19
    30           2         5501.03         2581.88         4736.00           44.72         1670.13          782.15           85.68
    40           2         4634.75         3105.56         5436.00           54.23         2023.77          926.59           89.72
    42           2         4432.32         3226.38         5510.00           56.13         2093.99          971.03           90.33
    44           2         4335.91         3265.78         4635.00           58.05         2163.27          937.02           90.90
   ...
   100           2         2338.21         6318.17         7829.00          112.78         4216.09         1780.67           97.16
```

To run the full experiments (for "Artifact Reproduced"), simply:

``` bash
cd WeaveANN/scripts/builder

./cleanup.sh --all            # Clean up all previous indexes

# You may change `LOG_PREFIX` in the following two scripts.
# The following two scripts can be run *simultaneously*.
./run_all_gpu.sh              # Experiments on GPU, ~14h
./run_all_cpu.sh --build-only # Experiments on CPU (build index), ~32h

# After *BOTH* scripts are finished, run:
./run_all_cpu.sh --eval-only  # Copy results from CPU and search index, ~3.5h
```

If the connection to the CPU machine is interrupted while the remote build is still running, you can resume waiting with `./run_all_cpu.sh --wait-only`.

To watch the progress on the CPU machine:

``` bash
ssh fast27@10.0.2.193
# In the ssh session
tmux a -t fast27-cpu
```

Please note that due to limited space on the server, we have to remove some large indices after they are evaluated.

After all experiments are finished, start the Jupyter Notebook to see the result figures (or use the VS Code extension if you wish):

``` bash
python3 -m notebook --no-browser --ip=0.0.0.0 --port=8888
```

## Setup Guide 

### Basic Configurations

+ CPU: x86-64 CPU
+ OS: We have tested the scripts on Linux 5.15.0-177-generic, Ubuntu 24.04.
+ DRAM: >200GB is recommended. WeaveANN can also run with less DRAM, but requires additional parameter tuning (see below).
+ SSD: for billion-scale datasets, the required disk space for WeaveANN is approximately:

  |                   | SIFT1B | DEEP1B |
  |-------------------|--------|--------|
  | Dataset           | 120GB  | 360GB  |
  | Intermediate File | ~820GB | ~1.37TB |
  | Final Index       | ~410GB | ~683GB |

  Tagore requires about 1.8TB of intermediate files on both datasets, while DiskANN requires about 1.3TB on SIFT1B and 2.6TB on DEEP1B.
+ GPU: NVIDIA A100 (40GB).
  - We tested the scripts on CUDA 12.8, NVIDIA driver 590.44.01.
+ GCC/G++: version 12 (some baselines may fail to compile or require adjustments with GCC 13).

### Dependencies

Please install the following packages:

```bash
apt install make cmake g++ libaio-dev libgoogle-perftools-dev clang-format libboost-all-dev libmkl-full-dev libjemalloc-dev
```

Also install the NVIDIA driver and CUDA Toolkit.

### Setup WeaveANN

First, clone the repository.

``` bash
git clone --branch ae-weaveann --recursive https://github.com/thustorage/gustann.git WeaveANN
cd WeaveANN
```

Then, build WeaveANN.

``` bash
# Setup liburing

git clone https://github.com/axboe/liburing.git deps/liburing 
# Note: We have tested on commit 20b3fe67
cd deps/liburing
./configure && make -j
cd ../..

# build WeaveANN

mkdir -p build
cd build
cmake .. -DGUSTANN_USE_URING=ON
make -j
cd ..
```

To run WeaveANN:

``` bash
./build/bin/build_disk <data_type> <dataset_file> <output_index_path> <R> [--preset <preset>] [--disk] [--l1-rep <L1>] [--l2-rep <L2>] [--num-files <F>]
```

The parameters are as follows:
+ `data_type`: `uint8` or `float`
+ `dataset_file`: the dataset in the `bbin/fbin` format; use DiskANN's `fvecs_to_bin` utility to convert `bvecs/fvecs` files if needed
+ `--preset`: dataset preset (`sift100m`, `deep100m`, `sift1b`, `deep1b`, or `laion`)
+ `output_index_path`: path for the output index
+ `R`: graph degree
+ `--disk`: enable when the index is larger than memory.
+ `--l1-rep, --l2-rep`: construction parameters; higher values build the graph more slowly but improve graph quality. The main experiment scripts use `(8, 4)` for 50M/100M and `(4, 8)` for SIFT1B/DEEP1B
+ `--num-files`: the number of intermediate files; use a higher value when DRAM is limited

### Setup other baselines

Please follow the README of the original repository to build the baselines.

We also prepared patch files in `scripts/builder/patch` recording the modifications to the baselines.

+ DiskANN (in `deps/DiskANN`)/[PipeANN](https://github.com/thustorage/PipeANN) (base commit `b9ec4ba`): modify the memory estimation to make it more accurate; modify the memory garbage collection to prevent OOM.
+ [PiPNN](https://github.com/ParAlg/PiPNN) (base commit `443a328`): fix build dependency; remove irrelevant graph search process.
+ [Tagore](https://github.com/ZJU-DAILY/Tagore) (base commit `110d480`): bug fix; add helper scripts.
+ [Jasper](https://github.com/saltsystemslab/JasperGPUANNS) (base commit `3f850a3`): remove irrelevant build dependencies.
+ CAGRA: we use the prebuilt binary (version 26.02) from [cuVS](https://github.com/NVIDIA/cuvs/releases). Install the cuVS package under `deps/libcuvs`. The test wrapper is in `bin/test_carga_build.cu`. You can use the `-DGUSTANN_ENABLE_CUVS=ON` CMake flag to enable it.

### Setup the experiments

Prepare the datasets in `bbin`/`fbin` format together with the query and ground-truth files. You can use the DiskANN utilities under `deps/DiskANN/build/apps/utils` to convert and prepare the data, e.g.:

```bash
./deps/DiskANN/build/apps/utils/fvecs_to_bin <float|uint8> <input_vecs> <output_bin>
```

Prepare the Product Quantization (PQ) files in advance using the DiskANN utility:

```bash
./deps/DiskANN/build/apps/utils/generate_pq <uint8|float> <data_file> <pq_prefix> 32 <sampling_rate> 0
```

This writes `<pq_prefix>_pq_compressed.bin` and `<pq_prefix>_pq_pivots.bin`.

Update the paths in `scripts/builder/setup.sh`, including datasets, queries, ground truth, PQ files, baseline directories (`TAGORE_DIR`, `JASPER_DIR`), and index output path (`TEST_ROOT`). For the CPU baselines (DiskANN/PiPNN), also update the paths in `scripts/builder/remote_setup.sh`.

We use two machines to run the CPU and GPU baselines separately. Prepare the baseline systems and datasets on the CPU machine, and update the remote host in `scripts/builder/run_all_cpu.sh`.

Build WeaveANN and the ablation variants (including the CAGRA wrapper) with:

```bash
./scripts/builder/build.sh
```

Set `GUSTANN_ENABLE_CUVS=OFF` to skip the cuVS/CAGRA target.

Finally, follow the Quick Start section to run the experiments.
