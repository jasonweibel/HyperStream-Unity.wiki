
    
    # Hyperstream : Unity 2D Rogue - Lesson 3 - Create and Move Enemy
    
    
    
    1.  Open GameManager script in Visual Studio
    2.  Uncomment enemies private variable, line 23.  
    
        ![](attachments/35782807/35782799.png)  
    
        
    3.  In GameManagaer script uncomment instanciation of list of enemies, line 48 of Awake method.  
    
        ![](attachments/35782807/35782800.png)
    4.  In GameManager script uncomment clearing of the enemies list in the InitGame method, line 96.  
    
        ![](attachments/35782807/35782801.png)  
    
    5.  In the GameManager script uncomment the enemies.Add method call.  
    
        ![](attachments/35782807/35782802.png)  
    
    6.  In the GameManager script uncomment the if statement that checks if enemies count is 0.  Also uncomment the for loop that calls the WairForSeconds method.  
    
        ![](attachments/35782807/35782803.png)  
    
    7.  Open Enemy.cs script in Visual Studio and uncomment MoveEnemy method, line 58.  
    
        ![](attachments/35782807/35782804.png)  
    
    8.  Open GameManager.cs script and uncomment enemies[i].MoveEnemy() in the MoveEnemies method, line 168.  
    
        ![](attachments/35782807/35782805.png)  
    
    9.  Open BoardManager script and uncomment LayoutObjectAtRandom (enemyTiles, enemyCount, enemyCount) in SetupScene method, line 150.  
    
        ![](attachments/35782807/35782806.png)  
    

    
    ## Attachments:
    
    
    
    ![](images/icons/bullet_blue.gif) [image2017-9-18_12-34-31.png](attachments/35782807/35782799.png) (image/png)  
    ![](images/icons/bullet_blue.gif) [image2017-9-18_12-35-4.png](attachments/35782807/35782800.png) (image/png)  
    ![](images/icons/bullet_blue.gif) [image2017-9-18_12-35-22.png](attachments/35782807/35782801.png) (image/png)  
    ![](images/icons/bullet_blue.gif) [image2017-9-18_12-35-43.png](attachments/35782807/35782802.png) (image/png)  
    ![](images/icons/bullet_blue.gif) [image2017-9-18_12-36-5.png](attachments/35782807/35782803.png) (image/png)  
    ![](images/icons/bullet_blue.gif) [image2017-9-18_12-36-26.png](attachments/35782807/35782804.png) (image/png)  
    ![](images/icons/bullet_blue.gif) [image2017-9-18_12-36-44.png](attachments/35782807/35782805.png) (image/png)  
    ![](images/icons/bullet_blue.gif) [image2017-9-18_12-37-6.png](attachments/35782807/35782806.png) (image/png)  
    
    