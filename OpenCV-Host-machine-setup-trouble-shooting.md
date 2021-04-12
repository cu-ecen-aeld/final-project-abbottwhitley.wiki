### Get OpenCV Version
abbottjc@abbottjc-VirtualBox:~$ pkg-config --modversion opencv
3.4.13

### Install opencv
https://learnopencv.com/install-opencv3-on-ubuntu/

### Error obtaining opencv in pkg-config search path
abbottjc@abbottjc-VirtualBox:~/CU_Boulder/opencv/samples/cpp/example_cmake$ pkg-config --cflags opencv
Package opencv was not found in the pkg-config search path.
Perhaps you should add the directory containing `opencv.pc'
to the PKG_CONFIG_PATH environment variable
No package 'opencv' found
https://stackoverflow.com/questions/15320267/package-opencv-was-not-found-in-the-pkg-config-search-path


**Need to add opencv.pc to the PKG_CONFIG_PATH environment variable**
https://askubuntu.com/questions/210210/pkg-config-path-environment-variable
abbottjc@abbottjc-VirtualBox:~/CU_Boulder/opencv$ find -name opencv.pc
./build/unix-install/opencv.pc

$ OPENCV_PC=/home/abbottjc/CU_Boulder/opencv/build/unix-install/
$ export PKG_CONFIG_PATH=$OPENCV_PC

### Also had issues finding the libopencv_highgui.so.3.4 lib
abbottjc@abbottjc-VirtualBox:~/CU_Boulder/opencv/samples/cpp/example_cmake$ ./opencv_example
./opencv_example: error while loading shared libraries: libopencv_highgui.so.3.4: cannot open shared object file: No such file or directory

**Need to add libopencv_highgui.so.3.4 to the LD_LIBRARY_PATH environment variable**
https://stackoverflow.com/questions/61624400/libopencv-highgui-so-3-4-cannot-open-shared-object-file-no-such-file-or-direct
abbottjc@abbottjc-VirtualBox:~/CU_Boulder/opencv$ find -name libopencv_highgui.so.3.4
./build/lib/libopencv_highgui.so.3.4
$ OPENCV_LIB=/home/abbottjc/CU_Boulder/opencv/build/lib
$ export LD_LIBRARY_PATH=$OPENCV_LIB


abbottjc@abbottjc-VirtualBox:~/CU_Boulder/opencv$ pkg-config --cflags opencv
-I/installation/OpenCV-/include/opencv -I/installation/OpenCV-/include

abbottjc@abbottjc-VirtualBox:~/CU_Boulder/opencv$ pkg-config --libs opencv
-L/installation/OpenCV-/lib -lopencv_stitching -lopencv_superres -lopencv_videostab -lopencv_aruco -lopencv_bgsegm -lopencv_bioinspired -lopencv_ccalib -lopencv_cvv -lopencv_dnn_objdetect -lopencv_dpm -lopencv_highgui -lopencv_videoio -lopencv_face -lopencv_freetype -lopencv_fuzzy -lopencv_hdf -lopencv_hfs -lopencv_img_hash -lopencv_line_descriptor -lopencv_optflow -lopencv_reg -lopencv_rgbd -lopencv_saliency -lopencv_sfm -lopencv_stereo -lopencv_structured_light -lopencv_phase_unwrapping -lopencv_surface_matching -lopencv_tracking -lopencv_datasets -lopencv_text -lopencv_dnn -lopencv_plot -lopencv_xfeatures2d -lopencv_shape -lopencv_video -lopencv_ml -lopencv_ximgproc -lopencv_xobjdetect -lopencv_objdetect -lopencv_calib3d -lopencv_imgcodecs -lopencv_features2d -lopencv_flann -lopencv_xphoto -lopencv_photo -lopencv_imgproc -lopencv_core





### Cmake Issues

CMake Error at CMakeLists.txt:10 (find_package):
  By not providing "FindOpenCV.cmake" in CMAKE_MODULE_PATH this project has
  asked CMake to find a package configuration file provided by "OpenCV", but
  CMake did not find one.

  Could not find a package configuration file provided by "OpenCV" with any
  of the following names:

    OpenCVConfig.cmake
    opencv-config.cmake

  Add the installation prefix of "OpenCV" to CMAKE_PREFIX_PATH or set
  "OpenCV_DIR" to a directory containing one of the above files.  If "OpenCV"
  provides a separate development package or SDK, be sure it has been
  installed.

**Had to set the OpenCV_DIR Environment variable**
export OpenCV_DIR=/home/abbottjc/CU_Boulder/opencv/build
https://stackoverflow.com/questions/8711109/could-not-find-module-findopencv-cmake-error-in-configuration-process


cmake <source dir>
cmake --build .

From <https://cmake.org/cmake/help/latest/guide/tutorial/index.html> 




Compiling opencv application with GNU make
