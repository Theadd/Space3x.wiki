- **Serialized Properties**
  EditorAttributes is compatible out-of-the-box on serialized properties (public or non public annotated with SerializeField or SerializeReference).
- **Non-Serialized Properties**
  A few changes are required <sup>**(OPTIONAL)**</sup>, otherwise, EditorAttributes annotations on non-serialized properties will just be ignored, no errors thrown.
  > Remember that any existing usage of EditorAttributes features in your project will work the same as before since it requires all annotated properties to be serializable (if you apply the following changes it'll also work on non-serializable properties).

