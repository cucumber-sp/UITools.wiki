UI Tools has some custom UI elements to save you some time making them yourself.

**__Minimizable Windows:__**
Setting these up is identical to a normal mod GUI window, but instead of `Builder.CreateWindow(...);` you'll be calling `UIToolsBuilder.CreateClosableWindow(...);`. The difference is they come with a minimize button, to let people compact your window away when they don't need it. These are fully compatible with [registering position saving](https://github.com/cucumber-sp/UITools/wiki/General-Functionality#register-permanent-window-position-saving).

**__Number Inputs:__**
Number inputs force any value entered into them to be a float, and they come with arrow buttons on either side to change the value by an amount you specify.
```csharp
UIToolsBuilder.CreateNumberInput(parent, width, height, yourFloat, buttonSteps);
```