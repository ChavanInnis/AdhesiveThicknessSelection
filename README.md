# AdhesiveThicknessSelection
MatLab App linked to the article C. van Innis and T. Pardoen,. Thickness-dependent selection of adhesive joints. Journal of Adhesion, 100, pp. 1155-1208, 2024. https://doi.org/10.1080/00218464.2023.2294131


Adhesive joint selection tool

MATLAB version: MATLAB R2020a and later

**Objective: depending on the loading configuration, select the adhesive with the best performances. The selection objective is set to be mass minimization.
Thee constraints are involved in the selection: 
	(1) the tensile stress cannot exceed the effective tensile strength of the joint (depends on bulk adhesive strength and fracture toughness)
	(2) the shear stiffness
	(3) the shear strength
For more information about the selection method, see 
C. van Innis and T. Pardoen, Optimum thickness-dependent selection of adhesive joints, submitted to European Journal of Mechanics A/solid.
It is possible to run a selection analysis, but also to add an adhesive to the database.

*****************************************
**Running the selection analysis
1) Introduction - How to? tab: click on Browse and select the AdhesiveDatabase.xlsx file which can be found in the Database folder
   Wait until the lamp becomes green.
2) Go to "input: adhesives": select the adhesives that you want to consider during the analysis
	a) Select the adhesives to consider
		- click on select all if you want to select all of them
		- ctrl + click on the adhesive that you want to consider
	b) Click on ok
	c) Click on Browse to select the folder containing all the csv and txt files containing the adhesive properties ("csv - adhesive properties")
   Wait until the lamp becomes green
3) Go to "input: constraints": you can change the constraints linked to the minimum and maximum adhesive thickness, process, temperature resistance,
   humidity resistance and adherend materials
   If the values are changed, click on apply constraints
4) Go to "input: loading": select the magnitude of the applied forces, joint dimensions, crack length and maximum shear displacement
   If you want to save the selection graph, click on "save as .fig" and enter the name of the figure (with .fig)
   Click on run
   Wait until the lamp becomes green
5) Go to "output: graph" and "output: data":
	- "output: graph" shows the selection chart which represents the maximum possible tensile stress that can be applied on the adhesives 
	   depending on the adhesive thickness. You can zoom in or out by changing the values of x and y above the graph
	- "output: data": a text with explaining the selection is generated. It can be saved as a .txt files by checking the "Write results to 
          txt file" box. Then enter the name of your file (with .txt) in the box and select the folder where to save it.
	- you can restart a new analysis by clicking on the "Restart" button on one of the two tabs. You are then redirected on the "input: 
	  constraints" tab. Run the new analysis by going to the "input: loading" tab.


*****************************************
**Adding an adhesive to the database
Adhesives can be easily added to the database via the "Add adhesive tab"
1) Enter the adhesive name (spaces and special characters are allowed)
2) Enter the adhesive label which is one word allowing to identify the adhesive during the selection (!no space)
3) Check whether your data are your own experimental data or literature data and fill the required fields
4) Data depending on the thickness
	- If you have shear modulus data for several thicknesses, check the box "Shear stiffness depending on thickness"
	- Fill the field "number of entries" (>1) which is the number of lines needed in the table (number of thicknesses for which you have data)
	- Fill the table
5) Adhesive properties !! be careful with architected joints
	- Young's modulus in GPa = bulk adhesive Young's modulus
	- Poisson ratio = bulk adhesive Poisson ratio [-]
	- Shear modulus = bulk adhesive shear modulus (not mandatory if the two previous properties are given or if it depends on thickness)
	- Tensile strength = bulk adhesive tensile strength [MPa]
		!!! for architected joints = tensile strength of the adhesive without the architecture
	- Density = adhesive density
		!!! for architected joints, it is the density of the joint. If you have 33% of cavities it is thus (1-0.33)*density of adhesive
	- Maximum service temperature - if unknow: 80% of glass transition temperature and if both are not known it is set to 300°C
	- Moisture resistance: uncheck if not 
	- Adherend material: specify the adherend material if the adhesive can only be used to bond metal or composites, if both select All
	- Process: select the bonding process after checking - if not done, an error message appears
	- Real boned area: 100% except for architected joints with cavities. if 33% of cavities, enter 67%
6) Select the database file (step 1 of running the analysis) to add the adhesive to the database
7) Select the folder with the csv and txt files containing the joint properties
8) Select the "Add adhesive to the database" button
9) Lamp is green: your adhesive has been added
