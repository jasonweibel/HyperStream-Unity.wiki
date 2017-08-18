<div id="page">

<div id="main" class="aui-page-panel">

<div id="main-header">

<div id="breadcrumb-section">

1.  <span>[Hyperstream](index.html)</span>
2.  <span>[Unity](Unity_15958999.html)</span>
3.  <span>[Unity Lessons](Unity-Lessons_32580873.html)</span>
4.  <span>[Unity Tanks Game](Unity-Tanks-Game_32581187.html)</span>

</div>

# <span id="title-text">Hyperstream : Unity Tanks Game - Lesson 2 - Add Shell Creation and Firing</span>

</div>

<div id="content" class="view">

<div class="page-metadata">Created by <span class="author">Weibel, Jason</span>, last modified on Aug 12, 2017</div>

<div id="main-content" class="wiki-content group">

# Update TankShooting.cs File

1.  <span>Open TankShooting.cs file in Visual Studio</span>
2.  <span>Uncomment public and private properties.  

    <span class="confluence-embedded-file-wrapper">![](attachments/32581255/32581234.png)</span>  

    </span>
3.  <span>Uncomment OnEnable method  

    <span class="confluence-embedded-file-wrapper">![](attachments/32581255/32581235.png)</span>  

    </span>
4.  <span>Uncomment Start method  

    <span class="confluence-embedded-file-wrapper">![](attachments/32581255/32581236.png)</span>  

    </span>
5.  <span>Uncomment Fire method  

    <span class="confluence-embedded-file-wrapper">![](attachments/32581255/32581237.png)</span>  

    </span>
6.  <span>Uncomment Update method  

    <span class="confluence-embedded-file-wrapper">![](attachments/32581255/32581238.png)</span>  

    </span>

# Update TankManager.cs File

1.  <span>Open TankManager.cs file in Visual Studio</span>
2.  <span>Uncomment line 36.  

    <span class="confluence-embedded-file-wrapper">![](attachments/32581255/32581239.png)</span>  

    </span>
3.  <span>Uncomment line 57  
    <span class="confluence-embedded-file-wrapper">![](attachments/32581255/32581240.png)</span>  

    </span>
4.  <span>Uncomment line 67  

    <span class="confluence-embedded-file-wrapper">![](attachments/32581255/32581241.png)</span>  

    </span>

# Update ShellExplosion.cs File

1.  <span>Open ShellExplosion.cs file in Visual Studio</span>
2.  <span>Uncomment public properties  

    <span class="confluence-embedded-file-wrapper">![](attachments/32581255/32581242.png)</span>  

    </span>
3.  <span>Uncomment Start method  

    <span class="confluence-embedded-file-wrapper">![](attachments/32581255/32581243.png)</span>  

    </span>
4.  <span>Uncomment CalculateDamage method  

    <span class="confluence-embedded-file-wrapper">![](attachments/32581255/32581244.png)</span>  

    </span>
5.  <span>Uncomment OnTriggerEnter method  

    <span class="confluence-embedded-file-wrapper">![](attachments/32581255/32581245.png)</span>  

    </span>

## Update TankShooting.cs File

1.  <span>Open TankShooting.cs File in Visual Studio</span>
2.  <span>In Fire method uncomment lines 97 and 98.  

    <span class="confluence-embedded-file-wrapper">![](attachments/32581255/32581246.png)</span>  

    </span>
3.  In Update method uncomment lines 64 and 65.  

    <span class="confluence-embedded-file-wrapper">![](attachments/32581255/32581247.png)</span>  

# Add Tank Shooting Script to Tank Prefab

1.  <span>Select Tank Prefab  
    <span class="confluence-embedded-file-wrapper">![](attachments/32581255/32581248.png)</span>  

    </span>
2.  <span>Add Script TankShooting</span>
3.  <span>Set Script Properties  
    Todo - figure out how AimSlider gets assigned.  

    <span class="confluence-embedded-file-wrapper">![](attachments/32581255/32581249.png)</span>  

    </span>

# Add Shell Explosion Script to Shell Prefab

1.  <span>Select Shell Prefab  

    <span class="confluence-embedded-file-wrapper">![](attachments/32581255/32581250.png)</span>  

    </span>
2.  <span>Add Shell Explosion Script Component  

    <span class="confluence-embedded-file-wrapper confluence-embedded-manual-size">![](attachments/32581255/32581251.png)</span><span class="confluence-embedded-file-wrapper confluence-embedded-manual-size">![](attachments/32581255/32581252.png)</span><span class="confluence-embedded-file-wrapper confluence-embedded-manual-size">![](attachments/32581255/32581253.png)</span>  

    </span>
3.  <span>Set Properties  
    Drag the CompleteShellExplosion prefab onto the Explosion Particles property.  

    <span class="confluence-embedded-file-wrapper">![](attachments/32581255/32581254.png)</span>  

    </span>
4.  <span>  
    </span>

<span>  
</span>

<span>  
</span> 

<span>  
</span> 

<span>  
</span>

</div>

<div class="pageSection group">

<div class="pageSectionHeader">

## Attachments:

</div>

<div class="greybox" align="left">![](images/icons/bullet_blue.gif) [image2017-8-12_10-10-17.png](attachments/32581255/32581234.png) (image/png)  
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
</div>

</div>

</div>

</div>

<div id="footer" role="contentinfo">

<section class="footer-body">

Document generated by Confluence on Aug 18, 2017 09:14

<div id="footer-logo">[Atlassian](http://www.atlassian.com/)</div>

</section>

</div>

</div>