# KT803_30-34381 Manual

A frame machine for mounting hinges onto profiles with two motors, two screwing units, a revolver, and an X axis.

## Manual Work Page
![KT803](_media/ManualPage.png)

**Manual Work Page:** The page where jobs are loaded manually. By selecting the profile and hinge, operations can be performed at the desired position.

- First, select **Thresholds** and **Profiles**.
- Next, choose the defined hinge under **Hinge Code**.
- Enter the desired position under **Hinge Positions**.
- Set the hinge’s right/left opening under **Right Opening**.

•	After entering all these parameters, press Start and then press the foot pedal to begin. On the first press, the front clamp that the profile rests against engages; on the second press, the centering clamps engage. On the third press, three clamps that hold the profile from the front engage and the drilling motor moves to the position specified in the Hinge Positions section. When drilling is complete, the motor group waits on the right. After drilling, the operator places the hinge and presses the foot pedal again. At this stage the screwing operation is performed. After screwing is finished, the motor group goes to the home position and the process ends.

## Pc Page

![KT803](_media/PcPage.png)

**PC Page:** The operator’s working page.

- After pressing Start, scan the barcode. Once scanned, the job parameters are populated into the fields. The table at the bottom lists the scanned jobs.
- You can reduce the process speed from the **Feedrate Override** section on the left. 

## Remote Help

![KT803](_media/RemoteHelp.png)

**Remote Help:** Use this page to establish a remote connection to receive support from authorized personnel.

## Profiles

![KT803](_media/Profiles.png)

**Profiles:** The page where the profiles to be processed are defined.

- **Profile Code:** Enter the name of the profile to be defined.
- **Hinge Drill Revolver:** Enter the revolver level at which the tool group will perform the operation.
- **Espagnolet Screw No:** There is no espagnolet on KT-803 frame machines.

## Operations

![KT803](_media/Operations.png)

**Operations:** Hinge definitions to be used are created on this page.

- Use **Hinge code** to name the hinge. With **Select macro**, choose right or left opening. Use **Save macro** to save and **Delete macro** to remove.
- **Head and end pos:** 
- **Macro X offset:** ?
- **Select Operation:** Choose the desired operation. There are four options: Hinge Drilling (left motor), Long Screw Drilling (right motor), Long screw (left screwing), and Short screw (right screwing).
- Use **Operation X offset** to set the drilling and screwing positions. Enter measurements taken from the hinge. The first drilling is considered 0, and subsequent measurements taken with a caliper are entered relative to this zero.
- Use **Operation Y offset** to set the revolver level at which the operation will be performed.

## Thresholds

![KT803](_media/Thresholds.png)




## Barcode Reader Settings

![KT803](_media/BarcodeReaderSettings.png)



## Axis Settings

![KT803](_media/AxisSettings.png)

**AXIS SETTINGS:** The SDX1 axis is calibrated using the parameters on this page.

- In the Calibration table, enter the **calibration position** to calibrate the axis. The current value is shown as **Actual position**.
- **Minimum Limit position:** The minimum travel value of the axis.
- **Minimum Limit Enabled:** Enables the minimum travel limit.
- **Maximum Limit position:** The maximum travel value of the axis.
- **Maximum Limit Enabled:** Enables the maximum travel limit.
- **Ground position:** The position where the tool group goes and waits before the operation starts and after it ends.
- **Maximum Velocity:** The maximum speed of the axis.
- **Move Velocity:** The minimum speed at which the axis moves.


## Region and Language

![KT803](_media/RegionandLanguage.png)

**Region and Language:** After selecting the desired language or unit, press Save to store the changes.

## User Settings

![KT803](_media/UserSettings.png)


## Manual Control

![KT803](_media/ManualControl.png)

**Manual Control:** After pressing Activate, press the desired output to toggle it on. Press again to return it to the previous state.

## Parameters

![KT803](_media/Parameters.png)

- **Parameters:** This page contains the offset values for the motors and screwing groups in the tool group.
- **Left Drill Offset:** The first motor of the tool group. Because it is on the far left, this motor is taken as zero.
- **Left-Right Drill Distance:** The distance between the two motors.
- **Left-Head Screw – Left Drill Distance:** The distance between the first motor and the first screwing group.
- **Right Head Screw – Left Drill Distance:** The distance between the first motor and the second screwing group. 


## Revolver

![KT803](_media/Revolver.png)

- This is where the revolver level is adjusted on the Manual Control page. Enter the desired value into the Set Pos parameter and press Set. The revolver then moves to the requested level. The current level is shown as Act.Pos.

## Machine Settings

![KT803](_media/MachineSettings.png)
