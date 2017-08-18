# Hyperstream : Unity Tanks Game - Lesson 2 - Add Shell Creation and Firing

# Update TankShooting.cs File

1.  Open TankShooting.cs file in Visual Studio
2.  Uncomment public and private properties.  

    ![](attachments/32581255/32581234.png)  

    
3.  Uncomment OnEnable method  

    ![](attachments/32581255/32581235.png)  

    
4.  Uncomment Start method  

    ![](attachments/32581255/32581236.png)  

    
5.  Uncomment Fire method  

    ![](attachments/32581255/32581237.png)  

    
6.  Uncomment Update method  

    ![](attachments/32581255/32581238.png)  

    

# Update TankManager.cs File

1.  Open TankManager.cs file in Visual Studio
2.  Uncomment line 36.  

    ![](attachments/32581255/32581239.png)  

    
3.  Uncomment line 57  
    ![](attachments/32581255/32581240.png)  

    
4.  Uncomment line 67  

    ![](attachments/32581255/32581241.png)  

    

# Update ShellExplosion.cs File

1.  Open ShellExplosion.cs file in Visual Studio
2.  Uncomment public properties  

    ![](attachments/32581255/32581242.png)  

    
3.  Uncomment Start method  

    ![](attachments/32581255/32581243.png)  

    
4.  Uncomment CalculateDamage method  

    ![](attachments/32581255/32581244.png)  

    
5.  Uncomment OnTriggerEnter method  

    ![](attachments/32581255/32581245.png)  

    

## Update TankShooting.cs File

1.  Open TankShooting.cs File in Visual Studio
2.  In Fire method uncomment lines 97 and 98.  

    ![](attachments/32581255/32581246.png)  

    
3.  In Update method uncomment lines 64 and 65.  

    ![](attachments/32581255/32581247.png)  

# Add Tank Shooting Script to Tank Prefab

1.  Select Tank Prefab  
    ![](attachments/32581255/32581248.png)  

    
2.  Add Script TankShooting
3.  Set Script Properties  
    Todo - figure out how AimSlider gets assigned.  

    ![](attachments/32581255/32581249.png)  

    

# Add Shell Explosion Script to Shell Prefab

1.  Select Shell Prefab  

    ![](attachments/32581255/32581250.png)  

    
2.  Add Shell Explosion Script Component  

    ![](attachments/32581255/32581251.png)![](attachments/32581255/32581252.png)![](attachments/32581255/32581253.png)  

    
3.  Set Properties  
    Drag the CompleteShellExplosion prefab onto the Explosion Particles property.  

    ![](attachments/32581255/32581254.png)  


## Attachments:



![](images/icons/bullet_blue.gif) [image2017-8-12_10-10-17.png](attachments/32581255/32581234.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-12_10-10-30.png](attachments/32581255/32581235.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-12_10-10-42.png](attachments/32581255/32581236.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-12_10-11-11.png](attachments/32581255/32581237.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-12_10-11-31.png](attachments/32581255/32581238.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-12_10-12-24.png](attachments/32581255/32581239.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-12_10-12-48.png](attachments/32581255/32581240.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-12_10-13-8.png](attachments/32581255/32581241.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-12_10-13-37.png](attachments/32581255/32581242.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-12_10-13-50.png](attachments/32581255/32581243.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-12_10-14-4.png](attachments/32581255/32581244.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-12_10-14-21.png](attachments/32581255/32581245.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-12_10-14-45.png](attachments/32581255/32581246.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-12_10-14-57.png](attachments/32581255/32581247.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-12_10-15-28.png](attachments/32581255/32581248.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-12_10-15-56.png](attachments/32581255/32581249.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-12_10-16-28.png](attachments/32581255/32581250.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-12_10-16-49.png](attachments/32581255/32581251.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-12_10-16-58.png](attachments/32581255/32581252.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-12_10-17-3.png](attachments/32581255/32581253.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-12_10-17-24.png](attachments/32581255/32581254.png) (image/png)  




















