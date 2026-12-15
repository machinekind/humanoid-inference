# RoboParty inference over Zenoh

The ROS 2 launch file selects `rmw_zenoh_cpp` for the inference process.
The Debian package installs the middleware. For a source build on ROS 2
Jazzy, install `ros-jazzy-rmw-zenoh-cpp` before launching.

## Run on one host

With the ROS 2 and RoboParty environments sourced, launch the robot profile
and policy as usual.

```sh
ros2 launch roboparty_inference inference.launch.py robot:=rpo policy:=default
```

The launch file starts a discovery router on `127.0.0.1:7447` and stops it
when the inference process exits.

## Connect other ROS 2 processes

Set the following in each shell or service that starts a peer, including
the joystick, perception nodes and ROS 2 tools. Use the same `ROS_DOMAIN_ID`
as inference. DDS peers cannot communicate directly with Zenoh peers.

```sh
export RMW_IMPLEMENTATION=rmw_zenoh_cpp
```

When running the inference executable directly, set the same variable
before starting it and provide a running router.

To check discovery and request a parameter without commanding the robot,
run these commands in a second shell. The first should list the node's
topics and services. The second should return the selected robot name.

```sh
ros2 node info --no-daemon /inference_node
ros2 service call /inference_node/get_parameters rcl_interfaces/srv/GetParameters '{names: [robot_name]}'
```

If the ROS 2 CLI daemon was started with DDS, run `ros2 daemon stop` once
before using daemon-backed commands with Zenoh.

## Use a shared router

If a router already runs on the host, reuse it to avoid a port conflict.
The launch file leaves its lifecycle to the operator.

```sh
ros2 launch roboparty_inference inference.launch.py start_zenoh_router:=false
```

For peers on other hosts, use a separately managed router and follow the
[ROS 2 Jazzy multi-host configuration guide](https://github.com/ros2/rmw_zenoh/tree/jazzy#connecting-multiple-hosts).
