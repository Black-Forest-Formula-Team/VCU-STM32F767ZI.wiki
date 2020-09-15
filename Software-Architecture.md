Class diagram with classes organized in layers (open image in new tab to view at full size):

![class diagram](./docs/class-diagram/20200409_E_SA_Class_Diagram.svg)

As of now (15.20.2020) the last two layers (device layer, control system layer) may need change since we utilize data ingestion with a double buffering approach. This means all sensor data is stored in one place and thus the state of devices are not stored in the device classes. However, device classes can be used to abstract the data access and operations on the device to modify the state residing on the double buffers.