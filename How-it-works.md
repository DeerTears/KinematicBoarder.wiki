This writeup is very much in-progress. My endgoal is to create a tutorial that will showcase how you can make this kind of code for your own Godot game.

# Player Node Layout

`Spatial
  KinematicBody
    CollisionShape: Sphere/Capsule
    Spatial
      MeshInstance: Player Mesh
      MeshInstance: Board Mesh
  Spatial
    Camera
  Spatial
    MeshInstance: Quad Mesh
    Viewport
      MarginContainer
        Label`

