![](doc/cover.png)

## Introduction

[![](https://badgen.net/badge/icon/Website?icon=chrome&label)](https://gcr.junbingao.com) https://gcr.junbingao.com

GCR, make your shell more powerful. Please visit the program homepage for more information.

## Install

```
curl -s https://raw.githubusercontent.com/gaojunbin/GCR/master/install_gcr.sh -o ~/install_gcr.sh && bash ~/install_gcr.sh && rm ~/install_gcr.sh
```

For my personal fork and combined shell setup branch:

```
curl -s https://raw.githubusercontent.com/liuxiaZzz/GCR/feat/personal-shell-suite/install_gcr.sh -o ~/install_gcr.sh && bash ~/install_gcr.sh && rm ~/install_gcr.sh
```

The installer now asks whether to enable mamba-aware environment management.
If you choose `y`, `myenv` will use the new mamba-aware `env/lenv/cenv/denv` rules.
If you choose `n`, GCR keeps the legacy conda-only behavior.

### Document

[中](doc/manual.md)      [EN](doc/manual-en.md)

### License

This project is released under the Apache 2.0 license.
