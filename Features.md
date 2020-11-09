
<!-- markdownlint-disable MD033 -->

The add-on provides functionalities for synthetic images generation, 3D reconstruction pipelines execution, and results evaluation. These functionalities are available in panel located in `Properties editor -> Scene -> SfM Flow`. Here are described all the add-on's functionalities as well as its user preferences and the command line capabilities.

## Main user interface panel

It provides tools for 3D scene initialization. These operations support the user during the definition of the 3D scene used for the subsequent steps of data generation and reconstruction evaluation.

<dl>
  <dt>Render camera</dt>
  <dd>Selection of the camera used for rendering.</dd>

  <dt>Show keyframes</dt>
  <dd>When active, the render camera's keyframes are visible in the 3D view.</dd>

  <dt>Images path</dt>
  <dd>Path to the directory where to save images and CSV files. <code>//</code> can be used to specify a path relative to the project file.</dd>
</dl>

### *Initialize current scene*

Allows to set up the scene's environment in different ways. This functionality can add some objects to the scene; those will be grouped in a dedicated `SfM_Environment` collection. Furthermore, the render engine is set to Cycles using some default rendering parameters.

<dl>
  <dt>Scene type</dt>
  <dd>Available types:<br>
    &nbsp; &nbsp; <i>Floor</i> — Adds a concrete-like textured ground to the scene under existing objects.<br>
    &nbsp; &nbsp; <i>Hemisphere</i> — Encloses the scene's objects in a smooth hemisphere of custom radius. The default radius is 20 times the distance between the scene center and its furthest object.<br>
    &nbsp; &nbsp; <i>None</i> — No environment elements added to the scene geometry.
  </dd>

  <dt>Lighting type</dt>
  <dd>Available types:<br>
    &nbsp; &nbsp; <i>Sun & Sky</i> — Adds a procedurally generated sky and a sunlight lamp to simulate an outdoor setup.<br>
    &nbsp; &nbsp; <i>Point lights</i> — Adds four point-lights around the scene to provide uniform illumination from multiple sides.<br>
    &nbsp; &nbsp; <i>None</i> — No lamps added to the scene.
  </dd>

  <dt>Init render camera</dt>
  <dd>Set render camera's intrinsic calibration parameters to defaults.</dd>
</dl>

### *Animate camera*

This tool simplifies the camera animation process allowing the camera to portray the scene from different viewpoints. Multiple animations can be chained to obtain a complex acquisition setup.

<dl>
  <dt>Animation type</dt>
  <dd>Available animation types:<br>
    &nbsp; &nbsp; <i>Helix</i> — Creates a helical path around the scene with customizable height and turns count.<br>
    &nbsp; &nbsp; <i>Hemisphere</i> — Animates the camera around points sampled on a hemisphere enclosing the scene.<br>
    &nbsp; &nbsp; <i>Circular</i> — Animates the camera following a circular path around the center of the scene.<br>
    &nbsp; &nbsp; <i>Circular - UP</i> — Animates the camera following the same circular path multiple times, each time increases the Z coordinate of the target position.
  </dd>

  <dt>Animation length</dt>
  <dd>Desired number of images in the dataset.</dd>

  <dt>Randomize pose</dt>
  <dd>Randomize the camera position about 5% of its computed position if enabled.</dd>
</dl>

### *Animate sun*

Animate the sunlight lamp on a semicircular path around the scene.

<dl>
  <dt>Animation range</dt>
  <dd>Start and end frames of sun animation.</dd>

  <dt>Randomize position</dt>
  <dd>Randomize the sun position for each frame if enabled.</dd>

  <dt>North direction</dt>
  <dd>Set north axis direction, zenith is always pointing in +Z direction.</dd>
</dl>

## Data generation panel

This group of tools provides functionalities to generate the synthetic images and the additional data necessary for the reconstruction execution and evaluation.

