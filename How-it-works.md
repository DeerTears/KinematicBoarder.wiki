This writeup is very much in-progress.

## The limitations of KinematicBoarder
1. Not accurate simulation of physics
2. Really rudimentary turning
3. Meant to recreate arcade-style snowboard games from the 2000s

## Where this code could be applied
1. A marble racing game
2. Your own snowboarding game
3. A very versatile tank game
4. A partial solution for traversing planet surfaces with notable gravity changes, like Mario Galaxy

## Player Node Layout

``Spatial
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
        Label``

## Overview:

