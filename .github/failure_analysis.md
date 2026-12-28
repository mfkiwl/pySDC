# Automated Test Failure Analysis

**Generated:** 2026-12-28T14:17:13.867061+00:00
**Workflow Run:** https://github.com/mfkiwl/pySDC/actions/runs/52309967240

## Summary

- Total Jobs: 30
- Failed Jobs: 12

## Failed Jobs

### 1. user_firedrake_tests

- **Job ID:** 161777820873
- **Started:** 2026-12-28T13:58:26Z
- **Completed:** 2026-12-28T14:02:38Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/52309967240/job/161777820873)

#### Error Details

**Error 1:**
```
2026-12-28T13:59:34.2715992Z collecting ... collected 4194 items / 4157 deselected / 37 selected
2026-12-28T13:59:34.2716389Z 
2026-12-28T13:59:37.6836443Z ../../../../repositories/pySDC/pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_polynomial_error_firedrake FAILED [  2%]
2026-12-28T13:59:37.7057971Z ../../../../repositories/pySDC/pySDC/tests/test_datatypes/test_firedrake_mesh.py::test_addition PASSED [  5%]
2026-12-28T13:59:37.7149100Z ../../../../repositories/pySDC/p
```

**Error 2:**
```
2026-12-28T14:02:14.7975125Z ../../../../repositories/pySDC/pySDC/tests/test_helpers/test_gusto_coupling.py::test_pySDC_integrator_MSSDC[False-1] PASSED [ 70%]
2026-12-28T14:02:18.6345904Z ../../../../repositories/pySDC/pySDC/tests/test_helpers/test_gusto_coupling.py::test_pySDC_integrator_MSSDC[False-4] PASSED [ 72%]
2026-12-28T14:02:18.6959275Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[0] FAILED [ 75%]
2026-12-28T14:02:18.7190362Z ../../
```

**Error 3:**
```
2026-12-28T14:02:18.6345904Z ../../../../repositories/pySDC/pySDC/tests/test_helpers/test_gusto_coupling.py::test_pySDC_integrator_MSSDC[False-4] PASSED [ 72%]
2026-12-28T14:02:18.6959275Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[0] FAILED [ 75%]
2026-12-28T14:02:18.7190362Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[3.14] FAILED [ 78%]
2026-12-28T14:02:18.7418529Z ../../../../reposi
```

**Error 4:**
```
2026-12-28T14:02:18.6959275Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[0] FAILED [ 75%]
2026-12-28T14:02:18.7190362Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[3.14] FAILED [ 78%]
2026-12-28T14:02:18.7418529Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_eval_f FAILED [ 81%]
2026-12-28T14:02:18.7638748Z ../../../../repositories/pySDC/pySDC/tests
```

**Error 5:**
```
2026-12-28T14:02:18.7190362Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[3.14] FAILED [ 78%]
2026-12-28T14:02:18.7418529Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_eval_f FAILED [ 81%]
2026-12-28T14:02:18.7638748Z ../../../../repositories/pySDC/pySDC/tests/test_transfer_classes/test_firedrake_transfer.py::test_Firedrake_transfer FAILED [ 83%]
2026-12-28T14:02:18.7853653Z ../../../../repositories/py
```

### 2. user_cpu_tests_linux (fenics, 3.11)

- **Job ID:** 161777821147
- **Started:** 2026-12-28T13:58:25Z
- **Completed:** 2026-12-28T13:59:24Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/52309967240/job/161777821147)

No specific error messages extracted. Check job logs for details.

### 3. user_monodomain_tests_linux

- **Job ID:** 161777821409
- **Started:** 2026-12-28T13:58:26Z
- **Completed:** 2026-12-28T13:59:16Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/52309967240/job/161777821409)

No specific error messages extracted. Check job logs for details.

### 4. user_cpu_tests_linux (base, 3.13)

- **Job ID:** 161777821549
- **Started:** 2026-12-28T13:59:31Z
- **Completed:** 2026-12-28T14:02:22Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/52309967240/job/161777821549)

#### Error Details

**Error 1:**
```
2026-12-28T14:00:50.0358402Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-3] PASSED [ 15%]
2026-12-28T14:00:50.0595986Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-4] PASSED [ 15%]
2026-12-28T14:00:50.1152059Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-12-28T14:00:50.1304177Z pySDC/test
```

**Error 2:**
```
2026-12-28T14:00:50.0595986Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-4] PASSED [ 15%]
2026-12-28T14:00:50.1152059Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-12-28T14:00:50.1304177Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-12-28T14:00:50.1456208Z pySDC/te
```

**Error 3:**
```
2026-12-28T14:00:50.1152059Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-12-28T14:00:50.1304177Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-12-28T14:00:50.1456208Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-12-28T14:00:50.1615218Z pySDC/
```