<dl>
  <dt>Motion blur</dt>
  <dd>Introduces motion blur on random frames when enabled. The probability with which it is applied and the shutter time are customizable.<br>
    &nbsp; &nbsp; <i>Probability</i> — Percentage of frames that will present motion blur.<br>
    &nbsp; &nbsp; <i>Shutter</i> — Time taken (in frames) between shutter open and close.
  </dd>

  <dt>Depth of Field</dt>
  <dd>Enables depth of field. Automatically sets the focus to the first intersection between camera look-at vector and objects in the scene when enabled.</dd>

  <dt>Shadows</dt>
  <dd>Enables shadows during rendering. When disabled, the shadows are disabled for each object in the scene.</dd>
</dl>

### *Render dataset*

Start the rendering process, generates both images and CSV files. Sets EXIF metadata if the format supports it. Furthermore, it saves CSV files containing information about the scene setup `scene.csv` and camera positioning `cameras.csv`.

<dl>
  <dt>File format</dt>
  <dd>Output format for image rendering; one between JPEG, PNG, BMP, AVI. It is also possible to choose color profile, compression, and quality. Keep in mind that only JPEG and PNG support EXIF metadata.</dd>

  <dt>Overwrite</dt>
  <dd>Overwrite existing files when enabled.</dd>
</dl>

> NOTE: Find further details on the generated data format in [Data generation details](Data-generation-output).

### *Export ground truth geometry*

Export the geometry ground truth as a Wavefront OBJ file. The export process applies the mesh modifiers and also export the materials file.

<dl>
  <dt>Export type</dt>
  <dd>Choice between whole scene export (ignores objects which are part of the `SfM_Environment` collection) or selected object export.</dd>

  <dt>Export folder</dt>
  <dd>Defines the folder where to save the exported files.</dd>
</dl>

## Pipelines execution and evaluation panel

<dl>
  <dt>Reconstruction workspace</dt>
  <dd>Defines the path to the 3D reconstruction workspace folder.</dd>
</dl>

### *Run reconstruction*

