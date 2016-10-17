#Setting up JSDAI Library (JAVA) 
* Download JSDAI-Core jar files.(http://www.jsdai.net/download) 
* Download Xim-Library
* Create a java project (in eclipse) and add the following jars to build path:
  * jsdai-core/out/jsdai_runtime.jar
  * XIM-libRARY/jsdai_xim_full.jar

#JSDAI resources 
*http://www.jsdai.net/support/tutorials/development

#Setting up StepCode(C++) Library
* Clone the Stepcode library from github using
<pre> 
git clone https://github.com/stepcode/stepcode.git stepcode
</pre>
* Create a build directory in the downloaded stepcode folder
<pre>
cd stepcode; mkdir build; cd build
</pre>
* Cmake for the stepcode library to build express schema having automotive_design(ap214e3)
<pre>
cmake .. -DSC_BUILD_SCHEMAS=ap214e3
</pre>
* Make to build the library files.
make -j4
* To build the sample test for reading and writing the input step file p21_read_sdai_<schema_name>. The built program can be found at build/bin/
<pre>
make p21read_sdai_ap214e3
</pre>
*Step file samples for few express schemas can be found in stepcode/data/<schema_name>/

#Installing and running OntoStep plugin in Protege
* Download protege 4.1 (http://protege.stanford.edu/download/protege/4.1/installanywhere/Web_Installers/)
* Download OntoStep Plugin -1.0.0-beta1 (https://sourceforge.net/projects/osexpress/files/ontostep/)
* Copy the ontostep-plugin-1.0.0-beta1.jar to Protege4.1/Contents/plugins
* Launch Protege 4.1
* Import express Schema (Part11 file). ap214 can be found in the OntoStep Plugin downloaded folder.
* Save this created ontology.
* Import any step file (Part 21 file) with automotive_Design schema.
* To visualize the ontology use owlViz.

##Installing owlViz
* Download executable packages and install grapviz (http://www.graphviz.org/Download_source.php)
* Launch protege. 
* From menu toolbar goto Tabs menu, and select OWLViz.
* On clicking it would give some error. This is because we haven't associated graphviz with owlviz.
* Ignore the errors and go to Global -> preferences 
![](https://github.com/abhishek-jain11/Karma-CAD/blob/master/Screen%20Shot%202016-09-28%20at%2012.38.21%20PM.png)

##Increasing working memory of Protege to open large ontologies
Using protege 5.0 for opening the ontologies built using protege 4.1 (MAC)
*Right click protege, show package contents.
*Modify contents/info.plist
![](https://github.com/abhishek-jain11/Karma-CAD/blob/master/Wiki%20Images/Screen%20Shot%202016-10-05%20at%201.46.51%20PM.png)