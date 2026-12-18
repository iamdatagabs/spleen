# SPLEEN
**Splanchnic Perfusion Simulation Environment**

SPLEEN is an experimental computational-physiology prototype for exploring how hemodynamic changes during digestive surgery may alter regional splanchnic blood-flow distribution.

**Portfolio:** [Gabriel Passos — Engineering Portfolio](https://iamdatagabs.github.io/iamdatagabs/portfolio/) · **Source:** [GitHub](https://github.com/iamdatagabs/spleen)\n\n## Live prototype
GitHub Pages is enabled and the initial deployment completed successfully. Open the prototype at:
`https://iamdatagabs.github.io/spleen/`

The latest commits may still be propagating while their Actions runs finish. [Deployment history](https://github.com/iamdatagabs/spleen/actions).

## Current model — v1.7.0 visceral anatomy refinement and tissue oxygen sensitivity screening
- Four regional arterial flow compartments (stomach, intestine, spleen and pancreas).
- Coupled portal pressure compartment with compliance and hepatic outflow resistance.
- Simplified feedback from portal pressure to regional target flow.
- Derived portal inflow, hepatic outflow, hepatic arterial flow and hepatic oxygen-delivery indicator.
- Browser simulation, time-series chart, CSV export, and an interactive global-uncertainty workspace.
- Interactive Three.js 3D spleen anatomy layer: irregular capsule/surface with superior border notches, visceral gastric/renal/colic impressions, hilar region, gastrosplenic and splenorenal peritoneal reflections, trabecular framework, schematic red- and white-pulp compartments, and a hierarchical vascular tree (splenic artery, hilar/segmental and trabecular branches, central/penicillar arterioles, capillary/sinusoidal beds, venules, trabecular veins and splenic vein). Three regional vascular territories remain coupled to the reduced-order hemodynamic state; arterial/venous branch thickness and particle transit respond to inflow/outflow. Anatomical layers can be toggled independently. The procedural anatomy is an educational schematic, not a segmented specimen, histological reconstruction, patient-specific anatomy, or spatial CFD.
- Browser-side LHS, Monte Carlo and exploratory four-chain MCMC with split-R-hat, approximate ESS and lag-1 autocorrelation diagnostics, with P05/P50/P95 summaries and CSV export.
- Python API endpoints: `POST /api/v1/sensitivity`, `POST /api/v1/uncertainty` (LHS/Monte Carlo) and `POST /api/v1/mcmc` (requires observations).\n- Tissue oxygen OAT sensitivity workspace: centered sweeps at −25%/+25% for effective diffusion, baseline perfusion, saturable consumption (Vmax/Km) and exchange-distance scale; reports mean pO₂ response and normalized elasticity with CSV export.
- Python/FastAPI reference implementation with configurable structural parameters and a local OAT sensitivity endpoint (`POST /api/v1/sensitivity`).

## Research relevance and limitations

SPLEEN is a computational-physiology prototype focused on splanchnic perfusion; it is not a bioinformatics pipeline and does not currently investigate a rare disease. Its relevance to a biomedical research portfolio is the development of mechanistic models, numerical simulation, sensitivity analysis, and uncertainty workflows. Applying this framework to a rare disease would require a disease-specific physiological question, justified parameters, traceable experimental observations, and external validation. The current illustrative model must not be interpreted as patient-specific or clinically validated.

## Quick start
Open `index.html` in a modern browser, or serve the repository locally:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Verification

The CI pipeline also runs Node.js tests for conservative territory-flow allocation and bounded 3D flow/pressure visual mappings.

Run the backend verification suite locally:

```bash
cd backend
pip install -r requirements.txt pytest
pytest -q
```

GitHub Actions runs these tests on pushes and pull requests. The current suite checks baseline equilibrium, portal balance, nonnegative flows under a stress scenario, and time-step refinement.

## Documentation
- [Apostila de fundamentação matemática e fisiologia (LaTeX)](docs/apostila_fundamentacao_matematica.tex)
- [Mathematical model](docs/model.md)
- [Requirements](docs/requirements.md)
- [Deployment guide](docs/deployment.md)
- [Backend notes](backend/README.md)

## Global analysis
The browser dashboard runs LHS, Monte Carlo and an exploratory Random-Walk Metropolis MCMC locally. MCMC requires explicit observations with `metric`, `value` and positive `sd`; the default example is a placeholder and must not be treated as patient data. The Python API exposes equivalent analysis endpoints. The MCMC implementation uses independent chains and reports exploratory convergence diagnostics; these do not establish physiological validity or parameter identifiability.

## Model scope and safety
This is a **research/educational prototype**, not a patient-specific simulator, clinical decision-support system, or validated physiological model. Values and coefficients are illustrative and must not guide clinical care. The current implementation is a lumped-parameter coupled ODE model. The 3D spleen is a procedural anatomical schematic with hierarchical vessel classes and illustrative pulp/trabecular compartments; vessel geometry is not derived from imaging or histology, and the three modeled territories are not validated anatomical segments. The visualization is not spatial CFD and does not solve 3D Navier–Stokes equations.

## Roadmap
1. Expand simulation-based calibration, parameter recovery and identifiability analysis with synthetic data.
2. Test prior and observation-error sensitivity using justified distributions and likelihoods.
3. Verify numerical convergence and parity between browser and Python implementations.
4. Replace illustrative coefficients with traceable experimental/clinical data under appropriate approvals.
5. Add spatial oxygen-transport PDE and numerical convergence tests.
6. Validate against independent data before any clinical translation.

## License
MIT (prototype code).


## Mathematical specification and methodological investigations (v0.7.0)

- LaTeX formulation: [`docs/model.tex`](docs/model.tex), with a readable companion at [`docs/model.md`](docs/model.md).
- Local identifiability screening: `POST /api/v1/identifiability`.
- Prior-range robustness: `POST /api/v1/prior-sensitivity`.
- Synthetic parameter recovery / preliminary importance-sampling rank check: `POST /api/v1/synthetic-recovery`.

These analyses are computational diagnostics using the current simplified model. They do not establish physiological validity, clinical calibration, structural identifiability or formal SBC validity.


- Transient three-territory splenic Windkessel layer: regional pressure storage and venous outflow feed the portal compartment; illustrative resistance/compliance parameters only.

- Distributed arterial and venous pressure profiles for each splenic territory; intermediate branch pressures are interpolated for visualization and are not anatomically calibrated.


## Spatial oxygen delivery — v1.2.0
The 3D spleen view now reports regional convective oxygen delivery ($DO_2 = 10\,Q_a\,C_{aO_2}$) for its three reduced-order territories. Territory shading combines relative pressure and oxygen-delivery indices; the dashboard exposes mL O₂/min and percentage of a computational reference. Gaussian interpolation colors the parametric organ surface as a dimensionless visualization field, not as a tissue oxygenation or oxygen-diffusion solver. The model does not calculate oxygen extraction, consumption, hypoxia, or cellular availability. Outputs remain experimental and must not guide clinical decisions.


## Tissue oxygen reaction-diffusion — v1.3.0
A 3D tissue layer now solves a reduced-order reaction-diffusion equation for tissue oxygen partial pressure (pO₂), with distributed perfusion supply, effective diffusion, and saturable consumption. A finite-difference 3D grid is advanced with explicit Euler integration and a checked stability bound; the parametric spleen surface samples the resulting field. This is a phenomenological research prototype: it does not resolve individual vessels, hemoglobin dissociation, measured cellular metabolism, capillary extraction, or clinical hypoxia. Parameters are illustrative and outputs are not for clinical decision-making.


## Heterogeneidade microvascular — v1.4.0
A camada espacial de pO₂ incorpora índices regionais demonstrativos de densidade capilar e uma distância efetiva aos centros computacionais de troca. Esses campos modulam a oferta perfusional distribuída e são apresentados separadamente como índices/medidas geométricas do modelo. Os centros não são capilares segmentados, a distância não é uma medida histológica e os parâmetros não foram calibrados com dados anatômicos ou fisiológicos. A versão mantém a natureza fenomenológica e experimental do protótipo.


## Tissue oxygen sensitivity screening — v1.5.0
The dashboard can run a deterministic one-at-a-time (OAT) screening over five parameters of the 3D tissue oxygen reaction-diffusion model: effective diffusion, baseline perfusion rate, maximum consumption (Vmax), half-saturation constant (Km), and exchange-distance scale. Each parameter is perturbed independently by ±25% around the selected baseline scenario. The dashboard reports baseline mean pO₂, low/high mean pO₂, a centered response percentage and a normalized finite-difference elasticity, with CSV export.

This is a computational sensitivity screen, not parameter calibration, physiological range estimation, uncertainty quantification, or clinical validation. OAT does not capture parameter interactions, and the perturbation amplitude is an engineering stress-test choice. Results depend on the reduced-order model, selected regional flows, capillary-density indices and illustrative coefficients.


## Anatomical 3D spleen — vascular and compartment layers

The interactive anatomy view separates three display layers: vascular structures, pulp compartments, and trabecular framework. The procedural surface approximates the splenic capsule and hilar indentation. The vascular hierarchy is rendered from the splenic artery through hilar/segmental and trabecular branches, central and penicillar arterioles, schematic capillary and sinusoidal beds, pulp venules, trabecular veins, and the splenic vein. White-pulp follicles and marginal zones are shown as pale nodules/rings around selected central arteriolar paths; red pulp is represented as the dominant parenchymal field.

The three computational territories remain reduced-order flow beds. Their pressure, inflow, outflow, branch caliber, and particle transit are visual mappings from model state; they are not measured vessel diameters or anatomically validated segmental territories. The procedural microvascular network is illustrative and does not resolve the open/closed splenic circulation at histological fidelity. Anatomical correctness, dimensions, branching topology, and physiological parameters require validation against authoritative atlases, segmented imaging, or histological datasets before quantitative or clinical interpretation.


## Visceral surface refinement — v1.7.0

The anatomical scene now includes shallow visceral-surface landmarks for the gastric, renal and colic impressions, superior-border notches, and schematic gastrosplenic and splenorenal ligament reflections. These features are independently toggleable from the vascular, pulp and trabecular layers. Their geometry is procedural and intended for orientation; it is not derived from a specimen or validated morphometric atlas.
