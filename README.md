# ISV Enterprise

<p align="center">
  <img src="ISVEnterpriseUC.jpg">
</p>

> *Spaceflight as we know it, is based on the century old rocket equation that is the embodiment of the conservation of linear momentum. Current space transportation systems are based on this principle of momentum generation, regardless whether they are chemical, electric, plasma-dynamic, nuclear (fission) or fusion, antimatter, photonic propulsion (relativistic) and photon driven (solar) sails, or exotic Bussard fusion ramjets. Moreover, special relativity puts an upper limit on the speed of any space-vehicle in the form of the velocity of light in vacuum. The only possibility to overcome these severe limitations lies in the finding of novel physical laws that allow constructing propulsion systems based on principles different from classical mechanics (momentum principle). Therefore, there has been a great deal of interest during the last decade in so called breakthrough propulsion physics.* **Walter Dröscher & Jochem Hauser**, 2007.

<BR>
This repo is best viewed in Dark mode: User - Settings - Appearance - Dark default.<BR>
<BR>

Welcome onboard the ISV Enterprise. This project is an attempt to virtually build a starship for an exploratory scientific mission to survey the surface of the known exoplanet [Proxima Centauri b](https://en.wikipedia.org/wiki/Proxima_Centauri_b). Distance: 4.2 ly. Crew complement: 100. The mission will allow most of the crew to be able to return to Earth within their lifetimes except for the more mature crew who might need to sign a waiver and go into cryosleep early. This includes a 1 Earth year time stay at Proxima Centauri b to study the exoplanet and its system and refuel the ship via In Situ Resource Utilisation (ISRU). The starship 3D model has to be theoretically sound and accurate in that it has to comply with current known propulsion physics and engineering rules and be practical to build in real life if this were a real build at a Low Earth Orbit shipyard with an international collaboration between many nations over several decades. To assist in designing the ship, the theoretical groundwork will be done via the <B>Proxima Centauri b Transportation Assessment Study</B> [(PCBTAS)](PCBTAS/PCBTAS.ipynb) Jupyter Notebook following a similar format to the NASA Mars Transportation Assessment Study [(MTAS)](https://www.nasa.gov/wp-content/uploads/2023/09/mtas-study-results-final-april-03-2023-v0007-tagged.pdf). Some educated guesses and interpolation will be allowed as many technologies and resources required for the ship haven't been built or are not available to us yet (such as an ample supply of Helium-3 and antimatter) however the PCBTAS needs to provide enough theoretical guidance to indicate if a ship feature or propulsion system is viable in practice to allow this crewed mission to be successful for the given architecture design and mission parameters. This Open Source project is also an attempt to design and build the most realistic and detailed 3D model of a crewed interstellar starship based on physics and engineering that we know today. 

<BR>

> *And he concluded that what mankind must do to save itself is to launch an enterprise aimed at leaving the earth... The only thing I could say was this: that if I came to the conclusion that this was what mankind needed, if I wanted to  contribute something to save mankind, then I would probably go into nuclear physics, because only through the liberation of atomic energy could we obtain the means which would enable man not only to leave the earth but to leave the solar system.* **Leo Szilard**, 1932.

<BR>

ISV Enterprise will have the following features (items are marked either <I>Negotiable</I> or <I>Compulsory</I>):

- Length Overall (LOA) shall not exceed 890 m. <I>Negotiable</I>

- The ship has to be able to reach a minimum peak velocity during the coast phase of 0.20c (20% the speed of light or approximately 60,000 km/s). <I>Compulsory</I>

- The wet mass of the ship shall not exceed 150,000 tonnes. Some refuelling will be required at the destination via ISRU. <I>Negotiable</I>

- Artificial Gravity (AG) 2x 2-segment rotating hab assembly (180° apart) fully shielded @0.7g @+/-1.5 RPM (279 m floor radius). Two habs are for the bridge/workshops/science labs/medical facilities/gym/mess area/crew quarters etc and the other two habs for the hydroponics and small animals in mini farms such as chickens, fish etc. For this long duration multi decade mission, all crew, animals and plants need clean air, clean water and some fresh food in a low radiation environment. Note that it is still an open research question as to what level of reduced gravity and duration are acceptable to preserve long term the normal physiology of the human body, animals and plants. The crew of the ISV Enterprise will be learning this along the way and gain valuable medical data on how to live long term in interstellar space. Close biomedical monitoring, exercise and medication may be required if there are observable health effects. Unfortunately maintaining 1g AG @1.5 RPM is too mass prohibitive and increasing the rotation frequency increases the risk of coriolis and motion sickness on the crew and animals. However if the medical staff deem that more AG is required there is the option to make small adjustments to the habitat rotation frequency to 1.6 RPM to get an AG @0.8g, or 1.7 RPM @0.9g or 1.8 RPM @1.0g (Earth equivalent gravity) which are still below 2.0 RPM which is considered the threshold where coriolis and motion sickness become very noticeable. <I>Compulsory</I><BR><BR>
<img src="habitatsRPM.gif" width="400"><BR><BR>

- Passive and Active shield systems to mitigate space radiation exposure from Stellar Energetic Particles (SEPs) and Galactic Cosmic Radiation (GCR) for various sections of the ship. Note Spaceship Earth provides adequate Passive shielding for its crew on the surface (with the benefit of one 1/2 geographical shielding) by an atmosphere that is equivalent to 10 m of water and an Active shield system via its geomagnetic field however the ISV Enterprise space radiation shield systems protecting the habitats will need to be more compact requiring less mass and be just as effective in the interstellar space environment away from the partial protection of our Sun's heliosphere. Worse still, the ship's shield systems need to be able to mitigate secondary radiation showers when stopped or making way at 0.2c. Maximum radiation effective dose allowed inside the habitats for the crew and farm animals: 50 µSv/day. Maximum radiation absorbed dose allowed inside the habitats for plants: 100 µGy/day.  <I>Compulsory</I><BR><BR>
<img src="backgroundrad.jpg" width="800"><BR><BR>

- Forward dust shield, the ISV Enterprise uses a forward sacrificial dust shield to protect the spacecraft during its relativistic cruise through the InterStellar Medium (ISM) which is mainly a mixture of neutral atoms, ions, electrons, molecules, dust particles, Galactic Cosmic Rays (GCRs) with a range of very high energies mixed in magnetic fields, most of the gas particles being Hydrogen and Helium. At 0.2c, even microscopic interstellar dust grains or micrometeoroids can carry enough kinetic energy to damage exposed spacecraft systems. Because the ship is moving faster than the velocity dispersion within the ISM, all high energy impacts will be met by surfaces facing the direction of travel except for GCRs which can come from any direction (hence the additional requirement for Passive and Active shield systems). The forward dust shield is therefore designed to absorb, fragment, vaporise, or disperse high-velocity particles before they can strike the main structural parts of the ship. The forward shield is a 130 m diameter, smooth, slightly convex structure mounted ahead of the main spacecraft with a 10 m standoff distance from the forward truss interface. It uses a multi-layer Whipple-style sandwich architecture, with spaced sacrificial plates and energy-dissipating layers to spread impact loads and reduce penetration risk. The shield protects most of the primary spacecraft structure, including the central truss, propulsion systems, cryogenic tanks, microreactors, radiators, docked shuttle, ISRU tug, and other truss-mounted systems.<BR><BR> To keep total ship mass reasonable, the rotating habitats and some outboard habitat support structures are not fully covered by the main forward shield. Instead, these distant rotating assemblies use their own smaller fore and aft dust shields. The shield includes spare replaceable plates stored internally. Inspection drones perform regular surveys for impact damage, and damaged panels can be replaced when required. At the destination system, ISRU-derived materials may also assist with repair or replacement work. Because the spacecraft must rotate for deceleration, the aft section of the ship also requires substantial shielding to provide protection during the braking phase. There also two protected 6 m Ritchey–Chrétien telescopes mounted transversely behind the forward dust shield. Each telescope receives forward field light through a deployable 6.0 m × 8.5 m elliptical siderostat segmented mirror positioned at approximately 45°. The siderostats retract completely behind the shield when not in use via a swing mechanism. The telescopes operate independently or as an approximately 120 m baseline optical/infrared interferometer using a shared precision beam combination system and can be also used as the main laser optical communication link back to Earth. Total mass (excluding central ship truss hardware): 1,000 t+. <I>Compulsory.</I> Early concept (telescopes and retracted siderostats not shown):<BR><BR>
<img src="DustShield.png" width="800"><BR><BR>

- Central truss structure, the central truss is the primary structural backbone of ISV Enterprise, carrying loads between the forward shield, docking systems, midship habitat and tank sections, radiator assemblies, and aft propulsion systems. The truss is divided into three main structural zones.<BR>
<BR>
Zone A — Forward Structural Interface:<BR>
Supports the forward dust shield attachment, shuttle docking port, ISRU tug docking port, automated emergency lander ports, telescope/sensor assemblies, communications hardware, and other forward mission modules.<BR>
<img src="ZoneA_Truss_repo.png"><BR>
Zone B — Midship Structural Section:<BR>
Supports the rotating habitat interfaces, cryogenic fluid management tank cluster farms, radiator wing mounts, utility systems, and other major midship modules.<BR>
<img src="ZoneB_Truss_repo.png"><BR>
<img src="Rotating_Hab_Truss_repo.png"><BR>
Zone C — Aft Propulsion Interface:<BR>
A tapered and reinforced aft section designed to transfer thrust, bending, vibration, and torsional loads from the MAP and NFP propulsion systems into the main ship structure transitioning to the aft engineering section. This includes an Aft dust shield design within the aft bulkhead area to protect the engineering section during the deceleration phase.<BR>
<img src="ZoneC_Truss_repo.png"><BR>
<BR>
A long pressurised microgravity corridor runs inside the truss, fitted with bulkheads and isolation hatches. This corridor provides crew access to the shuttle, ISRU tug, emergency landers, forward systems, and aft engineering section. Two rotating-to-non-rotating transfer interfaces allow crew movement between the pressurised rotating habitats and the fixed pressurised truss corridor. Estimated central truss mass: 2,000 t+. <I>Compulsory.</I> Early concepts shown.<BR>


- High performance propulsion systems, lots of options and hybrid combinations possible. We'll set the minimum requirements for the main propulsion system to have an Isp at least 400,000 s @500 kN thrust or higher Isps with lower thrust in combination with other propulsion systems that can deliver high thrust when required for orbital manoeuvres etc. This would mean NTP, NEP for eg for the main drive are rulled out however potentially could be used as auxiliary propulsion systems. To meet the above requirement we'll need to use NFP or MAP or other propulsion systems that meet our criteria preferably with an Isp > 20,000,000 s. Minimum five main propulsion drives are required for redundancy. The ship will also need many HydroLOX RCS (Reaction Control System) vernier thrusters for fine manoeuvres such as when undocking/docking from/to the orbital shipyard. When it comes to interstellar travel, when transporting people, speed is of the essence however it is a struggle to keep the mass of the ship down for what we need and compromises need to be made. For eg having rotating habs for the crew @1g is too prohibitive mass wise because of the large radius required and keeping to 1.5 RPM max. <I>Negotiable</I>

- Extensive fuel tanks and associated Cryogenic Fluid Management (CFM) systems. Various tanks will be required for H₂O, LOX, LH₂, LD₂, ³He, Be, Liquid Anti-H₂ etc. The antimatter containment and engine feed systems have to be ultra-reliable. <I>Compulsory.</I> Early concept:<BR><BR>
<img src="CFMtanks_repo.png"><BR><BR>
   
- MultiMegaWatt ultra-reliable microreactors to power all the systems onboard, 3x 15 MW(e) as a minimum, however this would depend on the final design of the spacecraft and systems. These would have to be robust, designed for minimal robotic maintenance and spare nuclear fuel would need to be brought along for refuelling when required. Potentially the main propulsion drives could also be used to provide electrical power for the spacecraft when in use. Solar panels are of no practical use beyond Jupiter and between the stars. There needs to be three separate microreactors onboard for redundancy. <I>Negotiable.</I> Early concept:<BR><BR>
<img src="Microreactor_repo.png"><BR><BR>

- Thermal radiators (heat sinks) to radiate away excess heat from the spacecraft as infrared energy into space. This is required for the cooling system for the propulsion system and everything else that needs cooling onboard such air handling units for the crew quarters, propellant CFM systems etc, lots of options here, some use fluid loops to transfer heat and large radiators can also be deployed via fold out structures. How many and how large the radiators need to be will be determined by the efficiency of the power conversion systems and power required. As a minimum 2 sets of 4 radiators will be used in an X wing configuration angled at 45° to remain in the shadow of the forward dust shield. Other smaller radiators will be used throughout the ship as required. <I>Compulsory.</I> Early concept:<BR><BR>
<img src="Radiators_repo.png"><BR><BR>

- As a crewed exploratory interstellar mission, ISV Enterprise requires humans onboard to provide judgement, adaptability, scientific interpretation, maintenance, and emergency response capabilities beyond those of autonomous systems can provide alone. Advanced robotics, automation and limited cryosuspension for selected personnel may be employed during transit to reduce resource consumption and crew workload. The baseline crew complement is 100, supporting a viable non-generational return mission to Proxima Centauri b. The crew includes command and flight operations, navigation and astrodynamics, shuttle and vehicle operations, propulsion and power systems, life support and hydroponics, medical and biosafety services, IT, robotics and AI systems, engineering and maintenance, hospitality and galley services, and a broad scientific team including astronomers, exoplanetary scientists, geologists, atmospheric scientists, and exobiologists. To maximise mission resilience, crew members should be cross-trained in multiple disciplines, ensuring redundancy in all critical functions. The spacecraft must provide sufficient life support, habitation, medical facilities, food production, and contingency reserves to sustain the crew throughout the outbound voyage, operations at Proxima Centauri b, and the return journey. Additional reserve capacity should also be maintained to accommodate any children born during the mission, despite the mission not being intended as a generational expedition. <I>Negotiable.</I> Info graphic:<BR><BR>
<img src="Crew.png"><BR><BR>

- One 50 m main transport Vertical TakeOff and Landing (VTOL) Single Stage To Orbit (SSTO) shuttle to bring scientists, crew and cargo to the exoplanet surface for scientific research. The shuttle has to be able to descend to the planet surface and liftoff back to Low Proxima Centauri b Orbit on its own as there is no infrastructure refuelling option on the planet. Has a cargo bay with crane for cargo ops. It can also accomodate some crew if there is a major emergency that requires abandoning the mother ship. Uses compact 6x Centrifugal Nuclear Thermal Rocket (CNTR molten core) engines using LH₂, Isp 1,800 s @1.1 MN each (vacuum). Lightship mass: 150 t. Wet mass including 20 crew: 420 t. Can bring 20 t of cargo down to the planet surface and 10 t up to orbit. <I>Compulsory.</I> Early concept:<BR><BR>
<img src="Shuttle_repo.png"><BR><BR>

- One long range 55 m ISRU multicat space tug with CFM IBCs (Cryogenic Fluid Management Intermediate Bulk Containers) to get crew to where H₂O water ice is located in the system (preferably in an asteroid field with low gees) to deploy In Situ Resource Utilisation fully automated mining units with their surface fission microreactor to extract LOX and LH₂ from H₂O into the IBCs and transport these back to the mother ship to refill its CFM propellant and water tanks. The primary mission of the ISRU crew is to locate, extract and transport these and other resources to replenish the mother ship's tanks. LH₂ and HydroLOX are the primary fuel used for the shuttle, tug, emergency landers and also used for the manoeuvring thrusters of the mother ship. This long range space tug can sustain a crew of 4 for weeks away from the mother ship. It can also assist with other tasks such as ship maintenance/repair via its robotic arm that can crawl off the tug when docked and crawl around the mother ship to assist in repairs. It can be used to accomodate some crew if there is a major emergency that requires abandoning the mother ship. The tug has 3x open-cycle-gas-core Nuclear Thermal Propulsion engines using LH₂, Isp 5,000 s @300 KN each. The tug cannot land on planetary surfaces with an atmosphere and only on surfaces with low gravity. Lightship mass: 320 t. Wet mass including cargo: 1,220 t. <I>Compulsory.</I> Early concept:<BR><BR>
<img src="ISRUCFMtug.png" width="600"><BR><BR>

- Two 42 m single stage fully reusable autonomous rescue landers (to be used if the main transport shuttle is broken down on the planetary surface for eg) able to undock from the mother ship, land on a planetary surface without a pilot near the rescue beacon activated by the stranded crew, can seat 6 crew at a time then liftoff and dock back at the mother ship. It can also refuel LH₂ from the mother ship and go again if required with a short tunraround time. The lander is robust enough to handle various types of atmospheres and re-entry conditions including a range of surface gravity environments up to 1.4g however has a limited range, enough to reach Low Proxima Centauri b Orbit and dock with the mother ship. Also has a small cargo bay to carry spare parts for the shuttle or tug if needed. It can also dock with the ISRU CFM tug and shuttle. Uses compact 5x Centrifugal Nuclear Thermal Rocket (CNTR molten core) engines using LH₂, Isp 1,800 s @1.4 MN each (vacuum). Lightship mass: 180 t. Wet mass including 6 crew: 360 t. <I>Compulsory.</I> Early concept:<BR><BR>
<img src="EmergencyLander.png" height="600"><BR><BR>

- Long Range Resource Probes (LRRPs) for rapid autonomous reconnaissance of the Proxima Centauri system. Their primary mission is to locate and characterize H₂O ice bearing asteroids, cometary bodies and other minor bodies, providing the ISRU multicat space tug with high confidence targets for the extraction of H₂O and other useful resources. Each LRRP is 15 m in length and is powered by a compact fusion drive producing 500 kN of thrust with an Isp of 400,000 s, using LH₂ as the reaction mass. This high-performance propulsion system allows the probes to rapidly disperse throughout the system, intercept candidate objects, conduct close reconnaissance, rendezvous and loiter around promising resource targets during the ISV Enterprise's one year mission at Proxima Centauri b. Each LRRP carries a comprehensive scientific and resource prospecting suite including optical and infrared imaging, hyperspectral spectroscopy, lidar, subsurface radar, neutron and gamma-ray spectroscopy, magnetometers, plasma and dust instruments and deployable surface penetrator/sensor packages. Together, these systems can detect H₂O ice, estimate its abundance and distribution, investigate subsurface deposits and assess whether a body is suitable for mining. Each probe operates with a high degree of autonomy, incorporating radiation-hardened AI computing for navigation, target identification, trajectory planning, collision avoidance, scientific operations, resource assessment and fault management. High gain RF and optical laser communications provide links with ISV Enterprise and the other LRRPs, allowing the eight probes to operate as a coordinated reconnaissance network. The eight LRRPs are carried together on the central truss of ISV Enterprise and remain serviced by the ship until deployment. Once at Proxima Centauri, they can be dispatched into separate search regions, rapidly building a resource map of the system and ranking potential mining targets according to H₂O ice abundance, accessibility, navigation hazards and the Δv required by the ISRU multicat space tug. <I>Compulsory.</I> Early concept:<BR><BR>
<img src="LRRP.png"><BR><BR>

- Communications antenna array including a substantial parabolic dish for long distance (delayed) communications back to Earth and other antennae/smaller dishes for close range communications with local craft when required, proximity radars, optical laser telescopes for high data rate coms, startrackers, phased arrays and AI integrated TCAS (Traffic Collision Avoidance System), in this case debris and rocks along the way. <I>Compulsory.</I> Early concept:<BR><BR>
<img src="Coms_repo.png"><BR><BR>

- Two compact 6 m diameter segmented mirror Ritchey–Chrétien design telescopes with a full astronomical scientific instrument suite. No interstellar explorer should venture into the galaxy without a telescope, being on a starship is no excuse and why have one when you can have two. This is to gather as much data as we can prior to arrival in the star system or carry on other astronomical observations along the way. Finding water ice prior to arrival in the system would be very helpful. Design features include wide field image quality with minimal aberrations, an enclosed optical tube with deployable aperture door for protection, fully baffled light path to suppress stray light, isolated shielded instrument suite with thermal control and vibration isolation. The telescopes are mounted transversely behind the forward dust shield. Each telescope receives forward field light through a deployable 6.0 m × 8.5 m elliptical siderostat mirror positioned at approximately 45°. The siderostats retract completely behind the forward dust shield when not in use via an accurate swing mechanism. The telescopes operate independently or as an approximately 120 m baseline optical/infrared interferometer using a shared precision beam combination system. Designed for long duration interstellar operation, one telescope or both can be used at a time in interferometric mode. This will also serve as the primary laser commmunications link back to Earth during the mission. <I>Negotiable.</I> Early concept:<BR><BR>
<img src="Telescope_repo.png"><BR><BR>

- ISV Enterprise Artificial Intelligence Operating System, all ship subsystems shall be networked and be able to be monitored continuously by the ship's OS (a Linux based variant) running on radiation hardened core computer systems. The ship's OS can take certain actions autonomously to keep the crew and ship safe if required at very short notice (such as taking evasive manoeuvres to avoid an incoming uncharted asteroid ahead of the flight path). The AI OS can also assist both human and potentially robotic crewmembers in troubleshooting problems, diagnostics and recommend solutions. Here we will refer to [NASA's OnAir On-board Artificial Intelligence Research Platform](https://github.com/nasa/OnAIR) as a guide. <I>Negotiable.</I> Early concept:<BR><BR>
<img src="AIOS.png"><BR><BR>

- More features will be added as required once the final design is ironed out (keeping mass, Δv budget, vehicle mass fraction etc in mind). There is a possibility that a detachable boost ring composing of a 4x circular segmented mirrors may be temporarily added to the rear of the ship for Photonic Laser Propulsion (PLP) for initial acceleration and deceleration (when the ship returns) in the vicinity of the solar system from the very high power TW class laser transmitter arrays (4 will be used at a time at set locations). The segmented mirrors will point towards the rear of the ship 25° away from the MAP and NFP engine exhaust plumes for a clean line of sight to the PLP laser arrays stationed strategically at various locations near the exit path out of the solar system. The ring detaches from the ship once we are past the PLP infrastructure in the solar system as it is no longer required and reduces overall mass of the ship. The PLP boost ring also has its own high performance / higher thrust NFP engines to provide the additional Δv required. This is in addition to the 5 antiproton-beryllium-beam-core Matter Antimatter Propulsion (MAP) main engines (Isp 20,000,000 s @100 kN thrust each) and 8 antiproton-catalyzed-aneutronic Nuclear Fusion Propulsion (NFP) auxiliary engines (Isp 400,000 s @500 kN thrust each) for the ship. This would make ISV Enterprise a starship with a tri-modal propulsion system when near the solar system, however looking into the details and the numbers. Note for any beamed power propulsion system, although it offers a form of propellantless propulsion at the highest possible Isp via photon momentum transfer to the starship, it does setup a dependency on the transmitter base stations and also assumes an extensive solar system wide infrastructure base with its significant associated power systems for the PLP laser arrays. <I>Negotiable</I>

This project will use [Blender](https://www.blender.org/) with various addons for the main 3D modelling of the ship. A model version for [KSP 1.12.5](https://store.steampowered.com/app/220200/Kerbal_Space_Program/) will also be made available to allow users to give it a test drive within the KSP gameplay. Note keep a close eye on developments of [Kitten Space Agency](https://kittenspaceagency.wiki.gg/) which is the [spiritual successor to KSP2](https://www.youtube.com/watch?v=DO11l8wNQNg) with some of the original KSP developers working on this new space simulation game. More significantly KSA will also have interstellar travel. An early release of KSA is available for [download here](https://ahwoo.com/app/100000/kitten-space-agency).

<p align="center">
<a href="https://www.youtube.com/watch?v=87ipqf0iV4c" target="_blank">
  <img src="KSP2YouTube.jpg" alt="Watch on YouTube" />
</a>
<a href="https://youtu.be/5Lat9Om08Gg?si=wUh_ppv_H8rz1U2Q" target="_blank">
  <img src="KSAYouTube.jpg" alt="Watch on YouTube" />
</a>
</p>

Early renders and progress reports will be added to this repo. This is an Open Source community based project so anyone is welcome to contribute via the Discussions section, suggestions, what features you think the starship should have, useful papers to refer to etc. Pull requests are also welcome from contributor starship builders after the keel is laid and early Blender files become available, construction updates will be posted further below.

<p align="center">
<a href="https://www.youtube.com/watch?v=StKLeD5h_Tw" target="_blank">
<img src="BPS.jpg" alt="Watch on YouTube" />
</a>
<a href="https://www.youtube.com/watch?v=Ba1g2s7wDqc" target="_blank">
<img src="COTS.jpg" alt="Watch on YouTube" />
</a>    
</p>
<BR>

> *To drop a pea at the end of every mile of a voyage on a limitless ocean to the nearest fixed star, would require a fleet of 10,000 ships of 600 tons burthen, each starting with a full cargo of peas.* **John Herschel**, c.1850.

<BR>
Useful reference material:

- [Breakthrough Propulsion Study](https://ntrs.nasa.gov/api/citations/20180006480/downloads/20180006480.pdf) - Assessing Interstellar Flight Challenges and Prospects, by Marc G. Millis, Jeff Greason and Rhonda Stevenson.
- [How to build an antimatter rocket for interstellar missions](https://dataverse.jpl.nasa.gov/dataset.xhtml?persistentId=hdl:2014/38278) - systems level considerations in designing advanced propulsion technology vehicles, by Robert H. Frisbee.
- [Breakthrough in antimatter production](https://home.cern/news/news/experiments/breakthrough-antimatter-production), CERN.
- [Aneutronic Fusion Propulsion](https://www.dia.mil/FOIA/FOIA-Electronic-Reading-Room/FileId/170024/), Defense Intelligence Reference Document (unclassified), DIA.
- [Recommended Design Practices for Conceptual Nuclear Fusion Space Propulsion Systems](https://forum.nasaspaceflight.com/index.php?action=dlattach;topic=60353.0;attach=2280551), Special Project, AIAA.
- [Prospective of Photon Propulsion for Interstellar Flight](https://www.researchgate.net/publication/268423813_Prospective_of_Photon_Propulsion_for_Interstellar_Flight), by Young K. Bae.
- [Photonic Laser Propulsion](https://shop.elsevier.com/books/photonic-laser-propulsion/bae/978-0-443-33627-0), by Young K. Bae. Book preview available [here](https://www.researchgate.net/publication/384863392_Photonic_Laser_Propulsion).
- [Technical Brief](https://www.nasa.gov/wp-content/uploads/2023/03/radiation-protection-technical-brief-ochmo.pdf): Design for Ionizing Radiation Protection, NASA.
- [The Space Environment and Its Effects on Space Systems](https://arc.aiaa.org/doi/book/10.2514/4.103537), by Vincent L. Pisacane.
- [Voyager 1 Data Reveals Signatures of the Local Gas and Cosmic-Ray Source Distributions](https://arxiv.org/abs/2512.03385), by Troy A. Porter, Igor V. Moskalenko, Alan C. Cummings and Guðlaugur Jóhannesson.
- [Space Radiobiology](https://www.worldscientific.com/worldscibooks/10.1142/q0521#t=aboutBook), by Alessandro Bartoloni and Lidia Strigari.
- [Nurturing the Children of the Sky: Bioethical, Developmental, and Sociopolitical Frameworks for Child-Rearing Beyond Earth](https://2026.spacerenaissance.space/wp-content/uploads/2026/06/3.1.LIS_.DB_.05-DAVID-BRODY.pdf), by David S. Brody.
- [The interaction of relativistic spacecrafts with the interstellar medium](https://arxiv.org/abs/1608.05284), by Thiem Hoang, A. Lazarian, Blakesley Burkhart and Abraham Loeb. 
- [A Review of Magnetic Shielding Technology for Space Radiation](https://www.mdpi.com/2673-592X/3/1/5), by Kristine Ferrone, Charles Willis, Fada Guan, Jingfei Ma, Leif Peterson and Stephen Kry.
- [A First-Order Assessment of Permanent Magnet Deflection for Space Radiation Protection](https://arxiv.org/abs/2607.00759), by Valerio Parisi et al.
- [Magnetospheric Shielding of Spacecraft and Crew From Galactic Cosmic Radiation](https://www.researchgate.net/publication/382489169_Magnetospheric_Shielding_of_Spacecraft_and_Crew_from_Galactic_Cosmic_Radiation), by John Slough.
- [Prospects for Interstellar Travel](https://www.amazon.com/Prospects-Interstellar-Travel-Science-Technology/dp/0877033447/), by John H. Mauldin. [Book review](https://www.linkedin.com/pulse/book-review-prospects-interstellar-travel-parts-1-2-paul-titze/) by Paul Titze.
- [Interstellar Travel](https://www.amazon.com/dp/032391280X) - Propulsion, life support, communications, and the long journey, edited by Les Jonhson and Kenneth Roy.
- [The Starflight Handbook](https://www.amazon.com/dp/0471619124) - A Pioneer's Guide to Interstellar Travel, by Eugene Mallove and Gregory Matloff.
- [Deep Space Propulsion](https://www.amazon.com/Deep-Space-Propulsion-Roadmap-Interstellar/dp/1461406064/) - A Roadmap to Interstellar Flight, by Kelvin F. Long.
- [Centauri Dreams](https://www.amazon.com.au/dp/038700436X), by [Paul Gilster](https://www.centauri-dreams.org/) who also has an excellent [Interstellar Booklist](https://www.centauri-dreams.org/an-interstellar-booklist/).
- [The Physics of Interstellar Travel](https://bailer-jones.www3.mpia.de/pit.html), by Coryn Bailer-Jones.
- [Interstellar Travel Part I](https://www.universetoday.com/articles/interstellar-travel-the-space-age-and-nuclear-rockets), [Part II](https://www.universetoday.com/articles/interstellar-travel-the-birth-of-fusion-drives), [Part III](https://www.universetoday.com/articles/interstellar-travel-iii-antimatter-to-the-rescue), [Part IV](https://www.universetoday.com/articles/interstellar-travel-iv-solar-magnetic-directed-energy-sails), Part V, by Matthew Williams. 
- [Project Daedalus at 50 Years: The Fusion Starship Revisited](https://www.altpropulsion.com/project-daedalus-at-50-years-the-fusion-starship-revisited/), by Tim Ventura.
- [Advanced Propulsion Resources Part 1 of 2](https://www.linkedin.com/pulse/advanced-propulsion-literature-paul-titze-9a57c/), by Paul Titze.
- [Advanced Propulsion Resources Part 2 of 2](https://www.linkedin.com/pulse/advanced-propulsion-resources-22-paul-titze-su26c/), by Paul Titze.
<BR>

<p align="center">
<a href="https://www.youtube.com/watch?v=RiJFo-kaJBQ" target="_blank">
<img src="GIF.jpg" alt="Watch on YouTube" />
</a>    
<a href="https://www.youtube.com/watch?v=yWlpNm1C5gw" target="_blank">
  <img src="IST.jpg" alt="Watch on YouTube" />
</a>
</p>

<p align="center">
<a href="https://www.youtube.com/watch?v=eA4X9P98ess" target="_blank">
  <img src="MAP.jpg" alt="Watch on YouTube" />
</a>
<a href="https://www.youtube.com/watch?v=iiPmgW21rwY" target="_blank">
  <img src="AG.jpg" alt="Watch on YouTube" />
</a>
</p>
<BR>

> *Who knows how many thousands of years it may take until the human species becomes capable of traveling to the distant planets of this system?* **Immanuel Kant**, 1755.

<BR>

# Updates
28/10/25: C/E: Repo created, added README with useful relevant resources.<BR>
01/11/25: C/E: Currently learning [Blender 5.0](https://www.blender.org/). Reading through the book [Blender 3D simple & clear guide 2024](https://www.amazon.com/Blender-Simple-Clear-Guide-Designers/dp/B0D4R5GKJH) and doing this [LinkedIn course](https://www.linkedin.com/learning/blender-4-0-essential-training/understanding-how-blender-works?resume=false&u=0). The C/E has previously used 3D modelling programs at a proficient level however is new to Blender and is particulary interested in its [Python scripting](Blender_Scripts/Test.py) capabilities.  
02/11/25: C/E: Setup [Jupyter Notebook](https://jupyter.org/) file for the Proxima Centauri b Transportation Assessment Study ([PCBTAS](PCBTAS/PCBTAS.ipynb)).
16/11/25: C/E: The graphics for the [pre-alpha release of KSA](https://www.youtube.com/watch?v=KTU7Ky4L02k) is quite impressive and found out there is [support to bring Blender models into KSA via .glb files](https://kittenspaceagency.wiki.gg/wiki/Part#Modding_guidelines) which Blender can export to. KSA will also support interstellar travel so will look at bringing ISV Enterprise into KSA when a usable model is ready.<BR><BR>

25/12/25: C/E: Ship design update. Made some rough sketches to help think about the overall layout, had to make some compromises such as 1g rotating habitat rings is too prohibitive mass wise. Even with antimatter, fusion drives and some early boost via Photonic Laser Propulsion via a detachable boost ring near the solar system, wet mass is a real deal breaker to get crew back in their lifetimes. So far with a wet mass of 50,000 t looking at 85 years (Earth frame) return trip time (with 1 year stay at Proxima Centauri b) which is unacceptable. Still need to work on reducing mass of the ship or increase thrust etc however think engines wise it's already pushing it. Also worked on early concept of the emergency lander if crew get stranded on the surface due to a major breakdown of the main shuttle (ChatGPT assist). Found some useful Youtube blender tutorial channels which I'm going through: [Blender Guru](https://www.youtube.com/@blenderguru/videos) and [Grant Abbitt](https://www.youtube.com/@grabbitt/videos).<BR><BR>
<img src="earlysketch.jpg" width="600"><BR>
<img src="PLPboostring.jpg" height="600"><BR><BR>

05/06/26: Added early concept designs for the shuttle, coms array, truss segments and telescopes (ChatGPT assist). Decided to add a 2nd set of rotating habitats as cancelling the angular momentum via a counter rotating flywheel as originally envisaged is mass expensive, inefficient and introduces complex machinery, much better to use a 2nd set of habitats although there is a significant mass increase to the ship however there will be benefits for the crew and ship versatility. Back of the envelope calculations suggest the ship is still too massive for the propulsion systems used, still need to work on both. C/E still learning Blender and experimenting with the new [Blender Connector in Claude](https://academy.claude.com/tutorials/using-the-blender-connector-in-claude). Ship length increased to 890 m. Revised general layout early concept:<BR><BR>
<img src="layout4_repo.jpg"><BR>
<BR><BR>
Further updates will now be in the Discussions section: [Ship construction updates](https://github.com/paultitze101/ISVEnterprise/discussions/3)





<BR><BR><BR><BR>
Cheers, [Paul Titze](https://www.linkedin.com/in/paul-titze-3794502b).<BR>
ISV Enterprise Chief Engineer (C/E).<BR><BR>

> *What a wonderful and amazing Scheme have we here of the magnificent Vastness of the Universe! So many Suns, so many Earths, and every one of them stock'd with so many Herbs, Trees and Animals, and adorn'd with so many Seas and Mountains! And how must our wonder and admiration be increased when we consider the prodigious distance and multitude of the Stars?* **Christiaan Huygens**, 1695.

<BR>
<a href="https://www.eso.org/public/news/eso1629/" target="_blank"><img src="eso1629b.jpg" alt="Proxima Centauri b location. Credit: ESO"/></a><BR>
Proxima Centauri b location. Credit: European Southern Observatory.<BR><BR>

> *There are countless suns and countless earths all rotating around their suns in exactly the same way as the seven planets of our system. We see only the suns because they are the largest bodies and luminous; the earths we do not see because they are smaller and non-luminous.* **Giordano Bruno**, 1584.

<BR>

<img src="ArgoNavis.jpg" alt="Argo Navis"/><BR>
The former constellation Argo Navis (the Ship Argo). Credit: Johannes Hevelius.
<BR><BR>

> *We must suppose that in the region of the sun there are inhabitants who are more solar and luminous, and in the region of the stars, others exist who are more stellar.* **Nicolaus Cusanus**, 1440.

<BR>
<img src="20lysmap.gif" alt="20 lightyear star map"/>
Map of local stars within 20 ly. Credit: Richard Powell.
<BR><BR>

> *I say that God can make a world better than this one, which would be only numerically distinct from this world. My reason is as follows: God can make an infinity of individuals of the same species as the individuals existing today; He can therefore make as many or more individuals than those having been already produced, and He can make them of the same species. But God is not constrained to produce them in this world; He can produce them outside this world, and from them make another world, just as he made this world from those things which exist now.* **William of Ockham**, 1318.

<BR>
<img src="MilkyWay.jpg" alt="Milky Way"/>
Map of our Milky Way galaxy. Credit: NASA / JPL-Caltech / ESO / R. Hurt.
<BR><BR>

> *The Milky Way is made up of a very large number of small and tightly clustered stars, which on account of their concentration and smallness, seem to be cloudy patches.* **Nasir al-Din al-Tusi**, 1261.

<BR>

<p align="center">
<a href="https://youtu.be/hy2cxmHuEAs" target="_blank">
  <img src="ESO_Tour.jpg" alt="Watch on YouTube" />
</a>
</p>

> *The Milky Way is the light of many stars which almost touch one another. Their light forms a continuous image on the surface, appearing as one, because of their concentration and the effect of refraction.* **Ibn Bajja**, 1106.

<BR>

<img src="Pismis24.jpg" alt="Pismis24" />
Pismis 24, a young star cluster about 5,500 ly from Earth in the constellation Scorpius. Credit: James Webb Space Telescope, NASA, ESA, CSA, STScl.
<BR><BR>

> *A collection of countless fragments of the nature of nebulous stars.* **Al-Biruni**, 1030.

<BR>
<p align="center">
  <img src="ISVEnterprise_Hull_Marking.jpg" alt="ISS Enterprise" />
</p>

> *He who has never left his hearth and has confined his researches to the narrow field of the history of his own country cannot be compared to the courageous traveller who has worn out his life in journeys of exploration to distant parts and each day has faced danger in order to persevere in excavating the mines of learning and in snatching precious fragments of the past from oblivion.* **Al-Masudi**, 943.

<BR>
<p align="center">
  <img src="Plaque.jpg" alt="ISS Enterprise Plaque" />
</p>



