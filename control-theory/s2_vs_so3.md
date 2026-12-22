---
layout: default
title:  "Tilting on S2 vs SO(3)"
date:   2026-12-22
categories: controls theory math
parent: Notes on Control Theory
math: katex
---

# Two Shortest Paths to the Same Tilt

Suppose a drone is tilted one way, and you want it tilted another way. You do not care about the heading. What is the shortest path?

I had assumed there was only one sensible answer. A colleague's question made me realize there are at least two: the geodesic on the sphere $$S^2$$, and the geodesic on the rotation group $$SO(3)$$. Both are "the shortest path" but in two different manifolds, and thus the path is different.

## Setup

Let $$R \in SO(3)$$ be the attitude (body to world), with $$\dot R = R \hat \omega$$. The body axes are $$x$$ forward, $$y$$ left and $$z$$ up, and the world $$Z$$ axis also points up. The tilt is the world's up direction, as seen in the body frame:

$$
\eta = R^T e_3 \in S^2.
$$

This definition of "tilt" has the following remarkable property:

$$
\dot \eta = \eta \times \omega
$$

i.e., the rate of change of tilt has nothing to do with the heading of the vehicle.

This allows one to specify a controller that controls just the tilt, independent of the heading, and similarly a heading controller that works independently of the tilt (almost, but I will leave that for a future post).

To talk about the heading, we need to define what zero heading means at every tilt. Let $$R_\eta$$ be the smallest rotation that has tilt $$\eta$$, and call it the "zero heading" attitude. The smallest rotation has no component about the vertical, so its quaternion (scalar first) is

$$
q_\eta = \frac{1}{\sqrt{2 (1 + \eta_z)}} \begin{bmatrix} 1 + \eta_z \\ \eta_y \\ -\eta_x \\ 0 \end{bmatrix}
$$

Any other attitude with the same tilt is $$R_\eta$$ followed by a rotation about the vertical. The angle of that rotation is the heading $$\psi$$:

$$
R = R_z(\psi) R_\eta
$$

Multiplying the two quaternions gives $$q_z / q_w = \tan(\psi/2)$$, so the heading can be read directly from the quaternion of $$R$$:

$$
\psi = 2 \, \text{atan2}(q_z, q_w)
$$

Note that this is not the same as the yaw Euler angle.

Differentiating $$R = R_z(\psi) R_\eta$$, the body rate splits into two parts:

$$
\omega = \omega_\eta + \dot \psi \, \eta
$$

where $$\omega_\eta$$ is the body rate of $$R_\eta$$. The second term is along $$\eta$$ because that is the vertical, as seen in the body frame.

Since $$q_\eta$$ always has a zero last component, $$\omega_\eta$$ must keep it at zero. From the quaternion kinematics $$\dot q = \frac{1}{2} q \otimes (0, \omega)$$, the last component of $$\dot q_\eta$$ is proportional to

$$
(1 + \eta_z) \, \omega_{\eta,z} + \eta_y \, \omega_{\eta,y} + \eta_x \, \omega_{\eta,x} = \omega_\eta^T (\eta + e_3) = 0
$$

Finally, take the dot product of $$\omega$$ with $$\eta + e_3$$. The $$\omega_\eta$$ term disappears, and $$\eta^T (\eta + e_3) = 1 + \eta_z$$, so

$$
\dot \psi = \frac{\omega^T (\eta + e_3)}{1 + \eta_z}
$$

**To summarize**, we can represent the attitude as a rotation matrix $$R \in SO(3)$$, or as a pair of tilt-heading, i.e., $$(\eta, \psi) \in S^2 \times S^1$$. The dynamics are given by either

$$
\dot R = R \hat{\omega}
$$

or

$$
\dot \eta = \eta \times \omega\\
\dot \psi = \left(\frac{\eta + e_3}{1 + \eta_z}\right)^T \omega
$$

### Goal

The goal is to choose the body rate $$\omega$$ to drive $$\eta \to \eta_d$$, for a constant $$\eta_d$$. I assume we can command $$\omega$$ directly, and that neither tilt is upside down.

## Controller 1: geodesic on $$S^2$$

The idea is to apply an angular velocity about an axis perpendicular to both $$\eta$$ and $$\eta_d$$:

$$
\omega = k \theta \, \frac{\eta_d \times \eta}{\lVert \eta_d \times \eta \rVert}, \qquad \cos \theta = \eta^T \eta_d
$$

