
The image rendering process of the add-on is a customized version of the default Blender render operator. SfM FLow sets additional [EXIF metadata](#EXIF-metadata) on the images and exports two CSV files: [scene.csv](#scenecsv) and [cameras.csv](#camerascsv). Here below are described the content and format of these files.

## EXIF metadata

When rendering JPEG or PNG files the following EXIF metadata will be set on each one:

- *FocalLength* &nbsp;—&nbsp; focal length in millimeters.
- *FocalLengthIn35mmFormat* &nbsp;—&nbsp; 35mm equivalent focal length in millimeters.
- *Model* &nbsp;—&nbsp; camera model, `blenderXX` where `XX` is replaced by the camera's sensor width.
- *FocalPlaneXResolution* &nbsp;—&nbsp; original image width.
- *FocalPlaneYResolution* &nbsp;—&nbsp; original image height.
- *ExifImageWidth* &nbsp;—&nbsp; rendered image width.
- *ExifImageHeight* &nbsp;—&nbsp; rendered image height.
- *ExifVersion* &nbsp;—&nbsp; EXIF metadata version, always `2.30`.

## scene.csv

This file contains infos about the 3D scene setup.

- *scene_name* &nbsp;—&nbsp; `string`,&nbsp; name of the scene.
- *images_count* &nbsp;—&nbsp; `integer`,&nbsp; number of images rendered.
- *unit_system* &nbsp;—&nbsp; `string`,&nbsp; reference measurement system unit.
- *unit_length* &nbsp;—&nbsp; `string`,&nbsp; unit for length measures.
- *scene_center_x* &nbsp;—&nbsp; `float`,&nbsp; scene's X coordinate center.
- *scene_center_y* &nbsp;—&nbsp; `float`,&nbsp; scene's Y coordinate center.
- *scene_center_z* &nbsp;—&nbsp; `float`,&nbsp; scene's Z coordinate center.
- *scene_ground_center_x* &nbsp;—&nbsp; `float`,&nbsp; scene's ground X coordinate center.
- *scene_ground_center_y* &nbsp;—&nbsp; `float`,&nbsp; scene's ground Y coordinate center.
- *scene_ground_center_z* &nbsp;—&nbsp; `float`,&nbsp; scene's ground Z coordinate center.
- *scene_width* &nbsp;—&nbsp; `float`,&nbsp; scene's width, size on the X axis.
- *scene_depth* &nbsp;—&nbsp; `float`,&nbsp; scene's width, size on the Z axis.
- *scene_height* &nbsp;—&nbsp; `float`,&nbsp; scene's width, size on the Y axis.
- *mean_cam_dist_center* &nbsp;—&nbsp; `float`,&nbsp; mean distance of the camera form the scene center (*scene_center_XX* coords).
- *mean_cam_dist_obj* &nbsp;—&nbsp; `float`,&nbsp; mean distance of the camera form the portrayed objects. It's the mean distance between the camera position and the first intersection with an object along the look-at vector.
- *mean_cam_height* &nbsp;—&nbsp; `float`,&nbsp; mean distance of the camera Y coordinate and the scene ground Y coordinate.

## cameras.csv

This file contains information about the camera pose for each rendered image. If a sunlight lamp is present the file also includes sun's azimuth and inclination.

- *image_number* &nbsp;—&nbsp; `integer`,&nbsp; frame number, same as image filename without extension.
- *position_x* &nbsp;—&nbsp; `float`,&nbsp; camera position, X coordinate.
- *position_y* &nbsp;—&nbsp; `float`,&nbsp; camera position, Y coordinate.
- *position_z* &nbsp;—&nbsp; `float`,&nbsp; camera position, Z coordinate.
- *rotation_w* &nbsp;—&nbsp; `float`,&nbsp; camera rotation quaternion W.
- *rotation_x* &nbsp;—&nbsp; `float`,&nbsp; camera rotation quaternion X.
- *rotation_y* &nbsp;—&nbsp; `float`,&nbsp; camera rotation quaternion Y.
- *rotation_z* &nbsp;—&nbsp; `float`,&nbsp; camera rotation quaternion Z.
- *lookat_x* &nbsp;—&nbsp; `float`,&nbsp; camera look-at direction X.
- *lookat_y* &nbsp;—&nbsp; `float`,&nbsp; camera look-at direction Y.
- *lookat_z* &nbsp;—&nbsp; `float`,&nbsp; camera look-at direction Z.
- *depth_of_field* &nbsp;—&nbsp; `boolean`,&nbsp; `True` if the image is rendered with depth of field enabled, `False` otherwise.
- *motion_blur* &nbsp;—&nbsp; `boolean`,&nbsp; `True` if the image is rendered with motion blur enabled, `False` otherwise.
- *sun_azimuth* &nbsp;—&nbsp; `float (radians)`,&nbsp; azimuth angle of the sun lamp illuminating the scene.
- *sun_inclination* &nbsp;—&nbsp; `float (radians)`,&nbsp; inclination angle of the sun lamp illuminating the scene.