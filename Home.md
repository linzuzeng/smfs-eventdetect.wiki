# Data Format

The folder for data (.np) files should be specified with `--datafolder`.

Each .np file is a SMFS trace shaped in [3,n] where the n is the number of the sample points. The first dimension is for extension (displacement) signal, the second is for the force signal, and the last is for the annotation which should be either zero or one.

The maximum range of the force and displacement in the dataset should be given by using `--source_scale`. Similarly the `--source_bias` is for correcting the bias.
