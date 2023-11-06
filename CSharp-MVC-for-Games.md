```C#
interface EventReceiver {
  public void ReceiveEvent(Event ev);
}
interface EventSender {
  public void SendEvent(Event ev);
}
public class MvcEventReceiver : EventReceiver {
  public MvcEventReceiver(MvcComponent mvcComponent) { ... }
  public void ReceiveEvent(Event ev) { _mvcComponent.ReceiveEvent(ev); }
}
public class MvcEventSender : EventSender {
  ...
  public MvcEventSender() { ... }
  public AddSubscriber(MvcEventReceiver subscriber) { ... }
  public void SendEvent(Event ev) {
    foreach (MvcEventReceiver subscriber in _subscribers) {
      subscriber.ReceiveEvent(ev);
    }
  }
}
public class Model: MvcComponent {
  ...
  public Model() {
    ...
    EventSender = MvcEventSender();
  }
  public void SendEvent(Event ev) {
    EventSender.SendEvent(ev);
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

notes

- only controller and model exchange events