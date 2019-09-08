# Technical Design Document
Technical specification outline for this project as it is being developed.

### Universal Coding Conventions
- `private` member variables with one or multiple words
    - `_underscoreCamelCase` 
    - `_Capital` 
- `[SerializeField]` class for private members that you need to make visible in the inspector
- `public` member variables with one or multiple words
    - `camelCase`  
    - `Capital` 
- `PascalCase()` for all methods

## IDE
To ensure parity across all machines, all of our engineers use either Visual Studio Community or Visual Studio Code. Both are free and available [here](https://visualstudio.microsoft.com/downloads/). Set up your IDE to launch directly from Unity by going to `Edit > Preferences > External Tools > External Script Editor`. Select `Browse` and choose your IDE's main application launcher from the source where it was installed. 

### Signing comments
It is sufficient to comment your code using just `//`. However, if you download the `Better Comments` extension, appending specific types of characters to your comments will allow them to stand out as additional comments to whoever may be looking at your contributions. Follow the link below the example code block to add this extension to your IDE; _VSCode & Visual Studio only_
````
//? E: Here are my two cents in your code!
{ some code }

//? S: Well here's another thing that can help!
{ yet more code }

//? M: The solution I came up with is...
````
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

## The Time Camera
The time camera is currently the main mechanic of the game. It lets the player view the world in its past/present/future state through on the camera screen and also switch dimensions by taking a picture while viewing a dimension.

### How does it work?
The time camera uses 4 cameras and 3 layers to display the 3 dimensions. The main camera is the camera that the player is currently viewing an controlling, it is always viewing the dimension the play is currently in. So its culling mask changes depending on the dimension the player is in. These are the rules to follow to make the time camera work how it should.

- Every object that is in the **past** dimension has its layer set to the **Past** layer. 
- Every object that is in the **present** dimension has its layer set to the **Present** layer. 
- Every object that is in the **future** dimension has its layer set to the **Future** layer.

The three other cameras used by the time camera are always rendering a specific layer:

- The **past** camera only renders the **Past** layer. 
- The **present** camera only renders the **Present** layer. 
- The **future** camera only renders the **Future** layer.

To display the current selected dimension on the camera, the screen uses a simple shader that takes a render texture and displays it. This texture is rendered by the current viewing dimension camera. So when the camera is set to view the past, the target texture of the **past** camera is set to this texture and so the camera screen will display what the past camera is rendering.

### Requisites
- Have the time camera prefab attached to the player main camera
- Have 3 cameras attached to the player main camera with each using one of the three layers: Past, Present and Future as a culling mask
- Have the layer of all objects you want to belong to a certain dimension set to the dimension's layer. Ex: past -> set layer of objects to Past
- Set ```useTimeCamera``` to true on the Player component

## Other topics that need coverage
- [x] How does the Time Camera work?
- [x] Time Camera requisites
- [ ] TDD best practices and formatting
- [ ] Player.cs breakdown

## Resources to help make this a better document:
- [Markdown table generator](https://www.tablesgenerator.com/markdown_tables) I used to make the table above.