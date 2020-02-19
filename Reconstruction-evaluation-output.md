
The 3D reconstruction process evaluates both the point cloud and the camera poses. The evaluation generates a couple of files a Comma-separated values (CSV) file and a plain text one; both report the same information but in different formats.

> NOTE: For further details on the evaluation process, refer to the research article [*Evaluating the performance of structure from motion pipelines*](https://www.mdpi.com/2313-433X/4/8/98).

## sfmflow_evaluation.csv

This CSV file contains the results of the 3D reconstruction evaluation. Here below are define the fields.

General infos:

- *unit_system* &nbsp;—&nbsp; `string`&nbsp; reference measurement system unit.
- *length_unit* &nbsp;—&nbsp; `string`&nbsp; unit for length measures.
- *name* &nbsp;—&nbsp; `string`&nbsp; name of the evaluated reconstruction.
- *name_internal* &nbsp;—&nbsp; `string`&nbsp; internal name of the evaluated reconstruction.
- *project_name* &nbsp;—&nbsp; `string`&nbsp; name of the .blend project.

Point cloud evaluation:

- *pc_dist_mean* &nbsp;—&nbsp; `float`&nbsp; mean euclidean distance of the point cloud from the ground truth.
- *pc_dist_std* &nbsp;—&nbsp; `float`&nbsp; point cloud distance standard deviation.
- *pc_dist_min* &nbsp;—&nbsp; `float`&nbsp; minimum distance between point cloud and ground truth.
- *pc_dist_max* &nbsp;—&nbsp; `float`&nbsp; maximum distance between point cloud and ground truth.
- *pc_used_filtered_cloud* &nbsp;—&nbsp; `boolean`&nbsp; `True` if the evaluate point cloud is the filtered one, `False` otherwise.
- *pc_filter_threshold* &nbsp;—&nbsp; `float`&nbsp; point cloud filter threshold, the maximum allowed distance between points and ground truth to keep it in the filtered cloud.
- *pc_full_cloud_size* &nbsp;—&nbsp; `integer`&nbsp; number of points in the full cloud.
- *pc_used_cloud_size* &nbsp;—&nbsp; `integer`&nbsp; number of points of the cloud used in the evaluation.
- *pc_used_cloud_size_percent* &nbsp;—&nbsp; `float`&nbsp; pergentage (range 0-1) of used points for evaluation.
- *pc_discarded_points* &nbsp;—&nbsp; `integer`&nbsp; number of points discarded.

Camera poses evaluation:

- *cam_pos_mean* &nbsp;—&nbsp; `float`&nbsp; mean camera position difference, the mean euclidean distances between camera positions.
- *cam_pos_std* &nbsp;—&nbsp; `float`&nbsp; camera position difference standard deviation.
- *cam_pos_min* &nbsp;—&nbsp; `float`&nbsp; minimum camera position difference.
- *cam_pos_max* &nbsp;—&nbsp; `float`&nbsp; maximum camera position difference.
- *cam_lookat_mean* &nbsp;—&nbsp; `float`&nbsp; mean difference angle between camera look-at directions.
- *cam_lookat_std* &nbsp;—&nbsp; `float`&nbsp; look-at difference standard deviation.
- *cam_lookat_min* &nbsp;—&nbsp; `float`&nbsp; minimum camera look-at direction difference.
- *cam_lookat_max* &nbsp;—&nbsp; `float`&nbsp; maximum camera look-at direction difference.
- *cam_rot_mean* &nbsp;—&nbsp; `float`&nbsp; mean camera rotation difference.
- *cam_rot_std* &nbsp;—&nbsp; `float`&nbsp; camera rotation difference standard deviation.
- *cam_rot_min* &nbsp;—&nbsp; `float`&nbsp; minimum camera rotation difference.
- *cam_rot_max* &nbsp;—&nbsp; `float`&nbsp; maximum camera rotation difference.
- *cam_camera_count* &nbsp;—&nbsp; `integer`&nbsp; number of ground truth camera poses.
- *cam_reconstructed_camera_count* &nbsp;—&nbsp; `integer`&nbsp; number of reconstructed camera poses.
- *cam_reconstructed_camera_percent* &nbsp;—&nbsp; `float`&nbsp; percentage (range 0-1) of reconstructed camera poses.

## sfmflow_evaluation.txt

This plain text file reports the same evaluation information as the CSV one but in a more human-readable format.

**Example:**

```txt
Project: Project.blend
Evaluation of Reconstruction model 'My3D' (internal name 'recon_0')
Scene measurement system: METRIC
Scene length unit: METERS
Point cloud evaluation:
   used filtered point cloud: True
   filter threshold: 1.000
   full cloud size: 9384
   evaluated cloud size: 7691 (82.0%)
   discarded points count: 1693
   distance mean: 0.063m
   distance standard deviation: 0.082m
   distance min: 0.002m
   distance max: 1.066m
Camera poses evaluation:
   cameras count: 100
   reconstructed camera count: 83 (83.0%)
   distance mean: 0.635m
   distance standard deviation: 0.154m
   distance min: 0.205m
   distance max: 0.903m
   rotation difference mean: 0.641°
   rotation difference standard deviation: 0.036°
   rotation difference min: 0.475°
   rotation difference max: 0.774°
   look-at direction difference mean: 0.538°
   look-at direction difference standard deviation: 0.117°
   look-at direction difference min: 0.191°
   look-at direction difference max: 0.738°
```