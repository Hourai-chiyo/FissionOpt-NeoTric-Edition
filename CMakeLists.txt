cmake_minimum_required(VERSION 3.14)
project(FissionOpt)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(xtensor REQUIRED)

add_library(FissionOpt STATIC
  Fission.h
  Fission.cpp
  OptFission.h
  OptFission.cpp
  FissionNet.h
  FissionNet.cpp
)

target_link_libraries(FissionOpt PUBLIC xtensor)
add_executable(Reactor ReactorSuze.cpp)
