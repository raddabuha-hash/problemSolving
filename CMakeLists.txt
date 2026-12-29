
cmake_minimum_required(VERSION 3.10)
project(problemSolving)

if(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/task_one_elec_tracker/main.c")
    add_executable(program "task_one_elec_tracker/main.c")
endif()

if(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/test/main.c")
    add_executable(program2 "test/main.c")
endif()

if(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/test2/main.c")
    add_executable(program3 "test2/main.c")
endif()

if(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/test555/main.c")
    add_executable(program4 "test555/main.c")
endif()
