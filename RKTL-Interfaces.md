The ROS package that contains the message structures being sent

### CarAction

`id` : int8, ranges from 0 to the number of cars - 1 (inclusive), contains the ID of the car
`throttle` : float64, ranges from -1 to 1 (inclusive), controls how how much power to send to the car
`steer` : float64, ranges from -1 to 1 (inclusive), controls which direction the car is steering

### Pose

`id` : `int8`, contains the ID of the object, -1 for the ball, 0 to number of cars - 1

`x` : `float64`, contains the position in x

`y` : `float64`, contains the position in y

`angle_degrees` : `float64`, contains the angle of the object (0.0 if the object is the ball)

### Field

`ball_pose` : `Pose`, contains the `Pose` message for the ball

`team1_poses` : `Pose[]`, contains an array of `Pose`s for the cars on team 1

`team2_poses` : `Pose[]`, contains an array of `Pose`s for the cars on team 2
