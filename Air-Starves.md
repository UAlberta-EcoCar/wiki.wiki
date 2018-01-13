![Test data](https://github.com/UAlberta-EcoCar/wiki/wiki/images/FC_Ballard_1020_pol_curves.png)  
This photo shows the performance of our 46 cell Ballard 1020ACS. June 7 2016 was the last day of testing in Edmonton before the stacked was shipped to London for SEME. July 1 shows the reduced performance of the stack when it arrived (due to oxide accumulation), however an air starve later that day restored the performance completely. All of the above data can be found in the FC data logs folders.

#  Introduction #
Air starves are a method of reversing some efficiency loss due to oxide build-up on the catalyst layer. 
A detailed treatment of Air starve theory can be found in section 8.6 of Ballard MAN5100319, the reader is encouraged to read this before continuing. The result of this theory is that while a fuel starvation can cause rapid, irreparable damage to the stack by (See Section 7.7 of Ballard MAN5100319),  the stack cannot be damaged by "over air-starving" (however watch out that the stack temperature doesn't become excessive ie 70 deg c). Air starves are especially useful/effective when the stack has been in storage/un-used for many days. Generally, air starves might be completed every 1-2 days during periods of testing, and before each race (when possible) at competition. This section will outline a basic procedure for an air starve using power resistors (the load bank).


# Length of Air Starve #

The basic idea of an air starve is to cut off air from the stack, and then draw as much current as possible, pulling the stack down to <0.08 V/Cell for an extended period. Ballard MAN5100319 recommends drawing 15 Amps at ~ 0 V/cell, however the procedure described in the manual is for a different slightly scenario (power electronics and unrestricted air flow). Since the power resistors can only draw small amounts at current at low voltages (I=V/R), it was found that a longer air starve (~ 1-2 minutes) coupled with restricted airflow obtained a demonstrably better result than 15-20 seconds.

# Procedure # 
1. Connect load-bank (power resistors or power electronics) to fuel cell
2. Run stack for a period of time, to ensure the membrane is normally hydrated and system is working normally. Do a current sweep (low current -> max current) to obtain pre-test data for comparison if desired.
3. In the FCC code (or using a special mode), disable low voltage alarm in FC code while leaving other alarms turned on. Disable the fans outputs (turn off fans completely)

4. Once system is configured, start FCC. Since it was running previously, it should enter immediately to state 6 (run mode).
5. Seal air openings with whatever means available, cover openings tightly panels, or plug with rags, towels, plastic bags etc. 
6. Once in run mode and sealed, turn on enough resistors such that current is maintained at ~ 20 A. Turn on more resistors as the voltage decreases, eventually all resistors will be active/connected.
7. Let the voltage continue to drop for the next ~ 1.5 minutes. Monitor stack data live, watch for alarms and ensure the cell voltage is reaching <0.1 V/cell for prolonged periods. 
8. Hit the E-stop button, turn off the system. Disconnect/de-activate all the resistors on the load bank. The caps are now completely discharged, and a cap-charge cycle is required. Re-enable voltage alarms and fans in the code, and re-flash the controller.
9. Once the system is configured for normal operation, re-start the system and charge the caps. Using the load bank, do a current sweep (low current -> max current) to obtain post-test data for comparison if desired.

