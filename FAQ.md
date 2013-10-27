# Frequently-asked Questions

#### I have created a dynamic XMI instance from an Ecore metamodel but *Echo* is not able to load it
When creating a dynamic XMI instance in Eclipse from an Ecore resource, its *schemaLocation* is assigned with a relative path. *Echo* requires that an absolute path (starting in the workspace) is assigned to *schemaLocation*.