# Theoretical Aspects of Fuel Cell Efficiency
This section borrows heavily from two sources:   
"The worlds most fuel efficient vehicle" By Santin Et. Al, 2007  
"Fuel Cell Systems Explained- 2nd Edition" By Larminie and Dicks, 2003

## Fuel Cell Efficiency: Definition
From Santin Et. Al
> The cell efficiency is defined as the ratio between energy input and useful energy output. In the case of a fuel cell, it is also the ratio between cell output voltage and the theoretical cell potential [since electrons, ie current is conserved].  
The theoretical cell potential is 1.254V, which corresponds to the LHV of hydrogen (see Section 1.2.3) completely converted into electrical potential. Thus, cell voltage provides a direct image of cell efficiency (Figure 10-6).   

IE we commonly define fuel cell efficiency as eff = FC.Voltage/1.254 Volts * 100%.   
Cell voltage is also commonly referred to as cell potential.   
   
For a more detailed explanation, including how/why 1.254 Volts is the theoretical potential, consult "Fuel Cell Systems Explained - 2nd Ed." Chapter 2, titled "Efficiency and Open Circuit Voltage".

## Fuel Cell Polarization Curve
Because of the relevance of cell voltage, Fuel Cell performance is usually represented in the form of a "Voltage vs. Current" curve, which is known as a polarization curve. As more current is drawn from a cell, the voltage (ie efficiency) of the cell decreases. The cause of these irreversibilities are categorised as Activation losses, Ohmic (resistance) losses, and Concentration losses. From From Santin Et. Al:
>• The activation polarization loss can be attributed to the difference in voltage from the equilibrium that is needed to get the electrochemical reaction going. This loss is associated with sluggish electrode kinetics.  
• Ohmic losses stem from resistance to the ion flow through the MEA and resistance to the electron flow through the stack's electrically conductive components. These resistance losses are proportional to current density.  
• Concentration polarization losses occur when a reactant (hydrogen or oxygen) is more rapidly consumed than supplied.

The characteristics of polarization curves are covered in detail in Larminie & Dicks, Ch. 3 "Operational Fuel Cell Voltages" 

## Minimising losses:
In order to maximise efficiency, we typically run the stack at low currents (relative to its maximum), thus concentration losses aren't particularly relevant. Activation losses can be minimised as follows (Larminie & Dicks 3.4.3):
> • Raising the cell temperature. This fully explains the different shape of the voltage/current density graphs of low- and high-temperature fuel cells illustrated in [3.5]
￼Figures 3.1 and 3.2. For a low-temperature cell, i0 at the cathode will be about 0.1 mA cm−2, whereas for a typical 800◦C cell, it will be about 10 mA cm−2, a 100-fold improvement.  
• Using more effective catalysts. The effect of different metals in the electrode is shown clearly by the figures in Table 3.1.  
• Increasing the roughness of the electrodes. This increases the real surface area of each nominal 1 cm2, and this increases i0.  
• Increasing reactant concentration, for example, using pure O2 instead of air. This works because the catalyst sites are more effectively occupied by reactants. (As we have seen in Chapter 2, this also increases the reversible open circuit voltage.)  
• Increasing the pressure. This is also presumed to work by increasing catalyst site occupancy. (This also increases the reversible open circuit voltage, and so brings a ‘double benefit’.)  

Ohmic Losses can be minimised by (Larminie & Dicks 3.6)
> • The use of electrodes with the highest possible conductivity.  
• Good design and use of appropriate materials for the bipolar plates or cell interconnects.
This issue has already been addressed in Section 1.3.  
• Making the electrolyte as thin as possible. However, this is often difficult, as the
electrolyte sometimes needs to be fairly thick as it is the support onto which the electrodes are built, or it needs to be wide enough to allow a circulating flow of electrolyte. In any case, it must certainly be thick enough to prevent any shorting of one electrode to another through the electrolyte, which implies a certain level of physical robustness.  

## Practical Considerations to minimise Activation and Ohmic Losses
Since many of the parameters listed above are beyond our control when we use a pre-made stack, the methods of reducing activation and ohmic losses are more limited. 
     
The practical considerations for minimising activation losses are as follows:  
• Use air starves to minimise the accumulation of oxide layers on the catalyst (see "Air starve procedure")  
• Protect the catalyst against contamination (See "Contamination")  
• Ensure proper humidification, too much moisture can result in "flooding" which reduces available reaction sites (see "stack humidification")  


Ohmic losses are minimised by:  
• proper humidification of the stack, too little moisture increases the ohmic losses due to poor ion transport (see "Stack humidification")

# Stack Contamination

# Stack Humidification
