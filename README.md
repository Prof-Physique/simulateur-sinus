# Sine Wave Simulator

## Description
This repository contains a simulator for visualizing sine waves. It allows users to generate sine wave signals with varying parameters and observe their behavior in real time.

## Instructions
1. Clone the repository using the following command:
   ```bash
   git clone https://github.com/Prof-Physique/simulateur-sinus.git
   ```
2. Navigate to the project directory:
   ```bash
   cd simulateur-sinus
   ```
3. Run the simulator by executing:
   ```bash
   python simulate.py
   ```

## Parameter Explanations
- `frequency`: The frequency of the sine wave in Hertz (Hz). This determines how many cycles the wave completes in one second.
- `amplitude`: The maximum height of the wave. This affects the range of values the wave can take.
- `phase`: The phase shift of the wave in radians. This shifts the wave left or right on the time axis.
- `duration`: The total time for which the wave is simulated in seconds.

## Comments
- This simulator is built using Python and visualizes the output using Matplotlib.
- Ensure you have the necessary libraries installed. You can install them using:
   ```bash
   pip install -r requirements.txt
   ```
- Feel free to modify the parameters to explore how they affect the sine wave.
- Contribution to the project is welcome! Please submit a pull request for any improvements or features you would like to add.