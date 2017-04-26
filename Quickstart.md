# Quickstart

This is the quickstart guide for the impatient. If you run into problems or prefer more information, please check the more elaborate [Install Guide](Install)

# Getting the Sources

Fork or clone the SDK repo
```
git clone git@github.com:allscale/allscale_sdk.git name-of-your-repo
```
and run the setup script to create example source files
```
cd name-of-your-repo
scripts/setup/run project-name
```

# Writing a Parallel Application

Put the following `pfor`-based "Hello World" code in `code/app/src/project-name.cxx`
````Cpp
#include <iostream>
#include <allscale/api/user/operator/pfor.h>

using namespace allscale::api::user;

int main() {
  pfor(0, 10, [](int i) { 
    std::cout << "Hello World " << i << "!" << std::endl; 
  });
  return 0;
}
````

# Building and Running

Build your application
```
mkdir build
cd build
cmake ../code
make -j4
```
and run it
```
app/project-name
```