
# Hyperstream : Unity Simple Ball Rolling Game: Lesson 2 - Setup Camera

1.  Open Unity project started with [Unity Simple Ball Rolling Game: Lesson 1 - Setup Sphere and Terrain  
    ](27756143)
2.  Add a New Script Component to the Main Camera

    1.  Select the Main Camera from the Hierarchy window.
    2.  Click on Add Component button and select New Script.  

        ![](attachments/UnitySimpleBallRollingGame-Lesson2-SetupCamera/27757616.png)  

        ![](attachments/UnitySimpleBallRollingGame-Lesson2-SetupCamera/27757617.png)  

    3.  Open new CameraController script located in the Asset window with Visual Studio Express.
    4.  Edit CameraController script.   

        

        **SphereController**

        using UnityEngine;
        using System.Collections;

        public class CameraController : MonoBehaviour
        {
            public GameObject Player;
            private Vector3 _offset;

            void Start()
            {
                _offset = transform.position - Player.transform.position;
            }

            void LateUpdate()
            {
                transform.position = Player.transform.position + _offset;
            }
        }

    5.  Associate Sphere to Player field in Camera Controller  
        From the Hierarchy window select the Sphere.  Drag the selected Sphere into the Player field of the Camera Controller Script.  

        ![](attachments/UnitySimpleBallRollingGame-Lesson2-SetupCamera/27757618.png)  

3.  Using Scene drag camera so it shows the Sphere in the Camera Preview window.  

    ![](attachments/UnitySimpleBallRollingGame-Lesson2-SetupCamera/27757619.png)  

4.  Run project 

## Attachments:



![](images/icons/bullet_blue.gif) [image2017-5-24_8-33-13.png](attachments/UnitySimpleBallRollingGame-Lesson2-SetupCamera/27757600.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-5-24_8-30-37.png](attachments/UnitySimpleBallRollingGame-Lesson2-SetupCamera/27757601.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-5-24_8-29-14.png](attachments/UnitySimpleBallRollingGame-Lesson2-SetupCamera/27757602.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-5-24_8-28-28.png](attachments/UnitySimpleBallRollingGame-Lesson2-SetupCamera/27757603.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-5-24_8-21-47.png](attachments/UnitySimpleBallRollingGame-Lesson2-SetupCamera/27757604.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-5-24_8-20-42.png](attachments/UnitySimpleBallRollingGame-Lesson2-SetupCamera/27757605.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-5-24_8-14-14.png](attachments/UnitySimpleBallRollingGame-Lesson2-SetupCamera/27757606.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-5-24_8-11-49.png](attachments/UnitySimpleBallRollingGame-Lesson2-SetupCamera/27757607.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-5-24_8-9-31.png](attachments/UnitySimpleBallRollingGame-Lesson2-SetupCamera/27757608.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-5-24_8-8-10.png](attachments/UnitySimpleBallRollingGame-Lesson2-SetupCamera/27757609.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-5-24_8-6-26.png](attachments/UnitySimpleBallRollingGame-Lesson2-SetupCamera/27757610.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-5-24_8-5-32.png](attachments/UnitySimpleBallRollingGame-Lesson2-SetupCamera/27757611.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-5-24_8-4-29.png](attachments/UnitySimpleBallRollingGame-Lesson2-SetupCamera/27757612.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-5-24_8-1-11.png](attachments/UnitySimpleBallRollingGame-Lesson2-SetupCamera/27757613.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-5-24_7-58-53.png](attachments/UnitySimpleBallRollingGame-Lesson2-SetupCamera/27757614.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-5-24_7-56-3.png](attachments/UnitySimpleBallRollingGame-Lesson2-SetupCamera/27757615.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-6-1_8-5-26.png](attachments/UnitySimpleBallRollingGame-Lesson2-SetupCamera/27757616.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-6-1_8-5-49.png](attachments/UnitySimpleBallRollingGame-Lesson2-SetupCamera/27757617.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-6-1_8-10-12.png](attachments/UnitySimpleBallRollingGame-Lesson2-SetupCamera/27757618.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-6-1_8-12-21.png](attachments/UnitySimpleBallRollingGame-Lesson2-SetupCamera/27757619.png) (image/png)  
