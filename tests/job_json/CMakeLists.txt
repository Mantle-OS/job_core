cmake_minimum_required(VERSION 3.25)

option(JOB_TEST_NLOHMANN_BENCH "Test job::json against nlohmann::json" OFF)
if(JOB_TEST_NLOHMANN_BENCH)
    pkg_check_modules(NlohmannJson REQUIRED IMPORTED_TARGET nlohmann_json)
endif()

set(JOB_JSON_TEST_FILES
    ## BASE
    test_job_json_grammar.cpp
    test_job_json_concepts.cpp
    test_job_json_source_range.cpp
    test_job_json_cursor.cpp

    # lex
    test_job_json_lex_structure.cpp
    test_job_json_lex_string.cpp
    test_job_json_lex_value.cpp

    # kernels
    test_job_json_number_kernel.cpp
    test_job_json_escape_kernel.cpp
    test_job_json_string_kernel.cpp

    # info
    test_job_json_diagnostic.cpp
    # test_job_json_parser_state.cpp

    ## parser madness
    test_job_json_key_dispatch.cpp
    test_job_json_parser_destination_scalar.cpp
    test_job_json_parser_destination_string.cpp
    test_job_json_parser_destination_wrapper.cpp
    test_job_json_object_parser_destination.cpp

    # The parser
    test_job_json_parser_scalar.cpp
    test_job_json_parser_object.cpp
    test_job_json_parser_array.cpp
    test_job_json_parser_map.cpp
    test_job_json_parser_diagnostic.cpp
    test_job_json_parser_depth.cpp

    # what did you say lol
    test_job_json_emitter_scalar.cpp
    test_job_json_emitter_string.cpp
    test_job_json_emitter_object.cpp
    test_job_json_emitter_array.cpp
    test_job_json_emitter_map.cpp
    test_job_json_emitter_wrapper.cpp
    test_job_json_roundtrip.cpp
)

if(JOB_TEST_NLOHMANN_BENCH)
    list(APPEND JOB_JSON_TEST_FILES
        test_nlohmann_fixtures.h
        test_benchmark_jobjson_nlohmann.cpp
        test_alloc_jobjson_nlohmann.cpp
    )
endif()

add_executable(test_job_json
    main.cpp
    ../tests-fast-math-workaround.h
    ../transient_test_file.h
    test_job_json_utils.h
    test_job_json_fixtures.h
    ${JOB_JSON_TEST_FILES}
)

target_compile_options(test_job_json PRIVATE
    -freflection
    -fcontracts
    -fcontract-evaluation-semantic=observe
)

target_link_options(test_job_json PRIVATE
    -fcontracts
    -fcontract-evaluation-semantic=observe
)

set_target_properties(test_job_json PROPERTIES
    CXX_STANDARD 26
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS OFF
)

target_link_libraries(test_job_json PRIVATE
    ${CatchTwo_LIBRARIES}
    Job::Core
)

target_include_directories(test_job_json PRIVATE ${CatchTwo_INCLUDE_DIRS} )

if(JOB_TEST_NLOHMANN_BENCH AND NOT JOB_CI_BUILD)
    target_compile_definitions(test_job_json PRIVATE JOB_TEST_NLOHMANN_BENCH)
endif()

add_test(NAME job_json COMMAND test_job_json)

