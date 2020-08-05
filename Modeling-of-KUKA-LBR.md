To create a robot model in RBDL a set of physical properties associating with each body is required. Those properties are as follows:
* mass of each link
* The location of the Center Of Mass (COM) for each link
* The principal moments of inertia of each link

```cpp 
using namespace RigidBodyDynamics;
using namespace RigidBodyDynamics::Math;
Body body_base
Joint Joint_RevZ = Joint(JointTypeRevoluteZ);
Joint Joint_Fixed = Joint(JointTypeFixed);



``` 

Additionally, to create a kinematic chain of the robot, information regarding the transformations from each predecessor body to the successor body consisting of rotation and translation is required. There are several different joint types available in RBDL, but the most common ones are revolute, prismatic, and fixed joints, which also have to be declared as a joint type for each joint of the robot. The direction of the gravity 

