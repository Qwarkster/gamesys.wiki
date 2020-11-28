Scripting abilities are already in place, there's a number of commands available so far. Things are still extremely verbose at this point, I'm attempting to clean things up right to the core before expanding the abilities so that I avoid clunkier code than what I have already.

### NewScene _scene_id bgcolor_
- **scene_id:** The string id to reference this scene.
- **bgcolor:** The background color to use for this scene.

### NewMapScene _scene_id file bgcolor_
- **scene_id:** The string id to reference this scene.
- **file:** The map file to load into the scene.
- **bgcolor:** The background color to use for this scene.

### NewView scene_id view_id x y width height bgcolor
### StartMapView
### ShowView
### NewActor
### ViewFocus
### ActorVisible
### ActorSpeed
### MoveActor
### MoveView

Some of these are already rather not useful as I haven't visited the scripting abilities in a while, I am hoping that as I document things the obvious stuff will come to light and I will get it corrected.