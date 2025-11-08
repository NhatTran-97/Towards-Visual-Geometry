## Talke about 3D vision for robot basics, because we are interested in autonomou navigation and visual navigation
1. Chapter1. Camera Parameters

Camera system . The question is How these graphics peopel like engineers who made this game engine projected all these 3D objects onto 2D camera, they actually more like a render, right? We want to know that because we as a robotics engineer, we want to know how these images formed to measure the 3D world in real time. And when it comes to computer graphics, as the theory behind of it is nothing different than the real time computer vision or camera image formation
![alt text](image-1.png)
### Image Formation
So as you have seen, there is a camera and then a bunch of boxes are there , and then the camera view
![alt text](image-2.png)
And this image size here is like 1600 x 600. And then there is a green box at the world coordinate [2 0 5]. And then on the image, the green box location, the center location [1908 450]. But how I mean you dont't actually measure because if you are a computer graphic engineer, you gotta calculate this. But hgow do you calculate that? And that's my question
![alt text](image-3.png)

- Camera Intrinsic Parameter Matrix
$$
\begin{bmatrix} x \\  y \\ w \\ \end{bmatrix} = \begin{bmatrix} f_x \  0 \  c_x \ \\ 0 \ f_y \ c_y \ \end{bmatrix} \begin{bmatrix} R_{00} \ R_{01} \ R_{02} \ t_x \\ R_{10} \ R_{11} \ R_{12} \ t_y \\ R_{20} \ R_{21} \ R_{22} \ tz\end{bmatrix} \begin{bmatrix} X \\ Y \\ Z \\ 1\end{bmatrix}
$$
- $f_x$ = focal length x
- $f_y$ = focal length y
- $c_x$ = principle point x
- $c_y$ principle point y

![alt text](image-4.png)

At the end of the day, we are going to end up with this intrinsic matrix only and X,Y, Z is the world coordinate, [x, y, w] image localtion. i know the HG homogenous coordinate is kind of annoying but please bear with me for now 

![alt text](image-5.png)

So here is a bigger picture, there is an object in the real world, and there is your image and the $c_x, c_y$ is standard location or principle point and fancy world of an image and then you want to calculate the $u, v$, the XY location, the XY location of the image for that corresponding object on the image. $(u, v)$, which is actual pixel location of this image. So before we talk anything about the serious math. Let's just try to implement this in python
![alt text](image-6.png)


## Camera Intrinsic Deeper Dive

![alt text](image-7.png)

Now we can easily define our coordinate system on the image. And there is an object and then our accesses of the image is towards the right and then our XY is the image is towards the bottom of the image and we call it x,y or just U and V. 

![alt text](image-8.png)

![alt text](image-9.png)

![alt text](image-10.png)

![alt text](image-11.png)

So why are they using homogenous coordinate? And that's because we know that they are physically the same point, you want to represent mathematically, they are the same point, if this image size is small, large, if it is closer, the image size will be larger, but you wanna make sure they are the same physical point 
![alt text](image-12.png)

![alt text](image-13.png)
 
![alt text](image-14.png)

![alt text](image-15.png)

## B. Camera Extrinsic Deeper Dive
So to begin with, from the robotics 101, in chapter 1 about the rotation matrix, we talked about angular positions and linear positions. Because when it comes to robot to describe not only (X, Y, Z) linear position but also this orientation is really important because orientation is another physical location like in 3D space, and you cannot miss. Most of the time this angular position can be  represented as all angles, like roll, pitch, yaw. Then these Euler angles can be representing the rotation matrix. However the sensors were only gibing us angular velocity and that why we have to use some kind of Roger gas formula to build rotation matrix. 

![alt text](image-16.png)

![alt text](image-17.png)

![alt text](image-18.png)

![alt text](image-19.png)

![alt text](image-20.png)

![alt text](image-21.png)

![alt text](image-22.png)

![alt text](image-23.png)
![alt text](image-24.png)