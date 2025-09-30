# TD_FigmaSrc

A TouchDesigner component library for integrating Figma design files directly into TouchDesigner projects. This tool allows designers and developers to bridge the gap between Figma prototypes and interactive TouchDesigner experiences.

## Features

- **Figma API Integration**: Connect directly to Figma files using API keys
- **Screen Navigation**: Parse and navigate between different screens/states in Figma designs
- **Node Content Extraction**: Extract text, images, and layout information from Figma nodes
- **State Management**: Navigate between different component states and variations
- **Child Element Processing**: Parse nested design elements with position and property data
- **JSON Data Export**: Export Figma data structures for use in TouchDesigner operations
- **Configuration Management**: Flexible config system with JSON schema validation



## Usage

1. **Setup**: Configure your Figma API key in the component parameters
2. **Connect**: Enter your Figma file key to establish connection
3. **Navigate**: Use the screen selection to browse different design states
4. **Extract**: Pull content and positioning data for TouchDesigner integration
5. **Process**: Utilize parsed child elements for interactive experiences

## Core Components

- **TD_FigmaEXT.py**: Main extension handling Figma API communication
- **Screen Selection**: Interface for navigating between Figma screens
- **State Content**: Extraction of current screen/state information
- **Child Elements Processing**: Parsing nested design elements with coordinates
- **Configuration System**: JSON-based settings with schema validation

## Requirements

- TouchDesigner 2023.11600 or later
- Valid Figma API access token
- Internet connection for API communication

## Version

2023.11600

## Development Status

This project is actively developed with recent updates including state management, coordinate handling, and improved child element parsing capabilities.

## Notes

- Configuration and log files are excluded from version control
- Use proper API key management for production deployments
- SSL warnings are disabled for localhost development connections

