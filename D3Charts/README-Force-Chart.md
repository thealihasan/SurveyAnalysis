# Task Assignment Force Chart - README

## Overview
Two interactive D3.js force-directed graph visualizations have been created for the TaskAssignmentRuleContent_9-16-25 1.xlsx file.

## Files Created

### 1. task-assignment-force-chart.html
- **Purpose**: Standard force chart with auto-loading capability
- **Features**: 
  - Attempts to auto-load CSV from relative path
  - File upload support for CSV and XLSX files
  - Full interactive controls

### 2. task-assignment-force-chart-xlsx-loader.html ⭐ RECOMMENDED
- **Purpose**: Drop-and-drag XLSX/CSV file loader
- **Features**:
  - Beautiful drag-and-drop interface
  - Supports both XLSX and CSV files
  - Cleaner UI with better error handling
  - Loading animations

## How to Use

### Option 1: Drag and Drop (Recommended)
1. Open `task-assignment-force-chart-xlsx-loader.html` in your browser
2. Drag and drop `TaskAssignmentRuleContent_9-16-25 1.xlsx` onto the drop zone
3. The visualization will automatically load and display

### Option 2: File Browser
1. Open either HTML file in your browser
2. Click on the file input area or "Browse" button
3. Select your XLSX or CSV file
4. The visualization will load

## Visualization Features

### Node Types (Color Coded)
- 🟢 **Green Circles**: Tasks (SDL100, SDL101, etc.)
- 🔵 **Blue Circles**: Assignment Rules (AR001-SDL100, etc.)
- 🟠 **Orange Circles**: Answer IDs (S0Q1A1, S1Q2A2, etc.)

### Interactive Controls
- **Filter by Task**: Select a specific task to see only its connected rules and answers
- **Node Size Slider**: Adjust the size of all nodes (3-15)
- **🔄 Reset Layout**: Restart the force simulation
- **🎯 Center View**: Center and reset the zoom
- **🏷️ Toggle Labels**: Show/hide node labels
- **💾 Export Data**: Download the graph data as JSON

### Mouse Interactions
- **Hover**: Display detailed tooltip with node information
- **Click on Rule**: Show full rule logic in popup
- **Drag Nodes**: Reposition nodes manually
- **Scroll/Pinch**: Zoom in and out
- **Click+Drag Background**: Pan the view

### Statistics Panel
Displays real-time counts of:
- Total Tasks
- Total Assignment Rules
- Unique Answer IDs
- Total Connections (Links)

## Data Structure

The visualization expects CSV/XLSX with these columns:
1. Task Display ID
2. Task Title
3. Assignment Rule Display ID
4. Assignment Rule Name
5. Assignment Rule Version
6. Assignment Rule Assignment Logic
7. Assignment Rule New Release Assignment Logic (optional)
8. Assignment Rule Is Applicable For New Release (optional)
9. Assignment Rule Is Active (optional)

## Technical Details

### Libraries Used
- D3.js v7 - Force simulation and visualization
- SheetJS (xlsx.js) - Excel file parsing

### Graph Algorithm
- Force-directed layout with multiple forces:
  - Link force: Connects related nodes
  - Charge force: Repels nodes from each other
  - Center force: Pulls nodes toward center
  - Collision force: Prevents node overlap

### Logic Parsing
The visualization automatically extracts Answer IDs from the logic expressions by parsing statements like:
```
AnswerId == "S0Q1A1" || AnswerId == "S0Q1A2"
```

## Browser Compatibility
- Chrome/Edge: ✅ Fully supported
- Firefox: ✅ Fully supported
- Safari: ✅ Fully supported
- Internet Explorer: ❌ Not supported (use Edge)

## File Locations
```
c:\Users\ahasan\SurveyAnalysis\D3Charts\
├── task-assignment-force-chart.html
├── task-assignment-force-chart-xlsx-loader.html
└── TaskAssignmentRuleContent_9-16-25 1.xlsx
```

## Tips for Best Experience

1. **Large Datasets**: If you have many tasks, use the task filter to focus on specific areas
2. **Performance**: Reduce node size if experiencing lag
3. **Exploration**: Drag nodes to organize the layout to your preference
4. **Screenshots**: Use browser screenshot tools to capture specific views
5. **Data Export**: Use the Export Data button to save the graph structure for further analysis

## Troubleshooting

**Problem**: Graph doesn't load
- **Solution**: Make sure you're using a modern browser and the file is properly formatted

**Problem**: Nodes are overlapping
- **Solution**: Click "Reset Layout" or adjust node size slider

**Problem**: Can't see all nodes
- **Solution**: Zoom out using mouse wheel or use "Center View" button

**Problem**: Labels are cluttered
- **Solution**: Use "Toggle Labels" button to hide them, then use hover tooltips

## Future Enhancements (Optional)

Possible improvements you could add:
- Search functionality to find specific tasks/rules
- Highlighting of node paths
- Different layout algorithms (tree, radial, etc.)
- Filter by rule name or answer ID
- Export as PNG/SVG image
- Collapsible node groups

---

Created: January 28, 2026
For: TaskAssignmentRuleContent_9-16-25 1.xlsx Analysis
