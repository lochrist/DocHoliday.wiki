# Extending Unity Editor CheatSheet

Based on Damian Campeanu [Ligthning Talk](https://docs.google.com/presentation/d/1UUuwZSSX2TrqpajPKCkL0Z_Tpeyd0avSviHMeTtGRWw/edit?usp=drivesdk)

## Serialization

- [`ScriptableObject`](https://docs.unity3d.com/ScriptReference/ScriptableObject.html)
    ```CSharp
    class MyObject : ScriptableObject{

    }
    ```
- [`ScriptableObject.CreateInstance<MyObject>()`](https://docs.unity3d.com/ScriptReference/ScriptableObject.CreateInstance.html) and [`.DestroyImmediate()`](https://docs.unity3d.com/ScriptReference/Object.DestroyImmediate.html)
- Mark fields [[`SerializeField`](https://docs.unity3d.com/ScriptReference/SerializeField.html)], mark classes [[`Serializable`](https://docs.unity3d.com/ScriptReference/Serializable.html)]
- [`ISerializationCallbackReceiver`](https://docs.unity3d.com/ScriptReference/ISerializationCallbackReceiver.html) hook into serialization system
- [`HideFlags`](https://docs.unity3d.com/ScriptReference/HideFlags.html).DontUnloadUnusedAsset and .DontSaveInEditor
- Change Detection and Reflection
    - [`SerializedObject`](https://docs.unity3d.com/ScriptReference/ScriptableObject.html) and [`SerializedProperty`](https://docs.unity3d.com/ScriptReference/SerializedProperty.html)
- [Undo/Redo](https://docs.unity3d.com/ScriptReference/Undo.html)
    - [`Undo.RegisterCompleteObjectUndo`](https://docs.unity3d.com/ScriptReference/Undo.RegisterCompleteObjectUndo.html)(obj) to record state prior to change
    - [`Undo.ClearUndo`](https://docs.unity3d.com/ScriptReference/Undo.ClearUndo.html)(obj) to clear all saved states
    - [`Undo.undoRedoPerformed`](https://docs.unity3d.com/ScriptReference/Undo-undoRedoPerformed.html) to detect undo/redo
- At Runtime
    - [`JsonUtility.ToJson`](https://docs.unity3d.com/ScriptReference/JsonUtility.ToJson.html)(obj) and [`JsonUtility.FromJsonOverwrite`](https://docs.unity3d.com/ScriptReference/JsonUtility.FromJson.html)(json, obj)

## Custom UI

- **Make sure C# filename and class names are the same**
- Custom Editor Window
    - Inherit from [`EditorWindow`](https://docs.unity3d.com/ScriptReference/EditorWindow.html)
    - Add to main menu via [[`MenuItem`](https://docs.unity3d.com/ScriptReference/MenuItem.html)("Windows/MyWin")]`static void Func()`
    - Different window types with: [`Show()`](https://docs.unity3d.com/ScriptReference/EditorWindow.Show.html), [`ShowPopup()`](https://docs.unity3d.com/ScriptReference/EditorWindow.ShowPopup.html), [`ShowUtility()`](https://docs.unity3d.com/ScriptReference/EditorWindow.ShowUtility.html), [`ShowAsDropDown()`](https://docs.unity3d.com/ScriptReference/EditorWindow.ShowAsDropDown.html)
    - Implement [`OnEnable()`](https://docs.unity3d.com/ScriptReference/ScriptableObject.OnEnable.html) and add UI elements to rootVisualElement
    - [`OnDisable()`](https://docs.unity3d.com/ScriptReference/ScriptableObject.OnDisable.html)
- Custom Inspector
    - Inherit from Editor w/ [[`CustomEditor`](https://docs.unity3d.com/ScriptReference/CustomEditor-ctor.html)(typeof(MyScriptableObject))] (see [Editor](https://docs.unity3d.com/ScriptReference/Editor.html) for more details)
    - Override [`CreateInspectorGUI()`](https://docs.unity3d.com/ScriptReference/Editor.CreateInspectorGUI.html) to create custom UI
    - Bind to [`Editor.serializedObject`](https://docs.unity3d.com/ScriptReference/Editor-serializedObject.html)
    - Implement [`Editor.OnSceneGUI()`](https://docs.unity3d.com/ScriptReference/Editor.OnSceneGUI.html) to add gizmos to the scene
- Custom Property Drawer (for specific type)
    - Inherit from [`PropertyDrawer`](https://docs.unity3d.com/ScriptReference/PropertyDrawer.html) -> [[`CustomPropertyDrawer(typeof(MyType))`](https://docs.unity3d.com/ScriptReference/CustomPropertyDrawer-ctor.html)]
    - Override [`CreatePropertyGUI`](https://docs.unity3d.com/ScriptReference/PropertyDrawer.CreatePropertyGUI.html)(prop)]

## Assets

- Create/Save/Load Assets (ScriptableObjects)
```CSharp
[CreateAssetMenu(menuName = "Category/MyAsset")]
class MyAsset : ScriptableObject {}
```
- AssetDatabase.[`CreateAsset`](https://docs.unity3d.com/ScriptReference/AssetDatabase.CreateAsset.html)(obj, path) and .[`SaveAssets()`](https://docs.unity3d.com/ScriptReference/AssetDatabase.SaveAssets.html)
- [`AssetDatabase.LoadAssetFromPath<MyAsset>("Assets/Folder/file.ext")`](https://docs.unity3d.com/ScriptReference/AssetDatabase.LoadAssetFromPath.html)
- Detect Asset Changes
    - Inherit from [`AssetModificationProcessor`](https://docs.unity3d.com/ScriptReference/AssetModificationProcessor.html)
    - Implement [`OnWillCreateAsset()`](https://docs.unity3d.com/ScriptReference/AssetModificationProcessor.OnWillCreateAsset.html), [`OnWillSaveAssets()`](https://docs.unity3d.com/ScriptReference/AssetModificationProcessor.OnWillSaveAssets.html), ... 
- Custom Asset Importing
    - Inherit from [`ScriptedImporter`](https://docs.unity3d.com/ScriptReference/Experimental.AssetImporters.ScriptedImporter.html) w/ [`[ScriptedImporter(version, "ext")]`](https://docs.unity3d.com/ScriptReference/Experimental.AssetImporters.ScriptedImporterAttribute.html)
    - Override [`OnImportAsset()`](https://docs.unity3d.com/ScriptReference/Experimental.AssetImporters.ScriptedImporter.OnImportAsset.html)
- [Open Custom Asset](https://docs.unity3d.com/ScriptReference/Callbacks.OnOpenAssetAttribute.html) with Custom Tool
```CSharp
[OnOpenAsset(0)] static bool OnOpenAsset(int instanceID, int line)
```


## Editor Integrations & GameObject Operations

- Shortcut Manager Integration
    - [`[Shortcut]`](https://docs.unity3d.com/ScriptReference/ShortcutManagement.ShortcutAttribute-ctor.html)("Category/Function") attribute on any static method
- Settings Window
    - Inherit from [`SettingsProvider`](https://docs.unity3d.com/ScriptReference/SettingsProvider.html), implement [`OnActivate()`](https://docs.unity3d.com/ScriptReference/SettingsProvider.OnActivate.html)/[`OnDeactivate()`](https://docs.unity3d.com/ScriptReference/SettingsProvider.OnDeactivate.html)
    - [`[SettingsProvider]`](https://docs.unity3d.com/ScriptReference/SettingsProviderAttribute.html) attribute on static method, return your [`SettingsProvider`](https://docs.unity3d.com/ScriptReference/SettingsProvider.html)
- Editor Tools
    - Inherit from [`EditorTool`](https://docs.unity3d.com/ScriptReference/EditorTools.EditorTool.html) w/ [[EditorTool](https://docs.unity3d.com/ScriptReference/EditorTools.EditorToolAttribute.html)("name")] attribute
    - Override [`EditorTool.OnToolGUI`](https://docs.unity3d.com/ScriptReference/EditorTools.EditorTool.OnToolGUI.html)(EditorWindow wnd)
- GameObject Operations in the Editor
    - [`ObjectFactory`](https://docs.unity3d.com/ScriptReference/ObjectFactory.html).[`CreateGameObject`](https://docs.unity3d.com/ScriptReference/ObjectFactory.CreateGameObject.html)() to create with undo support and defaults
    - [`ObjectFactory.AddComponent`](https://docs.unity3d.com/ScriptReference/ObjectFactory.AddComponent.html)() to add component
    - [`gameObject.transform.SetParent`](https://docs.unity3d.com/ScriptReference/Transform.SetParent.html)(myParent) to re-parent
    - [`GameObject.DestroyImmediate`](https://docs.unity3d.com/ScriptReference/Object.DestroyImmediate.html)() to destroy

## Editor Hooks

- Standard Unity Window Access
    - EditorWindow.[`GetWindow<SceneView>()`](https://docs.unity3d.com/ScriptReference/EditorWindow.GetWindow.html)
    - `ProjectWindowUtil.GetContainingFolder(path)`
- Cameras
    - [`Camera.allCameras`](https://docs.unity3d.com/ScriptReference/Camera-allCameras.html)
- Utilities
    - [`EditorUtility.DisplayProgressBar`](https://docs.unity3d.com/ScriptReference/EditorUtility.DisplayProgressBar.html)(), [`.InstanceIDToObject`](https://docs.unity3d.com/ScriptReference/EditorUtility.InstanceIDToObject.html)()
- [`EditorApplication`](https://docs.unity3d.com/ScriptReference/EditorApplication.html)
    - [`EditorApplication.isPlayingOrWillChangePlaymode`](https://docs.unity3d.com/ScriptReference/EditorApplication-isPlayingOrWillChangePlaymode.html)
    - [`EditorApplication.playModeStateChanged`](https://docs.unity3d.com/ScriptReference/EditorApplication-playModeStateChanged.html)
    - [`EditorApplication.applicationPath`](https://docs.unity3d.com/ScriptReference/EditorApplication-applicationPath.html)
    - [`EditorApplication.projectChanged`]((https://docs.unity3d.com/ScriptReference/EditorApplication-projectChanged.html))
    - [`EditorApplication.update`](https://docs.unity3d.com/ScriptReference/EditorApplication-update.html)

- Domain Reload
    - [`AssemblyReloadEvents.beforeAssemblyReload`](https://docs.unity3d.com/ScriptReference/AssemblyReloadEvents-beforeAssemblyReload.html)