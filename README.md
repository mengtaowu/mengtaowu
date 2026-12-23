<div align="center">

# Mengtao Wu (吴孟桃)

**Associate Research Fellow (副研究员)**  
Department of Civil Engineering and MOE Key Laboratory of Deep Earth Science and Engineering, Sichuan University, Chengdu 610065, China  
四川大学土木工程系及深地科学与工程教育部重点实验室

**[Academic Homepage (`mengtaowu.com`)](https://mengtaowu.com)** · **[Interactive Calculators (`9-in-1`)](https://mengtaowu.com/resources.html)** · **[Email (`mtwu@scu.edu.cn`)](mailto:mtwu@scu.edu.cn)**  
**[Google Scholar](https://scholar.google.com/citations?user=qBL9R0gAAAAJ&hl=en)** · **[ORCID (`0000-0002-1321-8629`)](https://orcid.org/0000-0002-1321-8629)** · **[Scopus (`57196023038`)](https://www.scopus.com/authid/detail.uri?authorId=57196023038)**

</div>

<p align="center">
  <img src="./earthquake-ssi-roadmap-banner.png" alt="From Finite-Fault Source & Alpine Topography to Sedimentary Basin, Urban Metro, Periodic Piles & Offshore Wind-Turbine SSI" width="100%" />
</p>

---

### Research Overview | 研究方向与动态演示

Our research integrates **physics-based elastodynamic wave propagation, complex geotechnical site effects, and dynamic soil–structure interaction (SSI)** with **physics-guided machine learning** toward intelligent disaster mitigation and resilient infrastructure (`面向智能防灾减灾和基础设施抗震的地震动模拟、场地地震效应与土–结构相互作用`).

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="./theme1-finite-fault-wavefield.gif" alt="Theme I: Broadband Finite-Fault Wavefield Propagation" width="100%" />
      <p align="center"><sub><b>Theme I — Multiscale Wave Mechanics &amp; Ground Motion</b><br/>3D finite-fault rupture, topographic/basin wave scattering &amp; physics-guided generative AI (FK–SEM/IBEM &amp; diffusion operators)</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="./theme2-canyon-liquefaction.gif" alt="Theme II: Canyon Scattering and Pore-Pressure Liquefaction" width="100%" />
      <p align="center"><sub><b>Theme II — Complex Geo-Environments &amp; Seismic Hazards</b><br/>Alpine canyon &amp; basin amplification, Biot fluid-saturated cyclic liquefaction (<i>r<sub>u</sub></i> &rarr; 1), and rubber–sand geotechnical isolation</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="./theme3-seismic-isolation-ssi.gif" alt="Theme III: Seismic Isolation & Soil-Structure Interaction" width="100%" />
      <p align="center"><sub><b>Theme III-A — Resilient Structures &amp; Periodic Wave Barriers</b><br/>Base-isolated superstructures, liquefiable underground metro networks, and periodic pile Bragg-bandgap metamaterials</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="./seismic-spectra-ssi-demo.gif" alt="Theme III-B: Offshore Monopile Wind-Turbine SSI & Saturated Seabed Dynamics" width="100%" />
      <p align="center"><sub><b>Theme III-B — Offshore &amp; Mountain Wind-Turbine SSI</b><br/>Seawater–saturated seabed–monopile dynamic SSI, 1P/3P rotor resonance &amp; saturated seabed pore-pressure buildup</sub></p>
    </td>
  </tr>
</table>

<details>
<summary><b>View High-Resolution Research Mechanism &amp; Multi-Scale Synthesis Figures (展开查看三大方向机理总览图)</b></summary>
<br/>
<p align="center">
  <img src="./fig-theme1-source-to-basin.png" alt="Theme I Synthesis" width="96%" /><br/>
  <sub><b>Fig. 1.</b> Theme I: Source-to-site 3D finite-fault rupture kinematics, fault-zone Biot–Darcy pore-pressure evolution, and basin wavefield synthesis.</sub>
</p>
<p align="center">
  <img src="./fig-theme2-canyon-liquefaction.png" alt="Theme II Synthesis" width="96%" /><br/>
  <sub><b>Fig. 2.</b> Theme II: 3D basin–hill coupling, effective-stress cyclic mobility paths, and canyon-to-sand-layer liquefaction dynamics.</sub>
</p>
<p align="center">
  <img src="./fig-theme3-infrastructure-ssi.png" alt="Theme III Synthesis" width="96%" /><br/>
  <sub><b>Fig. 3.</b> Theme III: Base-isolation pounding/rupture mechanics, underground metro station oblique-wave drift, and offshore monopile wind-turbine seabed amplification.</sub>
</p>
</details>

---

### Open-Source Toolkits & Resources | 开源工具与学术导航

| Repository / Platform | Scope & Highlights | Links |
| :--- | :--- | :--- |
| **[`seismic-design-spectra`](https://github.com/mengtaowu/seismic-design-spectra)** | Pure-Python elastodynamics & earthquake engineering kernel: exact **Nigam–Jennings (1969)** SDOF spectra, **GB 50011 / ASCE 7-22 / Eurocode 8** design spectra, 1D viscoelastic **Thomson–Haskell** SH-wave site transfer ($V_{S30}$ & GB site class), and **Ricker** $-2\rho c v$ boundary tractions. | [GitHub Repo](https://github.com/mengtaowu/seismic-design-spectra) · [Web App](https://mengtaowu.com/resources.html) |
| **[`wind-turbine-ssi-impedance`](https://github.com/mengtaowu/wind-turbine-ssi-impedance)** | Public handbook & design-code calculator for wind-turbine foundation dynamic impedance (**Gazetas, 1991**), flexible monopile coupled mudline stiffness (**Arany et al., 2017**), public **NREL 5-MW** SSI natural-frequency shift, and **DNV-ST-0126** `1P / 3P` Campbell resonance check. | [GitHub Repo](https://github.com/mengtaowu/wind-turbine-ssi-impedance) |
| **[`pile-barrier-bragg-calculator`](https://github.com/mengtaowu/pile-barrier-bragg-calculator)** | Educational & preliminary sizing calculator for periodic wave barriers (pile rows / trenches) based on classical **Bragg scattering** and 1D **Kronig–Penney / Bloch–Floquet** complex dispersion & finite-$N$-row insertion loss. | [GitHub Repo](https://github.com/mengtaowu/pile-barrier-bragg-calculator) |
| **[`awesome-earthquake-engineering-ssi`](https://github.com/mengtaowu/awesome-earthquake-engineering-ssi)** | Curated bilingual (`EN / 中文`) roadmap of strong-motion waveform centers, 3D wavefield solvers (`SPECFEM3D`, `CPS`, `SW4`, `SeisSol`), site-response & SSI platforms (`OpenSees`, `DEEPSOIL`), NREL/IEA wind-turbine benchmarks, and physics-guided AI frameworks. | [GitHub Repo](https://github.com/mengtaowu/awesome-earthquake-engineering-ssi) |
| **[`mengtaowu.com/resources.html`](https://mengtaowu.com/resources.html)** | Zero-install browser-based **9-in-1 Interactive Research & Teaching Suite** (waveform baseline/Butterworth filtering, Husid Arias duration, multi-code spectra, 1D site response, focal beachball & wind-turbine Campbell diagram). | [Launch Suite](https://mengtaowu.com/resources.html) |

---

### Selected Representative Publications | 部分代表性论著

1. **Wu, M.**, Lu, Y., Tang, Y., Dai, K., Ba, Z., Wang, B., & Li, T. (2026). Monopile-supported offshore wind turbine on a saturated seabed: Dynamic behavior across seismic-wave incidence angles. *Ocean Engineering*, **373**, 129520. [DOI: 10.1016/j.oceaneng.2026.129520](https://doi.org/10.1016/j.oceaneng.2026.129520)
2. Ba, Z., Yu, F., **Wu, M.\***, Kuo, C., Liang, J., & Pei, Y. (2026). Efficient seismic response modeling for 3D building clusters incorporating site-city interaction: A semi-analytical framework and parametric investigation. *Earthquake Engineering & Structural Dynamics*, **55**(9), 1968–1986. [DOI: 10.1002/eqe.70176](https://doi.org/10.1002/eqe.70176)
3. Ba, Z., Han, S., Li, D., **Wu, M.\***, & Yang, J. (2026). Full-process seismic damage assessment for urban underground rail transit networks in liquefiable sites. *Computers and Geotechnics*, **199**, 108337. [DOI: 10.1016/j.compgeo.2026.108337](https://doi.org/10.1016/j.compgeo.2026.108337)
4. **Wu, M.**, Wang, B., Ba, Z., Dai, K., & Liang, J. (2024). Propagation attenuation of elastic waves in multi-row infinitely periodic pile barriers: A closed-form analytical solution. *Engineering Structures*, **315**, 118480. *(ESI Highly Cited Paper)* [DOI: 10.1016/j.engstruct.2024.118480](https://doi.org/10.1016/j.engstruct.2024.118480)
5. **Wu, M.**, Liu, F., & Yang, J. (2023). Stress–strain–strength behavior of geosynthetic reinforced rubber–sand mixtures. *Acta Geotechnica*, **18**(9), 4835–4846. [DOI: 10.1007/s11440-023-01868-7](https://doi.org/10.1007/s11440-023-01868-7)
6. **Wu, M.**, Ba, Z., & Liang, J. (2022). A procedure for 3D simulation of seismic wave propagation considering source-path-site effects: Theory, verification and application. *Earthquake Engineering & Structural Dynamics*, **51**(12), 2925–2955. *(ESI Hot & Highly Cited · Wiley Top Cited)* [DOI: 10.1002/eqe.3708](https://doi.org/10.1002/eqe.3708)

Full bibliography (90+ publications with BibTeX/RIS export) and graduate/postdoctoral openings: **[https://mengtaowu.com](https://mengtaowu.com)**
