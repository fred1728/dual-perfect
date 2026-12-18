cmake_minimum_required(VERSION 3.18)
project(DualPerfect LANGUAGES CXX)
find_package(Eigen3 REQUIRED)
find_package(Boost REQUIRED COMPONENTS serialization)
find_path(NAUTY_INCLUDE traces.h PATH_SUFFIXES nauty REQUIRED)
find_library(NAUTY_LIB nauty REQUIRED)
find_library(GMPXX_LIB gmpxx REQUIRED)
find_library(GMP_LIB gmp REQUIRED)
set(prog PERF_DualPerfectComputation)
add_executable(${prog} src_perfect/${prog}.cpp)
target_compile_features(${prog} PRIVATE cxx_std_20)
target_compile_definitions(${prog} PRIVATE GMP_POOL)
target_include_directories(${prog} PRIVATE ${NAUTY_INCLUDE}
    basic_common_cpp
    basic_common_cpp/src_basic
    basic_common_cpp/src_number
    basic_common_cpp/src_matrix
    basic_common_cpp/src_comb
    basic_common_cpp/src_graph
    basic_common_cpp/sparse-map/include/tsl
    basic_common_cpp/robin-map/include/tsl
    basic_common_cpp/hopscotch-map/include/tsl
    permutalib/src
    src_dualdesc
    src_enum_schemes
    src_group
    src_isotropy
    src_latt
    src_lorentzian
    src_perfect
    src_poly
    src_polydecomp
    src_short
    src_sparse_solver)
target_link_libraries(${prog} PRIVATE Eigen3::Eigen Boost::serialization ${GMPXX_LIB} ${GMP_LIB} ${NAUTY_LIB})
install(TARGETS ${prog} DESTINATION bin)
enable_testing()
add_test(NAME rank3 COMMAND ${prog} --rank 3 complex)
