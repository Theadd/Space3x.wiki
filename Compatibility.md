## Overview

* Backwards compatibility with any existing code in your project is **<u>guaranteed</u>** as it does not impose any structural change to operate.
* It's 100% based on Unity's UIToolkit.
* Existing drawers can be [quickly adapted](/wiki/Compatibility-%E2%80%90-Custom-PropertyDrawers) to also work on non-serialized properties with no effort.

## Compatibility Table

|                                 | **Serialized Properties** | **Non-Serialized Properties** |
|---------------------------------|---------------------------|-------------------------------|
| **IMGUI Custom Drawers**        | Yes                       | No                            |
| **UIToolkit Custom Drawers**    | Yes                       | Adaptable                     |
| **Unity's Built-in Attributes** | Yes                       | Yes                           |
| **NaughtyAttributes***          | No                        | No                            |
| **EditorAttributes**            | Yes                       | Adaptable                     |
| **Space3x.Attributes.Types**    | Yes                       | Yes                           |

> _**NaughtyAttributes** <u>forces IMGUI</u> on the Inspector so no UIToolkit can be used when it is added to the project._

