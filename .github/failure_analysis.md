# Automated Test Failure Analysis

**Generated:** 2026-12-14T22:23:14.209420+00:00
**Workflow Run:** https://github.com/mfkiwl/pySDC/actions/runs/49404568719

## Summary

- Total Jobs: 30
- Failed Jobs: 12

## Failed Jobs

### 1. user_monodomain_tests_linux

- **Job ID:** 152063160316
- **Started:** 2026-12-14T22:05:44Z
- **Completed:** 2026-12-14T22:06:44Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/49404568719/job/152063160316)

No specific error messages extracted. Check job logs for details.

### 2. user_firedrake_tests

- **Job ID:** 152063160808
- **Started:** 2026-12-14T22:05:45Z
- **Completed:** 2026-12-14T22:08:55Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/49404568719/job/152063160808)

#### Error Details

**Error 1:**
```
2026-12-14T22:06:49.6628362Z collecting ... collected 4194 items / 4157 deselected / 37 selected
2026-12-14T22:06:49.6628692Z 
2026-12-14T22:06:51.9692243Z ../../../../repositories/pySDC/pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_polynomial_error_firedrake FAILED [  2%]
2026-12-14T22:06:51.9869585Z ../../../../repositories/pySDC/pySDC/tests/test_datatypes/test_firedrake_mesh.py::test_addition PASSED [  5%]
2026-12-14T22:06:51.9937212Z ../../../../repositories/pySDC/p
```

**Error 2:**
```
2026-12-14T22:08:38.0257168Z ../../../../repositories/pySDC/pySDC/tests/test_helpers/test_gusto_coupling.py::test_pySDC_integrator_MSSDC[False-1] PASSED [ 70%]
2026-12-14T22:08:39.4334956Z ../../../../repositories/pySDC/pySDC/tests/test_helpers/test_gusto_coupling.py::test_pySDC_integrator_MSSDC[False-4] PASSED [ 72%]
2026-12-14T22:08:39.4712609Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[0] FAILED [ 75%]
2026-12-14T22:08:39.4894463Z ../../
```

**Error 3:**
```
2026-12-14T22:08:39.4334956Z ../../../../repositories/pySDC/pySDC/tests/test_helpers/test_gusto_coupling.py::test_pySDC_integrator_MSSDC[False-4] PASSED [ 72%]
2026-12-14T22:08:39.4712609Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[0] FAILED [ 75%]
2026-12-14T22:08:39.4894463Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[3.14] FAILED [ 78%]
2026-12-14T22:08:39.5060370Z ../../../../reposi
```

**Error 4:**
```
2026-12-14T22:08:39.4712609Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[0] FAILED [ 75%]
2026-12-14T22:08:39.4894463Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[3.14] FAILED [ 78%]
2026-12-14T22:08:39.5060370Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_eval_f FAILED [ 81%]
2026-12-14T22:08:39.5215988Z ../../../../repositories/pySDC/pySDC/tests
```

**Error 5:**
```
2026-12-14T22:08:39.4894463Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[3.14] FAILED [ 78%]
2026-12-14T22:08:39.5060370Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_eval_f FAILED [ 81%]
2026-12-14T22:08:39.5215988Z ../../../../repositories/pySDC/pySDC/tests/test_transfer_classes/test_firedrake_transfer.py::test_Firedrake_transfer FAILED [ 83%]
2026-12-14T22:08:39.5361842Z ../../../../repositories/py
```

### 3. project_cpu_tests_linux (Resilience)

- **Job ID:** 152063160889
- **Started:** 2026-12-14T22:08:00Z
- **Completed:** 2026-12-14T22:08:44Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/49404568719/job/152063160889)

No specific error messages extracted. Check job logs for details.

### 4. user_cpu_tests_linux (petsc, 3.10)

- **Job ID:** 152063160941
- **Started:** 2026-12-14T22:05:45Z
- **Completed:** 2026-12-14T22:06:48Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/49404568719/job/152063160941)

No specific error messages extracted. Check job logs for details.

### 5. user_cpu_tests_linux (mpi4py, 3.12)

- **Job ID:** 152063160978
- **Started:** 2026-12-14T22:05:45Z
- **Completed:** 2026-12-14T22:06:44Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/49404568719/job/152063160978)

No specific error messages extracted. Check job logs for details.

### 6. user_cpu_tests_linux (base, 3.11)

- **Job ID:** 152063160979
- **Started:** 2026-12-14T22:06:57Z
- **Completed:** 2026-12-14T22:10:01Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/49404568719/job/152063160979)

#### Error Details

**Error 1:**
```
2026-12-14T22:08:20.1279424Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-3] PASSED [ 15%]
2026-12-14T22:08:20.1536456Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-4] PASSED [ 15%]
2026-12-14T22:08:20.2349362Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-12-14T22:08:20.2521108Z pySDC/test
```

