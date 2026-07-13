# Weekly Progress Log

> Update this file **every week**. Add a new entry at the top for each week.
> This is the first thing we check during review. Keep it honest and specific — it also feeds your attendance record (Rule 1).

**How to use:** copy the *Week template* block below for each new week. Newest week goes at the top.

---

## Week template — copy me

### Week N — YYYY-MM-DD

**Attended this week's meeting:** Yes / No (if No, did you email leave? Yes / No)

**Progress this week**
- _What did you actually do / finish?_

**Challenges & blockers**
- _What got in the way? What are you stuck on?_

**Next steps**
- _What will you do next week?_

**Hours spent (optional):** _e.g. 6h_

**Links (optional):** _commits, notebooks, docs, datasets..._

---

<!-- =================  YOUR ENTRIES BELOW  ================= -->

### Week 1 — 2026-06-15

**Attended this week's meeting:** Yes

**Progress this week**
- Completed basic Ubuntu terminal operation exercises, mastered core commands including `pwd`, `ls`, `cd`, `mkdir` and `grep`, and formed the habit of using Tab for auto-completion and arrow keys for command history recall.
- Finished native deployment and verification of the ROS2 Humble environment, ran system self-check via `ros2 doctor`, and confirmed the `ROS_DISTRO` environment variable and basic functions work properly.
- Set up the standard ROS2 workspace `~/ros2_ws`, mastered the `colcon build` compilation workflow, and built the muscle memory of sourcing `install/setup.bash` after every build.
- Ran the official talker/listener minimum demo, verified the node publish-subscribe communication mechanism, and directly observed the runtime status of ROS2 message flow.

**Challenges & blockers**
- Frequently encountered "ros2: command not found" errors in new terminals, as I initially did not understand the rule that the ROS2 environment must be sourced separately for each terminal.
- Received locale-related warnings from `ros2 doctor`, and wasted extra time troubleshooting non-critical issues since I could not distinguish between warnings and errors at first.
- Had vague understanding of the division of labor among the `src`, `build` and `install` directories in the workspace, and confused the roles of compilation and environment sourcing.

**Next steps**
- Systematically learn core concepts of the ROS2 computation graph, and master the functional differences and applicable scenarios of nodes, topics, services and actions.
- Learn to visualize system computation graphs with `rqt_graph`, and run the ground robot simulation demo.
- Write the first custom ROS2 node to implement basic message publishing and subscription functions.

**Hours spent:** 4h

**Links:** ROS2 Research Bootcamp Handout Chapter 1, Official ROS2 Humble Installation Documentation

---

### Week 2 — 2026-06-22

**Attended this week's meeting:** Yes

**Progress this week**
- Established the core "everything is a graph" worldview of ROS2, clarified the positioning of five core components (node, topic, service, action, parameter), and mastered the scenario-based selection method for the three communication mechanisms.
- Proficiently used command-line debugging tools such as `ros2 node list` and `ros2 topic list`, and can fully inspect the node and topic topology of the system computation graph via `rqt_graph`.
- Ran the ground robot bringup simulation demo, viewed the robot model and LiDAR point cloud in RViz2; controlled the robot movement via `teleop_twist_keyboard` and verified the real-time changes of `/odom` odometry data simultaneously.
- Created the custom Python package `week1_echo`, implemented the minimum publisher and subscriber nodes, and verified that the nodes can join the computation graph normally and complete message forwarding.

**Challenges & blockers**
- Had vague understanding of QoS (Quality of Service) policies at the initial stage, and did not understand the selection logic of best effort for sensor data and reliable for control commands.
- Custom packages could not be recognized by the system after compilation, which was finally resolved after confirming that the install directory of the workspace was not sourced.
- Subscription failed due to topic name mismatch during node debugging, and later mastered the troubleshooting method of checking topic names and message types with `ros2 topic info`.

**Next steps**
- Learn the TF2 transform system, and understand the division of labor and publishing logic of the three-layer coordinate system: `map`, `odom` and `base_link`.
- Master the structure and function of URDF, and learn how to integrate and verify sensor frames.
- Write a sensor data processing node to implement filtering and forwarding of LiDAR data.

**Hours spent:** 8h

