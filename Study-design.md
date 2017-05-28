The study design is a bundle of information that is used to define a specific type of investigation. It provides answers to the following questions. What material is suitable for this type of investigation? Which assays are carried out? What kinds of data are collected? Therefore, a detailed study design lies at the heart of every extension.

[[/Graphs_FrCranMetr/StudyDesign.jpg]]

### Protocol
According to the OBI ontology, a protocol is defined as follows:
>“A plan specification which has sufficient level of detail and quantitative information to communicate it between investigation agents, so that different investigation agents will reliably be able to independently reproduce the process.”

In case of FrUVLamp, the internal report on the examination of skulls from the Alexander-Ecker-Collection due to repatriation claims is regarded as protocol since this document contains sufficient information on what UV lamps were used in which setting to reliably reproduce the data collection process.

### Assay specifications
In the OBI ontology, assays are understood as the smallest units of scientific analysis. Thus, taking photos of skulls under short and long wave UV light is regarded as carrying out assays. In fact, assays are part of the study design execution and not part of the study design. The study design just contains several instances of the class 'Investigation assay specification’.

The assay specifications contain detailed information oh what type of UV lamp was used for short and long wave UV light photography in a specific setting (filters, wave lenght etc.).

### Specimen collection objectives
In general, a specimen collection objective just advises the researcher to obtain material which is a potential input for the respective assay, i. e. a potential specimen (see [data collection](https://github.com/RDFBones/UVLightPhotography/wiki/Data-collection)). Thus, it does not define a specific specimen collection procedure. On the contrary, there may be several different specimen collection procedures which may satisfy the same specimen collection objective.

But what exactly is a "potential specimen"? In case of FrUVLamp, each skeletal element can be examined under UV light. Since the Alexander-Ecker-Collection is mostly a collection of human skulls, the potentail specimens are mostly human skulls. See [specimen collection](https://github.com/RDFBones/UVLightPhotography/wiki/Specimen-collection) for further information.

### Skeletal material requirements
While the restrictions on the input of the specimen collection process determine which skeletal elements are potential specimen, the skeletal material requirements specify in which state the skeletal elements should be preserved. In the [skeletal inventories](https://github.com/RDFBones/RDFBones-O/wiki/Skeletal-inventories), two kinds of states of skeletal elements are recorded: completeness in two states and taphonomic state. For example, the _ValueSpecification.FrCranMetr.GOL_ has the label _'partly present'_. Hence, the skeletal elements that are potential specimen should be _'partly present'_ - complete material is not required since the researcher can also decipher labels on partly present skulls and hence take photos of them under UV light. See [specimen collection](https://github.com/RDFBones/UVLightPhotography/wiki/Specimen-collection) for further information.

### Specification of generated data
In a FrUVLamp investigation, two types of data are generated: _VisualDatum.LongWaveUV_ and _VisualDatum.ShortWaveUV_. The instances of these classes relate to instances of bibo:image, i.e. UVLightImage to be specific.