**Error 2:**
```
2026-12-14T22:08:20.1536456Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-4] PASSED [ 15%]
2026-12-14T22:08:20.2349362Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-12-14T22:08:20.2521108Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-12-14T22:08:20.2693596Z pySDC/te
```

**Error 3:**
```
2026-12-14T22:08:20.2349362Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-12-14T22:08:20.2521108Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-12-14T22:08:20.2693596Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-12-14T22:08:20.2862902Z pySDC/
```

**Error 4:**
```
2026-12-14T22:08:20.2521108Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-12-14T22:08:20.2693596Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-12-14T22:08:20.2862902Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-5] FAILED [ 15%]
2026-12-14T22:08:20.3034938Z pySDC/
```

**Error 5:**
```
2026-12-14T22:08:20.2693596Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-12-14T22:08:20.2862902Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-5] FAILED [ 15%]
2026-12-14T22:08:20.3034938Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-GAUSS-2] FAILED [ 15%]
2026-12-14T22:08:20.3203139Z pySDC/tests/
```

### 7. user_cpu_tests_linux (base, 3.13)

- **Job ID:** 152063161023
- **Started:** 2026-12-14T22:07:54Z
- **Completed:** 2026-12-14T22:10:09Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/49404568719/job/152063161023)

#### Error Details

**Error 1:**
```
2026-12-14T22:09:10.4775259Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-3] PASSED [ 15%]
2026-12-14T22:09:10.4943904Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-4] PASSED [ 15%]
2026-12-14T22:09:10.5269865Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-12-14T22:09:10.5387714Z pySDC/test
```

**Error 2:**
```
2026-12-14T22:09:10.4943904Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-4] PASSED [ 15%]
2026-12-14T22:09:10.5269865Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-12-14T22:09:10.5387714Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-12-14T22:09:10.5500652Z pySDC/te
```

**Error 3:**
```
2026-12-14T22:09:10.5269865Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-12-14T22:09:10.5387714Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-12-14T22:09:10.5500652Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-12-14T22:09:10.5621858Z pySDC/
```

**Error 4:**
```
2026-12-14T22:09:10.5387714Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-12-14T22:09:10.5500652Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-12-14T22:09:10.5621858Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-5] FAILED [ 15%]
2026-12-14T22:09:10.6138481Z pySDC/
```

**Error 5:**
```
2026-12-14T22:09:10.5500652Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-12-14T22:09:10.5621858Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-5] FAILED [ 15%]
2026-12-14T22:09:10.6138481Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-GAUSS-2] FAILED [ 15%]
2026-12-14T22:09:10.6257011Z pySDC/tests/
```

### 8. project_cpu_tests_linux (DAE)

- **Job ID:** 152063161071
- **Started:** 2026-12-14T22:05:45Z
- **Completed:** 2026-12-14T22:08:26Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/49404568719/job/152063161071)

#### Error Details

**Error 1:**
```
2026-12-14T22:08:22.0493300Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC[4] PASSED [ 94%]
2026-12-14T22:08:22.1579370Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC[5] PASSED [ 94%]
2026-12-14T22:08:22.2891583Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC_detection[3] FAILED [ 95%]
2026-12-14T22:08:22.4092457Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC_detection[4] FAILED [ 96%]
2026
```

**Error 2:**
```
2026-12-14T22:08:22.1579370Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC[5] PASSED [ 94%]
2026-12-14T22:08:22.2891583Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC_detection[3] FAILED [ 95%]
2026-12-14T22:08:22.4092457Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC_detection[4] FAILED [ 96%]
2026-12-14T22:08:22.5389607Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC_detection[5] FAILED [
```

**Error 3:**
```
2026-12-14T22:08:22.2891583Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC_detection[3] FAILED [ 95%]
2026-12-14T22:08:22.4092457Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC_detection[4] FAILED [ 96%]
2026-12-14T22:08:22.5389607Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC_detection[5] FAILED [ 97%]
2026-12-14T22:08:22.5448853Z pySDC/projects/DAE/tests/test_problems.py::test_WSCC9_evaluation PASSED  [ 98%]
2026
```

**Error 4:**
```
2026-12-14T22:08:24.5046881Z >                           self.log(f"Located Switch at time {self.status.t_switch:.15f} is outside the range", S)
2026-12-14T22:08:24.5047485Z                                                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^
2026-12-14T22:08:24.5048289Z E                           TypeError: unsupported format string passed to numpy.ndarray.__format__
2026-12-14T22:08:24.5048743Z 
2026-12-14T22:08:24.5048987Z pySDC/projects/PinTSimE/switch_estimator.py:161:
```

**Error 5:**
```
2026-12-14T22:08:24.5132905Z >                           self.log(f"Located Switch at time {self.status.t_switch:.15f} is outside the range", S)
2026-12-14T22:08:24.5133453Z                                                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^
2026-12-14T22:08:24.5133984Z E                           TypeError: unsupported format string passed to numpy.ndarray.__format__
2026-12-14T22:08:24.5134361Z 
2026-12-14T22:08:24.5134556Z pySDC/projects/PinTSimE/switch_estimator.py:161:
```

