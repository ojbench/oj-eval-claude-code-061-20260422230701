cmake_minimum_required(VERSION 3.10)
project(complex_number)

set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Create an executable. We need a source file, so let's create a minimal one.
# We'll create a minimal main.cpp that includes our complex.hpp

# Create the main.cpp file with a simple program that uses complex numbers
file(WRITE ${CMAKE_CURRENT_SOURCE_DIR}/main.cpp "#include \"complex.hpp\"\n#include <iostream>\n\nint main() {\n    sjtu::complex z1(1, 2);\n    sjtu::complex z2(3, 4);\n    \n    std::cout << \"z1 = \" << z1 << std::endl;\n    std::cout << \"z2 = \" << z2 << std::endl;\n    std::cout << \"z1 + z2 = \" << (z1 + z2) << std::endl;\n    \n    return 0;\n}")

add_executable(code main.cpp)