**Links:** ROS2 Research Bootcamp Handout Chapter 2, ground_robot simulation sample code, source code of week1_echo practice package

---

### Week 3 — 2026-06-29

**Attended this week's meeting:** Yes

**Progress this week**
- Understood the design value of the TF2 transform system, mastered the standard TF tree structure of `map -> odom -> base_link -> sensor_frame`, and clarified the publisher and feature differences of each transform segment.
- Proficiently used `tf2_tools view_frames` to export and analyze TF trees, distinguished the functions of dynamic `/tf` and static `/tf_static` transforms, and can monitor static installation relationships via command line.
- Mastered the core functions of URDF/xacro, understood the meaning of key fields (link, joint, parent/child, origin), and clarified the pipeline where `robot_state_publisher` converts URDF into TF transforms.
- Ran the LiDAR data filtering node, implemented topic forwarding and data processing from `/scan` to `/scan_filtered`, and verified that the processed data can be visualized normally in RViz2.
- Completed supporting exercises of sensor frame addition and point cloud processing, and mastered the development specification that processed data must retain `header.frame_id` and timestamp.

**Challenges & blockers**
- Confused the responsibilities of `map->odom` and `odom->base_link` at the initial stage, and could not distinguish the application scenarios of global correction and local continuous estimation.
- Frequently encountered "frame does not exist" errors during debugging, which were finally located to reversed parent-child joint relationships in URDF and incorrect model loading by `robot_state_publisher`.
- The filtered point cloud could not be displayed in RViz2, and the investigation found that the `frame_id` of the original data was not inherited when publishing the message.

**Next steps**
- Systematically learn the overall architecture of the Nav2 navigation stack, and sort out the computation graph of the full localization, mapping, planning and control pipeline.
- Understand the working logic of SLAM mapping and AMCL localization, and clarify the functional differences of different map types.
- Master the difference between global path planning and local trajectory control, and understand the role of behavior trees in navigation tasks.

**Hours spent:** 10h

**Links:** ROS2 Research Bootcamp Handout Chapter 3, sample code of scan_filter_node, exported TF tree verification files

---

### Week 4 — 2026-07-06

**Attended this week's meeting:** Yes

**Progress this week**
- Sorted out the complete computation graph of the localization system, clarified the division of labor between local odometry (`odom->base_link`) and global localization (`map->odom`), and mastered the engineering rule that each TF edge can only have one authoritative publisher.
- Understood the core logic of SLAM mapping, distinguished the functional differences between static occupancy grid maps, global costmaps and local costmaps, and mastered the switching process between mapping mode and localization mode.
- Clarified the core differences between global Path and local Trajectory, and understood the two-level planning architecture where the global planner generates geometric paths and the local controller outputs `/cmd_vel` commands.
- Learned the positioning and minimum execution logic of Nav2 behavior trees, understood their roles in task orchestration, failure recovery and replanning, and distinguished the responsibility boundaries between behavior trees and planning/control algorithms.
- Established a full-pipeline computation graph understanding of Nav2, and sorted out the input/output and data flow relationships of the five modules: localization, mapping, planning, control and behavior tree.
- Learned the general implementation template for ROS2 research topics, and studied the core difficulties and minimum deliverable standards of 6 typical research directions.

**Challenges & blockers**
- Easily confused the concepts of static maps, global costmaps and local costmaps at the initial stage, and could not quickly locate the source of navigation anomalies.
- Had insufficient understanding of behavior tree node states (SUCCESS/FAILURE/RUNNING) and replanning trigger mechanisms.
- With the increased number of nodes in the computation graph after multi-module combination, it was difficult to sort out the core data flow and TF ownership at the beginning.

**Next steps**
- Run through the full SLAM mapping workflow, save the built map and start AMCL localization based on the static map.
- Verify the Nav2 point-to-point navigation function, and map the actual running nodes and topic pipelines with `rqt_graph`.
- Select a preliminary research direction, draw the corresponding custom computation graph, and complete the node prototype design.

**Hours spent:** 10h

**Links:** ROS2 Research Bootcamp Session 2 Handout, Official Nav2 Concept Documentation, Research Topic Direction Reference
