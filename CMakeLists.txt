# Modern CMake build for CppUnit (based on the CppUnit CMake patch)

cmake_minimum_required(VERSION 3.16)

project(CppUnit VERSION 1.15.1 LANGUAGES C CXX)

option(CPPUNIT_BUILD_SHARED_LIBS "Build CppUnit as a shared library" OFF)
option(CPPUNIT_INSTALL "Install CppUnit headers, library, and CMake package files" ON)

set(CPPUNIT_MAJOR_VERSION ${PROJECT_VERSION_MAJOR})
set(CPPUNIT_MINOR_VERSION ${PROJECT_VERSION_MINOR})
set(CPPUNIT_MICRO_VERSION ${PROJECT_VERSION_PATCH})
set(CPPUNIT_VERSION "${PROJECT_VERSION}")

# Generate include/cppunit/config-auto.h in the build tree (originally done by autoconf)
include(CheckIncludeFile)
include(CheckIncludeFileCXX)
include(CheckCXXSourceCompiles)
include(CheckCSourceCompiles)
include(CheckLibraryExists)

check_include_file_cxx(sstream CPPUNIT_HAVE_SSTREAM)
check_include_file_cxx(strstream CPPUNIT_HAVE_STRSTREAM)
if(CPPUNIT_HAVE_STRSTREAM)
  check_cxx_source_compiles(
    "#include <strstream>
    int main() {
      std::ostrstream message;
      message << \"Hello\";
      return 0;
    }" CPPUNIT_HAVE_CLASS_STRSTREAM)
else()
  set(CPPUNIT_HAVE_CLASS_STRSTREAM 0)
endif()

check_include_file_cxx(cmath CPPUNIT_HAVE_CMATH)
check_include_file(dlfcn.h CPPUNIT_HAVE_DLFCN_H)

check_c_source_compiles(
  "#include <math.h>
  int main() {
    return finite(3);
  }" CPPUNIT_HAVE_FINITE)

check_c_source_compiles(
  "#include <math.h>
  int main() {
    return _finite(3);
  }" CPPUNIT_HAVE__FINITE)

check_include_file_cxx(cxxabi.h CPPUNIT_HAVE_GCC_ABI_DEMANGLE)

check_c_source_compiles(
  "#include <math.h>
  int main() {
    return isfinite(3);
  }" CPPUNIT_HAVE_ISFINITE)

check_library_exists(dl dlopen "" CPPUNIT_HAVE_LIBDL)

check_cxx_source_compiles(
  "namespace Outer {
    namespace Inner {
      int i = 0;
    }
  }
  using namespace Outer::Inner;
  int main() {
    return i;
  }" CPPUNIT_HAVE_NAMESPACES)

check_cxx_source_compiles(
  "#include <typeinfo>
  class Base {
  public:
    Base() {}
    virtual int f() { return 0; }
  };
  class Derived : public Base {
  public:
    Derived() {}
    virtual int f() { return 1; }
  };
  int main() {
    Derived d;
    Base * ptr = &d;
    return typeid(*ptr) == typeid(Derived);
  }" CPPUNIT_HAVE_RTTI)

check_library_exists(dl shl_load "" CPPUNIT_HAVE_SHL_LOAD)
check_include_file_cxx(typeinfo CPPUNIT_USE_TYPEINFO_NAME)

set(CPPUNIT_GENERATED_INCLUDE_DIR "${CMAKE_CURRENT_BINARY_DIR}/include")
configure_file(
  "${CMAKE_CURRENT_SOURCE_DIR}/config/config.h.cmake"
  "${CPPUNIT_GENERATED_INCLUDE_DIR}/cppunit/config-auto.h")

set(cppunit_SRCS
  src/cppunit/AdditionalMessage.cpp
  src/cppunit/Asserter.cpp
  src/cppunit/BriefTestProgressListener.cpp
  src/cppunit/CompilerOutputter.cpp
  src/cppunit/DefaultProtector.h
  src/cppunit/DefaultProtector.cpp
  src/cppunit/DynamicLibraryManager.cpp
  src/cppunit/DynamicLibraryManagerException.cpp
  src/cppunit/Exception.cpp
  src/cppunit/Message.cpp
  src/cppunit/RepeatedTest.cpp
  src/cppunit/PlugInManager.cpp
  src/cppunit/PlugInParameters.cpp
  src/cppunit/Protector.cpp
  src/cppunit/ProtectorChain.h
  src/cppunit/ProtectorContext.h
  src/cppunit/ProtectorChain.cpp
  src/cppunit/SourceLine.cpp
  src/cppunit/StringTools.cpp
  src/cppunit/SynchronizedObject.cpp
  src/cppunit/Test.cpp
  src/cppunit/TestAssert.cpp
  src/cppunit/TestCase.cpp
  src/cppunit/TestCaseDecorator.cpp
  src/cppunit/TestComposite.cpp
  src/cppunit/TestDecorator.cpp
  src/cppunit/TestFactoryRegistry.cpp
  src/cppunit/TestFailure.cpp
  src/cppunit/TestLeaf.cpp
  src/cppunit/TestNamer.cpp
  src/cppunit/TestPath.cpp
  src/cppunit/TestPlugInDefaultImpl.cpp
  src/cppunit/TestResult.cpp
  src/cppunit/TestResultCollector.cpp
  src/cppunit/TestRunner.cpp
  src/cppunit/TestSetUp.cpp
  src/cppunit/TestSuccessListener.cpp
  src/cppunit/TestSuite.cpp
  src/cppunit/TestSuiteBuilderContext.cpp
  src/cppunit/TextOutputter.cpp
  src/cppunit/TextTestProgressListener.cpp
  src/cppunit/TextTestResult.cpp
  src/cppunit/TextTestRunner.cpp
  src/cppunit/TypeInfoHelper.cpp
  src/cppunit/UnixDynamicLibraryManager.cpp
  src/cppunit/ShlDynamicLibraryManager.cpp
  src/cppunit/XmlDocument.cpp
  src/cppunit/XmlElement.cpp
  src/cppunit/XmlOutputter.cpp
  src/cppunit/XmlOutputterHook.cpp
  src/cppunit/Win32DynamicLibraryManager.cpp
)

if(WIN32 AND CPPUNIT_BUILD_SHARED_LIBS)
  list(APPEND cppunit_SRCS src/cppunit/DllMain.cpp)
endif()

if(CPPUNIT_BUILD_SHARED_LIBS)
  set(_cppunit_lib_type SHARED)
else()
  set(_cppunit_lib_type STATIC)
endif()

add_library(cppunit ${_cppunit_lib_type} ${cppunit_SRCS})
add_library(CppUnit::CppUnit ALIAS cppunit)

set_target_properties(cppunit PROPERTIES
  EXPORT_NAME CppUnit
  VERSION ${CPPUNIT_VERSION}
  SOVERSION ${CPPUNIT_MAJOR_VERSION}
  POSITION_INDEPENDENT_CODE ON
)

target_include_directories(cppunit PUBLIC
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  $<BUILD_INTERFACE:${CPPUNIT_GENERATED_INCLUDE_DIR}>
  $<INSTALL_INTERFACE:include>
)

if(WIN32 AND CPPUNIT_BUILD_SHARED_LIBS)
  target_compile_definitions(cppunit
    PRIVATE CPPUNIT_BUILD_DLL
    INTERFACE CPPUNIT_DLL
  )
endif()

if(CPPUNIT_HAVE_LIBDL AND CMAKE_DL_LIBS)
  target_link_libraries(cppunit PUBLIC ${CMAKE_DL_LIBS})
endif()

if(CPPUNIT_INSTALL)
  include(CMakePackageConfigHelpers)

  install(TARGETS cppunit
    EXPORT CppUnitTargets
    RUNTIME DESTINATION bin
    LIBRARY DESTINATION lib
    ARCHIVE DESTINATION lib
  )
  install(DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/include/cppunit"
    DESTINATION include
    FILES_MATCHING PATTERN "*.h"
  )
  install(FILES "${CPPUNIT_GENERATED_INCLUDE_DIR}/cppunit/config-auto.h"
    DESTINATION include/cppunit
  )
  install(EXPORT CppUnitTargets
    FILE CppUnitTargets.cmake
    NAMESPACE CppUnit::
    DESTINATION lib/cmake/CppUnit
  )

  set(_cppunit_config_in "${CMAKE_CURRENT_BINARY_DIR}/CppUnitConfig.cmake.in")
  file(WRITE "${_cppunit_config_in}"
    "@PACKAGE_INIT@\ninclude(\"\${CMAKE_CURRENT_LIST_DIR}/CppUnitTargets.cmake\")\ncheck_required_components(CppUnit)\n")
  configure_package_config_file(
    "${_cppunit_config_in}"
    "${CMAKE_CURRENT_BINARY_DIR}/CppUnitConfig.cmake"
    INSTALL_DESTINATION lib/cmake/CppUnit
  )
  write_basic_package_version_file(
    "${CMAKE_CURRENT_BINARY_DIR}/CppUnitConfigVersion.cmake"
    VERSION ${CPPUNIT_VERSION}
    COMPATIBILITY SameMajorVersion
  )
  install(FILES
    "${CMAKE_CURRENT_BINARY_DIR}/CppUnitConfig.cmake"
    "${CMAKE_CURRENT_BINARY_DIR}/CppUnitConfigVersion.cmake"
    DESTINATION lib/cmake/CppUnit
  )
endif()
