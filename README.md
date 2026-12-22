# VisionNav

An iPhone app that helps visually impaired people get around. It uses the camera and LiDAR to report what is ahead and how far it is, and gives spoken walking directions.

A four-person minor project at Kathmandu Engineering College, 2026.

<p>
  <img src="docs/home.png" width="230" alt="Home screen with Object Detection and Navigation buttons">
  <img src="docs/settings.png" width="230" alt="Settings screen with voice volume, speech rate and feedback mode">
  <img src="docs/help.png" width="230" alt="Help screen with an audio tutorial and numbered steps">
</p>

<p>
  <img src="docs/detection.png" width="230" alt="Object detection showing a laptop at 53 cm">
  <img src="docs/navigation.png" width="230" alt="Navigation camera view warning of two steps going down">
</p>

## What it does

- **Object detection:** names the object in the focus box, reads its distance from LiDAR, and reports it by voice and vibration.
- **Navigation:** takes a spoken or typed destination, gives turn-by-turn walking directions and warns about obstacles.
- **Stairs and tactile paving:** announces stairs and tactile paving ahead.

## How it works

- Swift and SwiftUI, with ARKit, Core ML, Vision and MapKit.
- Objects: a pretrained YOLO26s model (80 COCO classes).
- Stairs and tactile paving: a YOLO26s-seg model we trained. Mask mAP@0.5 was 0.765 on the validation set.
- Depth: LiDAR frames are cleaned (outlier removal, bilateral filter, smoothing over time) and used for an obstacle grid.
- Routes: OSRM first, with fallbacks.

## Running it

Open `VisionNav.xcodeproj` in Xcode and run it on an iPhone with LiDAR (Pro models, 12 Pro or newer).

## Limits

- This is a student project. It has not been tested with visually impaired users and should not be relied on for safety.
- Navigation needs an internet connection.
- The fallback route does not reliably follow real streets.
- The speech settings apply to navigation, not to object detection.

## Team

Nirdesh Pudasaini, Pawan Dahal, Pratik Ghimire and Shishir Dhungel.

Pawan's part: UI/UX design, training the stair and tactile paving model, and documentation.
