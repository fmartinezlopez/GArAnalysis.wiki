Your new `CMakeLists.txt` should look something like this:
```
set(MyModule_implementation_files
  GArTKIBase.cxx)

set(MyModule_header_files
  GArTKIBase.h)

add_library(CAFAnaMyModule SHARED ${MyModule_implementation_files})
target_link_libraries(CAFAnaMyModule
  CAFAnaCore)

set_target_properties(CAFAnaMyModule PROPERTIES
  PUBLIC_HEADER "${MyModule_header_files}")

if(DEFINED USE_OPENMP AND USE_OPENMP)
  target_compile_options(CAFAnaMyModule BEFORE PUBLIC -DUSE_PREDINTERP_OMP -fopenmp)
endif()

install(TARGETS CAFAnaMyModule 
  LIBRARY DESTINATION lib/
  PUBLIC_HEADER DESTINATION include/CAFAna/MyModule/)
```