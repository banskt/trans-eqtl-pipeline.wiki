1. Cloned the repository
```
git clone git@github.com:PMBio/GNetLMM.git
```
2. Check python environment, switch to Python 2.7 (have to install if not available) and install required packages
```
# conda env remove --name myenv # remove existing installation if required
conda update conda
conda info --envs
conda create --name py27 python=2.7 scipy numpy h5py matplotlib
source activate py27
```
3. Install legacy limix from Github. The official limix[https://github.com/limix/limix] or even the official [limix-legacy](https://github.com/limix/limix-legacy) do not work [checked].
```
git clone git@github.com:PMBio/limix.git
cd limix
conda install cython
python setup.py build
python setup.py install
cd ..
```
4. Within GNetLMM, I copied the binaries in the outermost folder. These binaries are Python files which import modules using full path, which are only visible if they are in the parent folder
```
cd GNetLMM
cp GNetLMM/bin/gNetLMM_* .
```