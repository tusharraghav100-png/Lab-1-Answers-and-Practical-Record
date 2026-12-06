CSE103 Lab 1 — Answers and Practical Record
Student: Tushar Raghav
University: K.R. Mangalam University
Course: CSE103
Coverage: Subproblems 1.1–1.6
Overview
This repository/document set covers six introductory computer systems and programming exercises:
1. 1.1 — CPU, memory and storage specifications: Identify processor, RAM, and primary storage details using Windows utilities or Linux commands.
2. 1.2 — Binary and decimal conversions using Python: Convert decimal integers to binary and binary strings to decimal with input validation.
3. 1.3 — Running processes and memory usage: Record top processes, PIDs, CPU/RAM use, and system memory/swap information.
4. 1.4 — Files and storage organisation: Create a directory hierarchy, inspect file types and sizes, and record disk usage.
5. 1.5 — Algorithms and flowcharts: Design solutions for largest of three numbers, prime checking, and factorial.
6. 1.6 — Compilation and interpretation: Compare C compilation and Python execution.
Files
- CSE103_LAB1_Answers_Subproblems_1.1_to_1.6_Tushar_Raghav.pdf — complete answer document with procedures, code, observation tables, sample runs, algorithms, flowchart descriptions, comparisons, and conclusions.
- README_CSE103_LAB1.md — this project overview.
Important Before Submission
Some observations are specific to the computer used and cannot be filled accurately from a generic template. Enter the actual values from your workstation for:
- CPU manufacturer, model, base speed, and core count.
- RAM capacity, generation, and speed.
- Storage technology, interface, and formatted capacity.
- Top three processes by memory and CPU, their PIDs, and system memory/swap values.
- File sizes, disk capacity, used space, and available space.
Do not submit invented readings. Use Task Manager on Windows or the Linux commands below.
Useful Linux Commands
# Hardware
lscpu
free -h
lsblk -o NAME,MODEL,SIZE,ROTA,TYPE,TRAN
df -h

# Processes
top
ps aux --sort=-%mem | head -n 4
ps aux --sort=-%cpu | head -n 4

# File system
mkdir -p ~/Storage_Analysis/{Documents,Images,Media}
find ~/Storage_Analysis -maxdepth 2 -print
ls -lh ~/Storage_Analysis/Documents
du -sh ~/Storage_Analysis
Python Conversion Program
The PDF includes a corrected Python script for both conversion directions:
- D2B: decimal integer to binary string without a 0b prefix.
- B2D: binary string to decimal integer.
- Invalid digits and invalid conversion choices are rejected.
Notes
- The touch command creates empty files. Use real image and media samples when recording actual file types and sizes.
- Process rankings and resource values change over time. Record them during the practical session.
- The PDF includes sample outputs for reproducible program examples, but system-specific measurements must be replaced with your own observations.
- Flowcharts are represented as text diagrams in the PDF; redraw them using the standard symbols if your instructor requires graphical flowchart shapes.
End of README
