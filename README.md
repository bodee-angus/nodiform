# Nodiform

Nodiform is a Linux desktop app for exploring how networks grow. Write a JavaScript rule that decides when points appear and what connects them. Watch the network take shape as the GPU moves the points, or record the experiment as a video.

Try the **Ring lattice** example to see a group of points form connections around a ring. Change how many neighbors each point can connect to, then preview the result again. You can read and edit the rule behind the example.

## Try it

1. Download the [Linux AppImage](https://github.com/bodee-angus/nodiform/releases/latest/download/Nodiform-x86_64.AppImage) from the [latest release](https://github.com/bodee-angus/nodiform/releases/latest). The x86-64 package targets Bazzite and requires a Vulkan-capable graphics driver.
2. On Bazzite, open the AppImage with Gear Lever. See the [installation guide](docs/appimage.md) for launch and update details.
3. In Nodiform, choose **Experiment → Examples → Ring lattice**, then select **Preview**. To save a video, install FFmpeg and select **Record**.

## What I worked on

I designed the rule editor, the experiment controls, and how users preview and record simulations. I used AI coding tools to help build and refine the Linux app. I published the AppImage with [editable examples](examples/) and a [guide to writing rules](docs/rules.md).

The app uses Rust and egui for the desktop interface, a JavaScript runtime for rules, wgpu for the simulation and rendering, and FFmpeg for video. A rule produces a timed sequence of changes to the graph. The app plays that sequence in the preview and uses the same timeline to record video.

## Project notes

- [User and build guide](docs/user-guide.md)
- [Architecture and performance limits](docs/architecture.md)
- [Release changes](CHANGELOG.md)
- [Automated builds and tests](https://github.com/bodee-angus/nodiform/actions)

Nodiform is an alpha. The checks include automated graphics and recording tests. Interactive performance depends on the GPU and driver. A reuse license has yet to be selected.
