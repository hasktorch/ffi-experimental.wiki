# Setup

You can use `ffi-experimental` on google-colaboratory.
Try following steps.

1. open colaboratory
2. change runtime to GPU.
3. run following codes.
4. run `!cabal new-repl hasktorch`
```
import sys
import os 
os.chdir('/content')
os.environ["LD_LIBRARY_PATH"] += ":/content/ffi-experimental/deps/libtorch/lib:/content/ffi-experimental/deps/mklml/lib"
os.environ["PATH"] += ":/opt/ghc/bin"

!git clone --recursive https://github.com/hasktorch/ffi-experimental.git

os.chdir('ffi-experimental')
sys.path.append('/root/.local/bin')

!sudo apt -y --allow-downgrades --allow-remove-essential --allow-change-held-packages install locales software-properties-common apt-transport-https
!sudo add-apt-repository ppa:hvr/ghc
!sudo apt-get update -qq && apt-get -y --allow-downgrades --allow-remove-essential --allow-change-held-packages install build-essential zlib1g-dev liblapack-dev libblas-dev ghc-8.6.5 cabal-install-head devscripts

!cd deps ; ./get-deps.sh -a cu100 -c 
!./setup-cabal.sh
!cabal new-update
!cabal new-install hspec-discover
!cabal new-build all  --write-ghc-environment-files=always
!cabal new-test all--write-ghc-environment-files=always
```

# 