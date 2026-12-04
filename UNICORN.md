# UNICORN Racing fork

Branch `unicorn` = upstream `f1tenth/particle_filter` `humble-devel` at 4807407, plus the changes of the UNICORN racing
stack (HMCL-UNIST/unicorn-racing-stack, `state_estimation/particle_filter`):

- Publishes the **base_link** pose: the filter runs in the laser frame and converts with the static `base_link -> laser` TF.
- Parameter `publish_tf` (TF output optional), yaw rate from odometry, scan subscription with sensor-data QoS, starts without waiting for odometry.
- `config/localize.yaml`: `range_method: pcddt`, `rangelib_variant: 4` (CPU; `rmgpu` needs the GPU build of range_libc).
- `setup.cfg`: underscore keys (newer setuptools).

Needs range_libc's Python module (`unicorn-racing/range_libc`, branch `unicorn`).

Checked 2026-12-04: builds with colcon on ROS 2 Jazzy and `particle_filter.py` compiles. Running it also needs the Python
package `tf_transformations` (not in a plain Jazzy image) and range_libc's module. Not run on data.
