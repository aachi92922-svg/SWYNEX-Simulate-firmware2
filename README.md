# SWYNEX Task 2: Simulate Firmware (Sensor Monitor, simulated)

Builds on Task 1 (interface spec). All data is synthetic.

## Workflow
practice-data.csv -> simulator.py (simulated read, threshold check) -> simulator-output.csv

## State logic
- ERROR: a field is missing, the sensor is unknown, or a number is invalid or outside 0-100
- ALERT: value > threshold
- NORMAL: value <= threshold

## Files
- simulator.py: simulator code
- practice-data.csv, data-dictionary.csv, mock-input.json: supplied inputs, unchanged
- test-missing.csv, test-invalid.csv: synthetic test inputs
- simulator-output.csv, output-missing.csv, output-invalid.csv: outputs
- validation-results.csv, test-output.txt: evidence

## Run
    python simulator.py
    python simulator.py test-missing.csv output-missing.csv
    python simulator.py test-invalid.csv output-invalid.csv

## Assumptions
- Units: voltage V, current A, temperature degC (not given in the supplied files).
- Range 0-100 is a chosen practice limit.
- A value equal to the threshold is NORMAL.
- The supplied status field is kept as is; it is separate from the computed state.

## Limitations
- No real hardware or timing; rows are processed one after another.
- No hysteresis or debounce, so each sample is judged on its own.
- Reads CSV only.

## Tools
- Python 3, GitHub
- Created with help from an AI assistant (Claude)
