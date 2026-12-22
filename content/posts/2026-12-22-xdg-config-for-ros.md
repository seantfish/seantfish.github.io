---
title: "The case for using .config for ROS packages"
date: 2026-12-22
categories: [robotics]
url: /posts/202612_xdg-config-for-ros/
---

It's common to see ROS packages with a `config` directory. I think this is a suboptimal software development pattern and I will explain why.

## A common pattern

ROS packages often look something like this:

```
ros_package/
    package.xml
    ...
    launch/
    config/
        params/
        rviz/
        config.yaml
```

This can be convenient for organization, and *sometimes* it makes sense when your package is:
- intended to coordinate multiple other packages with specific settings 
- if the files are intended as examples
- if the files are default settings

However, generally speaking, config files should be mutable and not require any build tools to modify them. When config files are located in a package's source directory, it makes it necessary to run `colcon build` for every change, when all that should really be necessary is to restart the program.

> One could argue that the `--symlink-install` option can avoid the rebuild problem, but this does not matter if packages are being designed to be distributed to others in any form other than pure source code.

## Standards exist!

The XDG Base Directory Specification for desktop Linux was originally conceived years prior to the creation of ROS, but have only been widely adopted in recent years. With ROS having the goal of being cross-platform, it is understandable that much of the ROS patterns do not fully comply with the specifications. 

That being said, the heart of ROS development is the Linux ecosystem, primarily revolving around Ubuntu. While ROS 2 development is possible on Windows and Mac, the amount of additional friction generally makes it easier to just run containers or virtual machines for those other platforms. Therefore, it's reasonable to make use of the XDG standards for packages which are developed on and for Linux systems.

## Where config files go according to the XDG spec

According to the specification[^1], the expected location of config files for applications are within the path in the environment variable `XDG_CONFIG_HOME`, which typically defaults to `~/.config`.

For ROS, it's reasonable to have config files under something like `~/.config/<package-name>` or if overloading of package names is concerned, perhaps `~/.config/ros/<package-name>`. In order to have packages support this spec, they simply need to query `XDG_CONFIG_HOME` for a path and otherwise default to `~/.config/<package-name>`. Instead of loading parameters (particularly non-ROS parameters) from a package with an install prefix, they would just be loaded from this standard location.

At this point, iterative refinement of parameters just comes down to editing the config file and restarting the node, which involves no building and is much more reasonable for distributed packages. For packages deployed on physical hardware, this allows for a common location for hardware information to be stored. If using a container-driven workflow, then the system configuration information can be stored on the host machine and mounted into the container's respective config directory, making it much easier for system information to be ingested by different software stacks. Alternatively, if instantiating multiple instances of robots in simulation, different environment variables can be defined for launching them, each with their respective config directories.

A `config` directory in the package could still be useful for a fallback default for when no config has been initialized yet, or be used as a template to generate an initial config file in the config directory.

[^1]: [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir/latest/)

