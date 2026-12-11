# Jason Cafe – E-nose

E-nose (15 gas-sensor array) measurements of water, coffee powder and coffee brew, with PCA analysis.

- `index.html` – interactive 3D PCA page (self-contained, open in a browser)
- `figures/` – PCA, ellipse, representative-sensor and water cycle-subset figures
- `data/` – raw sensor data and the PCA input table

## Notes
- Channels are labelled G1–G15. The mapping of G-channels to sensor models (MQ2 … TGS2620) is **assumed from datasheet order and not yet verified** against the instrument wiring.
- G4 and G15 read zero in all main files; G12 was excluded for spikes.
- PCA uses cycles 2–5 (cycle 1 is warm-up). The "water, cycles 4–5" view was chosen after looking at the data (exploratory, permutation p = 0.17).