With this controller, $$\eta$$ follows the great circle to $$\eta_d$$.

_Proof:_ Substitute $$\omega$$ into $$\dot \eta = \eta \times \omega$$, and expand the triple product:

$$
\dot \eta = \frac{k \theta}{\sin \theta} \, \eta \times (\eta_d \times \eta) = k \theta \, \frac{\eta_d - \cos \theta \, \eta}{\sin \theta}
$$

So $$\dot \eta$$ always lies in the plane spanned by $$\eta$$ and $$\eta_d$$, and $$\eta$$ can never leave that plane. The plane passes through the origin, so it cuts the sphere in a great circle.

To check that it goes the right way, differentiate $$\cos \theta = \eta^T \eta_d$$:

$$
- \sin \theta \, \dot \theta = \eta_d^T \dot \eta = k \theta \sin \theta \quad \implies \quad \dot \theta = - k \theta
$$

The angle to the target shrinks exponentially, so $$\eta$$ takes the shorter arc and converges to $$\eta_d$$. (The only exception is $$\theta = 180^\circ$$, where the rotation axis is not defined.)

## Controller 2: geodesic on $$S^2$$, without the heading rate

Controller 1 does not try to control the heading, and it turns out that it changes it. A rotation along $$\eta$$ changes the heading, but not the tilt. So we can take the rate $$\omega_1$$ from controller 1, and subtract its heading rate $$\dot \psi_1$$:

$$
\omega_2 = \omega_1 - \dot \psi_1 \, \eta, \qquad \dot \psi_1 = \frac{\omega_1^T e_3}{1 + \eta_z}
$$

where I used $$\omega_1^T \eta = 0$$. The extra term does not change $$\dot \eta$$, since $$\eta \times \eta = 0$$. So $$\eta$$ follows the same great circle as controller 1, at the same speed, but the heading stays constant.

## Controller 3: geodesic on $$SO(3)$$

This controller is inspired by the geometric controller commonly used on quadrotors. First turn each tilt into a full attitude, using the zero heading attitude $$R_\eta$$. Then follow the shortest rotation from $$R_\eta$$ to $$R_{\eta_d}$$:

$$
\omega = k \log \left( R_\eta^T R_{\eta_d} \right)^\vee
$$

This also drives $$\eta \to \eta_d$$, but now the body rotates about a fixed axis that is generally not perpendicular to $$\eta$$.

## Comparisons

### Path

Here are the two paths from a 60° pitch, $$\eta = (\sin 60^\circ, 0, \cos 60^\circ)$$, to a 60° roll, $$\eta_d = (0, \sin 60^\circ, \cos 60^\circ)$$:

![image](../assets/images/s2_vs_so3/paths.svg)

Controllers 1 and 2 share the same path, but the heading change for Controller 1 is 36.9°, while that of controllers 2 and 3 is 0°.

The picture on the right uses the stereographic coordinates

$$
p = \frac{1}{1 + \eta_z} \begin{bmatrix} \eta_x \\ \eta_y \end{bmatrix}
$$

and here the $$SO(3)$$ geodesic is exactly a straight line! While initially this surprised me, there is a simple reason: up to scale, the quaternion of $$R_\eta$$ is $$(1, p_y, -p_x, 0)$$. A geodesic between two quaternions lies in a plane through the origin, and dividing by the first component turns that plane into a straight line in $$p$$.

### What if the error is small?

Are the three controllers the same once linearized? Almost. Let $$\eta_d = \eta + \delta$$, where $$\delta$$ is small. Over a short distance, all the paths look like the same straight line, so to first order in $$\delta$$ all three controllers give

$$
\dot \eta = \eta \times \omega = k \delta
$$

All three controllers have the same linearized tilt dynamics. They can therefore only differ by a rotation along $$\eta$$, which is the heading rate.

**Controller 1** has no rotation along $$\eta$$, so

$$
\omega_1 = k \, (\delta \times \eta), \qquad \dot \psi_1 = k \, \frac{(\delta \times \eta)^T e_3}{1 + \eta_z}
$$

**Controller 2** removes this heading rate by construction:

$$
\omega_2 = k \, (\delta \times \eta) - \dot \psi_1 \, \eta, \qquad \dot \psi_2 = 0
$$

**Controller 3** stays on the zero heading attitudes, so its heading rate is also zero. It has the same tilt rate and the same heading rate as controller 2, and so it must be the same controller:

