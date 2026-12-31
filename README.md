# Austenite to martensite in steel

A molecular dynamics simulation of what happens to the atoms in steel when it is cooled very quickly. Hot steel (austenite) has its iron atoms in a face-centered cubic (FCC) pattern. Rapid cooling rearranges them toward a body-centered (BCC) pattern, forming martensite, which makes steel hard.

![Atoms before and after rapid cooling, colored by crystal structure](images/structure.png)

Team project for ME 438 at IIT Bombay (autumn 2024), by Abhijith V and Tejas Wandile, with Prof. Amit Singh.

- **Abhijith:** heating and cooling steps, OVITO visualization
- **Tejas:** crystal structure of the austenite, analysis of the results

## Results

We used OVITO's common neighbor analysis to sort atoms by the pattern of their neighbors.

| Structure | Hot, 1200 K | After cooling, 300 K |
|---|---|---|
| FCC (austenite) | 74.9% | 7.8% |
| BCC (martensite) | 0% | 39.6% |
| No clear pattern | 25.1% | 52.6% |

Most of the FCC structure disappears, and BCC becomes the most common crystal structure. About half the atoms fit no clear pattern after cooling, so the change is not complete.

## How it works

The model has 4,000 iron atoms and 132 carbon atoms placed at random. It repeats in every direction, so there are no edges.

| Step | Temperature | Simulated time |
|---|---|---|
| Heat | 800 to 1200 K | 5 ps |
| Cool quickly | 1200 to 300 K | 7.5 ps |
| Hold | 300 K | 7.5 ps |

A picosecond (ps) is a trillionth of a second. Forces between atoms come from a published iron-carbon model by [Liyanage et al. (2014)](https://doi.org/10.1103/PhysRevB.89.094102).

## Run it

1. Install [LAMMPS](https://www.lammps.org/) with the MEAM package.
2. Download the two Liyanage 2014 Fe-C files from the [NIST Interatomic Potentials Repository](https://www.ctcms.nist.gov/potentials/entry/2014--Liyanage-L-S-I-Kim-S-G-Houze-J-et-al--Fe-C) and save them next to the script under these names:

   | NIST file | Save as |
   |---|---|
   | `Fe3C_library_Liyanage_2014.meam` | `steel_library.meam` |
   | `Fe3C_Liyanage_2014.meam` | `steel_MEAM.meam` |

3. Run the script:

   ```
   lmp -in austenite_to_martensite.in
   ```

4. Open `lost_atom_debug.lammpstrj` in [OVITO](https://www.ovito.org/) to watch the atoms move.

## Limits

- Cooling is about 120 trillion degrees per second, far faster than in real steel, because simulations like this only cover picoseconds.
- The box stays a cube, so the simulation cannot show the slight stretch in one direction that real martensite has.
- The block is only about 3.6 nanometers wide, and the results come from one run.

## Files

| File | What it is |
|---|---|
| `austenite_to_martensite.in` | LAMMPS script |
| `docs/report.pdf` | Report |

The report's text gives a 3.615 Å lattice spacing and a box 5 cells wide. The script uses 3.58 Å and 10 cells, which matches the 4,132 atoms in the results.
