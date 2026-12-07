# How to Add Annotations to Nodes and Connectors in a Blazor Diagram

## Project Overview
This sample demonstrates how to add annotations to nodes and connectors in the Syncfusion [Blazor Diagram](https://www.syncfusion.com/blazor-components/blazor-diagram) component. It shows how to align annotations using the `Offset`, `Margin`, `HorizontalAlignment` and `VerticalAlignment` properties, and how to customize their appearance using text wrapping and font styles.

## Features
- Uses the Syncfusion Blazor `SfDiagramComponent` to display a flowchart made of nodes and connectors.
- Adds `ShapeAnnotation` labels to nodes and `PathAnnotation` labels to connectors.
- Customizes annotation text with `TextStyle` properties such as color, bold, italic, underline, font size and font family.
- Positions connector annotations using the `Alignment` and `Displacement` properties.
- Provides **Add Annotation** and **Update Annotation** buttons that add or change annotations at runtime.

## Prerequisites
Ensure the following requirements are met before running this project:
- [Visual Studio 2022](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)
- [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)

## Installation

### Clone the Repository
Clone the repository and navigate to the project directory:
```bash
git clone https://github.com/SyncfusionExamples/how-to-add-annotations-to-nodes-and-connectors-in-a-blazor-diagram.git
```

### Run the Application
**Visual Studio 2022**

1. Open the cloned repository folder.
2. Open the project file:

   `BlazorApp_Annotations.csproj`

3. Restore the NuGet packages by rebuilding the project.
4. Set the startup project to:

   `BlazorApp_Annotations`

5. Build the project.
6. Run the application using `Ctrl+F5`.
7. Open the application URL displayed by Visual Studio after launch.
8. Verify that the diagram with annotated nodes and connectors is displayed.

**Visual Studio Code**

1. Open the cloned repository folder in Visual Studio Code.
2. Open the integrated terminal.
3. Navigate to the project directory:

```bash
cd how-to-add-annotations-to-nodes-and-connectors-in-a-blazor-diagram
```

4. Restore the NuGet packages:

```bash
dotnet restore
```

5. Run the project:

```bash
dotnet run
```

6. Open the local URL displayed in the terminal after the application starts.
7. Verify that the diagram with annotated nodes and connectors is displayed.

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- Official documentation: [Blazor Diagram annotations documentation](https://blazor.syncfusion.com/documentation/diagram/annotations/labels)
- Online demo: [Blazor Diagram annotations demo](https://blazor.syncfusion.com/demos/diagramcomponent/annotations?theme=fluent)

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
