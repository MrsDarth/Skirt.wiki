# Maps
<img src="https://static.wikia.nocookie.net/minecraft_gamepedia/images/9/91/Map_Zoom_0.png/revision/latest?cb=20200311153330" width="200" height="200"><br>
this is a map in case you don't know

## Map View
A map view `%map%` represents a map. It contains an id, x coord, z coord, world, renderers, and a few other settings

### Id
Every time a map is created. It will have an id 
<br>![](https://imgur.com/MZyVYTA.png)<br>
As you can see in the tooltip of the item, the id for this map is 0  
The next maps created will have the ids 1, 2, and so on. This value cannot be changed
### Scale
This can also be seen from hovering your mouse on the map  
The map scale expression allows you to get or change the `Level` value between 0 and 4. 0 being most zoomed in and 4 being furthest  
The `Scale` changes according to the level `Scaling at 1:2^level`
### Coordinates
Maps have a center x and z coordinate to specify where it is in the world  
Can be get and set.

You can get or change these values using the expression 
```yml
[the] ([map] (scale|zoom)|cent(er|re) (x|z)|map id) of %maps% 
%maps%'[s] ([map] (scale|zoom)|cent(er|re) (x|z)|map id) 
```

### World
The world the map is in  
Can be get and set
```yml
[the] [map] world of %maps% 
%maps%'[s] [map] world 
```

### Lock state
When true, the map will not continue to explore the world  
<img src="https://imgur.com/OWRpexW.png" width="200" height="200">  

### Position tracking state
When true, the cursor will follow the player's position on the map  
<img src="https://imgur.com/euLYT7O.png" width="200" height="200">  

### Unlimited tracking state
When true, it will continue to show a smaller position cursor when the cursor is outside of the map's range  
![](https://imgur.com/yHdfJOy.png) 

You can get and change the states using
```yml
[the] [map] (lock[ed]|position tracking|unlimited tracking) [stat(e|us)]  of %maps% 
%maps%'[s] [map] (lock[ed]|position tracking|unlimited tracking) [stat(e|us)]  
```
