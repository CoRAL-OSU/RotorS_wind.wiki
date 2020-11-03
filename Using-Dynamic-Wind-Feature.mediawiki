The simulator is capable of loading time varying wind. Please look [here](https://github.com/ethz-asl/rotors_simulator/wiki/Adding-a-custom-wind-field-to-your-world) for details of wind field data structure. Body drag is incorporated into updated wind_plugin file. Additional user defined parameters can be edited from the mav_with_wind_gust.gazebo file which can be found at the folder rotors_simulator/rotors_description/urdf. The simulator loads wind file as user specified time interval, the time interval must be equal to the time resolution of field data. Number of the file indicates the total time span of wind data, if the simulation time goes beyond the dynamic wind profile time, data loading starts over from t=1. 

The multi-rotor pose (position and orientation) and wind velocity is recorded as rosbag, to convert rosbag to csv, please go to this [Utility Repo](https://github.com/a-tab-a/Utilities-NRI.git).

**Wind Plugin Macro**

Here is an example of the extended plugin macro to be edited from mav_with_wind_gust.gazebo to define numerous necessary user-defined variables:
 <xacro:wind_plugin_macro
    namespace="${namespace}"
    xyz_offset="0 0 0"
    wind_force_pub_topic = "myWindForce"
    wind_speed_pub_topic = "myWindSpeed"
    wind_direction="0 1 0"
    wind_force_mean="0.1"
    wind_gust_direction="1 1 0"
    wind_gust_duration="10"
    wind_gust_start="10"
    wind_gust_force_mean="20"
    drag_coefficient="0.05 0 0 0 0.05 0 0 0 0.01"
    wind_update_interval="1.0"
    dynamic_file_number="1800"
    virtual_height="0"    
    use_custom_static_wind_field="true"
    custom_wind_field_path="$(find rotors_gazebo)/hemicyl/"> <!--loaction/folder/for/the/wind/data-->
  </xacro:wind_plugin_macro>