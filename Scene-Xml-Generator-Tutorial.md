The purpose of this class is to provide a way to programmatically generate MuJoCo MJCF models as an XML file using a set of predefined objects.
These objects include:
* Miniature buildings used at AIMotionLab:
  * Hospital
  * SZTAKI building
  * Post office
  * Airport
  * Parking lot
  * Obstacle poles
  * Landing zones

* Vehicles:
  * Simulated
    * Quadcopters:
      * Crazyflie
      * Bumblebee
      * Bumblebee that has a hook hanging with 1 or 2 degrees of freedom
    * Cars:
      * Fleet1Tenth (with or without a 95cm rod sticking out of it vertically)
  * Mocap:
    * Quadcopters:
      * Crazyflie
      * Bumblebee
      * Bumblebee with a mocap hook
    * Cars:
      * Fleet1Tenth (with or without a 95cm rod sticking out of it vertically)

* Payloads for the bumblebee to carry:
  * Rectangular box shape
  * Teardrop shape