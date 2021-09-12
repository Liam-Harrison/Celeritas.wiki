Here's a quick tutorial on how to set up the goop system on ships.

1. Add the goop_bubbles and goop_trail to the ship prefab's children (Can be found in Assets > Prefabs > Particles).

![](https://i.imgur.com/ruKZMXi.gif)

2. Position the goop_trail towards the back of the ship and adjust to your liking.
3. Click on the goop_bubbles prefab and drop down the "shape" section, then replace the "mesh" with your ship's mesh.

![](https://i.imgur.com/cAqxMAU.gif)

![](https://i.imgur.com/RQnezvh.png)

4. Click on the parent of the ship prefab and add a GoopRandomizer script to the object.
5. Drag the goop shader into the "Goop Shader" field (Shader can be found in Assets > Materials > General > "Goop").
6. Drag the game object which contains the "Mesh Renderer" component into the "Ship Mesh Renderer" field.
7. Drag the goop_bubbles game object in your prefab into the "Goop Bubbles" field.

![](https://i.imgur.com/5mjczzG.gif)

The end result structure should look similar to this:

![](https://i.imgur.com/J8ZTo4R.png)