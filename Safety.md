WARNING: HIGH RISK PHYSICAL & ELECTRICAL HAZARDS
This project involves mechanical fabrication using heavy power tools and high-power dynamic electronics. Mishandling equipment can result in severe personal injury, lacerations, hearing damage, or electrical failure. Read and understand this safety profile completely before operating any machinery.

Mechanical Fabrication & Cutting Safety
Constructing the chassis requires modifying raw stock using a high-speed Miter Saw (for slicing the 2020 Aluminum Extrusions) and a Rotary Tool / Dremel equipped with an abrasive high-speed cutting disc (for deburring or tweaking small hardware components).
Eye Protection (Mandatory): Cutting aluminum extrusions generates hot, sharp metal chips that can eject violently. Abrasive Dremel wheels are brittle and can shatter at high RPM, turning fragments into dangerous projectiles. Always wear approved safety glasses.
Hearing Protection: Both the miter saw and rotary cutting operations exceed safe decibel thresholds for hearing health. Wear earplugs or earmuffs during all cutting phases.
Operator Readiness & Competence: Never operate high-speed cutting machinery when fatigued, distracted, or under the influence of medication that impairs reaction time. "Appropriate awakeness" and acute situational awareness are strict prerequisites for operating workshop machinery. Know the exact kickback behavior, guard mechanics, and material clamping requirements of your specific power tools before pulling the trigger.

High-Power Electrical & Vibration Safety
The system uses a 50W Base Shaker driven by a 100W audio power amplifier kit. While low-voltage audio signals pose minimal direct shock hazards under normal use, a 50W transducer can output massive kinetic force and handle significant electrical current.
Mindful Deployment: As long as it is secured within the frame, the shaker poses little inherent danger. However, loose mechanical connections can turn fast-moving components into projectile risks or cause immediate damage to your 3D printed interfaces.
Emergency Shutdown Protocols (Emergency Power Kill): You must map out and memorize your emergency stop paths before initiating a high-frequency sweep profile. If the system begins vibrating violently out of control or experiences catastrophic resonance, kill the energy immediately using one of these paths:
Hardware Kill: Toggle the main physical power switch directly on the amplifier unit, or pull the main AC adapter plug from the wall.
Signal Kill: Unplug the 2ft Aux Cable input directly from the source to instantly drop the driving signal waveform to zero, rendering the shaker inert.
The electronics stack consists of sensitive, open-board components that are not specifically designed to be used in wet environments. Because this project involves fluid experiments, extra care must be taken to when using liquids.

Calibration & Input Limits Reference

<img width="1546" height="800" alt="image" src="https://github.com/user-attachments/assets/1991a9ab-dc54-4f3f-accf-1cbe6b938c90" />

Figure Safety Caption: This system calibration plot demonstrates that (for the empty PLA bath) a target acceleration of 1.0G is achieved at a low input amplitude range between 0.005 and 0.040. Operating the shaker at any input amplitudes higher than this calibrated range poses severe safety risks and can cause immediate mechanical damage to the 3D printed components and structural linkages. Lowering the volume on the amplifier is an option to adjust the input range. Limited testing was done across amplitude ranges. Bath [Z] Amplitudes up to 4.0G were tolerated during testing. However, depending on the total bath mass and runtime, operating at these elevated levels significantly increases the likelihood that hardware parts may loosen or experience shorter part life.
