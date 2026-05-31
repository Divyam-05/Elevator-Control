# Elevator-Control-Optimization-Engine
Multi-elevator scheduling system in C using POSIX threads, semaphores, and shared memory. Supports 1000+ concurrent requests, includes secure inter-process authorization, compares FCFS/SCAN/LOOK algorithms, and provides an HTML5/JS visualizer for real-time elevator states.

## Visualizer

`visualizer.html` is a dependency-free HTML5 canvas viewer for the simulation. Open it directly in any browser.

The C program writes a per-turn trace to `output.txt` (see `log_elevator_state` in `progg_updated.c`); drag that file onto the page to replay the run, or click **Load built-in sample run** to see it work without running the simulation. Controls: play/pause, step, turn scrubber, and speed (Space / ← / → also work). Each car is colored by direction, with a live load bar and waiting-rider markers.
