# Paths

Unlike traditional path planners that rely on user-defined splines, Choreo uses trajectory optimization to mathematically draw out the most optimal route through paths. Additionally, Choreo allows fine-grained customization while still maintaining concrete stability. This allows for smoother paths and better odometry.

## Waypoints

Waypoints are an ordered position that you'd like to hit on your path. There are multiple types of waypoints based on what you'd like to constrain in your path.

To add a waypoint, select the type of waypoint from the waypoints toolbar on the top to get started, then click on the field where you want it. Your waypoints will show up on the sidebar. A yellow dot represents the currently selected waypoint, green for the starting waypoint, and red for the ending waypoint.

<img alt="image" src="media/waypoints+toolbar.png">

### Pose Waypoints

<img width="600" align="right" alt="image" src="media/pose_waypoint.png">

<br>

Pose Waypoints are the first button on the waypoints toolbar and consist of a translation and a rotation. Drag the little yellow circle (outlined in black) to change the heading.
- **X and Y**: position in meters from the bottom left (origin)
- **θ**: Angular offset in radians -pi to pi, 0 to right

<br><br><br><br><br><br><br><br>

### Translation Waypoints

<img width="600" align="right" alt="image" src="media/translation_waypoint.png">

Translation Waypoints are the first button on the waypoints toolbar and consist of a translation but not a rotation. The UI still includes the yellow circle, but isn only stored to be able to convert later into a Pose Waypoint.
- **X and Y**: position in meters from the bottom left (origin)

<br><br><br><br><br><br><br><br>

## Constraints

Constraints are limitations that the optimizer needs to respect while generating a path. Different constraints can be applied in different scopes or ranges.

### Waypoint Scope

Applies this constraint between at that specific waypoint.

### Segment Scope

Applies this constraint between waypoints (inuitive example: think constraining your trajectory as a straight line betweeen two waypoints)

### Waypoint + Segment Scope
(some constraints allow being a waypoint and segment scope.)

Like a segment scope, but including segments (intuitive example: think of zero angular velocity)

| Name                        | Description                                                                                                                                                                                                                                                                                    | Waypoint Scope | Segment Scope |
|-----------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------|---------------|
| Waypoint Velocity Direction | Constrains the robot's direction of travel at a waypoint.                                                                                                                                                                                                                                                    | Yes            | No            |
| Waypoint Zero Velocity      | Stop at a certain point                                                                                                                                                                                                                                                               | Yes            | No            |
| Max Velocity                | Constrains the max velocity to a specific value throughout multiple waypoints/segments This generally refers to the Maximum Velocity of robot chassis in m/s. A default value can be defined in the [Robot Config](https://github.com/Awesomeplayer165/Choreo-Wiki/wiki/Getting-Started). | Yes            | Yes           |
| Zero Angular Velocity       | Ensures zero angular velocity through the waypoint and/or segment scope.                                                                                                                                                                                                                       | Yes            | Yes           |
| Straight Line               | Tells the solver to draw a straight line as the path between two immediate waypoints.                                                                                                                                                                                                          | No             | Yes           |

## Generating

You can create paths by chaining waypoints together. Check out [Controls & Shortcuts](Controls-&-Shortcuts.md) for advanced controls. Once you have at least two waypoints, then you can generate a path.

![Generating Path Gif](media/generating_path.gif)

If there is an error generating a path, check to make sure your waypoints can physicallly work.