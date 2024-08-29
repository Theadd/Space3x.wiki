Follow these steps to quickly adapt any "UI Toolkit"-based PropertyDrawer to also work on non-serialized properties.

1. Replace all occurrences of `SerializedProperty` for `PropertyAdapter`.
2. Implement the `ICreatePropertyNodeGUI` interface.
3. Add the following lines.
  ```csharp
public override VisualElement CreatePropertyGUI(SerializedProperty property) => CreatePropertyGUI(property);
VisualElement ICreatePropertyNodeGUI.CreatePropertyNodeGUI(IPropertyNode property) => CreatePropertyGUI(PropertyAdapter.Create(property));
  ```
4. As your code editor suggests, add the following `using` directives at the top.
  ```csharp
using Space3x.Properties.Types;
using Space3x.Properties.Types.Editor;
  ```

