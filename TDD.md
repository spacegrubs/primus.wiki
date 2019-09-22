# Technical Design Document
Technical specification outline for this project as it is being developed.

### Universal Coding Conventions

| Entity                               | Convention        |
|--------------------------------------|-------------------|
| Types and namespaces                 | `UpperCamelCase`  |
| Interfaces                           | `IUpperCamelCase` |
| Type parameters                      | `TUpperCamelCase` |
| Methods                              | `UpperCamelCase`  |
| Properties                           | `UpperCamelCase`  |
| Events                               | `UpperCamelCase`  |
| Local Variables                      | `lowerCamelCase`  |
| Local constants                      | `lowerCamelCase`  |
| Parameters                           | `lowerCamelCase`  |
| Fields (not private)                 | `UpperCamleCase`  |
| Instance fields (private)            | `_lowerCamelCase` |
| Static field (private)               | `_lowerCamelCase` |
| Constant fields (not private)        | `UpperCamleCase`  |
| Constant fields (private)            | `UpperCamleCase`  |
| Static readonly fields (not private) | `UpperCamleCase`  |
| Static readonly fields (private)     | `UpperCamleCase`  |
| Enum members                         | `UpperCamleCase`  |
| Local functions                      | `UpperCamleCase`  |
| All other entities                   | `UpperCamleCase`  |

## IDEs
The IDEs we use on this project
- [Visual Studio Code/Community](https://visualstudio.microsoft.com/downloads/) - FREE
- [Jetbrains Rider](https://www.jetbrains.com/dotnet/promo/unity/) - $20/mo

Set up your IDE to launch directly from Unity by going to: 
1. `Edit > Preferences > External Tools > External Script Editor`. 
2. Select `Browse` and choose your IDE's main application launcher from the source where it was installed. 



### Signing comments
By all means, use comments liberally as a form of communicating with your team. Especially if you have a reviewer looking at your code. For the sake of clarity, just sign with your first initial so that we know who is saying things in any given line of code should you choose to do it this way. 

````
//? E: Here are my two cents in your code!
{ some code }

//? S: Well here's another thing that can help!
{ yet more code }

//? M: The solution I came up with is...
````
Follow the link below the example code block to add a color comments extension to your IDE; _VSCode & Visual Studio only_
- [vscode extension](https://marketplace.visualstudio.com/items?itemName=aaron-bond.better-comments) 
- [VS2017 version](https://marketplace.visualstudio.com/items?itemName=OmarRwemi.BetterComments)

## Inheriting and polymorphism specifics 
### How to Make an Interactable object
When building an interactable script the following must be included to ensure happy and successful compiling.
1. Include member variable `Player interactor;`
2. Override the Interact method and pass in the aforementioned member variable as the parameter
`public override void Interact(Player interactor)  { ... } `


| Accessor             | Methods                       | What it does |
|----------------------|-------------------------------|--------------|
| public void          | `Highlight()`                 |              |
| public void          | `Unhighlight()`               |              |
| public abstract void | `Interact (Player interactor)`| *required    |
|                      |                |              |



## Other topics that need coverage
- [ ] TDD best practices and formatting
- [ ] Player.cs breakdown
- [ ] Photon 2 network objects 

# Additional Resources:
- [Markdown table generator](https://www.tablesgenerator.com/markdown_tables) I used to make the table above.
- [VSCode Theme for Unity C#](https://marketplace.visualstudio.com/items?itemName=eppz.eppz-code&ssr=false#review-details)