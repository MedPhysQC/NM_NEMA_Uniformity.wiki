# QC NM NEMA Uniformity Module

## Summary
This module analyses the uniformity of NM flood images, according to the NEMA-NU1 protocol, section "Intrinsic Flood Field Uniformity".

## Status
Not released.

## Dependencies
### Packages (apt/yum)

None

### Packages (pip)

* pylab
* numpy
* pydicom
* scikit-image
* matplotlib

## Acquisition protocol
Use the factory recommended procedure for uniformity testing. For validation purposes usually between 10-30MCnts is used. Flood calibration images are acquired with 100-200MCnts.

Intrinsic uniformity:   
* Philips/GE: Position "point source" at a distance of least 5x maximum dimension of UFOV. Usually the source consists of a small volume of 20-30MBq Tc-99m in a syringe.   
* Siemens: Use the dedicated point-source holder with supplied cups filled with approx 1.2MBq Tc-99m. Alternatively the auto-QC option can be used that makes use of a Co-57 point source located in the bed.

Extrinsic uniformity:   
Place collimator to be tested on the detector. Position Co-57 sheet source in between the two detectors.

## Selector

### input data
The analysis module expects either a dicom_series of dicom study, depending on the acquisition protocol.
Series:   
* images of all detectors are combined in a multi-frame dicom file (1 instance)
* images of all detectors are stored as separate instances
Study:   
* images of all detectors are stored as separate series within 1 study

### config
Several config.json files for analysis at dicom_series and dicom_study level are provided.

The config describes 3 different actions for the module:

* **acqdatetime** Extracts the correct data/time for the analysed dicom file. Does not take any parameters.
* **header_series** Extracts several tags from the analysed dicom file, that can be used to validate if the correct acquisition protocol has been used. The parameter "info" can be adjusted if more header information is needed.
* **qc_series** The actual image analysis. Parameter "detector_identification" can be used optionally to identify the correct detector. The parameter "perform_dome_correction" enables geometry correction and should only be turned on for Siemens systems.

### meta

The results heavily depend on the acquisition protocol (e.g. MCnts acquired, isotope and manual vs auto-qc). Constraints for Intrinsic and Extrinsic uniformity should be chosen by the user.

### rules
PatientName, Modality, StationName, StudyDescription and/or SeriesDescription

## Analysis
### Integral Uniformity (IU)
### Differential Uniformity (DU)

## Results
<FIXME!>