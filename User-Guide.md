## Usage Basics

- ### VisualTarget

We refer to `VisualTarget` as the VisualElement where the effects of each annotated property attribute are applied to. That's due to not all attributes
generate a blocking UI element as target for any attribute annotated before them, such as `Visible` or `Enable` attributes, for which any attribute 
preceding those won't take them as their `VisualTarget`. On the other hand, attributes such as `Button` do generate a blocking UI element, therefore, 
a preceding attribute will take it as it's `VisualTarget`.

```csharp
[Enable(false)]             // This will disable the Increment button.
[Visible(false)]            // This will hide the Increment button.
[Button(nameof(Increment))] // A hidden and disabled button.
public int Counter;         // It will show an IntegerField, visible and enabled by default.

public void Increment() => Counter++;
```


- ### Non-Serialized Properties

You can annotate any non-serialized property (that is, a non publicly accessible field or property not annotated with `SerializeField`) with the
`ShowInInspector` attribute to show them in the inspector, also allowing other annotations on them to be applied.

In order to use this feature on any given class, the `AllowExtendedAttributes` attribute **must be** annotated as the top-most attribute on the top-most
field or property declared in that class (has to be a serializable one).

```csharp
using System;
using Space3x.Attributes.Types;

[Serializable]
public class SomeClass
{
    [AllowExtendedAttributes]
    [NoScript]
    public bool IsEnabled;
    
    [ShowInInspector]
    private int Value;
}
```


- ### Condition Parameters

On attributes such as `VisibleOn`, `EnableOn` and others where the name of a method is expected as the value of the `Condition` parameter, the name of
another property can also be used instead.

```csharp
public bool ShowAll;

[VisibleOn(nameof(ShowAll))]
public int Value;

[VisibleOn(nameof(ShowAll))]
[EnableOn(nameof(IsDescriptionEnabled))]
public string Description;

public bool IsDescriptionEnabled() => Value != 0;
```


## Attributes

- ### Basic Attributes

  - [Visible](Space3x.Attributes.Types/VisibleAttribute 'Space3x.Attributes.Types.VisibleAttribute') - Determines the visibility of the next VisualTarget.
  - [VisibleOn](Space3x.Attributes.Types/VisibleOnAttribute 'Space3x.Attributes.Types.VisibleOnAttribute') - Determines the visibility of the next VisualTarget based on a condition.
  - [Enable](Space3x.Attributes.Types/EnableAttribute 'Space3x.Attributes.Types.EnableAttribute') - Determines whether the next VisualTarget is enabled or not.
  - [EnableOn](Space3x.Attributes.Types/EnableOnAttribute 'Space3x.Attributes.Types.EnableOnAttribute') - Determines whether the next VisualTarget is enabled or not based on a condition.
  - [NoScript](Space3x.Attributes.Types/NoScriptAttribute 'Space3x.Attributes.Types.NoScriptAttribute') - Hides the disabled script field in the inspector.
  - [HelpBox](Space3x.Attributes.Types/HelpBoxAttribute 'Space3x.Attributes.Types.HelpBoxAttribute') - Displays a HelpBox above the next VisualTarget in the inspector.


- ### Grouping Attributes

  - 


- ### Customizing Styles

  - [Classes](Space3x.Attributes.Types/ClassesAttribute 'Space3x.Attributes.Types.ClassesAttribute') - Adds or removes the provided USS classes on the next VisualTarget.
  - Other undocumented attributes:
    - `Green`
    - `GreenOn`
    - `Red`
    - `RedOn`
    - `Yellow`
    - `YellowOn`
    

- ### Other Attributes

  - [AllowExtendedAttributes](Space3x.Attributes.Types/AllowExtendedAttributes 'Space3x.Attributes.Types.AllowExtendedAttributes')
  This attribute must be declared as the top-most attribute on the first member in every class containing
  any [[ShowInInspector]](ShowInInspectorAttribute 'Space3x.Attributes.Types.ShowInInspectorAttribute') attribute in order to take them into account,
  otherwise, those non-serialized members with the [[ShowInInspector]](ShowInInspectorAttribute 'Space3x.Attributes.Types.ShowInInspectorAttribute')
  attribute will be ignored. Where that "first member" must be a serialized one.
  - [ButtonAttribute](Space3x.Attributes.Types/ButtonAttribute 'Space3x.Attributes.Types.ButtonAttribute')
  Displays a button over the next VisualTarget in the inspector.
  - [ClassesAttribute](Space3x.Attributes.Types/ClassesAttribute 'Space3x.Attributes.Types.ClassesAttribute')
  Adds or removes the provided USS classes on the next blocking VisualElement (also known as "visual target").

  This attribute generates a non-blocking element so any attributes placed before or above it will
  pass through this when applying their effect to their next visual target.
- [DerivedTypeSearcherAttribute](Space3x.Attributes.Types/DerivedTypeSearcherAttribute 'Space3x.Attributes.Types.DerivedTypeSearcherAttribute')
  Allows to select a type from a list of types deriving from a base type

- [FileDialogAttribute](Space3x.Attributes.Types/FileDialogAttribute 'Space3x.Attributes.Types.FileDialogAttribute')
  Displays a TextField with a customizable file picker dialog on the annotated string property in the inspector.
- [GroupMarkerAttribute](Space3x.Attributes.Types/GroupMarkerAttribute 'Space3x.Attributes.Types.GroupMarkerAttribute')

- [InlineAttribute](Space3x.Attributes.Types/InlineAttribute 'Space3x.Attributes.Types.InlineAttribute')
  Inlines the inspector UI of the annotated property's referenced value as if it was part of this one.
- [LayerAttribute](Space3x.Attributes.Types/LayerAttribute 'Space3x.Attributes.Types.LayerAttribute')
  Displays a LayerField selector for the annotated property in the inspector.
- [ListSourceAttribute](Space3x.Attributes.Types/ListSourceAttribute 'Space3x.Attributes.Types.ListSourceAttribute')
  On `List{string}` properties, this attribute allows the user to select from a list of strings populated
  using reflection over the provided MemberName, while the value on the property itself only holds those selected
  values.

- [ShowInInspectorAttribute](Space3x.Attributes.Types/ShowInInspectorAttribute 'Space3x.Attributes.Types.ShowInInspectorAttribute')
  Allows a non-serialized property or field to be shown in the inspector.
- [TypeSearcherAttribute](Space3x.Attributes.Types/TypeSearcherAttribute 'Space3x.Attributes.Types.TypeSearcherAttribute')
  Allows to select a type from a list of types

