Welcome to the ffi-experimental wiki!

# What is this?

Experimental work on next-gen ffi bindings into the c++ libtorch library in preparation for 0.0.2 which targets the 1.0 backend.

# Approach

## Support almost all libtorch-API

Use generated 'Declarations.yaml' spec instead of header parsing for code generation.

## The method of connecting c++-API of libtorch to haskell

Use inline-c-cpp functionality to bind the C++ API instead of the C API. 
inline-c-cpp generates cpp-codes and haskell-codes at compilation time.
To generate the codes, it uses template-haskell.

Technically, symbols of cpp-codes are wrapped by 'extern "C"'.
See [How to mix C and C++](https://isocpp.org/wiki/faq/mixing-c-and-cpp).
The generated haskell-codes use [FFI](https://wiki.haskell.org/Foreign_Function_Interface).

Benchmark potential template haskell overhead vs. code generating C wrappers for C++ functions.

## Memory Management

Use garbage collection of GHC.

# Operations

## Update generated codes.

```
# Download libtorch-binary and generate 'Declarations.yaml'
> pushd deps
> ./get-deps.sh 
> popd
# Generate ffi-codes to output-direcotory.
> stack exec codegen-exe
# Check difference and copy the generated codes.
> diff -r output/Aten ffi/src/Aten
> cp -r output/Aten ffi/src/
# Build and test
> stack test ffi
```

## Test

# Files

# Notes

# Issues

* Integrate this ffi to hasktorch/hasktorch.

# FAQ

* [Junji] What does generated function's suffix mean? e.g. tts of add_tts.
  * [Junji] 
* [Junji] Is torch::Tensor the same as at::Tensor?
  * [Junji] Yes.

# References

* https://pytorch.org/cppdocs/


# Policy

Please feel free to write this document.
