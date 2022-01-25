## **Entity**
**Description:** Entity is a gameObject type that can be visually shown & moved. It can be used for moveable characters in your game.

Simple entity class example:
```
class Player(corpengine.Entity):
    def __init__(self, parent: object) -> None:
        super().__init__(parent)
```
### Attributes
* parent: the parent of the object.
* image: the image of the object. Can be set with _engine.game.Assets.getImage(IMAGE_NAME)_
* position: a list with the x and y positions of the object.
* render: decides whether the image of the entity will be rendered or not.
* children: the list of children of the object.
* childrenQueue: list
* collisionGroup: int
* size: list
* rotation: float
* attributes: dict

### Methods
**isColliding(objectName: str, parentService='Workspace') -> bool:** returns if the entity's image is touching the other object.
> NOTE: Currently, entities can not collide other entities inside other entities. (v0.8.0)