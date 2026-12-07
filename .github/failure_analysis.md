# Automated Test Failure Analysis

**Generated:** 2026-12-07T17:01:25.667786+00:00
**Workflow Run:** https://github.com/mfkiwl/pySDC/actions/runs/47870167642

## Summary

- Total Jobs: 30
- Failed Jobs: 11

## Failed Jobs

### 1. user_cpu_tests_linux (mpi4py, 3.11)

- **Job ID:** 146807188339
- **Started:** 2026-12-07T16:44:34Z
- **Completed:** 2026-12-07T16:45:28Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/47870167642/job/146807188339)

No specific error messages extracted. Check job logs for details.

### 2. project_cpu_tests_linux (AllenCahn_Bayreuth)

- **Job ID:** 146807188464
- **Started:** 2026-12-07T16:44:34Z
- **Completed:** 2026-12-07T16:45:37Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/47870167642/job/146807188464)

No specific error messages extracted. Check job logs for details.

### 3. user_cpu_tests_linux (base, 3.13)

- **Job ID:** 146807188550
- **Started:** 2026-12-07T16:44:34Z
- **Completed:** 2026-12-07T16:47:07Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/47870167642/job/146807188550)

#### Error Details

**Error 1:**
```
2026-12-07T16:45:47.4210221Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-3] PASSED [ 15%]
2026-12-07T16:45:47.4389571Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-4] PASSED [ 15%]
2026-12-07T16:45:47.4861101Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-12-07T16:45:47.4988611Z pySDC/test
```

**Error 2:**
```
2026-12-07T16:45:47.4389571Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-4] PASSED [ 15%]
2026-12-07T16:45:47.4861101Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-12-07T16:45:47.4988611Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-12-07T16:45:47.5109785Z pySDC/te
```

**Error 3:**
```
2026-12-07T16:45:47.4861101Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-12-07T16:45:47.4988611Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-12-07T16:45:47.5109785Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-12-07T16:45:47.5243375Z pySDC/
```

**Error 4:**
```
2026-12-07T16:45:47.4988611Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-12-07T16:45:47.5109785Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-12-07T16:45:47.5243375Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-5] FAILED [ 15%]
2026-12-07T16:45:47.5922077Z pySDC/
```

**Error 5:**
```
2026-12-07T16:45:47.5109785Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-12-07T16:45:47.5243375Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-5] FAILED [ 15%]
2026-12-07T16:45:47.5922077Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-GAUSS-2] FAILED [ 15%]
2026-12-07T16:45:47.6050886Z pySDC/tests/
```

### 4. user_cpu_tests_linux (base, 3.11)

- **Job ID:** 146807188578
- **Started:** 2026-12-07T16:44:34Z
- **Completed:** 2026-12-07T16:47:03Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/47870167642/job/146807188578)

#### Error Details

**Error 1:**
```
2026-12-07T16:45:45.3201566Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-3] PASSED [ 15%]
2026-12-07T16:45:45.3401460Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-4] PASSED [ 15%]
2026-12-07T16:45:45.4055962Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-12-07T16:45:45.4190586Z pySDC/test
```

**Error 2:**
```
2026-12-07T16:45:45.3401460Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-4] PASSED [ 15%]
2026-12-07T16:45:45.4055962Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-12-07T16:45:45.4190586Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-12-07T16:45:45.4319302Z pySDC/te
```

**Error 3:**
```
2026-12-07T16:45:45.4055962Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-12-07T16:45:45.4190586Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-12-07T16:45:45.4319302Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-12-07T16:45:45.4451562Z pySDC/
```

**Error 4:**
```
2026-12-07T16:45:45.4190586Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-12-07T16:45:45.4319302Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-12-07T16:45:45.4451562Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-5] FAILED [ 15%]
2026-12-07T16:45:45.4584175Z pySDC/
```

