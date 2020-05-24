### Steps for Training dVRK PSM arm using Reinforcement Learning

Follow the instructions described in <a href="https://github.com/WPI-AIM/ambf/wiki/Controlling-dVRK-Manipulators">Controlling dVRK Manipulators</a> to load the dVRK models in AMBF. The example shown below is for the PSM which can be spawned by launching AMBF simulator with the index 5.  <br>
The two continuous space RL techniques selected to explore was DDPG and HER with DDPG. For implementing DDPG, it requires the environment to follow a Gym environment structure and needs the environment to inherit the main Gym environment. But for HER with DDPG, it requires a Gym goal environment structure. The figure below shows the workflow that needs to be followed for training a model. <br>

<p align="center">
<img src="https://github.com/VigneshManoj/ambf/wiki/Images/psm_env_workflow.png" alt="Workflow for training Model" width="480">
<figcaption><br>Workflow for creating and training Model for the PSM Environment</figcaption>
</p>
<br>

Prerequisites that needs to be run at start: <br>
<ol>
  <li>Launch roscore (either on default port or custom port):
      <ul>
      <li>roscore -p 11315 </li>
      <li>**NOTE:** Ensure that AMBF and Python code is running the same instance of roscore by sourcing the ROS environment variables (export ROS_MASTER_URI=http://system_name:11315/) </li>
      </ul>
  </li>
  <li>Launch <a href="https://github.com/WPI-AIM/ambf/wiki/Launching-the-Simulator">AMBF</a> and with the flags:
      <ul>
      <li>./ambf_simulator -l 5,22 -p 2000 -t 1 -s 2 --ns /test1/ </li>
      </ul>
  </li>
  <li>Milk</li>
</ol> 


