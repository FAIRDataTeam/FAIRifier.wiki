### What is FAIR
The FAIRifier is a tool to make messy data FAIR.
FAIR stands for Findable, Accessable, Interoperable, Reusable.
To summarize:
* Findable means the data has clearly described metadata, which makes it possible to find the data with a search engine.
* Accessable means that the accessability of the data is described in the metadata.
* Interoperable means it should be able to connect to other data, for example linked data technology.
* Reusable means that metadata contains specification about who and what can reuse it. 
* For more information about FAIR [click here](https://www.dtls.nl/fair-data/).

### The implementation of FAIR
The infrastructure consists of three core elements. The FAIR search engine, which indexes all the data in the network. 
The FAIR Data Point(FDP), which contains the data every institution should host one or more FDP's. The FAIRifier is meant to convert any data
for a interoperable resource this can be put on a FDP within the FAIRifier.


### The FAIRifier
The FAIRifier is based on Openrefine with the RDF-plugin added. There is an extra option which enables the user
to PUSH their FAIR data to an [FDP(FAIR Data Point)](https://github.com/DTL-FAIRData/FAIRDataPoint).  

The FAIRifier is developed at [The Dutch tech centre for life sciences(DTL)](https://www.dtls.nl/)(the Dutch Tech Centre for life sciences).  
DTL’s mission is to establish an interconnected research infrastructure that enables cross-disciplinary life science research in national 
and international collaboration in a cost-effective manner.