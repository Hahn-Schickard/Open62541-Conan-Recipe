# mireo async_mqtt conan package

This repository is a fork of [conan-center-index/open62541](https://github.com/conan-io/conan-center-index/tree/master/recipes/open62541) package.
It creates a custom conan package for use within Hahn-Schickard artifactory.

## Available Configuration Options

The same as [conan-center-index/open62541 8dbbe99 commit](https://github.com/conan-io/conan-center-index/blob/8dbbe997462102561ce6abce440263b73b9f8cd1/recipes/open62541/all/conanfile.py)

## Using the package

### Conanfile
#### Conanfile.txt

```txt
[requires]
open62541/1.3.9@hahn-schickard/stable
[generators]
CMakeDeps
CMakeToolchain
[layout]
cmake_layout
```

#### Conanfile.py

```python
from conan import ConanFile
from conan.tools.cmake import cmake_layout


class ExampleRecipe(ConanFile):
    settings = "os", "compiler", "build_type", "arch"
    generators = "CMakeDeps", "CMakeToolchain"

    def requirements(self):
        self.requires("open62541/1.3.9@hahn-schickard/stable")

    def layout(self):
        cmake_layout(self)
```

### Cmake

```cmake
# ...
find_package(open62541 REQUIRED)
# ...
target_link_libraries(YOUR_TARGET open62541::open62541)
```