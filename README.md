# fastscode

Docker container for FastSCODE.

## Upstream

- Upstream repository: https://github.com/cxinsys/fastscode
- Paper: Rakbin Sung, Seongmi Woo, Dongmin Shin, Daewon Lee. *FastSCODE: an accelerated SCODE algorithm for inferring gene regulatory networks on manycore processors*. Bioinformatics, 41(12), btaf624, 2025. https://doi.org/10.1093/bioinformatics/btaf624

## Description

FastSCODE is a Python implementation of the SCODE gene regulatory network inference method accelerated for manycore hardware. This container packages the upstream project with its Python dependencies and exposes the upstream tutorial runner as the container entrypoint.

## Pull

```bash
docker pull picotainers/fastscode:latest
```

## Usage

Show the upstream CLI help:

```bash
docker run --rm picotainers/fastscode:latest --help
```

Run the tutorial script against files mounted under `/data`:

```bash
docker run --rm \
  -v "$PWD:/data" \
  picotainers/fastscode:latest \
  --droot /data \
  --fp_exp expression_dataTuck_sub.csv \
  --fp_trj pseudotimeTuck.txt \
  --fp_branch cell_selectTuck.txt \
  --num_z 10 \
  --max_iter 100 \
  --backend cpu \
  --num_devices 1 \
  --batch_size_b 10 \
  --sp_droot out \
  --num_repeat 1
```

## Runtime notes

- The image uses the upstream `tutorials/run_scode.py` script as its entrypoint.
- Upstream recommends Python 3.12 and the default backend stack installs CPU PyTorch in this image.
- GPU acceleration is not enabled in this container.
