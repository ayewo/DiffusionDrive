# Installation for DiffusionDrive

The DiffusionDrive-specific packages (`diffusers` and `einops`) are now pinned in
`requirements.txt`, so a standard NAVSIM environment install already includes them —
no extra step is required:

```bash
conda env create -f environment.yml   # Python 3.10, installs diffusers + einops
conda activate navsim
```

(If you are upgrading an existing environment that predates this change, run
`pip install diffusers==0.27.2 einops==0.8.2` to pull them in.)

To enable faster download, [Jinkun](https://github.com/Jzzzi) provide a improved script [super_download.sh](../download/super_download.sh) by using tmux to parallelize the download process. Thanks for his contribution!

```bash
cd /path/to/DiffusionDrive/download
bash super_download.sh
```