**Error 4:**
```
2026-12-28T14:00:50.1304177Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-12-28T14:00:50.1456208Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-12-28T14:00:50.1615218Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-5] FAILED [ 15%]
2026-12-28T14:00:50.2120315Z pySDC/
```

**Error 5:**
```
2026-12-28T14:00:50.1456208Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-12-28T14:00:50.1615218Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-5] FAILED [ 15%]
2026-12-28T14:00:50.2120315Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-GAUSS-2] FAILED [ 15%]
2026-12-28T14:00:50.2277066Z pySDC/tests/
```

### 5. user_cpu_tests_linux (mpi4py, 3.13)

- **Job ID:** 161777821606
- **Started:** 2026-12-28T13:59:59Z
- **Completed:** 2026-12-28T14:00:43Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/52309967240/job/161777821606)

No specific error messages extracted. Check job logs for details.

### 6. user_cpu_tests_linux (mpi4py, 3.12)

- **Job ID:** 161777821608
- **Started:** 2026-12-28T13:58:26Z
- **Completed:** 2026-12-28T13:59:20Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/52309967240/job/161777821608)

No specific error messages extracted. Check job logs for details.

### 7. project_cpu_tests_linux (RayleighBenard)

- **Job ID:** 161777821610
- **Started:** 2026-12-28T13:59:22Z
- **Completed:** 2026-12-28T14:00:06Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/52309967240/job/161777821610)

No specific error messages extracted. Check job logs for details.

### 8. user_cpu_tests_linux (base, 3.12)

- **Job ID:** 161777821627
- **Started:** 2026-12-28T14:00:39Z
- **Completed:** 2026-12-28T14:03:47Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/52309967240/job/161777821627)

#### Error Details

**Error 1:**
```
2026-12-28T14:02:10.9264260Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-3] PASSED [ 15%]
2026-12-28T14:02:10.9513168Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-4] PASSED [ 15%]
2026-12-28T14:02:11.0113385Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-12-28T14:02:11.0297846Z pySDC/test
```

**Error 2:**
```
2026-12-28T14:02:10.9513168Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-4] PASSED [ 15%]
2026-12-28T14:02:11.0113385Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-12-28T14:02:11.0297846Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-12-28T14:02:11.0475719Z pySDC/te
```

**Error 3:**
```
2026-12-28T14:02:11.0113385Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-12-28T14:02:11.0297846Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-12-28T14:02:11.0475719Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-12-28T14:02:11.0657271Z pySDC/
```

**Error 4:**
```
2026-12-28T14:02:11.0297846Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-12-28T14:02:11.0475719Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-12-28T14:02:11.0657271Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-5] FAILED [ 15%]
2026-12-28T14:02:11.0847988Z pySDC/
```

**Error 5:**
```
2026-12-28T14:02:11.0475719Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-12-28T14:02:11.0657271Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-5] FAILED [ 15%]
2026-12-28T14:02:11.0847988Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-GAUSS-2] FAILED [ 15%]
2026-12-28T14:02:11.1530956Z pySDC/tests/
```

### 9. user_cpu_tests_linux (base, 3.11)

- **Job ID:** 161777821645
- **Started:** 2026-12-28T13:59:35Z
- **Completed:** 2026-12-28T14:02:43Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/52309967240/job/161777821645)

#### Error Details

**Error 1:**
```
2026-12-28T14:01:00.6392582Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-3] PASSED [ 15%]
2026-12-28T14:01:00.6662105Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-4] PASSED [ 15%]
2026-12-28T14:01:00.7504417Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-12-28T14:01:00.7695084Z pySDC/test
```

**Error 2:**
```
2026-12-28T14:01:00.6662105Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-4] PASSED [ 15%]
2026-12-28T14:01:00.7504417Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-12-28T14:01:00.7695084Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-12-28T14:01:00.7874903Z pySDC/te
```

**Error 3:**
```
2026-12-28T14:01:00.7504417Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-12-28T14:01:00.7695084Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-12-28T14:01:00.7874903Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-12-28T14:01:00.8068408Z pySDC/
```

**Error 4:**
```
2026-12-28T14:01:00.7695084Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-12-28T14:01:00.7874903Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-12-28T14:01:00.8068408Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-5] FAILED [ 15%]
2026-12-28T14:01:00.8258483Z pySDC/
```

**Error 5:**
```
2026-12-28T14:01:00.7874903Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-12-28T14:01:00.8068408Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-5] FAILED [ 15%]
2026-12-28T14:01:00.8258483Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-GAUSS-2] FAILED [ 15%]
2026-12-28T14:01:00.8436490Z pySDC/tests/
```

