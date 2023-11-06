```C#
interface EventReceiver {
  void receive(Event ev);
}
interface EventSender {
  void send(Event ev);
}
public class MvcEventReceiver : EventReceiver {
  public MvcEventReceiver(MvcComponent mvcComponent) { ... }
  public void Receive(Event ev) { _mvcComponent.receive(ev); }
}
public class MvcEventSender : EventSender {
  ...
  public MvcEventReceiver(MvcComponent mvcComponent) { ... }
  public AddSubscriber(MvcEventReceiver subscriber) { ... }
  public void Send(Event ev) {
    foreach (MvcEventReceiver subscriber in _subscribers) {
      subscriber.receive(ev);
    }
  }
}
public class Model: MvcComponent {
  ...
  public Model() {
    ...
    EventSender = MvcEventSender(this);
  }
  void SendEvent(Event ev) {
    EventSender.send(ev);
  }
  ...
}

public class HearthstoneMVCFramework {
  ...
  public HearthstoneMVCFramework() {
    _model = HearthstoneGameModel();
    _view = HearthstoneGameView(model);
    _controller = HearthstoneGameController(model, view);

    _modelEventReceiver = MvcEventReceiver(model);
    _modelEventSender = model.EventSender;

    _controllerEventReceiver = MvcEventReceiver(controller);
    _controllerEventSender = controller.EventSender;

    _controllerEventSender.addSubscriber(modelEventReceiver);
    _modelEventSender.addSubscriber(controllerEventReceiver);
  }
}
```

pros

- earlier implementations had Model itself as an "event participant"
  - this decouples the event inheritance/logic from the MVC components
- 