### Prerequisites

Before you can build and run the FASTSolver, you need to have the following software installed on your system:

- GCC or any compatible C/C++ compiler
- CMake
- Make

### Installation

Follow these steps to install and build the project:

1. Clone the repository:
    ```sh
    git clone https://github.com/Yin169/FASTSolver.git
    cd FASTSolver
    ```

2. Create a build directory and navigate to it:
    ```sh
    mkdir build
    cd build
    ```

3. Run CMake to configure the project:
    ```sh
    cmake ..
    ```

4. Build the project using Make:
    ```sh
    make
    ```

### Running the Solver

Once the project is built, you can run the solver using the following command:

```sh
./build/solver_executable [options]