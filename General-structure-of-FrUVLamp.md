Taking photos of human skulls under UV light is regarded as an [investigation](https://github.com/RDFBones/RDFBones-O/wiki/Investigations) in the framework of RDFBones because these photos are taken to obtain a clearly defined output, i. e. decipher labels on the skulls which are barely ledgible under normal conditions. Each instance of _Investigation.FrUVLamp_ corresponds to the examination of a single human skull. If a research project aims at analysing the inscriptions on _n_ skulls, the project comprises _n_ investigations.

Each investigation has four sub-processes:

* [Investigation planning](https://github.com/RDFBones/UVLightPhotography/wiki/Investigation-Planning)
* [Investigation execution](https://github.com/RDFBones/UVLightPhotography/wiki/Study-design-execution) (known as study design execution)
* [Drawing a conclusion](https://github.com/RDFBones/UVLightPhotography/wiki/Conclusion)
* Documenting

[[/Graphs_FrCranMetr/GeneralStructure.jpg]]

### Investigation planning
A FrUVLamp investigation always starts with the planning phase. In this phase, researchers agree to carry out a FrUVLamp investigation on a human skull, i.e. take photos of this skull under UV light. They specify why this skull should be examined. For further information see [investigation planning](https://github.com/RDFBones/UVLightPhotography/wiki/Investigation-planning).

### Investigation execution
In the next step, the research plan is executed. First, the relevant skeletal material, i.e. a human skull, is selected from all the skeletal material which is present in an anthropological collection. Afterwards, the assays are carried out, i.e. photos are taken of the selected material. For further information see [investigation execution](https://github.com/RDFBones/UVLightPhotography/wiki/Study-design-execution).

### Drawing a conclusion
Most investigations end with a conclusion which gives an answer to the formulated research question or refers to the tested hypothesis. But in case of FrUVLamp, there is no testable hypothesis and therefore no conclusion. A FrUVLamp investigation is carried out just to obtain photos of skeletal material under UV light. However, there is a class _Conclusion.FrUVLamp_ since the RDFBones software assumes that every investigation has its conclusion. In this way, the GUI (graphical user interface) of the software can adapt generically to each extension. Thus, _Conclusion.FrUVLamp_ is just a dummy-class (see [conclusion](https://github.com/RDFBones/UVLightPhotography/wiki/Conclusion) for a network graph).

### Documenting
The documenting class relates an investigation to published articles or to books or scientific reports about this investigation. For these documents, an instance of one of the subclasses of _bibo:document_ is created which is then referenced by the object property _isMentioned_. See [documents](https://github.com/RDFBones/RDFBones-O/wiki/Documents) for further information. An example documentation may look like that:

[[/Graphs_FrCranMetr/Documenting.jpg]]
