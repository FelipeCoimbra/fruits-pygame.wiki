To add a command or event to the list of events that a `Controller` should listen, you need to add the specific command (from the `Command` class) to the `listening_events` property of the `Controller` of the `GameObject` that should receive the event/command.

To define a custom event, additionally to the creation of your class, you need to send a pygame event defined with the `pygame.USEREVENT` type with a `event_class` attribute set to you class (and any other attribute you need, see the pygame documentation for detail of how to do this), and send with `pygame.event.post` function. The constructor of your class should only receive the pygame event as parameter. A example is shown bellow (from the `BombController.explode` method):

```python
position = (self.entity.position.x, self.entity.position.y)
explode_event = pygame.event.Event(pygame.USEREVENT,
                                   {'position': position,
                                    'event_class': ExplosionEvent,
                                    'bomb': self.entity})
pygame.event.post(explode_event)
```

If you need a keybinding (a command) that is not defined in the `Command` class (in the `fruits.command` module), simply add it to the class following the defined examples, and also add it to the `commands` dictionary, that maps the specific pygame key binding to you command.