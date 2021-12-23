## Install SfM Flow

- Install Blender version 2.80.75 or later (Blender 2.93 LTS recommended), [download](https://www.blender.org/download/lts/2-93/).
- Install ExifTool version 10 or later, [download](https://exiftool.org/).
   > NOTE: On Windows extract the executable _exiftool(-k).exe_ and rename it to _exiftool.exe_
- Download the last release of the add-on from [here](https://github.com/davidemarelli/sfm_flow/releases)
- Start blender and navigate to `Edit -> Preferences -> Add-ons`; click on `Install...` and select the add-on's zip.
- Toggle the checkbox near `3D Reconstruction: SfM Flow` to enable the add-on.
- Configure the path to the ExifTool executable. On Linux is usually sufficient to specify the command `exiftool`.

Optional, for reconstruction execution from the add-on's interface.

- Install a 3D reconstruction pipeline and configure it in the add-on's preferences, see [Reconstruction pipelines](Reconstruction-pipelines).

The add-on interface should be now available in the `Properties editor` under `Scene` settings in the `SfM Flow` panel.

<p align="center">
  <img alt="SfM Flow UI" title="SfM Flow UI" src="https://user-images.githubusercontent.com/60692469/74818785-90574d00-52ff-11ea-8574-e86866ad1389.png" width="45%"/>
</p>

## Create, reconstruct and evaluate

This simple use case shows the complete workflow using a single object as the subject of the dataset.

First of all, create a new blender project and place an object in the scene. A camera object should be placed and positioned in order to acquire the images that will compose the dataset.

<p align="center">
  <img alt="Initial scene" title="Initial scene" src="https://user-images.githubusercontent.com/60692469/74819352-8d109100-5300-11ea-8738-c0e295cff7d1.png" width="50%"/>
</p>

Once the 3D model and camera are in place, initialize the scene by adding a ground surface and a lighting setup using the "Initialize current scene" operator. In this case, we use a flat ground and sunlight illumination setup.

<p align="center">
  <img alt="Scene initialization" title="Scene initialization" src="https://user-images.githubusercontent.com/60692469/74819408-a4e81500-5300-11ea-97af-bfd5fd25d6e5.png" width="50%"/>
</p>

Next, animate the camera to acquire images from a different points of view. Here below is shown the case of circular animation around the scene center's. The sun lamp is also animated to simulate different lighting conditions.

<p align="center">
  <img alt="Camera and sun animation" title="Camera and sun animation" src="https://user-images.githubusercontent.com/60692469/74819496-c3e6a700-5300-11ea-8dfe-2ba9d02e6099.png" width="50%"/>
</p>

Once the setup is satisfying, render the images. The provided render operator will set the EXIF metadata for each image.

Next, run a 3D reconstruction using COLMAP ([project page](https://colmap.github.io/)). See [Reconstruction Pipelines](Reconstruction-pipelines) for pipeline setup and configuration.

Import the N-View Match file (NVM) file; manually scale and align the reconstructed model to the objects in the 3D scene.

<p align="center">
  <img alt="Images rendering and imported reconstruction" title="Images rendering and imported reconstruction" src="https://user-images.githubusercontent.com/60692469/74819551-dcef5800-5300-11ea-9763-9ac1ff6e6edb.png" width="50%"/>
</p>

Now it is possible to filter the reconstructed point cloud to discard points whose distance is beyond a maximum threshold. Discarded points are shown in blue by default.

<p align="center">
  <img alt="Point cloud filtering" title="Point cloud filtering" src="https://user-images.githubusercontent.com/60692469/74819590-ed9fce00-5300-11ea-9de9-861b7ca51de7.png" width="50%"/>
</p>

After filtering, proceed with the fine registration of the reconstruction to the virtual scene's geometry.

<p align="center">
  <img alt="Point cloud fine alignment" title="Point cloud fine alignment" src="https://user-images.githubusercontent.com/60692469/74819646-07d9ac00-5301-11ea-8eca-680d03ed790d.png" width="50%"/>
</p>

If the registration result is incorrect, try to repeat it with a better manual registration, diverse point cloud filtering, or different parameters for fine alignment. Once the reconstruction is correctly aligned evaluate it using the evaluation operator. The evaluation procedure is described in [Evaluating the Performance of Structure from Motion Pipelines](https://doi.org/10.3390/jimaging4080098). Evaluation results will be written to file `sfmflow_evaluation.txt`.

<p align="center">
  <img alt="Reconstruction evaluation" title="Reconstruction evaluation" src="https://user-images.githubusercontent.com/60692469/74819727-1de76c80-5301-11ea-86ee-023c71ea3f24.png" width="50%"/>
</p>

For an explanation of all the functionalities of the add-on, see section [Features](Features).