$$
\omega_3 = \omega_2, \qquad \dot \psi_3 = 0
$$

### Controller 1 vs 2 and 3

The heading rate $$\dot \psi_1$$ is also first order in $$\delta$$, so this difference does not vanish as the error gets smaller. If the vehicle is tilted by $$\alpha$$ from level, the heading rate relative to the total body rate is

$$
\frac{\lvert \dot \psi_1 \rvert}{\lVert \omega_1 \rVert} \leq \tan(\alpha/2)
$$

For example, suppose controller 1 is rotating the body at 10°/s to correct a small tilt error. If the vehicle is tilted by 20°, the heading drifts by up to 1.8°/s. If it is tilted by 60°, the heading drifts by up to 5.8°/s. Controllers 2 and 3 would have no drift. This explains why Controller 1 is clearly not good.

### Controller 2 vs 3

These two only differ at second order. Controller 2 heads straight for $$\eta_d$$ along the great circle, while controller 3 starts off in a slightly different direction. For a small error $$\theta$$, the angle between the two directions is at most

$$
\frac{\theta}{2} \tan(\alpha/2)
$$

At a 60° tilt, an error of 10° gives a difference of 2.9°, and an error of 1° gives 0.29°.

### Summary

| linearized about | tilt response | heading |
|:--|:--|:--|
| level | same for all three | constant for all three |
| a tilted attitude | same for all three | drifts with controller 1, constant with 2 and 3 |

So near level it does not matter which one you pick. At a steady tilt, what matters is whether you remove the heading rate, and not which geodesic you follow. The choice of geodesic only matters when the errors are large.

## How can the shortest path not be the shortest?

The $$SO(3)$$ geodesic is the shortest path **to one specific attitude**, $$R_{\eta_d}$$. The $$S^2$$ geodesic is the shortest path to **any attitude with tilt** $$\eta_d$$. This means the latter has many more places it can go, and naturally that means the paths can be shorter.

The set of attitudes with the target tilt is

$$
\{ R_z(\psi) R_{\eta_d} : \psi \in (-\pi, \pi] \}
$$

i.e., one attitude for each heading. All of them are equally good if we only care about the tilt:

![image](../assets/images/s2_vs_so3/target_set.svg)

Here is how the three controllers get to this set, all starting from the same attitude (dashed outline):

![image](../assets/images/s2_vs_so3/controllers.svg)

All of this is to say that simply requiring a tilt controller to impose "no heading change" does not specify a unique controller/path!

## What about the geometric controller on SO(3)?

The well known geometric controller of Lee, Leok and McClamroch [Ref 1] uses the attitude error

$$
e_R = \frac{1}{2} \left( R_d^T R - R^T R_d \right)^\vee = - \sin \phi \, n
$$

where $$\phi$$ and $$n$$ are the angle and axis of the shortest rotation $$R^T R_d$$. This points along the same axis as the log, so $$\omega = -k e_R$$ follows the same $$SO(3)$$ geodesic, just at a different speed.

But a quadrotor's position only cares about the thrust direction. In position mode, the position errors set the desired thrust direction, and the desired heading fills in the rest of $$R_d$$. The controller then takes the shortest path to the full $$R_d$$, which is generally not the shortest path for the thrust.

This does not break the controller, or its stability proofs. The thrust error still shrinks the whole way along either geodesic, and the stability proofs do not care which path is taken. But if the thrust direction is what matters, it makes sense to ask for it directly, and I think controller 2 makes the most sense. Controlling the thrust direction separately from the heading is not a new idea, see for example "reduced attitude" [Ref 2] from the legends of geometric control Bullo and Murray, all the way back in 1995.

## Takeaway

"Take the shortest path" is only well defined once you say which space you are in. If you care about the full attitude, use $$SO(3)$$. If you only care about one direction, use $$S^2$$.

## References
1. T. Lee, M. Leok and N. H. McClamroch, "Geometric tracking control of a quadrotor UAV on SE(3)," 49th IEEE Conference on Decision and Control (CDC), 2010, pp. 5420-5425, doi: 10.1109/CDC.2010.5717652.
2. F. Bullo, R. M. Murray and A. Sarti, ["Control on the Sphere and Reduced Attitude Stabilization"](https://resolver.caltech.edu/CaltechCDSTR:1995.CIT-CDS-95-005), 1995.
