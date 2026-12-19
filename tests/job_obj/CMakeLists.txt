cmake_minimum_required(VERSION 3.25)

option(JOB_CORE_TEST_QT "Link and bring in QtCore to test against sgnals and its meta system" OFF)
if(JOB_CORE_TEST_QT)
    set(CMAKE_AUTOMOC ON)
    find_package(Qt6 6.2 COMPONENTS Core REQUIRED)
    list(APPEND JOB_CORE_TEST_OBJECTS
        q_test_base.h
        q_test_base.cpp
        test_q_object.cpp
    )
endif()

set(JOB_CORE_TEST_OBJECTS
    test_job_object_fixtures.h
    test_job_base_obj.cpp
    test_job_signal.cpp
    test_job_object.cpp
    test_job_light_object.cpp
    test_job_binary.cpp
    test_job_obj_grammar.cpp
    test_job_obj_members.cpp
    test_job_obj_class.cpp
    test_job_obj_ptr.cpp
    test_job_obj_json.cpp
)

add_executable(test_job_obj
    main.cpp
    ${JOB_CORE_TEST_OBJECTS}
)


target_compile_options(test_job_obj PRIVATE -freflection -fcontracts)
target_link_options(test_job_obj PRIVATE -fcontracts)

set_target_properties(test_job_obj PROPERTIES
    CXX_STANDARD 26
    CXX_STANDARD_REQUIRED ON
)

target_link_libraries(test_job_obj PRIVATE
    ${CatchTwo_LIBRARIES}
    Job::Core
)

if(JOB_CORE_TEST_QT)
    target_link_libraries(test_job_obj PRIVATE Qt6::Core)
endif()

target_include_directories(test_job_obj PRIVATE
    ${CatchTwo_INCLUDE_DIRS}
)

add_test(NAME job_obj COMMAND test_job_obj)