**Error 5:**
```
2026-12-07T16:45:45.4319302Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-12-07T16:45:45.4451562Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-5] FAILED [ 15%]
2026-12-07T16:45:45.4584175Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-GAUSS-2] FAILED [ 15%]
2026-12-07T16:45:45.4714909Z pySDC/tests/
```

### 5. user_firedrake_tests

- **Job ID:** 146807188647
- **Started:** 2026-12-07T16:44:35Z
- **Completed:** 2026-12-07T16:49:10Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/47870167642/job/146807188647)

#### Error Details

**Error 1:**
```
2026-12-07T16:45:47.6978253Z collecting ... collected 4194 items / 4157 deselected / 37 selected
2026-12-07T16:45:47.6979054Z 
2026-12-07T16:45:51.5062700Z ../../../../repositories/pySDC/pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_polynomial_error_firedrake FAILED [  2%]
2026-12-07T16:45:51.5313645Z ../../../../repositories/pySDC/pySDC/tests/test_datatypes/test_firedrake_mesh.py::test_addition PASSED [  5%]
2026-12-07T16:45:51.5425668Z ../../../../repositories/pySDC/p
```

**Error 2:**
```
2026-12-07T16:48:43.8324380Z ../../../../repositories/pySDC/pySDC/tests/test_helpers/test_gusto_coupling.py::test_pySDC_integrator_MSSDC[False-1] PASSED [ 70%]
2026-12-07T16:48:47.9238293Z ../../../../repositories/pySDC/pySDC/tests/test_helpers/test_gusto_coupling.py::test_pySDC_integrator_MSSDC[False-4] PASSED [ 72%]
2026-12-07T16:48:47.9893315Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[0] FAILED [ 75%]
2026-12-07T16:48:48.0184012Z ../../
```

**Error 3:**
```
2026-12-07T16:48:47.9238293Z ../../../../repositories/pySDC/pySDC/tests/test_helpers/test_gusto_coupling.py::test_pySDC_integrator_MSSDC[False-4] PASSED [ 72%]
2026-12-07T16:48:47.9893315Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[0] FAILED [ 75%]
2026-12-07T16:48:48.0184012Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[3.14] FAILED [ 78%]
2026-12-07T16:48:48.0473840Z ../../../../reposi
```

**Error 4:**
```
2026-12-07T16:48:47.9893315Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[0] FAILED [ 75%]
2026-12-07T16:48:48.0184012Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[3.14] FAILED [ 78%]
2026-12-07T16:48:48.0473840Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_eval_f FAILED [ 81%]
2026-12-07T16:48:48.0726014Z ../../../../repositories/pySDC/pySDC/tests
```

**Error 5:**
```
2026-12-07T16:48:48.0184012Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[3.14] FAILED [ 78%]
2026-12-07T16:48:48.0473840Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_eval_f FAILED [ 81%]
2026-12-07T16:48:48.0726014Z ../../../../repositories/pySDC/pySDC/tests/test_transfer_classes/test_firedrake_transfer.py::test_Firedrake_transfer FAILED [ 83%]
2026-12-07T16:48:48.0967069Z ../../../../repositories/py
```

### 6. user_cpu_tests_linux (base, 3.12)

- **Job ID:** 146807188688
- **Started:** 2026-12-07T16:44:35Z
- **Completed:** 2026-12-07T16:47:42Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/47870167642/job/146807188688)

#### Error Details

**Error 1:**
```
2026-12-07T16:46:03.5501102Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-3] PASSED [ 15%]
2026-12-07T16:46:03.5740233Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-4] PASSED [ 15%]
2026-12-07T16:46:03.6365058Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-12-07T16:46:03.6537566Z pySDC/test
```

**Error 2:**
```
2026-12-07T16:46:03.5740233Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-4] PASSED [ 15%]
2026-12-07T16:46:03.6365058Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-12-07T16:46:03.6537566Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-12-07T16:46:03.6710326Z pySDC/te
```

