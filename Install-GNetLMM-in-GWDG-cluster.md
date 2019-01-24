This follows my own directory structure. Modify accordingly.

1. Clone the repository.
```
cd ~/packages
git clone git@github.com:PMBio/GNetLMM.git
```
2. Check python environment, switch to Python 2.7 (have to install if not available) and install required packages.
```
# conda env remove --name myenv # remove existing installation if required
conda update conda
conda info --envs
conda create --name py27 python=2.7 scipy numpy h5py matplotlib
source activate py27
```
3. Unload modules. My account loads Intel ICC and MKL modules on ssh login. These have to be unloaded for installing limix which requires them from the Python environment.
```
module purge
```
3. Install legacy limix from Github. The official [limix](https://github.com/limix/limix) or even the official [limix-legacy](https://github.com/limix/limix-legacy) do not work [checked].
```
cd ~/packages
git clone git@github.com:PMBio/limix.git
cd limix
conda install cython
python setup.py build
python setup.py install
cd ..
```
4. Within GNetLMM, copy the binaries in the outermost folder. These binaries are Python files which import modules using full path, which are only visible if they are in the parent folder.
```
cd ~/packages/GNetLMM
cp GNetLMM/bin/gNetLMM_* .
```
## Testing
Follow the [demo](https://github.com/PMBio/GNetLMM/wiki/Example-Usage).
1. Set the enviorment
```
source activate py27
module load plink/1.90
```
2. Create the output folder, set filenames and parameters.
```
cd ~/packages/GNetLMM
mkdir out
CURDIR=`pwd`
BFILE=${CURDIR}/data/1000G_chr22/chrom22_subsample20_maf0.10 #specify here bed basename
FFILE=${CURDIR}/data/1000G_chr22/ones.txt
PFILE=${CURDIR}/out/pheno
CFILE=${CURDIR}/out/chrom22
ASSOC0FILE=${CURDIR}/out/lmm
GFILE=${CURDIR}/out/genes
ANCHOR_THRESH=1e-6
ANCHORFILE=${CURDIR}/out/cisanchor_thresh1e-6_wnd2000.txt
WINDOW=2000
VFILE=${CURDIR}/out/vstructures_thresh1e-6_wnd2000
ASSOCFILE=${CURDIR}/out/gnetlmm_thresh1e-6_wnd2000
PLOTFILE=${CURDIR}/out/power.pdf
```
2. Simulate phenotypes and create kinship matrix.
```
./gNetLMM_simPheno --bfile $BFILE --pfile $PFILE
./gNetLMM_preprocess --plink_path plink --bfile $BFILE --cfile $CFILE --compute_covariance
```
3. Run initial association scan and merge the results.
```
for i in $(seq 0 10000 40000)
do
    ./gNetLMM_analyse --initial_scan --bfile $BFILE --pfile $PFILE --ffile $FFILE --cfile $CFILE.cov --assoc0file   $ASSOC0FILE --startSnpIdx $i --nSnps 10000 
done
./gNetLMM_analyse --merge_assoc0_scan  --assoc0file $ASSOC0FILE --nSnps 10000 --bfile $BFILE
```
4. Run a lot of stuff (again, look at [demo](https://github.com/PMBio/GNetLMM/wiki/Example-Usage))
But, it doesn't work, because it produces 0 vstructures and hence gives error in subsequent commands.
```
./gNetLMM_analyse --compute_anchors  --bfile $BFILE --pfile $PFILE --assoc0file $ASSOC0FILE --anchorfile $ANCHORFILE --anchor_thresh=$ANCHOR_THRESH  --window=$WINDOW --cis
for i in $(seq 0 10 90)
do
    ./gNetLMM_analyse --find_vstructures --pfile $PFILE --gfile $ASSOC0FILE --anchorfile $ANCHORFILE --assoc0file $ASSOC0FILE --window $WINDOW --vfile $VFILE --bfile $BFILE --startTraitIdx $i --nTraits 10
done
./gNetLMM_postprocess --concatenate --infiles $VFILE --outfile $VFILE
for i in $(seq 0 10 90)
do
    ./gNetLMM_analyse --update_assoc --bfile $BFILE --pfile $PFILE --cfile $CFILE.cov --ffile $FFILE --vfile $VFILE --assocfile $ASSOCFILE --startTraitIdx $i --nTraits 10
done
./gNetLMM_postprocess --concatenate --infiles $ASSOCFILE  --outfile $ASSOCFILE
./gNetLMM_postprocess --merge_assoc --assoc0file $ASSOC0FILE --assocfile $ASSOCFILE
./gNetLMM_postprocess --nice_output --bfile $BFILE --pfile $PFILE --vfile $VFILE --outfile $VFILE.nice

for i in $(seq 0 10 90)
do
     ./gNetLMM_analyse --block_assoc --bfile $BFILE --pfile $PFILE --cfile $CFILE.cov --ffile $FFILE --vfile $VFILE --assocfile $ASSOCFILE.block --startTraitIdx $i --nTraits 10
done
./gNetLMM_postprocess --concatenate --infiles $ASSOCFILE.block  --outfile $ASSOCFILE.block
./gNetLMM_postprocess --merge_assoc --assoc0file $ASSOC0FILE --assocfile $ASSOCFILE.block

./gNetLMM_postprocess --plot_power --assocfile $ASSOCFILE --assoc0file $ASSOC0FILE --plotfile $PLOTFILE --pfile $PFILE --bfile $BFILE --window $WINDOW --blockfile $ASSOCFILE.block
./gNetLMM_postprocess --nice_output --bfile $BFILE --pfile $PFILE --vfile $VFILE --outfile $VFILE.nice --assocfile $ASSOCFILE --assoc0file $ASSOC0FILE --blockfile $BLOCKFILE
```