### 9. user_cpu_tests_linux (pytorch, 3.10)

- **Job ID:** 152063161178
- **Started:** 2026-12-14T22:06:44Z
- **Completed:** 2026-12-14T22:07:44Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/49404568719/job/152063161178)

No specific error messages extracted. Check job logs for details.

### 10. user_cpu_tests_linux (base, 3.12)

- **Job ID:** 152063161274
- **Started:** 2026-12-14T22:07:46Z
- **Completed:** 2026-12-14T22:09:48Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/49404568719/job/152063161274)

#### Error Details

**Error 1:**
```
2026-12-14T22:08:52.9975167Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-3] PASSED [ 15%]
2026-12-14T22:08:53.0113653Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-4] PASSED [ 15%]
2026-12-14T22:08:53.0617490Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-12-14T22:08:53.0723280Z pySDC/test
```

**Error 2:**
```
2026-12-14T22:08:53.0113653Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-4] PASSED [ 15%]
2026-12-14T22:08:53.0617490Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-12-14T22:08:53.0723280Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-12-14T22:08:53.0822301Z pySDC/te
```

**Error 3:**
```
2026-12-14T22:08:53.0617490Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-12-14T22:08:53.0723280Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-12-14T22:08:53.0822301Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-12-14T22:08:53.0921260Z pySDC/
```

**Error 4:**
```
2026-12-14T22:08:53.0723280Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-12-14T22:08:53.0822301Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-12-14T22:08:53.0921260Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-5] FAILED [ 15%]
2026-12-14T22:08:53.1616482Z pySDC/
```

**Error 5:**
```
2026-12-14T22:08:53.0822301Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-12-14T22:08:53.0921260Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-5] FAILED [ 15%]
2026-12-14T22:08:53.1616482Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-GAUSS-2] FAILED [ 15%]
2026-12-14T22:08:53.1731207Z pySDC/tests/
```

### 11. user_cpu_tests_linux (petsc, 3.11)

- **Job ID:** 152063161558
- **Started:** 2026-12-14T22:08:57Z
- **Completed:** 2026-12-14T22:09:59Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/49404568719/job/152063161558)

No specific error messages extracted. Check job logs for details.

### 12. project_cpu_tests_linux (PinTSimE)

- **Job ID:** 152063161604
- **Started:** 2026-12-14T22:08:44Z
- **Completed:** 2026-12-14T22:09:56Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/49404568719/job/152063161604)

#### Error Details

**Error 1:**
```
2026-12-14T22:09:29.5122951Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionBoundary[4] PASSED [ 11%]
2026-12-14T22:09:29.5161941Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionBoundary[5] PASSED [ 13%]
2026-12-14T22:09:29.5813416Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-08] FAILED [ 15%]
2026-12-14T22:09:29.6106797Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-09] FAIL
```

**Error 2:**
```
2026-12-14T22:09:29.5161941Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionBoundary[5] PASSED [ 13%]
2026-12-14T22:09:29.5813416Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-08] FAILED [ 15%]
2026-12-14T22:09:29.6106797Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-09] FAILED [ 18%]
2026-12-14T22:09:29.6376825Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e
```

**Error 3:**
```
2026-12-14T22:09:29.5813416Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-08] FAILED [ 15%]
2026-12-14T22:09:29.6106797Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-09] FAILED [ 18%]
2026-12-14T22:09:29.6376825Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-10] FAILED [ 20%]
2026-12-14T22:09:29.6651481Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOB
```

**Error 4:**
```
2026-12-14T22:09:29.6106797Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-09] FAILED [ 18%]
2026-12-14T22:09:29.6376825Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-10] FAILED [ 20%]
2026-12-14T22:09:29.6651481Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-11] FAILED [ 22%]
2026-12-14T22:09:29.6933143Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOB
```

**Error 5:**
```
2026-12-14T22:09:29.6376825Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-10] FAILED [ 20%]
2026-12-14T22:09:29.6651481Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-11] FAILED [ 22%]
2026-12-14T22:09:29.6933143Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-12] FAILED [ 25%]
2026-12-14T22:09:29.7213060Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOB
```

## Recommended Actions

1. Review the error messages above
2. Check if this is a known issue in recent commits
3. Review the full logs linked above for complete context
4. Consider if this is related to:
   - Dependency updates (check recent dependency changes)
   - Environment configuration issues
   - Test infrastructure problems
   - Flaky tests that need to be fixed
5. If needed, manually investigate and apply fixes to this PR

## How to Use This PR

This PR was automatically created to help investigate test failures. You can:

- Use this PR to track the investigation
- Add commits with fixes directly to this branch
- Close this PR if the issue is resolved elsewhere
- Convert this to an issue if it needs more discussion
