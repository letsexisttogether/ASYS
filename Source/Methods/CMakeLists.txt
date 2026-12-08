set(ASYS_Methods ASYS_Methods)

add_library(${ASYS_Methods} INTERFACE)

add_library(ASYS::Methods ALIAS ${ASYS_Methods})

set_target_properties(${ASYS_Methods} PROPERTIES EXPORT_NAME Methods)

target_compile_features(${ASYS_Methods} INTERFACE cxx_std_23)

file(CREATE_LINK
    ${PROJECT_SOURCE_DIR}/Source/Methods
    ${ASYS_BUILD_INCLUDE_DIR}/ASYS/Methods
    SYMBOLIC
)
