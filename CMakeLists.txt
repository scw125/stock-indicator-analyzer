cmake_minimum_required(VERSION 3.16)
project(StockIndicatorAnalyzer)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_AUTOUIC ON)

find_package(Qt5 COMPONENTS Core Gui Widgets PrintSupport REQUIRED)

set(SOURCES
    src/main.cpp
    src/mainwindow.cpp
    src/mainwindow.h
    src/stockdata.cpp
    src/stockdata.h
    src/indicatorbase.h
    src/maindicator.cpp
    src/maindicator.h
    src/macdindicator.cpp
    src/macdindicator.h
    src/kdjindicator.cpp
    src/kdjindicator.h
    src/chartplotter.cpp
    src/chartplotter.h
    src/dataloader.cpp
    src/dataloader.h
    qcustomplot/qcustomplot.h
    qcustomplot/qcustomplot.cpp
)

add_executable(${PROJECT_NAME} ${SOURCES})

target_link_libraries(${PROJECT_NAME}
    Qt5::Core
    Qt5::Gui
    Qt5::Widgets
    Qt5::PrintSupport
)