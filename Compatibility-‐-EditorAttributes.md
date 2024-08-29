### **Serialized Properties**  
  [EditorAttributes](https://github.com/v0lt13/EditorAttributes) is **_compatible out-of-the-box_** on <u>serialized properties</u> (public or non public annotated with SerializeField or SerializeReference).

### **Non-Serialized Properties**  
  A few changes are needed <sup><sub>**(OPTIONAL)**</sub></sup>, otherwise, EditorAttributes annotations on non-serialized properties will just be ignored, no errors thrown.
  > Remember that any existing usage of EditorAttributes features in your project will work the same as before since it requires all annotated properties to be serializable (if you apply the following changes it'll also work on non-serializable properties).

#### Compatibility Instructions: Non-Serialized Properties

1. Select `Assets\EditorAttributes\Editor\Scripts\EditorAttributes.Editor` and add the following **Assembly Definition References** in the **Inspector** tab:
  - `Space3x.Properties.Types`
  - `Space3x.Properties.Types.Editor`
  
  ![image](https://github.com/user-attachments/assets/35ef6def-0fa0-4c23-94ac-38673ce08c3a)
  
  > Click <kbd>Apply</kbd> for Unity to recompile scripts before following on to the next step.

2. In your code editor, do a "Find and Replace in files.." on the `Assets\EditorAttributes\Editor` directory, replacing all occurrences of `SerializedProperty` for `VirtualPropertyNode`.


