
### **Manage the value of a control**

> *Some of the following content was extracted from the Unity Documentation <sup>([1](https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-Events-Handling.html))</sup>.*

UI controls use the value property to hold data for their internal state. For example:

- A `Toggle` holds a Boolean value that changes when the `Toggle` is turned on or off.
- An `IntegerField` holds an integer that holds the field’s value.

**To get the value of a control:**

- Get the value from the control directly: `int val = myIntegerField.value;`.
- Listen to a `ChangeEvent` sent by the control and process the change when it happens. You must register your callback to the event like this:
  
  ```csharp
  // RegisterValueChangedCallback is a shortcut for RegisterCallback<ChangeEvent>.
  // It constrains the right type of T for any VisualElement that implements an
  // INotifyValueChange interface.
  myIntegerField.RegisterValueChangedCallback(OnIntegerFieldChange);
  ```

  The signature for the callback function looks like this:

  ```csharp
  void OnIntegerFieldChange(ChangeEvent<int> evt) { /* ... */ }
  ```

**To change the value of a control:**

Directly change the value variable: `myControl.value = myNewValue;`. This triggers a new `ChangeEvent`.
Use `myControl.SetValueWithoutNotify(myNewValue);`. This doesn’t trigger a new `ChangeEvent`.


## **Performance Considerations**

- Avoid registering callbacks to `GeometryChangedEvent` wherever possible. Although it won't throw any errors in "Editor Mode" or "Play Mode" (In Editor), when running a build, it will keep spamming the log file with errors.