Run the selected 3D reconstruction pipeline, shows only pipelines that are configured in [Add-on preferences](#Add-on-preferences). Exports reconstruction result in a subfolder of the workspace named after the reconstruction pipeline.

> NOTE: It is also possible to run the reconstruction without making use of the add-on interface. The *Import reconstruction* feature allows importing a reconstruction result disregarding the execution method.

### *Import reconstruction*

Import a 3D reconstruction file. Currently supported file formats are: [N-View Match (NVM)](http://ccwu.me/vsfm/doc.html#nvm) and [Bundle (out)](https://www.cs.cornell.edu/~snavely/bundler/bundler-v0.4-manual.html#S6).

> NOTE: Saving the Blender project or performing undo/redo operations after reconstruction import is currently not supported and will possibly lead to errors.

### *Sample geometry ground truth*

Sample a point cloud on the 3D geometry ground truth; this is done automatically on the first reconstruction import. Usually, there is no need to run it again. If the scene is modified after reconstruction import you can resample the ground truth point cloud using this feature.

<dl>
  <dt>Show cameras</dt>
  <dd>Shows the reconstructed camera poses in the 3D view when selected.</dd>

  <dt>Show hidden points</dt>
  <dd>Shows the reconstructed points that are occluded by other objects when selected.</dd>
</dl>

### *Filter selected point cloud*

The imported reconstruction can include points that aren't part of the subject of the reconstruction such as environment objects and background. This feature allows us to easily obtain a filtered version of the reconstructed point cloud that excludes such points.

<dl>
  <dt>Distance treshold</dt>
  <dd>The maximum distance between a point and the geometry ground truth allowed to consider it part of the filtered cloud.</dd>

  <dt>Point cloud display mode</dt>
  <dd>Provides different ways to display the filtered point cloud. Available options are:<br>
    &nbsp; &nbsp; <i>All</i> — Show all the points of the reconstructed cloud.<br>
    &nbsp; &nbsp; <i>Color filter</i> — Show the discarded points in a different color (specified in the <a href="#Add-on-preferences">Add-on preferences</a>).<br>
    &nbsp; &nbsp; <i>Only filtered</i> — Show only the points that are part of the filtered cloud.
  </dd>
</dl>

### *Align selected reconstruction*

A tool to align a reconstructed point cloud to the geometry ground truth. Two alignment methods are available:

<dl>
  <dt>1. Auto</dt>
  <dd>Uses an Iterative Closest Point (ICP) based algorithm to find the best alignment.<br>
    &nbsp; &nbsp; <i>Use filtered point cloud</i> — Uses only the filtered point cloud to find the alignment when selected.<br>
    &nbsp; &nbsp; <i>Custom setup</i> — By default, only 25% of the reconstructed point cloud is used for the alignment process (minimum 10000 points, if less the whole point cloud will be used). The maximum allowed iterations for the algorithm is 1% of the point cloud's size used for registration by default. These parameters are customizable.<br>
    &nbsp; &nbsp; &nbsp; &nbsp; <i>max iterations</i> — Maximum number of iterations allowed for the alignment search.<br>
    &nbsp; &nbsp; &nbsp; &nbsp; <i>point sampling</i> — Percentage of the point cloud to use in ICP. Points are randomly selected on each iteration.
  </dd>
</dl>

> NOTE: The ICP algorithm results strongly depend on the initial alignment between the reconstruction and the ground truth. The algorithm also doesn't take into account scale adjustments. To obtain good results is necessary to perform a first step of manual alignment modifying position, rotation, and scale of the point cloud. Please refer to [Blender's manual](https://docs.blender.org/manual/en/2.80/modeling/meshes/editing/basics/move_rotate_scale.html) for instructions on how to perform such operations.

<dl>
  <dt>2. Matrix</dt>
  <dd>It applies a user-provided 4x4 alignment matrix. This is useful if the alignment matrix is computed using an external tool such as <a href="https://www.danielgm.net/cc/" rel="nofollow">CloudCompare</a> or <a href="http://www.meshlab.net/" rel="nofollow">MeshLab</a>.</dd>
</dl>

### *Evaluate selected reconstruction*

Evaluate the selected reconstruction and export an evaluation report as plain text and CSV files. Both files contain information about point cloud and camera poses evaluation.<br>
The geometry is evaluated computing the euclidean distance between the reconstructed 3D points and the ground truth geometry of virtual 3D models.<br>
The camera poses are evaluated in terms of positioning and orientation differences. The position difference is the euclidean distance between the reconstructed camera pose and the ground truth camera pose. The orientation difference is the angle of the relative rotation transformation that applied to the reconstructed camera will align it to the ground truth camera. Finally, the camera orientation is also evaluated using the non-oriented angle between look-at vectors of each pair of reconstructed and ground truth camera pose. The camera pose evaluation also reports the percentage of cameras/images used by the reconstruction pipeline.<br>
All the evaluation steps report the minimum, maximum, mean and standard deviation values.

> NOTE: For further details about the evaluation process refer to the research article [*Evaluating the performance of structure from motion pipelines*](https://www.mdpi.com/2313-433X/4/8/98).

<dl>
  <dt>Use filtered point cloud</dt>
  <dd>When selected, uses only the filtered point cloud for the evaluation process.</dd>

  <dt>Overwrite evaluation file</dt>
  <dd>When checked, the evaluation files will be overwritten if they already exist.</dd>
</dl>

> NOTE: The output formats are explained in [Reconstruction evaluation output](Reconstruction-evaluation-output).

## Add-on preferences

The preferences of the add-on are accessible from the [preferences window](https://docs.blender.org/manual/en/2.80/editors/preferences/introduction.html) in the Add-on section under `3D Reconstruction: SfM Flow`.

<dl>
  <dt>Log level</dt>
  <dd>Choose the level of messages to be logged to the console.</dd>
</dl>

### *ExifTool*

ExifTool is required to set EXIF metadata on the rendered images, get version 10 or above from the [project website](https://exiftool.org/).

> NOTE: On Windows extract the executable _exiftool(-k).exe_ and rename it to _exiftool.exe_ before configuring the path

<dl>
  <dt>Executable</dt>
  <dd>The path to ExifTool's executable or the command to run it.</dd>
</dl>

### *SfM pipelines*

Some freely available reconstruction pipelines are supported: [COLMAP](https://colmap.github.io/), [OpenMVG](https://github.com/openMVG/openMVG), [Theia](http://theia-sfm.org/), [VisualSFM](http://ccwu.me/vsfm/). For more details refer to page [Reconstruction pipelines](Reconstruction-pipelines).</dd>

<dl>
  <dt>COLMAP folder</dt>
  <dd>Path to the folder containing the executable of <a href="https://colmap.github.io/" rel="nofollow">COLMAP</a> (`COLMAP.bat` on Windows, `colmap` on Linux).</dd>

  <dt>OpenMVG folder</dt>
  <dd>Path to the folder containing the executable of <a href="https://github.com/openMVG/openMVG" rel="nofollow">OpenMVG</a>.</dd>

  <dt>OpenMVG camera db</dt>
  <dd>Path to OpenMVG's sensor width camera database (<a href="https://github.com/openMVG/openMVG/blob/master/src/openMVG/exif/sensor_width_database/sensor_width_camera_database.txt" rel="nofollow">sample file</a>).</dd>

  <dt>Theia folder</dt>
  <dd>Path to the folder containing the executable of <a href="http://theia-sfm.org/" rel="nofollow">Theia</a>.</dd>

  <dt>Theia flags template</dt>
  <dd>Path to Theia's build reconstruction flags file template (<a href="https://github.com/sweeneychris/TheiaSfM/blob/master/applications/build_reconstruction_flags.txt" rel="nofollow">sample file</a>).</dd>

  <dt>VisualSFM folder</dt>
  <dd>Path to the folder containing <a href="http://ccwu.me/vsfm/" rel="nofollow">VisualSFM</a>'s executable.</dd>
</dl>

### *Custom reconstruction pipelines*

This list specifies the user-defined custom reconstruction pipelines. For more details refer to [Reconstruction pipelines](Reconstruction-pipelines).

## Command line execution

This add-on defines some additional command-line arguments to perform operations without starting the Blender's user interface.

### Render from command line

Run project rendering from the command line using the following syntax:

```bash
blender -b PROJECT_FILE -- --sfmflow_render [RENDER_FLAGS] OUTPUT_PATH
```

`PROJECT_FILE` &nbsp; Path to the blend-file to render.

`RENDER_FLAGS` &nbsp; Optional rendering settings, zero or more of:<br><pre>
`--sfmflow_motion_blur`   Enable motion blur, uses probability and shutter set in project.
`--sfmflow_dof`           Enable depth of field.
</pre>

`OUTPUT_PATH` &nbsp; Location where to save the images and CSV files. Start with `//` to specify a path relative to the project file location.

#### Examples

```bash
blender -b project.blend -- --sfmflow_render //rendering/
```
Render _project.blend_ saving images and CSVs in _//rendering/_, path relative to project file location

```bash
blender -b project.blend -- --sfmflow_render --sfmflow_motion_blur //rendering/
```
Render _project.blend_ saving images and CSVs in _//rendering/_, enable motion blur

```bash
blender -b project.blend -- --sfmflow_render --sfmflow_dof //rendering/
```
Render _project.blend_ saving images and CSVs in _//rendering/_, enable depth of field

```bash
blender -b project.blend -- --sfmflow_render --sfmflow_motion_blur --sfmflow_dof //rendering/
```
Render _project.blend_ saving images and CSVs in _//rendering/_, enable motion blur and depth of field

### Export cameras.csv and scene.csv files

Export CSV files of an existing project from the command line using the following syntax:

```bash
blender -b PROJECT_FILE -- --export_csv OUTPUT_PATH
```

`PROJECT_FILE` &nbsp; Path to the blend-file.

`OUTPUT_PATH` &nbsp; Location where to save the CSV files. Start with `//` to specify a path relative to the project file location.

#### Examples

```bash
blender -b project.blend -- --export_csv //csv_files/
```
Export the _scene.csv_ and _cameras.csv_ in _//csv_files/_, path relative to project file location