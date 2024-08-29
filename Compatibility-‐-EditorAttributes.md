### **Serialized Properties**  
  [EditorAttributes](https://github.com/v0lt13/EditorAttributes) is **_compatible out-of-the-box_** on <u>serialized properties</u> (public or non public annotated with SerializeField or SerializeReference).

### **Non-Serialized Properties**  
  A few changes are needed <sup><sub>**(OPTIONAL)**</sub></sup>, otherwise, EditorAttributes annotations on non-serialized properties will just be ignored, no errors thrown.
  > Remember that any existing usage of EditorAttributes features in your project will work the same as before since EditorAttributes annotations only work on serialized properties by default (if you apply the following changes it'll also work on non-serializable properties).

***
<details>
<summary>

#### Compatibility Instructions: Non-Serialized Properties <sup><sub>(CLICK TO EXPAND)</sub></sup>

</summary>

1. Select `Assets\EditorAttributes\Editor\Scripts\EditorAttributes.Editor` and add the following **Assembly Definition References** in the **Inspector** tab:
  - `Space3x.Properties.Types`
  - `Space3x.Properties.Types.Editor`
  
  ![image](https://github.com/user-attachments/assets/35ef6def-0fa0-4c23-94ac-38673ce08c3a)
  
  > Click <kbd>Apply</kbd> for Unity to recompile scripts before following on to the next step.

2. In your code editor, do a "Find and Replace in files.." on the `Assets\EditorAttributes\Editor` directory, replacing all occurrences of `SerializedProperty` for `PropertyAdapter`.
  > After that, all changed files will require an additional **using reference**, `using Space3x.Properties.Types.Editor;`. Which you can manually add to each changed file or, if your code editor supports it, use the `Import missing references in project` action to fix them all at once.

3. Replace back the `PropertyAdapter` occurrence for `SerializedProperty` in `Assets\EditorAttributes\Editor\Scripts\Drawers\VoidDrawer.cs`.

4. Replace the entire contents of the `Assets\EditorAttributes\Editor\Scripts\Drawers\PropertyDrawerBase.cs` file with [this](https://gist.githubusercontent.com/Theadd/3d3e36966e137cc6b29ad04dd39adc12/raw/PropertyDrawerBase.cs).

**_That's all._**
</details>
