# Fly Brain Free Throw 🪰🏀

A fruit fly in a Thunder jersey learns to shoot free throws the same way real flies learn.

The model is based on the mushroom body, the learning center of *Drosophila*:
- **52 projection neurons** report distance and wind
- **2,000 Kenyon cells** turn that into a sparse code (only ~5% active)
- **Output neurons (MBONs)** vote on release angle and power
- **Dopamine neurons** compare each result with what was expected and adjust the synapses (three-factor rule)

The page also has a 3D court that shows each ball's flight path (three.js), a FlyWire-style brain map that lights up the active regions, and a live learning curve.

Everything lives in a single HTML file. Open `index.html` in a browser and press **Start training**. Play it online: https://vaios-pechlevanidis.github.io/Fly-Brain-Free-Throw/

> This is a simplified model, not the real FlyWire connectome. Where to go next: [FlyWire](https://flywire.ai), [Drosophila_brain_model](https://github.com/philshiu/Drosophila_brain_model), [FlyGym](https://github.com/NeLy-EPFL/flygym).
