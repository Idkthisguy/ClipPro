cmake_minimum_required(VERSION 3.40)
project(clippro LANGUAGES CXX)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(SDL3 CONFIG REQUIRED)
find_package(imgui CONFIG REQUIRED)
find_package(FFMPEG REQUIRED)
find_package(nlohmann_json CONFIG REQUIRED)
find_package(implot CONFIG REQUIRED)

add_executable(clippro
    src/main.cpp
)

target_link_libraries(clippro PRIVATE
    SDL3::SDL3
    imgui::imgui
    ${FFMPEG_LIBRARIES}
    nlohmann_json::nlohmann_json
    implot::implot
)