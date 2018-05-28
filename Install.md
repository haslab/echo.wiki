# Installation instructions

*Echo* is deployed over the Eclipse (Kepler) Modeling Tools . The following steps assume a fresh installation of Eclipse. 

* Download Eclipse [Modeling Tools (Kepler Service Release 2)](http://www.eclipse.org/downloads/packages/eclipse-modeling-tools/keplersr2) (Kepler);
* Download and install in Eclipse (through the **Help > Install New Software...**) menu the following archives in the given order:
  + [Eclipse OCL 5.0](http://www.eclipse.org/modeling/mdt/downloads/?project=ocl) of the Model Development Tools (MDT) project;
  + [Eclipse QVTd 0.11](http://www.eclipse.org/mmt/downloads/?project=qvtd) of the Model to Model Transformation (MMT) project;
  + [Eclipse ATL 3.5](http://www.eclipse.org/mmt/downloads/?project=atl) of the Model to Model Transformation (MMT) project;
  + [Echo 0.3](http://haslab.github.io/echo/downloads/echo-0.3.1.zip).

For Mac OS users, versions of Java earlier than 7up40 have an issue with the bridge between AWT and SWT that does not allow the embedding of the Alloy Visualizer in Eclipse. This is fixed in posterior releases.