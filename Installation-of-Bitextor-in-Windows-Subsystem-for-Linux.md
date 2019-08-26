You can install Bitextor on Windows Subsystem for Linux (WSL): https://docs.microsoft.com/en-us/windows/wsl/install-win10

Follow the manual installation instructions: https://github.com/bitextor/bitextor/#manual-installation


There is only one incompatibility (in August 2019) with `nice` and `ionice` in WSL, so, before running Bitextor, delete all these two 'words' from `snakemake/Snakefile`.