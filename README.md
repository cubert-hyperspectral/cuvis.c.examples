<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cubert-hyperspectral/cuvis.sdk/main/branding/logo/banner_dark.png">
  <img alt="Cubert banner" src="https://raw.githubusercontent.com/cubert-hyperspectral/cuvis.sdk/main/branding/logo/banner.png">
</picture>

# cuvis.c.examples

## Building the examples
To get the exampels running, first set up a project directory, clone this git repository and initialize its submodule(s).

```
git submodule update --init
```

Then, you need to install the Cuvis C SDK (see [here](https://cloud.cubert-gmbh.de/s/qpxkyWkycrmBK9m)), as explained for the C landing page [here](https://github.com/cubert-hyperspectral/cuvis.c).

Then use CMake (see https://cmake.org/download/) to configure and generate the Visual Studio project. You can configure either base directory (including all directoreis) or a single example using its respective directory.
CMake will require you to locate the Cuvis C SDK (this should be found automatically, if the Cuvis C SDK is properly installed). 

For running some of the examples, you have to use sample data (provided [here](https://cloud.cubert-gmbh.de/s/SDKSampleData)). Place the sample data in the `SDK_Training_Example_Data/` folder of this repository.

## Inventory

### Example_1_Take_Snapshot
Setup camera and record measurements via looping software trigger, aka 
"single shot mode" or "software mode".

### Example_2_Load_Measurement
Load measurement from disk and print the value (count) for all available channels (wavelength) for one specific pixel.

### Example_3_Reprocess
Load measurement as well as references (dark, white, distance) from disk and reprocess the measurement to reflectance.

### Example_4_Exporters
Load measurement from disk and save to different file formats.

### Example_5_Record_Video
Setup camera and record measurements via internal clock triggering, aka "video mode". In this example the `cuvis.Worker` is used to make use of multithreading (`cuvis_worker_create`).

### Example_6_Reference_Spectra
Load measurement from disk and reprocess to reflectance with a target spectrum and with a white spectrum.

### Example_7_Record_Video_From_SessionFile
Set up a virtual camera based on a pre-recorded session file to simulate actual camera behaviour.

### Example_8_Change_Distance
Load measurement from disk and reprocess to a new given distance.
