# Pre-Alert Management System

A modern React-based dashboard for managing shipment pre-alerts, built with performance and user experience in mind.

![Project Status](https://img.shields.io/badge/status-active-success.svg)
![License](https://img.shields.io/badge/license-MIT-blue.svg)

## 🚀 Overview

The **Pre-Alert Management System** is designed to streamline the tracking and management of inbound and outbound shipments. It provides a comprehensive dashboard for visualizing shipment data, filtering records, and performing discrepancy checks using a comparison tool.

## 🛠️ Tech Stack

This project uses a modern frontend stack to ensure scalability and maintainability:

- **Framework**: [React](https://react.dev/) + [TypeScript](https://www.typescriptlang.org/)
- **Build Tool**: [Vite](https://vitejs.dev/)
- **UI Component Library**: [Mantine](https://mantine.dev/) (v7)
- **Data Grid**: [AG Grid](https://www.ag-grid.com/)
- **Icons**: [Tabler Icons](https://tabler-icons.io/)
- **Date Handling**: [Day.js](https://day.js.org/)
- **Styling**: PostCSS with Mantine's styling system

## ✨ Key Features

- **📊 Interactive Dashboard**: A central hub for monitoring shipments.
- **🔍 Advanced Filtering**: Filter data by:
  - Direction (Inbound/Outbound)
  - MAWB (Master Air Waybill) number
  - Date Ranges (From/To)
- **⚡ Real-time Search**: Instant search capabilities for finding specific shipment records.
- **🔄 Comparison Tool**: A built-in `MismatchModal` to compare datasets and identify discrepancies.
- **📁 Data Management**:
  - View detailed shipment tables.
  - Soft delete functionality for shipment items.
  - Export capabilities (UI placeholder).

## 📦 Getting Started

Follow these steps to set up the project locally.

### Prerequisites

- **Node.js**: Ensure you have Node.js installed (v18+ recommended).
- **Package Manager**: npm (comes with Node.js) or yarn/pnpm.

### Installation

1. **Clone the repository** (if applicable) or navigate to the project directory.
2. **Install dependencies**:
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   ```

### Running the Application

To start the development server:

```bash
npm run dev
```

The application will be available at `http://localhost:5173` (or the port shown in your terminal).

## 📂 Project Structure

A quick look at the top-level files and directories:

```
.
├── src/
│   ├── components/       # UI Components (Dashboard, ShipmentTable, etc.)
│   ├── data/             # Mock data for development
│   ├── App.tsx           # Main application component
│   └── main.tsx          # Entry point
├── public/               # Static assets
├── package.json          # Project metadata and dependencies
└── vite.config.ts        # Vite configuration
```

## 📜 Scripts

- `npm run dev`: Starts the development server.
- `npm run build`: Builds the app for production.
- `npm run lint`: Runs ESLint to check for code quality issues.
- `npm run preview`: Locally preview the production build.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the project.
2. Create your feature branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

## 📊 AG Grid Documentation

This section guides you on how to use AG Grid in the project and details the specific configurations and features currently implemented.

### How to Use AG Grid

#### 1. Installation

AG Grid is installed via NPM. The core packages used in this project are:

- `ag-grid-community`: Core logic formatted for all frameworks.
- `ag-grid-react`: React component wrapper.

#### 2. Basic Setup

To use AG Grid in a React component:

1.  **Import the component and styles**:

    ```tsx
    import { AgGridReact } from "ag-grid-react"; // React Grid Logic
    import "ag-grid-community/styles/ag-grid.css"; // Core CSS
    import "ag-grid-community/styles/ag-theme-quartz.css"; // Theme CSS
    ```

2.  **register Modules (Important for v31+)**:
    You must register the modules you intend to use.

    ```tsx
    import {
      ModuleRegistry,
      ClientSideRowModelModule,
    } from "ag-grid-community";
    ModuleRegistry.registerModules([ClientSideRowModelModule]);
    ```

3.  **Define Columns**:
    Create a list of column definitions (`ColDef[]`).

    ```tsx
    const colDefs = [{ field: "make" }, { field: "model" }, { field: "price" }];
    ```

4.  **Render the Grid**:
    Wrap `AgGridReact` in a container `div` with a theme class (e.g., `ag-theme-quartz`) and a defined height.
    ```tsx
    <div className="ag-theme-quartz" style={{ height: 500 }}>
      <AgGridReact rowData={rowData} columnDefs={colDefs} />
    </div>
    ```

### Implementation in This Project

The main implementation is found in **`src/components/ShipmentTable.tsx`**.

#### Key Configurations

- **Version**: `^35.0.0` (Latest)
- **Modules**:
  - `ClientSideRowModelModule`: Standard client-side data handling.
  - `PaginationModule`: Enables pagination features.

#### Usage Example (`ShipmentTable.tsx`)

```tsx
// 1. Imports and Module Registration
import { AgGridReact } from "ag-grid-react";
import {
  ModuleRegistry,
  ClientSideRowModelModule,
  PaginationModule,
} from "ag-grid-community";

ModuleRegistry.registerModules([ClientSideRowModelModule, PaginationModule]);

// 2. Component Logic
export function ShipmentTable({ data, variant }) {
  // Column Definitions
  const colDefs = useMemo(
    () => [
      { field: "dnNo", headerName: "DN No", rowDrag: variant === "active" },
      { field: "qty", type: "numericColumn" },
      // ... other columns
    ],
    [variant]
  );

  // 3. Grid Rendering
  return (
    <div className="ag-theme-quartz ag-theme-alpine" style={{ width: "100%" }}>
      <AgGridReact
        rowData={data}
        columnDefs={colDefs}
        pagination={true}
        // ... props
      />
    </div>
  );
}
```

### AG Grid Features Used in This Project

The `ShipmentTable` component utilizes the following advanced features:

#### 1. Data Features

- **Pagination**: Enabled with `pagination={true}`.
  - Default page size: 10
  - Page size selector: [15, 25, 50]
- **Sorting & Filtering**: Enabled globally via `defaultColDef`.
  - `sortable: true`
  - `filter: true`
  - `floatingFilter: true` (Search bars under headers)

#### 2. Column Features

- **Row Dragging**: `rowDrag: variant === "active"` enables drag-and-drop reordering when configured.
- **Auto-Sizing**:
  - `flex: 1` used on "Product Name" to fill remaining space.
  - `width` and `minWidth` set for specific control.
- **Numeric Columns**: `type: "numericColumn"` aligns numbers to the right.
- **Value Formatters**: Formats currency (e.g., `$`, `SAR`) using `valueFormatter`.

#### 3. UI/UX Features

- **Theme**: Uses `ag-theme-quartz` mixed with `ag-theme-alpine` (Note: creating a hybrid look or transition).
- **Animation**: `animateRows={true}` for smooth sorting/filtering transitions.
- **Auto Height**: `domLayout="autoHeight"` allows the grid to expand vertically based on content (up to pagination limit) instead of a fixed scrollable height.
- **Selection**: `rowSelection="multiple"` allows selecting multiple rows.
- **Interaction**:
  - `enableCellTextSelection={true}` allows users to highlight text.
  - `suppressCellFocus={true}` prevents the heavy focus outline on cells.

### Best Practices Observed

1.  **`useMemo` for Columns**: `colDefs` are memoized to prevent unnecessary re-renders of the grid structure.
2.  **Default Column Definitions**: Shared properties (sortable, filter, etc.) are defined once in `defaultColDef` rather than repeating for every column.
3.  **Module Registry**: Explicitly registering modules optimizes bundle size by only including what is needed.
