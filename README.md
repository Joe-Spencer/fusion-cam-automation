# Fusion CAM Automation (AutoCAM)

This repository contains the AutoCAM add-in for Autodesk Fusion 360, forked from the fusion-code repository to create a standalone automation tool for sheet material CAM processing.

## Overview

AutoCAM is an add-in that automates DXF import and CAM operations for sheet materials including plywood, MDF, luan, and other engineered wood products. It streamlines the process by:

- Automatically processing DXF files with outlines and holes on layer "0"
- Handling traced lines on layer "Scribe"
- Prompting users for output file names and material thickness
- Generating optimized G-code files for CNC machine operations
- Allowing sheet material cutting from AutoCAD without direct CAM tool interaction

## Features

- **Automated DXF Processing**: Imports and processes DXF files with predefined layer conventions
- **CAM Automation**: Automatically generates optimized toolpaths for sheet material cutting
- **Multi-Material Support**: Works with plywood, MDF, luan, particle board, and other sheet materials
- **User-Friendly Interface**: Simple prompts for file selection and parameters
- **G-code Generation**: Outputs ready-to-use G-code for CNC machines
- **Consistent Processing**: Ensures reliable results across different sheet material types

## Supported Materials

- **Plywood**: Various grades and thicknesses
- **MDF (Medium Density Fiberboard)**: Standard and high-density varieties
- **Luan**: Traditional thin plywood sheets
- **Particle Board**: Engineered wood composite
- **OSB (Oriented Strand Board)**: Structural sheet material
- **Other Sheet Materials**: Any similar engineered wood products

## Installation

1. Download or clone this repository
2. Copy the entire folder to your Fusion 360 add-ins directory
3. Enable the add-in through Fusion 360's Add-Ins panel

## Usage

1. Launch the AutoCAM add-in from Fusion 360
2. Select your input DXF file when prompted
3. Specify the output file name and material thickness
4. The add-in will automatically process the CAM operations with optimized settings
5. Select the output folder for the generated G-code file

## File Structure

- `autocam.py` - Main add-in entry point
- `config.py` - Configuration and global variables
- `script.py` - Core processing logic with sheet material optimization
- `commands/` - Command implementations and UI elements
  - `commandDialog/` - Dialog command implementation
  - `paletteSend/` - Palette send functionality
  - `paletteShow/` - Palette display functionality

## Requirements

- Autodesk Fusion 360
- Python environment (handled by Fusion 360)
- DXF files formatted with layer conventions:
  - Layer "0": Outlines and holes
  - Layer "Scribe": Traced lines
- Compatible with standard sheet material thicknesses (1/4", 1/2", 3/4", etc.)

## License

This project maintains the same license as the original fusion-code repository.

## Original Source

This code was forked from the fusion-code repository TemplateMaker folder and enhanced to create a standalone sheet material automation solution with broader material support and optimized processing.
