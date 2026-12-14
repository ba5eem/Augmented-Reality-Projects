# Augmented Reality Projects

[![Expo AR](https://img.shields.io/badge/Expo-AR-000020?logo=expo&logoColor=white)](https://docs.expo.dev/)
[![ViroReact](https://img.shields.io/badge/ViroReact-ARKit-5C2D91)](https://viro-community.readme.io/)
[![React Native](https://img.shields.io/badge/React%20Native-Mobile-61DAFB?logo=react&logoColor=black)](https://reactnative.dev/)
[![WebAR](https://img.shields.io/badge/WebAR-Browser-FF6F00)](https://developer.mozilla.org/en-US/docs/Web/API/WebXR_Device_API)

A multi-branch collection of **Augmented Reality** prototypes and demos built with **ViroReact**, **Expo AR**, and **WebAR**. Each branch isolates a specific AR capability—from 3D object & image detection to plane anchoring, 3D typography, and location-based AR math.

## Branch Directory

| Branch | Framework | Description |
| :--- | :--- | :--- |
| [`objectDetection`](https://github.com/ba5eem/Augmented-Reality-Projects/tree/objectDetection) | ViroReact / ARKit | 3D physical object scanning & recognition using `.arobject` markers |
| [`imageDetection`](https://github.com/ba5eem/Augmented-Reality-Projects/tree/imageDetection) | Expo AR | 2D image target detection directly from camera feed |
| [`simulatedDistance`](https://github.com/ba5eem/Augmented-Reality-Projects/tree/simulatedDistance) | Expo AR | Simulated distance & marker approach tracking in 3D space |
| [`planeAnchoring`](https://github.com/ba5eem/Augmented-Reality-Projects/tree/planeAnchoring) | ViroReact | Horizontal plane detection and object placement |
| [`3dtext`](https://github.com/ba5eem/Augmented-Reality-Projects/tree/3dtext) | ViroReact | Extruded 3D text rendering (`extrusionDepth`) in AR |
| [`animatedimage`](https://github.com/ba5eem/Augmented-Reality-Projects/tree/animatedimage) | ViroReact | Rendering multiple animated GIFs simultaneously in AR |
| [`geometry`](https://github.com/ba5eem/Augmented-Reality-Projects/tree/geometry) | ViroReact | Custom 3D geometry experiments (`ViroGeometry`) |
| [`webAr`](https://github.com/ba5eem/Augmented-Reality-Projects/tree/webAr) | WebAR | Browser-based AR prototype |
| [`docs-walkthrough`](https://github.com/ba5eem/Augmented-Reality-Projects/tree/docs-walkthrough) | Docs / Examples | Step-by-step walkthroughs and reference notes |
| [`tests`](https://github.com/ba5eem/Augmented-Reality-Projects/tree/tests) | Testing | Experimental testbed & sandbox checks |

## Setup Guides

### `objectDetection` (ViroReact + ARKit)

1. Download Apple's [3D Object Scanning App](https://developer.apple.com/documentation/arkit/scanning_and_detecting_3d_objects), open it in Xcode, and run it on an iOS device.
2. Scan your physical object and export the `.arobject` file into the ViroReact project directory.
3. Add `ViroARObjectMarker` pointing to your scanned `.arobject` file.
4. Run the app in good lighting and let the camera focus on the target object.

### `imageDetection` & `simulatedDistance` (Expo AR)

```bash
git clone https://github.com/ba5eem/Augmented-Reality-Projects.git
cd Augmented-Reality-Projects
git checkout imageDetection   # or: git checkout simulatedDistance
npm install
expo start
```

1. Add a test target image to the project folder.
2. Scan the QR code in the Expo client app and point your camera at the target image (even displayed on a laptop screen).
3. In `simulatedDistance`, watch the marker move closer and eventually pass your position.

### `3dtext`, `animatedimage`, `planeAnchoring` (ViroReact)

1. Check out the desired branch (`git checkout 3dtext`, `animatedimage`, or `planeAnchoring`).
2. Add your ViroMedia API key to the project configuration.
3. Install dependencies (`npm install`) and launch with the ViroReact testbed.

## Location-Based AR Math (GPS → AR World Space)

Converts geographic latitude/longitude coordinates to Web Mercator meters and computes relative `(x, z)` AR coordinates from the user's device position:

```js
const _latLongToMerc = (lat_deg, lon_deg) => {
  const lon_rad = (lon_deg / 180.0) * Math.PI;
  const lat_rad = (lat_deg / 180.0) * Math.PI;
  const sm_a = 6378137.0; // Earth radius in meters
  const xmeters = sm_a * lon_rad;
  const ymeters = sm_a * Math.log((Math.sin(lat_rad) + 1) / Math.cos(lat_rad));
  return { x: xmeters, y: ymeters };
};

const transformPointToAR = (lat, long, deviceLatitude, deviceLongitude) => {
  const objPoint = _latLongToMerc(lat, long);
  const devicePoint = _latLongToMerc(deviceLatitude, deviceLongitude);
  const objFinalPosZ = objPoint.y - devicePoint.y;
  const objFinalPosX = objPoint.x - devicePoint.x;
  return { x: objFinalPosX, z: -objFinalPosZ };
};
```
