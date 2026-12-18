# Deep Dive into Aggregates in Syncfusion Blazor TreeGrid

## Overview

This sample demonstrates how to configure and display aggregates in a Syncfusion [Blazor TreeGrid](https://www.syncfusion.com/blazor-components/blazor-tree-grid). The implementation covers built-in aggregate types (such as Sum and TrueCount), custom aggregates using custom logic, footer templates, and aggregate value formatting. These features provide summary information at the footer of columns, helping users analyze hierarchical data quickly and effectively in business and analytical applications.

## Features

- Demonstrates displaying summary values using aggregate columns in the Syncfusion Blazor TreeGrid component.
- Illustrates built-in aggregate functions such as `Sum` and `TrueCount`.
- Demonstrates custom aggregate calculation to display count of specific records based on custom logic.
- Shows how to customize aggregate appearance and content using `FooterTemplate`.
- Applies number formatting (`Format="n"`) to aggregate column values.
- Uses self-referencing hierarchical data binding with parent-child task relationships.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`DeepDivetoAggregate.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `DeepDivetoAggregate.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Support and feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- Official documentation for this feature: https://help.syncfusion.com/grid-sdk/blazor/tree-grid/aggregate

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
