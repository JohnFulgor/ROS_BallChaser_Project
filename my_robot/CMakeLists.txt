cmake_minimum_required(VERSION 3.0.2)
project(my_robot)

# ROS ve Gazebo_ROS paketlerini bul
find_package(catkin REQUIRED COMPONENTS
  roscpp
  gazebo_ros
)

# Gazebo'nun ana kütüphanelerini bul (Hatanın çözümü burada)
find_package(gazebo REQUIRED)

# Derleyiciye hangi klasörlere bakacağını söyle
include_directories(
  ${catkin_INCLUDE_DIRS}
  ${GAZEBO_INCLUDE_DIRS}
)

# Kütüphane yollarını ekle
link_directories(${GAZEBO_LIBRARY_DIRS})

# Bizim Hello World pluginini kütüphane olarak ekle
add_library(welcome_message src/welcome_message.cpp)
target_link_libraries(welcome_message ${GAZEBO_LIBRARIES})
