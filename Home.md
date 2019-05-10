Welcome to the ffi-experimental wiki!

# What is this?

Experimental work on next-gen ffi bindings into the c++ libtorch library in preparation for 0.0.2 which targets the 1.0 backend.

# Approach

## How to cover almost all libtorch-API

Use generated 'Declarations.yaml' spec instead of header parsing for code generation.

## How to connect c++-API of libtorch to haskell

Use inline-cpp functionality to bind the C++ API instead of the C API. 

Benchmark potential template haskell overhead vs. code generating C wrappers for C++ functions.

## Memory Management

# Oprations

## How to update generated codes.

## Test

# Notes

# Issues

# FAQ

* [Junji] Is torch::Tensor the same as at::Tensor?
  * [Junji] Yes.


# Policy to update this document.

Please feel free to write this document.
