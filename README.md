# Intelligent Robotics Lab – Animationen

Animierte GIFs zur Vorlesung *Intelligent Robotics* / *Mobile Robotik* (THI).

Direkter Link auf eine Animation (z. B. zum Einbetten in Moodle):

```html
<img src="https://raw.githubusercontent.com/christianpfitzner/intelligent_robotics_lab/main/animations/kalman.gif" alt="Kalman-Filter">
```

| Animation | Inhalt | Kapitel |
|---|---|---|
| [`ackermann.gif`](animations/ackermann.gif) | Ackermann / **bicycle model**: the steering angle `φ` sets the turning radius `r = L / tan φ` about the rear-axle ICC | Kinematics (car-like / Ackermann) |
| [`arm2r.gif`](animations/arm2r.gif) | **Planar 2R arm**: the end effector follows a line at 0.1 m/s with resolved-rate control `q̇ = J⁻¹ẋ`; towards the stretched pose `det J = l₁l₂ sin θ₂ → 0`, the velocity ellipse collapses and the joint speeds explode | Manipulators (forward kinematics, Jacobian, singularities) |
| [`bayes_door.gif`](animations/bayes_door.gif) | **Recursive Bayes update** (door example): the noisy sensor reading `z` reshapes the belief `p(open)` via Bayes' rule, shown as an area picture (prior × sensor model, normalized) | Probabilistic robotics (Bayes filter) |
| [`braitenberg.gif`](animations/braitenberg.gif) | **Braitenberg vehicles**: same body and start, only the wiring differs — (a) uncrossed + steers toward the light and rams it, (b) crossed + steers away, (c) uncrossed − flees slowly, (d) crossed − approaches and stops. Sensors look slightly inward as in the figure; with outward sensors every behaviour flips | Navigation (reactive, Braitenberg vehicle) |
| [`bruteforce_nn.gif`](animations/bruteforce_nn.gif) | **Brute-force NN search**: measure the distance to every point (N checks) — the baseline that kd-tree improves on | ICP / NN search |
| [`bt_execution.gif`](animations/bt_execution.gif) | **Behaviour tree ticking**: the example tree is ticked over three cycles; nodes light up by status (Success/Failure/Running). When the battery drops, the priority charge branch preempts and the rest is not ticked — reactivity | Architectures (behaviour trees) |
| [`bug1.gif`](animations/bug1.gif) | **Bug 1**: head for the goal; on contact, circumnavigate the *whole* obstacle recording the closest point, return to it, then leave — thorough but inefficient | Navigation (Bug algorithms) |
| [`bug2.gif`](animations/bug2.gif) | **Bug 2**: follow the *m-line*; on contact, trace the boundary until the m-line is re-crossed closer to the goal, then leave | Navigation (Bug algorithms) |
| [`capture_point.gif`](animations/capture_point.gif) | **LIPM push recovery**: after a push the capture point `x_cp = x + ẋ/ω` runs ahead; stepping onto it brings the CoM to rest above the new foot | Motion planning (walking, capture point) |
| [`diffdrive.gif`](animations/diffdrive.gif) | Differential drive: how `(v_l, v_r)` produce circular **arcs about the ICC** (straight, curve, turn-on-spot); shows turning radius `r` and `ω` | Kinematics (differential drive) |
| [`dijkstra_astar.gif`](animations/dijkstra_astar.gif) | **Dijkstra vs. A\***: side-by-side node expansion on the same grid — Dijkstra floods in all directions, A\* is heuristic-guided and expands far fewer; same optimal path | Navigation (Dijkstra, A\*) |
| [`drone_tilt.gif`](animations/drone_tilt.gif) | **Quadrotor tilt-to-translate**: under-actuation — the drone must tilt to gain a horizontal thrust component (`a = g·tanθ`); rotor thrusts differ while pitching | Drones (under-actuation, control) |
| [`dwa.gif`](animations/dwa.gif) | **Dynamic Window Approach**: every cycle sample `(v, ω)` from the dynamic window, roll out arcs, discard inadmissible (collision / cannot stop), execute the best-scored one | Navigation (local planning, DWA) |
| [`ekf.gif`](animations/ekf.gif) | **EKF linearization**: a Gaussian pushed through a nonlinear `g(x)`; the true output (histogram) is skewed, but the EKF tangent approximation predicts a Gaussian — visualises the linearization bias | Kalman (Extended Kalman Filter) |
| [`ekf_localization.gif`](animations/ekf_localization.gif) | **EKF localization**: range–bearing to landmarks; the covariance ellipse grows on prediction and shrinks on each landmark correction | Kalman (EKF, localization) |
| [`euler_order.gif`](animations/euler_order.gif) | **3D rotations do not commute**: a box rotated by 90° about z and y, as `Rz Ry` vs. `Ry Rz` (different end poses), then `Rz Ry` read about fixed world axes vs. moving body axes (different motion, same end pose) | Math foundations (3D transformations) |
| [`frame_chain.gif`](animations/frame_chain.gif) | **Chaining frames** world → robot → sensor: a robot drives a loop, the landmark is fixed in the world (`p_W = T_WR T_RS p_S`), but moves through the sensor frame (`p_S = T_RS⁻¹ T_WR⁻¹ p_W`) | Math foundations (2D transformations, sensor exercise) |
| [`frontier_exploration.gif`](animations/frontier_exploration.gif) | **Frontier-based exploration**: drive to the nearest frontier (free cell next to unknown), sense, repeat until the reachable map is fully mapped | Navigation / SLAM (autonomous exploration) |
| [`gimbal_lock.gif`](animations/gimbal_lock.gif) | **Gimbal lock**: three nested gimbals (yaw Z, pitch Y', roll X''); as the pitch goes to 90° the yaw and roll axis become parallel and one rotational DOF is lost — the side panel tracks the angle between them down to 0° | Math foundations (Euler angles, gimbal lock) |
| [`gnss.gif`](animations/gnss.gif) | **GNSS clock as an unknown** (planar toy model): with a correct clock the ranges meet in one point; a clock error `c·δt` lengthens all ranges, ignoring it gives a wrong position, and Gauss–Newton for `(x, y, c·δt)` makes the corrected ranges meet again | Sensors (GNSS, why four satellites) |
| [`icp.gif`](animations/icp.gif) | ICP: nearest-neighbour correspondences + rigid transform, iterating to convergence | `icp01..03` |
| [`icp_odometry.gif`](animations/icp_odometry.gif) | **ICP with odometry as initial guess**: the same two scans of a room, matched from the identity (stuck in a local minimum) and after pre-transforming scan 2 with the (slightly wrong) odometry (converges to the true pose in a few iterations) | ICP (odometry as initial guess) |
| [`kalman.gif`](animations/kalman.gif) | Kalman filter: per step, the model-based **prediction** (red), the **measurement** (green) and the fused **posterior** (blue) normal distributions | Least-Squares / Kalman (normal-distribution fusion, `example_03`) |
| [`kalman2d_gps.gif`](animations/kalman2d_gps.gif) | **2D Kalman filter with GPS**: a constant-velocity KF fuses noisy GPS fixes into a smooth track with a shrinking covariance ellipse — far better than the raw scatter | Kalman (2D tracking) |
| [`kalman_measurement_only.gif`](animations/kalman_measurement_only.gif) | **Intro example, measurement only**: the rail robot gets one noisy position fix per second — every fix has the same spread, and a velocity from two fixes jumps around | Kalman (intro example, `example_01`) |
| [`kalman_model_only.gif`](animations/kalman_model_only.gif) | **Intro example, model only**: start position and a slightly wrong constant velocity are propagated without measurements — the normal distribution widens and the true robot drifts away from the mean | Kalman (intro example, `example_02`) |
| [`kdtree_build.gif`](animations/kdtree_build.gif) | **kd-tree construction**: recursive median split (alternating x/y) shown as a space partition (left) and the tree growing level by level (right) | ICP / NN search (`kd_01`, `kd_final`) |
| [`kdtree_nn.gif`](animations/kdtree_nn.gif) | **kd-tree NN search** for `q=(4,3)`: descend to the leaf, then prune subtrees the search ball cannot reach — only 4 of 10 points checked | ICP / NN search |
| [`least_squares.gif`](animations/least_squares.gif) | **Least squares, residuals as squares**: points of a wall arrive one by one, then the wall turns to 90°; ordinary LS (vertical residuals) breaks down, orthogonal LS in Hesse form (perpendicular residuals, `r`, `α`) turns with the wall | Least squares (2-D case, orthogonal LS, Hesse normal form) |
| [`mcl.gif`](animations/mcl.gif) | **Map-based MCL**: particles spread over the free space of a floor plan are weighted by their simulated range scan vs. the real scan, and resample — global localization collapses onto the true pose | Localization / SLAM (MCL) |
| [`mecanum.gif`](animations/mecanum.gif) | Mecanum **holonomic** platform: commanded body twist `(v_x, v_y, ω)` (forward, strafe, diagonal, turn) and the four wheel speeds from the inverse kinematics `w = (1/r)·T·[v_x v_y ω]` | Kinematics (omnidirectional / mecanum) |
| [`occupancy_grid.gif`](animations/occupancy_grid.gif) | **Occupancy grid mapping** (known poses): every scan adds `l_free` along the beam and `l_occ` at the hit — the log-odds map converges from unknown (grey) to free/occupied | Localization / SLAM (grid mapping) |
| [`odometry_drift.gif`](animations/odometry_drift.gif) | **Odometry drift**: dead reckoning vs ground truth — a small systematic wheel-scale error + noise makes the estimate (and the uncertainty ellipse) diverge; motivates external corrections | Kinematics / state-estimation motivation |
| [`particle_filter.gif`](animations/particle_filter.gif) | **Monte Carlo Localization**: a particle cloud starts spread over the map (global localization) and collapses via predict / weight / **resample** onto the true pose, then tracks it | Localization / SLAM (MCL) |
| [`pid_axis.gif`](animations/pid_axis.gif) | **PID position control of a joint axis**: P vs. PD vs. PID with the same gains, a setpoint step and a load torque; P oscillates, PD sags under the load, PID removes the steady-state error (saturation and anti-windup included) | Actuators (driving a motor, control) |
| [`pid_path.gif`](animations/pid_path.gif) | **PID path following**: a differential-drive robot steers with `ω = −(K_p e + K_i ∫e + K_d ė)` on the cross-track error; with a 6 % wheel mismatch P oscillates, PD keeps an offset, PID ends on the path | Navigation (wall following, following a trajectory) |
| [`potential_field.gif`](animations/potential_field.gif) | **Artificial potential field**: gradient descent on `U = U_att + U_rep`; a U-shaped obstacle traps the robot in a **local minimum** before the goal | Navigation (reactive / potential field) |
| [`prm.gif`](animations/prm.gif) | **Probabilistic Road Map**: sample configurations (discard those in obstacles), connect every node to all nodes within `d_max` with a free straight line, attach start and goal and search the shortest path (Dijkstra); further queries reuse the same roadmap (multi-query) | Navigation (probabilistic planning, PRM, `fig:nav:prm:1`) |
| [`qlearning.gif`](animations/qlearning.gif) | **Tabular Q-learning** on a gridworld: over training episodes the state value `V(s)=max_a Q(s,a)` (colour) propagates backwards from the goal and the greedy policy (arrows) converges to a safe shortest path | Machine learning (reinforcement learning) |
| [`ransac.gif`](animations/ransac.gif) | RANSAC line fitting: sample 2 points, fit, count inliers, keep best model | `ransac_1..4_iter` |
| [`ransac_circle.gif`](animations/ransac_circle.gif) | **RANSAC circle fitting** on a laser scan of a pillar (+ wall, clutter): sample 3 points, circumcircle, count inliers in the ±τ band, keep the best — then LS refit on the inliers vs. LS over all points | Robust estimation (RANSAC circle) |
| [`rrt.gif`](animations/rrt.gif) | **RRT**: sample → nearest → steer ≤ d_max, discard colliding extensions; the tree rapidly covers the free space, the found path is valid but not optimal (→ RRT\*) | Navigation (probabilistic planning) |
| [`rrt_kinodynamic.gif`](animations/rrt_kinodynamic.gif) | **Kinodynamic RRT (Ackermann)**: every extension forward-simulates the bicycle model with bounded steering — every edge is a feasible arc, the path has no corners | Navigation / motion planning (kinodynamic) |
| [`rrt_star.gif`](animations/rrt_star.gif) | **RRT\***: choose the lowest-cost parent + rewire the neighbourhood — the tree grows straight "spokes" and the best path keeps shortening after it is first found (asymptotic optimality) | Navigation (probabilistic planning) |
| [`rrt_star_dubins.gif`](animations/rrt_star_dubins.gif) | **Dubins-RRT\***: steering, parent choice and rewiring all use Dubins paths (min turning radius) — a tree of drivable curves whose best path keeps improving | Navigation / motion planning (kinodynamic) |
| [`slam_ekf.gif`](animations/slam_ekf.gif) | **EKF-SLAM**: robot pose + landmark map estimated jointly; each landmark's covariance ellipse shrinks on re-observation, and loop closure sharpens the whole map at once | Localization / SLAM (EKF-SLAM) |
| [`slerp.gif`](animations/slerp.gif) | **SLERP**: interpolation from `q_a` to `q_b` (shortest way, sign flip) — SLERP turns about one fixed axis at constant angular speed, normalised LERP takes the same path with uneven speed, linear Euler-angle interpolation takes a detour | Math foundations (quaternions, SLERP) |
| [`transform2d.gif`](animations/transform2d.gif) | **Homogeneous 2D transformations, order of the factors**: `Tr(t)·R(φ)` vs. `R(φ)·Tr(t)` (φ = 90°, t = (2, 1)); first read right → left about the fixed world axes, then left → right in the moving body frame — different paths, same end poses | Math foundations (2D transformations) |
| [`ukf_sigma.gif`](animations/ukf_sigma.gif) | **Unscented transform**: a polar Gaussian through `g(r,θ)=(r cosθ, r sinθ)` — the UKF's sigma points match the curved true distribution where the EKF's linearized ellipse is biased | Kalman (UKF) |

## Vorschau

### ackermann

![ackermann.gif](animations/ackermann.gif)

### arm2r

![arm2r.gif](animations/arm2r.gif)

### bayes_door

![bayes_door.gif](animations/bayes_door.gif)

### braitenberg

![braitenberg.gif](animations/braitenberg.gif)

### bruteforce_nn

![bruteforce_nn.gif](animations/bruteforce_nn.gif)

### bt_execution

![bt_execution.gif](animations/bt_execution.gif)

### bug1

![bug1.gif](animations/bug1.gif)

### bug2

![bug2.gif](animations/bug2.gif)

### capture_point

![capture_point.gif](animations/capture_point.gif)

### diffdrive

![diffdrive.gif](animations/diffdrive.gif)

### dijkstra_astar

![dijkstra_astar.gif](animations/dijkstra_astar.gif)

### drone_tilt

![drone_tilt.gif](animations/drone_tilt.gif)

### dwa

![dwa.gif](animations/dwa.gif)

### ekf

![ekf.gif](animations/ekf.gif)

### ekf_localization

![ekf_localization.gif](animations/ekf_localization.gif)

### euler_order

![euler_order.gif](animations/euler_order.gif)

### frame_chain

![frame_chain.gif](animations/frame_chain.gif)

### frontier_exploration

![frontier_exploration.gif](animations/frontier_exploration.gif)

### gimbal_lock

![gimbal_lock.gif](animations/gimbal_lock.gif)

### gnss

![gnss.gif](animations/gnss.gif)

### icp

![icp.gif](animations/icp.gif)

### icp_odometry

![icp_odometry.gif](animations/icp_odometry.gif)

### kalman

![kalman.gif](animations/kalman.gif)

### kalman2d_gps

![kalman2d_gps.gif](animations/kalman2d_gps.gif)

### kalman_measurement_only

![kalman_measurement_only.gif](animations/kalman_measurement_only.gif)

### kalman_model_only

![kalman_model_only.gif](animations/kalman_model_only.gif)

### kdtree_build

![kdtree_build.gif](animations/kdtree_build.gif)

### kdtree_nn

![kdtree_nn.gif](animations/kdtree_nn.gif)

### least_squares

![least_squares.gif](animations/least_squares.gif)

### mcl

![mcl.gif](animations/mcl.gif)

### mecanum

![mecanum.gif](animations/mecanum.gif)

### occupancy_grid

![occupancy_grid.gif](animations/occupancy_grid.gif)

### odometry_drift

![odometry_drift.gif](animations/odometry_drift.gif)

### particle_filter

![particle_filter.gif](animations/particle_filter.gif)

### pid_axis

![pid_axis.gif](animations/pid_axis.gif)

### pid_path

![pid_path.gif](animations/pid_path.gif)

### potential_field

![potential_field.gif](animations/potential_field.gif)

### prm

![prm.gif](animations/prm.gif)

### qlearning

![qlearning.gif](animations/qlearning.gif)

### ransac

![ransac.gif](animations/ransac.gif)

### ransac_circle

![ransac_circle.gif](animations/ransac_circle.gif)

### rrt

![rrt.gif](animations/rrt.gif)

### rrt_kinodynamic

![rrt_kinodynamic.gif](animations/rrt_kinodynamic.gif)

### rrt_star

![rrt_star.gif](animations/rrt_star.gif)

### rrt_star_dubins

![rrt_star_dubins.gif](animations/rrt_star_dubins.gif)

### slam_ekf

![slam_ekf.gif](animations/slam_ekf.gif)

### slerp

![slerp.gif](animations/slerp.gif)

### transform2d

![transform2d.gif](animations/transform2d.gif)

### ukf_sigma

![ukf_sigma.gif](animations/ukf_sigma.gif)
