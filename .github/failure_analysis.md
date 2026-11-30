# Automated Test Failure Analysis

**Generated:** 2026-11-30T16:56:56.441624+00:00
**Workflow Run:** https://github.com/mfkiwl/pySDC/actions/runs/46464606431

## Summary

- Total Jobs: 30
- Failed Jobs: 9

## Failed Jobs

### 1. user_firedrake_tests

- **Job ID:** 142009746249
- **Started:** 2026-11-30T16:40:35Z
- **Completed:** 2026-11-30T16:44:31Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/46464606431/job/142009746249)

#### Error Details

**Error 1:**
```
2026-11-30T16:42:01.3157118Z collecting ... collected 4194 items / 4157 deselected / 37 selected
2026-11-30T16:42:01.3157389Z 
2026-11-30T16:42:04.1026139Z ../../../../repositories/pySDC/pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_polynomial_error_firedrake FAILED [  2%]
2026-11-30T16:42:04.1224781Z ../../../../repositories/pySDC/pySDC/tests/test_datatypes/test_firedrake_mesh.py::test_addition PASSED [  5%]
2026-11-30T16:42:04.1303092Z ../../../../repositories/pySDC/p
```

**Error 2:**
```
2026-11-30T16:44:10.6733682Z ../../../../repositories/pySDC/pySDC/tests/test_helpers/test_gusto_coupling.py::test_pySDC_integrator_MSSDC[False-1] PASSED [ 70%]
2026-11-30T16:44:14.7877321Z ../../../../repositories/pySDC/pySDC/tests/test_helpers/test_gusto_coupling.py::test_pySDC_integrator_MSSDC[False-4] PASSED [ 72%]
2026-11-30T16:44:14.8374731Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[0] FAILED [ 75%]
2026-11-30T16:44:14.8564685Z ../../
```

**Error 3:**
```
2026-11-30T16:44:14.7877321Z ../../../../repositories/pySDC/pySDC/tests/test_helpers/test_gusto_coupling.py::test_pySDC_integrator_MSSDC[False-4] PASSED [ 72%]
2026-11-30T16:44:14.8374731Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[0] FAILED [ 75%]
2026-11-30T16:44:14.8564685Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[3.14] FAILED [ 78%]
2026-11-30T16:44:14.8748107Z ../../../../reposi
```

**Error 4:**
```
2026-11-30T16:44:14.8374731Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[0] FAILED [ 75%]
2026-11-30T16:44:14.8564685Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[3.14] FAILED [ 78%]
2026-11-30T16:44:14.8748107Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_eval_f FAILED [ 81%]
2026-11-30T16:44:14.8918629Z ../../../../repositories/pySDC/pySDC/tests
```

**Error 5:**
```
2026-11-30T16:44:14.8564685Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[3.14] FAILED [ 78%]
2026-11-30T16:44:14.8748107Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_eval_f FAILED [ 81%]
2026-11-30T16:44:14.8918629Z ../../../../repositories/pySDC/pySDC/tests/test_transfer_classes/test_firedrake_transfer.py::test_Firedrake_transfer FAILED [ 83%]
2026-11-30T16:44:14.9082405Z ../../../../repositories/py
```

### 2. project_cpu_tests_linux (parallelSDC_reloaded)

- **Job ID:** 142009746274
- **Started:** 2026-11-30T16:40:34Z
- **Completed:** 2026-11-30T16:41:15Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/46464606431/job/142009746274)

No specific error messages extracted. Check job logs for details.

### 3. project_cpu_tests_linux (RayleighBenard)

- **Job ID:** 142009746395
- **Started:** 2026-11-30T16:41:58Z
- **Completed:** 2026-11-30T16:42:54Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/46464606431/job/142009746395)

No specific error messages extracted. Check job logs for details.

### 4. user_cpu_tests_linux (base, 3.11)

- **Job ID:** 142009746400
- **Started:** 2026-11-30T16:40:35Z
- **Completed:** 2026-11-30T16:43:04Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/46464606431/job/142009746400)

#### Error Details

**Error 1:**
```
2026-11-30T16:41:46.0067612Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-3] PASSED [ 15%]
2026-11-30T16:41:46.0255369Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-4] PASSED [ 15%]
2026-11-30T16:41:46.0933468Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-11-30T16:41:46.1076881Z pySDC/test
```

**Error 2:**
```
2026-11-30T16:41:46.0255369Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-4] PASSED [ 15%]
2026-11-30T16:41:46.0933468Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-11-30T16:41:46.1076881Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-11-30T16:41:46.1215018Z pySDC/te
```

**Error 3:**
```
2026-11-30T16:41:46.0933468Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-11-30T16:41:46.1076881Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-11-30T16:41:46.1215018Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-11-30T16:41:46.1348298Z pySDC/
```

