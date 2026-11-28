# CrashHandler 模块单元测试配置
# 挂载点：内层 CrashHandler/CrashHandler/CMakeLists.txt（BUILD_TESTS=ON 时），
# 根工程与独立构建都经由内层进来，此处不得被外层重复 add_subdirectory。

find_package(GTest CONFIG REQUIRED)

file(GLOB_RECURSE CRASHHANDLER_TEST_SOURCES CONFIGURE_DEPENDS
    "${CMAKE_CURRENT_SOURCE_DIR}/*.cpp"
    "${CMAKE_CURRENT_SOURCE_DIR}/*.cxx"
    "${CMAKE_CURRENT_SOURCE_DIR}/*.cc"
)

apr_add_test(NAME CrashHandlerTests
    SOURCES ${CRASHHANDLER_TEST_SOURCES}
    LIBS CrashHandler
    LABELS core crash
    WORKING_DIR "${CMAKE_RUNTIME_OUTPUT_DIRECTORY}")
