### Steps for Training dVRK PSM arm using Reinforcement Learning

Follow the instructions described in <a href="https://github.com/WPI-AIM/ambf/wiki/Controlling-dVRK-Manipulators">Controlling dVRK Manipulators</a> to load the dVRK models in AMBF. The example shown below is for the PSM (spawned by launching AMBF simulator with the index 5).  <br>
The two continuous space Reinforcement Learning (RL) techniques selected to explore is DDPG and HER with DDPG. For implementing DDPG, it requires the environment to follow a Gym environment structure and needs the environment to inherit the main Gym environment. But for HER with DDPG, it requires a Gym goal environment structure. The figure below shows the workflow that needs to be followed for training a model. <br>

<p align="center">
<img src="https://github.com/VigneshManoj/ambf/wiki/Images/psm_env_workflow.png" alt="Workflow for training Model" width="480">
<figcaption><br>Workflow for creating and training Model for the PSM Environment</figcaption>
</p>
<br>
Prerequisites: <br>
 <ol>
  <li>If training using GPU, install CUDA, cuDNN
      <ul>
      <li>Ensure compatibility using <a href="https://www.tensorflow.org/install/source#common_installation_problems">TensorFlow link</a></li>
      </ul>
  </li>
  <li>Install <a href="https://wiki.ros.org/melodic/Installation/Ubuntu ">ROS</a> for Ubuntu (tested for Ubuntu 18.04 and ROS Melodic)</li>
  <li>Install SIP and PyKDL for Python3 (<a href="https://github.com/VigneshManoj/ambf/wiki/PyKDL-Installation-for-Python3">Installation of PyKDL for Python3</a>)</li>
  <li>Virtual environment
      <ul>
      <li>pip install virtualenv </li>
      <li>virtualenv -p python3 virtualenv_name</li>
      <li>source /path/to/virtual_environment/bin/activate</li>
      <li>pip install tensorflow==1.14.0</li>
      <li>pip install rospkg </li>
      <li>pip install PyYAML </li>
      <li>pip install matplotlib </li>
      <li> Install <a href="https://stable-baselines.readthedocs.io/en/master/guide/install.html">Stable-Baselines</a> (if the version is 2.10.0, then make sure to apply the <a href="https://github.com/hill-a/stable-baselines/commit/3069a0e859afd23879def492b8c57896a6c45faa">fix for HER</a>)</li>
      </ul>
  </li>
</ol> 

Steps for starting training: <br>
<ol>
  <li>Launch roscore (either on default port or custom port):
      <ul>
      <li>roscore -p 11315 </li>
      <li><b>NOTE:</b> Ensure that AMBF and Python code is running the same instance of roscore by sourcing the ROS environment variables <br> (export ROS_MASTER_URI=http://system_name:11315/)</li>
      </ul>
  </li>
  <li>Launch <a href="https://github.com/WPI-AIM/ambf/wiki/Launching-the-Simulator">AMBF</a> with the flags:
      <ul>
      <li>./ambf_simulator -l 5,22 -p 2000 -t 1 -s 2 --ns /test1/ </li>
      <li>If running AMBF headless, then ./ambf_simulator -l 5,22 -p 2000 -g 0 -t 1 -s 2 --ns /test1/ </li>
      </ul>
  </li>
  <li>Source the virtual environment in a terminal
      <ul>
      <li>source /path/to/virtual_environment/bin/activate</li>
      </ul>
  </li>
  <li>export ROS_MASTER_URI=http://system_name:11315/</li>
  <li>Run the Training code (assuming the algorithm selected is HER with DDPG):
      <ul>
      <li>python3 stable_baseline_her.py</li>
      </ul>
  </li>
  <li>Model should start training and log TensorBoard files at /path/to/ambf/ambf_ros_modules/ambf_comm/scripts/RL/TensorBoard_log_files
      <ul>
      <li>If an OpenCV import error occurs, go to the python files at /path/to/virtual_environment/lib/pythonX/site-packages/stable-baselines: /common/atari_wrappers.py, /gail/dataset/dataset.py and /gail/dataset/record_expert.py <br> And comment the lines: import cv2 and cv2.ocl.setUseOpenCL(False) </li>
      </ul> 
  </li>
  <li>Evaluate the trained model, for example:
      <ul>
      <li>Find the success rate of achieving the goal</li>
      <li>Rewards received over an episode</li>
      </ul>
  </li>
  <li>If results are unsatisfactory:
      <ul>
      <li>Check the TensorBoard log to find anomalies during training</li>
      <li>Restart training from a previous checkpoint</li>
      <li>Restart training with new model parameters</li>
      <li>Try reducing the workspace of the robot</li>
      </ul>
  </li>
</ol> 


