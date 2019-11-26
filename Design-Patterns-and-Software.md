# Design Patterns in UID
### MVC (Model-View-Controller)
### Observer Pattern
java: extends Observable

```Java
public class [name] extends Observable {
  public void setValue(int newValue) {
    value = newValue;
    setChanged();
    notifyObservers();
  }

  public void inc() {
    setValue(getValue() + 1); // does not directly increment value.
  }
}
```

## MVP (Model-View-Presenter)
Presenter is a middleman that present model to view, and send request task to model. There is no direct connect between view to model, whenever they communicate, it takes extra steps because they have to communicate with presenter.

- .NET environment
- Google web servers

## PAC (Presentation-Abstraction-Control)
Abstraction is similar to Model in MVC.

 