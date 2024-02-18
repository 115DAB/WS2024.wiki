# The Downfall of Moore's Law and the Post Moore's Law Technologies
_Group 7: Haoyu Zhang, William Shih, Trevor Cai_
***
## Overview
### What is Moore's Law?
The creation of the transistor at Bell Labs in 1947, sparked a technological revolution, offering a compact alternative to vacuum tubes. Since that groundbreaking moment, the evolution of transistors has been propelled by relentless research and experimentation. This quest for improvement, driven by the constant pursuit of reducing dimensions and enhancing performance, eventually led to the formulation of Moore's Law, a concept that predicted the continuous doubling of transistor density every two years. 

![rsta20190061f02](https://github.com/115DAB/WS2024/assets/160424232/3733737c-bac5-4cde-a2a5-5e3b514c0dd6) <br>
<p align="center"> Figure 1: Performance Gains since the baseline of when Moore's Law began </p>

## Historical Background
### Size Improvements
One pivotal advancement in the relentless pursuit of reducing transistor dimensions has been the integration of strain engineering. In the early 2000s, researchers began exploring the application of mechanical stress to semiconductor materials to enhance carrier mobility, improving the overall performance of transistors. By inducing strain in the crystal lattice of the transistor's channel, electrons experienced less resistance, leading to increased speed and efficiency.

### High-K Dielectrics
Another breakthrough came with the adoption of high-k dielectrics. In the mid-2000s, the limitations of silicon dioxide became evident, leading researchers to explore alternative materials. High-k dielectrics, such as hafnium-based compounds, offered improved insulation properties, effectively reducing power leakage and enabling the continuation of Moore's Law. 

### FinFETs 
The emergence of Fin Field-Effect Transistor (FinFET) technology marked a significant shift in transistor design. In the early 2010s, FinFETs introduced a three-dimensional structure which allowed for better control of the transistor channel and reduced leakage currents. This design innovation significantly improved the electrostatic control of the transistor, enabling further size reduction. More recently, the advent of Gate-All-Around (GAA) offers even more precise control over the flow of current allowing for superior electrostatics and reduced leakage relative to FinFETs by surrounding the channel with the gate material.

## Future Prospects
### Overview
The future trajectory of Moore’s Law is no longer focused on miniaturizing transistors but rather on integration of specialized hardware. With the introduction of newly specialized hardware calls for new complex compilers that optimize and assign different tasks ensuring seamless integration for the user. 

### Hardware Streamlining and Locality 
Processing speeds have increased dramatically faster than data transfer speeds resulting in large latency when data must go through the memory hierarchy. With advancements in artificial intelligence, new algorithms are emerging which consist of far less data movement and more heavy arithmetic density which takes advantage of the quick processing speeds and limits the latency that we typically experience when pulling data from either memory or hard drives.
Despite our quick processing speeds, research is still being conducted on how to improve our hardware for even greater performance. Software bloat has been growing as more and more users tend to program with abstract programming languages such as Python resulting in large inefficiencies compared to lower level programming languages such as C and Java. 

<p align="center"> <img width="521" alt="image" src="https://github.com/115DAB/WS2024/assets/160424232/ed665690-413f-4489-92e3-5ea489ce9d1d"> </p> <br>
<p align="center"> Table 1: Computational Time for multiplying two 4096x4096 matrices </p>


Additional research has also been done in hardware streamlining which involves better parallelism and locality. Two dominant strategies being implemented for this is processor simplification and domain specialization ultimately leading to modularity. Ultimately by maximizing processing power and locality, we can significantly improve the performance of our devices.

![rsta20190061f04](https://github.com/115DAB/WS2024/assets/160424232/287a0be6-dc07-4dc3-bfff-bd617849e061)
<p align="center"> Figure 2: Hardware Specialization Trejectory </p>

### Energy Consumption Improvements
Another area of improvement is energy consumption. As transistors get smaller and smaller, its energy consumption decreases but the wiring resistive losses have remained relatively constant. Now these resistive losses are larger than what transistors we must search for new means of data transfer, namely photonics. There are a few reasons why photonics are so appealing as to be the new age solution to our moore’s law wall. Firstly, research has shown that optical computing is capable of five times more bandwidth and as well as significant energy efficiency as opposed to traditional wiring. Additionally, the bandwidth density that photonics allows for is well matched to the pin density that copper pillar or solder microbump allows for making this an amazing way to integrate this technology into the current systems we see. However, serious consideration of photonics as a replacement or integration will shift the focus to other limiting factors that will bottleneck the improvement and advantages brought by this such as bandwidth density rather than bandwidth itself, reduced latency, and performance consistency. It should also be noted that a wider integration of this technology will require more than just a one to one replacement of existing links and switches, but a higher system level view of how to change and integrate. 
Other research into inventing the new “transistor” is also being conducted with a new focus on architectural-level impact instead of simply their physical characteristics. However, it cannot be understated that while these technologies are what are needed to break through to a new level of computing, as stated previously, the amount of system level change and adaptation to allow for these technologies to be applicable to current technologies is something that is also what makes competing and replacing CMOS so difficult. 

## Conclusion
Much research is being done both on the hardware and software side to further push Moore’s law past what has been done in the past. The search for new materials and methodology  of computing might take a decade before being commercialized but research is well underway to push the boundaries of Moore’s Law.

## References

[1] Charles E. Leiserson et al., “There’s plenty of room at the Top: What will drive computer performance after Moore’s law?” Science|AAAS. [Online]. Available: https://www.science.org/doi/full/10.1126/science.aam9744#:~:text=The%20miniaturization%20of%20semiconductor%20transistors,software%2C%20algorithms%2C%20and%20hardware. 

[2] Shalf John, “The future of computing beyond Moore’s LawPhil. Trans. R. Soc.” The Royal Society, [Online]. Available: http://doi.org/10.1098/rsta.2019.0061

[3] S. Datta et al., "High mobility Si/SiGe strained channel MOS transistors with HfO/sub 2//TiN gate stack," IEEE International Electron Devices Meeting 2003, Washington, DC, USA, 2003, pp. 28.1.1-28.1.4,[ Online]. Available: https://ieeexplore.ieee.org/document/1269365

[4] R. Chau, S. Datta, M. Doczy, B. Doyle, J. Kavalieros and M. Metz, "High-/spl kappa//metal-gate stack and its MOSFET characteristics," in IEEE Electron Device Letters, vol. 25, no. 6, pp. 408-410, June 2004, [Online]. Available: https://ieeexplore.ieee.org/document/1302242

