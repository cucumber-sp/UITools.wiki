# Adding a Config Menu

UI Tools has its own auto-generated Config window that any mod can add options to. 

You're first going to want to create the saving system. First, you'll need to make a static variable in your main class that allows other classes to access your mod's folder location. You'll need to put `using SFS.IO;` at the top of the file.

```csharp
public static FolderPath modFolder;

public override void Early_Load() 
{
    /*
    ModFolder is an existing variable in the base class. It cannot be accessed by other classes by
    default, so we copy it to the var.
    */
    modFolder = new FolderPath(ModFolder);
}
```

Next, you're going to want to make two new classes, one to specify all the variables you want to keep, and one which will handle loading, saving, and emitting events for when settings are saved. 

```csharp
using System;
using SFS.IO;
using SFS.Variables;
using UITools;
using UnityEngine;

namespace foo 
{
    // This makes the class able to be written as a JSON file.
    [Serializable]
    public class Data
    {
        // Bool_Local and Float_Local are classes in SFS.Variables that let you detect onChange events.
        public Bool_Local myBool = new Bool_Local();
        public Float_Local myFloat = new Float_Local();
    }
    
    public class Config : ModSettings<Data>
    {
        static Config main;

        Action saveAction;

        protected override FilePath SettingsFile { get; } = Main.modFolder.ExtendToFile("Config.txt");

        public static void Load()
        {
            main = new Config();
            main.Initialize();
        }

        protected override void RegisterOnVariableChange(Action onChange)
        {
            /*
            This tells it to save when the vars are changed. You need to do this for every 
            var you want to save, so every time a value changes it is immediately saved.

            Technically you can just tie this to some other event like the game closing, but 
            that is bad practice.
            */
            myBool.OnChange += onChange;
            myFloat.OnChange += onChange;
        }
    }
}

```

You may want to save other types of variables as well, to do this you'll need to make your own observable variable classes similar to `Float_Local` and `Bool_Local`. This is extremely easy to do though, and just requires you to create a class and specify what you want to store. The example below shows making an observable Vector2.

```csharp
public class Vector2_Local : Obs<Vector2>
    {
        protected override bool IsEqual(Vector2 a, Vector2 b)
        {
            return a == b;
        }
    }

```

You can now simply call it the same as the stock observable variables.


Now that that's done, we can create your menu for changing the settings. You'll need to create another new class.

```csharp
using System;
using SFS.UI.ModGUI;
using UITools;
using UnityEngine;
using Type = SFS.UI.ModGUI.Type;

namespace foo 
{
    public static class ConfigUI
    {
        static GameObject MyMenu(Transform parent, Vector2Int size) 
        {
            Box box = Builder.CreateBox(parent, size.x, size.y);
            box.CreateLayoutGroup(Type.Vertical, TextAnchor.UpperCenter, 35, new RectOffset(15, 15, 15, 15));
            
            int elementWidth = size.x - 60;

            Builder.CreateLabel(box, elementWidth, 50, 0, 0, "My Menu");

            Builder.CreateToggleWithLabel(box, elementWidth, 32, () => Config.settings.myBool,
                    () => Config.settings.myBool.Value ^= true, 0, 0, "My Bool");

            UIToolsBuilder.CreateNumberInput(box, elementWidth, 32, Config.settings.myFloat, 0.1f);

            return box.gameObject;
        }

        public static void Setup() 
        {
            ConfigurationMenu.Add("My Mod", new (string, Func<Transform, GameObject>)[]
            {
                // ConfigurationMenu.ContentSize is a Vector2Int you can use to get the recommended size of your menu.
                ("My Menu", transform1 => MyMenu(transform1, ConfigurationMenu.ContentSize))
            });
        }
    }
}

```

Now, you're finally going to make the game load your config and set up the UI by calling the methods in your main class.

```csharp
public override void Early_Load()
{
    Config.Load()
}

public override void Load()
{
    ConfigUI.Setup()
}
```

And you're done! You can start using your config settings by calling `Config.settings.yourVar`.

# Register Permanent Window Position Saving
Users will probably want to have your mod's windows placed where they are most convenient to them, and having it persist between opening and closing the game helps with this. Adding it with UI Tools is very easy, there are just a couple things you need to do in your code.

```csharp
class GUI
{
    // It is very important that you format the PositionKey like this. Not doing so may cause conflicts with other mods.
    const string PositionKey = "YourMod.WindowName";
    
    public static void ShowGUI 
    {
        // You MUST disable the default position saving, this example window does it for you.
        window = Builder.CreateWindow(windowHolder.transform, 0, yourWidth, yourHeight, yourX, yourY, true, false,
            0.95f, "My Window Name");
        
        /*
        This will register your window to have its position saved. You have to call it every time you
        generate the window so it will be moved to the saved position.
        */
        window.RegisterPermanentSaving(PositionKey)
    }
}

```

Now your window's position will be saved between opening and closing the game.

# Capture Window Drag-and-Drop Events

You may want to run code whenever someone moves your window around. UI Tools lets you add a method to be run when your window is dragged and dropped. This is again, very simple to do.

```csharp
class GUI
{
    static void MyDragDropFunc() 
    {
        // Your Code Here
    }

    public static void Setup() 
    {
        // Generate your window first. Your window has to already exist to register the events.
        ShowGUI();
        
        // Just pass the method you want to run. It will now run every time someone drops the window to a new location.
        window.RegisterOnDropListener(MyDragDropFunc);
    }
}