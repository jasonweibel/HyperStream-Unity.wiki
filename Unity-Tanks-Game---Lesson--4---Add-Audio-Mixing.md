
# Hyperstream : Unity Tanks Game - Lesson 4 - Add Audio Mixing

# Enable Engine Audio Code

1.  Open TankMovement.cs file in Visual Studio
2.  Uncomment EngineAudio method on linew 83 - 108.  

    ![](attachments/32581202/32581189.png)  

    
3.  Uncomment the call of the EngineAudio method on line 79.  

    ![](attachments/32581202/32581190.png)  

    
4.  Uncomment the setting of the original pitch variable.  

    ![](attachments/32581202/32581191.png)

# Enable Explosion Audio Code

1.  Open ShellExplosion.cs file in Visual Studio
2.  Uncomment line 62  

    ![](attachments/32581202/32581192.png)  
    

# Add Background Music

1.  Select GameManager
2.  Add Audio --> Audio Source component
3.  Change AudioClip to Background Music  

    ![](attachments/32581202/32581193.png)  
    
4.  Change output to Music  

    ![](attachments/32581202/32581194.png)  

    
5.  Check the Play On Awake checkbox
6.  Check the Loop checkbox
7.  Play game.
8.  Have students experiment with changing priority, volume, pitch, and other settings.

## Finished Background Music Audio Source Component

![](attachments/32581202/32581195.png)  

# Add Tank Engine Audio

1.  Select Tank Prefab  

    ![](attachments/32581202/32581196.png)  

    
2.  Add Audio Source Component
3.  Set Audio Clip to EngineIdle  

    ![](attachments/32581202/32581197.png)  

    
4.  Set ouput to Driving  

    ![](attachments/32581202/32581198.png)  

    
5.  Check the Play On Awake and Loop check boxes  
    

## Finished Tank Engine Audio Source Component

![](attachments/32581202/32581199.png)

![](attachments/32581202/32581200.png)

# Add Tank Impact Audio Component


![](attachments/32581202/32581201.png)  

## Attachments:



![](images/icons/bullet_blue.gif) [image2017-8-11_14-55-34.png](attachments/32581202/32581189.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-11_14-56-16.png](attachments/32581202/32581190.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-11_14-56-38.png](attachments/32581202/32581191.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-11_14-57-46.png](attachments/32581202/32581192.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-11_14-59-6.png](attachments/32581202/32581193.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-11_14-59-34.png](attachments/32581202/32581194.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-11_15-0-11.png](attachments/32581202/32581195.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-11_15-1-25.png](attachments/32581202/32581196.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-11_15-1-59.png](attachments/32581202/32581197.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-11_15-2-29.png](attachments/32581202/32581198.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-11_15-3-12.png](attachments/32581202/32581199.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-11_15-3-33.png](attachments/32581202/32581200.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-8-11_15-4-10.png](attachments/32581202/32581201.png) (image/png)  


