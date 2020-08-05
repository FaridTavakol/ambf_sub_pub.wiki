Methods related to the kinematic calculations are provided in this section. Note that some methods are for use in the serial systems (unconstrained), while the others are specifically for use in the parallel (closed-loop) systems.

[`get_num_joints`](#get_num_joints) returns the degrees of freedom of the model

[`calc_EndEffectorJacobian`](#cal_EndEffectorJacobian) computes the point Jacobian for a point on a body

[`calc_JacobianConstrained`](#calc_JacobianConstrained) computes the Jacobian for the given constraint set

[`calc_EndEffectorVel`](#calc_EndEffectorVel) computes the cartesian velocity of a point on a body

[`calc_InverseKinematics`](#calc_InverseKinematics) computes the inverse kinematics iteratively using a damped Levenberg-Marquardt method
 
[`calc_ForwardKinematics`](#calc_ForwardKinematics) computes the cartesian position of a point on a body relative to the base (world)

<a name="get_num_joints">**`get_num_joints`**</a>

<a name="cal_EndEffectorJacobian">**`cal_EndEffectorJacobian`**</a>

<a name="calc_JacobianConstrained">**`calc_JacobianConstrained`**</a>

<a name="calc_InverseKinematics">**`calc_InverseKinematics`**</a>

<a name="calc_ForwardKinematics">**`calc_ForwardKinematics`**</a>




