# Table of Contents
> - [Code](#code)
> - [Files](#files)
> - [Organization](#organization)
> - [Wiki](#wiki)
> - [Workflow](#workflow)
> - [Unity](#unity)

# Always KISS (Keep It Simple Stupid)

## Code
> If you are unsure look up the [official styleguide from Microsoft](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/identifier-names)

> ### Namespaces
>> Use PascalCase with reverse domain notation for logical grouping.
>> ```csharp
>> namespace CompanyName.ProjectName.FeatureName
>> ```

> ### Functions
>> Use PascalCase for method names and camelCase for parameters; prefer descriptive names over brevity.
>> ```csharp
>> public void CalculatePlayerScore(int kills, float timeBonus)
>> ```

> ### Variables
>> Use camelCase for local variables and parameters, _camelCase for private fields, PascalCase for constants.
>> ```csharp
>> private int _healthPoints; const int MaxPlayers = 4; int currentLevel = 1;
>> ```

> ### Classes
>> Use PascalCase for class names, prefix interfaces with I, suffix attributes with Attribute.
>> ```csharp
>> public class PlayerController : IMovable
>> ```

> ### Code Smells
>> **Magic Numbers** - Use named constants instead of hardcoded numeric values.
>> ```csharp
>> // Bad: if (health < 100)
>> // Good: const int MaxHealth = 100; if (health < MaxHealth)
>> ```
>
>> **Implicit Typing Overuse** - Never use var.
>> ```csharp
>> // Bad: var data = GetData();
>> // Good: PlayerData data = GetData();
>> ```
>
>> **Hardcoded Object Names** - Avoid using string literals for GameObject names; use references or ScriptableObjects.
>> ```csharp
>> // Bad: GameObject.Find("Player")
>> // Good: [SerializeField] private GameObject player;
>> ```
>
>> **Unity Tag Strings** - Avoid Tags. If they are necessary, use enums for type-safe tag references instead of magic strings.
>> ```csharp
>> // Bad: if (collision.gameObject.tag == "Enemy")
>> // Good: public enum GameTag { Player, Enemy, Ground } if (collision.CompareTag(GameTag.Enemy.ToString()))
>> ```
>
>> **Hardcoded Layer Names** - Use serialized LayerMask fields set in inspector instead of magic numbers or strings.
>> ```csharp
>> // Bad: gameObject.layer = 8;
>> // Good: [SerializeField] private LayerMask groundLayer; // Drag and drop layer in inspector
>> ```
>
>> **Hardcoded File Paths** - Use Path.Combine and configuration files instead of hardcoded paths.
>> ```csharp
>> // Bad: "C:/Users/MyName/GameData/save.dat"
>> // Good: Path.Combine(Application.persistentDataPath, "save.dat")
>> ```
>
>> **String-Based Type Checking** - Use enums or polymorphism instead of string comparisons for types/states.
>> ```csharp
>> // Bad: if (enemyType == "zombie")
>> // Good: if (enemyType == EnemyType.Zombie)
>> ```
>
>> **Commented-Out Code** - Delete unused code instead of commenting it out; use version control.
>> ```csharp
>> // Bad: // oldMethod(); // TODO: remove this
>> // Good: Just delete it
>> ```
>
>> **Unresolved TODO Comments** - Fix or remove TODO comments instead of letting them accumulate.
>> ```csharp
>> // Bad: // TODO: fix this hack from 6 months ago
>> // Good: Fix it now or get someone else to fix it.
>> ```
>
>> **Public Fields Everywhere** - Use [SerializeField] private fields instead of public for encapsulation.
>> ```csharp
>> // Bad: public float speed;
>> // Good: [SerializeField] private float _speed;
>> ```
>
>> **Mixed Naming Conventions** - Stick to one naming convention consistently throughout the file.
>> ```csharp
>> // Bad: int player_Health; int PlayerMana; int playerdamage;
>> // Good: int _playerHealth; int _playerMana; int _playerDamage;
>> ```

## Files
> Folders are also files

> ### File Names
> Use PascalCase
>> ```
>> MyFavouriteFiles
>> MyFavouriteModel.fbx
>> ```

> ### File Clustering
> Similar files should always be clustered together, except
> when the context benefits from clustering all the files of
> the context together
>
> A Folder must never contain multiple entirely different types of files

## Organization
> ### Shinpei Takeda
>> He is the primary stakeholder of the project.
>>
>> His ideas steer the general direction of the content.
>> Any changes that would change the narrative of the content need to be
>> discussed with him.
>>
>> Depending on other members active during the project there may be
>> secondary stakeholders that also need to be included in the discussions.

> ### Secondary Stakeholders
>> The following people are secondary stakeholders: Prof. Dr. Jens Herder,
>> Dr. Naoko Tamura-Förster, Prof. Dr. Kathrin Maurer, Nana Tazuke-Steiniger

> ### Prof Dr. Jens Herder
>> He is the Product Owner of the Project
>>
>> Prof. Dr. Herder creates the requirements backlog for the students
>> and distributes the tasks.
>>
>> Furthermore does he serve as the main communication link to the
>> other stakeholders.
>>
>> Moreover he also serves as advisor for the other stakeholders and 
>> students regarding technologies and possible solutions.
>>
>> If he deems it necessary he can intervene anywhere in the project to
>> ensure the project quality

> ### Scrum Master / Project Lead
>> Depending on the student members count for the project period, one
>> or two students will serve as main communication link between
>> Students and Stakeholders.
>>
>> If problems arise the other student will be able to consult them first.
>>
>> During the semester they are responsible for code reviews before merges
>> into the repository.
>>
>> At the end of the project period they coordinate the other students
>> to ensure the code and documentation quality.

> ### Scrum Members / Students
>> The ones implementing the requirements

## Wiki
> Use jump-links within the wiki if it references information within it,
> to make the navigation easier.

> Use headings to create contexts

> Use indentation to make reading within contexts easier

> Don't just dump everything into it without proper structure

> Upload images of architecture diagrams where it helps making
> the comprehension easier

> If possible compress images before uploading to below 1mB

> If a specific decision was relevant for the architecture, mention
> it for better backtracking of the design decisions

## Workflow Habits
> Test and clean up (refactor) before merging

> Communicate problems and potential problems early

> Save resources that you used and link them in the documentation
> with hyperlinks or references instead of not mentioning them or
> just dumping everything at the end in a link list

> If you notice something bad in the code, fix it or at least
> make a task for the future

> Ask for help if necessary

> Separate concerns and keep it simple, don't over complicate things.

> Keep everything as human readable as possible

## Unity
> Structure the Project in the hierarchy window and cluster using
> parent objects and visual separators to make reading, reorganizing
> and understanding the project as easy as possible 
>
> Use good names for objects in the hierarchy
>
> If it is easy to implement don't use 3rd party libraries or plugins
>
> Stay cross platform compatible regarding HMDs and keep the
> repository Linux compatible
>
> Prioritize human readability
>
> Optimize if necessary