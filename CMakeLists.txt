# This module is included by the Bok root build.
set(sources
    parse_chp/composition.cpp
    parse_chp/control.cpp
    parse_chp/expression.cpp
    parse_chp/factory.cpp
)
add_library(bok_parse_chp STATIC ${sources})
target_include_directories(bok_parse_chp PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
target_link_libraries(bok_parse_chp PUBLIC bok_parse_expression bok_parse bok_common)

if(BUILD_TESTING)
    set(test_sources
        tests/test_composition.cpp
    )
    if(test_sources)
        add_executable(bok_parse_chp_test ${test_sources})
        target_include_directories(bok_parse_chp_test PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/tests")
        target_link_libraries(bok_parse_chp_test PRIVATE bok_parse_chp bok_parse_expression bok_parse bok_common GTest::gtest_main)
        add_test(NAME parse_chp COMMAND bok_parse_chp_test)
    endif()
endif()
