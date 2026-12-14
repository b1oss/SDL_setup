# Git clone
# 
# Create src and include folders -> mkdir src include
# git clone https://github.com/libsdl-org/SDL.git thirdparty/SDL
# git clone --recurse-submodules https://github.com/libsdl-org/SDL_mixer.git thirdparty/SDL_mixer
# git clone --recurse-submodules https://github.com/libsdl-org/SDL_ttf.git thirdparty/SDL_ttf
# git clone --recurse-submodules https://github.com/libsdl-org/SDL_image.git thirdparty/SDL_image

# mkdir build
# cd build/

# cmake -G "MinGW Makefiles" ..
# cmake -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Debug ..
# cmake -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Debug .. --debug-output -----> mingw32-make VERBOSE=1
# cmake -G "Visual Studio 17 2022" -DCMAKE_BUILD_TYPE=Release ..

# MSVC
# cmake -S . -B build -G "Visual Studio 18 2026" -A x64
# cmake --build build --config Debug
# cmake --build build --config Release

cmake_minimum_required(VERSION 3.16)

project(ProjectName VERSION 1.0  LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Release>:Release>")
set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")


set(BUILD_SHARED_LIBS OFF)
set(SDL_STATIC ON)

# SDL vendored/
add_subdirectory(thirdparty/SDL EXCLUDE_FROM_ALL)
# add_subdirectory(thirdparty/SDL_image EXCLUDE_FROM_ALL)
add_subdirectory(thirdparty/SDL_mixer EXCLUDE_FROM_ALL)
add_subdirectory(thirdparty/SDL_ttf EXCLUDE_FROM_ALL)

include_directories(${PROJECT_SOURCE_DIR}/include)

file(GLOB_RECURSE CPP_SOURCES ${PROJECT_SOURCE_DIR}/src/*.cpp)

set(SOURCES ${CPP_SOURCES})

add_executable(${PROJECT_NAME} main.cpp ${SOURCES})

target_compile_features(${PROJECT_NAME} PRIVATE cxx_std_17)

target_link_libraries(${PROJECT_NAME}
    PRIVATE
    SDL3_ttf::SDL3_ttf
    SDL3_mixer::SDL3_mixer
    SDL3::SDL3-static
)

add_custom_command(TARGET ${PROJECT_NAME} POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_directory
        ${CMAKE_SOURCE_DIR}/assets
        $<TARGET_FILE_DIR:${PROJECT_NAME}>/assets
)