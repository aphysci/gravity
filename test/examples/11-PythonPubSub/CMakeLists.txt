cmake_minimum_required(VERSION 3.17)
project(PythonPubSub)

include(GNUInstallDirs)
include(GravitySupport)


find_package(Gravity QUIET)

file(GLOB PROTO_FILES "${CMAKE_CURRENT_LIST_DIR}/../protobuf/*.proto")

gravity_protobuf_generate(APPEND_PATH LANGUAGE python PROTOC_OUT_DIR "${CMAKE_CURRENT_BINARY_DIR}" GENERATE_EXTENSIONS .py OUT_VAR SRCS PROTOS ${PROTO_FILES})
add_custom_target(${PROJECT_NAME} ALL DEPENDS "${SRCS}")
gravity_add_dependency(${PROJECT_NAME})
set(PY_EXEC python3)
if (WIN32)
    set(PY_EXEC python)
endif()

configure_file(run.sh.in ${PythonPubSub_SOURCE_DIR}/run.sh)
