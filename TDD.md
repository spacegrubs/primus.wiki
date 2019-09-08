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



## Other topics that need coverage
- [ ] TDD best practices and formatting
- [ ] Player.cs breakdown

# Additional Resources:
- [Markdown table generator](https://www.tablesgenerator.com/markdown_tables) I used to make the table above.
- [VSCode Theme for Unity C#](https://marketplace.visualstudio.com/items?itemName=eppz.eppz-code&ssr=false#review-details)