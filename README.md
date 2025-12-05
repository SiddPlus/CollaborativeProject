# CollaborativeProject

## Architectural Transformation: Converting the Project to a C++ Foundation

The transition of our project from a pure **Blueprint-only prototype** to a **C++ foundation** was the single most pivotal architectural decision I executed. It was not merely a matter of preference; it was a non-negotiable step required to achieve the stability, performance, and low-level engine hooks necessary for a robust, scalable networked game, particularly one integrating with platform services like Steam. This transition fundamentally enabled us to move beyond a simple concept and build a fully realized, network-enabled experience.

### The Imperative for C++ Performance and Stability

Unreal Engine’s **Blueprint Visual Scripting System** is an incredible tool for rapid iteration and designer-driven logic. However, its reliance on an underlying **Virtual Machine (VM) interpreter**(Interpreters and virtual machines, s.d.) introduces inherent execution overhead. Every node execution in Blueprint requires the engine's reflection system to look up, validate, and execute the underlying C++ function—a process known as **thunking**. This indirection adds a measurable overhead to every operation. In a multiplayer environment, where logic must be processed simultaneously across a server and multiple clients at high frequency (often $60+$ times per second), this cumulative delay results in noticeable **network jitter**, **latency spikes**, and diminished performance. 

My decision to convert the project was based on migrating performance-critical and authoritative network logic into native, **compiled C++ code**. This is where the execution model fundamentally differs. C++ code, once compiled, relies on **v-tables**(25.6 — The virtual table – Learn C++, s.d.) and **direct function calls**, resulting in execution efficiency that is orders of magnitude faster than interpreted Blueprint operations. This included core systems such as custom movement components, complex state machines, and the definitive **Game State** and **Player State** classes. By executing this logic natively, I ensured maximum efficiency, minimizing processing time, which in turn frees up crucial network bandwidth and CPU cycles for other tasks. This stability is paramount in a networked environment, where predictable performance directly correlates with a better user experience. This requirement aligns with the necessity, even when using the Advanced Sessions plugin(Advanced Sessions Binaries – VR Expansion Plugin, s.d.), that the base project must be a **C++ project** for the plugin to function correctly.

Specifically, for **high-frequency logic**, such as calculations within the `Tick` function, raycasting for complex interaction detection, or custom movement code (overriding the `UCharacterMovementComponent`), C++ provides a non-negotiable advantage. Moving this logic to C++ reduces the computational burden on the server, ensuring that the **network thread** is not starved for cycles, thereby minimizing server-side latency and preserving the integrity of the network synchronization loop.

### The Detailed Conversion Process

The shift was accomplished through a structured, multi-step process, fundamentally establishing the project's new architecture:

* **Creating the Initial C++ Class and UBT Integration:** I initiated the conversion by navigating to the Unreal Editor’s menu and selecting **File $\rightarrow$ New C++ Class...**. I chose a foundational base class—often a simple **None** class for utility, or the **Actor** class—and named it logically, such as `BaseProjectUtilities`. This action is what formally declares the project as a C++ project to the **Unreal Build Tool (UBT)**(Unreal Build Tool in Unreal Engine | Unreal Engine 5.7 Documentation | Epic Developer Community, s.d.). Upon execution, the UBT not only generates the crucial **Visual Studio Solution (.sln) file** but also creates the necessary **Module Definition File** (e.g., `*.Build.cs`). This file is essential, as it dictates the required public and private dependencies (e.g., `Core`, `CoreUObject`, `Engine`, and crucially, `OnlineSubsystemSteam`) and compiler settings, establishing the foundational structure for native compilation and linking. This dependency management ensures that when the engine is compiled, our project is correctly linked against the required engine and platform libraries.
* **Establishing Network Authority Hooks:** With the C++ module active, I was able to begin overriding core Blueprint classes with C++ versions. This was critical for establishing the **network ownership hierarchy**. I ensured that foundational classes like `AGameStateBase`, `APlayerState`, and `AGameModeBase` were defined in C++.
    * The **`AGameModeBase`** serves as the **authoritative server-side manager** of the game rules and player connection lifecycle.
    * The **`AGameStateBase`** manages the **authoritative state** (Server‐authoritative networking - Development-Illustrated/the-game GitHub Wiki, s.d.) of the *entire session* (e.g., game score, match time, player count), which must be reliable and synchronized across all clients. Defining this in C++ ensures the fastest possible replication handling.
    * The **`APlayerState`** manages the **authoritative state** of an *individual player* (e.g., health, name, score). Since these objects are automatically replicated and owned by the server, implementing them in C++ provides a non-negotiable performance boost and a stable backbone for all subsequent networking implementation. Any critical logic tied to these classes, such as network initialization or critical state transitions, gains immediate performance benefits from native execution.

