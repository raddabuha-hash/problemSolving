
cmake_minimum_required(VERSION 3.10)
project(problemSolving)

if(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/task_one_elec_tracker/main.c")
    add_executable(program "task_one_elec_tracker/main.c")
endif()
