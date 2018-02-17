## ICPSLAM
The performance of icpslam can be manipulated by means of the parameters described in this file.
For an example on how to set them up, check the [provided launch file](https://github.com/YoshuaNava/icpslam/blob/master/launch/icpslam.launch)

#### Debug
- `verbosity_level`

#### Coordinate frames
- `world_frame`
- `map_frame`
- `odom_frame`
- `robot_frame`
- `laser_frame`
- `publish_map_transform`


#### SLAM
- `num_clouds_skip`
- `voxel_leaf_size`
- `keyframes_window`
- `aggregate_clouds`
- `optimization_backend`


#### ROS Odometry/Path topics
- `robot_odom_topic`
- `icp_odom_topic`
- `robot_odom_path_topic`
- `icp_odom_path_topic`
- `true_path_topic`
- `refined_path_topic`


#### Point clouds
- `laser_cloud_topic`
- `prev_cloud_topic`
- `aligned_cloud_topic`
- `increment_cloud_topic`
- `map_cloud_topic`
- `nn_cloud_topic`


#### Pose graph Markers
- `graph_edges_topic`
- `graph_vertices_topic`
- `graph_keyframes_topic`

---

## Gazebo reference frame publisher
- `parent_frame`
- `child_frame`
- `robot_frame`
- `robot_name`
