There is an individual module `refine` in the package to help generate the starting configuration `POSCAR` and other input files are generated in the same way as that of `EOS: make`. Here we take the example in the previous section to explain the steps of generating `POSCAR` file for `refine`.

**Step 1.** Check if the `init_from_suffix` directory exists or not, that is to check if `confs/mp-*/eos_00` exists or not. If the directory does not exist, there will be an error **"the init_from directory does not exist for refine"** printed out. 

Then we come to check if the task number in `confs/mp-*/eos_00` is equal to that determined from `vol_start`, `vol_end`, and `vol_step` (in this case 40) or not. If not, there will be an error **"refine tasks not equal to init"**.

**Step 2.** According to the task number determined above (40), 40 tasks `confs/mp-*/eos_01/task.000000`,...,`confs/mp-*/eos_01/task.000039` will be generated. If there are input files including `INCAR`, `POTCAR`, `POSCAR.orig`, `POSCAR`, `conf.lmp`, `in.lammps` in it, they will be deleted to avoid redundancy.

**Step 3.** At last, the corresponding `POSCAR` file will be generated in every task directory. For example, in `confs/mp-*/eos_01/task.000000`, we will check if `confs/mp-*/eos_00/task.000000` exists or not. If not, an error will be printed **"the init_from_task directory does not exist for refine"**. 

Then if `CONTCAR` exists in `confs/mp-*/eos_00/task.000000`, `confs/mp-*/eos_01/task.000000/POSCAR` would link to it. If not, `confs/mp-*/eos_01/task.000000/POSCAR` would try to find `confs/mp-*/eos_00/task.000000/POSCAR` to link. If these two conditions do not happen, there will be an error occurring **"no CONTCAR or POSCAR in the init_from directory"**.