# 1. Purpose
***
Cop Bot is a node where a turtlebot follow the nearest item in the centre/left of it's view.  The turtlebot follows using the LaserScan data in real time.  The node is setup using a state machine.

# 2. Pre-requisites
***
Required: Kobuki Turtlebot, Logitech F710 wireless controller, RGB-D sensor

First, make sure you have ROS kinetic installed on your machine, follow the [tutorial](http://wiki.ros.org/kinetic/Installation/Ubuntu) on ROS wiki.

After ROS is installed clone the GitHub repository onto the root of your computer, run the following command line commands:

`cd ~`

`git clone https://github.com/Malcolm1998/CS412T1C1.git`

Once you have downloaded the repo, you will have everything you need to run the program.  The repo also has all the source code for the node.  You should move the cop_bot to your catkin workspace.  Make sure you have a catkin workspace initialized, the tutorial is [here](http://wiki.ros.org/catkin/Tutorials/create_a_workspace).  

# 3. Execution
***
Start by setting the source in your catkin workspace using the following commands. The first changes your current directory, and the second sets the source.  Your catkin workspace directory may be different than as shown below, depending on where you initialized it.


`cd ~/catkin_ws/`

`source ./devel/setup.bash`

You will need at least three terminals to run the program.  There are three more optional programs you can run.  Here are the three launch files you definitely need.

`roslaunch turtlebot_bringup minimal.launch`

`roslaunch turtlebot_bringup 3dsensor.launch`

`roslaunch cop_bot start.launch`

There are three optional files.  First is roscore, which is the core service of ros.  The second is rviz.  Rviz allows you to see what the robot is seeing.  The last is smach_viewer, which allows you to see the state of the state machine.

`roscore`

`roslaunch turtlebot_rviz_launchers view_robot.launch`

`rosrun smach_viewer smach_viewer.py`

Assuming everything is running, you are now good to go!  The robot is in the waiting state, and will begin following the nearest object after you press the 'A' button on the controller.  If your robot follows something that is not moving, the robot will not move either.

# 4. Concepts and Code
***
## 4.1 State Machines

There are two states in the state machine.  The forward state, and the wait state.  The two states transition between each other by using the Logitech controller.  Simply press the green 'A' button.  The forward state is initialized with a maximum following distance of 3.

>         smach.StateMachine.add('WAIT', Wait(),
>                                transitions={'start': 'FORWARD', 'done': 'DONE'})
>         smach.StateMachine.add('FORWARD', Forward(follow_distance=3),
>                                transitions={'wait': 'WAIT', 'done': 'DONE'})

## 4.2 Following the closest object

As stated before, the cop-bot only follows objects in the centre/left of it's vision.  Let's take a look at some code.

>     def laser_callback(self, scan):
>         global button_start
>         self.get_position(scan)
>         # if there's something within self.followDist from us, start following.
>         if self.closest < self.followDist and button_start:
>             self.follow()
>         # else just don't run at all.
>         else:
>              self.stop()

The code is mostly self-explanatory. We get our current position, and if there is an object within our following distance, we follow it.  the get_position() is explained below, as is follow()

>     def get_position(self, scan):
>         # Use 60% of the left side scan data
>         scan_range = scan.ranges[int(math.floor(len(scan.ranges)*0.4)):]
>         # Build a depths array to rid ourselves of any nan data inherent in scan.ranges.
>         depths = []
>         for dist in scan_range:
>             if not np.isnan(dist):
>                 depths.append(dist)
>                 # scan.ranges is a tuple, and we want an array.
>         full_depths_array = scan.ranges[:]
>             # If depths is empty that means we're way too close to an object to get a reading.
>             # thus establish our distance/position to nearest object as "0".
>         if len(depths) == 0:
>             self.closest = self.stopDistance
>             self.position = 320
>         else:
>             self.closest = min(depths)
>             self.position = full_depths_array.index(self.closest)

Again, the code should be mostly self-explanatory.  We gather everything that isn't too close or outside of the maximum distance, and return it's distance/position.  The following is the follow function.

>     def follow(self):
>         self.command.linear.x = tanh(5 * (self.closest - self.stopDistance)) * self.max_speed
>         # turn faster the further we're turned from our intended object.
>         self.command.angular.z = ((self.position-320.0)/320.0)*2
>         # if we're going slower than our min_speed, just stop.
>         if abs(self.command.linear.x) < self.min_speed:
>             self.command.linear.x = 0.0

We set the linear x according to the first line in the function.  The third line is setting the angular z.  However, we over-correct for the turning to make sure we do not lose the closest object when turning.  If the linear x is less than the minimum speed, instead we just set the robot to stop.