## Overview

* Backwards compatibility with any existing code in your project is **<u>guaranteed</u>** as it does not impose any structural change to operate, such as a global CustomEditor for the MonoBehaviour base type, as seen in many other packages.
* It just uses Unity's built-in UI Toolkit implementation for rendering drawers on `SerializedProperties`, in fact, that's totally handled by Unity.
* Existing property drawers or decorator drawers on `SerializedProperties` <b>will all work out-of-the-box</b>, and with a few little changes they can be [quickly adapted](/wiki/Compatibility-%E2%80%90-Custom-PropertyDrawers) to work on non-serialized properties in the Editor and for the Runtime UI, effortlessly.

## Compatibility Table

|                                 | **Serialized Properties** | **Non-Serialized Properties** | **Runtime UI - PlayMode / PlayerBuilds** |
|---------------------------------|---------------------------|-------------------------------|-------------------------------|
| **IMGUI Custom Drawers**        | Yes                       | No                            | No                            |
| **UIToolkit Custom Drawers**    | Yes                       | Adaptable                     | Adaptable / Partly **         |
| **Unity's Built-in Attributes** | Yes                       | Yes                           | Yes                           |
| **EditorAttributes**            | Yes                       | Adaptable                     | Adaptable / Unverified        |
| **Attributes Everywhere**       | Yes                       | Yes                           | Yes / Partly **               |
| **Attributes Everywhere - Runtime** | -                     | -                             | Yes / Yes                     |

<blockquote><sup><strong>**.</strong> <em>Some specific implementations in <b>Player Builds</b> that rewrite part of the code in the `Attributes Everywhere` package are only available in the 
`Attributes Everywhere - Runtime` package. <b>Without it, it will compile with no problems</b> but the auto-generated UI won't be much responsive.</em></sup></blockquote>

## Incompatibility Table

```diff
+++ There's NO incompatible package if you only use this for runtime UI generation purposes.
```

<h4><blockquote>Incompatible third party packages impose their own implementation over the built-in provided by Unity, making them not only incompatible with this package but also for all other packages not built on top of that implementation.</blockquote></h4>

```csharp
[UnityEditor.CustomEditor(typeof(MonoBehaviour), editorForChildClasses: true)]
internal class AnIMGUIEditor : UnityEditor.Editor
{
    public override void OnInspectorGUI() { }
}
```

A package having a piece of code like the one above, imposes an IMGUI Editor for all default inspectors. UI Toolkit can render any IMGUI code in an IMGUIContainer but not the other way around.

|                                 | **Can be imported together in the same project?** | **Can be used together on the same script?** |
|---------------------------------|---------------------------|-------------------------------|
| **NaughtyAttributes**           | <h3><sup>No</sup></h3>                       | No                            |
| **Odin Inspector**              | <h3>Yes</h3>                       | No                            |

- _**NaughtyAttributes** <u>imposes IMGUI</u> on the Inspector so no UI Toolkit drawers can be used when it is imported to an Unity project._
- _**Odin Inspector** it's also based on IMGUI but doesn't impose it on an editor inspector as long as it has nothing to draw there by itself, otherwise, it hijacks into the UI Toolkit inspector, in a quite surprising way, trying to seamlessly draw what it's supposed to do, which it may actually already be doing just fine on inspectors with uncomplex UI Toolkit drawers._

