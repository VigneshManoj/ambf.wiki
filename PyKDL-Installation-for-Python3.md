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
  3. cd <path/to/orocos_kinematics_dynamics/orocos_kdl> 
  4. mkdir build && cd build 
  5. ccmake -DCMAKE_BUILD_TYPE=Release .. 
  6. make -j4 
  7. sudo make install 
  8. cd <path/to/orocos_kinematics_dynamics/python_orocos_kdl> 
  9. mkdir build && cd build 
  10. ccmake -DCMAKE_BUILD_TYPE=Release -DPYTHON_VERSION=3 .. 
  11. make -j4 
  12. Copy the PyKDL.so file present at <path/to/orocos_kinematics_dynamics/python_orocos_kdl/build> into the <path/to/virtual_environment/lib/python-X/site-packages> 
  13. Also copy the PyKDL.so file to the directory where the python script is being executed 

* <b>NOTE</b>: While using ccmake:
	* Edit orocos_kdl_DIR, it should point to <path/to/orocos_kinematics_dynamics/orocos_kdl> 
	* Press 't' for advanced view and edit the PYTHON_EXECUTABLE. It should point to <path/to/virtual_environment/bin/python> 
 
