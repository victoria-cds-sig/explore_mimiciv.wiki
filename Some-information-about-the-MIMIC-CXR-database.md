A paper describing the database can be found [here](https://www.nature.com/articles/s41597-019-0322-0).

Database descriptions on PhysioNet: [MIMIC-CXR](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&ved=2ahUKEwii2ZvIipjtAhVHwzgGHYjhBu0QFjAAegQIBBAC&url=https%3A%2F%2Fphysionet.org%2Fcontent%2Fmimic-cxr%2F&usg=AOvVaw1x9EiGHlPHEt8ohe_r27q7) and [MIMIC-CXR-JPG](https://physionet.org/content/mimic-cxr-jpg/2.0.0/).

GitHub repo: 

**Dataset structure:**
* 65,379 patients admitted to ED
* 227,835 imaging studies + semi-structured free-text reports
* 377,110 images (67% frontal and 33% lateral views)

**Identifiers:**
* `subject_id` for patients; links to CORE.PATIENTS on `subject_id`
* `study_id` for reports
* `dicom_id` for images

Each patient can have 1 or more associated radiological studies. 

Each study folder contains 1 or more images and 1 free-text report. Associated meta-data includes patient ID, study ID, date and time of the study, and the examination name.

Reports have a maximum of two segments: an optional addendum, and the body of the report. According to the authors, headers, administrative and clinical information were removed.
