# **Installation of PyKDL for Python3**

 

* Source the virtual environment 

* Installing SIP
  1. Download sip-4.19.5 from website (https://www.riverbankcomputing.com/software/sip/download) 
  2. cd <path/to/sip-4.19.5> 
  3. python3 configure.py 
  4. make 
  5. sudo make install 

* Installing PyKDL
  1. May need to install ccmake: sudo apt-get install cmake-curses-gui
  2. Clone orocos kinematics dynamics version 1.3.1 from their github link (https://github.com/orocos/orocos_kinematics_dynamics/releases) 
  3. cd <path/to/orocos_kinematics_dynamics> 
  4. cd orocos_kdl 
  5. mkdir build && cd build 
  6. ccmake -DCMAKE_BUILD_TYPE=Release .. 
  7. make -j4 
  8. sudo make install 
  9. cd <path/to/orocos_kinematics_dynamics/python_orocos_kdl> 
  10. mkdir build && cd build 
  11. ccmake -DCMAKE_BUILD_TYPE=Release -DPYTHON_VERSION=3 .. 
  12. make -j4 
  13. Copy the PyKDL.so file present at <path/to/orocos_kinematics_dynamics/python_orocos_kdl/build> into the <path/to/virtual_environment/lib/python-X/site-packages> 
  14. Also copy the PyKDL.so file to the directory where the python script is being executed 

* NOTE: 
	While using ccmake:
		* Edit the orocos_kdl_DIR. It should point to <path/to/orocos_kinematics_dynamics/orocos_kdl> 
		* Press t for advanced view, then edit the PYTHON_EXECUTABLE. It should point to < path/to/virtual_environment/bin/python> 
 