## Multiplayer and Steam Integration: Interfacing with the Online Subsystem

With the architectural foundation set, my next major task was integrating the project with the **Steam platform** to enable robust session management, matchmaking, and connectivity.

### Strategic Use of the Advanced Sessions Plugin

Directly implementing the networking stack using Unreal Engine's native **Online Subsystem (OSS)**(Online Subsystem in Unreal Engine | Unreal Engine 5.7 Documentation | Epic Developer Community, s.d.) can be exceptionally verbose and challenging, involving complex interactions with low-level platform interfaces. The native approach requires direct C++ calls to the `IOnlineSubsystem::Get()` method and manual handling of all associated delegates and data structures (such as `FOnlineSessionSettings` and `FOnlineSessionSearch`). To streamline development, I made the strategic decision to integrate the **Advanced Sessions plugin** (including both the `Advanced Sessions` and `Advanced Steam Sessions` binaries). This plugin serves as a proven and reliable **abstraction layer**, simplifying the massive boilerplate required to interface with Steam’s API, specifically for core session operations. 

Initial setup also required configuring the `DefaultEngine.ini` file to specify the **Online Subsystem Steam** and setting the default development App ID to **480 (Space War)** for testing. This configuration maps Unreal's high-level session calls to Steam's underlying API, primarily interfacing with the **ISteamMatchmaking** interface for session advertisement and discovery, and the **ISteamNetworking** interface for the actual connection routing and NAT traversal.

### Implementation of Session Management Logic via the Game Instance

I chose to centralize all high-level session management logic within a dedicated **Advanced Friends Game Instance** class. The **Game Instance** is critical for networking because it is the *only* object that persists across level loads and connections, making it the perfect authoritative container for holding the session state and managing the connection flow. I then ensured the **Project Settings** were configured to use this custom Game Instance.

The client-facing workflow was delegated from a **Main Menu Widget** containing the **"Create Session"** and **"Join Session"** buttons.

#### 1. Hosting Logic (`CreateSession` and Network Authority)

When the player interacts with the host button, the logic is strictly delegated:

* **Widget Delegation:** The button’s `OnClicked` event first executes a **Cast to** the **Advanced Friends Game Instance** and then calls a custom event (e.g., `CreateSession`) defined within it. This clean separation of concerns ensures the UI layer only knows *how* to initiate an action, not *how* to execute complex network state changes.
* **Session Creation:** Inside the Game Instance, the custom event calls the **`Create Advanced Session`** node. This node encapsulates complex configuration logic, allowing us to set critical parameters essential for Steam integration:
    * **Public/Private Status:** Determines if the session is advertised on the global Steam Master Server List or is only joinable via invite/direct presence string.
    * **Presence String:** Allows the session to update the player's Steam status, providing rich presence data for friends.
    * **Maximum Players:** Sets the limit for the session size.
    * **Custom Settings:** These allow us to embed key-value metadata (e.g., game version number, game mode selection, map name) that clients can filter on during the discovery phase.
