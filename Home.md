Welcome to the KDC wiki!


Code- https://github.com/slzeng/KDC/archive/master.zip

**Part 1** 

The main task to getting Part 1 to work, was to figure out the forward kinematics of the snake robot. In order to this, we needed to determine the position of the tip in the coordinates of the first joint which involved figuring out the homogeneous transformation that transformed the tip coordinates to the first joint coordinates. Using the hint given, which showed how to move from coordinates in frame 2 to coordinates in frame 1, we just rearranged the equation to move from coordinates in frame 1 to frame 2, since we are doing forward kinematics. 

After working out the homogeneous transformation for each joint, to get the tip in the coordinates of the first frame, we just needed to multiply the homogeneous transformations in order with respect to the global frame (1st joint frame). “In order” meant that we followed the motion from the first link to the last. 

Once this was figured out, the task of setting up fmincon was easy. The minimizing function took in the roll, pitch and you and found where the tip was using the forward kinematics. It then found the Euclidean distance of the tip from the target position and used this as the score. The constraint function took in the obstacles and checked to make sure none of the links were intersecting the spheres. 

**Part 2 **

Part 2 followed in very much the same stride as part 1. To calculate the derivative symbolic math was used to get the forward kinematics homogeneous transformation. The jacobian of this was found using the jacobian function in matlab. The result was then converted to Matlab code so that it could be used in the objective function. If X were to be defined as the state, that is x, y, z and the quaternion,  and were to be defined as the roll, pitch and yaw then the derivative would be given by X= Xroll1 Xpitch1Xyaw1; ... Xrolln XpitchnXyawn for a n-link robot. This was calculated and passed as an output of the objective function. 

**Part 3 **

In general we found that using the derivative during optimization greatly increased the run time. For example, using the same obstacles, bounds and starting position, the interior-point algorithm found the solution in 0.57 seconds, while using the derivative with the optimization took 29.1 seconds. This is just length of time to run the optimization routine. If the time taken to calculate the jacobian using the symbolic math were included then the run time would be 48.8 seconds. It is obvious that the symbolic math takes so much time especially so when the jacobian need to be calculated. We theorize that the optimization itself takes long because the values of roll, pitch and yaw need to be plugged into the jacobian function and evaluated so this may take some time. 

![Algorithm Comparison Table](https://github.com/slzeng/KDC/blob/master/comparison%20table.PNG)

As it can be seen from the results, the interior-point algorithm had the shortest run time with and without the derivative. Additionally, the interior-point algorithm consistently found the target while the other algorithms did not perform as well. 

**Part 4** 

The first minimum was found by fmincon. The subsequent minimas were found by taking the first solution found and changing the sign of some of the angles and using this as the new starting point for the optimization. Thus alternate local minimas were found. 

Target- [0.1; -.15; 2; 1; 0; 0; 0]
Minimum found by fmincon:

Roll = 2.4053     
       1.0416
       -0.4800
       -1.0291 


Yaw =-0.8584
     -1.9404
     0.2703
     -0.7787

State = 0.1000
       -0.1500
        2.0000
        1.0000
        0.0000
        0.0000
        0.0000

![Image of 1st Minima Found by fmincon](https://github.com/slzeng/KDC/blob/master/1st.PNG)

2nd Local Minima for same target 

Roll = 2.0085
       0.7241
       -0.1206
       -2.1018

Pitch = -13.4578
        -9.5568
        7.2727
       -2.8397 

Yaw = -1.2339
      -1.3657
       0.5832
       -0.9574 

State=  0.1000
       -0.1500
        2.0000
        1.0000
       -0.0000
       -0.0000
        0.0000
![Image of 2nd Minima Found by fmincon](https://github.com/slzeng/KDC/blob/master/2nd.PNG)

3rd Minima for same target 

state = 0.1000
       -0.1500
        2.0000
        1.0000
        0.0000
       -0.0000
        0.0000


Roll = 2.2928
       0.9862
      -0.0990
      -1.4951


Pitch =-13.5518
       -9.7395
       -6.8811
       -2.7670


Yaw = -1.3551
      -2.5839
      -1.2320
      -0.2013

![Image of 3rd Minima Found by fmincon](https://github.com/slzeng/KDC/blob/master/3rd.PNG)



