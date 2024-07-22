Welcome to the rchsm wiki!

CHSM is a C++ simulation platform for composite hierarchy state machines. An interface is included to allow management of simulations using R, primarily in the form of R6 objects mapped to C++ objects.

The package can be built and installed directly from Github using code similar to the following. You will need to have all the compilation tools necessary for building an R package that includes C code. Note that a custom *src/Makevars* file is used to allow R's basic build tools to find the code in subdirectories of *src* and included them in compilation.

```
install_github(
  repo = "robpayn/rchsm",
  ref = "main",
  subdir = "pkg",
  force = TRUE
)
```

An invalid authentication token will prevent this package from installing directly from Github, even though it is a public project. An invalid PAT from Github can be quickly disabled as follows.

```
Sys.unsetenv("GITHUB_PAT")
```