* **Asynchronous Handling and Network Authority:** Critically, the `Create Advanced Session` node is **asynchronous**; it initiates the connection with the Steam backend and returns flow control immediately. For robust development, I implemented logic binding to the implied success/failure delegates (the node's execution pins) which indicate the Steam API’s response. Upon successful execution, the Game Instance executes an **Open Level** node where the target map name is appended with the non-negotiable parameter **`?listen`** (e.g., `[MapName]?listen`). This parameter instructs the **UE NetDriver** to initialize itself as the **Listen Server**, opening the required network ports and making the game instance discoverable and joinable by other clients on the network. 

#### 2. Joining Logic (`FindSessions` and `JoinSession`)

Session joining is implemented through two distinct pathways: UI-driven discovery and Steam invite acceptance, leveraging the robust event handling abstracted by the plugin.

* **UI Discovery Flow:**
    * The "Join Session" button delegates the logic via **Casting to the Game Instance**.
    * The Game Instance executes the **`Find Advanced Sessions`** node. This node handles the complexity of querying the Steam Matchmaking service using filtered criteria (based on the custom settings mentioned above).
    * The node returns an array of session results. The logic then iterates or filters this array, typically handling the resulting session array by selecting a result and passing its data structure to the **`Join Session`** node.
* **Steam Invite Flow (Delegate-Driven):**
    * The most seamless method is external joining. For this, I implemented a hook into the **`On Session Invite Accepted`** event, which is reliably provided by the plugin.
    * When a player accepts a Steam friend invite (which bypasses the traditional in-game menu), this event fires automatically on the client’s Game Instance. The event provides the session data structure directly, and the logic simply calls the **`Join Session`** node, automatically handling NAT traversal and transitioning the client to the host's level. This delegate-based approach is crucial for providing a robust, non-blocking invitation system essential for a professional online experience.

## Optimizing Version Control: Implementing Git LFS

Beyond core gameplay, I addressed a critical infrastructural challenge common to all large, collaborative Unreal Engine projects: the management of massive binary asset files within source control. Standard **Git** rapidly bloats the repository when tracking large files (like textures and meshes), significantly increasing clone and pull times for every team member.

My solution was to implement a rigorous **Git Large File Storage (LFS)** strategy, which I guided the team to adopt for our GitHub repository. 

### 1. Strategy: Asset Segregation and Git Internals

The core of the strategy was enforcing a separation between file types based on size and change frequency. This addresses a fundamental inefficiency in **Standard Git’s object model**. Git is optimized for tracking text-based source code, where changes between versions are small **deltas**. However, when tracking a large binary file (e.g., a $50$MB texture), Git stores the *entire* $50$MB file as a distinct object in its database for *every* commit where it changes, rapidly ballooning the repository size.

* **Dynamic Assets:** These were smaller, frequently changed files, such as Blueprints, Levels, C++ code, and Animation files. These were left to **Standard Git Tracking**.
* **Static Assets:** These were large, infrequently changed binary files—**Static Meshes**, high-resolution **Textures**, and large **Audio files**. These were strictly managed by **Git LFS**(Git Large File Storage, s.d.). LFS works by delegating the storage of the large file to a separate server (the LFS server). In the main Git repository, LFS only tracks a small **pointer file** (typically around $400$ bytes) which contains a reference to the large file's location and a cryptographic hash (`oid:sha256`) for integrity verification.

To enforce this, I instructed the team to segregate all static assets into a dedicated folder structure: `FMPGame/FMP/Content/Static/`.

### 2. Implementation via the `.gitattributes` File and Binary Safety

The enforcement mechanism for this strategy was the precise configuration of the **`.gitattributes`** file, which governs how Git should treat specific file paths or extensions.

I began with general consistency, ensuring Git automatically detects text files and applies necessary line-ending conversions (**CRLF to LF**) for code:
`* text=auto`

The definitive LFS tracking line I added was:
`FMPGame/FMP/Content/Static/** filter=lfs diff=lfs merge=lfs -text`

* **Targeted Path:** The path `FMPGame/FMP/Content/Static/**` precisely targets all files and subdirectories within the static asset folder, ensuring comprehensive coverage.
* **LFS Directives:** The `filter=lfs` directive intercepts the commit process, replacing the large file content with the small pointer file. `diff=lfs` and `merge=lfs` instruct Git to use LFS drivers for these operations, preventing time-consuming and often impossible binary comparisons.
* **Binary Safety (`-text`):** The inclusion of the **`-text`** flag was a crucial, non-negotiable safety measure. Unreal Engine assets (`.uasset`, `.umap`) are serialized binary files. Standard Git is often configured to perform line-ending normalization on files it detects as text. Explicitly marking these files with `-text` prevents Git from applying any text-based transformations (specifically, converting LF line endings to CRLF, or vice versa) which would instantly corrupt the internal serialization format of the binary data and render the Unreal project unusable.

By implementing this comprehensive system—from the core C++ architectural shift to the strategic management of source control—I guaranteed the long-term success, technical stability, and collaborative viability of the entire Unreal Engine project. The result was a project that was not only functional but architecturally sound, scalable, and optimized for professional development.

***

Would you like me to elaborate on the specific C++ classes I developed for the core network state management, such as the custom `AGameStateBase` implementation?
## Game

![Collab1](Collab1.gif)

![Collab2](Collab2.gif)