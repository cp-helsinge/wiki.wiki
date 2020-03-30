This is a frame for developing 2D arcade style games. 

## Getting stated

## Animation
The animation class is used to load and execute animation and images.

Formats:
* image file. PNG files is a good choices.
* image file series. A collection of image files, that together forms an animation. All image files has the same names, with an index number added to it; like alien_1.png, aline_2.png, ...
* image file containing a sprite map. It's just a regular image file, but the image is a collection of smaller images, put together. All the small images, must have the same size, so that the program can split the image op, into frames.

Class:

    Animate(file_name [, rectangle [,  frame rate [, loops [, sprite map rectangle ]]]] )

* file name: full path filename of an image file, or if the file name contains the text: "{index}" it is replaces with a number, starting from 0, and loaded as a collection of frame images.
* rectangle: defining animation size on screen. The program might also use the location as a starting point, in the game. Images will be descaled to fit. defaults to image size.
* frame rate: specify how many frames are shown, pr. second. defaults to running the whole collection in a second.
* loops: specify how many times the animation runs. 0 = using first image in the series as a still image. 1 = animating the series one time, and ends with the last image. -1 = loop forever. > 1 = number of loops performed, ending with the last image.
* sprite map rectangle: Specifies the size of each frame inside the sprite map image.frames are read from left to right, top, down. Each frame must have the same size.

   Animate.get_surface()

returns image surface, to blit to the directly to the screen. 
the get_surface function, takes care of frame rates and looping. 

    Animate.collection[]

is a list of descaled images, that can be used individually 

    Aminate.rect


Example:

    import pygame
    from game_object import animation
    
    pygame.init()
    window = pygame.display.set_mode((800,600)) 
    clock = pygame.time.Clock()
    
    ufo = animation.Animate("ufo.png",(200,200,150,75),20,-1,(100,50)) 
        
    stop = False
    while not stop:
      clock.tick( 30 )
      for event in pygame.event.get():
        if event.type == pygame.QUIT: stop = True
        if event.type == pygame.KEYDOWN and event.key == pygame.K_ESCAPE: stop = True
    
      window.fill((150, 150, 0))
      window.blit(ufo.surface(), ufo.rect)
      pygame.display.flip()
    
    pygame.quit()


![](https://github.com/cp-helsinge/2020-attack/tree/master/wiki_image/ufo.gif)