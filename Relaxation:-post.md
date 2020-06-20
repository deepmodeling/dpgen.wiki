### VASP post
For post process of VASP, the `confs/mp-*/relaxation/OUTCAR` file is checked first. If `confs/mp-*/relaxation/OUTCAR` does not exist or is not finished, the corresponding directory will be skipped. 

### LAMMPS post
For post process of VASP, the `confs/mp-*/relaxation/log.lammps` file is checked first. If `confs/mp-*/relaxation/log.lammps` does not existed or is not finished, the corresponding directory will be skipped. Then the last frame in `dump.relax` will be converted to `CONTCAR` in `confs/mp-*/relaxation`.

### Output file
Both of VASP and LAMMPS post will generate `confs/mp-*/relaxation/result.json` file in json format storing the energy and atomic forces of the equilibrium configuration. An example for `result.json` file for a system with 2 atoms is given as:
```json
{
    "energy": -20,
    "force": [-0.005, -0.004, -0.003, -0.002, -0.005, -0.004]
}
```

