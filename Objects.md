## **Entity**
**Description:** Entity is a gameObject type that can be visually shown & moved. It can be used for moveable characters in your game.

Simple entity class example:

```
class Player(corpengine.Entity):
    def __init__(self, parent: object) -> None:
        super().__init__(parent)
```

Attributes:
* parent: object
* name: str
* image: pygame.Surface
* position: list
* render: bool
* children: list
* childrenQueue: list
* collisionGroup: int
* size: list
* rotation: float
* attributes: dict