# LHF CMake Build

LHF utilizes CMake to generate makefiles for each individual library and the project as a whole. CMake locates and identifies suitable compilers for building the project and provides cross-platform functionality for compiling LHF on other operating systems. CMake also provides a unit-test suite that is utilized for testing LHF within the GitHub actions environment.

The project CMake is defined in [LHF/CMakeLists.txt](https://github.com/wilseypa/lhf/blob/master/CMakeLists.txt) 

Each individual library has a CMakeLists.txt file that defines how to build the specific library:


 | Library | Location
 | ------------- | ------------- | 
 |  LHFmain | [LHF/LHFmain/CMakeLists.txt](https://github.com/wilseypa/lhf/blob/master/LHFmain/CMakeLists.txt) | 
 |  Complex | [LHF/Complex/CMakeLists.txt](https://github.com/wilseypa/lhf/blob/master/Complex/CMakeLists.txt) | 
 |  Pipes   | [LHF/Pipes/CMakeLists.txt](https://github.com/wilseypa/lhf/blob/master/Pipes/CMakeLists.txt) | 
 |  Preprocessing | [LHF/Preprocessing/CMakeLists.txt](https://github.com/wilseypa/lhf/blob/master/Preprocessing/CMakeLists.txt) | 
 |  Utils   | [LHF/Utils/CMakeLists.txt](https://github.com/wilseypa/lhf/blob/master/Utils/CMakeLists.txt) | 
 |  cmake_tests | [LHF/cmake_tests/CMakeLists.txt](https://github.com/wilseypa/lhf/blob/master/cmake_tests/CMakeLists.txt) | 

### REQUIREMENTS 

- C++14
  
- CMake

- OpenMPI (if build / run for distributed)

---
			  
### COMPILING 

	##    cmake .
	##    make

---

###  RUNNING 

	##    cd LHF
	##    ./LHF <args>

---