## Dushyant Chaudhary

B.S. Chemistry at IIT Delhi (2025–29). I work on the overlap between quantum chemistry and
machine learning for materials — computing properties from first principles, and predicting
them when the calculation is too expensive to run.

**Currently** — a remote computational chemistry project: simulating UV-Vis spectra by the
nuclear ensemble approach and computing singlet–triplet spin–orbit couplings in LR-TDDFT
(CP2K, Newton-X, HPC with Slurm).

### Projects

**[na-ion-voltage-ml](https://github.com/dushyant00551/na-ion-voltage-ml)** — predicting the
average voltage of sodium-ion electrodes from composition alone. 0.546 V MAE (R² 0.60) on host
frameworks the model has never seen. The interesting part is the limit: polymorphs with
identical formulas differ by up to 3.7 V, which puts a measured 0.22 V floor on anything
composition-only.

**[tadf-emitter-ml](https://github.com/dushyant00551/tadf-emitter-ml)** — singlet–triplet gaps
and oscillator strengths for 386,980 organic emitters, 0.221 eV MAE under scaffold-grouped
validation. Linear models fail here (R² 0.14) because the gap depends non-additively on
frontier-orbital overlap.

**[solar-inverter-ml](https://github.com/dushyant00551/solar-inverter-ml)** — forecasting
inverter output from weather. R² 0.96 within a plant, collapsing to 0.10 across plants — and
that collapse turns out to be the measurement, flagging 6 of 22 inverters as underperforming.

Each repository has an executed notebook walkthrough and an honest statement of what the
model cannot do.

### Interests

Excited-state methods, electrochemistry, materials informatics, and the question of when a
cheap model is good enough to replace an expensive calculation.

### Contact

cy1251468@iitd.ac.in
