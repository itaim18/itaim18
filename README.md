<a href="https://itaimiz.com"><img src="assets/banner.jpg" width="100%" alt="Ink drawing of a robot car beside the words: I teach robots to see. Itai Mizlish, ML and computer-vision engineer."></a>

<p align="center">
  <a href="https://itaimiz.com"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/itai-mizlish/"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="https://huggingface.co/itaimizlish"><b>Hugging Face</b></a> &nbsp;·&nbsp;
  <a href="https://arxiv.org/abs/2611.32718"><b>Paper</b></a> &nbsp;·&nbsp;
  <a href="https://youtu.be/q1AbvlfewmQ"><b>Talk</b></a>
</p>

Machine learning and algorithm engineer at **Algolight**, building real-time computer vision and edge AI for autonomous platforms, from sensor integration to deployment on NVIDIA Jetson. M.Sc. in Computer Science from Ariel University.

## Seeing to Drive

<a href="https://itaim18.github.io/seeing-to-drive/"><img src="assets/pi-loop.webp" width="52%" align="right" alt="A robot car in simulation driving around obstacles, with its camera view, depth map and planned path"></a>

**Depth Anything quality, in real time, on a Raspberry Pi 5.**

The depth transformer breaks when quantized for the Hailo-8L, so I distilled it into an attention-free student that runs on the chip, then built mapping, planning and SLAM on top.

- **27.1 FPS** on the Hailo-8L
- **8.2 of 10** goals reached without contact, real board in the loop

[Project page](https://itaim18.github.io/seeing-to-drive/) · [Code](https://github.com/itaim18/DANIEL) · [Paper](https://arxiv.org/abs/2611.32718) · [Model](https://huggingface.co/itaimizlish/daniel-student-depth)

<br clear="both">

## More things I've built

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://youtu.be/q1AbvlfewmQ"><img src="assets/rover-cone.webp" width="100%" alt="A simulated rover driving to a green cone in a scanned yard"></a>
      <br><b>A rover that learned in a scanned yard</b><br>
      Real yard → Gaussian splats → Isaac Sim → a policy that drives from one camera.<br>
      <a href="https://youtu.be/q1AbvlfewmQ">Watch the talk</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://itaim18.github.io/avata360-viewer/"><img src="assets/avata.webp" width="100%" alt="Flying through a Gaussian-splat reconstruction of a eucalyptus park"></a>
      <br><b>Avata 360 reconstructions</b><br>
      Two drone flights, rebuilt as splats, meshes and point clouds.<br>
      <a href="https://itaim18.github.io/avata360-viewer/">Open the viewer</a> · <a href="https://github.com/itaim18/avata360-viewer">Code</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://youtu.be/YSktRSgZsw4"><img src="assets/doorlock.webp" width="100%" alt="A face-recognition lock opening a garden gate"></a>
      <br><b>AI door lock</b><br>
      Face recognition on a Raspberry Pi 5 AI camera, opening a real gate.<br>
      <a href="https://youtu.be/YSktRSgZsw4">Video</a> · <a href="https://github.com/itaim18/RPI5-AI-Doorlock">Code</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/itaim18/PI-AI-fridge"><img src="assets/fridge.webp" width="100%" alt="Live detection of a bottle taken out of a fridge"></a>
      <br><b>Smart fridge</b><br>
      A Pi 5 that knows when the milk is gone.<br>
      <a href="https://github.com/itaim18/PI-AI-fridge">Code</a>
    </td>
  </tr>
</table>

## Toolbox

| | |
|:--|:--|
| **Edge** | NVIDIA Jetson · Hailo · Rockchip · Raspberry Pi · TensorRT · ONNX |
| **Vision and ML** | PyTorch · OpenCV · depth estimation · detection · distillation · quantization |
| **3D and robotics** | Gaussian splatting · photogrammetry · SLAM · ROS 2 · Isaac Sim |

<sub>Off the clock, I travel by TARDIS. <img src="tardisEmoji1.png" height="18" alt="TARDIS"></sub>
