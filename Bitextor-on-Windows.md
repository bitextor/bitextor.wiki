# Installation of Bitextor in Windows Subsystem for Linux

You can install Bitextor on Windows Subsystem for Linux (WSL): <https://docs.microsoft.com/en-us/windows/wsl/install-win10>

Follow the Bitextor manual installation instructions to install it in the Bash terminal of WSL: <https://github.com/bitextor/bitextor/#manual-installation>

There is incompatibility (in August 2019) with `nice` and `ionice` in WSL, so, before running Bitextor, delete all these two 'words' from `snakemake/Snakefile`.
