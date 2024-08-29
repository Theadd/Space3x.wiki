### **Serialized Properties**  
  [EditorAttributes](https://github.com/v0lt13/EditorAttributes) is **_compatible out-of-the-box_** on <u>serialized properties</u> (public or non public annotated with SerializeField or SerializeReference).

### **Non-Serialized Properties**  
  A few changes are required <sup><sub>**(OPTIONAL)**</sub></sup>, otherwise, EditorAttributes annotations on non-serialized properties will just be ignored, no errors thrown.
  > Remember that any existing usage of EditorAttributes features in your project will work the same as before since it requires all annotated properties to be serializable (if you apply the following changes it'll also work on non-serializable properties).