**Error 3:**
```
2026-12-07T16:46:03.6365058Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-12-07T16:46:03.6537566Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-12-07T16:46:03.6710326Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-12-07T16:46:03.6886007Z pySDC/
```

**Error 4:**
```
2026-12-07T16:46:03.6537566Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-12-07T16:46:03.6710326Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-12-07T16:46:03.6886007Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-5] FAILED [ 15%]
2026-12-07T16:46:03.7066429Z pySDC/
```

**Error 5:**
```
2026-12-07T16:46:03.6710326Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-12-07T16:46:03.6886007Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-5] FAILED [ 15%]
2026-12-07T16:46:03.7066429Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-GAUSS-2] FAILED [ 15%]
2026-12-07T16:46:03.7652464Z pySDC/tests/
```

### 7. user_cpu_tests_linux (petsc, 3.10)

- **Job ID:** 146807188752
- **Started:** 2026-12-07T16:45:44Z
- **Completed:** 2026-12-07T16:46:39Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/47870167642/job/146807188752)

No specific error messages extracted. Check job logs for details.

### 8. user_cpu_tests_linux (pytorch, 3.11)

- **Job ID:** 146807188816
- **Started:** 2026-12-07T16:45:38Z
- **Completed:** 2026-12-07T16:46:52Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/47870167642/job/146807188816)

No specific error messages extracted. Check job logs for details.

### 9. user_cpu_tests_linux (fenics, 3.12)

- **Job ID:** 146807188837
- **Started:** 2026-12-07T16:45:54Z
- **Completed:** 2026-12-07T16:46:55Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/47870167642/job/146807188837)

No specific error messages extracted. Check job logs for details.

### 10. user_cpu_tests_linux (petsc, 3.11)

- **Job ID:** 146807188920
- **Started:** 2026-12-07T16:45:34Z
- **Completed:** 2026-12-07T16:46:29Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/47870167642/job/146807188920)

No specific error messages extracted. Check job logs for details.

### 11. project_cpu_tests_linux (PinTSimE)

- **Job ID:** 146807189080
- **Started:** 2026-12-07T16:45:49Z
- **Completed:** 2026-12-07T16:46:46Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/47870167642/job/146807189080)

#### Error Details

**Error 1:**
```
2026-12-07T16:46:28.7157449Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionBoundary[4] PASSED [ 11%]
2026-12-07T16:46:28.7185145Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionBoundary[5] PASSED [ 13%]
2026-12-07T16:46:28.7640615Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-08] FAILED [ 15%]
2026-12-07T16:46:28.7855276Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-09] FAIL
```

**Error 2:**
```
2026-12-07T16:46:28.7185145Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionBoundary[5] PASSED [ 13%]
2026-12-07T16:46:28.7640615Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-08] FAILED [ 15%]
2026-12-07T16:46:28.7855276Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-09] FAILED [ 18%]
2026-12-07T16:46:28.8057015Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e
```

**Error 3:**
```
2026-12-07T16:46:28.7640615Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-08] FAILED [ 15%]
2026-12-07T16:46:28.7855276Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-09] FAILED [ 18%]
2026-12-07T16:46:28.8057015Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-10] FAILED [ 20%]
2026-12-07T16:46:28.8253561Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOB
```

**Error 4:**
```
2026-12-07T16:46:28.7855276Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-09] FAILED [ 18%]
2026-12-07T16:46:28.8057015Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-10] FAILED [ 20%]
2026-12-07T16:46:28.8253561Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-11] FAILED [ 22%]
2026-12-07T16:46:28.8464131Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOB
```

**Error 5:**
```
2026-12-07T16:46:28.8057015Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-10] FAILED [ 20%]
2026-12-07T16:46:28.8253561Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-11] FAILED [ 22%]
2026-12-07T16:46:28.8464131Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-12] FAILED [ 25%]
2026-12-07T16:46:28.8659554Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOB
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
