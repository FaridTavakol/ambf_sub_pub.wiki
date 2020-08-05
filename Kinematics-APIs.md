Methods related to the kinematic calculations are provided in this section. Note that some methods are for use in the serial systems (unconstrained), while the others are specifically for use in the parallel (closed-loop) systems.
```cpp

get_num_joints();                                                                                                                                                                     //Returns the degrees of freedom of the model.
calc_EndEffectorJacobian(const VectorNd &Q, unsigned int body_id, const Vector3d &body_point_position);                                                                                   //Computes the point jacobian for a point on a body.
calc_JacobianConstrained(const VectorNd &Q, ConstraintSet &CS);                                                                                                                           //Computes the Jacobian for the given ConstraintSet.
calc_EndEffectorVel(const VectorNd &Q, const VectorNd &QDot, unsigned int body_id, const Vector3d &body_point_position);                                                                  //Computes the cartesian velocity of a point on a body(can be used for calculating end_effector's cartesian velocity).
calc_InverseKinematics(const VectorNd &Qinit, const std::vector<unsigned int> body_id, const std::vector<Vector3d> &body_point, const std::vector<Vector3d> &target_pos, VectorNd &Qres); //Computes the inverse kinematics iteratively using a damped Levenberg-Marquardt method (also known as Damped Least Squares method).
calc_ForwardKinematics(const Math::VectorNd &Q, unsigned int body_id, const Math::Vector3d &body_point_position);//Method for calculating the cartesian position of a point on a body relative to the base (world).
                                                                         
```

