# Gridy

A native iOS photo puzzle game built with Swift and UIKit.

Choose a photo, adjust its composition, and reconstruct it by dragging the image tiles into their correct positions. Gridy combines gesture-based image editing, collection view drag and drop, and a results screen with sharing capabilities.

## Features

### Choose and prepare an image

- Take a photo using the device camera.
- Select an image from the photo library.
- Use one of the bundled sample images.
- Move, scale, and rotate the selected image before starting.
- Split the composition into a 4 × 4 puzzle.

### Solve the puzzle

- Drag image tiles from the source collection into the puzzle grid.
- Validate tile placement against the original image.
- Display a reference image through the hint control.
- Track moves during gameplay.
- Enable or disable audio feedback.

### View and share results

- Display correct moves, incorrect moves, and the final score.
- Share the completed result through the native iOS share sheet.
- Start a new game from the results screen.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Swift | Application and game logic |
| UIKit | Screens, navigation, collection views, and animations |
| Storyboards and Auto Layout | Adaptive layouts for iPhone, iPad, and device rotation |
| UICollectionView Drag and Drop | Puzzle tile interactions |
| UIGestureRecognizer | Image positioning, scaling, and rotation |
| Photos | Photo-library authorization |
| AVFoundation | Camera authorization and audio playback |
| UIKit Image Rendering | Generating the puzzle image and shareable result |
| UIActivityViewController | Native sharing |

## How It Works

1. **Select an image** from the camera, photo library, or bundled collection.
2. **Adjust the composition** using pan, pinch, and rotation gestures.
3. **Start the puzzle** to generate the image tiles.
4. **Drag tiles into place**, using the reference image when needed.
5. **Review and share the result** once the puzzle is complete.

## Project Structure

```text
Gridy/
├── Gridy.xcodeproj/
└── Gridy/
    ├── Components/
    │   └── ImageCell.swift
    ├── Controller/
    │   ├── ViewController.swift
    │   ├── ImageEditorView.swift
    │   ├── PlayfieldView.swift
    │   ├── Playfield+Delegates.swift
    │   ├── Playfield+DragDrop.swift
    │   ├── Playfield+Scoring.swift
    │   ├── GameOverView.swift
    │   └── GaveOver+Share.swift
    ├── Model/
    ├── View/
    ├── Assets.xcassets/
    └── Extensions.swift
```

The playfield implementation is divided into extensions for collection view delegates, drag-and-drop interactions, and scoring.

## Getting Started

### Requirements

- macOS with Xcode.
- An iOS simulator or compatible physical device.
- A physical device to test camera access.

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/ZsoltGaborDev/Gridy.git
   cd Gridy
   ```

2. Open the Xcode project:

   ```bash
   open Gridy/Gridy.xcodeproj
   ```

3. Select the **Gridy** scheme and a simulator or connected device.
4. Configure your development team if running on a physical device.
5. Build and run with **⌘R**.

> This is a historical learning project. Compatibility with current Xcode and iOS releases has not been verified. Source or project-setting updates may be required.

## Permissions

Gridy requests access to:

- **Camera**, when taking a photo.
- **Photo library**, when selecting an existing image.

These permissions are used for image selection. Camera functionality should be tested on a physical device.

## Technical Highlights

- Coordinating drag-and-drop interactions between two collection views.
- Keeping puzzle data and collection view updates synchronized.
- Composing an image from user-controlled transformations.
- Adapting storyboard layouts to different device sizes and orientations.
- Integrating native permissions, audio playback, and sharing.

## Project Status

Gridy is a learning and portfolio project rather than a production-supported application.

The repository documents an earlier stage of my iOS development experience. Potential improvements include:

- Extracting puzzle rules and scoring into independently testable types.
- Adding automated tests for tile placement, move counting, and completion.
- Reducing force unwraps and improving error handling.
- Reviewing accessibility, Dynamic Type, and VoiceOver support.
- Updating photo selection and layout handling for current iOS versions.

## Background and Attribution

Created as Project 5 of my iOS learning pathway.

Bundled photographs and other resources remain subject to their respective licenses and author rights. Source notices and asset attributions should be reviewed before redistributing or commercially publishing the app.

## Author

**Zsolt Gábor**

- [GitHub](https://github.com/ZsoltGaborDev)
- [LinkedIn](https://www.linkedin.com/in/zsolt-gabor/)
