```xml
<?xml version="1.0" ?>
<sdf version="1.10">
    <world name="car_world">

    <!--Este cabeçalho necessita estar em todo tipo de mundo gerado em um arquivo ".SDF".-->

        <physics name="1ms" type="ignored">
            <max_step_size>0.001</max_step_size>
            <real_time_factor>1.0</real_time_factor>
        </physics>
        <!--Esta parte gerencia a física do mundo.-->

        <plugin
            filename="gz-sim-physics-system"
            name="gz::sim::systems::Physics">
        </plugin>
        <plugin
            filename="gz-sim-user-commands-system"
            name="gz::sim::systems::UserCommands">
        </plugin>
        <plugin
            filename="gz-sim-scene-broadcaster-system"
            name="gz::sim::systems::SceneBroadcaster">
        </plugin>

        <!--Os plugins são responsáveis pela parte das configurações do mundo como aplicar a físca ou aplicar os comandos de usuário ao mundo.-->

        <light type="directional" name="sun">
            <cast_shadows>true</cast_shadows>
            <pose>0 0 10 0 0 0</pose>
            <diffuse>0.8 0.8 0.8 1</diffuse>
            <specular>0.2 0.2 0.2 1</specular>
            <attenuation>
                <range>1000</range>
                <constant>0.9</constant>
                <linear>0.01</linear>
                <quadratic>0.001</quadratic>
            </attenuation>
            <direction>-0.5 0.1 -0.9</direction>
        </light>
        
        <!--Gerencia a parte de luz do mundo.-->
        <!--Existe também a tag GUI que gerencia a parte gráfica do mundo gerado pelo usuário.-->
        <!--É possivel adicionar modelos utilizando o Gazebo fuel que possui diversos modelos utilizaveis-->

        <model name="ground_plane">
            <static>true</static>
            <link name="link">
                <collision name="collision">
                <geometry>
                    <plane>
                    <normal>0 0 1</normal>
                    </plane>
                </geometry>
                </collision>
                <visual name="visual">
                <geometry>
                    <plane>
                    <normal>0 0 1</normal>
                    <size>100 100</size>
                    </plane>
                </geometry>
                <material>
                    <ambient>0.8 0.8 0.8 1</ambient>
                    <diffuse>0.8 0.8 0.8 1</diffuse>
                    <specular>0.8 0.8 0.8 1</specular>
                </material>
                </visual>
            </link>
        </model>
    </world>
</sdf>
```
Para adicionar um modelo do site Fuel, Link:(https://gazebosim.org/docs/fortress/fuel_insert/)
```xml
        <include>
            <uri>
                https://fuel.gazebosim.org/1.0/kennywang/models/Mine Cart Engine
            </uri>
        </include>
```