# Activity-travel scheduling in stochastic multi-state supernetworks

This repository describes the MATLAB code for the paper:

> Lyu, J., Liao, F., Rasouli, S., & Timmermans, H. J. P. (2022). Activity-travel scheduling in stochastic multi-state supernetworks with spatial and temporal correlations. *Transportmetrica A: Transport Science*, 18(3), 1300–1324. https://doi.org/10.1080/23249935.2021.1937374

## What the code does

The code finds the daily activity-travel schedule with the minimum expected disutility when travel times and activity durations are uncertain and correlated in space and time.

- Builds a multi-state supernetwork for the example in the paper (multi-modal and multi-activity) .
- Approximates the high-dimensional joint distribution of travel times and activity durations with a limited number of support points.
- Generates time-dependent link travel times and activity durations.
- Runs a time-dependent shortest path search that returns the path with the minimum expected disutility.

The variants based on prospect theory and on the min-max criterion are not part of this code.

## Structure of the code

The code is written in MATLAB (tested in R2019a) and consists of four main scripts, run in this order:

| Step | Script | Purpose |
| --- | --- | --- |
| 1 | `SNK_CREATE.m` | Generates the multi-state supernetwork from the settings of the example |
| 2 | `SAMPLES.m` | Samples the support points; the number of support points can be changed |
| 3 | `LINKTT_CREATE.m` | Generates the time-dependent link (route) travel times and activity durations |
| 4 | `SDSP_MED.m` | Finds the shortest path with the minimum expected disutility |

`SAMPLES.m` calls three custom functions written for sampling in high dimensions: `ld_nd_mvncdf.m`, `ld_nd_mvtcdfqmc.m` and `mvnrnd_trn.m`. They follow the method of `mvncdf `and `mvnrnd`. 

## Input files

The settings of the example in the paper are stored in plain text files that the scripts read with `load` or `textread`. They cover six groups:

| Group | Files |
| --- | --- |
| Network | `nodes.txt`, `pvn_car.txt`, `ptn.txt`, `ptn_line.txt`, `park_node.txt`, `route_index.txt` |
| Activity program | `ap_home.txt`, `ap_out.txt`, `act_loc.txt`, `act_node.txt` |
| Parameters | `travel_para.txt`, `duration_para.txt`, `park_para.txt`, `wait_para.txt`, `trans_para.txt`, `timeratio_para.txt` |
| Time settings | `time_zone_1.txt`, `dpt_interval_1.txt` |
| Travel times and activity durations | `freeflow_vd.txt`, `freeflow_vd_1.txt`, `vd_mean.txt`, `vd_mean_1.txt`, `vd_sd.txt`, `vd_sd_1.txt` |
| Correlation settings | `s2t2_cc_1.txt`, `s5t2_cc_1.txt`, `s8t2_cc_1.txt`, `s8t5_cc_1.txt`, `s8t8_cc_1.txt` |

No personal or GPS data are used in this example.

## Availability

The code and the input files are available on request. Please open an issue in this repository.

## Citation

If you use this code, please cite the paper above.
