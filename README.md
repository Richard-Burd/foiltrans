## FoilTrans

This is the original version created by Bjornar Svingen (bjornar.svingen@ktv.no)  according to internet lore.  This is posted here for posterity since the original disappeared from the internet circa 2018.

Download the contents of the **FoilTrans** folder onto your Windows PC and follow the original instructions to download.  

Here is how Richard Burd used to use [XFLR5](https://www.xflr5.tech/xflr5.htm) and FoilTrans to import airfoils into X-Plane.  This workflow was tested in November of 2025 with the latest versions of everything: Windows11, [XFLR5](https://www.xflr5.tech/xflr5.htm) v.6.61, the original Foiltrans, and X-Plane12/Airfoilmaker-12.  NOTE: In [XFLR5](https://www.xflr5.tech/xflr5.htm), you can import or create your own original airfoil geometry.

![instructions](https://raw.githubusercontent.com/Richard-Burd/foiltrans/refs/heads/main/Airfoil%20Design%20and%20Transfer%20Process.jpg)

Once you have your `.afl` (airfoil files made in Airfoilmaker) you will need to create an ‘airfoil & planform study’ like the one I created below in order to advance into X-Plane’s Planemaker program.  This flying wing has 2 airfoils, one at the root of the wing, and the other at the tip.  Each airfoil <b>requires 2 `.afl` airfoil files to be generated in X-Plane’s Airfoilmaker program.</b> The first file is the maximum Reynolds number representing the airfoil’s performance at (or just under) the aircraft’s anticipated maximum speed.  The second is the minimum Reynolds number representing the airfoil’s performance at or just above) the aircraft’s anticipated minimum speed. This later number should be close to the stall speed.  X-Plane uses interpolation and extrapolation to predict stall speeds at various true airspeed (TAS) values and other parameters.  Our model has the following airfoil files created in Airfoilmaker:

- `BAF01.553.000.afl` (wing tip near max speed)
- `BAF01.206.563.afl` (wing tip near min speed)
- `BAF02.1.006.729.afl` (wing root near max speed)
- `BAF02.377.523.afl` (wing root near min speed)


NOTE: the numbers in these files represent the actual Reynolds numbers themselves. It is important to understand that <b>Reynolds numbers increase as the airfoil’s physical size increase</b> so in this way, my ‘Burd Airfoil’ Number-1 (BAF01) defines the airfoil’s <i>shape</i> but not its size.  Reynolds numbers are a function of the airfoil's chord length, its true airspeed, and the density and dynamic viscosity of the surrounding air.

The diagram below shows only 2 airfoils for a single wing, but in reality, wings can have many more intermediate airfoils to define the shape of the wing profile along the wing’s span.

The red dimensions are needed to produce the airframe in X-Plane’s Planemaker program.  Note that the wing elements (mainplane and vertical stabilizer) are measured from the airfoil’s maximum thickness point, and not the leading and trailing edges. In the diagram below, leading and trailing edges are measured by the blue dimensions for context only, but Planemaker doesn’t use these. In Planemaker you will also input the angles of incidence such as the 7.03° of washout shown in the lower right hand side of the drawing.  

You will note that the vertical stabilizer doesn’t have a custom airfoil.  This is because I use a generic airfoil for small aircraft already built into Planemaker for this model because the precise geometry for this particular stabilizer is not that important.  The reasons for this are beyond the scope of this write-up. If you are an aerodynamics novice, you won’t want to cut corners like this, so I would recommend including an accurate model for any vertical (or horizontal) stabilizers present in the design, and not just the mainplane. 



![airfoil-&-planform-study](https://raw.githubusercontent.com/Richard-Burd/foiltrans/refs/heads/main/airfoil-and-planform-study.jpg)

## Update (A Better Way to Make Airfoils)

Peter Sharpe has created something called [NeuralFoil](https://github.com/peterdsharpe/NeuralFoil) which is an updated alternative to using FoilTrans.  You can read the praises about it [here](https://forums.x-plane.org/files/file/95210-neuralfoil-based-afl-generator-and-default-x-plane-airfoils/)  In this new work flow you would:
1. draw an airfoil in XFLR5 and export it as a `.dat` file
2. import the `.dat` file into NeuralFoil and generate the aerodynamic polars at specified Reynolds numbers and angles of attack
3. Convert aerodynamic data into the X-Plane `.afl` format
4. Import the `.afl` file into PlaneMaker and assign it to your aircraft, then export it as a `.acf` file
5. Test fly your new aircraft in X-Plane
