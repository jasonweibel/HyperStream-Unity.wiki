# Hyperstream : Unity Simple Ball Rolling Game: Lesson 1 - Setup Sphere and Terrain


# Notes

These lessons are intended to help mentors quickly get up to speed with Unity.  The hope is the lessons can be used in a 'show then do' format giving students flexibility to change the game as they prefer.

# Lesson 1 - Setup Sphere and Terrain

1.  Open Unity
2.  Select File -> New Project  
     ![](attachments/27756143/27756127.png)
3.  Complete new project form:
    1.  Name project SimpleBallRollingGame
    2.  Set project location
    3.  Check 3D  
         ![](attachments/27756143/27756142.png)
4.  Save Scene
    1.  Select Save Scenes from File menu.  
         ![](attachments/27756143/27756131.png)
    2.  Name scene Main  
         ![](attachments/27756143/27756132.png)
5.  Create a Terrain  
     ![](attachments/27756143/27756129.png)
6.  Resize Terrain  
     ![](attachments/27756143/27756130.png)
7.  Set Terrain position
    1.   ![](attachments/27756143/27756135.png)
8.  Create Sphere  
     ![](attachments/27756143/27756133.png)
9.  Reset Sphere position  
     ![](attachments/27756143/27756134.png)
10.  Change Sphere position  
     ![](attachments/27756143/27756136.png)
11.  Create SphereController script  
     ![](attachments/27756143/27756137.png)
12.   ![](attachments/27756143/27756138.png)  

13.  Edit SphereController script

    using UnityEngine;
    using UnityEngine.UI;
    using System.Collections;

    public class SphereController : MonoBehaviour
    {
        public float Speed;
        private Rigidbody _rb;

        void Start()
        {
            _rb = GetComponent<Rigidbody>();
        }

        void FixedUpdate()
        {
            var moveHorizontal = Input.GetAxis("Horizontal");
            var moveVertical = Input.GetAxis("Vertical");
            var movement = new Vector3(moveHorizontal, 0.0f, moveVertical);

            _rb.AddForce(movement * Speed);
        }
    }

14.  Add Rigidbody component to Sphere  
     ![](attachments/27756143/27756139.png)  

     ![](attachments/27756143/27756140.png)  

15.  Play  
     ![](attachments/27756143/27756141.png)

