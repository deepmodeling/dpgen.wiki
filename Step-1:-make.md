Let's say the directories storing structures are `confs/mp-*`. For single element system, if `POSCAR` doesn't exist in the directories: `mp-fcc`, `mp-hcp`, `mp-dhcp`, `mp-bcc`, `mp-diamond`, and `mp-sc`, the package will automatically generate the standard crystal structures **`fcc`**, **`hcp`**, **`dhcp`**, **`bcc`**, **`diamond`**, **`sc`** in the directories above, respectively. In other conditions and for multi-component system (more than 1), if `POSCAR` doesn't exist, the package will terminate and print the error **`no configuration for autotest`**.

After ensuring `POSCAR` file exists in every `confs/mp-*`, the `confs/mp-*/relaxation` directory would be built and when we do
```bash
ls confs/mp-*/relaxation/POSCAR
```
the output should be
```bash
POSCAR -> ../../POSCAR
```
indicating the `confs/mp-*/relaxation/POSCAR` links to `confs/mp-*/POSCAR`.

### VASP relaxation
Take the input example of AlMg in the previous section

**POTCAR**: `confs/mp-*/relaxation/POTCAR` should contain sequentially `vasp/input/POTCAR.al` and `vasp/input/POTCAR.mg`. **Please pay attention to the element sequence in POTCAR**.

**INCAR**: The initial INCAR file needs to be provided by the user and `KSPACING` parameter must be provided to help generate `KPOINTS` file. Besides, users can also apply the parameter in the relaxation part to make the final change on INCAR.

### LAMMPS relaxation
Take the deepmd example of AlMg in the previous section, 

**conf.lmp**: the input configuration file for lammps converted from poscar would exist as `confs/mp-*/relaxation/conf.lmp`.

**in.lammps**: the package would generate the follow `confs/mp-*/relaxation/in.lammps` as:

```txt



