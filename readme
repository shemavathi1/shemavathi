
Step 1: Open the Python Project

        Open the extracted project folder named final_code in Visual Studio Code or any Python IDE.

Step 2: Install Required Libraries

        Open Command Prompt or VS Code terminal inside the project folder and execute:

        pip install -r requirements.txt

Step 3: Identify the Main Python Files

        The project contains two main Python files:

        - sim.py – Performs network simulation and generates experimental results.
        - analyze.py – Analyzes simulation results and generates statistical graphs.

Step 4: Configure Simulation Settings

        The simulation supports the following parameters:
        - --runs: Number of simulation repetitions.
        - --scenarios: Simulation scenarios.
        - --nodes: Number of network nodes.
        - --modes: Simulation methods (fixed, periodic, adaptive).
        - --output: Output folder.
        - --theta: Threshold values.

Step 5: Run the Simulation

        For a quick test:
        python sim.py --seconds 5 --memory 5 --iterations 5 --scenarios 1 --modes adaptive --output smoke_test

        For the main experiment:
        python sim.py --runs 30 --scenarios 1 2 3 4 5 6 --output results

Step 6: View Terminal Output

        During execution, the program displays:
        - Packet Delivery Ratio (PDR).
        - Throughput (kbps).
        - Average delay (ms).
        - Energy consumption (J).
        - Control overhead.
        - Network reconfigurations.
        - Optimization and routing execution time.

Step 7: Analyze the Results

        After completing the simulation, execute:
        python analyze.py results

Step 8: Evaluation and Output

        The analysis generates statistical performance measures, including mean, standard deviation, 95% confidence intervals and paired statistical tests.

Step 9: Automatically Saved Outputs

        The output folder contains:
        - runs.csv – Complete simulation results.
        - Trace CSV files – Time-step simulation information.
        - summary.csv – Statistical performance summary.
        - paired_tests.csv – Statistical comparison results.
        - PNG graphs – Comparative performance visualizations.

        All results are automatically saved in the specified output folder and can be viewed using Microsoft Excel and any image viewer.