### 10. user_cpu_tests_linux (pytorch, 3.10)

- **Job ID:** 161777821659
- **Started:** 2026-12-28T14:00:43Z
- **Completed:** 2026-12-28T14:01:39Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/52309967240/job/161777821659)

No specific error messages extracted. Check job logs for details.

### 11. project_cpu_tests_linux (PinTSimE)

- **Job ID:** 161777821678
- **Started:** 2026-12-28T13:59:26Z
- **Completed:** 2026-12-28T14:00:29Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/52309967240/job/161777821678)

#### Error Details

**Error 1:**
```
2026-12-28T14:00:08.4099035Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionBoundary[4] PASSED [ 11%]
2026-12-28T14:00:08.4132243Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionBoundary[5] PASSED [ 13%]
2026-12-28T14:00:08.4650780Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-08] FAILED [ 15%]
2026-12-28T14:00:08.4898908Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-09] FAIL
```

**Error 2:**
```
2026-12-28T14:00:08.4132243Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionBoundary[5] PASSED [ 13%]
2026-12-28T14:00:08.4650780Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-08] FAILED [ 15%]
2026-12-28T14:00:08.4898908Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-09] FAILED [ 18%]
2026-12-28T14:00:08.5134952Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e
```

**Error 3:**
```
2026-12-28T14:00:08.4650780Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-08] FAILED [ 15%]
2026-12-28T14:00:08.4898908Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-09] FAILED [ 18%]
2026-12-28T14:00:08.5134952Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-10] FAILED [ 20%]
2026-12-28T14:00:08.5363402Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOB
```

**Error 4:**
```
2026-12-28T14:00:08.4898908Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-09] FAILED [ 18%]
2026-12-28T14:00:08.5134952Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-10] FAILED [ 20%]
2026-12-28T14:00:08.5363402Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-11] FAILED [ 22%]
2026-12-28T14:00:08.5591882Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOB
```

**Error 5:**
```
2026-12-28T14:00:08.5134952Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-10] FAILED [ 20%]
2026-12-28T14:00:08.5363402Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-11] FAILED [ 22%]
2026-12-28T14:00:08.5591882Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-12] FAILED [ 25%]
2026-12-28T14:00:08.5809809Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOB
```

### 12. project_cpu_tests_linux (DAE)

- **Job ID:** 161777821694
- **Started:** 2026-12-28T14:00:50Z
- **Completed:** 2026-12-28T14:03:48Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/52309967240/job/161777821694)

#### Error Details

**Error 1:**
```
2026-12-28T14:03:43.3587965Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC[4] PASSED [ 94%]
2026-12-28T14:03:43.4883779Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC[5] PASSED [ 94%]
2026-12-28T14:03:43.6513320Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC_detection[3] FAILED [ 95%]
2026-12-28T14:03:43.7957586Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC_detection[4] FAILED [ 96%]
2026
```

**Error 2:**
```
2026-12-28T14:03:43.4883779Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC[5] PASSED [ 94%]
2026-12-28T14:03:43.6513320Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC_detection[3] FAILED [ 95%]
2026-12-28T14:03:43.7957586Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC_detection[4] FAILED [ 96%]
2026-12-28T14:03:43.9509633Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC_detection[5] FAILED [
```

**Error 3:**
```
2026-12-28T14:03:43.6513320Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC_detection[3] FAILED [ 95%]
2026-12-28T14:03:43.7957586Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC_detection[4] FAILED [ 96%]
2026-12-28T14:03:43.9509633Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC_detection[5] FAILED [ 97%]
2026-12-28T14:03:43.9571373Z pySDC/projects/DAE/tests/test_problems.py::test_WSCC9_evaluation PASSED  [ 98%]
2026
```

**Error 4:**
```
2026-12-28T14:03:46.3219725Z >                           self.log(f"Located Switch at time {self.status.t_switch:.15f} is outside the range", S)
2026-12-28T14:03:46.3220269Z                                                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^
2026-12-28T14:03:46.3220773Z E                           TypeError: unsupported format string passed to numpy.ndarray.__format__
2026-12-28T14:03:46.3221145Z 
2026-12-28T14:03:46.3221328Z pySDC/projects/PinTSimE/switch_estimator.py:161:
```

**Error 5:**
```
2026-12-28T14:03:46.3284950Z >                           self.log(f"Located Switch at time {self.status.t_switch:.15f} is outside the range", S)
2026-12-28T14:03:46.3285327Z                                                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^
2026-12-28T14:03:46.3285686Z E                           TypeError: unsupported format string passed to numpy.ndarray.__format__
2026-12-28T14:03:46.3285939Z 
2026-12-28T14:03:46.3286074Z pySDC/projects/PinTSimE/switch_estimator.py:161:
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
