# Pendulum Example (Draft)

Create a simple pendulum to understand the units and a practical working control example of the implementation

## Prerequisites:

From the official documentation on [units](https://mujoco.readthedocs.io/en/latest/overview.html?highlight=meter#units-are-undefined):
> In MuJoCo basic physical units are undefined. The user may interpret the system of units as they choose, as long as it is consistent. To understand this, consider an example: the dynamics of a 1 Meter spaceship that weighs 1 Kg and has a 1 Newton thruster are the same as those of a 1 cm spaceship that weighs 1 gram and has a 1 dyn thruster.

Here we use the MKS system:
meter, newton-meter, &theta;&deg; in degrees, seconds

## The XML file

A simple pendulum with a mass with a single-cylinder at its end 

<details>
    <summary>pendulum.xml</summary>
    
```xml
<mujoco>
    <option gravity="0 0 0" timestep="0.002" />
    <asset>
        <material name="blue_" rgba="0 0 1 1" />
        <material name="green" rgba="0 1 0 1" />
        <material name="red__" rgba="1 0 0 1" />
        <material name="white" rgba="1 1 1 1" />
    </asset>
    <worldbody>
        <geom type="plane" size="10 10 0.1" pos="0 0 -3" rgba=".9 0 0 1" />
        <light diffuse=".5 .5 .5" pos="0 0 3" dir="0 0 -1" />
        <body name="link_1" pos="0 0 0">
            <joint name="hinge_1" type="hinge" pos="0 0 0" axis="1 0 0" />
            <geom name="connecting_link" type="cylinder" size=".2    2" pos="0 0 2" euler="0 0 0" material="red__" />
            <geom name="end_mass" type="sphere" size=".25" pos="0 0 4" euler="0 90 0" material="red__" />
        </body>
    </worldbody>
    <actuator>
        <motor name="hinge_1" joint="hinge_1" forcelimited="true" forcerange="-1000 1000" /> <!-- gear="1"  -->
        <position name="position_servo" joint="hinge_1" kp="100" />
        <velocity name="velocity_servo" joint="hinge_1" kv="100" />
    </actuator>
</mujoco>
```

</details>
