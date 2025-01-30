# Nomenclature
$$F_I$$ or $$F_E$$: the inertial/earth frame; translates with constant (possibly 0) velocity and does not rotate\
$$F_B$$: the body frame; fixed to the body of the aircraft with the positive x-direction aligned with the a/c nose\
$$\mathbf{v}^E_B$$: inertial velocity written in body coordinates\
$$\delta_a$$: aileron deflection, where positive values indicate right aileron pointed down, causing a negative roll moment\
$$\delta_e$$: elevator deflection, where positive values indicate that the elevator is pointed down\
$$\delta_r$$: rudder deflection, where positive values indicate that the rudder is pointed to the positive y-side of the a/c\
$$\alpha$$: angle of attack; the vertical angle between the nose of the aircraft and the direction of relative wind\
$$\beta$$: sideslip angle; the lateral angle between the nose of the aircraft and direction of relative wind

# Orientation
$$\phi$$ (insert definition)\
$$\theta$$(insert definition)\
$$\psi$$(insert definition)

# Kinematics

The aircraft equation of state is

$$\vec{x} = \begin{bmatrix} x_E \\\ y_E \\\ z_E \\\ \phi \\\ \theta \\\ \psi \\\ u^E \\\ v^E \\\ w^E \\\ p \\\ q \\\ r \end{bmatrix} = \begin{bmatrix} \vec{p}_E^E \\\ \vec{o} \\\ \vec{V}_B^E \\\ \vec{\omega}_B^E \end{bmatrix},$$

where $\vec{p}_E^E$ is the **inertial** position in **inertial** coordinates, $\vec{o}$ is the symbolic vector representing the rotation angles of the aircraft, $\vec{V}_B^E$ is the **inertial** velocity in **body** coordinates, and $\vec{\omega}_B^E$ is the **inertial** angular velocity in **body** coordinates. Note the mixing of coordinate systems! Also note that $\vec{o}$ is not relative to a certain coordinate system; it is a symbolic vector intended to store values and does not transform the same way as the other three.

The rate of change of this state vector is

$$\dot{\vec{x}} = \begin{bmatrix} \dot{\vec{p}}_E^E \\\ \dot{\vec{o}} \\\ \dot{\vec{V}}_B^E \\\ \dot{\vec{\omega}}_B^E \end{bmatrix}.$$

**IMPORTANT**: $\dot{\vec{o}} \neq \dot{\vec{\omega}}_B^E$! Although both of these quantities have to do with rotation, they are **not** equal. Instead, the rotation angle rates of change are related to the angular velocity by the *attitude influence matrix* $T$:

$$\dot{\vec{o}} = T\vec{\omega}_B^E$$

or

$$\begin{bmatrix}\dot{\phi} \\\ \dot{\theta} \\\ \dot{\psi}\end{bmatrix} = \begin{bmatrix}1 & \sin(\phi)\tan(\theta) & \cos(\phi)\tan(\theta) \\\ 0 & \cos(\phi) & -\sin(\phi) \\\ 0 & \sin(\phi)\sec(\theta) & \cos(\phi)\sec(\theta)\end{bmatrix}\begin{bmatrix}p \\\ q \\\ r\end{bmatrix}$$


# Dynamics 

The fully-expanded state rate of change is given by

$$\dot{\vec{x}} = \begin{bmatrix} \dot{\vec{p}}_E^E \\\ \dot{\vec{o}} \\\ \dot{\vec{v}}_B^E \\\ \dot{\vec{\omega}}_B^E \end{bmatrix} = \begin{bmatrix}R_B^E\vec{V}_B^E \\\ T\vec{\omega}_B^E \\\ \frac{\vec{f}_B}{m} - \vec{\omega}_B^E \times \vec{V}_B^E \\\ I^{-1}\left(\vec{G}_B - \vec{\omega}_B^E \times I\vec{\omega}_B^E\right)\end{bmatrix}$$

**These are the aircraft equations of motion!**

# Quadrotors