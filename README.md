<h1 align="center">GraphSimulator</h1>

<p align="center">
  <a href="https://unity.com/releases/editor/whats-new/2020.3.1f1"><img src="https://img.shields.io/badge/Unity-2020.3.1f1-222222?logo=unity" alt="Unity 2020.3.1f1" /></a>
  <a href="https://learn.microsoft.com/en-us/dotnet/csharp/"><img src="https://img.shields.io/badge/C%23-C%20Sharp-512BD4" alt="C Sharp" /></a>
</p>

An interactive 2D graph visualizer developed for the Discrete Structures AE3 coursework at Northeastern University in December 2022 and released in January 2023. It supports constructing undirected graphs in Unity with C# and includes an experimental A* pathfinding implementation.

**Key Dependencies:** [Unity 2020.3.1f1](https://unity.com/releases/editor/whats-new/2020.3.1f1), [C#](https://learn.microsoft.com/en-us/dotnet/csharp/), [Unity UI](https://docs.unity3d.com/2020.3/Documentation/Manual/UISystem.html)

## Installation

### Requirements

- [Git](https://git-scm.com/)
- [Unity Hub](https://docs.unity.com/en-us/hub/add-editor) and the project's original Unity Editor version, `2020.3.1f1`.

### Clone Repository

```bash
git clone https://github.com/ArcKnight01/GraphSimulator.git
cd GraphSimulator
```

In Unity Hub, add the cloned project directory and open it with the specified Editor version. Unity uses the project package manifest to resolve dependencies.

## Build

Open [SampleScene.unity](Assets/Scenes/SampleScene.unity). The scene is enabled in [EditorBuildSettings.asset](ProjectSettings/EditorBuildSettings.asset). In the Unity Editor, use **File → Build Settings** to select a target platform and build the project.

This is a historical Unity project; compatibility with other Editor versions and exported builds has not been established.

## Usage

Open the sample scene and select **Play** in the Unity Editor.

- Choose **Add Node**, **Add Start Node**, or **Add End Node**, then click in the scene to place a vertex. Ordinary nodes are cyan, the start node is green, and the end node is red.
- Choose **Add Edges** and select vertices to connect them. Edges are undirected; connected nodes maintain each other as neighbours.
- Select **Pathfind** after placing and connecting the start and end vertices to exercise the experimental A* search.

Graph construction is the completed demonstration. A* path visualization was unfinished at the conclusion of the coursework; see [Notes](#notes).

### Original coursework screenshots

![Graph simulator interface before vertex placement](docs/images/graphsimulator-interface.png)

The graph creation interface in Unity.

![Start, end and ordinary nodes placed in the graph](docs/images/graphsimulator-nodes.png)

Green start, red end, and cyan ordinary vertices.

![Undirected graph with connected vertices](docs/images/graphsimulator-connected-graph.png)

Manually constructed graph with white edges and the selected vertex highlighted in yellow.

![Graph with the experimental PathFind control](docs/images/graphsimulator-pathfind-interface.png)

A smaller constructed graph with the experimental PathFind control. The white lines are graph edges, not a verified shortest path.

![C Sharp prototype cost calculation](docs/images/graphsimulator-cost-prototype.png)

Original experimental distance and cost functions; this is not a verified accumulated-path-cost implementation.

## Dependencies

- Unity Editor and its C# scripting API.
- Unity 2D physics and rendering for node selection and visualization.
- Unity UI for input and mode-selection controls.

The declared Unity packages and locked versions are recorded in [manifest.json](Packages/manifest.json) and [packages-lock.json](Packages/packages-lock.json).

## File Structure

```text
GraphSimulator/
├── Assets/
│   ├── Materials/
│   ├── Prefabs/
│   ├── Scenes/
│   │   └── SampleScene.unity
│   └── Scripts/
│       ├── ButtonHandler.cs
│       ├── GameUI.cs
│       ├── LineRendererController.cs
│       ├── MouseController.cs
│       ├── Node.cs
│       └── PathFinding.cs
├── Packages/
│   ├── manifest.json
│   └── packages-lock.json
├── ProjectSettings/
│   └── ProjectVersion.txt
└── README.md
```

Unity-generated files and caches are omitted from this overview.

## Key Files

- [GameUI.cs](Assets/Scripts/GameUI.cs): Manages the user interface and interaction modes.
- [MouseController.cs](Assets/Scripts/MouseController.cs): Handles mouse interaction, vertex placement, and edge creation.
- [Node.cs](Assets/Scripts/Node.cs): Stores node positions, neighbouring vertices, and parent references.
- [LineRendererController.cs](Assets/Scripts/LineRendererController.cs): Renders graphical connections between vertices.
- [PathFinding.cs](Assets/Scripts/PathFinding.cs): Contains the experimental search, distance-based cost functions, open and closed node lists, and path-display logic.
- [SampleScene.unity](Assets/Scenes/SampleScene.unity): The primary interactive graph scene.
- [ProjectVersion.txt](ProjectSettings/ProjectVersion.txt): Records the original Unity Editor version.

## References

- [Original Discrete Structures AE3 Project Report (PDF)](docs/AE3-Discrete-Structures-Project-Report.pdf), December 13, 2022.

- P. E. Hart, N. J. Nilsson, and B. Raphael, [A Formal Basis for the Heuristic Determination of Minimum Cost Paths](https://ieeexplore.ieee.org/document/4082128), IEEE Transactions on Systems Science and Cybernetics, 1968.
- [Unity 2020.3 Documentation](https://docs.unity3d.com/2020.3/Documentation/Manual/index.html).

## Authors and Contributors

- [Aidan Carrier](https://github.com/ArcKnight01), Northeastern University.

## License

No project-level license has been specified in this repository.

## Notes

- The original coursework demonstration supported creating nodes and undirected edges. The A* implementation is an exploratory prototype, not a verified shortest-path solver: path display remained incomplete, with a reported `NullReferenceException`.
- Edge creation requires selecting vertices using the mouse; the original application did not provide a complete undo or graph-reset workflow.
- The original project code was maintained on `master` and is now included on `main`, with both histories preserved.
