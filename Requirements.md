
* Enable adaptive measurements in the face of changing experimental conditions
* Seamlessly connect sensors and instruments into EarthCube
* Conduct an analysis of streaming data
* Couple real-time data streams with workflows and models
* Inexpensive, easy to maintain
* Be easily configured, deployed and accessed by small geosciences research teams from a diverse array of sensor systems.
  * configured via a web interface
  * configurable structured database
* Be free, open source and easily deployable on cloud infrastructure.
  * deploy on an Amazon Web Services Micro Instance
  * not be tied to a particular cloud service provider
     * test on other providers (NSF’s XSEDE/Jetstream, etc)
* Use transactions built on RESTful protocols (i.e. via URLs) for data ingest and retrieval.
  * provide simple RESTful implementations of a subset of SWE services
* Connect to existing and developing EarthCube Building Blocks, community archives, registries
and complex scientific workflows as driven by research needs.
* Employ data and metadata formats that adhere to standards, to simplify the user experience and
leverage broader use of the observations.
* Provide a system to archive, navigate and distribute non real-time data streams via the internet
  * Efficient discovery, access and processing of observations
* Standard interfaces to sensor data to minimize custom software
* Adhere to common data and metadata formats that adhere to standards
* employ additional community-accepted standard services for data
* allow users to communicate data specifications between system components
* register data products with EarthCube community data catalogs such as CINERGI
* facilitate interoperability with other community resources
* use the CHORDS portal template to create a new server
  * then login
  * define what instruments will be streaming in data and where those instruments are located
  * configures what variables are being measured
  * write a few lines of code to send data points via URLs
* dynamically create a SensorML description for each instrument
  * which describes the instrument
* data instantly available for download and distribution in a variety of formats - XML, JSON and Comma Separated Value (CSV)
* measurements automatically tagged with metadata describing the position and type of everything measured
* Visualization of the time series data via a web browser
* Implement basic security
  * allow each end-user to set level of restriction of data access
* Dashboard with a quick overview
  * easy to tell if data not coming in
  * Detect faulty sensors via realtime alerts
* viewable on a variety of mobile devices and screen geometries 


