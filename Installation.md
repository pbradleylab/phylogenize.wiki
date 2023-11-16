## Installing phylogenize
The easiest way to install all the dependencies needed is by using mamba or conda. We recommend using mamba's maintained [miniforge](https://github.com/conda-forge/miniforge). Miniforge is available for MacOS, Linux, and Windows. For all future examples, unless otherwise stated, we are assuming you are using Linux. 

To install miniforge, run `wget -c https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh` and then `bash Miniforge3-Linux-x86_64.sh`. You'll need to run through the prompts and then give it a download location if the default is not to your liking. Finally, you can let mamba initialize itself if you want mamba to always be in your "base" when you open the terminal. Otherwise, if you say `no` then you will have to manually source the executable for mamba which can be done similarly as `source /your/path/to/miniforge3/bin/activate`.

Now you are ready to start installing the dependencies.

Important::: We have replaced the BURST package with Vsearch. If you are having issues with BURST, please switch over to vsearch! 

### Locally - Command line and Rstudio (MacOS/Linux)
Please note, we assume in these instructions you are working off of base-r and NOT Rstudio. We describe at the bottom of this section how to use Rstudio while still installing the dependencies with mamba.

#### Install with mamba - configuration file
You can make a conda evnironment using the supplied yaml file and not worry about installing any dependencies. Run `mamba env create -f environment.yml
` and then `mamba activate phylogenize`. Open base-r (look below for how to use Rstudio) and then type `devtools::install_bitbucket('pbradz/phylogenize/package/phylogenize')` followed by `library("phylogenize")` and then `phylogenize::install.data.figshare()`.
   
#### Install with mamba - no configuration file
1. Make sure you have R installed. You can verify if you type `R --version`. If you don't you can get the latest version [here](https://www.r-project.org/) or install it using mamba [here](https://anaconda.org/r/r).
   
   *P.S use this website to look for any packages you need to install. Conda is the older version of mamba and the commands are the same. For R the command is like so `mamba install -c r r`*
2. Create a new environment in mamba by running `mamba create -n phylogenize`
3. Activate your new environment with `mamba activate phylogenize`
4. Install the dependencies with the bioconda and conda-forge channels as shown below
```
mamba install -y -c bioconda \
	bioconductor-qvalue \
	bioconductor-ggtree \
	bioconductor-biomformat \
	vsearch
```
```
mamba install -y -c conda-forge \
	r-devtools \
	r-ragg \
	r-phylolm \
	r-phangorn	
```
5. Now you can install phylogenize by running either `R -e "devtools::install_bitbucket('pbradz/phylogenize/package/phylogenize')"` or by opening an R session and then running `devtools::install_bitbucket('pbradz/phylogenize/package/phylogenize')`.
6. Run `library("phylogenize")` in your R session.
7. Then download the necessary databases with `phylogenize::install.data.figshare()`