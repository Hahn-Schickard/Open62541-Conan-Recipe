# open62541 conan package

This repository is a fork of [conan-center-index/open62541 8dbbe99 commit](https://github.com/conan-io/conan-center-index/blob/8dbbe997462102561ce6abce440263b73b9f8cd1/recipes/open62541/all/conanfile.py) repository

## Available Configuration Options

The same as [conan-center-index/open62541 8dbbe99 commit](https://github.com/conan-io/conan-center-index/blob/8dbbe997462102561ce6abce440263b73b9f8cd1/recipes/open62541/all/conanfile.py)

* `shared` - builds dynamically linked targets, not available for Windows systems
* `fPIC` - enables Position Independent Code, used in conjunction with `shared`
* `historize` - enables node OPC UA historization service (required database configuration)
* `logging_level` - configures the logging level, available values: 
    * `Fatal`
    * `Error`
    * `Warning`
    * `Info`
    * `Debug`
    * `Trace`
* `subscription` - enables OPC UA subscription service, available values: 
    * `"Events"` to enable event subscriptions in addition to normal subscription service
    * `"alarms,conditions,events"` to enable alarm, condition and event subscriptions in addition to normal subscription service
* `methods` - enables OPC UA method call service
* `dynamic_nodes` - enable dynamic node creation
* `single_header` - generates a single include header, instead of multiple ones
* `multithreading` - configures single/multi-threaded API generation, available values: 
    * `"None"` - configured for single thread use
    * `"Threadsafe"` - configured for multi-threaded use
    * `"Internal threads` - configured for multi-threaded use with internal worker threads
* `imutable_nodes` - disables the ability to change node values after creation
* `web_socket` - enables `opc.wss` protocol usage
* `discovery` - enables local discovery server, available values:
    * `True` -  enables local discovery server
    * `False` - disables local discovery server
    * `"multicast"` - enables multicast discovery server
    * `"semaphore"` - enables local discovery server with thread-safe API 
    * `"multicast,semaphore"` - enables multicast discovery server with thread-safe API
* `query` - enables OPC UA query service
* `encryption` - enables secure communication policies, available values:
    * `False` - disables encryption
    * `"openssl"` - uses openssl library as an encryption provider
    * `"mbedtls"` - uses mbedtls library as an encryption provider
* `json_support` - enables JSON based OPC UA message and server configuration encoding
* `pub_sub` - enables OPC UA PubSub communication model, available values:
    * `False` - disables PubSub
    * `"Simple"` - enables basic PubSub
    * `"Ethernet"` - enables Ethernet-based UADP transport for PubSub
    * `"Ethernet_XDP"` - enables Ethernet-based UADP transport with the XDP (eXpress Data Path) high-performance packet processing for PubSub
* `pub_sub_encryption` - enables PubSub message encryption
* `data_access` - enables OPC UA Data Access service
* `compiled_nodeset_descriptions` - enables human readable descriptions for generated nodes, overrides `namespace_zero` option to `"FULL"`
* `namespace_zero` - generates the chosen node namespace, available values:
    * `"MINIMAL"` - generates the bare essential nodes
    * `"REDUCED"` - generates most standard Object Nodes, essential DataTypes and ReferenceTypes
    * `"FULL"` - generates the full available namespace
* `embedded_profile` - compiles the library for resource-constrained targets
* `typenames` - enables node type name information in the address space
* `hardening` - enables C compiler hardening
* `cpp_compatible` - compiles the library with C++ compiler instead of C
* `readable_statuscodes` - enables human readable OPC UA StatusCode descriptions
* `parsing` - enables OPC UA message decoding
* `nodeset_loader` - enables loading XML Nodes at runtime

## Building the package
> [!IMPORTANT] 
> Only run the following commands **inside** the root directory of this project.

> [!WARNING]
> Running the following commands outside the root directory of this project will either fail or create conan packages for other conan recipes.

To build the package locally, run the following command inside the project root:

`conan create . --version=1.4.14 --user=hahn-schickard --channel=stable --build=missing`

## Using the package
> [!IMPORTANT] 
> **DO NOT** use the following instructions inside this project directory. 
> Only run the following commands outside this project directory. 

> [!WARNING]
> Running the following commands inside this project directory will fail.

To consume the package, define either `conanfile.txt` or `conanfile.py` files in your project and use conan to install the package. 

This can be done by running the following in your project directory: 

`conan install . --output-folder=build --build=missing`

This will install all of the dependencies inside the `build` directory, from which you can run the following cmake command to generate your build rules:

`cmake .. -DCMAKE_TOOLCHAIN_FILE="conan_toolchain.cmake"`

And once that is successful, the following cmake command to build your project: 

`cmake --build .`

### Conanfile
#### Conanfile.txt

```ini
[requires]
open62541/1.4.14@hahn-schickard/stable

[generators]
CMakeDeps
CMakeToolchain

[layout]
cmake_layout

[options]
open62541/*:shared=False
open62541/*:fPIC=True
open62541/*:historize=False
open62541/*:logging_level="Info"
open62541/*:subscription=True
open62541/*:methods=True
open62541/*:dynamic_nodes=True
open62541/*:single_header=False
open62541/*:multithreading="None"
open62541/*:imutable_nodes=False
open62541/*:web_socket=False
open62541/*:discovery="sempahore"
open62541/*:query=False
open62541/*:encryption=False
open62541/*:json_support=False
open62541/*:pub_sub_encryption=False
open62541/*:data_access=True
open62541/*:compiled_nodeset_descriptions=True
open62541/*:namespace_zero= "FULL"
open62541/*:embedded_profile=False
open62541/*:typenames=True
open62541/*:hardening=True
open62541/*:cpp_compatible=False
open62541/*:readable_statuscodes=True
open62541/*:parsing=False
open62541/*:nodeset_loader=False
open62541/*:use_dbus=False
```

#### Conanfile.py

```python
from conan import ConanFile
from conan.tools.cmake import cmake_layout


class ExampleRecipe(ConanFile):
    settings = "os", "compiler", "build_type", "arch"
    generators = "CMakeDeps", "CMakeToolchain"

    def requirements(self):
        self.requires("open62541/1.4.14@hahn-schickard/stable")

     def configure(self):
        self.options["open62541/*"].shared=False
        self.options["open62541/*"].fPIC=True
        self.options["open62541/*"].historize=False
        self.options["open62541/*"].logging_level="Info"
        self.options["open62541/*"].subscription=True
        self.options["open62541/*"].methods=True
        self.options["open62541/*"].dynamic_nodes=True
        self.options["open62541/*"].single_header=False
        self.options["open62541/*"].multithreading="None"
        self.options["open62541/*"].imutable_nodes=False
        self.options["open62541/*"].web_socket=False
        self.options["open62541/*"].discovery="sempahore"
        self.options["open62541/*"].query=False
        self.options["open62541/*"].encryption=False
        self.options["open62541/*"].json_support=False
        self.options["open62541/*"].pub_sub_encryption=False
        self.options["open62541/*"].data_access=True
        self.options["open62541/*"].compiled_nodeset_descriptions=True
        self.options["open62541/*"].namespace_zero= "FULL"
        self.options["open62541/*"].embedded_profile=False
        self.options["open62541/*"].typenames=True
        self.options["open62541/*"].hardening=True
        self.options["open62541/*"].cpp_compatible=False
        self.options["open62541/*"].readable_statuscodes=True
        self.options["open62541/*"].parsing=False
        self.options["open62541/*"].nodeset_loader=False
        self.options["open62541/*"].use_dbus=False

    def layout(self):
        cmake_layout(self)
```

### Cmake

Once installed, conan will provide the cmake package and targets. This will be exposed as a standard CMake package. 

Add the following line to your `CMakeLists.txt` to find the package: 

```cmake
find_package(open62541 REQUIRED)
```

Add the following line to your `CMakeLists.txt` to link the library to your target:

```cmake
target_link_libraries(YOUR_TARGET open62541::open62541)
```
