Welcome to the c-world-encode wiki!

encode/dekkerlab Hi-C HDF5 file format spec:

hdf.dataset
* interactions - 2d numpy array, matrix container
* * dd
* * shape=(n,n) dtype=float64, compression=gzip, chunks=(blocksize,blocksize)
* chrs
* chr_bin_range
* bin_positions



hdf.attr
* genome