**Error 4:**
```
2026-11-30T16:41:46.1076881Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-11-30T16:41:46.1215018Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-11-30T16:41:46.1348298Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-5] FAILED [ 15%]
2026-11-30T16:41:46.1484079Z pySDC/
```

**Error 5:**
```
2026-11-30T16:41:46.1215018Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-11-30T16:41:46.1348298Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-5] FAILED [ 15%]
2026-11-30T16:41:46.1484079Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-GAUSS-2] FAILED [ 15%]
2026-11-30T16:41:46.1616821Z pySDC/tests/
```

### 5. user_cpu_tests_linux (fenics, 3.11)

- **Job ID:** 142009746466
- **Started:** 2026-11-30T16:40:34Z
- **Completed:** 2026-11-30T16:41:40Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/46464606431/job/142009746466)

No specific error messages extracted. Check job logs for details.

### 6. user_cpu_tests_linux (base, 3.13)

- **Job ID:** 142009746496
- **Started:** 2026-11-30T16:41:17Z
- **Completed:** 2026-11-30T16:43:32Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/46464606431/job/142009746496)

#### Error Details

**Error 1:**
```
2026-11-30T16:42:25.0422634Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-3] PASSED [ 15%]
2026-11-30T16:42:25.0620599Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-4] PASSED [ 15%]
2026-11-30T16:42:25.1090979Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-11-30T16:42:25.1210912Z pySDC/test
```

**Error 2:**
```
2026-11-30T16:42:25.0620599Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-4] PASSED [ 15%]
2026-11-30T16:42:25.1090979Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-11-30T16:42:25.1210912Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-11-30T16:42:25.1341952Z pySDC/te
```

**Error 3:**
```
2026-11-30T16:42:25.1090979Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-11-30T16:42:25.1210912Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-11-30T16:42:25.1341952Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-11-30T16:42:25.1466906Z pySDC/
```

**Error 4:**
```
2026-11-30T16:42:25.1210912Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-11-30T16:42:25.1341952Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-11-30T16:42:25.1466906Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-5] FAILED [ 15%]
2026-11-30T16:42:25.2013833Z pySDC/
```

**Error 5:**
```
2026-11-30T16:42:25.1341952Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-11-30T16:42:25.1466906Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-5] FAILED [ 15%]
2026-11-30T16:42:25.2013833Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-GAUSS-2] FAILED [ 15%]
2026-11-30T16:42:25.2137074Z pySDC/tests/
```

### 7. user_cpu_tests_linux (petsc, 3.10)

- **Job ID:** 142009746565
- **Started:** 2026-11-30T16:40:35Z
- **Completed:** 2026-11-30T16:41:23Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/46464606431/job/142009746565)

No specific error messages extracted. Check job logs for details.

### 8. user_cpu_tests_linux (base, 3.12)

- **Job ID:** 142009746579
- **Started:** 2026-11-30T16:41:25Z
- **Completed:** 2026-11-30T16:44:01Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/46464606431/job/142009746579)

#### Error Details

**Error 1:**
```
2026-11-30T16:42:45.6239065Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-3] PASSED [ 15%]
2026-11-30T16:42:45.6439134Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-4] PASSED [ 15%]
2026-11-30T16:42:45.7058772Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-11-30T16:42:45.7210947Z pySDC/test
```

**Error 2:**
```
2026-11-30T16:42:45.6439134Z pySDC/tests/test_convergence_controllers/test_extrapolation_within_Q.py::test_extrapolation_within_Q[GAUSS-4] PASSED [ 15%]
2026-11-30T16:42:45.7058772Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-11-30T16:42:45.7210947Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-11-30T16:42:45.7360908Z pySDC/te
```

**Error 3:**
```
2026-11-30T16:42:45.7058772Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-2] FAILED [ 15%]
2026-11-30T16:42:45.7210947Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-11-30T16:42:45.7360908Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-11-30T16:42:45.7512453Z pySDC/
```

**Error 4:**
```
2026-11-30T16:42:45.7210947Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-3] FAILED [ 15%]
2026-11-30T16:42:45.7360908Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-11-30T16:42:45.7512453Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-5] FAILED [ 15%]
2026-11-30T16:42:45.7669106Z pySDC/
```

**Error 5:**
```
2026-11-30T16:42:45.7360908Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-4] FAILED [ 15%]
2026-11-30T16:42:45.7512453Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-RADAU-RIGHT-5] FAILED [ 15%]
2026-11-30T16:42:45.7669106Z pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_interpolation_error[True-GAUSS-2] FAILED [ 15%]
2026-11-30T16:42:45.8456182Z pySDC/tests/
```

### 9. user_cpu_tests_linux (mpi4py, 3.12)

- **Job ID:** 142009746673
- **Started:** 2026-11-30T16:42:30Z
- **Completed:** 2026-11-30T16:43:14Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/46464606431/job/142009746673)

No specific error messages extracted. Check job logs for details.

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
