<div id="page">

<div id="main" class="aui-page-panel">

<div id="main-header">

<div id="breadcrumb-section">

1.  <span>[Hyperstream](index.html)</span>
2.  <span>[Unity](Unity_15958999.html)</span>
3.  <span>[Unity Lessons](Unity-Lessons_32580873.html)</span>
4.  <span>[Unity Tanks Game](Unity-Tanks-Game_32581187.html)</span>

</div>

# <span id="title-text">Hyperstream : Unity Tanks Game - Lesson 4 - Add Audio Mixing</span>

</div>

<div id="content" class="view">

<div class="page-metadata">Created by <span class="author">Weibel, Jason</span> on Aug 11, 2017</div>

<div id="main-content" class="wiki-content group">

# Enable Engine Audio Code

1.  <span>Open TankMovement.cs file in Visual Studio</span>
2.  <span>Uncomment EngineAudio method on linew 83 - 108.  

    <span class="confluence-embedded-file-wrapper confluence-embedded-manual-size">![](attachments/32581202/32581189.png)</span>  

    </span>
3.  <span>Uncomment the call of the EngineAudio method on line 79.  

    <span class="confluence-embedded-file-wrapper confluence-embedded-manual-size">![](attachments/32581202/32581190.png)</span>  

    </span>
4.  <span>Uncomment the setting of the original pitch variable.  

    <span class="confluence-embedded-file-wrapper confluence-embedded-manual-size">![](attachments/32581202/32581191.png)</span></span>

# Enable Explosion Audio Code

1.  <span>Open ShellExplosion.cs file in Visual Studio</span>
2.  <span>Uncomment line 62  

    <span class="confluence-embedded-file-wrapper confluence-embedded-manual-size">![](attachments/32581202/32581192.png)</span>  
    </span>

# Add Background Music

1.  <span>Select GameManager</span>
2.  <span>Add Audio --> Audio Source component</span>
3.  <span>Change AudioClip to Background Music  

    <span class="confluence-embedded-file-wrapper confluence-embedded-manual-size">![](attachments/32581202/32581193.png)</span>  
    </span>
4.  <span>Change output to Music  

    <span class="confluence-embedded-file-wrapper confluence-embedded-manual-size">![](attachments/32581202/32581194.png)</span>  

    </span>
5.  <span>Check the Play On Awake checkbox</span>
6.  <span>Check the Loop checkbox</span>
7.  <span>Play game.</span>
8.  <span>Have students experiment with changing priority, volume, pitch, and other settings.</span>

## <span>Finished Background Music Audio Source Component</span>

<span>  
</span>

<span><span class="confluence-embedded-file-wrapper">![](attachments/32581202/32581195.png)</span>  
</span>

<span>  
</span>

# Add Tank Engine Audio

1.  <span>Select Tank Prefab  

    <span class="confluence-embedded-file-wrapper confluence-embedded-manual-size">![](attachments/32581202/32581196.png)</span>  

    </span>
2.  <span>Add Audio Source Component</span>
3.  <span>Set Audio Clip to EngineIdle  

    <span class="confluence-embedded-file-wrapper confluence-embedded-manual-size">![](attachments/32581202/32581197.png)</span>  

    </span>
4.  <span>Set ouput to Driving  

    <span class="confluence-embedded-file-wrapper confluence-embedded-manual-size">![](attachments/32581202/32581198.png)</span>  

    </span>
5.  <span>Check the Play On Awake and Loop check boxes  
    </span>

## <span>Finished Tank Engine Audio Source Component</span>

<span><span class="confluence-embedded-file-wrapper">![](attachments/32581202/32581199.png)</span></span>

<span><span class="confluence-embedded-file-wrapper">![](attachments/32581202/32581200.png)</span></span>

# <span>Add Tank Impact Audio Component</span>

<span>  
</span>

<span><span class="confluence-embedded-file-wrapper">![](attachments/32581202/32581201.png)</span>  
</span>

<span>  

</span> 

</div>

<div class="pageSection group">

<div class="pageSectionHeader">

## Attachments:

</div>

<div class="greybox" align="left">![](images/icons/bullet_blue.gif) [image2017-8-11_14-55-34.png](attachments/32581202/32581189.png) (image/png)  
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