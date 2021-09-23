Welcome to the tidal_heating wiki!

# You can run parallel_bilby on the Sarathi cluster by executing the following steps

## Step 1: Environment related

1. Source the environment: 
2. Run the commands after sourcing the environment

`export LD_LIBRARY_PATH=/soft/condor_mpi/lib:$LD_LIBRARY_PATH` <br /> 
`export PATH=/soft/condor_mpi/bin:$PATH` <br /> 
`export MKL_NUM_THREADS="1"` <br /> 
`export MKL_DYNAMIC="FALSE"` <br /> 
`export OMP_NUM_THREADS=1` <br /> 
`export MPI_PER_NODE=16`

## Step 2: Preparation of pickle file

You can create the pickle file by using the executable `parallel_bilby_generation`.  

## Step 3: Condor file for MPI run
### a: sub file



