Scripting abilities are already in place, there's a number of commands available so far. Things are still extremely verbose at this point, I'm attempting to clean things up right to the core before expanding the abilities so that I avoid clunkier code than what I have already.

### NewScene
- **scene_id:** The string id to reference this scene.
- **bgcolor:** The background color to use for this scene.

### NewMapScene
- **scene_id:** The string id to reference this scene.
- **file:** The map file to load into the scene.
- **bgcolor:** The background color to use for this scene.

### NewView scene_id view_id x y width height bgcolor
- **scene_id:** The string id to reference this scene.
- **view_id:** The string id to reference this view.
- **x:** The x position of the view on the scene.
- **y:** The y position of the view on the scene.
- **width:** The width of the view.
- **height:** The height of the view.
- **bgcolor:** The background color to use for this view.

### StartMapView
### ShowView
### NewActor
### ViewFocus
### ActorVisible
### ActorSpeed
### MoveActor
### MoveView

Some of these are already rather not useful as I haven't visited the scripting abilities in a while, I am hoping that as I document things the obvious stuff will come to light and I will get it corrected.