# Setup

You can use `ffi-experimental` on google-colaboratory.
Try following steps.

1. open colaboratory
2. change runtime to GPU.
3. run following codes.

```
import sys
import os 
os.chdir('/content')
os.environ["LD_LIBRARY_PATH"] += ":/content/ffi-experimental/deps/libtorch/lib:/content/ffi-experimental/deps/mklml/lib"
os.environ["PATH"] += ":/opt/ghc/bin"

!git clone --recursive https://github.com/hasktorch/ffi-experimental.git
!sudo apt -y --allow-downgrades --allow-remove-essential --allow-change-held-packages install locales software-properties-common apt-transport-https
!sudo add-apt-repository -y ppa:hvr/ghc
!sudo apt-get update -qq && apt-get -y --allow-downgrades --allow-remove-essential --allow-change-held-packages install build-essential zlib1g-dev liblapack-dev libblas-dev ghc-8.6.5 cabal-install-head devscripts

os.chdir('/content/ffi-experimental')
sys.path.append('/root/.local/bin')
!cd deps ; ./get-deps.sh -a cu100 -c 
!./setup-cabal.sh
!cabal new-update
!cabal new-build all
```

# Repl

When you run `!cabal new-repl hasktorch`, ghci's prompt is opened.



