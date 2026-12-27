
cmake_minimum_required(VERSION 3.10)
project(NEW)

add_executable(program "electricity usage tracker/main.c")
add_executable(program2 "kal/main.c")
add_executable(program3 "printTriangle/main.c")
add_executable(program4 "temp/main.c")
if(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/calculateFractional/main.c")
    add_executable(program5 "calculateFractional/main.c")
endif()

if(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/reversenumber/main.c")
    add_executable(program6 "reversenumber/main.c")
endif()
if(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/celciust_Faranheit/main.c")
    add_executable(program7 "celciust_Faranheit/main.c")
endif()