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
5. Additionally, if there's any reference to `PropertyField` in the code, rewrite:
  5.1. `new PropertyField(<PROPERTY>)` to `<PROPERTY>.CreatePropertyField()`.
  5.2. Any variable declared as `PropertyField` to `VisualElement`.

***

As a thorough code example illustrating those changes, the "**UI Toolkit**"-based **CustomPropertyDrawer** example on Unity's [PropertyDrawer documentation page](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/PropertyDrawer.html) would end up like this.

<details>
<summary>
[Click to Expand/Collapse]()
</summary>

```csharp

```

</details>
