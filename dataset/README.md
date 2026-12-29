# Hand-Annotated Dataset

Manually annotated by Xianshen Hu, frame by frame, for the Sim-to-Real
track-object detection project.

## Contents

- `yolo/` — YOLO format export (CVAT job 4535548): `obj.names`,
  `obj.data`, `train.txt`, and 200 label files in `obj_train_data/`
  (A001–A200).
- `cvat_image_1.1/annotations.xml` — CVAT image 1.1 format export of
  the same job.

## Statistics

- 200 annotated frames
- 233 bounding boxes in total
- Classes (`obj.names`): `brake_marker` (6 boxes), `race_car`
  (227 boxes), `track_marker` (0 boxes in this export)
- Annotation images themselves are not included in this repository;
  only the label files are published here.

Both formats describe the same annotations; box counts match between
the YOLO label files and the CVAT XML.
