cmake_minimum_required(VERSION 3.21)

project(SendVideoToQmlWithQThread VERSION 0.1 LANGUAGES CXX)

set(CMAKE_AUTOUIC ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

cmake_policy(SET CMP0135 NEW)

find_package(Qt6 REQUIRED COMPONENTS Quick Multimedia)
find_package(OpenCV HINTS $ENV{OPENCV_CMAKE_PATH})
if(OpenCV_FOUND)
    set(OPENCV_ENABLED ON)
else()
    set(OPENCV_ENABLED OFF)
endif()

qt_standard_project_setup(REQUIRES 6.8)

qt_add_executable(${PROJECT_NAME} ${EXE_OPTIONS}
    main.cpp
)

target_sources(${PROJECT_NAME} PRIVATE
    ${CMAKE_SOURCE_DIR}/opencvimageprovider.h ${CMAKE_SOURCE_DIR}/opencvimageprovider.cpp
    ${CMAKE_SOURCE_DIR}/videostreamer.h ${CMAKE_SOURCE_DIR}/videostreamer.cpp
)

qt_policy(SET QTP0004 NEW)

qt_add_qml_module(${PROJECT_NAME}
    URI demo
    VERSION 1.0
    RESOURCES qml.qrc
)

target_link_libraries(${PROJECT_NAME}
    PRIVATE Qt6::Quick
    PRIVATE Qt6::Multimedia
)

if(${OPENCV_ENABLED})
    target_link_libraries(${PROJECT_NAME} PRIVATE ${OpenCV_LIBS})
    target_compile_definitions(${PROJECT_NAME} PRIVATE OPENCV_ENABLED=1)
endif()

function(add_opencv target)
    if(OPENCV_ENABLED)
        message(STATUS "Add OpenCV libraries to target ${target}")
        target_link_libraries(${target} PRIVATE ${OpenCV_LIBS})
        target_compile_definitions(${target} PRIVATE OPENCV_ENABLED=1)
    endif()
endfunction()

add_opencv(${PROJECT_NAME})

include(GNUInstallDirs)
install(TARGETS ${PROJECT_NAME}
    BUNDLE DESTINATION .
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)
